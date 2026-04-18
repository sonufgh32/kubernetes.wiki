Namespaces in Kubernetes provide a way to logically divide cluster resources between multiple users, teams, projects, or environments. They help organize workloads, apply security policies, and manage resources efficiently within the same cluster.

## What is a Namespace?
A Namespace is a virtual partition inside a Kubernetes cluster that isolates resources like:
- Pods
- Services
- Deployments
- ConfigMaps
- Secrets
- Jobs

Namespaces do not isolate cluster-wide resources such as:
- Nodes
- PersistentVolumes
- StorageClasses
- Namespaces themselves

## Why Use Namespaces?
Namespaces are useful when:
- Multiple teams share the same cluster
- Separating environments like Dev, Test, Prod
- Applying RBAC permissions
- Setting resource quotas
- Avoiding naming conflicts
Example: Two teams can both create a Deployment named ```frontend``` in different namespaces.

## Default Namespaces in Kubernetes
Namespace | Purpose
-- | --
```default``` | Default namespace for user workloads
```kube-system``` | System components like DNS, scheduler
```kube-public``` | Publicly readable resources
```kube-node-lease``` | Node heartbeat objects

## Best Practices
- Use separate namespaces for environments
- Apply ResourceQuota and LimitRange
- Use RBAC for access control
- Use labels for better organization
- Avoid putting everything in ```default```

## Important Notes
- Namespace names must be unique in cluster
- Most objects are namespaced, but some are cluster-scoped
- DNS works namespace-wise:
  - ```service-name.namespace.svc.cluster.local```
- Example:
  - ```mysql.dev.svc.cluster.local```