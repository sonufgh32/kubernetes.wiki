# 🌐 Kubernetes Services – Complete Guide
## 📌 Overview

A Service in Kubernetes is an abstraction that defines a logical set of Pods and a policy to access them.

Pods are ephemeral (they come and go), but Services provide:
- Stable IP address
- Stable DNS name
- Load balancing
- Service discovery

---

### 🧠 Why Services Are Needed

Without Services:
- Pods get new IPs when restarted
- No built-in load balancing
- Difficult inter-service communication

With Services:
- Stable endpoint
- Automatic traffic distribution
- Decoupling between frontend & backend

---

### 🏗️ Service Architecture
```Client → Service (ClusterIP) → kube-proxy → Pod (via label selector)```

Key components:
- Service object
- Selector (labels)
- Endpoints (Pods)
- kube-proxy (handles routing)

---

### 🔑 Types of Kubernetes Services
1️⃣ ClusterIP (Default)

2️⃣ NodePort

3️⃣ LoadBalancer

4️⃣ ExternalName Service

🔄 Headless Services

---

### ⚙️ Service Components Explained
🔹 Selector
Maps service to Pods via labels:
```
selector:
  app: my-app
```

🔹 Ports
Field | Description
-- | --
port | Service port
targetPort | Pod port
nodePort | Node-level port (NodePort only)

🔹 Endpoints
- Automatically created
- Stores Pod IPs
```kubectl get endpoints```

🔁 kube-proxy Modes
1. iptables
    - Default mode
    - Fast, widely used
2. IPVS
    - Better performance for large clusters

---

### 🔗 Service Discovery
**DNS-Based**

Pods can access services using:
```http://service-name```

Or fully qualified:
```service-name.namespace.svc.cluster.local```

---

### 📌 Summary
Type | Scope | Use Case
-- | -- | --
ClusterIP | Internal | Backend services
NodePort | External | Dev/testing
LoadBalancer | External | Production
ExternalName | External DNS | External APIs