# Circuit Breaker

## Propósito

Proteger las llamadas a OpenRouter (y futuras dependencias externas) de fallos en cascada. Si el servicio de IA está lento o caído, el Circuit Breaker evita que el pipeline de POS se bloquee esperando respuestas que nunca llegarán.

## Estados

| Estado | Significado | Acción |
|---|---|---|
| **CLOSED** | Todo normal. Las llamadas pasan. | Los fallos se cuentan en `cb:failures`. |
| **OPEN** | Demasiados fallos consecutivos. | Fast-fail inmediato, **sin llamada de red**. TTL de `CB_RECOVERY_TIMEOUT` segundos. |
| **HALF_OPEN** | Período de prueba tras el TTL. | Un solo worker ejecuta la llamada de prueba. Los demás usan fallback. |

## Transiciones

```
CLOSED ──(fallos >= umbral)──► OPEN ──(TTL expira)──► HALF_OPEN
                                      ▲                 │
                                      │                 └─(éxito)──► CLOSED
                                      │                 └─(fallo)──┴──► OPEN
```

## Implementación

- **Estado 100% en Redis** (no en memoria local): claves atómicas `cb:state` y `cb:failures`.
- **3 réplicas de worker** comparten el mismo circuito sin thundering herd.
- `SET cb:state HALF_OPEN NX EX recovery_timeout`: solo un worker gana la carrera de recuperación.
- **Fast-fail inmediato** si `cb:state == OPEN` (sin llamada de red).
- `ex=int(recovery_timeout)` porque Redis-py 5.0 rechaza float.
- `XACK` siempre se ejecuta (insight real o fallback): nunca deja mensaje atascado.

## Claves Redis

| Clave | Tipo | Descripción |
|---|---|---|
| `cb:state` | string | `CLOSED` \| `OPEN` \| `HALF_OPEN` |
| `cb:failures` | integer | Contador de fallos consecutivos |
| `logisense:health:circuit_breaker` | JSON | Salud para el dashboard (state, last_transition_at, consecutive_failures, worker_id) |

## Variables de entorno

| Variable | Default | Descripción |
|---|---|---|
| `CB_FAILURE_THRESHOLD` | `5` | Fallos consecutivos para abrir el circuito |
| `CB_RECOVERY_TIMEOUT` | `15` | Segundos antes de probar recuperación (HALF_OPEN) |
| `CB_TIMEOUT_SECONDS` | `3` | Timeout de cada llamada a OpenRouter |
| `WORKER_ID` | `worker-1` (o hostname) | Identificador del worker para el dashboard |

## Tests E2E

- `scripts/test_circuit_breaker_e2e.py` — 4 fases: CLOSED → OPEN → HALF_OPEN → CLOSED. XACK siempre ejecutado. ✅
- `scripts/test_distributed_cb_e2e.py` — 3 fases: 5 fallos → OPEN; thundering herd con 3 workers → 0 llamadas al mock, 3 CircuitBreakerError; recuperación → 1 ganador SET NX, 2 fallback, final CLOSED. ✅

## Relación con ADRs

Ver [`ADR-005: Deterministic anomaly rule + AI as optional enrichment`](https://github.com/AAbeijon1/logisense/blob/main/docs/adr/ADR-005-deterministic-ai.md).
