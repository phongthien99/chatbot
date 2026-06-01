# Knowledge Management — Component Design

**Tech stack:** Go (Gin) · MongoDB · MinIO · Temporal (shared cluster với Chatbot) · CLS AI (3rd-party OCR + indexing)

---

## Kiến trúc tổng quan

```mermaid
flowchart TD
    Client["🖥️ Browser (React)"]

    subgraph api_layer["API Layer"]
        DocSvc["document-service\nGin REST API · Stateless\n· CRUD document\n· ACL per tenant\n· Presigned URL"]
    end

    subgraph workflow_layer["Workflow Layer"]
        Temporal["Temporal\nDurable Workflow Engine\n(shared với Chatbot)"]
    end

    subgraph worker_layer["Worker Layer"]
        Worker["doc-worker\nTemporal Activity Worker\n· Extract text\n· Normalize\n· Index"]
    end

    subgraph storage_layer["Storage Layer"]
        Mongo[("MongoDB\nMetadata + ACL\n· documents")]
        MinIO[("MinIO\nObject Storage\n· bucket per tenant")]
    end

    subgraph cls_layer["CLS AI (3rd-party)"]
        CLSAI["CLS AI\n· OCR\n· Text extract\n· Indexing\n· Callback webhook"]
    end

    subgraph downstream["Downstream (async, sau CLS AI callback)"]
        ChatbotKB["chatbot-service\n/internal/knowledge/sync"]
    end

    Client -->|"POST /api/documents\nmultipart/form-data"| DocSvc
    Client -->|"GET presigned URL → download"| DocSvc

    DocSvc -->|"INSERT metadata + ACL"| Mongo
    DocSvc -->|"PutObject\nbucket: tenant-{id}"| MinIO
    DocSvc -->|"StartWorkflow"| Temporal

    Temporal -->|"Dispatch activities"| Worker
    Worker -->|"SendFile (presigned URL hoặc stream)"| CLSAI
    CLSAI -->|"POST /internal/cls-callback\n(webhook khi xử lý xong)"| DocSvc
    DocSvc -->|"Signal workflow khi nhận callback"| Temporal
    Worker -->|"HTTP notify (sau callback)"| ChatbotKB
```

---

## Luồng xử lý

### 1. Upload document

```
Browser
  └─► POST /api/documents  (multipart/form-data)
          │
          ├─► Validate: mime type, size ≤ 100MB, tenant quota
          ├─► Stream upload → MinIO  bucket: tenant-{tenantID}
          │       key: {docID}/{filename}
          │
          ├─► INSERT metadata → MongoDB  { status: "processing" }
          │
          └─► StartWorkflow: ProcessDocumentWorkflow(docID, tenantID)
                  (async — trả response về client ngay, không chờ workflow)
```

### 2. ProcessDocumentWorkflow (Temporal)

> CLS AI chịu trách nhiệm OCR + extract text + indexing. doc-worker chỉ gửi file và chờ callback.

```
ProcessDocumentWorkflow
  │
  ├─► SendToCLSAIActivity
  │       └─ Lấy presigned URL MinIO → gửi sang CLS AI kèm { docID, tenantID }
  │           CLS AI sẽ tự OCR, extract text, và index
  │
  ├─► WaitForCLSCallbackSignal   ← Temporal Signal, timeout 10 phút
  │       └─ Chờ signal "cls_callback" do document-service gửi vào
  │           khi CLS AI POST lại /internal/cls-callback
  │
  ├─► SyncChatbotActivity
  │       └─ HTTP POST chatbot-service/internal/knowledge/sync
  │           { docID, tenantID, clsDocRef }   ← clsDocRef là ID tài liệu bên CLS AI
  │
  └─► FinalizeActivity
          └─ UPDATE documents.status → "ready"
              lưu clsDocRef vào MongoDB để search-service dùng
```

### 3. Download document

```
Browser
  └─► GET /api/documents/{id}/download
          │
          ├─► Kiểm tra ACL: user có quyền đọc không
          └─► Trả về presigned URL MinIO (TTL 15 phút)
                  Browser download trực tiếp từ MinIO
```

### 4. CLS AI Callback

```
CLS AI
  └─► POST /internal/cls-callback
          body: { docID, tenantID, clsDocRef, status: "success"|"failed", error? }
          │
          ├─► Validate: secret header hoặc HMAC signature
          ├─► Signal Temporal workflow: workflow.SignalWorkflow(workflowID, "cls_callback", payload)
          └─► Return 200 OK ngay (không blocking)
```

### 5. Xóa document

```
Browser
  └─► DELETE /api/documents/{id}
          │
          ├─► Soft delete MongoDB  { status: "deleted" }
          ├─► DeleteObject MinIO
          └─► HTTP DELETE sang CLS AI để xóa index (fire-and-forget)
                  → chatbot-service xóa khỏi knowledge base
```

---

## Components

### document-service (Go · Gin)

- Validate JWT, extract `tenant_id` — inject vào mọi operation
- Enforce ACL: owner, viewer, editor per document
- Upload stream thẳng lên MinIO, không buffer trên service
- Sau upload: trigger `ProcessDocumentWorkflow` async

**Endpoints:**

| Method | Path | Mô tả |
|--------|------|-------|
| `POST` | `/api/documents` | Upload document mới |
| `GET` | `/api/documents` | Danh sách document của tenant |
| `GET` | `/api/documents/{id}` | Metadata + trạng thái xử lý |
| `PATCH` | `/api/documents/{id}` | Cập nhật title, tags |
| `DELETE` | `/api/documents/{id}` | Soft delete |
| `GET` | `/api/documents/{id}/download` | Presigned URL download |
| `PUT` | `/api/documents/{id}/acl` | Cập nhật quyền truy cập |
| `POST` | `/internal/cls-callback` | Nhận callback từ CLS AI khi xử lý xong (internal) |

---

### doc-worker (Temporal Activity Worker · Go)

Task queue: `doc-processing` — tách với chatbot `chat-queue`, dùng chung Temporal server.

**SendToCLSAIActivity:**
- Tạo presigned URL MinIO (TTL 30 phút) cho file vừa upload
- HTTP POST sang CLS AI endpoint: `{ docID, tenantID, fileURL, mimeType }`
- CLS AI nhận về xử lý async (OCR → extract text → index) — worker không chờ kết quả

**WaitForCLSCallbackSignal:**
- Block workflow cho đến khi nhận Temporal Signal tên `cls_callback`
- Timeout 10 phút — nếu quá hạn → FinalizeActivity với status `failed`
- Signal được gửi từ `document-service` khi CLS AI POST về `/internal/cls-callback`

**SyncChatbotActivity:**
- HTTP POST `chatbot-service/internal/knowledge/sync`
- Payload: `{ docID, tenantID, clsDocRef }` — `clsDocRef` là định danh tài liệu bên CLS AI
- Timeout 500ms, fire-and-forget

**FinalizeActivity:**
- UPDATE `documents.status` → `ready` hoặc `failed`
- Nếu `ready`: lưu `cls_doc_ref` vào MongoDB

---

### MongoDB

**Collection `documents`:**

```javascript
{
  _id: ObjectId,
  doc_id: "uuid",
  tenant_id: "tenant-abc",
  title: "Hợp đồng Q1 2026.pdf",
  mime_type: "application/pdf",
  size_bytes: 2048000,
  minio_key: "{docID}/filename.pdf",
  tags: ["hợp đồng", "Q1"],
  acl: {
    owner_id: "user-uuid",
    viewers: ["user-1", "user-2"],
    editors: ["user-3"]
  },
  status: "processing | ready | failed | deleted",
  cls_doc_ref: "cls-ai-doc-id",          // ID tài liệu bên CLS AI, null khi chưa xử lý xong
  workflow_id: "temporal-workflow-uuid",
  created_by: "user-uuid",
  created_at: ISODate,
  updated_at: ISODate
}
```

**Indexes:**

```javascript
db.documents.createIndex({ tenant_id: 1, status: 1, updated_at: -1 })
db.documents.createIndex({ tenant_id: 1, tags: 1 })
db.documents.createIndex({ tenant_id: 1, "acl.owner_id": 1 })
```

---

### MinIO

**Bucket strategy:** một bucket per tenant → `tenant-{tenantID}`

```
tenant-abc/
  └─ {docID}/original-filename.pdf
```

- Bucket tạo tự động khi tenant provisioned (Onboarding workflow)
- Server-side encryption: AES-256 (MinIO SSE-S3)
- Presigned URL TTL: 15 phút (download)

**Quota per tenant** (check trước khi upload):

| Plan | Quota |
|------|-------|
| Free | 1 GB |
| Pro | 50 GB |
| Enterprise | Configurable |

---

## Shared Temporal với Chatbot

| | doc-worker | chatbot worker |
|---|---|---|
| Task queue | `doc-processing` | `chat-queue` |
| Workflow | `ProcessDocumentWorkflow` | `ChatStreamWorkflow` |
| Temporal server | **chung** | **chung** |
| Namespace | `saas-platform` | `saas-platform` |

---

## Tenant isolation

| Layer | Cơ chế |
|-------|--------|
| document-service | JWT → `tenant_id` inject vào mọi query và MinIO key |
| MongoDB | Mọi query bắt buộc `{ tenant_id }` filter |
| MinIO | Bucket riêng per tenant: `tenant-{tenantID}` |
| ACL | Kiểm tra `acl.viewers/editors` trước khi trả presigned URL |

---

## Non-functional targets

| Metric | Target |
|--------|--------|
| Upload max size | 100MB |
| Upload | Stream thẳng MinIO, không buffer trên service |
| Download | Presigned URL — không qua service |
| Status `ready` sau upload | ≤ 30s (file ≤ 10MB) |
| Quota check | ≤ 100ms |
