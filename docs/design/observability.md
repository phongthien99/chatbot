# Observability — Component Design

**Tech stack:** Fluent Bit · Loki · Prometheus · Grafana · Alertmanager · Jaeger

---

## Kiến trúc tổng quan

```mermaid
flowchart TD
    subgraph services["Application Services"]
        S1["chatbot-service"]
        S2["tenant-service"]
        S3["user-service"]
        S4["admin-service"]
        SN["...other services"]
    end

    subgraph collection["Collection Layer"]
        FluentBit["Fluent Bit\nlog shipper"]
    end

    subgraph storage["Storage Layer"]
        Jaeger[("Jaeger\nTrace Store")]
        Loki[("Loki\nLog Store")]
        Prometheus[("Prometheus\nMetrics TSDB")]
    end

    subgraph visualization["Visualization & Alerting"]
        Grafana["Grafana\nDashboards"]
        Alertmanager["Alertmanager\nAlert Routing"]
    end

    subgraph notify["Notification Targets"]
        Email["Email / SMTP"]
        Slack["Slack Webhook"]
        PagerDuty["PagerDuty"]
    end

    services -->|"traces\nJaeger HTTP"| Jaeger
    services -->|"metrics\n/metrics scrape"| Prometheus
    services -->|"stdout logs\n(structured JSON)"| FluentBit

    FluentBit -->|"logs\nHTTP push"| Loki

    Jaeger --> Grafana
    Loki --> Grafana
    Prometheus --> Grafana
    Prometheus -->|"alert rules"| Alertmanager

    Alertmanager --> Email
    Alertmanager --> Slack
    Alertmanager --> PagerDuty
```

---

## Ba trụ cột Observability

| Trụ cột | Công cụ | Mô tả |
|---------|---------|-------|
| **Traces** | Jaeger | Theo dõi request xuyên suốt nhiều service |
| **Metrics** | Prometheus | Đo lường hiệu năng, SLA |
| **Logs** | Fluent Bit + Loki | Thu thập và truy vấn log tập trung |

---

## Components

### Jaeger
> Distributed tracing — xem một request đi qua bao nhiêu service, mỗi bước mất bao lâu

- Nhận traces từ service qua Jaeger HTTP API (port `14268`) hoặc Jaeger agent UDP
- Lưu trace data trên Elasticsearch hoặc Cassandra (production) / memory (dev)
- UI tích hợp vào Grafana qua Jaeger datasource
- Cho phép tìm trace theo: `service`, `operation`, `tag`, `duration`, `traceID`

**Span quan trọng cần instrument:**

| Service | Operation |
|---------|-----------|
| chatbot-service | `POST /api/chats/{id}/messages` |
| chatbot-service | `StartWorkflow` gRPC call |
| worker | `StreamLLMActivity` — Gemini call |
| worker-sync-chat | `CentrifugoPublish`, `ClickHouseInsert` |
| tenant-service | `ProvisionTenant` |
| user-service | `SyncKeycloakEvent` |

---

### Fluent Bit
> Log collector chạy như DaemonSet (K8s) hoặc sidecar — đẩy log về Loki

- Thu thập log từ `stdout`/`stderr` của tất cả container (structured JSON bắt buộc)
- Parse JSON log → enrich thêm label: `service`, `tenant_id`, `env`, `pod`
- Filter: bỏ health check log, giảm noise
- Output: HTTP push tới Loki

**Log format chuẩn (mọi service phải tuân thủ):**

```json
{
  "time": "2026-06-01T10:00:00Z",
  "level": "error",
  "service": "chatbot-service",
  "tenant_id": "tenant-abc",
  "trace_id": "4bf92f3577b34da6a3ce929d0e0e4736",
  "msg": "LLM call timeout",
  "latency_ms": 5023
}
```

---

### Loki
> Log aggregation — lưu và query log theo label, không index full-text

- Nhận log từ Fluent Bit qua HTTP push API
- Index chỉ theo label (`service`, `tenant_id`, `level`, `env`) — không index content → chi phí thấp
- Query bằng LogQL trong Grafana
- Retention: 30 ngày (on-premise), 90 ngày (SaaS)

**LogQL query ví dụ:**

```logql
# Lỗi của một tenant cụ thể
{tenant_id="tenant-abc", level="error"}

# Tất cả timeout trong 1 giờ qua
{service=~"chatbot.*"} |= "timeout" | json | latency_ms > 3000

# Rate error theo service
sum by (service) (rate({level="error"}[5m]))
```

---

### Prometheus
> Metrics time-series database — lưu và query số liệu hệ thống và business

- Nhận metrics từ OtelCollector qua remote write
- Scrape trực tiếp các service expose `/metrics` endpoint (Prometheus format)
- Retention: 15 ngày (raw), 1 năm (downsampled qua Thanos/VictoriaMetrics nếu cần)

**Metrics quan trọng cần expose:**

| Metric | Type | Mô tả |
|--------|------|-------|
| `http_request_duration_seconds` | Histogram | Latency per endpoint |
| `http_requests_total` | Counter | Request count, label: status, method |
| `llm_stream_duration_seconds` | Histogram | Gemini streaming latency |
| `llm_tokens_total` | Counter | Token count per tenant |
| `active_chat_sessions` | Gauge | Số session đang active |
| `temporal_workflow_executions_total` | Counter | Workflow count per status |
| `nats_publish_errors_total` | Counter | NATS publish failure |
| `tenant_provisioning_duration_seconds` | Histogram | Thời gian onboard tenant |

---

### Grafana
> Unified visualization — dashboard cho logs, metrics, traces trong một giao diện

- Datasource: Prometheus, Loki, Jaeger
- Role-based access: Platform admin xem tất cả, Tenant admin chỉ xem tenant của mình

**Dashboard cần có:**

| Dashboard | Datasource | Audience |
|-----------|-----------|---------|
| **Service Health** | Prometheus | Platform admin |
| **Request Latency (p50/p95/p99)** | Prometheus | Platform admin |
| **Error Rate per Service** | Prometheus + Loki | Platform admin |
| **LLM Performance** | Prometheus | Platform admin |
| **Tenant Usage** | Prometheus + ClickHouse | Tenant admin |
| **Log Explorer** | Loki | Platform admin |
| **Trace Explorer** | Jaeger | Platform admin |

---

### Alertmanager
> Alert routing — nhận alert từ Prometheus, route đến đúng kênh

- Nhận firing alert từ Prometheus Alerting Rules
- Group, deduplicate, throttle alert trước khi gửi
- Route theo severity và team

**Alert rules quan trọng:**

```yaml
# Service down
- alert: ServiceDown
  expr: up == 0
  for: 1m
  labels:
    severity: critical

# High error rate
- alert: HighErrorRate
  expr: rate(http_requests_total{status=~"5.."}[5m]) > 0.05
  for: 5m
  labels:
    severity: warning

# LLM latency cao
- alert: LLMHighLatency
  expr: histogram_quantile(0.95, llm_stream_duration_seconds_bucket) > 5
  for: 3m
  labels:
    severity: warning

# Tenant provisioning chậm
- alert: ProvisioningTimeout
  expr: histogram_quantile(0.95, tenant_provisioning_duration_seconds_bucket) > 30
  for: 2m
  labels:
    severity: critical
```

**Routing:**

```
severity=critical → PagerDuty + Slack #incidents
severity=warning  → Slack #alerts
severity=info     → Email daily digest
```

---

## Tenant isolation trong Observability

| Layer | Cơ chế |
|-------|--------|
| Logs (Loki) | Label `tenant_id` bắt buộc, Grafana dùng variable `$tenant_id` |
| Metrics (Prometheus) | Label `tenant_id` trên mọi business metric |
| Traces (Jaeger) | Span tag `tenant_id` từ JWT middleware |
| Grafana | Tenant admin role chỉ thấy dashboard filter theo tenant của mình |

---

## Non-functional targets

| Metric | Target |
|--------|--------|
| Log ingestion latency | ≤ 5s từ lúc service log → Loki |
| Trace ingestion latency | ≤ 2s |
| Grafana dashboard load | ≤ 3s |
| Alert firing latency | ≤ 2 phút từ incident → alert gửi đi |
| Log retention | 30 ngày (on-premise) |
| Metrics retention | 15 ngày raw |
