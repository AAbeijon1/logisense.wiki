# Roadmap

## Evolution plan

### Nivel 1 (current) — Foundation

- CQRS with Command and Query PostgreSQL databases.
- Redis Streams event bus with Consumer Groups.
- Watermark-based projection sync.
- Idempotent persistence (`ON CONFLICT`).
- Deterministic anomaly rule + OpenRouter optional enrichment.
- Streamlit dashboard and Metabase BI.
- Docker Compose orchestration (9 services).

### Nivel 2 ✅ — Reliability (publicado como v2.0.0)

- **Circuit Breaker**: stop calling OpenRouter after N consecutive failures; resume after cooldown. States: CLOSED / OPEN / HALF_OPEN. State 100% in Redis.
- **Observabilidad**: circuit state published to Redis (`logisense:health:circuit_breaker`) + Streamlit dashboard with @st.cache_data(ttl=3).
- **Centro de Resiliencia**: frontend tab with global status badge, degraded transactions counter, cluster visualization.
- **Escalabilidad horizontal**: 3 worker replicas sharing the same circuit breaker state in Redis.
- **Tests E2E**: 4 tests covering circuit breaker, observability, distributed CB, and frontend resilience. All passing.

_[DLQ, Multi-Model LLM routing, Stream compaction movidos a Nivel 3]_


### Nivel 3 — Distribution

- **Multi-agent orchestration**: multiple consumer workers with work stealing.
- **Distributed workers**: deploy consumers on separate hosts behind a load balancer.
- **Stream sharding**: partition `transactions:raw` by store_id or region for parallel processing.

### Nivel 4 ✅ — Observabilidad MLOps (publicado como v4.0.0)

- **OpenTelemetry tracing**: distributed tracing with Jaeger + OTel collector across ingest → router → analyst → action → remediator. Structured JSON logging with trace_id/span_id correlation.
- **Prometheus metrics**: GenAI metrics — `logisense_llm_tokens_total`, `logisense_llm_cost_usd`, `logisense_remediation_success_total`, `logisense_remediation_failed_total`. Semantic `gen_ai.client` spans.
- **Grafana dashboard**: `logisense-ops` dashboard (UID) with 4 panels: cost USD, tokens/min by model, remediation success rate, Jaeger link. Provisioned datasources: Prometheus + Jaeger.
- **Alerting via DLQ-Final**: messages that exhaust remediation attempts (2) are isolated to `transactions:dlq-final` for human alerting.

### Nivel 5 — Frontera

- **Multi-tenant**: isolate data per retail chain with row-level security.
- **Edge deployment**: run ingest API and workers on edge devices near stores.
- **Auto-scaling**: Kubernetes HPA based on stream consumer lag.
