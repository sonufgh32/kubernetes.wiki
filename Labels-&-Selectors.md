## Kubernetes Labels and Selectors

Labels and Selectors are core Kubernetes features used to organize, identify, group, and manage resources such as Pods, Deployments, Services, and Nodes.
They are widely used for workload selection, filtering, automation, and traffic routing.

## What are Labels?
Labels are key-value pairs attached to Kubernetes objects.
They help identify resources logically instead of by name.

Example:
```
labels:
  app: nginx
  env: production
  tier: frontend
```

Labels can be added to:
- Pods
- Deployments
- ReplicaSets
- Services
- Nodes
- Namespaces

### Why Use Labels?
Labels help in:
- Grouping resources
- Selecting Pods for Services
- Managing Deployments
- Filtering resources with kubectl
- Organizing environments (dev/prod)
- CI/CD automation
- Monitoring & metrics grouping

### Label Syntax Rules
- Key and value are strings
- Keys must be unique per object
- Max key length: 63 characters
- Allowed characters: letters, numbers, ```-```, ```_```, ```.```
- Examples:
  ```
  app: nginx
  env: dev
  version: v1
  team: backend
  ````

### Add Labels to Resource
Example Pod:
```
apiVersion: v1
kind: Pod
metadata:
  name: nginx-pod
  labels:
    app: nginx
    env: dev
spec:
  containers:
  - name: nginx
    image: nginx
```

### View Labels
Show resources with labels:
```
kubectl get pods --show-labels
```

### Add Label to Existing Resource
```
kubectl label pod nginx-pod version=v1
```

### Remove Label
```
kubectl label pod nginx-pod version-
```

## What are Selectors?
Selectors are used to filter or match Kubernetes objects based on labels.
Selectors are used by:
- Services
- ReplicaSets
- Deployments
- kubectl commands

### Types of Selectors
**1. Equality-Based Selector**

Uses:
- ```=```
- ```==```
- ```!=```

Examples:
```
kubectl get pods -l app=nginx
kubectl get pods -l env!=prod
```

**2. Set-Based Selector**

Uses:
- ```in```
- ```notin```
- ```exists```

Examples:
```
kubectl get pods -l 'env in (dev,test)'
kubectl get pods -l 'tier notin (backend)'
kubectl get pods -l app
````

## Service Selector Example
Service routes traffic to matching Pods.
```
apiVersion: v1
kind: Service
metadata:
  name: nginx-service
spec:
  selector:
    app: nginx
  ports:
  - port: 80
    targetPort: 80
```

## Deployment Selector Example
```
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx-deploy
spec:
  replicas: 3
  selector:
    matchLabels:
      app: nginx
  template:
    metadata:
      labels:
        app: nginx
    spec:
      containers:
      - name: nginx
        image: nginx
```

## Summary
Labels are metadata tags attached to Kubernetes resources.
Selectors are rules used to find matching resources.

Together they power:
- Service discovery
- Load balancing
- Scaling
- Filtering
- Automation
- Scheduling

They are one of the most important concepts in Kubernetes.