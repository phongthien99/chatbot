# Phase 1 — Đánh giá rủi ro (On-Premise v1.0)

> Đánh giá từ các component docs chi tiết: [chatbot](chatbot.md) · [knowledge-management](knowledge-management.md) · [search](search.md) · [notification](notification.md) · [identity-access](identity-access.md) · [tenant-management](tenant-management.md) · [audit-log](audit-log.md) · [observability](observability.md)

---

## Tổng quan Phase 1

| | |
|---|---|
| Thời gian | 10 tuần · Sprint 0–4 |
| Mục tiêu | Platform chạy được, operator vận hành được |
| Số component | 15 services · 9 infra · 1 external API = **25 component** |
| Shared infra | Temporal · MongoDB · ClickHouse · NATS · Centrifugo · MinIO · Redis · Keycloak · Traefik |

---

## ⏱️ Rủi ro về thời gian

| # | Rủi ro | Xác suất | Impact | Nguồn gốc | Giảm thiểu |
|---|--------|---------|--------|-----------|-----------|
| T1 | **Sprint 0 underestimated** — 9 infra cần setup: Traefik · Temporal (PostgreSQL backend) · MongoDB · ClickHouse · MinIO · NATS · Centrifugo · Redis · Keycloak. Mỗi cái có config không tầm thường | Cao | Cao | phase1-overview | Dành Sprint 0 **toàn bộ** cho infra, không merge feature code. Dùng Docker Compose trước, Helm sau. Acceptance: health check xanh toàn bộ trước Sprint 1 |
| T2 | **Temporal Signal pattern phức tạp** — Knowledge Management dùng `WaitForUploadSignal` trong `DocumentUploadWorkflow`. Đây là advanced Temporal usage (Signal + workflow wait) ít người quen | Trung bình | Cao | knowledge-management | Spike 1 ngày trong Sprint 0 để verify Signal flow. Nếu quá phức tạp, fallback: polling MinIO thay vì Signal |
| T3 | **Search provider chưa chọn** — Search doc thiết kế với Provider Adapter, nhưng chưa quyết định Elasticsearch / Algolia / Meilisearch. Thời gian POC + integrate có thể dài | Cao | Trung bình | search | Quyết định provider **trước Sprint 2**. Ưu tiên Meilisearch (self-hosted, dễ setup on-premise) |
| T4 | **Dependency chain 3 domain** — document-service → doc-worker → IndexDocumentWorkflow → SyncChatbotActivity. Bất kỳ domain nào chậm → chain bị block | Trung bình | Cao | knowledge-management · search · chatbot | Mock boundary rõ ràng từ Sprint 2: doc-worker gọi Search và Chatbot qua HTTP contract đã định sẵn, không chờ implementation thực |
| T5 | **3 track BE song song** — IAM · Tenant · Chatbot (Sprint 1), Knowledge · Search · Chatbot Enhancement (Sprint 2) | Cao | Cao | phase1-overview | API contract + mock server trước khi code; daily sync 15 phút; integrate chỉ vào cuối sprint |
| T6 | **Chatbot NATS shard routing** — FNV hash routing, ordering per chatID, durable consumer ack. Logic phức tạp, dễ có edge case cần debug lâu | Trung bình | Trung bình | chatbot | Unit test riêng cho shard assignment. Integration test với 3+ concurrent chat sessions trước khi merge |

---

## 💰 Rủi ro về chi phí

| # | Rủi ro | Xác suất | Impact | Nguồn gốc | Giảm thiểu |
|---|--------|---------|--------|-----------|-----------|
| C1 | **Gemini API cost vượt ngưỡng** — Phase 1 on-premise chạy demo với nhiều tenant thử nghiệm, token không bị giới hạn | Cao | Cao | chatbot | Token limit per request ngay từ Phase 1. Hard cap per tenant/ngày ở chatbot-service. Alert khi cost > ngưỡng |
| C2 | **Search provider cost nếu chọn Algolia** — Algolia tính phí theo số record và search request. On-premise demo với nhiều doc test có thể tốn | Trung bình | Trung bình | search | Dùng Meilisearch (self-hosted, miễn phí) cho Phase 1. Algolia chỉ cân nhắc Phase 2 SaaS nếu cần managed service |
| C3 | **Temporal PostgreSQL** — cần thêm PostgreSQL instance riêng cho Temporal backend, không dùng chung với MongoDB | Thấp | Thấp | chatbot · knowledge · search | Cho phép dùng chung PostgreSQL instance (database riêng). Đánh giá lại cho Phase 2 nếu load cao |
| C4 | **MinIO storage** — on-premise, operator chịu chi phí storage. Nếu tenant upload nhiều file lớn trong demo → disk đầy | Trung bình | Thấp | knowledge-management | Quota per tenant enforce từ Phase 1 (Free: 1GB). Alert khi disk > 80% |

---

## 🎯 Rủi ro về chất lượng

| # | Rủi ro | Xác suất | Impact | Nguồn gốc | Giảm thiểu |
|---|--------|---------|--------|-----------|-----------|
| Q1 | **Tenant isolation bug → data leak** — MongoDB filter `tenant_id` bắt buộc ở nhiều service (IAM, Tenant, Knowledge, Search). Một service quên filter → cross-tenant query | Thấp | Rất cao | tất cả service | Repository layer enforce `tenant_id` trước mọi query. Test isolation là **Definition of Done** của mọi ticket. Audit log ghi mọi truy cập |
| Q2 | **Temporal task queue nhầm** — Chatbot, Knowledge, Search cùng Temporal cluster với task queue khác nhau (`chat-queue`, `doc-processing`, `search-index-queue`). Worker sai queue → activity không bao giờ được pick up, workflow treo | Trung bình | Cao | chatbot · knowledge · search | Config task queue là constant, không hard-code string. Integration test verify từng workflow với đúng worker. Temporal dashboard alert workflow pending > 5 phút |
| Q3 | **Pending document bị stuck** — Browser upload MinIO thành công nhưng crash trước khi gọi `upload-complete` → document mãi ở status `pending`, workflow `WaitForUploadSignal` timeout sau 30 phút | Cao | Trung bình | knowledge-management | Cron job cleanup: mọi document `pending` > 1 giờ → set `failed`, xóa MinIO object. Hiển thị rõ status trên UI |
| Q4 | **MinIO bucket isolation** — Bucket per tenant (`tenant-{id}`). Nếu ACL bucket bị misconfigure → cross-tenant đọc file được | Thấp | Rất cao | knowledge-management | IAM policy MinIO: mỗi service account chỉ được access bucket của tenant mình. Presigned URL có expiry 15 phút, không đoán được |
| Q5 | **NATS durable consumer replay** — Nếu consumer offset bị reset → token LLM được publish lại → duplicate trong ClickHouse, Centrifugo push lại | Thấp | Cao | chatbot | Idempotent INSERT ClickHouse theo `message_id`. Centrifugo dedup theo history TTL. Test scenario: restart worker-sync-chat giữa stream |
| Q6 | **Centrifugo channel namespace** — Phase 1 chỉ có `chat:{chatID}`. Phase 2 Notification thêm `notifications:{userID}`. Nếu không reserve namespace ngay → breaking change khi Phase 2 ra | Thấp | Trung bình | chatbot · (notification Phase 2) | Document rõ channel naming convention ngay từ Phase 1. Giữ prefix riêng per domain |
| Q7 | **JWT propagation không nhất quán** — Nhiều service tự validate JWT (chatbot-service, document-service, search-service). Nếu một service dùng sai public key hoặc sai claim → auth bypass | Thấp | Rất cao | identity-access | Tập trung validate JWT tại Traefik middleware. Service chỉ extract claim từ header đã verify, không tự verify lại. Keycloak là single source of truth |
| Q8 | **ClickHouse partition key sai** — Chatbot và Audit dùng chung ClickHouse. Nếu partition `(tenant_id, created_date)` không được enforce → query chậm, cross-tenant data lẫn | Thấp | Cao | chatbot · audit-log | Review schema trước Sprint 1. Test query plan với `EXPLAIN` trên data mẫu |

---

## 🏗️ Rủi ro về vận hành (On-Premise)

| # | Rủi ro | Xác suất | Impact | Giảm thiểu |
|---|--------|---------|--------|-----------|
| O1 | **Operator overwhelmed** — Khách on-premise phải tự vận hành 25 component. Keycloak config phức tạp nhất (realm, client, RBAC) | Cao | Cao | Runbook chi tiết per component. Một-click deploy script (Docker Compose) cho bản on-premise. Support SLA rõ ràng |
| O2 | **Single point of failure** — Phase 1 không có HA cho phần lớn infra (1 Temporal node, 1 NATS node). NATS down → chatbot mất token streaming | Trung bình | Cao | Chấp nhận cho Phase 1 (on-premise demo). Ghi rõ trong SLA: "best-effort, no HA". HA là Phase 2 SaaS yêu cầu |
| O3 | **Temporal PostgreSQL single node** — Temporal backend mất → mọi workflow đang chạy bị treo | Thấp | Rất cao | Backup PostgreSQL mỗi giờ. Recovery procedure trong runbook |
| O4 | **Observability setup phức tạp** — Fluent Bit → Loki → Grafana → Prometheus → Jaeger. Nếu scrape config sai → không có metrics → mù khi debug production | Trung bình | Cao | Grafana dashboard template sẵn có. Smoke test: 1 request qua toàn hệ thống, verify trace xuất hiện trong Jaeger và log xuất hiện trong Loki |

---

## Ma trận rủi ro

```
Impact
  │
  │  Rất cao │         Q1·Q7           T1·T4·T5·Q2   Q3·Q4·Q8·O3
  │     Cao  │   C1                T2·T6·O2·O4        T3
  │  TB      │        C2·C4                   T5
  │     Thấp │              C3                       C3
  │          └──────────────────────────────────────────── Xác suất
  │               Thấp          TB              Cao
```

---

## Tổng hợp ưu tiên xử lý

| Ưu tiên | Rủi ro | Hành động ngay |
|---------|--------|----------------|
| 🔴 Bắt buộc | T1 — Sprint 0 infra | Allocate full Sprint 0, không merge feature |
| 🔴 Bắt buộc | Q1 — Tenant isolation | Repository pattern + DoD test isolation |
| 🔴 Bắt buộc | Q7 — JWT propagation | Validate tập trung tại Traefik, không distribute |
| 🟠 Cao | T3 — Chưa chọn search provider | Quyết định trước Sprint 2 |
| 🟠 Cao | T2 — Temporal Signal spike | Spike 1 ngày Sprint 0 |
| 🟠 Cao | Q2 — Task queue nhầm | Constant config + integration test |
| 🟠 Cao | Q3 — Pending document stuck | Cron cleanup + UI status |
| 🟡 Trung bình | T4 — Dependency chain | Mock contract từ sớm |
| 🟡 Trung bình | O1 — Operator burden | Runbook + one-click deploy |
| 🟡 Trung bình | O4 — Observability setup | Template dashboard sẵn |
| 🟢 Theo dõi | C1 — Gemini cost | Hard cap + alert |
| 🟢 Theo dõi | Q5 — NATS replay | Idempotent INSERT |
