# TP Docker & Kubernetes

## Docker

### Build image
```bash
docker build -t hello-app:v1 .
```

### Run container
```bash
docker run -d -p 5000:5000 hello-app:v1
```

### Test
```bash
curl http://localhost:5000
```

---

## Kubernetes

### Deploy resources
```bash
kubectl apply -f pod.yaml
kubectl apply -f deployment.yaml
kubectl apply -f service-clusterip.yaml
kubectl apply -f service-nodeport.yaml
kubectl apply -f configmap.yaml
kubectl apply -f secret.yaml
kubectl apply -f pvc.yaml
kubectl apply -f pod-storage.yaml
```

### Scale deployment
```bash
kubectl scale deployment hello-deployment --replicas=3
```

### Verify resources
```bash
kubectl get all -A
```
