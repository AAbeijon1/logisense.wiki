# Nivel 2 — Circuit Breaker Distribuido + Observabilidad + Resiliencia

## Resumen ejecutivo

**Nivel 2** añade resiliencia operativa al pipeline CQRS de LogiSense para que ninguna caída de dependencia externa (OpenRouter, PostgreSQL, Redis) bloquee el procesamiento de transacciones POS.

Publicado como **`v2.0.0`** en [GitHub Releases](https://github.com/AAbeijon1/logisense/releases/tag/v2.0.0).

## Qué incluye

| Componente | Descripción | Estado |
|---|---|---|
| **Circuit Breaker** | Estados CLOSED/OPEN/HALF_OPEN distribuidos en Redis | ✅ Implementado |
| **Observabilidad** | Estado del circuito en Redis + dashboard Streamlit | ✅ Implementado |
| **Centro de Resiliencia** | Pestaña frontend con badge global, degradados, clúster | ✅ Implementado |
| **Escalabilidad horizontal** | 3 réplicas de worker compartiendo estado en Redis | ✅ Implementado |
| **Tests E2E** | 4 tests cubriendo CB, observabilidad, distribuido, frontend | ✅ Todos pasan |

## Arquitectura de resiliencia

```
POS ──► FastAPI ──► Redis Streams ──► Consumer Worker (3 réplicas)
                                          │
                                          ▼
                                    Circuit Breaker (Redis)
                                          │
                                  OPEN ──► Fast-fail (<1s)
                                  CLOSED ──► OpenRouter (IA)
                                  HALF_OPEN ──► Prueba de recuperación
```

## Páginas relacionadas

- [Circuit Breaker](Circuit-Breaker.md) — detalle de estados, claves Redis, transición
- [Observabilidad](Observability.md) — métricas, dashboard, lecturas de Redis
- [Centro de Resiliencia](Resilience-Center.md) — pestaña frontend, secciones, UX
- [Roadmap](Roadmap.md) — plan de evolución Nivel 1 a 5

## Versiones

| Versión | Tag | Contenido |
|---|---|---|
| v1.0.0 | [`v1.0.0`](https://github.com/AAbeijon1/logisense/releases/tag/v1.0.0) | CQRS base: FastAPI → Redis Streams → Consumer Worker → Command DB → Projection → Query DB → Streamlit + Metabase |
| v2.0.0 | [`v2.0.0`](https://github.com/AAbeijon1/logisense/releases/tag/v2.0.0) | Circuit Breaker distribuido + Observabilidad + Centro de Resiliencia + 3 réplicas worker + 4 tests E2E |
