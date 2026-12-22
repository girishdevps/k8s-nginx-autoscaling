# Kubernetes Autoscaling Demo with NGINX

An NGINX deployment on Kubernetes that scales with CPU load using a Horizontal Pod Autoscaler (HPA). BusyBox pods generate the traffic.

## Architecture

```
load-generator pods --> nginx-svc --> nginx pods (3 to 8)
                                          ^
                     metrics-server --> nginx-hpa
```

## What is included

| Resource | Details |
|---|---|
| Namespace | `day` |
| Deployment | `nginx-deployment`, `nginx:1.25`, starts with 3 replicas |
| Scheduling | `nodeSelector` `app=nginx`, toleration for `app=nginx:NoExecute` |
| Resources | Requests 100m CPU / 64Mi, limits 500m CPU / 128Mi |
| Rollout | RollingUpdate, `maxSurge: 0`, `maxUnavailable: 1` |
| Service | `nginx-svc`, NodePort 32000 |
| HPA | `nginx-hpa`, 3 to 8 replicas, target 50% CPU |
| Load | `load-generator`, 3 pods with 30 request loops each |

## Files

- `app.yaml`: Namespace, Deployment and Service
- `autoscale.yaml`: HPA and load generator

## Prerequisites

- A Kubernetes cluster and `kubectl`
- metrics-server installed
- At least one node labelled for NGINX:

```bash
kubectl label node <node-name> app=nginx
```

The toleration only matters if that node is tainted with `app=nginx:NoExecute`. Adding this taint evicts pods that do not tolerate it.

## Run

```bash
kubectl apply -f app.yaml
kubectl get pods -n day
```

To open NGINX, run this and visit http://localhost:8080:

```bash
kubectl port-forward svc/nginx-svc 8080:80 -n day
```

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

Stop the load:

```bash
kubectl delete deploy load-generator -n day
```

Scale-down normally waits about 5 minutes.

## Results

Fill in from your own test run.

| Measurement | Value |
|---|---|
| Peak CPU utilisation | 120% |
| Maximum replicas reached | 10 |
| Time to first scale-up | 10sec |
| Time to scale back to 3 | 15-20sec |

## Troubleshooting

| Problem | Check |
|---|---|
| HPA shows `<unknown>` | `kubectl top pods -n day` and metrics-server |
| Pods `Pending` | `kubectl describe pod <name> -n day` |
| No scale-up | Add load: `kubectl scale deploy load-generator -n day --replicas=6` |

## Cleanup

```bash
kubectl delete namespace day
```

## Next steps

- Add readiness and liveness probes
- Add Prometheus and Grafana
- Replace NGINX with a Flask API that has failure routes
- Build a self-healing agent
