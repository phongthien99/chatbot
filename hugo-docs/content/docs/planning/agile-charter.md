---
title: "Agile Charter"
weight: 10
---

# Agile Charter — SaaS Platform

---

## 1. Vision

> Xây dựng một nền tảng SaaS tích hợp Chatbot AI, quản lý tri thức và tìm kiếm thông minh — giúp doanh nghiệp tự động hóa hỗ trợ nội bộ và khai thác hiệu quả tài liệu tổ chức.

---

## 2. Mục tiêu sản phẩm

| Mục tiêu | Đo lường |
|----------|---------|
| Chatbot trả lời chính xác dựa trên tài liệu nội bộ | Độ chính xác ≥ 80% trên bộ test cases |
| Người dùng tìm thấy tài liệu nhanh hơn | Search latency p95 < 500ms |
| Doanh nghiệp tự vận hành không cần IT support | Onboarding < 30 phút |
| Platform chạy ổn định cho nhiều tenant đồng thời | Uptime ≥ 99.5% · 1000 concurrent users |
| Tự động hóa doanh thu — không cần sales thủ công | Self-signup → trial → subscribe không cần can thiệp |

---

## 3. Chiến lược phát triển

```
On-Premise trước → SaaS sau

Lý do: Đã có khách hàng on-premise thực tế →
validate product trước khi đầu tư vào SaaS infrastructure phức tạp.
```

| Phase | Mục tiêu | Thời gian |
|-------|---------|-----------|
| Phase 1 — On-Premise | Platform hoạt động, operator vận hành được | 10 tuần |
| Phase 2 — SaaS | Self-service, monetization, product improvement | 8 tuần |

---

## 4. Scope

### Trong scope

| Group | Domain |
|-------|--------|
| ⟂ Cross-domain | IAM · Tenant Management · Billing & Quota · Subscription & Plan · Payment · Notification · Analytics & Reporting · Audit Trails |
| 🚀 Product | Chatbot · Knowledge Management · Search |
| ⚙️ Operator | Admin system · Observability |

### Ngoài scope (hiện tại)

| Domain | Ghi chú |
|--------|---------|
| Support / Ticketing | Dùng Intercom/Zendesk tích hợp nếu cần |

---

## 5. Team

| Role | Thành viên | Phụ trách |
|------|-----------|----------|
| BE1 | Dev1 | IAM · Audit Trails · Subscription |
| BE2 | Dev2 | Tenant Management · Admin system · Config |
| BE3 | Dev3 | Chatbot · Search · Notification |
| FE1 | Dev4 | IAM UI · Subscription UI |
| FE2 | Dev5 | Tenant UI · Admin UI |
| FE3 | Dev6 | Chatbot UI · Search UI |
| QA | Tester1, Tester2 | Test plan · Execution · UAT |
| BA | BA1, BA2 | Requirements · Stories · Mockups · AC |

---

## 6. Stakeholders

| Stakeholder | Vai trò | Kỳ vọng |
|------------|---------|---------|
| Khách hàng on-premise hiện tại | Early adopter · Validator | Platform ổn định, tính năng core đủ dùng |
| Operator / Super-admin | Người vận hành platform | Admin system đủ mạnh để quản lý tenant |
| End user (nhân viên doanh nghiệp) | Người dùng cuối | Chatbot trả lời đúng, tìm tài liệu nhanh |
| Product team | Owner roadmap | On-Premise v1.0 đúng hạn, SaaS unblock doanh thu |

---

## 7. Định nghĩa sản phẩm tối thiểu

### MVP — Minimum Viable Product
> Phase 1 · On-Premise v1.0

IAM · Tenant Management · Chatbot · Knowledge Management · Search · Audit Trails · Admin system · Observability

### MMF — Minimum Marketable Feature

| MMF | Segment | Tính năng chính |
|-----|---------|----------------|
| MMF 1 — On-Premise Enterprise | Doanh nghiệp cần deploy nội bộ | Chatbot + Knowledge Management + Multi-tenant + RBAC + Audit |
| MMF 2 — SaaS Self-service | SMB/Startup | Self-signup + Trial + Subscription + Payment (VNPay) + Quota |

---

## 8. Milestones

| Milestone | Thời gian | Điều kiện |
|-----------|-----------|----------|
| **Sprint 0 Done** | Tuần 2 | Keycloak login có `tenant_id` · Traefik 401 khi thiếu JWT · CI/CD xanh |
| **On-Premise v1.0** | Tuần 10 | 0 critical bug · UAT 10/10 passed · OWASP Top 10 OK |
| **SaaS v1.0** | Tuần 18 | Self-signup → trial tự động · Quota enforcement · Load test 500 tenants |

---

## 9. Rủi ro chính

| Loại | Rủi ro | Xác suất | Giảm thiểu |
|------|--------|---------|-----------|
| ⏱️ Thời gian | Dependency block giữa 3 track BE song song | Cao | Mock/stub từ đầu sprint |
| ⏱️ Thời gian | Phase 2 scope creep | Cao | Freeze scope trước Sprint 5 |
| 💰 Chi phí | LLM API cost vượt dự toán khi scale | Cao | Token limit + quota per tenant |
| 💰 Chi phí | Codebase on-premise và SaaS diverge → refactor | Thấp | Monorepo, chỉ khác config |
| 🎯 Chất lượng | Tenant isolation bug → data leak | Thấp | `tenant_id` filter bắt buộc ở repo layer |
| 🎯 Chất lượng | Chatbot RAG hallucinate | Trung bình | Test cases chất lượng, hiển thị nguồn tài liệu |
| 🎯 Chất lượng | LLM latency cao → UX xấu | Cao | Streaming response + fallback |

---

## 10. Nguyên tắc làm việc (Working Agreements)

### Quy trình

- Sprint = 2 tuần · Planning đầu sprint · Review + Retro cuối sprint
- Daily standup — sync dependency giữa 3 track BE
- BA chuẩn bị stories sprint tiếp theo trong khi sprint hiện tại đang chạy
- Definition of Done: code review · unit test · integration test · tenant isolation test pass

### Kỹ thuật

- Mọi query **bắt buộc** có `tenant_id` filter ở repository layer
- Feature Flag cho tính năng thử nghiệm — không ship thẳng vào main flow
- Monorepo — on-premise và SaaS dùng chung codebase, khác nhau ở config/deployment
- 3rd party integration (LLM, Search, Storage) phải abstract qua interface — dễ switch provider

### Ưu tiên

- **Unblock** dependency của team khác trước khi làm task mới
- **Không thêm scope** giữa sprint — đưa vào backlog, BA triage sau
- **Chất lượng không thương lượng**: tenant isolation test và security là DoD bắt buộc

---

## 12. Đánh giá Early Value Delivery

### Nguyên tắc

> Deliver giá trị cho người dùng thực tế càng sớm càng tốt — không chờ sản phẩm hoàn chỉnh mới ship.

---

### Phân tích theo từng sprint

| Sprint | Giá trị có thể deliver | Người nhận | Đánh giá |
|--------|----------------------|-----------|---------|
| Sprint 0 | Setup môi trường | Team | ⚠️ Không có user value — cần rút ngắn tối đa |
| Sprint 1 | Chatbot Core + IAM + Tenant | Khách on-premise | ✅ Có thể demo internal sau sprint |
| Sprint 2 | Knowledge Management + Search + Chatbot Enhancement | Khách on-premise | ✅ **First real value** — chatbot + tài liệu dùng được |
| Sprint 3 | Admin system + Audit Trails + Observability | Operator | ✅ Platform vận hành được |
| Sprint 4 | Stabilization | Khách on-premise | ✅ **On-Premise v1.0 ship** |
| Sprint 5 | Subscription + Payment + Chatbot RAG | SMB/SaaS user | ✅ **First SaaS value** |

---

### Điểm mạnh

**1. Đã có khách hàng on-premise — feedback loop từ Sprint 1**
Không phải giả định người dùng. Sprint 1 xong có thể cho khách dùng thử Chatbot Core ngay — thu feedback trước khi sprint 2.

**2. Core value (Chatbot + Knowledge Management) delivered sớm — Sprint 1–2**
Lý do khách mua sản phẩm (AI chatbot + tài liệu nội bộ) có mặt từ tuần 3–6, không phải sau launch.

**3. Parallel track rút ngắn time-to-value**
3 BE làm song song → Sprint 1 deliver 3 domain cùng lúc thay vì tuần tự.

---

### Điểm cần cải thiện

**1. Chatbot và Knowledge Management bị tách 2 sprint**

| Vấn đề | Chatbot Core (Sprint 1) không có tài liệu → giá trị hạn chế |
|--------|------|
| Rủi ro | Khách dùng thử Sprint 1 thấy chatbot trả lời generic, không ấn tượng |
| Đề xuất | Đưa 1 phần nhỏ Knowledge Management (upload + query cơ bản) vào Sprint 1 để Chatbot có context ngay |

**2. RAG không có đến Sprint 5 — tuần 11**

Đây là tính năng tạo ra sự khác biệt rõ nhất (chatbot trả lời dựa trên tài liệu của tenant). Phải đợi đến Phase 2 là muộn nếu khách đang so sánh với competitor.

| Đề xuất | Nếu team capacity cho phép, thử prototype RAG cơ bản trong Sprint 2–3 (ngay khi KM + Search xong) |
|---------|------|

**3. Sprint 0 không có user value**

Setup 2 tuần là cần thiết nhưng nên song song với BA chuẩn bị stories + mockup đầy đủ để Sprint 1 không bị block.

---

### Chiến lược Early Value Delivery đề xuất

```
Tuần 4  → Demo internal Sprint 1 cho khách on-premise (Chatbot basic)
Tuần 6  → Khách on-premise dùng thử Sprint 2 (Chatbot + KM + Search)
Tuần 8  → Collect feedback Sprint 2, ưu tiên fix trước Sprint 3
Tuần 10 → On-Premise v1.0 ship cho khách hiện tại
Tuần 12 → Waitlist SaaS mở, collect early signup
Tuần 18 → SaaS v1.0 public launch
```

---

### KPI đo lường Early Value

| Chỉ số | Mục tiêu |
|--------|---------|
| Time to first demo cho khách | ≤ Tuần 4 (sau Sprint 1) |
| Time to first real usage | ≤ Tuần 6 (sau Sprint 2) |
| Feedback loop cycle | Mỗi 2 tuần / sprint |
| Time to first SaaS paying customer | ≤ Tuần 14 (Sprint 6) |

---

## 11. Điều kiện thành công

```
Phase 1 — On-Premise v1.0
  ✅ Khách hàng on-premise hiện tại dùng được không cần hỗ trợ IT
  ✅ 0 critical/high bug sau UAT
  ✅ Operator vận hành platform qua Admin system

Phase 2 — SaaS v1.0
  ✅ Khách hàng mới tự signup → dùng trong 30 phút
  ✅ Doanh thu tự động qua VNPay, không cần invoice thủ công
  ✅ Chatbot trả lời dựa trên tài liệu của tenant (RAG)
  ✅ Platform chịu được 1000 concurrent users
```
