# Edge Node — Store-and-Forward Offline

## Propósito

Proporcionar un nodo edge que opere 100% offline, encole transacciones localmente en SQLite WAL y las sincronice con el centro cuando hay conectividad, sin perder datos ni añadir latencia.

## Arquitectura

```
Edge (SQLite WAL) → [sync cada 10s] → Centro FastAPI (:8000) → Redis Streams → agent-router → ...
```

## Endpoint POST /ingest

| Parámetro | Descripción |
|---|---|
| `transaction_id` | UUID hex 32 (opcional, para pruebas de idempotencia) |
| `trace_id` | UUID hex 32 (generado automáticamente si no se provee) |
| `source_node_id` | Por variable de entorno `SOURCE_NODE_ID` |
| `payload` | JSON con datos de la transacción POS |

Respuesta: `202 Accepted {transaction_id, trace_id, status:"queued_local", source_node_id}`

## Tabla `queue_local` (SQLite)

| Columna | Tipo | Descripción |
|---|---|---|
| `transaction_id` | TEXT UNIQUE | Identificador único de la transacción |
| `trace_id` | TEXT | Trace ID OpenTelemetry |
| `source_node_id` | TEXT | Identificador del nodo edge |
| `payload` | JSON | Datos completos de la transacción |
| `status` | TEXT | pending/syncing/synced/failed |
| `created_at` | TIMESTAMP | Momento de encolado |
| `synced_at` | TIMESTAMP | Momento de sincronización exitosa |
| `retry_count` | INT | Número de reintentos de sincronización |
| `last_error` | TEXT | Último error de sincronización |

Índices en `status` y `transaction_id`.

## SyncTask

Cada 10 segundos (`SYNC_INTERVAL_S`):
1. Health check `GET /health` al centro
2. Si centro disponible (200): lee batch de 10 pendientes y POST a `/ingest` del centro con headers `traceparent` y `X-Source-Node-ID`
3. Respuesta 200/201/202/409 → `mark_synced`
4. Respuesta 5xx/timeout → `mark_failed` con backoff exponencial `2^retry_count`
5. Centro inaccesible → loguea "Centro inaccesible, modo offline activo"

## Variables de entorno

| Variable | Default | Descripción |
|---|---|---|
| `SOURCE_NODE_ID` | `edge-node-01` | Identificador del nodo edge |
| `CENTER_URL` | `http://fastapi-ingest:8000` | URL del centro FastAPI |
| `SYNC_INTERVAL_S` | `10` | Intervalo de sincronización en segundos |
| `BATCH_SIZE` | `10` | Tamaño de lote de sincronización |

## Propiedades clave

- **Cero dependencias externas**: solo SQLite + FastAPI + httpx (sin Redis ni PostgreSQL local)
- **Cero latencia añadida**: el edge solo encola, no procesa localmente
- **Idempotencia doble**: edge `ON CONFLICT DO UPDATE`; centro `ON CONFLICT DO NOTHING`
- **source_node_id propaga end-to-end**: desde el edge hasta PostgreSQL a través de todo el pipeline

## Tests E2E

`scripts/test_edge_deployment.py` valida:
- Centro caído → 10 mensajes encolados como `pending` en `queue_local`
- Red restaurada → 10 sincronizados (`synced`) / 0 pendientes
- Centro aceptó 10/10 transacciones
- `source_node_id='edge-plant-01'` en todas las respuestas
- `trace_ids` UUID hex 32 válidos 10/10
- Reinyectar 10 transacciones → sin duplicados en `transactions` (idempotencia)
