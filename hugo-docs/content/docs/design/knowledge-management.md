# Knowledge Management — Component Design

**Tech stack:** Go (Gin) · MongoDB · MinIO · Temporal (shared cluster với Chatbot)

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

    subgraph downstream["Downstream (async)"]
        ChatbotKB["chatbot-service\n/internal/knowledge/sync"]
    end

    Client -->|"POST /api/documents\nmultipart/form-data"| DocSvc
    Client -->|"GET presigned URL → download"| DocSvc

    DocSvc -->|"INSERT metadata + ACL"| Mongo
    DocSvc -->|"PutObject\nbucket: tenant-{id}"| MinIO
    DocSvc -->|"StartWorkflow"| Temporal

    Temporal -->|"Dispatch activities"| Worker
    Worker -->|"HTTP notify"| ChatbotKB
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

```
ProcessDocumentWorkflow
  │
  ├─► ExtractTextActivity
  │       └─ Lấy file từ MinIO → extract text
  │           PDF: pdf-parse · DOCX: mammoth · TXT: pass-through
  │
  ├─► NormalizeTextActivity
  │       └─ Unicode NFC, bỏ HTML tags, tách chunks
  │
  ├─► SyncChatbotActivity
  │       └─ HTTP POST chatbot-service/internal/knowledge/sync
  │
  └─► FinalizeActivity
          └─ UPDATE documents.status → "ready"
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

### 4. Xóa document

```
Browser
  └─► DELETE /api/documents/{id}
          │
          ├─► Soft delete MongoDB  { status: "deleted" }
          ├─► DeleteObject MinIO
          └─► StartWorkflow: ProcessDocumentWorkflow(action: "delete")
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

---

### doc-worker (Temporal Activity Worker · Go)

Task queue: `doc-processing` — tách với chatbot `chat-queue`, dùng chung Temporal server.

**ExtractTextActivity:**
- Lấy object từ MinIO theo `{tenantID}/{docID}/{filename}`
- `application/pdf` → `pdfcpu` hoặc `go-fitz`
- `application/vnd.openxmlformats...` → shell `docx2txt`
- `text/plain`, `text/markdown` → đọc thẳng
- Giới hạn: max 500KB text sau extract

**NormalizeTextActivity:**
- Unicode NFC, bỏ ký tự control, bỏ HTML tags
- Tách thành chunks ≤ 1000 ký tự (overlap 100)

**SyncChatbotActivity:**
- HTTP POST `chatbot-service/internal/knowledge/sync`, timeout 500ms, fire-and-forget

**FinalizeActivity:**
- UPDATE `documents.status` → `ready` hoặc `failed`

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
