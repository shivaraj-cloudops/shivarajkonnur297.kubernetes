# Kubernetes Node Application Deployment — Jenkins CI/CD

![Type: Deployment reference](https://img.shields.io/badge/Type-Deployment%20reference-305B82?style=flat-square) ![Stack: Kubernetes](https://img.shields.io/badge/Stack-Kubernetes-475569?style=flat-square) ![Stack: Jenkins](https://img.shields.io/badge/Stack-Jenkins-475569?style=flat-square) ![Stack: YAML](https://img.shields.io/badge/Stack-YAML-475569?style=flat-square) ![Stack: Docker](https://img.shields.io/badge/Stack-Docker-475569?style=flat-square)

> A small Kubernetes deployment and Service configuration for a Node application container, with a Jenkins pipeline for validating, rendering, and optionally deploying manifests.

## Why this repository exists

Illustrates declarative workloads, service exposure and a controlled delivery pipeline without embedding production credentials in the repository.

## Architecture / workflow

```mermaid
flowchart LR
    A[Git] --> B[Jenkins validate and render]
    B --> C[Optional deployment]
    C --> D[Kubernetes Deployment]
    E[NodePort Service] --> D
```

## Technology stack

- Kubernetes
- Jenkins
- YAML
- Docker

## Repository guide

| File or directory | What it contains |
| :--- | :--- |
| [`deployment.yaml`](deployment.yaml) | Deployment |
| [`service.yaml`](service.yaml) | NodePort Service |
| [`Jenkinsfile`](Jenkinsfile) | Jenkins validation and opt-in deploy pipeline |

## Getting started

Use an isolated local Kubernetes cluster and inspect the manifests. Replace the existing image reference with an image you built and control. Validate before applying:

```bash
kubectl apply --dry-run=client -f deployment.yaml
kubectl apply --dry-run=client -f service.yaml
```

The manifest targets container port 3000 and NodePort 30080. Deployment requires a configured cluster and the application image; application source is not included.

## Status & limitations

Manifest reference only. No live cluster or accessible image is guaranteed. Review image, cluster context, and deployment opt-in before running Jenkins.

## Attribution

Restored public fork of [shivarajkonnur297.kubernetes](https://github.com/shivarajkonnur45/shivarajkonnur297.kubernetes). Original commit history, upstream contributors, and any existing license remain intact. This README summarizes the checked-out materials; it does not claim sole authorship or production deployment.

---

[Repository directory and engineering profile](https://github.com/shivarajknr1997-hub)
