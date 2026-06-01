# Risk Register — SaaS Platform

> Cập nhật: 2026-05-31
> Review định kỳ: đầu mỗi sprint

---

## Thang điểm đánh giá

| Mức | Xác suất | Impact |
|-----|---------|--------|
| 1 — Thấp | < 20% | Ảnh hưởng nhỏ, dễ recover |
| 2 — Trung bình | 20–60% | Chậm tiến độ hoặc tăng chi phí đáng kể |
| 3 — Cao | > 60% | Có thể block launch hoặc mất dữ liệu |

**Risk Score = Xác suất × Impact** (1–9)

---

## ⏱️ Rủi ro về Thời gian

| ID | Rủi ro | Xác suất | Impact | Score | Owner | Hành động giảm thiểu | Contingency | Status |
|----|--------|---------|--------|-------|-------|----------------------|-------------|--------|
| T1 | Dependency block giữa 3 track BE song song | 3 | 2 | **6** | Tech Lead | Mock/stub contract định nghĩa từ Sprint 0, integrate cuối sprint | Pair programming giữa 2 track bị block | 🔴 Active |
| T2 | Phase 2 scope creep — thêm feature giữa chừng | 3 | 3 | **9** | PM/BA | Freeze scope trước Sprint 5, change request phải qua BA review và Product Owner approve | Đưa vào backlog Sprint 9+ | 🔴 Active |
| T3 | Chatbot RAG phức tạp hơn dự kiến | 2 | 2 | **4** | BE3 | Time-box 1 sprint, prototype trước khi commit | Ship phiên bản không RAG trước, RAG bổ sung sau | 🟡 Watch |
| T4 | Khách on-premise yêu cầu feature ngoài roadmap | 2 | 2 | **4** | BA | Feature Flag thay vì code riêng, đưa vào backlog | Negotiate defer với khách, offer workaround tạm | 🟡 Watch |
| T5 | Sprint 0 bị kéo dài do infra chưa sẵn sàng | 2 | 3 | **6** | BE2/Infra | Checklist infra cần từ Sprint 0, confirm với Infra team tuần 1 | Dùng cloud dev env tạm trong khi chờ on-premise infra | 🟡 Watch |

---

## 💰 Rủi ro về Chi phí

| ID | Rủi ro | Xác suất | Impact | Score | Owner | Hành động giảm thiểu | Contingency | Status |
|----|--------|---------|--------|-------|-------|----------------------|-------------|--------|
| C1 | CLS AI cost vượt dự toán — tính phí theo token LLM + document OCR + search query | 3 | 3 | **9** | BE3 | Token limit per request, hard cap per tenant/ngày, alert khi cost > ngưỡng. Confirm pricing model với CLS AI trước Sprint 1 | Switch LLMProvider implementation nếu cost quá cao, giảm context window | 🔴 Active |
| C2 | 3rd party storage cost tăng khi KM scale | 2 | 2 | **4** | BE1 | Lifecycle policy xóa file cũ, compress trước lưu, alert khi vượt ngưỡng | Migrate sang self-hosted MinIO nếu cost quá cao | 🟡 Watch |
| C3 | Infrastructure cost Phase 2 khi nhiều tenant | 2 | 3 | **6** | DevOps | Autoscaling + cost alert, Billing & Quota block free-rider | Cost cap per tenant, alert khi vượt budget | 🟡 Watch |
| C4 | Refactor cost nếu on-premise và SaaS codebase diverge | 1 | 3 | **3** | Tech Lead | Monorepo, chỉ khác config/deployment, không fork | Dedicated sprint để merge lại codebase | 🟢 Low |

---

## 🎯 Rủi ro về Chất lượng

| ID | Rủi ro | Xác suất | Impact | Score | Owner | Hành động giảm thiểu | Contingency | Status |
|----|--------|---------|--------|-------|-------|----------------------|-------------|--------|
| Q1 | Tenant isolation bug → data leak | 1 | 3 | **3** | BE Team | Enforce `tenant_id` filter bắt buộc ở repo layer, isolation test là DoD, không merge nếu thiếu test | Incident response plan, notify khách ngay, hotfix < 4h | 🔴 Critical watch |
| Q2 | Chatbot RAG hallucinate — trả lời sai | 2 | 3 | **6** | BE3 | Bộ test cases chất lượng trả lời, hiển thị nguồn tài liệu để user verify | Fallback message, human handoff khi confidence thấp | 🟡 Watch |
| Q3 | LLM latency cao → UX xấu | 3 | 2 | **6** | BE3 | Streaming response, timeout rõ ràng (30s), fallback message | Degrade gracefully, hiển thị loading + cancel | 🔴 Active |
| Q4 | **CLS AI downtime** — CLS AI down → chatbot mất LLM, knowledge management mất OCR/indexing, search mất kết quả. Ba domain cốt lõi bị ảnh hưởng đồng thời | 2 | 3 | **6** | BE Team | Circuit breaker per domain, graceful degradation (fallback message), SLA contract với CLS AI, health check endpoint CLS AI | Status page, thông báo tenant, runbook CLS AI incident response | 🟡 Watch |
| Q_NEW | **CLS AI API breaking change** — CLS AI thay đổi API contract (endpoint, token format, callback schema) mà không báo trước → 3 domain fail đồng thời | 1 | 3 | **3** | Tech Lead | Provider-agnostic interface (`LLMProvider`, `SearchProvider`) — thay đổi chỉ ở 1 adapter. Versioned API endpoint. SLA contract yêu cầu deprecation notice | Hotfix adapter, dùng pinned API version | 🔴 Critical watch |
| Q5 | Security — JWT leak hoặc RBAC misconfigure | 1 | 3 | **3** | BE1 | Keycloak xử lý toàn bộ auth, OWASP Top 10 audit trước mỗi launch | Revoke token ngay, audit log để trace, hotfix | 🔴 Critical watch |
| Q6 | Performance suy giảm khi nhiều tenant đồng thời | 2 | 3 | **6** | DevOps | Load test 1000 concurrent users trước SaaS launch, p95 < 500ms là DoD | Scale horizontal, cache layer, rate limit tạm | 🟡 Watch |
| Q7 | Chatbot human handoff không hoạt động đúng | 2 | 2 | **4** | BE3 | Test kịch bản escalation đầy đủ, DoD bao gồm handoff E2E test | Disable handoff tạm, show contact info thủ công | 🟡 Watch |

---

## Ma trận rủi ro

```
Impact
  3 │ C4·Q1·Q5·Q_NEW  │  C3·Q2·Q3·Q4·Q6  │  T2·C1
    │                 │                  │
  2 │                 │  T3·T4·Q7        │  T1·T5·C2
    │                 │                  │
  1 │                 │                  │
    └─────────────────┴──────────────────┴──────────
            Thấp(1)          Trung(2)       Cao(3)   ← Xác suất
```

---

## Risk Owners

| Owner | Rủi ro phụ trách |
|-------|-----------------|
| Tech Lead | T1 · C4 · Q_NEW |
| PM/BA | T2 · T4 |
| BE1 | T5 · C2 · Q5 |
| BE3 | T3 · C1 · Q2 · Q3 · Q7 |
| BE Team | Q1 · Q4 |
| DevOps | C3 · Q6 |

---

## Lịch review

| Thời điểm | Hành động |
|-----------|----------|
| Đầu mỗi sprint | Review status tất cả rủi ro Active/Watch |
| Cuối Sprint 4 | Đánh giá lại toàn bộ trước Phase 2 |
| Khi có rủi ro mới | Thêm vào register, assign owner ngay |
