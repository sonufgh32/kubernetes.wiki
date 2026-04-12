# 🌐 Kubernetes Service - NodePort

### 📌 Overview

A NodePort Service in Kubernetes exposes an application running inside a cluster to external traffic by opening a specific port on each worker node.

It is one of the simplest ways to make your application accessible outside the cluster (mainly for development or testing).

---

### 🧠 How NodePort Works
Kubernetes assigns a port (default range: 30000–32767) on every node.

Any request sent to:
```
<NodeIP>:<NodePort>
```
is forwarded to the corresponding service → then routed to pods.

---

### 🏗️ Architecture Flow
```
Client Request
     ↓
<NodeIP>:NodePort
     ↓
Kubernetes Service (NodePort)
     ↓
Pod (via targetPort)
```

---

### ⚙️ Example Use Case

You have:
- 3 Pods running your app
- A NodePort Service exposing them

You can access the app via:

```http://<Any-Worker-Node-IP>:<NodePort>```

---

### 🔍 Explanation of Fields

Field | Description
-- | --
type | Set to NodePort to expose externally
port | Internal service port
targetPort | Pod/container port
nodePort | External port (optional; auto-assigned if not specified)
selector | Matches pods via labels

---

### ⚠️ Important Notes
- NodePort exposes all nodes, not just one.
- Works even if pods are on different nodes.
- Not recommended for production (use LoadBalancer or Ingress instead).
- Ports must be within:
```30000–32767```

### ✅ Advantages
- Simple and easy to set up
- No cloud provider dependency
- Useful for testing/debugging

### ❌ Disadvantages
- Limited port range
- Not secure for production use
- Requires manual IP + port access
- No automatic load balancing outside cluster

---

### 🔄 NodePort vs ClusterIP vs LoadBalancer

Feature | ClusterIP | NodePort | LoadBalancer
-- | -- | -- | --
External Access | ❌ No | ✅ Yes | ✅ Yes
Port Exposure | Internal | Node IP | External LB
Use Case | Internal services | Dev/Test | Production

---

### 🧩 When to Use NodePort
Use NodePort when:
- You are learning Kubernetes
- You need quick external access
- You are testing APIs/apps locally or in staging

### 📚 Summary
- NodePort exposes services on each node IP
- Accessible via <NodeIP>:NodePort
- Ideal for development and testing
- Not recommended for production-grade exposure