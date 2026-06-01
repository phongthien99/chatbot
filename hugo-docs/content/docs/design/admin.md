# Admin — Component Design

**Tech stack:** Node.js

---

## Components

```mermaid
graph LR
    subgraph Admin["Admin"]
        AP["Admin Portal Service"]
        UM["User Management Service"]
        CS["Config Service"]
        FF["Feature Flag Service"]
    end

    AP --> UM
    AP --> CS
    AP --> FF
```

---

## Admin Portal Service
> Cổng duy nhất để internal operator quản trị toàn bộ platform

- Cung cấp dashboard tổng quan hệ thống (số tenant, revenue, usage, health)
- Tổng hợp dữ liệu từ các domain khác để hiển thị
- Phân quyền truy cập cho từng operator theo role
- Giao diện điều phối tới các service còn lại trong Admin domain

---

## User Management Service
> Quản lý người dùng trên toàn bộ hệ thống, vượt qua ranh giới tenant

- Xem, tìm kiếm user thuộc bất kỳ tenant nào
- Khóa, mở khóa, reset tài khoản user
- Impersonate user để hỗ trợ debug và customer support
- Xem lịch sử hoạt động và trạng thái tài khoản

---

## Config Service
> Quản lý cấu hình toàn cục của platform

- Lưu và cung cấp cấu hình hệ thống (rate limit, quota mặc định, timeout…)
- Cho phép thay đổi cấu hình mà không cần deploy lại
- Quản lý cấu hình riêng cho từng tenant (override global config)
- Cung cấp API tra cứu config cho các service khác

---

## Feature Flag Service
> Kiểm soát việc bật/tắt tính năng trên hệ thống

- Bật/tắt tính năng theo tenant, user, hoặc phần trăm rollout
- Quản lý vòng đời flag (tạo, kích hoạt, deprecate, xóa)
- Hỗ trợ A/B testing và canary release
- Cung cấp SDK/API để các service đọc trạng thái flag theo thời gian thực
