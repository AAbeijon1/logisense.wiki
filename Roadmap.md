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

### Nivel 4 — Observability

- **MLOps**: track anomaly rule performance, false positive/negative rates.
- **OpenTelemetry**: distributed tracing across API → Stream → Worker → DB.
- **Alerting**: PagerDuty/Slack alerts on stream lag, worker crashes, or DB replication delay.

### Nivel 5 — Frontera

- **Multi-tenant**: isolate data per retail chain with row-level security.
- **Edge deployment**: run ingest API and workers on edge devices near stores.
- **Auto-scaling**: Kubernetes HPA based on stream consumer lag.
