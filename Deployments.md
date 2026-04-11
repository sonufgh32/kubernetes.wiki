# 🚀 Kubernetes Deployment - Complete Guide

## 🧭 What is a Deployment?

A **Deployment** is a higher-level Kubernetes object used to **manage Pods and ReplicaSets**.

👉 It ensures:
- Desired number of Pods
- Rolling updates
- Rollbacks
- Self-healing

---

## 🎯 Why Use Deployment?

- Automates pod management
- Enables zero-downtime deployments
- Supports version control of applications
- Provides easy scaling

---

## 🏗️ Deployment Architecture
    +----------------------+
    |     Deployment       |
    +----------------------+
              |
              ↓
       +--------------+
       | ReplicaSet   |
       +--------------+
          |    |    |
         Pod  Pod  Pod

---


👉 Deployment manages ReplicaSets → ReplicaSets manage Pods

---

## 📦 Key Components

| Field | Description |
|------|------------|
| replicas | Number of desired pods |
| selector | Identifies pods |
| template | Pod definition |
| strategy | Update strategy |

---

## 🔧 Deployment YAML Example

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: my-deployment
  labels:
    app: nginx
spec:
  replicas: 3
  selector:
    matchLabels:
      app: nginx
  strategy:
    type: RollingUpdate
  template:
    metadata:
      labels:
        app: nginx
    spec:
      containers:
      - name: nginx
        image: nginx:1.25
        ports:
        - containerPort: 80
```

---

# 🔄 Deployment Strategies

Strategy | Downtime | Complexity | Use Case
-- | -- | -- | --
Rolling Update | ❌ No | Low | Default production
Recreate | ✅ Yes | Very Low | Simple apps
Blue-Green | ❌ No | Medium | Safe releases
Canary | ❌ No | High | Risk mitigation

## 🔷 1. Rolling Update (Default Strategy)

💡 Description: Gradually replaces old Pods with new ones in a controlled manner.

⚙️ How it works
- New Pods are created incrementally
- Old Pods are terminated gradually
- Ensures application availability during update

🧠 Configuration
```
apiVersion: apps/v1
kind: Deployment
metadata:
  name: rolling-update-demo
spec:
  replicas: 3
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxUnavailable: 1
      maxSurge: 1
  selector:
    matchLabels:
      app: demo
  template:
    metadata:
      labels:
        app: demo
    spec:
      containers:
      - name: app
        image: nginx:latest
```
✅ Pros
- Zero downtime
- Safe and gradual rollout

❌ Cons
- Slower rollout
- Multiple versions run simultaneously

## 🔷 2. Recreate Strategy

💡 Description: Terminates all existing Pods before creating new ones.

⚙️ How it works
- Old Pods are deleted
- New Pods are created afterward

🧠 Configuration
```
apiVersion: apps/v1
kind: Deployment
metadata:
  name: recreate-demo
spec:
  replicas: 3
  strategy:
    type: Recreate
  selector:
    matchLabels:
      app: demo
  template:
    metadata:
      labels:
        app: demo
    spec:
      containers:
      - name: app
        image: nginx:latest
```

✅ Pros
- Simple to implement
- No version conflicts

❌ Cons
- Causes downtime

## 🔷 3. Blue-Green Deployment

💡 Description
Runs two environments:
- Blue → Current version
- Green → New version

⚙️ How it works
- Deploy new version separately
- Switch traffic using Service
- Rollback by switching back

🧠 Example (Service switch)
```
apiVersion: v1
kind: Service
metadata:
  name: my-service
spec:
  selector:
    app: green   # switch between blue/green
  ports:
    - port: 80
      targetPort: 80
```

✅ Pros
- Instant rollback
- Zero downtime

❌ Cons
- Requires double resources
- Manual switching

## 🔷 4. Canary Deployment

💡 Description
Deploys new version to a small subset of users first.

⚙️ How it works
- Deploy new version alongside old
- Route small % of traffic
- Gradually increase traffic
🧠 Example (Conceptual)
```
# Requires Ingress/Service Mesh (e.g., Istio)
# Traffic split example (pseudo)
traffic:
  - version: v1
    weight: 80
  - version: v2
    weight: 20
```

✅ Pros
- Reduced risk
- Real-world validation
❌ Cons
- Complex setup
- Needs advanced routing