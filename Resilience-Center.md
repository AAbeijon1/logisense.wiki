# Centro de Resiliencia

## Propósito

Pestaña del dashboard Streamlit que centraliza la información de resiliencia del sistema: estado del Circuit Breaker, evidencia de degradación y visualización del clúster de workers.

## Ubicación

Pestaña #5 del dashboard: **🛡️ Centro de Resiliencia**

## Secciones

### 1. Indicador de Estado Global

Badge visual grande según el estado del Circuit Breaker:

| Badge | Estado | Significado |
|---|---|---|
| 🟢 | CLOSED | Todo normal, llamadas a OpenRouter activas |
| 🟡 | HALF_OPEN | Período de prueba, un worker probando recuperación |
| 🔴 | OPEN | Modo degradado, fast-fail sin llamada de red |

Meta cards junto al badge:
- **Estado**: CLOSED / OPEN / HALF_OPEN
- **Fallos CB**: contador de fallos consecutivos
- **Worker**: worker_id activo
- **Última transición**: timestamp ISO8601

### 2. Evidencia de Función

Muestra transacciones que pasaron por modo degradado (insight de fallback porque OpenRouter no estaba disponible):

- **Contador**: transacciones con fallback en los últimos 5 min
- **Tabla**: últimas 3 transacciones degradadas con su insight de fallback

Ejemplo de insight de fallback:
```
ALERTA: Cantidad >= 3 o Precio > 50. [IA No Disponible - Modo Degradado]
```

### 3. Visualización del Clúster

Panel informativo que indica que las 3 réplicas de worker (`workers-1`, `workers-2`, `workers-3`) comparten el mismo estado de Circuit Breaker en Redis, evitando thundering herd.

## Configuración visual

CSS reutilizado del dashboard (clases `ls-health-badge`, `ls-health-meta`). TTL de lecturas de Redis reducido a 3s (`@st.cache_data(ttl=3)`) para reflectir cambios de estado rápidamente.

## Tests E2E

- `scripts/test_frontend_observability_e2e.py` — 3 fases: estado normal (`state=None`), degradación (5 fallos → `cb:state=OPEN`, 5 transacciones degradadas en BD), recuperación tras TTL (`state=CLOSED`, `consecutive_failures=0`). ✅
