# Search — Component Design

**Tech stack:** Go (Gin) · CLS AI (3rd-party)

> Search domain là **proxy layer thuần túy**. Mọi việc index, OCR, và xử lý ngữ nghĩa do **CLS AI** (bên thứ 3) đảm nhiệm — search-service chỉ nhận query từ client và forward sang CLS AI.

---

## Kiến trúc tổng quan

```mermaid
flowchart TD
    Client["🖥️ Browser (React)"]

    subgraph api_layer["API Layer"]
        SearchSvc["search-service\nGo · Gin\n· Forward query\n· Tenant-scoped"]
    end

    subgraph cls_layer["CLS AI (3rd-party)"]
        CLSAI["CLS AI\n· Search engine\n· AI ranking\n· OCR & indexing\n· Callback webhook"]
    end

    Client -->|"GET /api/search?q=..."| SearchSvc
    SearchSvc -->|"Forward query\ntenant_id filter"| CLSAI
    CLSAI -->|"Results + highlight + AI score"| SearchSvc
```

---

## Luồng tìm kiếm

```
Browser
  └─► GET /api/search?q=hợp+đồng&type=document&from=2026-01-01
          │
          └─► search-service
                  └─► Forward → CLS AI
                          query: { q, filters: "tenant_id = {id}", limit, cursor }
                          └─► Trả về results + highlight snippet + AI score
```

---

## Components

### search-service (Go · Gin)
> Proxy layer thuần — stateless, không tự build search engine, không tự index

- Validate JWT, extract `tenant_id` — inject vào mọi query sang CLS AI
- Forward query đến CLS AI qua `CLSAIProvider` adapter
- Chuẩn hóa response trả về client (normalize schema, bỏ field nội bộ CLS AI)
- Không giữ search data, không có worker, không có workflow, không có DB riêng

**Endpoints:**

| Method | Path | Mô tả |
|--------|------|-------|
| `GET` | `/api/search` | Tìm kiếm full-text, forward sang CLS AI |
| `GET` | `/api/search/suggest` | Autocomplete, forward sang CLS AI |

**Query params `/api/search`:**

```
q           (bắt buộc) từ khóa tìm kiếm
type        (tùy chọn) document | all
from        (tùy chọn) ISO 8601
to          (tùy chọn) ISO 8601
cursor      (tùy chọn) pagination cursor
limit       (max 50, default 20)
```

**Response:**

```json
{
  "results": [
    {
      "doc_id": "uuid",
      "title": "Hợp đồng dịch vụ 2026",
      "snippet": "...điều khoản <mark>hợp đồng</mark> có hiệu lực...",
      "score": 1.25,
      "type": "document",
      "created_at": "2026-05-01T00:00:00Z"
    }
  ],
  "next_cursor": "base64cursor",
  "total_hint": 42
}
```

**Search Provider Adapter:**

```go
type SearchProvider interface {
    Query(ctx context.Context, req SearchRequest) (SearchResponse, error)
    Suggest(ctx context.Context, tenantID, prefix string) ([]string, error)
}
// Triển khai: CLSAIProvider
```

---

## Tenant isolation

| Layer | Cơ chế |
|-------|--------|
| search-service | JWT → `tenant_id` inject vào mọi query forward sang CLS AI |
| CLS AI | Filter `tenant_id` bắt buộc trong mọi request do CLS AI enforce |

---

## Non-functional targets

| Metric | Target |
|--------|--------|
| Search latency (p95) | ≤ 500ms |
| Throughput | 50 concurrent requests / instance |
