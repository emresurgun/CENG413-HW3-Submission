# CENG413 HW-3 — Kubernetes

Emre Şurğun - 230212034

## Deploy

```bash
kubectl apply -f k8s/
```

## Check

```bash
kubectl get pods
kubectl get services
kubectl get pvc
kubectl describe pod -l app=app
```

## Test

```bash
kubectl run curl-test --rm -i --restart=Never --image=curlimages/curl -- sh -c 'curl -i http://app:8080/health && curl -i http://app:8080/tasks'
```

## Observations

Both application and PostgreSQL Pods reached `Running` state. The PVC was `Bound`, and both `/health` and `/tasks` endpoints returned HTTP 200.

Repo link:https://github.com/emresurgun/CENG413-HW3-Submission
