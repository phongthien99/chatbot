---
title: "Sprint Plan"
weight: 50
---

# Sprint Plan — On-Premise First → SaaS
## Team: 3 BE · 3 FE · 2 Tester · 2 BA · Sprint = 2 tuần

---

## Cấu trúc Team

| Role | Thành viên | Phụ trách |
|------|-----------|----------|
| **BE1** | Dev1 | IAM, Audit, Subscription |
| **BE2** | Dev2 | Tenant, Admin, Config |
| **BE3** | Dev3 | Chatbot, Search, Notification |
| **FE1** | Dev4 | IAM UI, Subscription UI |
| **FE2** | Dev5 | Tenant UI, Admin UI |
| **FE3** | Dev6 | Chatbot UI, Search UI |
| **QA** | Tester1, Tester2 | Test plan, Execution |
| **BA** | BA1, BA2 | Requirements, Stories, Mockups, AC |

---

## Open-source giảm code

| Thay vì tự build | Dùng | Tiết kiệm |
|-----------------|------|----------|
| Auth + Token + RBAC Service | **Keycloak** | ~3 services |
| API Gateway + Rate Limit | **Traefik** | ~2 services |

---

## Đề xuất Resource — Infra team cung cấp

| Resource | Dùng cho | Cần từ |
|----------|---------|--------|
| Keycloak | IAM | Sprint 0 |
| Traefik | API Gateway | Sprint 0 |
| MongoDB | User, Tenant, Audit | Sprint 1 |
| Redis | Session cache | Sprint 1 |
| Kafka | Event Bus | Sprint 1 |
| MinIO | Document Storage | Sprint 2 |

---

# PHASE 1 — On-Premise (Sprint 0–4 · 10 tuần)

> On-premise không cần Subscription/Payment. Quản lý license bằng key đơn giản, invoice thủ công.

---

## Sprint 0 — Setup (Tuần 1–2)

**Goal:** Môi trường sẵn sàng, Keycloak + Traefik cấu hình xong

| Who | Task |
|-----|------|
| BE1 | Cấu hình Keycloak: realm, clients, roles, Protocol Mapper `tenant_id` |
| BE2 | Cấu hình Traefik: routing, JWT middleware |
| BE3 | Setup monorepo, CI/CD pipeline |
| FE1 | Setup Next.js, component library |
| FE2 | Design system, shared components |
| FE3 | State management, API client, auth guard |
| BA1 | Stories Sprint 1 — IAM + Tenant + Chatbot |
| BA2 | Mockup: Login, Onboarding wizard, Chat UI |
| Tester1 | Test Strategy, framework setup |
| Tester2 | Test data plan |

**Definition of Done:**
- [ ] Keycloak: login → JWT có `tenant_id` claim
- [ ] Traefik: request không có JWT → 401
- [ ] CI/CD pipeline xanh

---

## Sprint 1 — IAM + Tenant + Chatbot Core (Tuần 3–4)

**Goal:** 3 domain ưu tiên chạy song song

```
BE1  ──── User Service (IAM)      ────►
BE2  ──── Tenant Management       ────►
BE3  ──── Chatbot Core            ────►
FE1  ──── IAM UI                  ────►
FE2  ──── Tenant UI               ────►
FE3  ──── Chat UI                 ────►
```

#### BE1 — User Service (Go + MongoDB)
| Task | SP |
|------|----|
| CRUD profile, avatar, bio, timezone | 8 |
| Preference Service: theme, language | 5 |
| Sync Keycloak events → User Service | 5 |
| Internal API: lookup user theo keycloak_id | 3 |
| **Total** | **21** |

#### BE2 — Tenant Management (Java + MongoDB)
| Task | SP |
|------|----|
| Tenant Service: CRUD tenant, metadata, lifecycle | 8 |
| Onboarding Service: provisioning workflow tự động | 8 |
| Isolation Service: enforce tenant_id trên mọi query | 8 |
| **Total** | **24** |

#### BE3 — Chatbot Core
| Task | SP |
|------|----|
| Chatbot Service: session management, conversation routing | 8 |
| NLP Service: intent detection (LLM API) | 8 |
| Session Service: context, TTL, tenant isolation | 5 |
| **Total** | **21** |

#### FE1 — IAM UI
| Task | SP |
|------|----|
| Profile page, avatar upload | 5 |
| Preference settings | 3 |
| **Total** | **8** |

#### FE2 — Tenant UI
| Task | SP |
|------|----|
| Onboarding wizard | 5 |
| Tenant settings page | 3 |
| **Total** | **8** |

#### FE3 — Chat UI
| Task | SP |
|------|----|
| Chat UI: bubble, typing indicator, session list | 8 |
| **Total** | **8** |

#### BA → chuẩn bị Sprint 2
| Task | Output |
|------|--------|
| BA1: Stories Sprint 2 — Document + Search + Chatbot Enh | 30+ stories, AC |
| BA2: Mockup Document UI, Search UI | Figma |

#### Tester
| Task |
|------|
| Tester1: Test Keycloak flows |
| Tester2: Test User Service, Tenant isolation, Chatbot basic |

**Definition of Done:**
- [ ] Login → profile tự tạo
- [ ] Tạo tenant → provisioning < 30s
- [ ] Cross-tenant query bị chặn
- [ ] Chatbot trả lời ≤ 3s

---

## Sprint 2 — Document + Search + Chatbot Enhancement (Tuần 5–6)

**Goal:** Core product features song song

```
BE1  ──── Document Management     ────►
BE2  ──── Search Proxy          ────►
BE3  ──── Chatbot Enhancement     ────►
FE1  ──── Document UI             ────►
FE2  ──── Search UI               ────►
FE3  ──── Chatbot Enhancement UI  ────►
```

#### BE1 — Document Management
| Task | SP |
|------|----|
| Document Service: CRUD, metadata, ACL theo tenant | 8 |
| Storage Service: upload/download MinIO | 5 |
| Version Service: lưu version, rollback | 8 |
| **Total** | **21** |

#### BE2 — Search Proxy
| Task | SP |
|------|----|
| Search Proxy: tự build, gọi cls AI API, chuẩn hoá request/response | 8 |
| Indexer: auto-index Document | 5 |
| Index isolation per tenant | 5 |
| **Total** | **18** |

#### BE3 — Chatbot Enhancement
| Task | SP |
|------|----|
| Fallback handler | 5 |
| Human handoff: escalate sang agent | 8 |
| Knowledge base: tìm trong Document để trả lời | 5 |
| **Total** | **18** |

#### FE1 — Document UI
| Task | SP |
|------|----|
| Document list, upload, viewer, version history | 8 |
| **Total** | **8** |

#### FE2 — Search UI
| Task | SP |
|------|----|
| Search bar, results, highlight, filter | 5 |
| **Total** | **5** |

#### FE3 — Chatbot Enhancement UI
| Task | SP |
|------|----|
| Handoff UI, escalation status | 5 |
| **Total** | **5** |

#### BA → chuẩn bị Sprint 3
| Task | Output |
|------|--------|
| BA1: Stories Sprint 3 — Admin + Audit | 25+ stories, AC |
| BA2: UAT scenarios (10 kịch bản) | UAT plan |

#### Tester
| Task |
|------|
| Tester1: Regression Sprint 1 |
| Tester2: Test Document, Search, Chatbot Enhancement |

**Definition of Done:**
- [ ] Upload ≤ 100MB, rollback đúng
- [ ] Search ≤ 500ms, cross-tenant isolation
- [ ] Chatbot fallback không để trống
- [ ] Sprint 1 — 0 critical bug

---

## Sprint 3 — Admin + Audit + Observability (Tuần 7–8)

**Goal:** Operator vận hành được platform, system monitoring đầy đủ

```
BE1  ──── Audit Log               ────►
BE2  ──── Admin Portal (Node.js)  ────►
BE3  ──── Observability           ────►
FE1  ──── Audit UI                ────►
FE2  ──── Admin UI                ────►
FE3  ──── Bug fix + polish        ────►
```

#### BE1 — Audit Log
| Task | SP |
|------|----|
| Audit Service: thu thập user action event | 8 |
| Log Store: immutable append-only | 5 |
| Query API: filter theo user/tenant/action/time | 5 |
| **Total** | **18** |

#### BE2 — Admin Portal (Node.js)
| Task | SP |
|------|----|
| Dashboard metrics API | 5 |
| User Management: lock/unlock/reset/impersonate xuyên tenant | 8 |
| Config Service: global config, override per tenant | 5 |
| Feature Flag Service: bật/tắt theo tenant/user/% | 5 |
| **Total** | **23** |

#### BE3 — Observability
| Task | SP |
|------|----|
| OpenTelemetry → Jaeger (tracing) | 5 |
| Prometheus metrics + Grafana dashboards | 5 |
| Alerting rules (service down, high latency) | 3 |
| **Total** | **13** |

#### FE1 — Audit UI
| Task | SP |
|------|----|
| Audit log viewer: table, filter, export CSV | 5 |
| **Total** | **5** |

#### FE2 — Admin UI
| Task | SP |
|------|----|
| Admin Dashboard, User Management UI | 8 |
| Config UI, Feature Flag UI | 5 |
| **Total** | **13** |

#### FE3 — Bug fix + Polish
| Task | SP |
|------|----|
| Bug fixes Sprint 1-2 backlog | 8 |
| UX polish: loading, empty states, error messages | 5 |
| **Total** | **13** |

#### Tester
| Task |
|------|
| Tester1: Regression Sprint 2 |
| Tester2: Test Admin, Audit, UAT execution |

**Definition of Done:**
- [ ] Admin dashboard real-time ≤ 30s
- [ ] Lock user → logout ngay
- [ ] Audit log immutable
- [ ] Sprint 2 — 0 critical bug

---

## Sprint 4 — Stabilization → On-Premise Launch (Tuần 9–10)

**Goal:** On-Premise v1.0 release-ready

| Who | Task | SP |
|-----|------|----|
| All BE | Bug fixes từ UAT + regression | 12 |
| All BE | Security hardening (CORS, CSP, input validation) | 8 |
| All FE | Bug fixes + responsive | 8 |
| Tester | Load test: 1000 concurrent users, p95 < 500ms | 5 |
| Tester | E2E regression toàn bộ | 5 |
| BE2 | Backup & restore script | 3 |
| BA | Deployment guide, release notes | 3 |
| **Total** | | **~44 SP** |

**Launch Criteria:**
- [ ] 0 Critical, 0 High bug
- [ ] UAT: 10/10 kịch bản passed
- [ ] Security: OWASP Top 10 OK
- [ ] **→ On-Premise v1.0 LAUNCH**

---

# PHASE 2 — SaaS (Sprint 5–8 · 8 tuần)

> Bổ sung lớp monetization + self-service lên trên nền on-premise đã ổn định.

---

## Sprint 5 — Subscription + Payment + Notification (Tuần 11–12)

> Notification là **cross-domain shared service** — build cùng lúc với Subscription/Payment vì các domain này cần gửi thông báo ngay.

```
BE1  ──── Subscription & Plan     ────►
BE2  ──── Payment & Billing       ────►
BE3  ──── Notification (cross-domain) ──►   ← shared, không phải domain riêng
FE1  ──── Plan selection UI       ────►
FE2  ──── Payment UI              ────►
FE3  ──── Notification settings UI ───►
```

| BE1 | Plan Service, Trial Service, Upgrade Service | 18 SP |
|-----|---------------------------------------------|-------|
| BE2 | Payment Gateway, Billing, Invoice | 18 SP |
| BE3 | Email Service, Webhook Service, Notification router | 18 SP |

**Definition of Done:**
- [ ] Trial 14 ngày → tự hết hạn
- [ ] Thanh toán Stripe thành công → subscription active
- [ ] Invoice gửi tự động qua email (Notification cross-domain)

---

## Sprint 6 — Self-service Onboarding + Rate Limit per Plan (Tuần 13–14)

```
BE1  ──── Self-service signup flow ────►
BE2  ──── Rate limit per plan tier ────►
BE3  ──── Quota enforcement       ────►
FE1  ──── Signup + onboarding UI  ────►
FE2  ──── Subscription status UI  ────►
FE3  ──── In-app notification     ────►
```

**Definition of Done:**
- [ ] User tự signup → trial tự động → không cần can thiệp tay
- [ ] Free plan bị rate limit đúng, Pro không bị
- [ ] Quota vượt → block + notify user

---

## Sprint 7 — Analytics + SaaS Admin (Tuần 15–16)

```
BE1  ──── Analytics Service       ────►
BE2  ──── SaaS Admin dashboard    ────►
BE3  ──── Report + Export         ────►
```

**Definition of Done:**
- [ ] SaaS admin thấy MRR, churn, tenant health
- [ ] Tenant admin thấy usage analytics của team mình

---

## Sprint 8 — Stabilization → SaaS Launch (Tuần 17–18)

| Task | SP |
|------|----|
| Bug fixes + regression | 15 |
| Load test: 1000 concurrent users | 5 |
| Security audit | 5 |
| VNPay / MoMo integration | 8 |
| **→ SaaS v1.0 LAUNCH** | |

---

## Timeline tổng quan

```
── PHASE 1: ON-PREMISE ──────────────────────────────────
Tuần 1–2    Sprint 0    Setup
            ┌──────────────────────────────┐
Tuần 3–4    Sprint 1    │ IAM  │ Tenant │ Chatbot Core │
            └──────────────────────────────┘
            ┌──────────────────────────────┐
Tuần 5–6    Sprint 2    │ Doc  │ Search │ Chatbot Enh  │
            └──────────────────────────────┘
            ┌──────────────────────────────┐
Tuần 7–8    Sprint 3    │ Audit│ Admin  │ Observ.      │
            └──────────────────────────────┘
Tuần 9–10   Sprint 4    Stabilization → ★ On-Premise v1.0

── PHASE 2: SAAS ────────────────────────────────────────
Tuần 11–12  Sprint 5    Subscription + Payment + Notification
Tuần 13–14  Sprint 6    Self-service + Rate Limit per Plan
Tuần 15–16  Sprint 7    Analytics + SaaS Admin
Tuần 17–18  Sprint 8    Stabilization → ★ SaaS v1.0
```

---

## Risk Register

| Rủi ro | Xác suất | Impact | Giảm thiểu |
|--------|---------|--------|-----------|
| Dependency block giữa track song song | Cao | Trung bình | Dùng mock/stub, integrate cuối sprint |
| Tenant isolation bug → data leak | Thấp | Rất cao | Bắt buộc filter tenant_id ở repo layer |
| Chatbot LLM latency cao | Cao | Cao | Timeout + fallback, async |
| Phase 2 scope creep | Cao | Cao | Freeze scope Phase 2 trước Sprint 5 |
