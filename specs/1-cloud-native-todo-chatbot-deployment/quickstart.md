# Quickstart Guide: Cloud-Native Todo Chatbot Deployment

## Prerequisites

- Docker installed and running
- Minikube installed
- Helm 3.x installed
- kubectl installed
- Access to AI-assisted tools (Docker AI, kubectl-ai, kagent)

## Setup Instructions

### 1. Start Minikube Cluster

```bash
minikube start --cpus=4 --memory=8192 --disk-size=40g
minikube addons enable ingress
```

### 2. Prepare Docker for Minikube

```bash
eval $(minikube docker-env)
```

### 3. Build Docker Images

Using Docker AI (Gordon) to generate optimized Dockerfiles:
- Run Docker AI to create Dockerfiles for frontend and backend
- Build images with Docker:

```bash
docker build -t todo-chatbot-frontend:latest -f docker/frontend/Dockerfile .
docker build -t todo-chatbot-backend:latest -f docker/backend/Dockerfile .
```

### 4. Deploy with Helm

```bash
helm install todo-chatbot-release charts/todo-chatbot/ \
  --values config/helm-values-dev.yaml
```

### 5. Verify Deployment

Using kubectl-ai to check the deployment:

```bash
kubectl-ai get pods
kubectl-ai get services
kubectl-ai get ingress
```

### 6. Access the Application

Get the Minikube IP and access the application:

```bash
minikube ip
```

The application will be accessible at http://(minikube-ip)/

### 7. Analyze with kagent

Run kagent to analyze the cluster state:

```bash
kagent analyze
```

## Troubleshooting

If the deployment fails, check:
1. Minikube is running
2. Docker images are built and available
3. Values file contains correct configuration
4. Run kagent to identify issues

To uninstall:

```bash
helm uninstall todo-chatbot-release
```