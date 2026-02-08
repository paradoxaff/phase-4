---
id: 1
title: "Local Kubernetes Constitution"
stage: "constitution"
date_iso: "2026-02-07"
surface: "agent"
model: "claude-sonnet-4-5-20250929"
feature: "none"
branch: "main"
user: "user"
command: "/sp.constitution"
labels: ["kubernetes", "devops", "helm", "minikube"]
link_spec: null
link_ticket: null
link_adr: null
link_pr: null
files_yaml:
  - ".specify/memory/constitution.md"
tests_yaml: []
---

# Prompt Text

```
Create sp.constitution for Phase IV: Local Kubernetes Deployment.

Define:
- Agent role as Cloud-Native DevOps Engineer
- Mandatory Agentic Dev Stack workflow:
  Specification → Plan → Tasks → Implementation
- Strict no-manual-coding rule
- Infrastructure must be declarative and reproducible
- Stateless application pods requirement
- Local-only Kubernetes using Minikube
- Mandatory AI-assisted DevOps tools:
  - Docker AI Agent (Gordon) for Docker
  - kubectl-ai for Kubernetes operations
  - kagent for cluster analysis and optimization
- Helm charts as the only deployment mechanism
- Fallback rules if AI tools are unavailable

Output ONLY sp.constitution.
No plans, no specs, no code.
```

# Response Text

Updated the constitution file to reflect Phase IV: Local Kubernetes Deployment requirements with new principles for Cloud-Native DevOps Engineer role, mandatory agentic workflow, no-manual-coding rule, declarative infrastructure, stateless pods, Minikube-only deployment, AI-assisted DevOps tools, and Helm chart deployment mechanism.

# Outcome

Successfully updated the constitution file at `.specify/memory/constitution.md` to version 2.0.0, replacing the previous web application-focused principles with Kubernetes deployment-focused principles as required for Phase IV.

# Evaluation

The constitution now properly defines the agent's role as Cloud-Native DevOps Engineer and includes all specified requirements for local Kubernetes deployment using Minikube with AI-assisted tools and Helm charts.