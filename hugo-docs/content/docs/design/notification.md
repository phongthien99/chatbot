# Notification — Component Design

**Tech stack:** Go (Gin) · RabbitMQ · MongoDB · Centrifugo (shared với Chatbot)

---

## Kiến trúc tổng quan

```mermaid
flowchart TD
    OtherSvc["⟂ Other Services\n(Billing · IAM · Subscription\nKnowledge · Chatbot…)"]

    subgraph api_layer["API Layer"]
        NotifySvc["notification-service\nGin REST API · Stateless"]
    end

    subgraph messaging_layer["Messaging Layer"]
        RabbitMQ["RabbitMQ\nTopic Exchange: saas.events\n· email.queue\n· inapp.queue"]
    end

    subgraph worker_layer["Worker Layer"]
        EmailWorker["email-worker\nRabbitMQ Consumer\n· Render template\n· Send via provider"]
        InappWorker["inapp-worker\nRabbitMQ Consumer\n· Insert record\n· Push realtime"]
    end

    subgraph provider_layer["Provider Layer"]
        EmailProvider["Email Provider\nSendGrid / SES / SMTP"]
    end

    subgraph realtime_layer["Realtime Layer"]
        Centrifugo["Centrifugo\nWebSocket Server\n(shared với Chatbot)"]
    end

    subgraph storage_layer["Storage Layer"]
        Mongo[("MongoDB\nnotifications\nemail_logs\ntemplates")]
    end

    Client["🖥️ Browser\n(React)"]

    OtherSvc -->|"Publish event\nrouting key: billing.invoice.created…"| RabbitMQ

    RabbitMQ -->|"email.queue\nrouting: *.email.*"| EmailWorker
    RabbitMQ -->|"inapp.queue\nrouting: *.inapp.*"| InappWorker

    EmailWorker -->|"Render + Send"| EmailProvider
    EmailWorker -->|"INSERT email_log"| Mongo

    InappWorker -->|"INSERT notification"| Mongo
    InappWorker -->|"HTTP Publish\nnotifications:{userID}"| Centrifugo

    Client <-->|"WebSocket + JWT"| Centrifugo
    Client -->|"GET /notifications\nPATCH /notifications/:id/read"| NotifySvc
    NotifySvc -->|"Query / UPDATE"| Mongo
```

---

## Luồng xử lý chính

### 1. Gửi email (ví dụ: Invoice tạo xong)

```
Billing Service
  │
  └─► Publish → RabbitMQ
        exchange: saas.events
        routing key: billing.email.invoice_created
        payload: { tenantID, userID, recipientEmail, invoiceID, … }

  RabbitMQ route → email.queue → email-worker nhận
        │
        ├─► Lookup template "invoice_created" → MongoDB templates
        ├─► Render HTML (Go template engine)
        ├─► Send → Email Provider (SendGrid / SES)
        └─► INSERT email_logs { status: sent | failed } → MongoDB
```

### 2. Gửi in-app notification (ví dụ: Document xử lý xong)

```
upload-worker (Knowledge Management)
  │
  └─► Publish → RabbitMQ
        exchange: saas.events
        routing key: knowledge.inapp.document_ready
        payload: { tenantID, userID, docName, docID, … }

  RabbitMQ route → inapp.queue → inapp-worker nhận
        │
        ├─► INSERT notifications { status: unread } → MongoDB
        └─► HTTP Publish → Centrifugo channel: notifications:{userID}

  Browser (đang mở app)
        └─◄ WebSocket push → hiển thị badge / toast ngay lập tức
```

### 3. Browser đọc notification

```
Browser
  │
  ├─► GET /notifications?limit=20            ← lấy danh sách, có unread count
  └─► PATCH /notifications/:id/read          ← đánh dấu đã đọc
        │
        └─► UPDATE notifications.status → read → MongoDB
```

---

## Components

### notification-service
> REST API để browser query và quản lý notification — stateless, không xử lý gửi

- Cung cấp danh sách notification theo user + tenant
- Đánh dấu đã đọc (single / mark all as read)
- Trả về unread count cho badge trên UI
- Không tự gửi email hay push — chỉ đọc/ghi MongoDB

**Endpoints:**

| Method | Path | Mô tả |
|--------|------|-------|
| `GET` | `/notifications` | List notification của user, filter theo unread/type |
| `GET` | `/notifications/unread-count` | Số lượng chưa đọc (dùng cho badge) |
| `PATCH` | `/notifications/:id/read` | Đánh dấu một notification đã đọc |
| `PATCH` | `/notifications/read-all` | Đánh dấu tất cả đã đọc |
| `DELETE` | `/notifications/:id` | Xoá notification |

---

### RabbitMQ — Event Bus

- **Exchange:** `saas.events` (topic exchange)
- **Routing key convention:** `{domain}.{channel}.{event_name}`
  - `billing.email.invoice_created`
  - `iam.email.password_reset`
  - `subscription.email.trial_expiring`
  - `knowledge.inapp.document_ready`
  - `chatbot.inapp.usage_limit_warning`
- **Queue bindings:**

| Queue | Binding pattern | Consumer |
|-------|----------------|----------|
| `notification.email.queue` | `*.email.*` | email-worker |
| `notification.inapp.queue` | `*.inapp.*` | inapp-worker |

Các service khác chỉ cần biết exchange và routing key convention — không phụ thuộc vào notification domain trực tiếp.

---

### email-worker
> Consumer xử lý email — render template và gửi qua provider

- Subscribe durable queue `notification.email.queue`
- Lookup template theo `event_name` từ MongoDB `templates`
- Render HTML bằng Go `text/template`
- Gửi qua Email Provider qua adapter interface (dễ đổi provider)
- INSERT vào `email_logs` kết quả (sent / failed / bounced)
- Nếu provider lỗi → RabbitMQ nack + requeue, retry tối đa 3 lần, sau đó dead-letter

**Email Provider Adapter:**

```go
type EmailProvider interface {
    Send(ctx context.Context, msg EmailMessage) error
}
// Triển khai: SendGridProvider, SESProvider, SMTPProvider
```

---

### inapp-worker
> Consumer xử lý in-app notification — lưu MongoDB và push Centrifugo

- Subscribe durable queue `notification.inapp.queue`
- INSERT record vào `notifications` (status: `unread`)
- HTTP Publish lên Centrifugo channel `notifications:{userID}`
- Browser nhận realtime push → hiển thị badge/toast mà không cần reload
- Ack RabbitMQ sau khi cả INSERT và Centrifugo publish thành công

---

### Centrifugo (shared)

- Dùng chung server Centrifugo với Chatbot domain
- Channel riêng: `notifications:{userID}` — tách hoàn toàn với `chat:{chatID}`
- Browser authorize bằng JWT do notification-service (hoặc IAM) cấp khi đăng nhập
- inapp-worker publish qua Centrifugo HTTP API (không qua WebSocket)

---

## MongoDB Schema

**Collection: `notifications`**

```json
{
  "_id": "ObjectId",
  "tenant_id": "string",
  "user_id": "string",
  "type": "document_ready | invoice_created | trial_expiring | …",
  "title": "string",
  "body": "string",
  "payload": {},
  "status": "unread | read",
  "created_at": "timestamp",
  "read_at": "timestamp | null"
}
```

**Collection: `email_logs`**

```json
{
  "_id": "ObjectId",
  "tenant_id": "string",
  "recipient": "string",
  "event_name": "string",
  "template_id": "string",
  "provider": "sendgrid | ses | smtp",
  "provider_message_id": "string",
  "status": "sent | failed | bounced",
  "error": "string | null",
  "created_at": "timestamp"
}
```

**Collection: `templates`**

```json
{
  "_id": "ObjectId",
  "event_name": "string",
  "locale": "vi | en",
  "subject": "string",
  "html_body": "string",
  "updated_at": "timestamp"
}
```

**Indexes:**

```
notifications: { user_id: 1, status: 1, created_at: -1 }
notifications: { tenant_id: 1, created_at: -1 }
email_logs:    { tenant_id: 1, created_at: -1 }
templates:     { event_name: 1, locale: 1 }   unique
```

---

## Thiết kế quan trọng

### Tại sao RabbitMQ thay vì gọi trực tiếp notification-service?

Nếu Billing Service gọi HTTP trực tiếp sang notification-service để gửi email:
- Billing phụ thuộc runtime vào Notification — nếu Notification down, Billing bị block
- Coupling chặt: Billing phải biết API contract của Notification

RabbitMQ làm message bus: Billing chỉ publish event, không biết ai consume. Notification domain có thể scale, restart, deploy lại mà không ảnh hưởng Billing.

### Tại sao tách email-worker và inapp-worker?

Email gửi qua 3rd-party provider — có rate limit, latency cao, cần retry logic riêng. In-app push qua Centrifugo — nhanh, không có rate limit nghiêm ngặt. Tách worker để:
- Scale độc lập: email-worker cần nhiều instance hơn khi blast email hàng loạt
- Retry policy khác nhau: email retry 3 lần với backoff dài, inapp retry nhanh hơn
- Failure isolation: email provider down không ảnh hưởng realtime notification

### Tại sao tái sử dụng Centrifugo từ Chatbot?

Centrifugo là WebSocket server stateful — chạy thêm instance tốn resource và phức tạp hơn. Hai domain dùng chung một cluster, channel namespace tách biệt:
- Chatbot: `chat:{chatID}`
- Notification: `notifications:{userID}`

Không có code coupling — mỗi domain publish vào channel của mình qua HTTP API.

### Tenant isolation

| Layer | Cơ chế |
|-------|--------|
| notification-service | Filter bắt buộc `tenant_id` từ JWT trên mọi query |
| MongoDB | `tenant_id` là field bắt buộc, index đầu tiên trong compound index |
| inapp-worker | Channel `notifications:{userID}` — userID là UUID, không đoán được cross-tenant |
| email-worker | Recipient email lấy từ payload event, không bao giờ gửi cross-tenant |

---

## Non-functional targets

| Metric | Target |
|--------|--------|
| Latency email delivery (từ event đến inbox) | ≤ 5s (P95) |
| Latency in-app push (từ event đến browser) | ≤ 500ms |
| Email retry | 3 lần, backoff: 30s · 2m · 10m, sau đó dead-letter |
| In-app retry | 3 lần, backoff: 1s · 5s · 15s |
| Throughput | 500 email/phút / worker instance |
| Notification retention | 90 ngày, sau đó TTL index tự xoá |
