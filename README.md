# WebApp GitOps

GitOps repository for managing Kubernetes application deployments using **Argo CD**, **Helm**, and **Kubernetes**.

This repository follows the GitOps approach, where the desired state of the application is stored in Git and Argo CD continuously monitors the repository to synchronize the Kubernetes cluster with the declared configuration.

## Project Overview

The project deploys and manages a WebApp stack consisting of:

- FastAPI application.
- MySQL primary database.
- MySQL read replicas.
- Kubernetes ConfigMaps and Secrets.
- Persistent Volumes and Persistent Volume Claims.
- Kubernetes Ingress.
- Health checks and availability configurations.

## Technologies Used

- Kubernetes
- Minikube
- Helm
- Argo CD
- Git and GitHub
- FastAPI
- MySQL

## Repository Structure

```text
webapp-gitops/
│
├── charts/
│   └── webapp-stack/
│       ├── templates/
│       ├── Chart.yaml
│       └── values.yaml
│
├── environments/
│   └── dev/
│       └── values.yaml
│
└── README.md
```

## GitOps Workflow

1. Update the Kubernetes configuration in the Git repository.
2. Commit and push changes to the `main` branch.
3. Argo CD detects the changes.
4. Argo CD synchronizes the desired state with the Kubernetes cluster.
5. The application runs according to the configuration stored in Git.

## Argo CD Configuration

The Argo CD Application is configured with:

- **Application Name:** `webapp`
- **Source Repository:** https://github.com/Abeermorshdy/webapp-gitops
- **Branch:** `main`
- **Chart Path:** `charts/webapp-stack`
- **Values File:** `../../environments/dev/values.yaml`
- **Destination Namespace:** `webapp-stack`
- **Automated Sync:** Enabled
- **Prune:** Enabled
- **Self-Heal:** Enabled

## Key GitOps Features

### Automated Synchronization

Argo CD automatically applies changes pushed to the Git repository.

### Self-Healing

If someone manually changes a Kubernetes resource, Argo CD detects the difference and restores the desired configuration from Git.

### Automated Pruning

Resources removed from the Git configuration can be removed from the cluster during synchronization.

### Rollback Through Git

Application releases can be rolled back by reverting the corresponding Git commit.

Example:

```bash
git revert --no-edit HEAD
git push origin main
```

To restore the previous release, revert the rollback commit and push again.

## Monitoring Deployment

Check the Argo CD application:

```bash
kubectl get application webapp -n argocd
```

Check application deployments:

```bash
kubectl get deployments -n webapp-stack
```

Check running Pods:

```bash
kubectl get pods -n webapp-stack -o wide
```

Check synchronization and application health:

```bash
kubectl describe application webapp -n argocd
```

## Purpose

This repository demonstrates how GitOps improves Kubernetes deployment management by making Git the source of truth for application configuration, enabling automated deployment, self-healing, and version-controlled releases.
