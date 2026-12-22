# Grafana — Dashboard MLOps de Operaciones

## Propósito

Proporcionar un dashboard operativo unificado para monitorear el costo de LLM, el volumen de tokens, la tasa de éxito de auto-remediación y el acceso a trazas Jaeger, todo en una sola vista.

## Infraestructura

| Servicio | Imagen | Puerto interno | Puerto host | Propósito |
|---|---|---|---|---|
| **grafana** | `grafana/grafana:latest` | 3000 | 3001 | Dashboard MLOps |

## Provisioning

El dashboard y los datasources se aprovisionan automáticamente mediante archivos YAML:

| Archivo | Propósito |
|---|---|
| `grafana/provisioning/datasources/datasources.yml` | Prometheus (http://prometheus:9090, default) + Jaeger (http://jaeger:16686) |
| `grafana/provisioning/dashboards/dashboard.yml` | Proveedor de tipo `file`, ruta `/etc/grafana/provisioning/dashboards`, `updateIntervalSeconds: 10` |
| `grafana/provisioning/dashboards/logisense-ops.json` | Dashboard con UID `logisense-ops` y 4 paneles |

## Paneles del dashboard

| Panel | Tipo | Consulta | Qué muestra |
|---|---|---|---|
| **Costo Total Estimado (USD)** | Stat | `sum(logisense_llm_cost_usd)` | Costo acumulado de llamadas LLM |
| **Tokens por Minuto por Modelo** | Time Series | `sum(rate(logisense_llm_tokens_total[1m])) by (model)` | Volumen de tokens por modelo LLM |
| **Tasa de Éxito de Remediación** | Gauge | `logisense_remediation_success_total` vs `logisense_remediation_failed_total` | Efectividad del auto-remediador |
| **Trazas Jaeger** | Text | — | Enlace dinámico a `http://localhost:16686` |

## Acceso

- URL: `http://localhost:3001`
- Usuario: `admin`
- Contraseña: `admin`
- Dashboard UID: `logisense-ops`

## Validación E2E

`scripts/test_dashboard_level3.py` valida:
- API Grafana `http://admin:admin@localhost:3001/api/dashboards/uid/logisense-ops` → HTTP 200, `provisioned: true`, 4 paneles con queries PromQL correctas
- API Prometheus `logisense_remediation_success_messages_total` → valor esperado
- API Prometheus `logisense_llm_tokens_total` → valor esperado
- 4/4 heartbeats de agente presentes
