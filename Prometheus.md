# Prometheus — Métricas GenAI y Operaciones

## Propósito

Exponer métricas de nivel aplicación para monitorear el uso de modelos LLM (tokens, costo, latencia) y la salud del pipeline de auto-remediación, expuestas a través de Prometheus.

## Métricas expuestas

| Métrica | Tipo | Atributos | Descripción |
|---|---|---|---|
| `logisense_llm_tokens_total` | Counter | `model`, `agent_name` | Tokens totales (input + output) por llamada LLM |
| `logisense_llm_cost_usd` | Counter | `model`, `agent_name` | Costo estimado en USD por llamada LLM |
| `logisense_remediation_success_total` | Counter | — | Mensajes remediados con éxito |
| `logisense_remediation_failed_total` | Counter | — | Mensajes enviados a DLQ-Final |

## Extracción de uso de LLM

La función `extract_llm_usage()` normaliza el formato de diferentes proveedores:

| Proveedor | Campo input | Campo output |
|---|---|---|
| OpenRouter (formato OpenAI) | `usage.prompt_tokens` | `usage.completion_tokens` |
| Ollama | `prompt_eval_count` | `eval_count` |

## Estimación de costos

La función `estimate_cost_usd()` calcula el costo estimado por llamada basada en el modelo usado. Modelos locales (Ollama) tienen costo 0.

## Infraestructura

| Servicio | Imagen | Puerto | Propósito |
|---|---|---|---|
| **otel-collector** | `otel/opentelemetry-collector-contrib` | 9464 | Recibe OTLP metrics, expone a Prometheus |
| **prometheus** | `prom/prometheus:latest` | 9090 | Scrape a otel-collector cada 5s |

## Consultas PromQL de ejemplo

| Consulta | Qué devuelve |
|---|---|
| `logisense_llm_tokens_total` | Contador total de tokens LLM |
| `sum(rate(logisense_llm_tokens_total[1m])) by (model)` | Tokens por minuto por modelo |
| `sum(logisense_llm_cost_usd)` | Costo total estimado en USD |
| `logisense_remediation_success_total` | Total de remediaciones exitosas |
| `logisense_remediation_failed_total` | Total de remediaciones fallidas (DLQ-Final) |

## Tests E2E

`scripts/test_e2e_level3_step2.py` valida:
- Contador `logisense_llm_tokens_total` = 2699 (agent-analyst, llama3:8b)
- Span `gen_ai.client` con atributos `gen_ai.*` y `finish_reason`
- Prometheus API responde correctamente
