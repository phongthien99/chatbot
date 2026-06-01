---
title: "Release Plan"
weight: 30
---

# Release Plan — SaaS Platform

---

## Tổng quan các release

| Version | Tên | Thời gian | Mục tiêu |
|---------|-----|-----------|---------|
| v0.1 | Internal Demo | Tuần 4 (sau Sprint 1) | Demo cho khách on-premise, thu feedback sớm |
| v0.2 | Early Access | Tuần 6 (sau Sprint 2) | Khách on-premise dùng thử thực tế |
| v1.0 | On-Premise GA | Tuần 10 (sau Sprint 4) | General availability — ship cho khách on-premise |
| v2.0 | SaaS GA | Tuần 18 (sau Sprint 8) | Self-service SaaS public launch |

---

## v0.1 — Internal Demo (Tuần 4)

### Scope

| Domain | Tính năng |
|--------|----------|
| IAM | Đăng nhập · JWT · RBAC |
| Tenant Management | Tạo tenant · Onboarding |
| Chatbot | Hội thoại cơ bản · LLM call · Session |

### Mục tiêu
- Demo cho khách on-premise hiện tại
- Thu feedback về UX chatbot và luồng onboarding
- Không ship production — chỉ demo env

### Go criteria
- [ ] Đăng nhập thành công, JWT có `tenant_id`
- [ ] Tạo tenant < 30s
- [ ] Chatbot trả lời ≤ 3s

---

## v0.2 — Early Access (Tuần 6)

### Scope (cộng thêm so với v0.1)

| Domain | Tính năng |
|--------|----------|
| Knowledge Management | Upload tài liệu · CRUD metadata · 3rd-party storage |
| Search | Proxy layer · Full-text query |
| Chatbot | Enhancement: fallback · Knowledge base query |

### Mục tiêu
- Khách on-premise dùng thử môi trường staging
- Validate luồng upload tài liệu → chatbot trả lời dựa trên tài liệu
- Collect bug từ real usage trước Sprint 3

### Go criteria
- [ ] Upload file ≤ 100MB thành công
- [ ] Search trả kết quả ≤ 500ms
- [ ] Cross-tenant query bị chặn
- [ ] Chatbot dùng được tài liệu đã upload

---

## v1.0 — On-Premise GA (Tuần 10)

### Scope (full Phase 1)

| Domain | Trạng thái |
|--------|-----------|
| IAM | ✅ |
| Tenant Management | ✅ |
| Chatbot | ✅ |
| Knowledge Management | ✅ |
| Search | ✅ |
| Audit Trails | ✅ |
| Admin system | ✅ |
| Observability | ✅ |

### Rollout strategy

```
Tuần 9    → UAT với khách on-premise (10 kịch bản)
Tuần 9    → Load test: 1000 concurrent users, p95 < 500ms
Tuần 9    → Security audit: OWASP Top 10
Tuần 10   → Fix bug từ UAT
Tuần 10   → Final sign-off từ BA + QA
Tuần 10   → ★ Ship On-Premise v1.0
```

### Go / No-go criteria

| Hạng mục | Criteria | Người duyệt |
|---------|---------|------------|
| Bug | 0 Critical · 0 High | QA Lead |
| UAT | 10/10 kịch bản passed | BA + Khách |
| Security | OWASP Top 10 OK | Tech Lead |
| Performance | p95 < 500ms · 1000 concurrent users | DevOps |
| Tenant isolation | 100% test cases passed | BE Team |

### Rollback plan
- Giữ nguyên phiên bản cũ trên server cho đến khi v1.0 ổn định 48h
- Rollback = restart container phiên bản trước, không mất data (DB không migrate backward)
- Backup database trước khi deploy

---

## v2.0 — SaaS GA (Tuần 18)

### Scope (full Phase 2 — cộng thêm so với v1.0)

| Domain | Tính năng mới |
|--------|--------------|
| Subscription & Plan | Free/Pro/Enterprise · Trial 14 ngày · Upgrade/Downgrade |
| Payment | VNPay integration · Tự động charge |
| Billing & Quota | Quota per plan · Invoice · Rate limit |
| Notification | Email · Push · Webhook · Preferences |
| Analytics & Reporting | Usage analytics · Reports · Export |
| Chatbot | RAG · Streaming · Quota-aware · Human handoff |
| Knowledge Management | Tagging · Folder · Auto-index · Version history |
| Search | Relevance tuning · Per-tenant index isolation |
| Admin system | SaaS dashboard: MRR · Churn · Tenant health |

### Rollout strategy

```
Tuần 16   → Beta: mở cho waitlist (limited tenants)
Tuần 17   → Load test: 1000 concurrent users
Tuần 17   → VNPay payment end-to-end test
Tuần 17   → Security audit full platform
Tuần 18   → Fix bug từ beta
Tuần 18   → ★ SaaS v2.0 Public Launch
```

### Go / No-go criteria

| Hạng mục | Criteria | Người duyệt |
|---------|---------|------------|
| Bug | 0 Critical · 0 High | QA Lead |
| Self-service | Signup → trial tự động, không can thiệp tay | BA |
| Payment | VNPay charge thành công end-to-end | BE2 |
| Quota | Free plan bị limit đúng, Pro không bị | BE Team |
| Performance | p95 < 500ms · 1000 concurrent users | DevOps |
| RAG | Accuracy ≥ 80% trên bộ test cases | BE3 |

### Rollback plan
- Blue/Green deployment: giữ v1.0 environment sẵn sàng
- Nếu critical bug trong 24h đầu: route traffic về v1.0
- Data migration script có bản reverse
- Payment: nếu VNPay lỗi → tắt payment, giữ nguyên subscription hiện tại, thông báo user

---

## Deployment checklist

### Pre-deploy (mỗi release)
- [ ] Tất cả test pass (unit + integration + E2E)
- [ ] Tenant isolation test 100% pass
- [ ] Database migration script reviewed và tested trên staging
- [ ] Backup database production
- [ ] Notify team qua Slack/channel trước 30 phút
- [ ] Monitoring dashboard mở sẵn

### Post-deploy (mỗi release)
- [ ] Smoke test các luồng chính: login → chatbot → upload → search
- [ ] Check error rate trên Observability (≤ 0.1%)
- [ ] Check latency p95 (< 500ms)
- [ ] Confirm với QA sau 30 phút
- [ ] Gửi release notes cho stakeholders

---

## Release notes template

```
## [vX.Y] — YYYY-MM-DD

### Tính năng mới
- ...

### Cải thiện
- ...

### Bug fixes
- ...

### Breaking changes
- ...

### Upgrade guide (nếu có)
- ...
```
