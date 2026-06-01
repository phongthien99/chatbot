# Tenant Management — Component Design

**Tech stack:** Java · MongoDB

---

## Components

```mermaid
graph LR
    subgraph TenantMgmt["Tenant Management"]
        TS["Tenant Service"]
        ON["Onboarding Service"]
    end

    ON -->|tạo tenant| TS
```

---

## Tenant Service
> Quản lý vòng đời và thông tin của từng tenant

- Tạo, cập nhật, xóa tenant
- Lưu thông tin tenant (tên, domain, cài đặt)
- Quản lý trạng thái tenant (active / suspended / deleted)
- Cung cấp API tra cứu tenant cho các service khác
- Quản lý cấu hình riêng của từng tenant

---

## Onboarding Service
> Điều phối quá trình khởi tạo khi có tenant mới

- Tiếp nhận yêu cầu đăng ký tenant mới
- Phối hợp các domain khác để cấp phát tài nguyên ban đầu (IAM, Billing, Subscription)
- Chạy các bước setup theo thứ tự (provisioning workflow)
- Theo dõi tiến trình onboarding đến khi hoàn tất
- Thông báo kết quả onboarding cho tenant

