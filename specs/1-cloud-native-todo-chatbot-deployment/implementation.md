# Implementation Guide: Cloud-Native Todo Chatbot Deployment

**Feature**: Cloud-Native Todo Chatbot Deployment
**Date**: 2026-02-07
**Branch**: 1-cloud-native-todo-chatbot-deployment
**Input**: tasks.md with 40 atomic tasks for containerization, Helm chart creation, and Kubernetes deployment

---

## Phase 1: Project Setup

**T001** Install and verify Docker, Minikube, and Helm on development environment
```
# Check if tools are installed
docker --version
minikube version
helm version

# If not installed, install via package manager (macOS example):
# brew install docker docker-compose minikube helm
# For Windows/Linux, follow official installation guides
```

**T002** Initialize project directory structure with docker/, charts/, config/ directories
```
mkdir -p docker/frontend docker/backend charts/todo-chatbot/{templates,charts} config
touch docker/frontend/.gitkeep docker/backend/.gitkeep
touch charts/todo-chatbot/{Chart.yaml,values.yaml,.gitkeep}
touch config/.gitkeep
```

**T003** Install and verify AI-assisted DevOps tools: Docker AI (Gordon), kubectl-ai, kagent
```
# Verify tools are available (installation method varies by platform)
which gordon || echo "Docker AI (Gordon) not found"
which kubectl-ai || echo "kubectl-ai not found"
which kagent || echo "kagent not found"

# Fallback: Verify standard tools
kubectl version --client
docker version
helm version
```

**T004** Set up Minikube cluster with recommended resource allocation (4 CPUs, 8GB RAM)
```
# Start Minikube with specified resources
minikube start --cpus=4 --memory=8192 --disk-size=40g

# Verify cluster is ready
kubectl get nodes
```

---

## Phase 2: Containerization

**T005 [P]** Use Docker AI (Gordon) to generate optimized Dockerfile for frontend application
```
# Navigate to frontend directory
cd docker/frontend

# Use Docker AI to generate Dockerfile
gordon create .

# Fallback: Manual Dockerfile creation
# cat > Dockerfile << EOF
# FROM node:18-alpine AS builder
# WORKDIR /app
# COPY package*.json ./
# RUN npm ci --only=production
# COPY . .
# RUN npm run build
#
# FROM node:18-alpine
# WORKDIR /app
# COPY --from=builder /app/dist ./dist
# COPY --from=builder /app/node_modules ./node_modules
# EXPOSE 3000
# CMD ["npm", "start"]
# EOF
```

**T006 [P]** Use Docker AI (Gordon) to generate optimized Dockerfile for backend application
```
# Navigate to backend directory
cd docker/backend

# Use Docker AI to generate Dockerfile
gordon create .

# Fallback: Manual Dockerfile creation
# cat > Dockerfile << EOF
# FROM python:3.11-slim AS builder
# WORKDIR /app
# COPY requirements.txt .
# RUN pip install --no-cache-dir -r requirements.txt
#
# FROM python:3.11-slim
# WORKDIR /app
# COPY --from=builder /app/venv /venv
# COPY . .
# EXPOSE 8000
# CMD ["python", "app.py"]
# EOF
```

**T007 [P]** Build frontend Docker image tagged as todo-chatbot-frontend:latest
```
# Build the frontend image
cd docker/frontend
gordon build --tag todo-chatbot-frontend:latest .

# Fallback: Standard Docker build
# docker build -t todo-chatbot-frontend:latest .
```

**T008 [P]** Build backend Docker image tagged as todo-chatbot-backend:latest
```
# Build the backend image
cd docker/backend
gordon build --tag todo-chatbot-backend:latest .

# Fallback: Standard Docker build
# docker build -t todo-chatbot-backend:latest .
```

**T009 [P]** Validate Docker images with Docker AI analysis for security and efficiency
```
# Analyze frontend image
gordon analyze todo-chatbot-frontend:latest

# Analyze backend image
gordon analyze todo-chatbot-backend:latest

# Fallback: Standard Docker scan (if available)
# docker scan todo-chatbot-frontend:latest
# docker scan todo-chatbot-backend:latest
```

---

## Phase 3: Helm Chart Creation

**T010** Create Helm chart structure for todo-chatbot umbrella chart
```
# Create the main chart structure
cd charts
helm create todo-chatbot
rm -rf todo-chatbot/templates/*
```

**T011** Create frontend-specific Helm chart with deployment, service, and HPA templates
```
# Create frontend subchart
cd charts
helm create todo-chatbot-frontend

# Clean up default templates
rm -rf todo-chatbot-frontend/templates/*

# Create deployment template
cat > todo-chatbot-frontend/templates/deployment.yaml << EOF
apiVersion: apps/v1
kind: Deployment
metadata:
  name: {{ include "todo-chatbot-frontend.fullname" . }}
  labels:
    {{- include "todo-chatbot-frontend.labels" . | nindent 4 }}
spec:
  {{- if not .Values.autoscaling.enabled }}
  replicas: {{ .Values.frontend.replicaCount }}
  {{- end }}
  selector:
    matchLabels:
      {{- include "todo-chatbot-frontend.selectorLabels" . | nindent 6 }}
  template:
    metadata:
      {{- with .Values.podAnnotations }}
      annotations:
        {{- toYaml . | nindent 8 }}
      {{- end }}
      labels:
        {{- include "todo-chatbot-frontend.selectorLabels" . | nindent 8 }}
    spec:
      containers:
        - name: {{ .Chart.Name }}
          image: "{{ .Values.frontend.image.repository }}:{{ .Values.frontend.image.tag }}"
          imagePullPolicy: {{ .Values.frontend.image.pullPolicy }}
          ports:
            - name: http
              containerPort: {{ .Values.frontend.service.port }}
              protocol: TCP
          livenessProbe:
            httpGet:
              path: /
              port: http
          readinessProbe:
            httpGet:
              path: /
              port: http
          resources:
            {{- toYaml .Values.frontend.resources | nindent 12 }}
      {{- with .Values.nodeSelector }}
      nodeSelector:
        {{- toYaml . | nindent 8 }}
      {{- end }}
      {{- with .Values.affinity }}
      affinity:
        {{- toYaml . | nindent 8 }}
      {{- end }}
      {{- with .Values.tolerations }}
      tolerations:
        {{- toYaml . | nindent 8 }}
      {{- end }}
EOF
```

**T012** Create backend-specific Helm chart with deployment, service, and HPA templates
```
# Create backend subchart
cd charts
helm create todo-chatbot-backend

# Clean up default templates
rm -rf todo-chatbot-backend/templates/*

# Create deployment template
cat > todo-chatbot-backend/templates/deployment.yaml << EOF
apiVersion: apps/v1
kind: Deployment
metadata:
  name: {{ include "todo-chatbot-backend.fullname" . }}
  labels:
    {{- include "todo-chatbot-backend.labels" . | nindent 4 }}
spec:
  {{- if not .Values.autoscaling.enabled }}
  replicas: {{ .Values.backend.replicaCount }}
  {{- end }}
  selector:
    matchLabels:
      {{- include "todo-chatbot-backend.selectorLabels" . | nindent 6 }}
  template:
    metadata:
      {{- with .Values.podAnnotations }}
      annotations:
        {{- toYaml . | nindent 8 }}
      {{- end }}
      labels:
        {{- include "todo-chatbot-backend.selectorLabels" . | nindent 8 }}
    spec:
      containers:
        - name: {{ .Chart.Name }}
          image: "{{ .Values.backend.image.repository }}:{{ .Values.backend.image.tag }}"
          imagePullPolicy: {{ .Values.backend.image.pullPolicy }}
          ports:
            - name: http
              containerPort: {{ .Values.backend.service.port }}
              protocol: TCP
          envFrom:
            - configMapRef:
                name: {{ include "todo-chatbot-backend.fullname" . }}-config
            - secretRef:
                name: {{ include "todo-chatbot-backend.fullname" . }}-secrets
          livenessProbe:
            httpGet:
              path: /health
              port: http
          readinessProbe:
            httpGet:
              path: /ready
              port: http
          resources:
            {{- toYaml .Values.backend.resources | nindent 12 }}
      {{- with .Values.nodeSelector }}
      nodeSelector:
        {{- toYaml . | nindent 8 }}
      {{- end }}
      {{- with .Values.affinity }}
      affinity:
        {{- toYaml . | nindent 8 }}
      {{- end }}
      {{- with .Values.tolerations }}
      tolerations:
        {{- toYaml . | nindent 8 }}
      {{- end }}
EOF
```

**T013** Generate values.yaml with default configurations for local development
```
cat > todo-chatbot/values.yaml << EOF
# Default values for todo-chatbot.
# This is a YAML-formatted file.
# Declare variables to be passed into your templates.

frontend:
  replicaCount: 1
  image:
    repository: todo-chatbot-frontend
    pullPolicy: IfNotPresent
    # Overrides the image tag whose default is the chart appVersion.
    tag: ""
  service:
    type: ClusterIP
    port: 80
  ingress:
    enabled: false
    className: ""
    hosts:
      - host: chart-example.local
        paths:
          - path: /
            pathType: ImplementationSpecific
    tls: []
  resources:
    limits:
      cpu: 100m
      memory: 128Mi
    requests:
      cpu: 100m
      memory: 128Mi
  autoscaling:
    enabled: false
    minReplicas: 1
    maxReplicas: 100
    targetCPUUtilizationPercentage: 80
    targetMemoryUtilizationPercentage: 80

backend:
  replicaCount: 1
  image:
    repository: todo-chatbot-backend
    pullPolicy: IfNotPresent
    # Overrides the image tag whose default is the chart appVersion.
    tag: ""
  service:
    type: ClusterIP
    port: 80
  resources:
    limits:
      cpu: 100m
      memory: 128Mi
    requests:
      cpu: 100m
      memory: 128Mi
  autoscaling:
    enabled: false
    minReplicas: 1
    maxReplicas: 100
    targetCPUUtilizationPercentage: 80
    targetMemoryUtilizationPercentage: 80

configmap:
  apiEndpoint: "http://todo-chatbot-backend:80"
  environment: "development"

secrets:
  aiApiKey: "changeme"
  jwtSecret: "changeme"
EOF
```

**T014** Implement ConfigMap templates in Helm charts for non-sensitive configuration
```
cat > charts/todo-chatbot/templates/configmap.yaml << EOF
apiVersion: v1
kind: ConfigMap
metadata:
  name: {{ include "todo-chatbot.fullname" . }}-config
  labels:
    {{- include "todo-chatbot.labels" . | nindent 4 }}
data:
  apiEndpoint: {{ .Values.configmap.apiEndpoint | quote }}
  environment: {{ .Values.configmap.environment | quote }}
EOF
```

**T015** Implement Secret templates in Helm charts for sensitive configuration
```
cat > charts/todo-chatbot/templates/secrets.yaml << EOF
apiVersion: v1
kind: Secret
metadata:
  name: {{ include "todo-chatbot.fullname" . }}-secrets
  labels:
    {{- include "todo-chatbot.labels" . | nindent 4 }}
type: Opaque
data:
  aiApiKey: {{ .Values.secrets.aiApiKey | b64enc | quote }}
  jwtSecret: {{ .Values.secrets.jwtSecret | b64enc | quote }}
EOF
```

**T016** Implement Ingress template for external access to frontend
```
cat > charts/todo-chatbot/templates/ingress.yaml << EOF
{{- if .Values.frontend.ingress.enabled -}}
{{- \$fullName := include "todo-chatbot-frontend.fullname" . -}}
{{- \$svcPort := .Values.frontend.service.port -}}
{{- if and .Values.frontend.ingress.className (not (semverCompare ">=1.18-0" .Capabilities.KubeVersion.GitVersion)) }}
  {{- if not (hasKey .Values.frontend.ingress.annotations "kubernetes.io/ingress.class") }}
  {{- \$_ := set .Values.frontend.ingress.annotations "kubernetes.io/ingress.class" .Values.frontend.ingress.className}}
  {{- end }}
{{- end }}
{{- if semverCompare ">=1.19-0" .Capabilities.KubeVersion.GitVersion -}}
apiVersion: networking.k8s.io/v1
{{- else if semverCompare ">=1.14-0" .Capabilities.KubeVersion.GitVersion -}}
apiVersion: networking.k8s.io/v1beta1
{{- else -}}
apiVersion: extensions/v1beta1
{{- end }}
kind: Ingress
metadata:
  name: {{ \$fullName }}
  labels:
    {{- include "todo-chatbot-frontend.labels" . | nindent 4 }}
  {{- with .Values.frontend.ingress.annotations }}
  annotations:
    {{- toYaml . | nindent 4 }}
  {{- end }}
spec:
  {{- if and .Values.frontend.ingress.className (semverCompare ">=1.18-0" .Capabilities.KubeVersion.GitVersion) }}
  ingressClassName: {{ .Values.frontend.ingress.className }}
  {{- end }}
  {{- if .Values.frontend.ingress.tls }}
  tls:
    {{- range .Values.frontend.ingress.tls }}
    - hosts:
        {{- range .hosts }}
        - {{ . | quote }}
        {{- end }}
      secretName: {{ .secretName }}
    {{- end }}
  {{- end }}
  rules:
    {{- range .Values.frontend.ingress.hosts }}
    - host: {{ .host | quote }}
      http:
        paths:
          {{- range .paths }}
          - path: {{ .path }}
            {{- if and .pathType (semverCompare ">=1.18-0" .Capabilities.KubeVersion.GitVersion) }}
            pathType: {{ .pathType }}
            {{- end }}
            backend:
              {{- if semverCompare ">=1.19-0" .Capabilities.KubeVersion.GitVersion }}
              service:
                name: {{ \$fullName }}
                port:
                  number: {{ \$svcPort }}
              {{- else }}
              serviceName: {{ \$fullName }}
              servicePort: {{ \$svcPort }}
              {{- end }}
          {{- end }}
    {{- end }}
{{- end }}
EOF
```

**T017** Validate Helm charts with helm lint command
```
# Validate the main chart
cd charts/todo-chatbot
helm lint .

# Validate subcharts if they exist
cd ../todo-chatbot-frontend
helm lint .
cd ../todo-chatbot-backend
helm lint .
```

---

## Phase 4: [US1] Core Deployment to Kubernetes

**T018 [US1]** Set up Minikube with proper resource allocation and ingress addon enabled
```
# Ensure Minikube is running with proper resources
minikube status

# Enable ingress addon
minikube addons enable ingress

# Verify ingress controller is running
kubectl-ai get pods -n ingress-nginx

# Fallback: Standard kubectl command
# kubectl get pods -n ingress-nginx
```

**T019 [US1]** Configure kubectl context to point to Minikube cluster
```
# Ensure kubectl context is pointing to Minikube
kubectl-ai config current-context

# If not pointing to Minikube, switch to it
kubectl-ai config use-context minikube

# Fallback: Standard kubectl command
# kubectl config current-context
```

**T020 [US1]** Load Docker images into Minikube container registry
```
# Set Docker environment to Minikube
eval \$(minikube docker-env)

# Verify Docker is using Minikube context
docker ps

# Rebuild images in Minikube context to make them available
cd docker/frontend
docker build -t todo-chatbot-frontend:latest .

cd ../backend
docker build -t todo-chatbot-backend:latest .
```

**T021 [US1]** Deploy todo-chatbot umbrella chart to Minikube cluster
```
# Navigate to charts directory
cd charts/todo-chatbot

# Deploy the chart
helm upgrade --install todo-chatbot-release . --values values.yaml

# Verify the deployment
kubectl-ai get pods

# Fallback: Standard kubectl command
# kubectl get pods
```

**T022 [US1]** Verify successful deployment of frontend and backend pods
```
# Check if all pods are running
kubectl-ai get pods -l app.kubernetes.io/name=todo-chatbot

# Check pod status in detail
kubectl-ai describe pods -l app.kubernetes.io/name=todo-chatbot

# Fallback: Standard kubectl commands
# kubectl get pods
# kubectl describe pods
```

**T023 [US1]** Verify service connectivity between frontend and backend
```
# Check services
kubectl-ai get services

# Get service details
kubectl-ai describe service todo-chatbot-backend

# Test connectivity from within the cluster
kubectl-ai run test-pod --image=busybox --rm -it --restart=Never -- wget -O- -q http://todo-chatbot-backend:80/health

# Fallback: Standard kubectl commands
# kubectl get services
# kubectl describe service todo-chatbot-backend
```

**T024 [US1]** Confirm application accessibility through ingress endpoint
```
# Get Minikube IP
MINIKUBE_IP=\$(minikube ip)

# Get ingress details
kubectl-ai get ingress

# If ingress is enabled in values, test access
curl -I http://\$MINIKUBE_IP

# Fallback: Port forward for testing if ingress not enabled
# kubectl port-forward service/todo-chatbot-frontend 8080:80
```

---

## Phase 5: [US2] Configuration Management

**T025 [US2]** Create ConfigMap with application settings using kubectl-ai
```
# Create ConfigMap for non-sensitive configuration
kubectl-ai create configmap todo-chatbot-config \
  --from-literal=apiEndpoint="http://todo-chatbot-backend:80" \
  --from-literal=environment="development" \
  --dry-run=client -o yaml | kubectl apply -f -

# Fallback: Standard kubectl command
# kubectl create configmap todo-chatbot-config \
#   --from-literal=apiEndpoint="http://todo-chatbot-backend:80" \
#   --from-literal=environment="development"
```

**T026 [US2]** Create Secret with sensitive data using kubectl-ai
```
# Create Secret for sensitive configuration
kubectl-ai create secret generic todo-chatbot-secrets \
  --from-literal=aiApiKey="your-ai-api-key" \
  --from-literal=jwtSecret="your-jwt-secret" \
  --dry-run=client -o yaml | kubectl apply -f -

# Fallback: Standard kubectl command
# kubectl create secret generic todo-chatbot-secrets \
#   --from-literal=aiApiKey="your-ai-api-key" \
#   --from-literal=jwtSecret="your-jwt-secret"
```

**T027 [US2]** Update Helm charts to properly reference ConfigMap and Secret values
```
# Already implemented in the ConfigMap and Secret templates created in tasks T014 and T015
# Ensure deployment templates reference these properly (done in T011 and T012)
# No additional command needed as this was implemented in earlier tasks
```

**T028 [US2]** Verify that pods correctly load configuration from ConfigMap and Secret
```
# Check if pods are using the ConfigMap and Secret
kubectl-ai get pods

# Describe a pod to see its configuration
kubectl-ai describe pod -l app.kubernetes.io/name=todo-chatbot-backend

# Check environment variables in pod
kubectl-ai exec -it \$(kubectl get pods -l app.kubernetes.io/name=todo-chatbot-backend -o jsonpath='{.items[0].metadata.name}') -- env | grep -E "(API|SECRET|JWT)"

# Fallback: Standard kubectl commands
# kubectl describe pod -l app.kubernetes.io/name=todo-chatbot-backend
# kubectl exec -it <pod-name> -- env | grep -E "(API|SECRET|JWT)"
```

**T029 [US2]** Test application functionality with configuration values loaded
```
# Test backend API with health check
kubectl-ai port-forward svc/todo-chatbot-backend 8080:80 &
PORT_FORWARD_PID=\$!
sleep 2

# Test the health endpoint
curl http://localhost:8080/health

# Clean up port forward
kill \$PORT_FORWARD_PID

# Fallback: Standard kubectl command
# kubectl port-forward svc/todo-chatbot-backend 8080:80
```

---

## Phase 6: [US3] Deployment Scaling

**T030 [US3]** Update Helm values to include configurable resource limits and requests
```
# Already configured in the values.yaml file created in task T013
# Example configuration:
# backend:
#   resources:
#     limits:
#       cpu: 100m
#       memory: 128Mi
#     requests:
#       cpu: 100m
#       memory: 128Mi
#
# frontend:
#   resources:
#     limits:
#       cpu: 100m
#       memory: 128Mi
#     requests:
#       cpu: 100m
#       memory: 128Mi
```

**T031 [US3]** Implement horizontal pod autoscaler templates in Helm charts
```
cat > charts/todo-chatbot/templates/hpa.yaml << EOF
{{- if .Values.backend.autoscaling.enabled }}
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: {{ include "todo-chatbot-backend.fullname" . }}-hpa
  labels:
    {{- include "todo-chatbot-backend.labels" . | nindent 4 }}
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: {{ include "todo-chatbot-backend.fullname" . }}
  minReplicas: {{ .Values.backend.autoscaling.minReplicas }}
  maxReplicas: {{ .Values.backend.autoscaling.maxReplicas }}
  metrics:
    {{- if .Values.backend.autoscaling.targetCPUUtilizationPercentage }}
    - type: Resource
      resource:
        name: cpu
        target:
          type: Utilization
          averageUtilization: {{ .Values.backend.autoscaling.targetCPUUtilizationPercentage }}
    {{- end }}
    {{- if .Values.backend.autoscaling.targetMemoryUtilizationPercentage }}
    - type: Resource
      resource:
        name: memory
        target:
          type: Utilization
          averageUtilization: {{ .Values.backend.autoscaling.targetMemoryUtilizationPercentage }}
    {{- end }}
{{- end }}

---
{{- if .Values.frontend.autoscaling.enabled }}
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: {{ include "todo-chatbot-frontend.fullname" . }}-hpa
  labels:
    {{- include "todo-chatbot-frontend.labels" . | nindent 4 }}
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: {{ include "todo-chatbot-frontend.fullname" . }}
  minReplicas: {{ .Values.frontend.autoscaling.minReplicas }}
  maxReplicas: {{ .Values.frontend.autoscaling.maxReplicas }}
  metrics:
    {{- if .Values.frontend.autoscaling.targetCPUUtilizationPercentage }}
    - type: Resource
      resource:
        name: cpu
        target:
          type: Utilization
          averageUtilization: {{ .Values.frontend.autoscaling.targetCPUUtilizationPercentage }}
    {{- end }}
    {{- if .Values.frontend.autoscaling.targetMemoryUtilizationPercentage }}
    - type: Resource
      resource:
        name: memory
        target:
          type: Utilization
          averageUtilization: {{ .Values.frontend.autoscaling.targetMemoryUtilizationPercentage }}
    {{- end }}
{{- end }}
EOF
```

**T032 [US3]** Deploy with multiple replicas for both frontend and backend
```
# Update values.yaml to increase replica counts
sed -i 's/replicaCount: 1/replicaCount: 3/' charts/todo-chatbot/values.yaml

# Perform upgrade to apply new replica counts
helm upgrade todo-chatbot-release charts/todo-chatbot/ --values charts/todo-chatbot/values.yaml

# Verify the replica count
kubectl-ai get pods

# Fallback: Standard kubectl command
# kubectl get pods
```

**T033 [US3]** Test scaling behavior by adjusting replica counts in Helm values
```
# Temporarily scale down to 1 replica
helm upgrade todo-chatbot-release charts/todo-chatbot/ --set backend.replicaCount=1 --set frontend.replicaCount=1

# Verify the scaling worked
kubectl-ai get pods

# Scale back up to 3 replicas
helm upgrade todo-chatbot-release charts/todo-chatbot/ --set backend.replicaCount=3 --set frontend.replicaCount=3

# Fallback: Standard kubectl commands
# kubectl scale deployment todo-chatbot-backend --replicas=1
# kubectl scale deployment todo-chatbot-frontend --replicas=1
```

**T034 [US3]** Validate that application maintains functionality with scaled deployments
```
# Check that all pods are healthy
kubectl-ai get pods -l app.kubernetes.io/name=todo-chatbot

# Test multiple endpoints to ensure load balancing works
for i in {1..5}; do
  curl -I http://\$(minikube ip) 2>/dev/null | head -n 1
done

# Fallback: Standard kubectl commands
# kubectl get pods
```

---

## Phase 7: Validation & Optimization

**T035** Run comprehensive validation using kubectl-ai to check Kubernetes resources
```
# Check all resources in the default namespace
kubectl-ai get all

# Check resource utilization
kubectl-ai top nodes
kubectl-ai top pods

# Check for any issues or warnings
kubectl-ai get events --sort-by='.lastTimestamp'

# Fallback: Standard kubectl commands
# kubectl get all
# kubectl top nodes
# kubectl top pods
# kubectl get events --sort-by='.lastTimestamp'
```

**T036** Use kagent to analyze cluster performance and resource utilization
```
# Run kagent analysis on the cluster
kagent analyze

# Get optimization recommendations
kagent recommendations

# Check cluster health
kagent health
```

**T037** Generate validation report confirming all success criteria from spec
```
# Verify deployment completed within expected time
echo "Checking deployment completion..."
kubectl-ai get pods

# Check if services are accessible
kubectl-ai get services

# Verify the number of replicas
kubectl get pods | grep todo-chatbot | wc -l

# Check that configuration is loaded properly
kubectl-ai logs -l app.kubernetes.io/name=todo-chatbot-backend | tail -10

# Fallback: Standard kubectl commands
# kubectl get pods
# kubectl get services
# kubectl logs -l app.kubernetes.io/name=todo-chatbot-backend
```

**T038** Optimize deployment based on kagent recommendations
```
# Apply kagent recommendations (these would be specific to the output)
# Example: Adjust resource requests based on actual usage
helm upgrade todo-chatbot-release charts/todo-chatbot/ \
  --set backend.resources.requests.cpu="200m" \
  --set backend.resources.requests.memory="256Mi" \
  --set frontend.resources.requests.cpu="150m" \
  --set frontend.resources.requests.memory="192Mi"
```

**T039** Test deployment rollback capability using Helm release management
```
# Check release history
helm history todo-chatbot-release

# Perform a rollback to the previous version (if available)
# helm rollback todo-chatbot-release

# If this is the first deployment, deploy with different values to create a new revision, then rollback
helm upgrade todo-chatbot-release charts/todo-chatbot/ --set backend.replicaCount=1
helm history todo-chatbot-release
helm rollback todo-chatbot-release 1

# Fallback: Check rollout status
# kubectl rollout status deployment/todo-chatbot-backend
# kubectl rollout undo deployment/todo-chatbot-backend
```

**T040** Document the final cloud-native deployment architecture and processes
```
# Create documentation file
cat > docs/deployment-guide.md << EOF
# Cloud-Native Todo Chatbot Deployment Guide

## Architecture Overview
The Todo Chatbot application is deployed as a cloud-native application on Kubernetes using Helm charts. The architecture consists of:

- Frontend service: Handles user interface and client-side logic
- Backend service: Manages AI chatbot functionality and business logic
- ConfigMap: Stores non-sensitive configuration
- Secrets: Stores sensitive configuration securely
- Ingress: Provides external access to the application

## Deployment Process
1. Containerize applications using Docker
2. Package applications in Helm charts
3. Deploy to Minikube cluster using Helm
4. Configure services and networking
5. Set up scaling and resource management

## Management Commands
- View all resources: \`kubectl get all\`
- Check logs: \`kubectl logs -l app.kubernetes.io/name=todo-chatbot\`
- Scale deployments: \`kubectl scale deployment <name> --replicas=N\`
- Update configurations: \`helm upgrade <release> <chart> --values values.yaml\`
- Rollback deployment: \`helm rollback <release>\`

## Best Practices
- Use CI/CD pipelines for automated deployments
- Monitor resource utilization and adjust requests/limits accordingly
- Regularly update base images for security patches
- Implement proper backup strategies for persistent data
EOF
```