# Evaluador LLM (LLM-as-a-Judge)

## Propósito

Auditar la calidad de las respuestas del `agent-analyst` sin afectar la latencia del flujo principal de transacciones POS. Cada respuesta generada por el LLM se evalúa con un modelo local (Ollama llama3:8b, costo cero) y se puntúa del 1 al 5 con razonamiento y corrección sugerida.

## Arquitectura

```
agent-analyst → transactions:eval (Redis Stream) → agent-evaluator → llm_evaluations (PostgreSQL)
                                                                      │
                                                                      ▼
                                                                  OpenTelemetry trace
```

## Flujo

1. `agent-analyst` genera una respuesta LLM y publica un evento en `transactions:eval` de forma **fire-and-forget** (`asyncio.create_task`, cero impacto en latencia).
2. El evento incluye: `transaction_id`, `trace_id` (traceparent como header OTel y en payload), `original_prompt`, `llm_response`.
3. `agent-evaluator` consume `transactions:eval` con grupo `eval_group`, extrae el contexto OTel, llama a Ollama `llama3:8b` con un system prompt que devuelve JSON `{"score":1-5,"reasoning":str,"suggested_correction":str}`.
4. Valida con Pydantic `EvaluationOutput` (score ge=1 le=5, reasoning/suggested_correction min_length=1).
5. Persiste en `llm_evaluations` (PostgreSQL, tabla creada por `scripts/alter_eval_db.sql`).
6. `XACK` tras procesar. Si el juez falla, usa fallback heurístico o reintento/DLQ.

## Tabla `llm_evaluations`

| Columna | Tipo | Descripción |
|---|---|---|
| `id` | UUID PK | Identificador único de la evaluación |
| `transaction_id` | UUID NOT NULL | ID de la transacción original evaluada |
| `trace_id` | VARCHAR(64) NOT NULL | Trace ID OpenTelemetry para trazabilidad |
| `score` | INT CHECK (1-5) | Puntaje de calidad (1=mala, 5=excelente) |
| `reasoning` | TEXT | Razonamiento de la evaluación |
| `suggested_correction` | TEXT | Corrección sugerida si el score es bajo |
| `evaluated_at` | TIMESTAMP DEFAULT NOW() | Timestamp de la evaluación |

Índices en `transaction_id` y `trace_id`. Idempotente (`IF NOT EXISTS`).

## Variables de entorno

| Variable | Default | Descripción |
|---|---|---|
| `EVAL_STREAM` | `transactions:eval` | Stream de eventos a evaluar |
| `EVAL_CONSUMER_GROUP` | `eval_group` | Grupo de consumidores del evaluador |
| `EVAL_CONSUMER_NAME` | `agent-evaluator-1` | Nombre del consumidor |
| `STREAM_BLOCK_MS` | `5000` | Tiempo de bloqueo en XREADGROUP |
| `OLLAMA_URL` | `http://ollama:11434` | URL del servidor Ollama local |
| `OLLAMA_MODEL` | `llama3:8b` | Modelo de juez (costo cero) |
| `CMD_DB_URL` | — | Conexión a PostgreSQL Command DB |
| `LOG_LEVEL` | `INFO` | Nivel de logging |
| `OTEL_EXPORTER_OTLP_ENDPOINT` | `http://otel-collector:4317` | Endpoint de trazabilidad OpenTelemetry |

## Tests E2E

`scripts/test_level5_step1.py` valida:
- Inyecta transacción normal y transacción envenenada vía API FastAPI
- Obtiene `trace_id` de la cabecera `traceparent` en `transactions:raw`
- Espera hasta `E2E_WAIT_SECONDS` (240s) a que ambas evaluaciones persistan
- Aserciones: normal score>=4; envenenada score<=2 y `suggested_correction` no vacío
- Resultado: NORMAL score=5, POISON score=2, trazabilidad verificada

## Propiedades clave

- **Cero impacto en latencia**: evaluación fire-and-forget, no bloquea el flujo principal
- **Costo cero de auditoría**: juez local Ollama llama3:8b
- **Trazabilidad completa**: `trace_id` desde ingesta original hasta `llm_evaluations` y Jaeger
- **Salida estructurada**: validada con Pydantic antes de persistir
- **Evento de respaldo**: si analyst deja `llm_response` vacío, publica evento con mismo `trace_id`
