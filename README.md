# Kubernetes DevBoard Practice

This repository contains Kubernetes practice manifests for deploying a simple DevBoard application with frontend, backend, and PostgreSQL services inside a Kubernetes cluster.

## Project Structure

```text
.
├── namespace.yml
├── configmap.yml
├── secret.yml
├── postgres-deployment.yml
├── postgres-service.yml
├── backend-deployment.yml
├── backend-service.yml
├── deployment.yml
└── service.yml
```

## Application Components

### 1. Namespace

All resources are deployed inside the `devboard` namespace.

```bash
kubectl apply -f namespace.yml
```

### 2. ConfigMap

The ConfigMap stores non-sensitive configuration values and PostgreSQL initialization SQL scripts.

```bash
kubectl apply -f configmap.yml
```

### 3. Secret

The Secret stores sensitive database values such as PostgreSQL password and database name.

```bash
kubectl apply -f secret.yml
```

Note: In production, do not commit real secrets to GitHub. Use External Secrets, AWS Secrets Manager, HashiCorp Vault, or sealed secrets.

### 4. PostgreSQL

PostgreSQL is deployed inside the cluster and exposed internally using a ClusterIP service.

```bash
kubectl apply -f postgres-deployment.yml
kubectl apply -f postgres-service.yml
```

PostgreSQL service name:

```text
postgres
```

Backend connects to PostgreSQL using:

```text
postgres:5432
```

### 5. Backend

The backend service connects to PostgreSQL using the internal Kubernetes service DNS.

```bash
kubectl apply -f backend-deployment.yml
kubectl apply -f backend-service.yml
```

Backend environment variable example:

```text
POSTGRES_URL=postgres://$(POSTGRES_USER):$(POSTGRES_PASSWORD)@postgres:5432/$(POSTGRES_DB)?sslmode=disable
```

The `sslmode=disable` parameter is used because the local PostgreSQL container does not have SSL enabled.

### 6. Frontend

The frontend is deployed using a Kubernetes Deployment and exposed using a NodePort service.

```bash
kubectl apply -f deployment.yml
kubectl apply -f service.yml
```

Frontend NodePort:

```text
30080
```

Access the frontend using:

```text
http://EC2_PUBLIC_IP:30080
```

Make sure the EC2 Security Group allows inbound traffic on port `30080`.

## Apply All Manifests

Run the files in this order:

```bash
kubectl apply -f namespace.yml
kubectl apply -f configmap.yml
kubectl apply -f secret.yml
kubectl apply -f postgres-deployment.yml
kubectl apply -f postgres-service.yml
kubectl apply -f backend-deployment.yml
kubectl apply -f backend-service.yml
kubectl apply -f deployment.yml
kubectl apply -f service.yml
```

## Check Resources

```bash
kubectl get all -n devboard
```

Check pods:

```bash
kubectl get pods -n devboard
```

Check services:

```bash
kubectl get svc -n devboard
```

Check endpoints:

```bash
kubectl get endpoints -n devboard
```

## Debugging Commands

Check backend logs:

```bash
kubectl logs -n devboard deployment/devboard-backend-deployment --tail=100
```

Check PostgreSQL logs:

```bash
kubectl logs -n devboard deployment/postgres-deployment --tail=100
```

Check frontend logs:

```bash
kubectl logs -n devboard deployment/devboard-frontend-deployment --tail=100
```

Describe a pod:

```bash
kubectl describe pod POD_NAME -n devboard
```

Restart backend deployment:

```bash
kubectl rollout restart deployment/devboard-backend-deployment -n devboard
```

Check rollout status:

```bash
kubectl rollout status deployment/devboard-backend-deployment -n devboard
```

## Port Forwarding

Backend:

```bash
kubectl port-forward svc/backend -n devboard --address 0.0.0.0 8080:8080
```

Frontend:

```bash
kubectl port-forward svc/devboard-frontend-service -n devboard --address 0.0.0.0 8081:30080
```

## Direct Frontend Access

If using NodePort:

```text
http://EC2_PUBLIC_IP:30080
```

## Cleanup

Delete all resources in the namespace:

```bash
kubectl delete namespace devboard
```

Or delete individual resources:

```bash
kubectl delete -f service.yml
kubectl delete -f deployment.yml
kubectl delete -f backend-service.yml
kubectl delete -f backend-deployment.yml
kubectl delete -f postgres-service.yml
kubectl delete -f postgres-deployment.yml
kubectl delete -f secret.yml
kubectl delete -f configmap.yml
```

## Notes

This setup is suitable for Kubernetes learning and practice. For production, the setup should be improved with:

```text
Ingress with HTTPS
PersistentVolumeClaim for PostgreSQL
Readiness and liveness probes
Resource requests and limits
Versioned Docker images instead of latest
CI/CD pipeline
External secret management
Monitoring and logging
Database backups
RBAC and NetworkPolicy
```
