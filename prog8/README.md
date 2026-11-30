# Program 8: Pod Creation using YAML Descriptions and ConfigMap

Creates a Node.js HTTP server (`server.js`) stored in a Kubernetes `ConfigMap` (`nodejs-code-configmap`) and mounted into a `Pod` (`nodejs-app-pod`) running `node:11-alpine`.

## Files

- `server.js` — Standalone Node.js HTTP server listening on port `3000`.
- `nodejs-configmap.yaml` — `ConfigMap` storing `server.js`.
- `nodejs-pod.yaml` — `Pod` mounting `nodejs-code-configmap` at `/app` and executing `node /app/server.js`.

## Execution Steps

```bash
# 1. Start Minikube
minikube start

# 2. Apply ConfigMap and Pod
kubectl apply -f nodejs-configmap.yaml
kubectl apply -f nodejs-pod.yaml

# 3. Verify resources
kubectl get configmaps
kubectl get pods
kubectl describe pod nodejs-app-pod
kubectl logs nodejs-app-pod

# 4. Port-forward and test
kubectl port-forward pod/nodejs-app-pod 3000:3000
# Visit http://localhost:3000 -> Hello from Kubernetes Pod using a ConfigMap!
```
