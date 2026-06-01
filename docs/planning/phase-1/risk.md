# Phase 1 — Đánh giá rủi ro (On-Premise v1.0)

> Đánh giá từ các component docs chi tiết: [chatbot](chatbot.md) · [knowledge-management](knowledge-management.md) · [search](search.md) · [notification](notification.md) · [identity-access](identity-access.md) · [tenant-management](tenant-management.md) · [audit-log](audit-log.md) · [observability](observability.md)

---

## Tổng quan Phase 1

| | |
|---|---|
| Thời gian | 10 tuần · Sprint 0–4 |
| Mục tiêu | Platform chạy được, operator vận hành được |
| Số component | 15 services · 8 infra · 1 external (CLS AI) = **24 component** |
| Shared infra | Temporal · MongoDB · ClickHouse · NATS · Centrifugo · MinIO · Redis · Keycloak · Traefik |
| External | **CLS AI** — LLM Interface (chatbot) + OCR/indexing (knowledge) + Search |

---

## ⏱️ Rủi ro về thời gian

| # | Rủi ro | Xác suất | Impact | Nguồn gốc | Giảm thiểu |
|---|--------|---------|--------|-----------|-----------|
| T1 | **Sprint 0 underestimated** — 8 infra cần setup: Traefik · Temporal (PostgreSQL backend) · MongoDB · ClickHouse · MinIO · NATS · Centrifugo · Redis · Keycloak. Mỗi cái có config không tầm thường | Cao | Cao | phase1-overview | Dành Sprint 0 **toàn bộ** cho infra, không merge feature code. Components deploy trên k8s (Helm). DB/infra deploy ngoài (managed service hoặc docker-compose tùy). Acceptance: health check xanh toàn bộ trước Sprint 1 |
| T2 | **Temporal Signal pattern phức tạp** — Knowledge Management dùng `WaitForCLSCallbackSignal` trong `ProcessDocumentWorkflow`. Đây là advanced Temporal usage (Signal + workflow wait) ít người quen | Trung bình | Cao | knowledge-management | Spike 1 ngày trong Sprint 0 để verify Signal flow. Nếu quá phức tạp, fallback: polling status document thay vì Signal |
| T3 | **CLS AI API contract chưa confirm** — CLS AI cung cấp cả LLM Interface (chatbot) lẫn OCR/indexing/search (knowledge + search). Nếu API contract thay đổi hoặc chưa clear → block cả 3 domain | Cao | Cao | chatbot · knowledge-management · search | Spike 1 ngày Sprint 0: confirm endpoint, auth, webhook callback schema, streaming protocol với bên CLS AI. **Không code Sprint 1–2 nếu contract chưa rõ** |
| T4 | **Dependency chain Knowledge → CLS AI → Chatbot** — document-service → doc-worker → CLS AI callback → SyncChatbotActivity. Nếu CLS AI callback chậm hoặc sai format → chain block | Trung bình | Cao | knowledge-management · chatbot | Mock CLS AI callback endpoint local cho dev/test. doc-worker timeout 10 phút → `failed`. SyncChatbotActivity fire-and-forget, không block workflow |
| T5 | **3 track BE song song** — IAM · Tenant · Chatbot (Sprint 1), Knowledge · Search · Chatbot Enhancement (Sprint 2) | Cao | Cao | phase1-overview | API contract + mock server trước khi code; daily sync 15 phút; integrate chỉ vào cuối sprint |
| T6 | **Chatbot NATS shard routing** — FNV hash routing, ordering per chatID, durable consumer ack. Logic phức tạp, dễ có edge case cần debug lâu | Trung bình | Trung bình | chatbot | Unit test riêng cho shard assignment. Integration test với 3+ concurrent chat sessions trước khi merge |

---

## 💰 Rủi ro về chi phí

| # | Rủi ro | Xác suất | Impact | Nguồn gốc | Giảm thiểu |
|---|--------|---------|--------|-----------|-----------|
| C1 | **CLS AI cost vượt ngưỡng** — CLS AI tính phí theo token LLM + số document xử lý OCR + query search. Phase 1 demo không giới hạn → cost không kiểm soát được | Cao | Cao | chatbot · knowledge-management · search | Token limit per request, hard cap per tenant/ngày. Alert khi cost CLS AI > ngưỡng. Làm rõ pricing model với CLS AI trước Sprint 1 |
| C2 | **Temporal PostgreSQL** — cần thêm PostgreSQL instance riêng cho Temporal backend, không dùng chung với MongoDB | Thấp | Thấp | chatbot · knowledge | Cho phép dùng chung PostgreSQL instance (database riêng). Đánh giá lại cho Phase 2 nếu load cao |
| C3 | **MinIO storage** — on-premise, operator chịu chi phí storage. Nếu tenant upload nhiều file lớn trong demo → disk đầy | Trung bình | Thấp | knowledge-management | Quota per tenant enforce từ Phase 1. Alert khi disk > 80% |

---

## 🎯 Rủi ro về chất lượng

| # | Rủi ro | Xác suất | Impact | Nguồn gốc | Giảm thiểu |
|---|--------|---------|--------|-----------|-----------|
| Q1 | **Tenant isolation bug → data leak** — MongoDB filter `tenant_id` bắt buộc ở nhiều service (IAM, Tenant, Knowledge, Search). Một service quên filter → cross-tenant query | Thấp | Rất cao | tất cả service | Repository layer enforce `tenant_id` trước mọi query. Test isolation là **Definition of Done** của mọi ticket. Audit log ghi mọi truy cập |
| Q2 | **Temporal task queue nhầm** — Chatbot và Knowledge cùng Temporal cluster với task queue khác nhau (`chat-queue`, `doc-processing`). Worker sai queue → activity không bao giờ được pick up, workflow treo | Trung bình | Cao | chatbot · knowledge | Config task queue là constant, không hard-code string. Integration test verify từng workflow với đúng worker. Temporal dashboard alert workflow pending > 5 phút |
| Q3 | **Document stuck khi CLS AI không callback** — doc-worker `WaitForCLSCallbackSignal` không nhận signal (CLS AI down, webhook fail, network issue) → workflow treo đến timeout 10 phút | Cao | Trung bình | knowledge-management | Timeout 10 phút → `FinalizeActivity` với status `failed`. Cron cleanup: document `processing` > 15 phút → set `failed`. Retry thủ công qua API nếu cần |
| Q_NEW | **CLS AI single vendor — 3 domain phụ thuộc** — Chatbot (LLM), Knowledge Management (OCR + indexing), Search đều phụ thuộc CLS AI. CLS AI down hoặc thay đổi API breaking → 3 feature cốt lõi mất cùng lúc | Thấp | Rất cao | chatbot · knowledge · search | LLMProvider interface provider-agnostic → có thể swap nếu cần. Circuit breaker + graceful degradation. SLA contract với CLS AI. Fallback message khi LLM down. Ghi rõ trong runbook: CLS AI incident procedure |
| Q4 | **MinIO bucket isolation** — Bucket per tenant (`tenant-{id}`). Nếu ACL bucket bị misconfigure → cross-tenant đọc file được | Thấp | Rất cao | knowledge-management | IAM policy MinIO: mỗi service account chỉ được access bucket của tenant mình. Presigned URL có expiry 15 phút, không đoán được |
| Q5 | **NATS durable consumer replay** — Nếu consumer offset bị reset → token LLM được publish lại → duplicate trong ClickHouse, Centrifugo push lại | Thấp | Cao | chatbot | Idempotent INSERT ClickHouse theo `message_id`. Centrifugo dedup theo history TTL. Test scenario: restart worker-sync-chat giữa stream |
| Q6 | **Centrifugo channel namespace** — Phase 1 chỉ có `chat:{chatID}`. Phase 2 Notification thêm `notifications:{userID}`. Nếu không reserve namespace ngay → breaking change khi Phase 2 ra | Thấp | Trung bình | chatbot · (notification Phase 2) | Document rõ channel naming convention ngay từ Phase 1. Giữ prefix riêng per domain |
| Q7 | **JWT propagation không nhất quán** — Nhiều service tự validate JWT (chatbot-service, document-service, search-service). Nếu một service dùng sai public key hoặc sai claim → auth bypass | Thấp | Rất cao | identity-access | Tập trung validate JWT tại Traefik middleware. Service chỉ extract claim từ header đã verify, không tự verify lại. Keycloak là single source of truth |
| Q8 | **ClickHouse partition key sai** — Chatbot và Audit dùng chung ClickHouse. Nếu partition `(tenant_id, created_date)` không được enforce → query chậm, cross-tenant data lẫn | Thấp | Cao | chatbot · audit-log | Review schema trước Sprint 1. Test query plan với `EXPLAIN` trên data mẫu |

---

## 🏗️ Rủi ro về vận hành (On-Premise)

| # | Rủi ro | Xác suất | Impact | Giảm thiểu |
|---|--------|---------|--------|-----------|
| O1 | **Operator overwhelmed** — Khách on-premise phải tự vận hành 25 component. Keycloak config phức tạp nhất (realm, client, RBAC) | Cao | Cao | Runbook chi tiết per component. Components deploy trên k8s bằng Helm chart. DB/infra deploy ngoài (managed service hoặc docker-compose). Support SLA rõ ràng |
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
| 🔴 Bắt buộc | T3 — CLS AI contract chưa confirm | Spike Sprint 0, không code Sprint 1–2 nếu chưa xong |
| 🔴 Bắt buộc | Q1 — Tenant isolation | Repository pattern + DoD test isolation |
| 🔴 Bắt buộc | Q7 — JWT propagation | Validate tập trung tại Traefik, không distribute |
| 🔴 Bắt buộc | Q_NEW — CLS AI single vendor | Provider-agnostic interface + SLA contract + circuit breaker |
| 🟠 Cao | T2 — Temporal Signal spike | Spike 1 ngày Sprint 0 |
| 🟠 Cao | Q2 — Task queue nhầm | Constant config + integration test |
| 🟠 Cao | Q3 — Document stuck / CLS AI no callback | Timeout 10 phút + cron cleanup |
| 🟡 Trung bình | T4 — Dependency chain | Mock CLS AI callback endpoint cho dev/test |
| 🟡 Trung bình | O1 — Operator burden | Runbook + one-click deploy |
| 🟡 Trung bình | O4 — Observability setup | Template dashboard sẵn |
| 🟢 Theo dõi | C1 — CLS AI cost | Hard cap per tenant + alert + confirm pricing |
| 🟢 Theo dõi | Q5 — NATS replay | Idempotent INSERT |
