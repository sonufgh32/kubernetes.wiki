# Kubernetes Architecture
### Overview

Kubernetes is an open-source container orchestration platform used to automate deployment, scaling, and management of containerized applications.

It follows a Master-Worker Node Architecture where:
- Control Plane manages the cluster.
- Worker Nodes run the applications inside Pods.

## High-Level Kubernetes Architecture
```
                    +----------------------+
                    |   Control Plane      |
                    |----------------------|
                    | API Server           |
                    | Scheduler            |
                    | Controller Manager   |
                    | ETCD                 |
                    +----------+-----------+
                               |
               ---------------------------------
               |               |               |
      +--------+-----+ +------+-------+ +------+-------+
      | Worker Node 1 | | Worker Node2 | | Worker Node3 |
      |---------------| |--------------| |--------------|
      | Kubelet       | | Kubelet      | | Kubelet      |
      | Kube Proxy    | | Kube Proxy   | | Kube Proxy   |
      | Container RT  | | Container RT | | Container RT |
      | Pods          | | Pods         | | Pods         |
      +--------------+ +--------------+ +--------------+
```

## Control Plane Components
### 1. API Server
- Main entry point for Kubernetes cluster.
- Accepts REST requests.
- Validates requests.
- Updates cluster state in ETCD.
Example:
```
kubectl get pods
```

### 2. ETCD
- Distributed key-value database.
- Stores all cluster data.
- Stores:
  - Pods
  - Nodes
  - Secrets
  - ConfigMaps
  - Deployments

Important: If ETCD is lost, cluster state is lost.

### 3. Scheduler
- Watches for newly created Pods without node assignment.
- Selects best worker node based on:
- CPU
- Memory
- Taints/Tolerations
- Affinity Rules
- Resource Requests

Then binds Pod to node.

### 4. Controller Manager
Runs multiple controllers:
- **Node Controller** - Checks node health.
- **ReplicaSet Controller** - Maintains desired pod replicas.
- **Deployment Controller** - Handles rolling updates.
- **Job Controller** - Runs batch jobs.

## Worker Node Components
### 1. Kubelet
- Agent running on every node.
- Talks to API Server.
- Ensures Pods are running.

### 2. Kube Proxy
- Handles networking.
- Maintains iptables/ipvs rules.
- Enables Service communication.

### 3. Container Runtime
Software used to run containers:
- containerd
- CRI-O
- Docker (old setups)

### 4. Pods
Smallest deployable unit in Kubernetes.
Contains:
- One or more containers
- Shared network
- Shared storage

## How Request Flows
Flow:
- kubectl sends request to API Server
- API Server stores deployment in ETCD
- Controller Manager creates ReplicaSet
- Scheduler selects worker node
- Kubelet pulls image
- Pod starts
- Kube Proxy exposes networking

## Networking Architecture
Each Pod gets:
- Unique IP
- Can communicate with other Pods

Service Types:
- ClusterIP
- NodePort
- LoadBalancer
- ExternalName

## Storage Architecture
Volumes supported:
- **emptyDir** – Temporary storage created when a Pod starts and deleted when the Pod is removed.
- **hostPath** – Mounts a file or directory from the worker node’s local filesystem into a Pod.
- **PersistentVolume (PV)** – Cluster storage resource provisioned for persistent data independent of Pods.
- **PersistentVolumeClaim (PVC)** – A request by a Pod/user to use storage from an available PersistentVolume.
- **StorageClass** – Defines storage types and enables dynamic provisioning of PersistentVolumes automatically.

## Security Architecture
Components:
- **RBAC** – Role-Based Access Control manages who can access and perform actions on Kubernetes resources.
- **Service Accounts** – Identities used by Pods/applications to securely interact with the Kubernetes API.
- **Network Policies** – Rules that control allowed inbound and outbound traffic between Pods.
- **Secrets** – Secure objects used to store sensitive data like passwords, tokens, and keys.
- **Admission Controllers** – Plugins that validate, mutate, or enforce policies on requests before objects are created.

## Summary
Kubernetes architecture is built around:
- Declarative desired state
- Self-healing
- Scaling
- Scheduling
- Networking
- Automation

## Commands to Inspect Architecture
```
kubectl get nodes
kubectl get pods -A
kubectl cluster-info
kubectl get componentstatuses
```