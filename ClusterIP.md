# Kubernetes Service – ClusterIP
### 📌 Overview

ClusterIP is the default Service type in Kubernetes. It exposes a Service on a cluster-internal IP, making it accessible only within the cluster.

This is the most commonly used Service type for internal communication between microservices.

---

### 🧠 Why ClusterIP?

Pods are dynamic:
- They restart
- Their IPs change
- They scale up/down

ClusterIP solves this by:
- Providing a stable virtual IP
- Enabling internal load balancing
- Supporting service discovery via DNS

---

### 🏗️ Architecture
```Client Pod → ClusterIP Service → kube-proxy → Target Pods```

---

### 🔄 Flow Explanation
- A Pod sends a request to the Service
- Service resolves to ClusterIP
- kube-proxy routes traffic
- Request reaches one of the matching Pods

---

### 📄 YAML Example
```
apiVersion: v1
kind: Service
metadata:
  name: my-clusterip-service
  namespace: default
spec:
  type: ClusterIP
  selector:
    app: my-app
  ports:
    - name: http
      port: 80
      targetPort: 8080
```

---

### 🔍 Key Fields Explained
🔹 type
```
type: ClusterIP
```

- Defines the service type
- Default value (can be omitted)

🔹 selector
```
selector:
  app: my-app
```
- Matches Pods with labels
- Routes traffic to these Pods