# 🧩 Kubernetes Pods - Complete Guide

## 🧭 What is a Pod?

A **Pod** is the **smallest deployable unit** in Kubernetes.

- Represents a single instance of a running process
- Can contain **one or more containers**
- Containers inside a pod share:
  - Network (same IP & port space)
  - Storage (shared volumes)

---

## 🏗️ Pod Architecture
<html>
<body>
<!--StartFragment--><html><head></head><body>
Pod
--
Container 1
Container 2
------------------
Shared Network
Shared Storage
+----------------------+

</body></html><!--EndFragment-->
</body>
</html>