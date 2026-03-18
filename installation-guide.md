# Guide d'Installation — Cluster Kubernetes & Fleetman

> Procédure complète de mise en place d'un cluster multi-nœuds et déploiement de l'application Fleetman

**Auteur :** Mouaad Sekkouri  
**Environnement :** Windows 11, Docker Desktop, kind, Kubernetes v1.35.0  
**Date :** Février 2026

---

## Table des matières

1. [Objectif du projet](#1-objectif-du-projet)
2. [Mise en place de l'environnement](#2-mise-en-place-de-lenvironnement)
3. [Création du cluster multi-nœuds](#3-création-du-cluster-multi-nœuds)
4. [Structure du projet](#4-structure-du-projet)
5. [Déploiement de MongoDB avec stockage persistant](#5-déploiement-de-mongodb-avec-stockage-persistant)
6. [Déploiement de la file de messages ActiveMQ](#6-déploiement-de-la-file-de-messages-activemq)
7. [Déploiement des services backend](#7-déploiement-des-services-backend)
8. [Déploiement de l'application web](#8-déploiement-de-lapplication-web)
9. [Vérification de l'état des pods](#9-vérification-de-létat-des-pods)
10. [Haute disponibilité](#10-haute-disponibilité)
11. [Test de tolérance aux pannes](#11-test-de-tolérance-aux-pannes)
12. [Vérification du cluster multi-nœuds](#12-vérification-du-cluster-multi-nœuds)
13. [Problèmes rencontrés et solutions](#13-problèmes-rencontrés-et-solutions)

---

## 1. Objectif du projet

Ce document décrit la procédure complète d'installation et de déploiement de l'application Fleetman sur un cluster Kubernetes multi-nœuds. Il s'agit d'un guide pas-à-pas, reproductible, couvrant chaque étape depuis la mise en place de l'environnement jusqu'à la vérification du bon fonctionnement de l'ensemble du système.

L'application Fleetman est composée de six microservices qui collaborent pour simuler un système de gestion de flotte de véhicules en temps réel. Le projet vise à satisfaire les exigences suivantes :

- Créer un Deployment et un Service pour chaque composant de l'application
- Mettre en place un stockage persistant pour MongoDB afin de préserver les données
- Garantir la haute disponibilité en configurant plusieurs replicas
- Déployer sur un cluster Kubernetes multi-nœuds (1 master, 2 workers)
- Documenter l'ensemble des étapes de manière reproductible

---

## 2. Mise en place de l'environnement

### 2.1 Installation de Docker Desktop

La première étape consiste à installer Docker Desktop sur Windows 11. Docker Desktop est utilisé uniquement comme **runtime Docker**, c'est-à-dire comme moteur d'exécution de conteneurs. Il n'est **pas nécessaire d'activer Kubernetes depuis Docker Desktop**, car le cluster Kubernetes sera entièrement créé et géré par kind.

En effet, kind (Kubernetes in Docker) crée son propre cluster Kubernetes indépendant en lançant des conteneurs Docker qui simulent des nœuds Kubernetes. Le Kubernetes intégré à Docker Desktop est un cluster mono-nœud simplifié qui n'a rien à voir avec notre déploiement multi-nœuds. Activer les deux simultanément pourrait même créer des conflits de contexte kubectl.

Après installation de Docker Desktop, on vérifie simplement que le daemon Docker fonctionne :

```bash
docker --version
# Résultat attendu : Docker version 27.x.x
```

### 2.2 Installation de kind

kind (Kubernetes in Docker) permet de créer des clusters Kubernetes complets en utilisant des conteneurs Docker comme nœuds. C'est pour cette raison que Docker Desktop doit être installé au préalable : kind a besoin du daemon Docker pour lancer les conteneurs qui représentent les nœuds du cluster.

```bash
winget install Kubernetes.kind
```

> **Attention :** après l'installation, il faut redémarrer PowerShell pour que le PATH soit actualisé. Sans cela, la commande `kind` ne sera pas reconnue.

```bash
kind --version
# Résultat attendu : kind version 0.31.0
```

---

## 3. Création du cluster multi-nœuds

### 3.1 Fichier de configuration

Le cluster est défini par un fichier de configuration YAML. J'ai choisi une architecture avec un nœud control-plane et deux nœuds worker, ce qui permet de vérifier la distribution des pods et de tester la résilience en cas de perte d'un nœud.

Chaque nœud Kubernetes est exécuté sous forme de conteneur Docker. Cette approche permet de simuler un cluster multi-nœuds complet sur une seule machine physique, tout en conservant le comportement réel d'un cluster Kubernetes distribué.

**Fichier `kind-cluster.yaml` :**

```yaml
kind: Cluster
apiVersion: kind.x-k8s.io/v1alpha4
name: fleetman-cluster

nodes:
- role: control-plane
- role: worker
- role: worker
```

### 3.2 Lancement du cluster

```bash
kind create cluster --config kind-cluster.yaml
```

Vérification :

```bash
kubectl get nodes
```

```
NAME                              STATUS   ROLES           AGE    VERSION
fleetman-cluster-control-plane    Ready    control-plane   4m     v1.35.0
fleetman-cluster-worker           Ready    <none>          4m     v1.35.0
fleetman-cluster-worker2          Ready    <none>          4m     v1.35.0
```

---

## 4. Structure du projet

```
FleetmanK8s/
├── deploy/
│   ├── gateway/
│   │   ├── gateway-deployment.yaml
│   │   └── gateway-service.yaml
│   ├── mongodb/
│   │   ├── mongodb-deployment.yaml
│   │   ├── mongodb-pv.yaml
│   │   ├── mongodb-pvc.yaml
│   │   └── mongodb-service.yaml
│   ├── queue/
│   │   ├── queue-deployment.yaml
│   │   └── queue-service.yaml
│   ├── simulator/
│   │   ├── simulator-deployment.yaml
│   │   └── simulator-service.yaml
│   ├── tracker/
│   │   ├── tracker-deployment.yaml
│   │   └── tracker-service.yaml
│   └── webapp/
│       ├── webapp-deployment.yaml
│       └── webapp-service.yaml
├── kind-cluster.yaml
├── docs/
│   └── installation-guide.md
└── README.md
```

---

## 5. Déploiement de MongoDB avec stockage persistant

On commence par MongoDB car c'est la dépendance la plus fondamentale de l'application.

### 5.1 Manifestes YAML

**`mongodb-pv.yaml`** — volume persistant de 1 Gi :

```yaml
apiVersion: v1
kind: PersistentVolume
metadata:
  name: mongodb-pv
spec:
  capacity:
    storage: 1Gi
  accessModes:
    - ReadWriteOnce
  hostPath:
    path: /data/mongodb
```

**`mongodb-pvc.yaml`** — réclame le volume :

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: mongodb-pvc
spec:
  accessModes:
    - ReadWriteOnce
  resources:
    requests:
      storage: 1Gi
```

**`mongodb-deployment.yaml`** — monte le PVC sur `/data/db` :

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: fleetman-mongodb
spec:
  replicas: 1
  selector:
    matchLabels:
      app: fleetman-mongodb
  template:
    metadata:
      labels:
        app: fleetman-mongodb
    spec:
      containers:
      - name: mongodb
        image: mongo:3.6.23
        ports:
        - containerPort: 27017
        volumeMounts:
        - name: mongodb-storage
          mountPath: /data/db
      volumes:
      - name: mongodb-storage
        persistentVolumeClaim:
          claimName: mongodb-pvc
```

**`mongodb-service.yaml`** :

```yaml
apiVersion: v1
kind: Service
metadata:
  name: fleetman-mongodb
spec:
  selector:
    app: fleetman-mongodb
  ports:
  - port: 27017
    targetPort: 27017
  type: ClusterIP
```

### 5.2 Déploiement

```bash
kubectl apply -f deploy/mongodb/
```

Vérification du stockage persistant :

```bash
kubectl get pv
kubectl get pvc
```

Le PVC doit être en état `Bound`.

---

## 6. Déploiement de la file de messages ActiveMQ

ActiveMQ sert de broker de messages entre le simulateur et le tracker. Il expose deux ports : 8161 (interface web) et 61616 (protocole OpenWire).

**`queue-deployment.yaml`** :

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: fleetman-queue
spec:
  replicas: 1
  selector:
    matchLabels:
      app: fleetman-queue
  template:
    metadata:
      labels:
        app: fleetman-queue
    spec:
      containers:
      - name: queue
        image: supinfo4kube/queue:1.0.1
        ports:
        - containerPort: 8161
        - containerPort: 61616
```

**`queue-service.yaml`** :

```yaml
apiVersion: v1
kind: Service
metadata:
  name: fleetman-queue
spec:
  selector:
    app: fleetman-queue
  ports:
  - name: web
    port: 8161
    targetPort: 8161
  - name: tcp
    port: 61616
    targetPort: 61616
  type: ClusterIP
```

```bash
kubectl apply -f deploy/queue/
```

---

## 7. Déploiement des services backend

### 7.1 Position Tracker (2 replicas)

Le tracker consomme les positions depuis ActiveMQ et les persiste dans MongoDB. Configuré avec **2 replicas** pour la haute disponibilité.

**`tracker-deployment.yaml`** :

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: fleetman-position-tracker
spec:
  replicas: 2
  selector:
    matchLabels:
      app: fleetman-position-tracker
  template:
    metadata:
      labels:
        app: fleetman-position-tracker
    spec:
      containers:
      - name: position-tracker
        image: supinfo4kube/position-tracker:1.0.1
        ports:
        - containerPort: 8080
        env:
        - name: SPRING_PROFILES_ACTIVE
          value: production-microservice
```

**`tracker-service.yaml`** :

```yaml
apiVersion: v1
kind: Service
metadata:
  name: fleetman-position-tracker
spec:
  selector:
    app: fleetman-position-tracker
  ports:
  - port: 8080
    targetPort: 8080
  type: ClusterIP
```

```bash
kubectl apply -f deploy/tracker/
```

### 7.2 Position Simulator (1 replica)

Le simulateur génère des coordonnées GPS fictives. Un seul replica suffit.

**`simulator-deployment.yaml`** :

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: fleetman-position-simulator
spec:
  replicas: 1
  selector:
    matchLabels:
      app: fleetman-position-simulator
  template:
    metadata:
      labels:
        app: fleetman-position-simulator
    spec:
      containers:
      - name: position-simulator
        image: supinfo4kube/position-simulator:1.0.1
        env:
        - name: SPRING_PROFILES_ACTIVE
          value: production-microservice
```

**`simulator-service.yaml`** :

```yaml
apiVersion: v1
kind: Service
metadata:
  name: fleetman-position-simulator
spec:
  selector:
    app: fleetman-position-simulator
  ports:
  - port: 8080
    targetPort: 8080
  type: ClusterIP
```

```bash
kubectl apply -f deploy/simulator/
```

### 7.3 API Gateway (2 replicas)

La passerelle API fait le lien entre le frontend et le backend. Configurée avec **2 replicas**.

**`gateway-deployment.yaml`** :

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: fleetman-api-gateway
spec:
  replicas: 2
  selector:
    matchLabels:
      app: fleetman-api-gateway
  template:
    metadata:
      labels:
        app: fleetman-api-gateway
    spec:
      containers:
      - name: api-gateway
        image: supinfo4kube/api-gateway:1.0.1
        ports:
        - containerPort: 8080
        env:
        - name: SPRING_PROFILES_ACTIVE
          value: production-microservice
```

**`gateway-service.yaml`** :

```yaml
apiVersion: v1
kind: Service
metadata:
  name: fleetman-api-gateway
spec:
  selector:
    app: fleetman-api-gateway
  ports:
  - port: 8080
    targetPort: 8080
  type: ClusterIP
```

```bash
kubectl apply -f deploy/gateway/
```

---

## 8. Déploiement de l'application web

La webapp est le point d'entrée utilisateur, configurée avec **2 replicas** et exposée via **NodePort** sur le port 30080.

**`webapp-deployment.yaml`** :

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: fleetman-webapp
spec:
  replicas: 2
  selector:
    matchLabels:
      app: fleetman-webapp
  template:
    metadata:
      labels:
        app: fleetman-webapp
    spec:
      containers:
      - name: webapp
        image: supinfo4kube/web-app:1.0.0
        ports:
        - containerPort: 80
```

**`webapp-service.yaml`** — le type `NodePort` rend la webapp accessible depuis l'extérieur du cluster :

```yaml
apiVersion: v1
kind: Service
metadata:
  name: fleetman-webapp
spec:
  selector:
    app: fleetman-webapp
  ports:
  - port: 80
    targetPort: 80
    nodePort: 30080
  type: NodePort
```

```bash
kubectl apply -f deploy/webapp/
```

Accès via port-forward :

```bash
kubectl port-forward service/fleetman-webapp 8080:80
```

L'application est accessible à **http://localhost:8080**.

---

## 9. Vérification de l'état des pods

```bash
kubectl get pods
```

On doit observer 10 pods : 2 api-gateway, 1 MongoDB, 1 simulateur, 2 tracker, 1 queue, 2 webapp.

---

## 10. Haute disponibilité

Les services critiques sont configurés avec 2 replicas :

| Service | Replicas |
|---------|----------|
| webapp | 2 |
| api-gateway | 2 |
| position-tracker | 2 |
| position-simulator | 1 |
| queue | 1 |
| mongodb | 1 |

Kubernetes distribue automatiquement les replicas sur les nœuds disponibles et assure le load balancing via les Services.

---

## 11. Test de tolérance aux pannes

Suppression volontaire des pods webapp :

```bash
kubectl delete pod -l app=fleetman-webapp
```

Kubernetes recrée immédiatement 2 nouveaux pods. L'application reste accessible pendant toute la durée du test.

```bash
kubectl get pods
# Les nouveaux pods apparaissent avec un AGE de quelques secondes
```

---

## 12. Vérification du cluster multi-nœuds

```bash
kubectl get pods -o wide
```

Les pods sont distribués sur les trois nœuds : control-plane, worker et worker2.

```bash
docker ps
# Confirme que kind utilise 3 conteneurs Docker pour simuler les nœuds
```

---

## 13. Problèmes rencontrés et solutions

| Problème | Cause | Solution |
|----------|-------|----------|
| Commande `kind` non reconnue | PATH non actualisé après `winget install` | Redémarrer PowerShell |
| Pods bloqués en `ContainerCreating` | Téléchargement initial des images Docker | Patienter quelques minutes |
| Erreur de suppression de pod | Nom de pod placeholder utilisé | Utiliser les labels : `-l app=fleetman-webapp` |
| `FailedScheduling` pour le PVC | PVC pas encore lié au PV | Le provisioner dynamique de kind finit par créer le volume |
| Fichier non trouvé | Mauvais répertoire dans PowerShell | `cd Desktop\FleetmanK8s` |

---

## Quick Start

```bash
# 1. Create the cluster
kind create cluster --config kind-cluster.yaml

# 2. Deploy everything
kubectl apply -f deploy/mongodb/
kubectl apply -f deploy/queue/
kubectl apply -f deploy/tracker/
kubectl apply -f deploy/simulator/
kubectl apply -f deploy/gateway/
kubectl apply -f deploy/webapp/

# 3. Access the app
kubectl port-forward service/fleetman-webapp 8080:80
# Open http://localhost:8080
```

---

## Tech Stack

- **Kubernetes** v1.35.0 — Container orchestration
- **kind** v0.31.0 — Local multi-node cluster
- **Docker Desktop** — Container runtime
- **MongoDB** 3.6.23 — Persistent data storage
- **Apache ActiveMQ** — Message broker
- **Spring Boot** microservices — Backend (tracker, simulator, gateway)
