# Argo CD Kubernetes Rollout Patterns — Blue-Green & Canary Deployments

**Progressive delivery on Kubernetes using Argo CD and Argo Rollouts.** This repository provides ready-to-use manifests and examples for **Blue-Green** and **Canary** deployment strategies so you can ship releases safely with automated rollbacks and traffic control.

---

## Table of Contents

- [What This Project Does](#what-this-project-does)
- [Architecture Overview](#architecture-overview)
- [Prerequisites](#prerequisites)
- [Quick Start](#quick-start)
- [Deployment Patterns](#deployment-patterns)
- [Deployment Dashboards](#deployment-dashboards)
- [Project Structure](#project-structure)
- [Author & Contact](#author--contact)

---

## What This Project Does

This project demonstrates **progressive delivery** and **GitOps** on Kubernetes by combining **Argo CD** (declarative GitOps) with **Argo Rollouts** (advanced deployment strategies). You get:

- **Blue-Green deployments** — Full cutover with active/preview services and promotion on demand.
- **Canary deployments** — Gradual traffic shift (e.g. 20% → 50% → 100%) with configurable pauses.
- **Kubernetes-native** — Standard Rollout CRDs, Services, and Ingress; works with any cluster that runs Argo CD and Argo Rollouts.

Use it as a reference for **Kubernetes deployment strategies**, **Argo CD rollouts**, and **progressive delivery** in production.

---

## Architecture Overview

| Pattern | Description |
|--------|-------------|
| **Blue-Green** | Two identical environments (blue = current, green = new). Traffic switches entirely to green after verification. Instant rollback by switching back to blue. |
| **Canary** | New version receives a small share of traffic first (e.g. 20%), then 50%, then 100%. Pauses between steps allow monitoring and automated rollback. |

Both patterns use **Argo Rollouts** for orchestration and **Argo CD** to sync from Git, so changes are driven by commits (GitOps).

---

## Prerequisites

- **kubectl** — [Install kubectl](https://kubernetes.io/docs/tasks/tools/)
- **Argo CD CLI** — [Install Argo CD CLI](https://argo-cd.readthedocs.io/en/stable/cli_installation/)
- **Kubernetes cluster** — Any cluster (minikube, kind, EKS, GKE, AKS, etc.) with cluster-admin access

---

## Quick Start

### 1. Install Argo CD

```bash
kubectl create namespace argocd
kubectl apply -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml
kubectl config set-context --current --namespace=argocd
argocd login --core
kubectl patch svc argocd-server -n argocd -p '{"spec": {"type": "LoadBalancer"}}'
```

### 2. Configure Argo CD Project

Apply the AppProject so Argo CD can manage the rollout manifests:

```bash
kubectl apply -f infrastructure/k8s-manifests/project.yaml
```

### 3. Install Argo Rollouts

```bash
kubectl create namespace argo-rollouts
kubectl apply -n argo-rollouts -f https://github.com/argoproj/argo-rollouts/releases/latest/download/install.yaml
```

After this, create your Argo CD Applications pointing at this repo (e.g. to `infrastructure/k8s-manifests/blue-green` and `infrastructure/k8s-manifests/canary`) or apply the manifests directly with `kubectl`.

---

## Deployment Patterns

### Blue-Green Deployment

**Path:** `infrastructure/k8s-manifests/blue-green/`

| Component | Purpose |
|-----------|--------|
| **Active service** | Routes production traffic to the live version |
| **Preview service** | Routes to the new version for testing before promotion |
| **Rollout** | Manages blue/green ReplicaSets and strategy |
| **Ingress** | Routes traffic to active/preview by host or path |
| **AnalysisTemplate** | Optional automated analysis (e.g. success rate) |

**Promote to new version (switch traffic to green):**

```bash
kubectl argo rollouts promote blue-green-application
```

### Canary Deployment

**Path:** `infrastructure/k8s-manifests/canary/`

| Component | Purpose |
|-----------|--------|
| **Service** | Sends traffic to stable and canary ReplicaSets by weight |
| **Rollout** | Defines canary steps (traffic % and pause duration) |
| **Ingress** | Routes external traffic to the service |

**Example strategy in the manifests:**

1. **20%** traffic to canary → pause **20s**
2. **50%** traffic → pause **2m**
3. **100%** — full rollout

You can tune steps and pauses in the Rollout spec.

---

## Deployment Dashboards

### Blue-Green

| Screenshot | Description |
|------------|-------------|
| ![Blue-Green ArgoCD Dashboard](images/blue-green-argocd-dashboard.jpg) | Argo CD dashboard: Blue-Green application sync status |
| ![Blue-Green Rollout Dashboard](images/blue-green-rollout-dashboard.jpg) | Argo Rollouts UI: Blue-Green deployment and promotion state |

### Canary

| Screenshot | Description |
|------------|-------------|
| ![Canary Rollout Dashboard](images/canary-rollout-dashboard.png) | Argo Rollouts UI: Canary deployment and traffic steps |

---

## Project Structure

```
infrastructure/k8s-manifests/
├── project.yaml              # Argo CD AppProject
├── blue-green/
│   ├── application.yaml      # Argo CD Application (optional)
│   ├── rollout.yaml
│   ├── active-svc.yaml
│   ├── preview-svc.yaml
│   ├── ingress.yaml
│   └── analysis-template.yaml
└── canary/
    ├── application.yaml      # Argo CD Application (optional)
    ├── rollout.yaml
    ├── svc.yaml
    └── ingress.yaml
```

All Kubernetes and Argo CD manifests live under `infrastructure/k8s-manifests/`; the app code (e.g. Node/Express) is in `src/` and built via the root `Dockerfile`.

---

## Author & Contact

**KuchikiRenji**

- **GitHub:** [github.com/KuchikiRenji](https://github.com/KuchikiRenji)
- **Email:** KuchikiRenji@outlook.com
- **Discord:** `kuchiki_renji`

---

*Keywords: Argo CD, Argo Rollouts, Kubernetes, GitOps, progressive delivery, blue-green deployment, canary deployment, rollout strategies, Kubernetes deployment patterns*
