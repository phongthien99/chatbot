---
title: "Product Roadmap"
weight: 20
---

# Product Roadmap — SaaS Platform

---

## Vision

> Nền tảng SaaS tích hợp Chatbot AI, quản lý tri thức và tìm kiếm thông minh — giúp doanh nghiệp tự động hóa hỗ trợ nội bộ và khai thác hiệu quả tài liệu tổ chức.

---

## OKRs

### Phase 1 — On-Premise (Q2 2026)

| Objective | Key Results |
|-----------|------------|
| Deliver sản phẩm core cho khách on-premise | KR1: On-Premise v1.0 launch tuần 10 · KR2: UAT 10/10 passed · KR3: 0 critical bug |
| Platform ổn định và vận hành được | KR1: Uptime ≥ 99.5% · KR2: Operator vận hành không cần dev support · KR3: Alert tự động khi có sự cố |
| Khách hàng on-premise dùng được ngay | KR1: Onboarding < 30 phút · KR2: Chatbot trả lời ≤ 3s · KR3: Search latency p95 < 500ms |

### Phase 2 — SaaS (Q3 2026)

| Objective | Key Results |
|-----------|------------|
| Mở kênh doanh thu tự động | KR1: Self-signup → trial tự động · KR2: First paying SaaS customer tuần 14 · KR3: Payment VNPay hoạt động |
| Nâng cao chất lượng sản phẩm | KR1: Chatbot RAG accuracy ≥ 80% · KR2: Streaming response < 1s first token · KR3: p95 < 500ms toàn bộ endpoints |
| Scale lên nhiều tenant | KR1: 1000 concurrent users · KR2: Per-tenant quota enforcement · KR3: Cost per tenant có thể đo được |

---

## Roadmap theo Phase

### Phase 1 — On-Premise (Tuần 1–10)

```
Tuần 1–2   │ Sprint 0  │ Setup: Keycloak · Traefik · CI/CD · Monorepo
Tuần 3–4   │ Sprint 1  │ IAM · Tenant Management · Chatbot Core
           │           │ ↳ Demo nội bộ cho khách on-premise cuối sprint
Tuần 5–6   │ Sprint 2  │ Knowledge Management · Search · Chatbot Enhancement
           │           │ ↳ First real value: Chatbot + Tài liệu dùng được
Tuần 7–8   │ Sprint 3  │ Audit Trails · Admin system · Observability
           │           │ ↳ Platform operator-ready
Tuần 9–10  │ Sprint 4  │ Stabilization · UAT · Security audit
           │           │ ↳ ★ On-Premise v1.0 LAUNCH
```

### Phase 2 — SaaS (Tuần 11–18)

```
Tuần 11–12 │ Sprint 5  │ [Monetization] Subscription · Payment (VNPay) · Notification
           │           │ [Product]      Chatbot: RAG · Streaming response
Tuần 13–14 │ Sprint 6  │ [Monetization] Billing & Quota · Self-service signup · Rate limit per plan
           │           │ [Product]      Knowledge Management: Tagging · Auto-index → Search
Tuần 15–16 │ Sprint 7  │ [Monetization] Analytics & Reporting · SaaS Admin dashboard
           │           │ [Product]      Search: Relevance tuning · Per-tenant index
Tuần 17–18 │ Sprint 8  │ Stabilization · Load test · VNPay hardening
           │           │ ↳ ★ SaaS v1.0 LAUNCH
```

---

## Feature Map theo Domain

### ⟂ Cross-domain

| Domain | Phase 1 | Phase 2 |
|--------|---------|---------|
| IAM | ✅ Keycloak · User Service · RBAC | — |
| Tenant Management | ✅ CRUD · Onboarding · Isolation | — |
| Audit Trails | ✅ Collect · Query · Immutable store | — |
| Notification | — | ✅ Email · Push · Webhook · Preferences |
| Billing & Quota | — | ✅ Billing · Quota · Invoice |
| Subscription & Plan | — | ✅ Free/Pro/Enterprise · Trial · Upgrade |
| Payment | — | ✅ VNPay integration |
| Analytics & Reporting | — | ✅ Events · Reports · Export |

### 🚀 Product Domain

| Domain | Phase 1 | Phase 2 |
|--------|---------|---------|
| Chatbot | ✅ Core: hội thoại · session · LLM call | ✅ RAG · Streaming · Quota-aware · Human handoff |
| Knowledge Management | ✅ CRUD metadata · 3rd-party storage | ✅ Tagging · Folder · Auto-index · Version history |
| Search | ✅ Proxy layer · Basic query | ✅ Relevance tuning · Per-tenant isolation |

### ⚙️ Operator

| Domain | Phase 1 | Phase 2 |
|--------|---------|---------|
| Admin system | ✅ Portal · User Mgmt · Config · Feature Flag | ✅ SaaS dashboard: MRR · Churn · Tenant health |
| Observability | ✅ Tracing · Metrics · Logging · Alerting | — |

---

## Backlog (Ngoài scope hiện tại)

| Feature | Ưu tiên | Trigger để làm |
|---------|---------|---------------|
| Human handoff (Live chat) | Trung bình | Phase 2 Sprint 8 |
| Mobile app | Thấp | Sau khi web SaaS ổn định |
| Multi-language chatbot | Trung bình | Khi có nhu cầu từ khách |
