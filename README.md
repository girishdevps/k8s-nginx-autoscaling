cat > README.md <<'EOF'
# Kubernetes Autoscaling Demo with NGINX

An NGINX deployment on Kubernetes that serves web pages from a persistent volume and scales with CPU load using a Horizontal Pod Autoscaler (HPA). BusyBox pods generate the traffic.

## Architecture

```
load-generator pods --> nginx-svc --> nginx pods (3 to 8)
                                          ^
                     metrics-server --> nginx-hpa

nginx pods --> local-pvc --> local-pv --> folder on one node
```

## What is included

| Resource | Details |
|---|---|
| Namespace | `day` |
| Deployment | `nginx-deployment`, `nginx:1.25`, starts with 3 replicas |
| Scheduling | `nodeSelector` `app=nginx`, toleration for `app=nginx:NoExecute` |
| Resources | Requests 100m CPU / 64Mi, limits 500m CPU / 128Mi |
| Rollout | RollingUpdate, `maxSurge: 1`, `maxUnavailable: 0` |
| Storage | `local-pv` and `local-pvc`, 1Gi, `ReadWriteOnce`, `Retain` |
| Service | `nginx-svc`, NodePort 32000 |
| HPA | `nginx-hpa`, 3 to 8 replicas, target 50% CPU |
| Load | `load-generator`, 3 pods with 30 request loops each |

## Files

- `app.yaml`: Namespace, Deployment and Service
- `persistent-volume.yaml`: PersistentVolume on one node
- `pv-claim.yaml`: PersistentVolumeClaim in `day`
- `autoscale.yaml`: HPA and load generator

## Prerequisites

- A Kubernetes cluster and `kubectl`
- metrics-server installed
- The volume folder created on the node named in `persistent-volume.yaml`
- That node labelled for NGINX:

```bash
kubectl label node <node-name> app=nginx
```

## Run

```bash
kubectl apply -f app.yaml
kubectl apply -f persistent-volume.yaml -f pv-claim.yaml
kubectl get pvc,pods -n day -o wide
```

To open NGINX, run this and visit http://localhost:8080:

```bash
kubectl port-forward svc/nginx-svc 8080:80 -n day
```

## Change the web page

The volume folder is mounted into every NGINX pod at `/usr/share/nginx/html/`. To find the folder on the node:

```bash
kubectl get pv local-pv -o jsonpath='{.spec.local.path}{"\n"}'
```

With kind, each node is a Docker container:

```bash
docker exec -it <node-name> sh
echo "<h1>Version 2</h1>" > <volume-folder>/index.html
exit
```

Refresh the browser. The change appears without restarting any pod. The data is lost if the node container is deleted.

## Load test

`autoscale.yaml` starts the load as soon as it is applied.

```bash
kubectl apply -f autoscale.yaml
kubectl get hpa -n day -w
```

In other terminals:

```bash
kubectl get pods -n day -w
kubectl top pods -n day
```

Stop the load (scale-down normally waits about 5 minutes):

```bash
kubectl delete deploy load-generator -n day
```

## Troubleshooting

| Problem | Check |
|---|---|
| HPA shows `<unknown>` | `kubectl top pods -n day` and metrics-server |
| Pods `Pending` | `kubectl describe pod <name> -n day` |
| PVC not found | The claim must be in namespace `day` |
| `403 Forbidden` | Add `index.html` to the volume folder |
| No scale-up | `kubectl scale deploy load-generator -n day --replicas=6` |

## Cleanup

```bash
kubectl delete namespace day
kubectl delete pv local-pv
```

## Next steps

- Add readiness and liveness probes
- Add Prometheus and Grafana
- Replace NGINX with a Flask API that has failure routes
- Build a self-healing agent
EOF
