# Program 9: Pods, Labels & Namespaces

Organize Kubernetes pods using labels and namespaces (`dev` and `prod`) on Minikube.

## Files

- `namespaces.yaml` — Defines `dev` and `prod` namespaces.
- `pods.yaml` — Defines `frontend-pod` and `backend-pod` (`nginx` on port `80`) in both `dev` and `prod` namespaces with `app` and `env` labels.

## Execution Steps

```bash
# 1. Start and verify Minikube
minikube start
minikube status

# 2. Generate manifests (optional — already included in this folder)
kubectl create namespace dev --dry-run=client -o yaml > namespaces.yaml
echo '---' >> namespaces.yaml
kubectl create namespace prod --dry-run=client -o yaml >> namespaces.yaml

kubectl run frontend-pod --image=nginx --port=80 --labels='app=frontend,env=dev' -n dev --dry-run=client -o yaml > pods.yaml
echo '---' >> pods.yaml
kubectl run frontend-pod --image=nginx --port=80 --labels='app=frontend,env=prod' -n prod --dry-run=client -o yaml >> pods.yaml
echo '---' >> pods.yaml
kubectl run backend-pod --image=nginx --port=80 --labels='app=backend,env=dev' -n dev --dry-run=client -o yaml >> pods.yaml
echo '---' >> pods.yaml
kubectl run backend-pod --image=nginx --port=80 --labels='app=backend,env=prod' -n prod --dry-run=client -o yaml >> pods.yaml

# 3. Apply manifests
kubectl apply -f namespaces.yaml
kubectl apply -f pods.yaml

# 4. Inspect namespaces and pods
kubectl get namespaces
kubectl get pods -A
kubectl get pods -n dev -l app=frontend
kubectl get pods -n prod -l app=backend

# 5. Manage pod labels
kubectl label pod frontend-pod -n dev team=payments
kubectl label pod backend-pod -n prod env=stage --overwrite
kubectl label pod frontend-pod -n dev env- team-
kubectl get pod frontend-pod -n dev --show-labels
kubectl get pod backend-pod -n prod --show-labels

# 6. Cleanup
kubectl delete pods --all -n dev
kubectl delete pods --all -n prod
kubectl delete namespaces dev prod
minikube stop
```
