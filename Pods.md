# 🧩 Kubernetes Pods - Complete Guide

## 🧭 What is a Pod?

A **Pod** is the **smallest deployable unit** in Kubernetes.

- Represents a single instance of a running process
- Can contain **one or more containers**
- Containers inside a pod share:
  - Network (same IP & port space)
  - Storage (shared volumes)

---

🎯 Interview Quick Points
- Pod = smallest unit in Kubernetes
- One Pod = one IP
- Containers inside Pod share network
- Pods are ephemeral
- Managed via Deployment/ReplicaSet

---

🧠 Best Practices
- Avoid creating standalone Pods in production
- Use resource limits
- Use probes for reliability
- Prefer single-container Pods unless needed
- Use labels for organization

---

## 🔹 Types of Multi-Container Pods

### 1️⃣ Sidecar Container Pattern

👉 Concept
A sidecar container enhances or extends the main container’s functionality.

📌 Use Cases
- Logging (e.g., log shipper like Fluentd)
- Monitoring (metrics exporter)
- Proxy (service mesh like Istio)

🧠 Example
- Main container → Application
- Sidecar → Collect logs and send to external system

📦 YAML Example
```
apiVersion: v1
kind: Pod
metadata:
  name: sidecar-pod
spec:
  containers:
  - name: app-container
    image: nginx
    volumeMounts:
    - name: shared-logs
      mountPath: /var/log/nginx

  - name: log-sidecar
    image: busybox
    command: ["sh", "-c", "tail -f /var/log/nginx/access.log"]
    volumeMounts:
    - name: shared-logs
      mountPath: /var/log/nginx

  volumes:
  - name: shared-logs
    emptyDir: {}
```

### 2️⃣ Ambassador Container Pattern
👉 Concept

An ambassador container acts as a proxy between the main container and external services.

📌 Use Cases
- Connecting to external DB securely
- Abstracting service endpoints
- Simplifying configuration

🧠 Example
- Main app connects to localhost
- Ambassador forwards request to external DB/service

📦 YAML Example
```
apiVersion: v1
kind: Pod
metadata:
  name: ambassador-pod
spec:
  containers:
  - name: app-container
    image: busybox
    command: ["sh", "-c", "nc localhost 5432"]

  - name: ambassador
    image: alpine/socat
    command: ["tcp-listen:5432,fork,reuseaddr", "tcp:db.example.com:5432"]
```

### 3️⃣ Adapter Container Pattern
👉 Concept

An adapter container transforms the output of the main container into a standardized format.

📌 Use Cases
- Converting logs to a common format
- Exposing metrics in Prometheus format
- Data transformation

🧠 Example
- App outputs logs in custom format
- Adapter converts to JSON or Prometheus metrics

📦 YAML Example
```
apiVersion: v1
kind: Pod
metadata:
  name: adapter-pod
spec:
  containers:
  - name: app-container
    image: busybox
    command: ["sh", "-c", "echo 'custom log format' > /logs/log.txt"]

  - name: adapter
    image: busybox
    command: ["sh", "-c", "cat /logs/log.txt | tr a-z A-Z"]
    volumeMounts:
    - name: shared-data
      mountPath: /logs

  volumes:
  - name: shared-data
    emptyDir: {}
```

### 🔥 Summary Table

Pattern | Purpose | Example Use Case
-- | -- | --
Sidecar | Enhance main container | Logging, monitoring
Ambassador | Proxy to external services | DB connection proxy
Adapter | Transform data/output | Metrics/log conversion

### 💡 Key Points

- All containers share:
    - Same IP & Port space (localhost)
    - Same Volumes
- Designed for tight coupling
- Managed as a single unit