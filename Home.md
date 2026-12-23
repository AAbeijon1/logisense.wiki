# Home — LogiSense Wiki

Welcome to the LogiSense wiki. LogiSense is an event-driven CQRS system for autonomous retail replenishment with real-time anomaly detection.

## System overview

LogiSense ingests POS transactions through a FastAPI API, publishes them to Redis Streams, persists them to a Command database with AI-powered anomaly detection, then projects them to a Query database for read-optimized consumption via Streamlit and Metabase.

## Wiki navigation

| Page | Description |
|---|---|
| [Architecture](Architecture.md) | Deep dive into the data flow, Write/Read side separation, and the Mermaid diagram. |
| [CQRS Pattern](CQRS-Pattern.md) | Why CQRS was chosen, how it maps to two PostgreSQL databases, and what is sacrificed (eventual consistency). |
| [Event Streaming](Event-Streaming.md) | Redis Streams vs alternatives, Consumer Groups, XACK, PEL, replay semantics. |
| [Data Resilience](Data-Resilience.md) | Watermarking, idempotency, exactly-once vs at-least-once, failure matrix. |
| [AI Integration](AI-Integration.md) | How OpenRouter generates anomaly insights, the deterministic rule, and the NULL fallback. |
| [Operations](Operations.md) | Runbook: how to start, run E2E validation, and troubleshoot common issues. |
| [Roadmap](Roadmap.md) | Evolution plan from Nivel 1 to Nivel 5. |
| [Nivel 2](Nivel-2.md) | Circuit Breaker distributed + Observability + Resilience Center (v2.0.0). |
| [Circuit Breaker](Circuit-Breaker.md) | CLOSED/OPEN/HALF_OPEN states, Redis keys, transitions, env vars. |
| [Observability](Observability.md) | Metrics, Streamlit dashboard, Redis health key, E2E tests. |
| [Resilience Center](Resilience-Center.md) | Dashboard tab #5: global status, degraded transactions, cluster view. |
| [Nivel 4](Nivel-4.md) | OpenTelemetry tracing + Prometheus metrics + Grafana MLOps dashboard (v4.0.0). |
| [OpenTelemetry](OpenTelemetry.md) | Distributed tracing, Jaeger, OTel collector, structured JSON logging. |
| [Prometheus](Prometheus.md) | GenAI metrics: tokens, cost, latency per LLM model. |
| [Grafana](Grafana.md) | MLOps dashboard: cost, tokens/min, remediation rate, Jaeger link. |
| [Nivel 5](Nivel-5.md) | LLM-as-a-Judge, K3s/KEDA auto-scaling, Edge Node store-and-forward (v5.0.0). |
| [Evaluador LLM](Evaluator.md) | Asynchronous LLM-as-a-Judge, Pydantic validation, trace_id correlation. |
| [Edge Node](Edge.md) | Store-and-Forward offline, SQLite WAL, zero external dependencies. |
| [K3s + KEDA](K8s-Keda.md) | Lightweight K3s cluster, KEDA auto-scaling, graceful shutdown. |

## Quick links

- **Repository**: https://github.com/AAbeijon1/logisense
- **README**: https://github.com/AAbeijon1/logisense#readme
- **License**: MIT © 2026 AAbeijon1
