# OpenTelemetry — Trazabilidad Distribuida

## Propósito

Rastrear cada transacción POS a través de todo el pipeline: desde la ingesta por FastAPI hasta la persistencia en PostgreSQL, pasando por Redis Streams y los 4 agentes. Cada span lleva un `trace_id` único que permite seguir el flujo completo incluso cuando los mensajes pasan por múltiples colas y servicios.

## Implementación

Cada servicio (`ingest`, `agent-router`, `agent-analyst`, `agent-remediator`, `agent-action`) incluye un módulo `telemetry.py` con:

| Función | Propósito |
|---|---|
| `init_tracing()` | Configura `TracerProvider` + exportador OTLP gRPC a `otel-collector:4317` + `FastAPIInstrumentor` |
| `inject_trace_context(dict)` | Inyecta cabecera `traceparent` en cada evento antes de `xadd` a Redis Streams |
| `extract_trace_context(dict)` | Context manager que activa el contexto OTel para el procesamiento del mensaje |
| `configure_structlog()` | Configura `structlog` con `JSONRenderer` e inyección de `trace_id`/`span_id` del span OTel activo |

## Spans por servicio

| Servicio | Span | Qué cubre |
|---|---|---|
| `ingest` | `ingest.publish` | Validación de payload y `XADD` a `transactions:raw` |
| `agent-router` | `router.process` | Validación de esquema, lectura de CB, decisión local/cloud, publicación a `transactions:enrichment` |
| `agent-analyst` | `analyst.process` | Llamada a Ollama/OpenRouter, validación Pydantic, publicación a `transactions:action` |
| `agent-action` | `action.process` | `INSERT ... ON CONFLICT` idempotente en Command DB |
| `agent-remediator` | `remediator.process` | Consumo de DLQ, llamada de reparación, reinyecto o DLQ-Final |

## Infraestructura

| Servicio | Imagen | Puerto | Propósito |
|---|---|---|---|
| **otel-collector** | `otel/opentelemetry-collector-contrib` | 4317 | Recibe OTLP, exporta a Jaeger |
| **jaeger** | `jaegertracing/all-in-one` | 16686 | UI de visualización de traces |

Variable de entorno en los 5 servicios: `OTEL_EXPORTER_OTLP_ENDPOINT=http://otel-collector:4317`.

## Propagador

Usa `opentelemetry.trace.propagation.tracecontext` (el propagador `opentelemetry.propagate` no existe en OpenTelemetry Python v1.30).

## Ejemplo de traza

Una transacción POS produce 6 spans encadenados (CHILD_OF):

```
ingest.publish → router.process → analyst.process → action.process
```

Cada span incluye el `trace_id` compartido, permitiendo filtrar en Jaeger por `traceID` y ver el flujo completo.

## Logs estructurados

Todos los logs usan `structlog` con `JSONRenderer`, incluyendo `trace_id` y `span_id` del span OTel activo. Ejemplo:

```json
{
  "event": "transaccion_ingestada",
  "trace_id": "f15e95900ad09fe6e0533ea7a7b96d8c",
  "span_id": "a1b2c3d4e5f6a7b8",
  "service": "ingest",
  "transaction_id": "tx_12345"
}
```

## Tests E2E

`scripts/test_e2e_level3.py` valida:
- 12 transacciones (7 local Ollama + 5 cloud OpenRouter)
- Trace ID consistente a través de todo el flujo
- Jaeger API devuelve traza completa con 6 spans
- CB se abre tras 5 fallos de OpenRouter (401)
