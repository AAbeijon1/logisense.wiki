# Nivel 5 — LLM-as-a-Judge, K3s/KEDA Auto-scaling, Edge Node

## Resumen ejecutivo

**Nivel 5** lleva LogiSense a producción edge y gobernanza de IA: evaluación automática de respuestas LLM, orquestación en clúster K3s con auto-scaling KEDA, y nodos edge con store-and-forward 100% offline.

Publicado como **`v5.0.0`** en [GitHub Releases](https://github.com/AAbeijon1/logisense/releases/tag/v5.0.0).

## Qué incluye

| Componente | Descripción | Estado |
|---|---|---|
| **LLM-as-a-Judge** | Agente evaluador asíncrono que audita respuestas del agent-analyst | ✅ Implementado |
| **K3s + KEDA** | Clúster ligero con auto-scaling basado en Redis Streams | ✅ Implementado (manifiestos) |
| **Graceful Shutdown** | Cierre ordenado de agentes con XACK antes de salir | ✅ Implementado |
| **Edge Node** | Nodo edge con SQLite WAL, store-and-forward, cero dependencias externas | ✅ Implementado |

## Arquitectura de Nivel 5

```
POS → Edge (SQLite WAL) → [sync] → FastAPI Ingest → Redis Streams
                                    │
                                    ▼
                            agent-router → agent-analyst → agent-action → PostgreSQL
                                                  │
                                                  ▼
                                           agent-evaluator (LLM-as-a-Judge)
                                                  │
                                           llm_evaluations (PostgreSQL)
```

## Páginas relacionadas

- [Nivel-5](Nivel-5.md) — resumen ejecutivo y versiones
- [Evaluador LLM](Evaluator.md) — LLM-as-a-Judge, scoring, Pydantic, trazabilidad
- [Edge Node](Edge.md) — Store-and-Forward offline, SQLite, sincronización
- [K3s + KEDA](K8s-Keda.md) — Clúster ligero, auto-scaling, graceful shutdown
- [Roadmap](Roadmap.md) — Plan de evolución Nivel 1 a 5

## Versiones

| Versión | Tag | Contenido |
|---|---|---|
| v1.0.0 | [`v1.0.0`](https://github.com/AAbeijon1/logisense/releases/tag/v1.0.0) | CQRS base: FastAPI → Redis Streams → Consumer Worker → Command DB → Projection → Query DB → Streamlit + Metabase |
| v2.0.0 | [`v2.0.0`](https://github.com/AAbeijon1/logisense/releases/tag/v2.0.0) | Circuit Breaker distribuido + Observabilidad + Centro de Resiliencia + 3 réplicas worker |
| v3.0.0 | [`v3.0.0`](https://github.com/AAbeijon1/logisense/releases/tag/v3.0.0) | Multi-agente dinámico + DLQ + Auto-remediación + Observabilidad Redis |
| v4.0.0 | [`v4.0.0`](https://github.com/AAbeijon1/logisense/releases/tag/v4.0.0) | OpenTelemetry tracing + Prometheus metrics + Grafana MLOps dashboard |
| v5.0.0 | [`v5.0.0`](https://github.com/AAbeijon1/logisense/releases/tag/v5.0.0) | LLM-as-a-Judge + K3s/KEDA + Edge Node store-and-forward |
