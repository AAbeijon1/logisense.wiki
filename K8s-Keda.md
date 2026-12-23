# K3s + KEDA — Auto-scaling y Plataforma

## Propósito

Desplegar LogiSense en un clúster K3s ligero con auto-scaling basado en eventos de Redis Streams mediante KEDA, permitiendo escalar los agentes automáticamente según la carga de trabajo.

## Manifiestos (`k8s/`)

| Archivo | Descripción |
|---|---|
| `namespace.yaml` | Namespace `logisense` |
| `redis.yaml` | Deployment + Service, redis:7-alpine, appendonly yes |
| `postgres.yaml` | Deployment + Service + ConfigMap con init SQL (incl. `30_alter_eval_db.sql` y tabla `llm_evaluations`) |
| `ollama.yaml` | Deployment + Service, ollama/ollama:latest, modelo llama3:8b |
| `fastapi-ingest.yaml` | Deployment + Service para la API de ingesta |
| `deployment-analyst.yaml` | Deployment del agent-analyst con `terminationGracePeriodSeconds: 30`, `preStop sleep 5`, replicas 1 |
| `service-analyst.yaml` | Service ClusterIP puerto 80→8080 |
| `scaledobject-analyst.yaml` | KEDA ScaledObject con trigger redis-streams |
| `deployment-evaluator.yaml` | Deployment del agent-evaluator (análogo a analyst) |
| `scaledobject-evaluator.yaml` | KEDA ScaledObject para el evaluador (stream `transactions:eval`) |
| `k8s/README.md` | Instrucciones de despliegue y validación |

## KEDA ScaledObject (ejemplo analyst)

```yaml
apiVersion: keda.sh/v1alpha1
kind: ScaledObject
metadata:
  name: scaledobject-analyst
  namespace: logisense
spec:
  scaleTargetRef:
    name: deployment-analyst
  minReplicaCount: 1
  maxReplicaCount: 5
  cooldownPeriod: 300
  triggers:
  - type: redis-streams
    metadata:
      address: redis://redis:6379
      streamName: transactions:main
      consumerGroup: analyst_group
      pendingEntriesThreshold: "5"
```

## Graceful Shutdown

Los consumidores (`agent-analyst`, `agent-evaluator`) manejan `SIGINT`/`SIGTERM`:
1. Reciben señal → loguean "senal_de_parada_recibida" y ponen `self.stop.set()`
2. El bucle `run()` respeta `self.stop.is_set()` (no inicia nuevos `XREADGROUP`)
3. Termina el mensaje en curso, ejecuta `XACK` antes de salir
4. Cierra recursos (`http.aclose`, `redis.aclose`, `pool.close`) en bloque `finally`

## Comandos de despliegue

```bash
# Crear clúster K3s
k3d cluster create logisense-cluster --port 8080:80@loadbalancer

# Instalar KEDA
helm repo add kedacore https://kedacore.github.io/charts
helm install keda kedacore/keda --namespace keda --create-namespace

# Importar imágenes
k3d image import logisense-*

# Desplegar manifiestos
kubectl apply -f k8s/

# Verificar
kubectl get pods -n logisense
kubectl get scaledobject -n logisense
```

## Tests E2E

`scripts/test_keda_scaling.py` valida:
- Estado inicial del clúster
- Burst de 50 transacciones fire-and-forget a API FastAPI
- Monitoreo 60s cada 5s
- Espera a cola vacía
- Scale-down tras cooldown
- Integridad XPENDING==0

**Nota:** Requiere clúster K3s real con kubectl y KEDA instalados. No se puede ejecutar en entorno sin clúster.
