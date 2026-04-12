# 🌐 Kubernetes Service - LoadBalancer

### 📌 Overview

A LoadBalancer Service in Kubernetes exposes your application to the external world by provisioning a cloud provider’s load balancer (like AWS ELB, Azure LB, GCP LB).

It is the most common way to expose production applications running in Kubernetes.

### 🚀 How It Works
- You create a Service with ```type: LoadBalancer```
- Kubernetes communicates with the cloud provider
- A public IP address is provisioned
- Traffic is routed:
```External User → Load Balancer → NodePort → Pod```

---

### 🧱 Architecture Diagram
```
        🌍 Internet
             |
      [ External IP ]
             |
      ┌─────────────┐
      │ LoadBalancer│
      └──────┬──────┘
             |
        NodePort
             |
      ┌──────┴──────┐
      │   Worker    │
      │    Nodes    │
      └──────┬──────┘
             |
          Pods
```

---

### 🛠️ YAML Example
```
apiVersion: v1
kind: Service
metadata:
  name: my-loadbalancer-service
spec:
  type: LoadBalancer
  selector:
    app: my-app
  ports:
    - protocol: TCP
      port: 80          # External Port
      targetPort: 8080  # Pod Port
      nodePort: 30007   # Optional (auto-assigned if not provided)
```

---

### 🔍 Explanation of Fields
Field | Description
-- | --
type | Set to LoadBalancer to expose externally
selector | Matches Pods using labels
port | Port exposed to the internet
targetPort | Port on the container
nodePort | Internal port on each node

---

### ⚙️ Key Features
- ✅ Automatically provisions external load balancer
- ✅ Supports cloud-native integrations
- ✅ Distributes traffic across multiple pods
- ✅ Highly available and scalable

### ☁️ Cloud Provider Support
Provider | Supported
-- | --
AWS | ✅ ELB / NLB
Azure | ✅ Azure Load Balancer
GCP | ✅ Cloud Load Balancer
Minikube | ⚠️ Requires tunnel

### 🧪 Use Case Example
- Deploying a web application
- Hosting APIs publicly
- Running microservices exposed to users

### 🏁 Conclusion

The LoadBalancer Service is the simplest and most powerful way to expose applications externally in Kubernetes, especially in cloud environments. It abstracts away networking complexity and provides a production-ready entry point.