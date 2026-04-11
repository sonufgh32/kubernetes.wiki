# 🚀 Kubernetes Wiki (Complete Guide)

## 🧭 What is Kubernetes?
Kubernetes (K8s) is an open-source platform used to automate deployment, scaling, and management of containerized applications.

---

## 🏗️ Architecture Overview

A Kubernetes cluster consists of:

- **Control Plane (Master Node)**
- **Worker Nodes**

---

## 🧠 Control Plane Components

| Component | Description |
|----------|------------|
| kube-apiserver | Entry point for all REST operations |
| etcd | Key-value store for cluster data |
| kube-scheduler | Assigns pods to nodes |
| kube-controller-manager | Runs controllers |
| cloud-controller-manager | Handles cloud integrations |

---

## ⚙️ Worker Node Components

| Component | Description |
|----------|------------|
| kubelet | Ensures containers run in pods |
| kube-proxy | Handles networking |
| Container Runtime | Runs containers (Docker/containerd) |

---

## 📦 Core Kubernetes Objects

### 🧩 Pod
- Smallest deployable unit
- Can contain one or more containers
- Shares network and storage

---

### 🔁 ReplicaSet
- Maintains desired number of pod replicas

---

### 🚀 Deployment
- Manages ReplicaSets
- Supports rolling updates and rollbacks

---

### 🌐 Service Types

| Type | Description |
|------|------------|
| ClusterIP | Internal access |
| NodePort | External access via Node IP |
| LoadBalancer | External load balancer |
| ExternalName | Maps to external DNS |

---

### 📛 Namespace
- Logical grouping of resources (dev, test, prod)

---

## 🔄 Workflow

1. Write YAML
2. Apply using kubectl
3. API Server processes request
4. Scheduler assigns node
5. Kubelet runs container
6. Service exposes application

---

## 📜 Example YAML

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: my-app
spec:
  replicas: 3
  selector:
    matchLabels:
      app: my-app
  template:
    metadata:
      labels:
        app: my-app
    spec:
      containers:
      - name: nginx
        image: nginx
        ports:
        - containerPort: 80
---
apiVersion: v1
kind: Service
metadata:
  name: my-service
spec:
  type: NodePort
  selector:
    app: my-app
  ports:
    - port: 80
      targetPort: 80
      nodePort: 30007
```

---

## 🔄 Quick Summary Table

Component | Location | Purpose
-- | -- | --
API Server | Master | Entry point
etcd | Master | Data storage
Scheduler | Master | Pod placement
Controller Manager | Master | State management
Cloud Controller | Master | Cloud integration
Kubelet | Worker | Node agent
Kube Proxy | Worker | Networking
Container Runtime | Worker | Runs containers
Pods | Worker | App execution