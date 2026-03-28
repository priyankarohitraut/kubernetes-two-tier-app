# Two-Tier Application Deployment on Kubernetes

A containerized two-tier application (Nginx frontend + Flask backend) deployed on Kubernetes with proper resource organization.

## Architecture

```
User → NodePort (30080) → Nginx Frontend → ClusterIP → Flask Backend
```

## Tech Stack

- **Frontend:** Nginx (serves HTML, proxies API calls)
- **Backend:** Python Flask (REST API)
- **Containerization:** Docker
- **Orchestration:** Kubernetes (Minikube)
- **Tools:** kubectl, YAML, Git

## Project Structure

```
├── frontend/
│   ├── index.html          # Frontend UI
│   ├── nginx.conf          # Nginx config with reverse proxy
│   └── Dockerfile
├── backend/
│   ├── app.py              # Flask REST API
│   ├── requirements.txt
│   └── Dockerfile
├── k8s/
│   ├── namespace.yaml      # Separate namespace for the app
│   ├── configmap.yaml      # App configuration
│   ├── backend-deployment.yaml
│   ├── backend-service.yaml    # ClusterIP service
│   ├── frontend-deployment.yaml
│   └── frontend-service.yaml   # NodePort service
└── README.md
```

## How to Deploy

### 1. Build & Push Docker Images
```bash
# Backend
cd backend
docker build -t priyankarohitraut/two-tier-backend:latest .
docker push priyankarohitraut/two-tier-backend:latest

# Frontend
cd ../frontend
docker build -t priyankarohitraut/two-tier-frontend:latest .
docker push priyankarohitraut/two-tier-frontend:latest
```

### 2. Deploy on Minikube
```bash
minikube start

# Apply all manifests in order
kubectl apply -f k8s/namespace.yaml
kubectl apply -f k8s/configmap.yaml
kubectl apply -f k8s/backend-deployment.yaml
kubectl apply -f k8s/backend-service.yaml
kubectl apply -f k8s/frontend-deployment.yaml
kubectl apply -f k8s/frontend-service.yaml
```

### 3. Access the App
```bash
minikube service frontend-service -n two-tier-app
```

### 4. Verify
```bash
kubectl get all -n two-tier-app
kubectl get pods -n two-tier-app
```

## Self-Healing Test
```bash
# Delete a pod and watch Kubernetes recreate it
kubectl delete pod <pod-name> -n two-tier-app
kubectl get pods -n two-tier-app -w
```

## Key Concepts Used

- **Namespace** — isolates app resources
- **ConfigMap** — stores environment config
- **Deployments** — manages pod replicas (2 each)
- **Services** — ClusterIP (internal) & NodePort (external access)
- **ReplicaSets** — ensures desired pod count
- **Self-healing** — auto pod recreation on failure
