# Program 10: Demonstrate Kubernetes Dashboard and CLI for Cluster Monitoring

Deploy an Nginx application on Minikube and monitor/manage cluster resources using both `kubectl` CLI and the Kubernetes Dashboard Web UI.

## Files

- `deployment.yaml` — `nginx-deployment` (`replicas: 2`, `nginx:latest`, container port `80`).
- `service.yaml` — `nginx-service` (`NodePort`, port `80` → `targetPort: 80`).

## Execution Steps

```bash
# 1. Start Minikube and launch Kubernetes Dashboard
minikube start --cpus=2 --memory=4096
minikube dashboard

# 2. Apply Deployment and Service
kubectl apply -f deployment.yaml
kubectl apply -f service.yaml

# 3. Monitor via CLI
kubectl get pods
kubectl get nodes
kubectl get svc
kubectl logs <pod-name>
kubectl describe pod <pod-name>

# 4. Access the Nginx application in browser
minikube service nginx-service

# 5. Cleanup
kubectl delete pods --all
kubectl delete svc --all
kubectl delete deployments --all
```
