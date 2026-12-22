# Nivel 4 — Observabilidad MLOps: OpenTelemetry + Prometheus + Grafana

## Resumen ejecutivo

**Nivel 4** añade observabilidad de nivel producción al pipeline multi-agente de LogiSense: trazabilidad distribuida end-to-end con OpenTelemetry, métricas de GenAI (tokens, costo, latencia) con Prometheus, y dashboard de operaciones MLOps con Grafana.

Publicado como **`v4.0.0`** en [GitHub Releases](https://github.com/AAbeijon1/logisense/releases/tag/v4.0.0).

## Qué incluye

| Componente | Descripción | Estado |
|---|---|---|
| **OpenTelemetry Tracing** | Traces distribuidos end-to-end con Jaeger | ✅ Implementado |
| **Logging estructurado JSON** | structlog con correlación trace_id/span_id | ✅ Implementado |
| **Métricas GenAI (Prometheus)** | Tokens, costo, latencia por modelo LLM | ✅ Implementado |
| **Dashboard Grafana MLOps** | 4 paneles: costo, tokens/min, tasa remediación, Jaeger | ✅ Implementado |
| **Tests E2E** | Trazabilidad, métricas, dashboard | ✅ Todos pasan |

## Arquitectura de observabilidad

```
POS → FastAPI → Redis Streams → agent-router → agent-analyst → agent-action → PostgreSQL
  │           │           │           │           │           │
  └─┬─────────┴─┬─────────┴─┬─────────┴─┬─────────┴─┬─────────┘
    │           │           │           │           │
    OTLP gRPC   OTLP gRPC   OTLP gRPC   OTLP gRPC   OTLP gRPC
    │           │           │           │           │
    └───────────┴───────────┴───────────┴───────────┘
                    │
              otel-collector (4317)
                    │
         ┌──────────┴──────────┐
         │                     │
      Jaeger (16686)      Prometheus (9464)
      (traces)            (metrics)
                            │
                        Grafana (3001)
                        (dashboard MLOps)
```

## Páginas relacionadas

- [OpenTelemetry](OpenTelemetry.md) — Trazabilidad distribuida, spans semánticos, logging estructurado
- [Prometheus](Prometheus.md) — Métricas GenAI, tokens, costo, latencia
- [Grafana](Grafana.md) — Dashboard MLOps, paneles, provisioning
- [Roadmap](Roadmap.md) — Plan de evolución Nivel 1 a 5

## Versiones

| Versión | Tag | Contenido |
|---|---|---|
| v1.0.0 | [`v1.0.0`](https://github.com/AAbeijon1/logisense/releases/tag/v1.0.0) | CQRS base: FastAPI → Redis Streams → Consumer Worker → Command DB → Projection → Query DB → Streamlit + Metabase |
| v2.0.0 | [`v2.0.0`](https://github.com/AAbeijon1/logisense/releases/tag/v2.0.0) | Circuit Breaker distribuido + Observabilidad + Centro de Resiliencia + 3 réplicas worker |
| v3.0.0 | [`v3.0.0`](https://github.com/AAbeijon1/logisense/releases/tag/v3.0.0) | Multi-agente dinámico + DLQ + Auto-remediación + Observabilidad Redis |
| v4.0.0 | [`v4.0.0`](https://github.com/AAbeijon1/logisense/releases/tag/v4.0.0) | OpenTelemetry tracing + Prometheus metrics + Grafana MLOps dashboard |
