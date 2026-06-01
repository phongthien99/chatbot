# Kiến trúc Phân tách Domain — SaaS Platform

## Danh sách Domain

| Domain | Group | Services bên trong |
|--------|-------|-------------------|
| IAM | ⟂ Cross-domain | Keycloak, User Service |
| Payment | ⟂ Cross-domain | Payment, Gateway |
| Billing & Quota | ⟂ Cross-domain | Billing, Quota, Invoice |
| Subscription & Plan | ⟂ Cross-domain | Subscription Service |
| Notification | ⟂ Cross-domain | Email, Push, Webhook |
| Analytics & Reporting | ⟂ Cross-domain | Analytics, Report, Export |
| Tenant Management | ⟂ Cross-domain | Tenant, Onboarding, Isolation |
| Audit Trails | ⟂ Cross-domain | Audit Service |
| Chatbot | 🚀 Product Domain | Chatbot Service |
| Knowledge Management | 🚀 Product Domain | Document Service (meta) |
| Search | 🚀 Product Domain | Search Proxy |
| Admin system | ⚙️ Operator | Admin Portal, User Mgmt, Config, Feature Flag |
| Observability | ⚙️ Operator | Tracing, Metrics, Logging, Alerting |

---

## Biểu đồ phân tách Domain

```mermaid
graph TB
    subgraph PRODUCT["🚀 Product Domain"]
        CHATBOT["Chatbot\n(Chatbot Service)"]
        DOCMGMT["Knowledge Management\n(meta → 3rd party storage)"]
        SEARCH["Search\n(Proxy → 3rd party)"]
    end

    subgraph CROSS["⟂ Cross-domain"]
        IAM["IAM\n(Keycloak · User Service)"]
        SUBSCRIPTION["Subscription & Plan"]
        BILLING["Billing & Quota"]
        PAYMENT["Payment"]
        TENANT["Tenant Management"]
        NOTIFY["Notification"]
        ANALYTICS["Analytics & Reporting"]
        AUDIT["Audit Trails"]

        BILLING --> NOTIFY
        IAM --> NOTIFY
        SUBSCRIPTION --> NOTIFY
    end

    subgraph OPS["⚙️ Operator"]
        ADMIN["Admin system"]
        INFRA["Observability"]
    end

    IAM --> PRODUCT
    IAM --> TENANT
    TENANT --> PRODUCT
    SUBSCRIPTION --> BILLING
    BILLING --> PAYMENT
    PRODUCT --> BILLING

    PRODUCT --> NOTIFY
    PRODUCT --> ANALYTICS
    PRODUCT --> AUDIT
    BILLING --> AUDIT
    IAM --> AUDIT

    ADMIN --> CROSS
    INFRA -.->|scrape| PRODUCT
    INFRA -.->|scrape| CROSS
```

---

## Chi tiết từng Domain

---

### ⟂ Cross-domain

> Các domain được nhiều domain khác phụ thuộc vào — không thuộc riêng về một feature nào.

#### IAM
> Mọi request đều phải qua xác thực và phân quyền trước khi đến domain nghiệp vụ.
> **Tech stack:** Keycloak · Golang · MongoDB

| Component | Trách nhiệm |
|-----------|-------------|
| Keycloak | Đăng nhập/đăng xuất, phát hành và xác thực JWT, quản lý session, RBAC theo role, đăng nhập qua Google/GitHub, quản lý realm và client |
| User Service | Lưu profile mở rộng (avatar, bio, timezone), tùy chọn cá nhân (theme, ngôn ngữ, thông báo), metadata theo tenant, API tra cứu user cho các service khác, đồng bộ trạng thái từ Keycloak |

#### Payment
> Cần PCI-DSS compliance

| Service | Trách nhiệm |
|---------|-------------|
| Payment Service | Xử lý giao dịch thanh toán |
| Gateway Service | Tích hợp Stripe/VNPay/MoMo |

#### Billing & Quota
> Mọi tính năng đều bị kiểm tra quota trước khi thực thi

| Service | Trách nhiệm |
|---------|-------------|
| Billing Service | Tính phí theo chu kỳ |
| Quota Service | Theo dõi và giới hạn lượng dùng |
| Invoice Service | Xuất hóa đơn, lịch sử thanh toán |

#### Subscription & Plan
> Lifecycle: trial → active → cancel

| Service | Trách nhiệm |
|---------|-------------|
| Subscription Service | Định nghĩa gói (Free/Pro/Enterprise), trial lifecycle, nâng/hạ plan, proration |

#### Notification
> Mọi domain đều gửi thông báo ra ngoài khi có sự kiện nghiệp vụ quan trọng

| Service | Trách nhiệm |
|---------|-------------|
| Email Service | Gửi email transactional (verify, reset, invoice…) |
| Push Service | In-app notification |
| Webhook Service | Gọi callback URL khi có sự kiện, retry khi fail |

#### Analytics & Reporting
> Mọi product feature đều emit event vào Analytics để đo lường và báo cáo

| Service | Trách nhiệm |
|---------|-------------|
| Analytics Service | Thu thập và xử lý event analytics |
| Report Service | Tổng hợp báo cáo định kỳ |
| Export Service | Xuất dữ liệu CSV/PDF/Excel |

#### Tenant Management
> Người dùng thuộc tenant — mọi domain đều cần biết context tenant

| Service | Trách nhiệm |
|---------|-------------|
| Tenant Service | CRUD tenant, metadata tổ chức |
| Onboarding Service | Luồng setup ban đầu cho tenant mới |

#### Audit Trails
> Người dùng có thể xem lịch sử hành động của chính mình — mọi domain đều ghi audit

| Service | Trách nhiệm |
|---------|-------------|
| Audit Service | Thu thập user action event từ các domain |

---

### 🚀 Product Domain

#### Chatbot
> Không tự build NLP — tích hợp LLM provider bên thứ 3 (OpenAI, Anthropic, Gemini…)

| Service | Trách nhiệm |
|---------|-------------|
| Chatbot Service | Điều phối hội thoại, gọi LLM provider, xử lý response, lưu lịch sử hội thoại và context theo session |

#### Knowledge Management
> Meta service — quản lý metadata tài liệu, không tự lưu file. Tích hợp 3rd-party storage (S3, Google Drive, Dropbox…) để lưu trữ thực tế.

| Service | Trách nhiệm |
|---------|-------------|
| Document Service | CRUD metadata tài liệu (tên, loại, owner, tags, link), điều phối upload/download qua 3rd-party storage |

#### Search
> Proxy layer thuần túy — không tự build engine, tích hợp với nền tảng tìm kiếm bên thứ 3 (Elasticsearch, Algolia, Meilisearch…)

| Service | Trách nhiệm |
|---------|-------------|
| Search Proxy | Nhận query từ các domain, forward đến 3rd-party search platform, chuẩn hóa response trả về |

---

### ⚙️ Operator

#### Admin system
> Màn hình quản trị dành cho internal operator/super-admin — vận hành toàn bộ platform

| Service | Trách nhiệm |
|---------|-------------|
| Admin Portal Service | Dashboard tổng quan: số tenant, revenue, usage, health |
| User Management Service | Xem/khóa/reset user bất kỳ tenant, impersonation |
| Config Service | Cấu hình hệ thống toàn cục (rate limit, plan limits) |
| Feature Flag Service | Bật/tắt tính năng theo tenant/user/percentage rollout |

#### Observability
> Scrape metrics/traces/logs từ tất cả service, phục vụ engineering & ops

| Service | Trách nhiệm |
|---------|-------------|
| Tracing Service | Distributed tracing end-to-end (OpenTelemetry/Jaeger) |
| Metrics Service | Thu thập metrics hệ thống (Prometheus/VictoriaMetrics) |
| Logging Service | Thu thập và tổng hợp log tập trung (Loki/ELK) |
| Alerting Service | Cảnh báo ngưỡng, on-call routing (Alertmanager/PagerDuty) |

---

## Đánh giá MVP & Minimum Marketable Feature

### MVP — Minimum Viable Product

> Mục tiêu: đủ để khách hàng on-premise dùng được và validate product có giải quyết đúng vấn đề không.

| Domain | Vai trò trong MVP |
|--------|------------------|
| IAM | Bắt buộc — không có auth không dùng được |
| Tenant Management | Bắt buộc — mỗi khách là 1 tenant riêng |
| Chatbot | **Core value** — lý do khách mua sản phẩm |
| Knowledge Management | Bắt buộc — chatbot cần tài liệu để trả lời |
| Search | Bắt buộc — user cần tìm được tài liệu |
| Admin system | Bắt buộc — operator cần vận hành |
| Audit Trails | Bắt buộc — khách enterprise yêu cầu traceability |
| Observability | Bắt buộc — team cần monitor production |

> **MVP = Phase 1 · On-Premise v1.0**
> Đã có khách hàng thực tế → MVP đang được validate trong thực tế.

---

### MMF — Minimum Marketable Feature

> Tập hợp tính năng tối thiểu có thể **đóng gói, marketing và bán** cho từng segment.

#### MMF 1 — On-Premise Enterprise

> Bán cho doanh nghiệp cần kiểm soát data, deploy nội bộ

| Feature | Domain | Mô tả |
|---------|--------|-------|
| Chatbot tích hợp LLM | Chatbot | Hỏi đáp tự động, tích hợp tài liệu nội bộ |
| Quản lý tài liệu | Knowledge Management | Upload, tìm kiếm, phân quyền theo tenant |
| Multi-tenant isolation | Tenant Management | Nhiều phòng ban / đơn vị trên cùng hệ thống |
| Phân quyền RBAC | IAM | Kiểm soát ai được làm gì |
| Audit trail | Audit Trails | Lịch sử thao tác cho compliance |
| Admin portal | Admin system | Vận hành, cấu hình, feature flag |

**Cách bán:** License key · Invoice thủ công · Deploy tại chỗ

---

#### MMF 2 — SaaS Self-service

> Bán cho SMB/startup muốn dùng ngay, không cần IT setup

| Feature | Domain | Mô tả |
|---------|--------|-------|
| Tự đăng ký + trial 14 ngày | Subscription & Plan | Signup → dùng ngay, không cần sales |
| Gói Free / Pro / Enterprise | Subscription & Plan | Tự nâng cấp khi cần |
| Thanh toán tự động | Payment + Billing | Stripe / VNPay / MoMo |
| Quota theo plan | Billing & Quota | Free bị giới hạn, Pro không |
| Chatbot RAG | Chatbot | Trả lời dựa trên tài liệu của tenant |
| Streaming response | Chatbot | UX mượt mà, token-by-token |
| Thông báo tự động | Notification | Invoice, trial sắp hết, quota cảnh báo |
| Analytics usage | Analytics & Reporting | Tenant tự xem usage của mình |

**Cách bán:** Self-service · Credit card · Monthly/Annual subscription

---

### Khoảng cách MVP → MMF

| Gap | Cần làm | Phase |
|-----|---------|-------|
| Chatbot chưa có RAG | Tích hợp Search vào Chatbot pipeline | Phase 2 Sprint 5 |
| Không có self-service signup | Subscription & Plan + onboarding flow | Phase 2 Sprint 6 |
| Không có payment | Payment + Billing & Quota | Phase 2 Sprint 5–6 |
| Không có analytics cho tenant | Analytics & Reporting | Phase 2 Sprint 7 |
| Notification chưa có | Email/Push/Webhook service | Phase 2 Sprint 5 |

---

## Mốc chiến lược phát triển

> Chiến lược: **On-Premise trước → SaaS sau**
> On-premise không cần Subscription/Payment — chạy ổn định trước, bổ sung monetization sau.

---

### Tổng quan 2 phase

```
PHASE 1 — ON-PREMISE (10 tuần · Sprint 0–4)
  → Mục tiêu: platform chạy được, operator vận hành được
  → Launch: On-Premise v1.0

PHASE 2 — SAAS (8 tuần · Sprint 5–8)
  → Mục tiêu 1 (monetization): self-service, subscription, payment, analytics
  → Mục tiêu 2 (product):      cải thiện chất lượng sản phẩm song song
  → Launch: SaaS v1.0
```

---

### Domain theo phase

| Domain | Group | Phase |
|--------|-------|-------|
| IAM | ⟂ Cross-domain | 🔵 Phase 1 |
| Tenant Management | ⟂ Cross-domain | 🔵 Phase 1 |
| Audit Trails | ⟂ Cross-domain | 🔵 Phase 1 |
| Chatbot | 🚀 Product | 🔵 Phase 1 |
| Knowledge Management | 🚀 Product | 🔵 Phase 1 |
| Search | 🚀 Product | 🔵 Phase 1 |
| Admin system | ⚙️ Operator | 🔵 Phase 1 |
| Observability | ⚙️ Operator | 🔵 Phase 1 |
| Subscription & Plan | ⟂ Cross-domain | 🟣 Phase 2 |
| Payment | ⟂ Cross-domain | 🟣 Phase 2 |
| Billing & Quota | ⟂ Cross-domain | 🟣 Phase 2 |
| Notification | ⟂ Cross-domain | 🟣 Phase 2 |
| Analytics & Reporting | ⟂ Cross-domain | 🟣 Phase 2 |

---

### Timeline

```
PHASE 1 — ON-PREMISE ─────────────────────────────────────
Tuần 1–2   Sprint 0   Setup: Keycloak · Traefik · CI/CD
Tuần 3–4   Sprint 1   IAM · Tenant Management · Chatbot Core
Tuần 5–6   Sprint 2   Knowledge Management · Search · Chatbot Enhancement
Tuần 7–8   Sprint 3   Audit Trails · Admin system · Observability
Tuần 9–10  Sprint 4   Stabilization → ★ On-Premise v1.0

PHASE 2 — SAAS ────────────────────────────────────────────
              [Monetization track]           [Product improve track]
Tuần 11–12  Subscription · Payment ──────── Chatbot: RAG, streaming response
Tuần 13–14  Billing & Quota · Self-service ─ Knowledge Management: tagging, versioning
Tuần 15–16  Analytics · SaaS Admin ─────── Search: relevance tuning, per-tenant index
Tuần 17–18  Stabilization ──────────────── → ★ SaaS v1.0
```

---

### Mục tiêu cải thiện sản phẩm — Phase 2

| Sprint | Domain | Cải thiện |
|--------|--------|-----------|
| Sprint 5 | **Chatbot** | RAG — query Knowledge Management/Search trước khi gọi LLM để trả lời dựa trên tài liệu của tenant |
| Sprint 5 | **Chatbot** | Streaming response — trả lời token-by-token thay vì chờ toàn bộ |
| Sprint 5 | **Notification** | Notification preferences — user tự chọn kênh nhận (email / push / webhook) |
| Sprint 6 | **Knowledge Management** | Tagging & folder — tổ chức tài liệu theo nhãn và thư mục |
| Sprint 6 | **Knowledge Management** | Auto-index sang Search khi document được tạo/cập nhật |
| Sprint 6 | **Chatbot** | Quota-aware — hiển thị usage còn lại, cảnh báo khi gần hết |
| Sprint 7 | **Search** | Relevance tuning — cải thiện thuật toán ranking theo tenant |
| Sprint 7 | **Search** | Per-tenant index isolation — mỗi tenant có index riêng, không lẫn dữ liệu |
| Sprint 7 | **Knowledge Management** | Version history UI — xem và khôi phục phiên bản cũ |
| Sprint 8 | **Chatbot** | Human handoff — escalate sang agent người thật khi bot không xử lý được |
| Sprint 8 | **All Product** | Performance tuning — p95 < 500ms cho toàn bộ product endpoints |

---

### Launch criteria

| Milestone | Criteria |
|-----------|---------|
| **On-Premise v1.0** | 0 critical bug · UAT 10/10 passed · OWASP Top 10 OK |
| **SaaS v1.0** | Self-signup → trial tự động · Quota enforcement · Load test 1000 concurrent users |

---

## Đánh giá thời gian thực hiện

| Phase | Thời gian | Sprint | Đầu ra |
|-------|-----------|--------|--------|
| Phase 1 — On-Premise | 10 tuần | Sprint 0–4 | On-Premise v1.0 |
| Phase 2 — SaaS | 8 tuần | Sprint 5–8 | SaaS v1.0 |
| **Tổng** | **18 tuần (~4.5 tháng)** | | |

### Phân bổ thời gian theo domain

| Domain | Ước tính | Sprint |
|--------|---------|--------|
| IAM + User Service | 2 tuần | Sprint 1 |
| Tenant Management | 2 tuần | Sprint 1 |
| Chatbot Core | 2 tuần | Sprint 1 |
| Knowledge Management | 2 tuần | Sprint 2 |
| Search (proxy) | 2 tuần | Sprint 2 |
| Audit Trails | 2 tuần | Sprint 3 |
| Admin system | 2 tuần | Sprint 3 |
| Observability | 2 tuần | Sprint 3 |
| Subscription & Plan | 2 tuần | Sprint 5 |
| Payment | 2 tuần | Sprint 5 |
| Notification | 2 tuần | Sprint 5 |
| Billing & Quota | 2 tuần | Sprint 6 |
| Analytics & Reporting | 2 tuần | Sprint 7 |

> Các domain chạy **song song** theo track BE1/BE2/BE3 — thời gian thực tế ngắn hơn tổng cộng.

---

## Đánh giá khả thi

### Khả thi về kỹ thuật

| Yếu tố | Đánh giá |
|--------|---------|
| Dùng Keycloak thay vì tự build auth | ✅ Giảm đáng kể complexity — đã battle-tested |
| Chatbot tích hợp LLM provider | ✅ API đơn giản, không cần ML expertise |
| Search là proxy layer | ✅ Không cần xây dựng search engine — giảm 60% công việc |
| Knowledge Management là meta service | ✅ Delegate storage cho 3rd party — giảm infrastructure burden |
| Multi-tenant isolation từ Phase 1 | ✅ Đúng hướng — refactor sau rất tốn kém |
| 3 track BE song song | ⚠️ Rủi ro dependency block — cần mock/stub rõ ràng |

### Khả thi về team

| Chỉ số | Giá trị | Nhận xét |
|--------|--------|---------|
| Team size | 3 BE · 3 FE · 2 QA · 2 BA | Đủ cho scope Phase 1 |
| Velocity mục tiêu | ~18–24 SP/BE/sprint | Hợp lý với senior developer |
| Parallel track | 3 track/sprint | Cần sync daily để tránh block |
| Phase 2 scope | Monetization + Product improve | Nặng hơn Phase 1 — cần đánh giá lại velocity sau Sprint 4 |

### Phụ thuộc bên ngoài

| Dependency | Mức độ | Giảm thiểu |
|-----------|--------|-----------|
| LLM provider (OpenAI, Anthropic…) | Cao | Thiết kế provider-agnostic, dễ switch |
| 3rd party storage (S3, Google Drive…) | Trung bình | Abstract qua Document Service |
| Search platform (Elasticsearch, Algolia…) | Trung bình | Abstract qua Search Proxy |
| Payment gateway (VNPay) | Thấp | Đã có kinh nghiệm từ dự án trước — ưu tiên VNPay |

---

## Đánh giá rủi ro

### ⏱️ Rủi ro về thời gian

| Rủi ro | Xác suất | Impact | Giảm thiểu |
|--------|---------|--------|-----------|
| Dependency block giữa 3 track BE song song | Cao | Cao | Mock/stub contract từ đầu sprint, chỉ integrate cuối sprint |
| Phase 2 scope creep — thêm feature giữa chừng | Cao | Cao | Freeze scope Phase 2 trước Sprint 5, change request phải qua BA review |
| Khách on-premise yêu cầu feature riêng ngoài roadmap | Trung bình | Trung bình | Feature Flag thay vì code riêng, đưa vào backlog ưu tiên sau |
| Chatbot RAG phức tạp hơn dự kiến | Trung bình | Trung bình | Time-box 1 sprint, nếu không xong thì ship phiên bản đơn giản trước |
| Tích hợp Payment gateway bị delay | Thấp | Thấp | Đã có kinh nghiệm VNPay từ dự án trước — rủi ro thấp, ưu tiên VNPay trước |

### 💰 Rủi ro về chi phí

| Rủi ro | Xác suất | Impact | Giảm thiểu |
|--------|---------|--------|-----------|
| LLM API cost vượt dự toán khi tenant dùng nhiều | Cao | Cao | Token limit per request, quota per tenant theo plan, caching response phổ biến |
| 3rd party storage cost tăng khi Knowledge Management scale | Trung bình | Trung bình | Lifecycle policy tự động xóa file cũ, compress trước khi lưu |
| Search platform cost (Algolia/Elasticsearch cloud) theo index size | Trung bình | Trung bình | Per-tenant index isolation tránh index dư thừa, xóa document khi tenant cancel |
| Infrastructure cost Phase 2 khi có nhiều tenant | Trung bình | Cao | Autoscaling + cost alert, Billing & Quota enforce để tránh free-rider |
| Refactor cost nếu on-premise và SaaS codebase diverge | Thấp | Rất cao | Giữ monorepo chung, chỉ khác config — không fork từ đầu |

### 🎯 Rủi ro về chất lượng

| Rủi ro | Xác suất | Impact | Giảm thiểu |
|--------|---------|--------|-----------|
| Tenant isolation bug → data leak giữa các tenant | Thấp | Rất cao | Enforce `tenant_id` filter bắt buộc ở repository layer, test isolation là DoD |
| Chatbot RAG trả lời sai hoặc hallucinate | Trung bình | Cao | Bộ test cases chất lượng trả lời, hiển thị nguồn tài liệu để user verify |
| LLM latency cao → UX xấu | Cao | Cao | Streaming response, timeout rõ ràng, fallback message khi quá chậm |
| 3rd party search/storage downtime ảnh hưởng product | Thấp | Cao | Circuit breaker, graceful degradation, SLA contract với provider |
| Security — JWT token bị leak hoặc RBAC misconfigure | Thấp | Rất cao | Keycloak làm tất cả auth, OWASP Top 10 audit trước mỗi launch |
| Performance suy giảm khi nhiều tenant dùng đồng thời | Trung bình | Cao | Load test 1000 concurrent users trước SaaS launch, p95 < 500ms là DoD |

---


