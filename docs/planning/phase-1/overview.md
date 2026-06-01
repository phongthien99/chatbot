# Phase 1 — Component Overview

> Tổng hợp toàn bộ component của Phase 1 (On-Premise). Chi tiết từng domain xem tại doc riêng.

---

## Kiến trúc tổng thể

```mermaid
flowchart TD
    Client["🖥️ Browser (React)"]

    subgraph gateway["API Gateway"]
        Traefik["Traefik\n· JWT verify\n· Rate limit\n· audit-middleware"]
    end

    subgraph iam["IAM Domain"]
        Keycloak["Keycloak\n· Auth / RBAC\n· JWT issuer"]
        UserSvc["user-service\nGo · MongoDB"]
    end

    subgraph tenant["Tenant Management Domain"]
        TenantSvc["tenant-service\nJava · MongoDB"]
        OnboardSvc["onboarding-service\nJava · MongoDB"]
    end

    subgraph chatbot["Chatbot Domain"]
        ChatSvc["chatbot-service\nGo · Gin"]
        ChatWorker["worker\nGo · Temporal"]
        WorkerSync["worker-sync-chat\nGo · NATS Consumer"]
        NATS["NATS JetStream"]
        Centrifugo["Centrifugo\nWebSocket"]
        CLSLLM["CLS AI\n(LLM Interface)"]
    end

    subgraph knowledge["Knowledge Management Domain"]
        DocSvc["document-service\nGo · Gin"]
        DocWorker["doc-worker\nGo · Temporal"]
        MinIO["MinIO\nObject Storage"]
    end

    subgraph search["Search Domain"]
        SearchSvc["search-service\nGo · Gin\n· Query proxy only"]
    end

    subgraph admin["Admin Domain"]
        AdminPortal["admin-portal-service\nNode.js"]
        UserMgmt["user-management-service\nNode.js"]
        ConfigSvc["config-service\nNode.js"]
        FeatureFlag["feature-flag-service\nNode.js"]
    end

    subgraph audit["Audit Log Domain"]
        AuditSvc["audit-service\nGo · Gin"]
    end

    subgraph observability["Observability"]
        Jaeger["Jaeger\nTracing"]
        Loki["Loki\nLogs"]
        Prometheus["Prometheus\nMetrics"]
        Grafana["Grafana"]
        Alertmanager["Alertmanager"]
        FluentBit["Fluent Bit"]
    end

    subgraph shared_infra["Shared Infrastructure"]
        Temporal["Temporal\nWorkflow Engine"]
        MongoDB[("MongoDB")]
        ClickHouse[("ClickHouse")]
        Redis[("Redis\nSession Cache")]
    end

    Client <-->|HTTPS| Traefik
    Client <-->|WebSocket · JWT| Centrifugo

    Traefik --> iam
    Traefik --> tenant
    Traefik --> chatbot
    Traefik --> knowledge
    Traefik --> search
    Traefik --> admin
    Traefik -->|audit event HTTP POST| AuditSvc

    Keycloak -->|user events| UserSvc

    OnboardSvc --> TenantSvc

    ChatSvc --> Temporal
    ChatSvc --> ClickHouse
    Temporal --> ChatWorker
    ChatWorker --> CLSLLM
    ChatWorker --> NATS
    NATS --> WorkerSync
    WorkerSync --> Centrifugo
    WorkerSync --> ClickHouse

    DocSvc --> MinIO
    DocSvc --> Temporal
    Temporal --> DocWorker
    DocWorker -->|"SendFile"| CLSAI["CLS AI\n(3rd-party)"]
    CLSAI -->|"POST /internal/cls-callback"| DocSvc
    DocWorker --> ChatSvc

    AuditSvc --> ClickHouse

    AdminPortal --> UserMgmt
    AdminPortal --> ConfigSvc
    AdminPortal --> FeatureFlag

    FluentBit --> Loki
    Prometheus --> Grafana
    Loki --> Grafana
    Jaeger --> Grafana
    Prometheus --> Alertmanager
```

---

## Danh sách component theo domain

### IAM — [identity-access.md](identity-access.md)
| Component | Lang / Tech | Vai trò |
|-----------|-------------|---------|
| Keycloak | Keycloak | Auth, JWT issuer, RBAC, SSO |
| user-service | Go · MongoDB | Profile mở rộng, preference, sync Keycloak events |

---

### Tenant Management — [tenant-management.md](tenant-management.md)
| Component | Lang / Tech | Vai trò |
|-----------|-------------|---------|
| tenant-service | Java · MongoDB | CRUD tenant, lifecycle, metadata |
| onboarding-service | Java · MongoDB | Provisioning workflow tự động khi có tenant mới |

---

### Chatbot — [chatbot.md](chatbot.md)
| Component | Lang / Tech | Vai trò |
|-----------|-------------|---------|
| chatbot-service | Go · Gin | REST API, nhận message, trigger workflow |
| worker | Go · Temporal | Gọi CLS AI LLM Interface streaming, publish token → NATS |
| worker-sync-chat | Go · NATS Consumer | Nhận token từ NATS, push Centrifugo, batch INSERT ClickHouse |
| NATS JetStream | NATS | Message broker, shard routing per chatID |
| Centrifugo | Centrifugo | WebSocket server, realtime token delivery |
| CLS AI (LLM) | External | LLM streaming inference qua interface provider-agnostic |

---

### Knowledge Management — [knowledge-management.md](knowledge-management.md)
| Component | Lang / Tech | Vai trò |
|-----------|-------------|---------|
| document-service | Go · Gin | CRUD document, ACL, presigned URL, trigger workflow, nhận CLS AI callback |
| doc-worker | Go · Temporal | Gửi file sang CLS AI, chờ callback signal, sync chatbot |
| MinIO | MinIO | Object storage, bucket per tenant |
| CLS AI | External (3rd-party) | OCR, text extract, indexing, callback khi xong |

---

### Search — [search.md](search.md)
| Component | Lang / Tech | Vai trò |
|-----------|-------------|---------|
| search-service | Go · Gin | Query proxy, forward sang CLS AI, tenant-scoped |

---

### Admin — [admin.md](admin.md)
| Component | Lang / Tech | Vai trò |
|-----------|-------------|---------|
| admin-portal-service | Node.js | Dashboard tổng quan, điều phối admin domain |
| user-management-service | Node.js | Lock/unlock/reset/impersonate user cross-tenant |
| config-service | Node.js | Global config, override per tenant |
| feature-flag-service | Node.js | Bật/tắt feature theo tenant/user/% rollout |

---

### Audit Log — [audit-log.md](audit-log.md)
| Component | Lang / Tech | Vai trò |
|-----------|-------------|---------|
| audit-middleware | Traefik Plugin · Go | Capture mọi request tại gateway, HTTP POST → audit-service |
| audit-service | Go · Gin | Ingest API (in-memory buffer → batch INSERT), Query API |

---

### Observability — [observability.md](observability.md)
| Component | Tech | Vai trò |
|-----------|------|---------|
| Fluent Bit | Fluent Bit | Thu thập stdout logs, enrich label, push → Loki |
| Jaeger | Jaeger | Distributed tracing store + UI |
| Loki | Grafana Loki | Log aggregation, query bằng LogQL |
| Prometheus | Prometheus | Metrics TSDB, alerting rules |
| Grafana | Grafana | Unified dashboard (logs + metrics + traces) |
| Alertmanager | Prometheus | Alert routing → Slack / PagerDuty / Email |

---

## Shared Infrastructure

| Resource | Dùng bởi | Ghi chú |
|----------|----------|---------|
| **Traefik** | Tất cả domain | API Gateway, JWT verify, rate limit, audit middleware |
| **Temporal** | Chatbot · Knowledge | Shared cluster, task queue riêng per domain |
| **MongoDB** | IAM · Tenant · Knowledge | Database per domain, không dùng chung collection |
| **ClickHouse** | Chatbot · Audit | Columnar store cho analytics + immutable audit log |
| **MinIO** | Knowledge Management | Object storage, bucket per tenant |
| **NATS JetStream** | Chatbot | Message broker streaming token LLM |
| **Centrifugo** | Chatbot | WebSocket server, realtime token delivery |
| **Redis** | IAM | Session cache |
| **Keycloak** | IAM + tất cả service qua JWT | Single source of truth cho auth |

---

## Frontend

| Layer | Tech |
|-------|------|
| UI Framework | React |

---

## Tổng số component Phase 1

| Loại | Số lượng |
|------|---------|
| Application services | 15 |
| Infrastructure (self-hosted) | 8 |
| External API | 1 (CLS AI — LLM + Search + OCR) |
| **Tổng** | **24** |

---

## Dependency map (domain → domain)

```
Traefik
  ├── → tất cả domain (proxy)
  └── → Audit Service (middleware)

Chatbot
  └── ← Knowledge Management (sync sau khi doc ready)

Knowledge Management
  └── → Search (trigger index workflow)
  └── → Chatbot (sync knowledge base)

Search
  ← Knowledge Management (nhận trigger)

Admin
  └── → IAM (impersonate, lock user)
  └── → tất cả domain (config, feature flag)

Observability
  └── ← tất cả service (metrics, logs, traces)
```
