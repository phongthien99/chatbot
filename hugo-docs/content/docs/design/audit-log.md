# Audit Log — Component Design

**Tech stack:** Traefik Middleware Plugin · Audit Service (Go) · ClickHouse

---

## Kiến trúc tổng quan

```mermaid
flowchart TD
    Client["🖥️ Browser / API Client"]

    subgraph gateway["API Gateway"]
        Traefik["Traefik\nReverse Proxy"]
        AuditPlugin["audit-middleware\nTraefik Plugin\n· Extract JWT claims\n· Build AuditEvent\n· Non-blocking HTTP POST"]
    end

    subgraph audit_svc["Audit Service"]
        IngestAPI["Ingest API\nPOST /internal/events\n· In-memory buffer\n· Batch flush"]
        QueryAPI["Query API\nGin REST\n· Filter + pagination\n· Tenant-scoped"]
    end

    subgraph storage["Storage Layer"]
        ClickHouse[("ClickHouse\nImmutable Append-only\n· MergeTree engine\n· No UPDATE / DELETE")]
    end

    Client -->|"Any HTTP request\n+ JWT"| Traefik
    Traefik --> AuditPlugin
    AuditPlugin -->|"POST /internal/events\nfire-and-forget (async goroutine)"| IngestAPI
    Traefik -->|"forward request\n(không chờ Audit Service)"| Services["Downstream Services"]

    IngestAPI -->|"Batch INSERT\nmỗi 500ms hoặc 100 events"| ClickHouse
    QueryAPI -->|"SELECT (read-only)"| ClickHouse
```

---

## Luồng xử lý

```
Browser
  │
  └─► Traefik nhận request
          │
          ├─► audit-middleware (chạy đồng thời, không block request)
          │       ├─ Decode JWT → lấy user_id, tenant_id, roles
          │       ├─ Phân loại action từ method + path
          │       ├─ Build AuditEvent struct
          │       └─ HTTP POST /internal/events (async goroutine, fire-and-forget)
          │
          └─► Forward request tới downstream service → Response trả về Client
                  │
                  └─► (middleware capture response status + latency sau khi nhận response)

Audit Service
  └─► IngestAPI nhận event → đẩy vào in-memory channel
          └─► Background worker flush mỗi 500ms hoặc 100 events
                  └─► Batch INSERT → ClickHouse
```

**Nguyên tắc quan trọng:** audit-middleware **không làm chậm** request chính. HTTP POST sang Audit Service là async goroutine với timeout ngắn (200ms). Nếu Audit Service down → log warning + drop (audit không được block production traffic).

---

## Components

### audit-middleware (Traefik Plugin)
> Chạy tại gateway — capture mọi request trước khi đến service

- Là Traefik middleware plugin viết bằng Go
- Wrap `http.Handler`: chạy trước và sau khi downstream xử lý
- Đọc JWT từ `Authorization: Bearer` header, decode (không verify lại — Traefik đã verify)
- Trích xuất: `user_id`, `tenant_id`, `roles` từ JWT claims
- Phân loại `action` từ `method + path` theo bảng mapping
- Capture response status code và latency sau khi downstream trả về
- HTTP POST `AuditEvent` tới `audit-service/internal/events` bằng async goroutine, timeout 200ms

**Action mapping:**

| Method | Path pattern | Action |
|--------|-------------|--------|
| `POST` | `/api/tenants` | `tenant.create` |
| `DELETE` | `/api/tenants/{id}` | `tenant.delete` |
| `POST` | `/api/users/{id}/lock` | `user.lock` |
| `POST` | `/api/chats` | `chat.create` |
| `DELETE` | `/api/chats/{id}` | `chat.delete` |
| `POST` | `/api/admin/impersonate` | `admin.impersonate` |
| `PUT` | `/api/documents/{id}` | `document.update` |
| `GET` | `/api/admin/*` | `admin.read` |

**Lọc bỏ (không audit):**

```
GET  /health
GET  /metrics
GET  /api/*/ping
WebSocket handshake (101 Upgrade)
```

---

### AuditEvent Schema

```go
type AuditEvent struct {
    EventID      string    // UUID v4
    TenantID     string    // từ JWT claim
    UserID       string    // từ JWT claim
    UserRoles    []string  // từ JWT claim
    Action       string    // "tenant.create", "user.lock", ...
    ResourceType string    // "tenant", "user", "document", ...
    ResourceID   string    // từ path param nếu có
    HTTPMethod   string    // GET, POST, PUT, DELETE
    HTTPPath     string    // /api/tenants/abc
    HTTPStatus   int       // 200, 201, 403, 404, 500
    ClientIP     string    // X-Forwarded-For hoặc RemoteAddr
    UserAgent    string
    RequestID    string    // X-Request-ID header
    DurationMs   int64     // thời gian xử lý
    Timestamp    time.Time // UTC
}
```

---

### Audit Service

**Ingest API `POST /internal/events`:**
- Internal endpoint, chỉ nhận request từ Traefik middleware (không expose ra ngoài)
- Validate schema, reject nếu thiếu `tenant_id` hoặc `user_id`
- Đẩy event vào in-memory buffered channel (capacity 10,000)
- Background worker flush theo batch: mỗi 500ms hoặc khi đủ 100 events → Batch INSERT ClickHouse
- Nếu buffer đầy → drop + increment `audit_dropped_total` metric (alert nếu > 0)

**Query API (Gin):**
- Endpoint duy nhất cho operator và tenant admin truy vấn audit log
- Tất cả query bắt buộc filter `tenant_id` (lấy từ JWT) → không thể query cross-tenant
- Phân trang bằng cursor (không dùng OFFSET vì ClickHouse không tối ưu)

**Endpoints:**

| Method | Path | Mô tả |
|--------|------|-------|
| `GET` | `/api/audit/events` | Danh sách events, filter + phân trang |
| `GET` | `/api/audit/events/{eventID}` | Chi tiết một event |
| `GET` | `/api/audit/export` | Export CSV (async, trả về job ID) |

**Query params:**

```
tenant_id   (bắt buộc, lấy từ JWT — không nhận từ query string)
user_id     (tùy chọn)
action      (tùy chọn, e.g. "user.lock")
from        (ISO 8601, tùy chọn)
to          (ISO 8601, tùy chọn)
status      (HTTP status code, tùy chọn)
cursor      (pagination cursor)
limit       (max 500)
```

---

### ClickHouse — Immutable Storage

```sql
CREATE TABLE audit_events (
    event_id      String,
    tenant_id     String,
    user_id       String,
    user_roles    Array(String),
    action        String,
    resource_type String,
    resource_id   String,
    http_method   String,
    http_path     String,
    http_status   UInt16,
    client_ip     String,
    user_agent    String,
    request_id    String,
    duration_ms   UInt32,
    created_at    DateTime
) ENGINE = MergeTree()
PARTITION BY (tenant_id, toYYYYMM(created_at))
ORDER BY (tenant_id, created_at, event_id)
TTL created_at + INTERVAL 1 YEAR;
```

**Tại sao immutable:**
- MergeTree không có `UPDATE`/`DELETE` trong luồng bình thường
- Không expose bất kỳ API nào cho phép sửa/xóa audit record
- Chỉ TTL tự động xóa sau 1 năm (on-premise) / theo policy (SaaS)
- Nếu cần chứng minh tamper-proof cao hơn: thêm SHA-256 chain hash theo từng tenant

---

## Tenant isolation

| Layer | Cơ chế |
|-------|--------|
| Traefik middleware | Decode JWT → gắn `tenant_id` vào mọi AuditEvent |
| Ingest API | Reject event không có `tenant_id` |
| ClickHouse | PARTITION BY `tenant_id` + ORDER BY `tenant_id` first |
| Query API | JWT middleware inject `tenant_id`, tất cả query bắt buộc WHERE |

---

## Non-functional targets

| Metric | Target |
|--------|--------|
| Overhead lên request latency | ≤ 1ms (async publish) |
| Audit event ingestion lag | ≤ 5s từ request → ClickHouse |
| Query latency (30 ngày data) | ≤ 500ms |
| Immutability | Không có API UPDATE/DELETE |
| Retention | 1 năm |
| Audit coverage | 100% state-changing requests (non-GET) |
