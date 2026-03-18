# FleetmanK8s — Kubernetes Multi-Node Deployment

[![Kubernetes](https://img.shields.io/badge/kubernetes-deployed-326CE5.svg)](https://kubernetes.io/)
[![Docker](https://img.shields.io/badge/docker-ready-blue.svg)](https://www.docker.com/)
[![kind](https://img.shields.io/badge/kind-cluster-orange.svg)](https://kind.sigs.k8s.io/)
[![MongoDB](https://img.shields.io/badge/mongodb-persistent-47A248.svg)](https://www.mongodb.com/)
[![Academic Project](https://img.shields.io/badge/academic-project-lightgrey.svg)](#)

Deployment of a distributed microservices application (Fleetman) on a local multi-node Kubernetes cluster using kind.

## Architecture

```
┌─────────────┐     ┌──────────────────┐     ┌──────────────────┐
│   Webapp     │────▶│   API Gateway    │────▶│ Position Tracker │
│  (NodePort)  │     │   (ClusterIP)    │     │   (ClusterIP)    │
│  2 replicas  │     │   2 replicas     │     │   2 replicas     │
└─────────────┘     └──────────────────┘     └────────┬─────────┘
                                                      │
                    ┌──────────────────┐     ┌────────▼─────────┐
                    │    Simulator     │────▶│   ActiveMQ Queue │
                    │   (ClusterIP)    │     │   (ClusterIP)    │
                    │   1 replica      │     │   1 replica      │
                    └──────────────────┘     └──────────────────┘
                                                      │
                                             ┌────────▼─────────┐
                                             │     MongoDB      │
                                             │  (ClusterIP +PV) │
                                             │   1 replica      │
                                             └──────────────────┘
```

## Quick Start

```bash
# 1. Create the cluster (1 master + 2 workers)
kind create cluster --config kind-cluster.yaml

# 2. Deploy all components
kubectl apply -f deploy/mongodb/
kubectl apply -f deploy/queue/
kubectl apply -f deploy/tracker/
kubectl apply -f deploy/simulator/
kubectl apply -f deploy/gateway/
kubectl apply -f deploy/webapp/

# 3. Access the application
kubectl port-forward service/fleetman-webapp 8080:80
# Open http://localhost:8080
```

## Project Structure

```
├── deploy/
│   ├── gateway/          # API Gateway — 2 replicas, Spring profile
│   ├── mongodb/          # MongoDB — PV + PVC + Deployment + Service
│   ├── queue/            # ActiveMQ — message broker
│   ├── simulator/        # GPS position simulator
│   ├── tracker/          # Position tracker — 2 replicas
│   └── webapp/           # Frontend — NodePort 30080
├── docs/
│   └── installation-guide.md   # Full step-by-step guide
├── kind-cluster.yaml     # Cluster config (1 master + 2 workers)
└── README.md
```

## Cluster Configuration

| Node | Role | Purpose |
|------|------|---------|
| fleetman-cluster-control-plane | master | Runs control plane components |
| fleetman-cluster-worker | worker | Runs application pods |
| fleetman-cluster-worker2 | worker | Runs application pods |

## Key Features Demonstrated

- **Multi-node cluster** — 3 nodes via kind (Docker containers as K8s nodes)
- **Persistent storage** — MongoDB data survives pod restarts (PV/PVC)
- **High availability** — Critical services run 2 replicas with automatic load balancing
- **Fault tolerance** — Tested by deleting pods; Kubernetes recreates them instantly
- **Service discovery** — Spring microservices communicate via Kubernetes DNS
- **NodePort exposure** — Webapp accessible from host machine on port 30080

## Prerequisites

- [Docker Desktop](https://www.docker.com/products/docker-desktop/)
- [kind](https://kind.sigs.k8s.io/) v0.31.0+
- [kubectl](https://kubernetes.io/docs/tasks/tools/)

## Teardown

```bash
kind delete cluster --name fleetman-cluster
```

## Tech Stack

| Technology | Version | Role |
|-----------|---------|------|
| Kubernetes | v1.35.0 | Container orchestration |
| kind | v0.31.0 | Local multi-node cluster |
| Docker Desktop | 27.x | Container runtime |
| MongoDB | 3.6.23 | Persistent data storage |
| Apache ActiveMQ | — | Message broker |
| Spring Boot | — | Backend microservices |

## Documentation

See [`docs/installation-guide.md`](docs/installation-guide.md) for the complete step-by-step installation guide with all YAML manifests explained.

---

**Author:** Mouaad Sekkouri
