# CCS3308 – Virtualization and Containers

## Practical Lab 06 – Kubernetes Fundamentals with Minikube

**Student Name:** Prabhath Akalanka  
**Student ID:** CIT-24-01-0070  
**Environment:** Ubuntu on VMware  
**Container Runtime:** Docker  
**Kubernetes Cluster:** Minikube  

## Overview

This practical laboratory demonstrates Kubernetes fundamentals using
Minikube. The activities include cluster inspection, Pod deployment,
Deployments, self-healing, scaling, Services, rolling updates, rollbacks,
multi-tier application deployment, StatefulSets, persistent storage,
observability and troubleshooting.

## Technologies Used

- Ubuntu
- Docker
- Kubernetes
- kubectl
- Minikube
- Nginx
- HTTPBin
- Redis
- PostgreSQL

## Project Structure

```text
lab6/
├── k8s/
│   ├── pod-frontend.yaml
│   ├── deployment-frontend.yaml
│   ├── service-frontend.yaml
│   ├── api-deployment.yaml
│   ├── api-service.yaml
│   ├── cache-deployment.yaml
│   ├── cache-service.yaml
│   ├── postgres-statefulset.yaml
│   └── postgres-service.yaml
├── screenshots/
├── answers.md
├── broken-pod.yaml
└── README.md
