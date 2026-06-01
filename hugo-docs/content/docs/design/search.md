# Search — Component Design

**Tech stack:** Go (Gin) · 3rd-party Search Provider

> Search domain là **proxy layer thuần túy**. Việc index và cập nhật dữ liệu do hệ thống 3rd-party tự xử lý — search-service chỉ nhận query và forward.

---

## Kiến trúc tổng quan

```mermaid
flowchart TD
    Client["🖥️ Browser (React)"]

    subgraph api_layer["API Layer"]
        SearchSvc["search-service\nGo · Gin\n· Forward query\n· Tenant-scoped"]
    end

    subgraph provider_layer["3rd-party Search Provider"]
        Provider["Elasticsearch / Algolia\nMeilisearch / Typesense\n· Tự index · Tự cập nhật"]
    end

    Client -->|"GET /api/search?q=..."| SearchSvc
    SearchSvc -->|"Forward query\ntenant_id filter"| Provider
    Provider -->|"Results + highlight"| SearchSvc
```

---

## Luồng tìm kiếm

```
Browser
  └─► GET /api/search?q=hợp+đồng&type=document&from=2026-01-01
          │
          └─► search-service
                  └─► Forward → 3rd-party Provider
                          query: { q, filters: "tenant_id = {id}", limit, cursor }
                          └─► Trả về results + highlight snippet
```

---

## Components

### search-service (Go · Gin)
> Proxy layer thuần — stateless, không tự build search engine, không tự index

- Validate JWT, extract `tenant_id` — inject vào mọi query sang provider
- Forward query đến 3rd-party provider qua Search Provider Adapter
- Chuẩn hóa response trả về client (normalize schema, bỏ field nội bộ)
- Không giữ search data, không có worker, không có workflow

**Endpoints:**

| Method | Path | Mô tả |
|--------|------|-------|
| `GET` | `/api/search` | Tìm kiếm full-text, forward sang provider |
| `GET` | `/api/search/suggest` | Autocomplete, forward sang provider |

**Query params `/api/search`:**

```
q           (bắt buộc) từ khóa tìm kiếm
type        (tùy chọn) document | all
from        (tùy chọn) ISO 8601
to          (tùy chọn) ISO 8601
cursor      (tùy chọn) pagination cursor
limit       (max 50, default 20)
```

**Response:**

```json
{
  "results": [
    {
      "doc_id": "uuid",
      "title": "Hợp đồng dịch vụ 2026",
      "snippet": "...điều khoản <mark>hợp đồng</mark> có hiệu lực...",
      "score": 1.25,
      "type": "document",
      "created_at": "2026-05-01T00:00:00Z"
    }
  ],
  "next_cursor": "base64cursor",
  "total_hint": 42
}
```

**Search Provider Adapter:**

```go
type SearchProvider interface {
    Query(ctx context.Context, req SearchRequest) (SearchResponse, error)
    Suggest(ctx context.Context, tenantID, prefix string) ([]string, error)
}
// Triển khai: ElasticsearchProvider, AlgoliaProvider, MeilisearchProvider
```

---

## Tenant isolation

| Layer | Cơ chế |
|-------|--------|
| search-service | JWT → `tenant_id` inject vào mọi query forward sang provider |
| 3rd-party provider | Filter `tenant_id` bắt buộc trong mọi request (Algolia: facetFilter, ES: query filter) |

---

## Non-functional targets

| Metric | Target |
|--------|--------|
| Search latency (p95) | ≤ 500ms |
| Throughput | 50 concurrent requests / instance |
