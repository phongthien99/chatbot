# Phase 1 — Sprint Plan (Revised)

> Đánh giá lại từ component docs chi tiết. Team: **3 BE · 3 FE · 2 QA · 2 BA**

---

## Tổng quan

| Sprint | Tuần | Mục tiêu |
|--------|------|---------|
| Sprint 0 | 1–2 | Toàn bộ shared infra sẵn sàng + spikes rủi ro |
| Sprint 1 | 3–4 | IAM · Tenant · Chatbot Core |
| Sprint 2 | 5–6 | Knowledge Management · Search |
| Sprint 3 | 7–8 | Audit · Admin · Observability |
| Sprint 4 | 9–10 | Stabilization → ★ On-Premise v1.0 |

---

## Sprint 0 — Infra & Spikes (Tuần 1–2)

> **Mục tiêu:** Mọi shared infra chạy được, developer code ngay từ Sprint 1 mà không bị block infra.

### BE — Infra setup

**Shared infra (Docker Compose cho local dev, cùng config cho on-premise):**

| Component | Mục đích | Ghi chú |
|-----------|---------|---------|
| Keycloak | Auth, JWT issuer, RBAC | Config realm `saas`, client per service |
| Traefik | API Gateway, JWT middleware | Route → từng domain |
| Temporal + PostgreSQL | Workflow engine | PostgreSQL backend riêng cho Temporal |
| MongoDB | Metadata store | Mỗi domain dùng database riêng |
| ClickHouse | Analytics + Audit | Schema chatbot + audit từ đầu |
| MinIO | Object storage | Bucket per tenant, SSE-S3 |
| NATS JetStream | Message broker | Stream `CHAT_TOKENS`, durable consumer |
| Centrifugo | WebSocket server | Channel convention: `chat:*`, `notifications:*` |
| Redis | Session cache | IAM dùng |

**CI/CD:**
- Pipeline: lint → test → build → push image
- Monorepo structure: mỗi service là 1 module, shared Go packages tách riêng

**Spikes (time-box, kết quả quyết định ngay Sprint 0):**

| Spike | Người làm | Time-box | Output |
|-------|----------|---------|--------|
| Temporal Signal pattern | BE3 | 1 ngày | PoC `WaitForSignal` workflow chạy được → dùng cho Knowledge Management Sprint 2 |
| CLS AI API contract | BE2 | 1 ngày | Confirm endpoint, auth, callback schema với bên CLS AI → unblock Sprint 2 |

**Decision gate cuối Sprint 0:**
- [ ] Health check xanh toàn bộ 9 infra component
- [ ] Temporal Signal PoC pass → dùng cho Sprint 2
- [ ] CLS AI API contract confirm: endpoint, auth, callback schema rõ ràng
- [ ] Docker Compose `up` chạy local dev trong < 5 phút

### FE — Setup

- React project scaffold (Vite)
- Routing setup
- Keycloak JS adapter: login / logout / refresh token
- Axios interceptor tự đính JWT vào header
- Design system baseline (component library, theme)

### QA

- Viết test plan cho Sprint 1 (IAM + Tenant + Chatbot)
- Setup môi trường test tự động (Postman collection / k6)

---

## Sprint 1 — IAM · Tenant · Chatbot Core (Tuần 3–4)

> **Mục tiêu:** User đăng nhập được, tenant tồn tại, chatbot gửi/nhận tin nhắn streaming.

### 3 BE tracks song song

**Track BE1 — IAM**
- `user-service`: profile, preference, sync Keycloak events
- Traefik JWT middleware: verify token, inject `tenant_id` + `user_id` vào header
- Test: login → JWT → gọi API có auth

**Track BE2 — Tenant Management**
- `tenant-service`: CRUD tenant, metadata
- `onboarding-service`: provisioning khi tenant mới (tạo MinIO bucket, Keycloak client)

**Track BE3 — Chatbot Core**
- `chatbot-service`: `POST /api/chats`, `POST /api/chats/{id}/messages`
- Temporal: `ChatStreamWorkflow` → `StreamLLMActivity`
- `worker`: Gemini API streaming → publish NATS `chat.tokens.{shard}.{chatID}`
- `worker-sync-chat`: NATS consumer → Centrifugo push + ClickHouse INSERT


### FE

- Login / logout UI
- Chat UI: tạo session, gửi tin nhắn
- Streaming token via Centrifugo WebSocket (render từng token)
- Tenant selector (nếu user thuộc nhiều tenant)

### QA

- IAM: đăng nhập, JWT hợp lệ, RBAC đúng role
- Tenant: tạo tenant → provisioning tự động
- Chatbot: gửi tin → nhận streaming response
- Isolation: user tenant A không truy cập được data tenant B

**Definition of Done Sprint 1:**
- [ ] User đăng nhập bằng Keycloak, có JWT hợp lệ
- [ ] Tenant mới được provision (MinIO bucket tạo tự động)
- [ ] Chat streaming hiển thị token realtime trên browser
- [ ] Tenant isolation test pass (cross-tenant query bị chặn)

---

## Sprint 2 — Knowledge Management · Search (Tuần 5–6)

> **Mục tiêu:** Upload tài liệu, xử lý async, tìm kiếm được.

### 3 BE tracks song song

**Track BE1 — Knowledge Management**
- `document-service`: upload-init (presigned URL), upload-complete, CRUD, download
- `doc-worker` (Temporal):
  - `DocumentUploadWorkflow` với `WaitForUploadSignal`
  - Activities: ExtractMetadata → ChunkText → EmbedChunks → FinalizeStatus
- MinIO: stream upload, presigned URL, bucket per tenant

**Track BE2 — Search**
- `search-service`: proxy query → 3rd-party provider, inject `tenant_id` filter
- Search Provider Adapter: interface chung, triển khai cho provider đã chọn
- Không có worker, không có Temporal, không có DB riêng — proxy thuần túy

**Track BE3 — Integration + Cleanup từ Sprint 1**
- doc-worker → trigger `IndexDocumentWorkflow` (Search)
- doc-worker → `SyncChatbotActivity` (HTTP notify chatbot)
- Cron cleanup: document `pending` > 1 giờ → set `failed`
- Nếu Sprint 1 còn nợ Centrifugo integration: hoàn thành ở đây

### FE

- Document upload UI (progress bar, status polling)
- Document list: filter theo tags, status badge
- Search bar: gõ query → hiển thị results + highlight snippet
- Download document (presigned URL)

### QA

- Upload flow end-to-end: upload → processing → ready → searchable
- Search: query trả đúng tenant-scoped results
- Isolation: tenant A không search được doc của tenant B
- Pending cleanup: document bị orphan được cleanup sau 1 giờ
- Temporal workflow: test crash recovery (kill worker giữa chừng → workflow tiếp tục)

**Definition of Done Sprint 2:**
- [ ] Upload file → sau ≤ 60s status `ready`
- [ ] Search trả kết quả có highlight trong ≤ 500ms
- [ ] Cross-tenant search isolation pass
- [ ] Temporal workflow resume đúng sau worker restart

---

## Sprint 3 — Audit · Admin · Observability (Tuần 7–8)

> **Mục tiêu:** Operator có đủ công cụ để vận hành platform.

### 3 BE tracks song song

**Track BE1 — Audit Trails**
- `audit-middleware` (Traefik plugin): capture mọi request, HTTP POST → audit-service
- `audit-service`: ingest API (buffer → batch INSERT ClickHouse), query API
- ClickHouse schema: partition theo `(tenant_id, created_date)`

**Track BE2 — Admin System**
- `admin-portal-service`: dashboard tổng quan (tenant count, health)
- `user-management-service`: lock/unlock/reset/impersonate user
- `config-service`: global config, override per tenant
- `feature-flag-service`: bật/tắt feature theo tenant/user/% rollout

**Track BE3 — Observability**
- Fluent Bit: thu thập stdout logs, enrich `tenant_id`, push → Loki
- Prometheus: scrape config cho tất cả service
- Jaeger: OpenTelemetry trace export từ các service
- Grafana: dashboards (HTTP latency, error rate, Temporal workflow status, chat throughput)
- Alertmanager: alert rules (error rate > 1%, p95 latency > 1s, disk > 80%)

> ⚠️ **Rủi ro Sprint 3:** Observability có 6 tool, config mỗi cái mất thời gian. Ưu tiên: Prometheus + Grafana trước (metrics), Loki (logs) sau, Jaeger cuối nếu cần.

### FE

- Admin portal: dashboard tổng quan
- User management UI: list user, lock/unlock
- Feature flag UI: toggle per tenant
- Audit log viewer: filter theo tenant/user/time range

### QA

- Audit: mọi API call đều có record trong ClickHouse
- Admin: lock user → user không login được
- Observability smoke test: 1 request end-to-end → trace xuất hiện Jaeger, log xuất hiện Loki, metric tăng Grafana
- Alert: trigger alert rule → Alertmanager gửi thông báo

**Definition of Done Sprint 3:**
- [ ] Audit log có đủ mọi action từ Sprint 1–2
- [ ] Admin có thể lock/unlock user từ bất kỳ tenant nào
- [ ] Grafana dashboard hiển thị được metrics + logs + traces
- [ ] Alert rule hoạt động (test trigger)

---

## Sprint 4 — Stabilization → ★ On-Premise v1.0 (Tuần 9–10)

> **Mục tiêu:** 0 critical bug · UAT pass · Security OK · Runbook sẵn sàng.

### Tuần 9 — Bug fix + Security

- UAT với stakeholder: chạy qua toàn bộ user flow
- Fix bug từ UAT (ưu tiên Critical + High)
- OWASP Top 10 scan: XSS, SQLi (NoSQL injection), broken auth, tenant isolation
- Load test: 1000 concurrent users → p95 < 1s cho các endpoint chính
- Pentest nhẹ: thử cross-tenant API call bằng tay

### Tuần 10 — Hardening + Launch

- Runbook: khởi động, dừng, backup/restore từng component
- Docker Compose production config (resource limit, restart policy)
- Deployment guide cho on-premise customer
- Final smoke test trên môi trường production-like
- Go/No-Go meeting

**Launch Criteria — On-Premise v1.0:**

| Criteria | Pass condition |
|---------|---------------|
| Critical bugs | 0 |
| UAT | 10/10 flow pass |
| OWASP Top 10 | 0 High/Critical finding |
| Tenant isolation | 100% test cases pass |
| Load test | p95 < 1s với 1000 concurrent users |
| Runbook | Đủ cho operator vận hành độc lập |

---

## Dependency giữa các sprint

```
Sprint 0 (Infra)
    │
    ├── Temporal ──────────────────────► Sprint 1 (Chatbot worker)
    │                                    Sprint 2 (doc-worker)
    │
    ├── Keycloak + Traefik JWT ─────────► Sprint 1 (IAM, tất cả service)
    │
    ├── MinIO ──────────────────────────► Sprint 1 (Onboarding tạo bucket)
    │                                    Sprint 2 (document-service upload)
    │
    ├── NATS + Centrifugo ──────────────► Sprint 1 (Chatbot streaming)
    │
    └── ClickHouse ─────────────────────► Sprint 1 (Chatbot), Sprint 3 (Audit)

Sprint 1 (IAM + Tenant)
    │
    └── tenant-service API ─────────────► Sprint 2 (document-service cần tenant context)
    └── Keycloak user exists ───────────► Sprint 2 (document ACL owner_id)

Sprint 2 (Knowledge + Search)
    │
    └── SyncChatbotActivity ────────────► Sprint 2 (doc-worker notify chatbot)
```

---

## FE track tổng hợp

| Sprint | FE deliverable |
|--------|---------------|
| Sprint 0 | React scaffold · Keycloak auth flow · Design system |
| Sprint 1 | Login/logout · Chat UI · Streaming WebSocket |
| Sprint 2 | Upload UI · Document list · Search bar |
| Sprint 3 | Admin portal · Audit log viewer · Feature flag UI |
| Sprint 4 | Bug fix UI · UAT support |

---

## Điều chỉnh so với plan cũ

| Thay đổi | Lý do |
|---------|-------|
| Sprint 0: bổ sung 7 infra còn thiếu (Temporal, MongoDB, ClickHouse, MinIO, NATS, Centrifugo, Redis) | Plan cũ chỉ có Keycloak + Traefik — không đủ cho Sprint 1 |
| Sprint 0: thêm 2 spike (Temporal Signal, CLS AI API contract) | Rủi ro T2 + T3 từ phase1-risk.md — cần verify trước khi commit vào implementation |
| Sprint 0: confirm CLS AI API contract | Tránh rủi ro T3 — quyết định muộn block Sprint 2 |
| Sprint 1: Chatbot fallback nếu streaming chưa xong | NATS + Centrifugo pipeline phức tạp — có plan B để không block demo |
| Sprint 2: bổ sung cron cleanup pending document | Rủi ro Q3 từ phase1-risk.md |
| Sprint 3: Observability ưu tiên Prometheus → Loki → Jaeger | Rủi ro O4 — 6 tool quá nhiều nếu không có ưu tiên |
| FE track hiển thị rõ mỗi sprint | Plan cũ không đề cập FE |
