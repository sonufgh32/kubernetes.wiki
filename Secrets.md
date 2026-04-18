## Kubernetes Secrets

Secrets in Kubernetes are used to store **sensitive information** such as passwords, tokens, API keys, SSH keys, and certificates securely. They help separate confidential data from application code and container images.

Secrets are commonly used for:
- Database passwords
- API keys
- OAuth tokens
- TLS/SSL certificates
- Docker registry credentials
- SSH private keys

## Why Use Secrets?

**Without Secrets:**
- Passwords stored in YAML files or images
- Credentials exposed in Git repositories
- Harder to rotate sensitive data

**With Secrets:**
- Sensitive data stored separately
- Easier credential rotation
- Access can be controlled using RBAC
- Applications consume secrets securely

## Secret Architecture
```
Application Container
       |
       | Reads Secret
       v
+------------------+
|   Kubernetes     |
|     Secret       |
| key=value pairs  |
+------------------+
```

## Important Note

Secrets are Base64 encoded, not encrypted by default.

For stronger protection:
- Enable etcd encryption at rest
- Use RBAC restrictions
- Use external secret managers like AWS Secrets Manager, HashiCorp Vault, or Azure Key Vault

## Types of Kubernetes Secrets

Type | Purpose
-- | --
Opaque | Generic user-defined secrets
kubernetes.io/dockerconfigjson | Container registry credentials
kubernetes.io/tls | TLS certificate and key
kubernetes.io/basic-auth | Username/password
kubernetes.io/ssh-auth | SSH credentials

## Create Secret Using Command Line

**From Literal Values**
```
kubectl create secret generic app-secret \
  --from-literal=DB_USER=admin \
  --from-literal=DB_PASS=MyPassword123
```

**From File**
```
kubectl create secret generic app-secret --from-file=password.txt
```

**Docker Registry Secret**
```
kubectl create secret docker-registry regcred \
  --docker-server=docker.io \
  --docker-username=myuser \
  --docker-password=mypass \
  --docker-email=user@email.com
```

## Create Secret Using YAML
```
apiVersion: v1
kind: Secret
metadata:
  name: app-secret
type: Opaque
data:
  DB_USER: YWRtaW4=
  DB_PASS: TXlQYXNzd29yZDEyMw==
```

## Encode Values to Base64

Linux/macOS:
```
echo -n "admin" | base64
echo -n "MyPassword123" | base64
```

## Use Secret as Environment Variable
```
apiVersion: v1
kind: Pod
metadata:
  name: app-pod
spec:
  containers:
  - name: app
    image: nginx
    env:
    - name: DB_USER
      valueFrom:
        secretKeyRef:
          name: app-secret
          key: DB_USER
    - name: DB_PASS
      valueFrom:
        secretKeyRef:
          name: app-secret
          key: DB_PASS
```

## Use Entire Secret as Environment Variables
```
envFrom:
- secretRef:
    name: app-secret
```

## Use Secret as Volume
```
apiVersion: v1
kind: Pod
metadata:
  name: secret-pod
spec:
  containers:
  - name: app
    image: nginx
    volumeMounts:
    - name: secret-volume
      mountPath: /etc/secret
      readOnly: true
  volumes:
  - name: secret-volume
    secret:
      secretName: app-secret
```

## TLS Secret Example
```
kubectl create secret tls tls-secret \
  --cert=server.crt \
  --key=server.key
```

## Important Notes on Updates
- Mounted secret volumes may refresh automatically after some time.
- Environment variables do not auto-refresh.
- Restart Pods to reload changed values.

## Best Practices
- Never commit secrets to Git
- Restrict access using RBAC
- Enable etcd encryption at rest
- Rotate passwords regularly
- Prefer mounted files over env vars when possible
- Use external vault systems for production

## Summary
Secrets allow Kubernetes workloads to consume confidential data securely without embedding credentials in images or source code.

They can be used as:
- Environment variables
- Mounted files
- Registry credentials
- TLS certificates

Secrets are essential for secure, production-grade Kubernetes deployments.