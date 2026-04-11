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