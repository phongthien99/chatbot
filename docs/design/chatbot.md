# Chatbot — Component Design

**Tech stack:** Go (Gin), Temporal, NATS JetStream, Centrifugo, CLS AI (LLM Interface), ClickHouse

---

## Kiến trúc tổng quan

```mermaid
flowchart TD
    Client["🖥️ Browser\n(React)"]

    subgraph api_layer["API Layer"]
        ChatbotSvc["chatbot-service\nGin REST API · Stateless"]
    end

    subgraph workflow_layer["Workflow Layer"]
        Temporal["Temporal\nDurable Workflow Engine\n· PostgreSQL backend\n· Raft consensus"]
    end

    subgraph worker_layer["Worker Layer"]
        Worker["worker\nTemporal Activity Worker\n· LLM streaming\n· Heartbeat"]
        WorkerSync["worker-sync-chat\nNATS Consumer\n· Token delivery\n· Persistence"]
    end

    subgraph messaging_layer["Messaging Layer"]
        NATS["NATS JetStream\nMessage Broker\n· Shard routing\n· Durable consumer"]
    end

    subgraph realtime_layer["Realtime Layer"]
        Centrifugo["Centrifugo\nWebSocket Server\n· Channel-per-chat\n· JWT authorization"]
    end

    subgraph llm_layer["LLM Layer"]
        CLSLLM["CLS AI\nLLM Interface\n(provider-agnostic)\nStreaming inference"]
    end

    subgraph storage_layer["Storage Layer"]
        ClickHouse[("ClickHouse\nColumnar Analytics DB")]
    end

    Client -->|"POST /api/chats\nHTTP REST"| ChatbotSvc
    Client <-->|"WebSocket + JWT"| Centrifugo

    ChatbotSvc -->|"StartWorkflow\ngRPC"| Temporal
    ChatbotSvc -->|"INSERT user message"| ClickHouse

    Temporal -->|"Dispatch StreamLLMActivity"| Worker

    Worker -->|"StreamCompletion\nHTTPS"| CLSLLM
    Worker -->|"Publish chat.tokens.{shard}.{id}"| NATS

    NATS -->|"Deliver\nFNV hash routing"| WorkerSync

    WorkerSync -->|"HTTP Publish\nchat:{chatID}"| Centrifugo
    WorkerSync -->|"Batch INSERT\non completion"| ClickHouse
```

---

## Luồng xử lý chính

### 1. Gửi tin nhắn (Happy path)

```
Browser
  │
  ├─► POST /api/chats/{id}/messages          ← chatbot-service nhận request
  │       │
  │       ├─► INSERT user message → ClickHouse   ← lưu ngay, không chờ LLM
  │       └─► StartWorkflow → Temporal            ← kick off durable workflow
  │
  │   Temporal dispatch StreamLLMActivity
  │       │
  │       └─► worker gọi Gemini streaming
  │               │
  │               └─► mỗi token → Publish NATS: chat.tokens.{shard}.{chatID}
  │
  │   NATS deliver (FNV hash routing) → worker-sync-chat
  │       │
  │       ├─► HTTP Publish → Centrifugo channel: chat:{chatID}
  │       └─► (khi stream kết thúc) Batch INSERT → ClickHouse
  │
  └─◄ WebSocket push token → Browser render realtime
```

### 2. Kết nối WebSocket

Browser subscribe channel `chat:{chatID}` trước khi gửi message, dùng JWT để authorize với Centrifugo. Token stream từ Centrifugo đến Browser không đi qua chatbot-service.

---

## Components

### chatbot-service
> API gateway của chatbot domain — stateless, không giữ state conversation

- Nhận HTTP request từ browser, validate JWT tenant/user
- Ghi user message vào ClickHouse ngay lập tức (không chờ LLM)
- Khởi động Temporal workflow qua gRPC `StartWorkflow`
- Trả về `chatID` + Centrifugo channel token để browser kết nối WebSocket
- Không tham gia vào luồng streaming token

**Endpoint chính:**

| Method | Path | Mô tả |
|--------|------|-------|
| `POST` | `/api/chats` | Tạo chat session mới |
| `POST` | `/api/chats/{id}/messages` | Gửi tin nhắn, bắt đầu stream |
| `GET` | `/api/chats/{id}/history` | Lấy lịch sử hội thoại |

---

### Temporal Workflow
> Đảm bảo LLM call không bị mất dù worker crash giữa chừng

- Nhận `StartWorkflow` từ chatbot-service
- Dispatch `StreamLLMActivity` tới worker pool
- Tự động retry nếu activity timeout hoặc worker restart
- Lưu state trên PostgreSQL với Raft consensus → không mất dữ liệu

**Workflow definition:**

```
ChatStreamWorkflow(chatID, userMessage, tenantID)
  └─► StreamLLMActivity(chatID, userMessage)
        ├─► Gọi CLS AI LLM Interface streaming (LLMProvider.StreamCompletion)
        ├─► Heartbeat mỗi token (Temporal theo dõi liveness)
        └─► Publish từng token → NATS
```

---

### worker (Temporal Activity Worker)
> Thực thi LLM call, bridge giữa Temporal và NATS

- Poll Temporal task queue để nhận `StreamLLMActivity`
- Gọi CLS AI qua `LLMProvider.StreamCompletion` — interface provider-agnostic
- Mỗi token nhận được → publish lên NATS subject `chat.tokens.{shard}.{chatID}`
- Gửi Temporal heartbeat định kỳ để báo còn sống
- Nếu crash giữa chừng → Temporal tự dispatch lại activity sang worker khác

**LLM Provider interface (provider-agnostic):**

```go
type LLMProvider interface {
    StreamCompletion(ctx context.Context, req LLMRequest) (<-chan LLMToken, error)
}
// Triển khai: CLSAIProvider
// Dễ swap nếu CLS AI thay đổi API hoặc cần fallback
```

**NATS subject pattern:**
```
chat.tokens.{shard}.{chatID}
  │           │        └─ UUID của chat session
  │           └─ FNV hash của chatID % N_SHARDS
  └─ prefix cố định
```

---

### worker-sync-chat (NATS Consumer)
> Bridge giữa NATS và Centrifugo + ClickHouse

- Durable consumer subscribe NATS JetStream, nhận token theo shard routing
- Mỗi token → HTTP Publish lên Centrifugo channel `chat:{chatID}`
- Buffer token trong memory cho đến khi nhận signal `[DONE]`
- Khi stream kết thúc → Batch INSERT toàn bộ assistant response vào ClickHouse
- Đảm bảo at-least-once delivery nhờ NATS JetStream ack mechanism

**Shard routing (FNV hash):**
```
shard = FNV32(chatID) % N_SHARDS
```
Mỗi instance worker-sync-chat xử lý một tập shard cố định — tránh duplicate publish lên Centrifugo.

---

### NATS JetStream
> Message broker trung gian giữa worker và worker-sync-chat

- Stream `CHAT_TOKENS` với retention policy theo thời gian (TTL ngắn, ~5 phút)
- Subject wildcard: `chat.tokens.>` — một stream, nhiều subject
- Durable consumer với `AckExplicit` — không mất token nếu worker-sync-chat restart
- Shard routing bằng FNV hash đảm bảo ordering per chat session

---

### Centrifugo
> Realtime delivery tới browser qua WebSocket

- Channel `chat:{chatID}` — một channel per session
- Browser authorize bằng JWT do chatbot-service cấp khi tạo session
- worker-sync-chat publish token qua Centrifugo HTTP API
- Hỗ trợ reconnect tự động — browser tự nối lại nếu mất kết nối

---

### ClickHouse
> Lưu trữ toàn bộ lịch sử hội thoại

- Columnar storage — tối ưu cho query analytics (usage, token count, latency)
- User message: INSERT ngay khi chatbot-service nhận request
- Assistant message: Batch INSERT sau khi stream hoàn tất (worker-sync-chat)
- Partition theo `tenant_id` + `created_date` — enforce tenant isolation ở storage layer

**Schema chính:**

```sql
CREATE TABLE chat_messages (
    tenant_id   String,
    chat_id     UUID,
    message_id  UUID,
    role        Enum('user', 'assistant'),
    content     String,
    token_count UInt32,
    latency_ms  UInt32,
    created_at  DateTime
) ENGINE = MergeTree()
PARTITION BY (tenant_id, toYYYYMMDD(created_at))
ORDER BY (tenant_id, chat_id, created_at);
```

---

## Thiết kế quan trọng

### Tại sao Temporal?

LLM streaming có thể mất nhiều giây. Nếu dùng HTTP call thông thường hoặc background goroutine:
- Worker crash → mất toàn bộ response, browser treo
- Không có cơ chế retry tự động

Temporal giải quyết bằng durable execution: nếu worker crash, Temporal dispatch lại activity sang worker khác, browser tiếp tục nhận token.

### Tại sao NATS thay vì gọi Centrifugo trực tiếp từ worker?

Worker là Temporal Activity Worker — nếu gọi Centrifugo trực tiếp:
- Coupling chặt giữa LLM layer và realtime layer
- Khó scale worker độc lập

NATS tách rời hai concern: **LLM throughput** (worker) vs **realtime delivery** (worker-sync-chat). Scale từng phần độc lập.

### Tại sao shard routing bằng FNV hash?

Đảm bảo tất cả token của cùng một `chatID` đều được xử lý bởi cùng một instance worker-sync-chat → token đến Centrifugo theo đúng thứ tự, không bị out-of-order.

### Tenant isolation

| Layer | Cơ chế |
|-------|--------|
| chatbot-service | Validate `tenant_id` từ JWT, inject vào mọi request |
| ClickHouse | Partition + filter bắt buộc theo `tenant_id` |
| Centrifugo | Channel `chat:{chatID}` — chatID là UUID duy nhất, không đoán được |
| NATS | Subject `chat.tokens.{shard}.{chatID}` — chatID-scoped |

---

## Non-functional targets

| Metric | Target |
|--------|--------|
| Time to first token | ≤ 1s |
| End-to-end latency (full response) | ≤ 3s |
| WebSocket reconnect | Transparent, ≤ 500ms |
| Throughput | 200 concurrent streams / instance |
| Message durability | At-least-once (NATS JetStream ack) |
