# Identity & Access — Component Design

**Tech stack:** Keycloak · Golang · MongoDB

---

## Components

```mermaid
graph LR
    subgraph IAM["Identity & Access"]
        KC["Keycloak"]
        US["User Service\n(Go + MongoDB)"]
    end

    KC -->|user events| US
```

---

## Keycloak
> Chịu trách nhiệm toàn bộ phần xác thực và phân quyền

- Xác thực người dùng (đăng nhập / đăng xuất)
- Phát hành và xác thực JWT token
- Quản lý phiên đăng nhập (session)
- Phân quyền theo role (RBAC)
- Đăng nhập qua mạng xã hội (Google, GitHub…)
- Quản lý realm và client

---

## User Service
> Mở rộng dữ liệu người dùng ra ngoài những gì Keycloak lưu được

- Lưu trữ thông tin profile mở rộng (avatar, bio, timezone…)
- Quản lý tùy chọn cá nhân (theme, ngôn ngữ, cài đặt thông báo)
- Lưu metadata theo tenant
- Cung cấp API cho các service khác tra cứu thông tin user
- Đồng bộ trạng thái user từ Keycloak (tạo, cập nhật, xóa)
