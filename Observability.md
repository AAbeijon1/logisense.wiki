# Observabilidad

## Propósito

Exponer el estado del Circuit Breaker en tiempo real para que los operadores puedan ver cuándo el sistema está en modo degradado y por qué.

## Arquitectura

El Circuit Breaker publica su estado en Redis solo cuando cambia de estado (no en cada llamada), evitando ruido de escritura:

```json
{
  "state": "CLOSED",
  "last_transition_at": "2026-12-22T10:30:00Z",
  "consecutive_failures": 0,
  "worker_id": "workers-1"
}
```

Clave Redis: `logisense:health:circuit_breaker` (configurable vía `CB_HEALTH_KEY`).

## Escritura fire-and-forget

La publicación de salud se hace vía `asyncio.create_task`, por lo que:
- **Nunca bloquea el pipeline** de procesamiento de POS.
- Si Redis cae, solo se loguea un warning y se continúa.
- La observabilidad es informativa, no crítica para el funcionamiento.

## Lectura desde el dashboard

El dashboard Streamlit lee la clave con `@st.cache_data(ttl=3)` (actualización cada 3 segundos).

### Funciones de lectura

| Función | Qué lee | De dónde |
|---|---|---|
| `read_cb_state()` | `cb:state` | Redis |
| `read_cb_failures()` | `cb:failures` | Redis |
| `read_cb_health()` | `logisense:health:circuit_breaker` | Redis (JSON) |
| `count_degraded_transactions()` | Transacciones con insight de fallback | postgres-cmd (últimos 5 min) |
| `fetch_recent_degraded(limit)` | Últimas N transacciones degradadas | postgres-cmd |

## Métricas mostradas en el dashboard

| Métrica | Origen |
|---|---|
| Estado global | `cb:state` → badge 🟢/🟡/🔴 |
| Fallos consecutivos | `cb:failures` |
| Worker activo | `worker_id` del JSON de salud |
| Última transición | `last_transition_at` (ISO8601) |
| Transacciones degradadas | Conteo en postgres-cmd últimos 5 min |

## Tests E2E

- `scripts/test_observability_e2e.py` — 5 fases: verifica publicación en Redis, lectura desde Streamlit simulada, derivación "OPEN"/"MODO DEGRADADO", recuperación tras TTL. ✅
- `scripts/test_frontend_observability_e2e.py` — 3 fases: estado normal, degradación con 5 fallos, recuperación tras TTL. ✅
