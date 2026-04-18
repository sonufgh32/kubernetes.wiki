# Kubernetes ConfigMaps

ConfigMaps in Kubernetes are used to store non-sensitive configuration data as key-value pairs. They help separate application configuration from container images, making applications portable and easier to manage.

ConfigMaps are commonly used to pass:

- Environment variables
- Application properties files
- Command-line arguments
- Configuration files
- Runtime settings

## Why Use ConfigMaps?

Without ConfigMaps:
- Configuration is hardcoded inside images
- Need to rebuild image for every config change

With ConfigMaps:
- Update config without rebuilding image
- Reuse same image across Dev/Test/Prod
- Keep configuration separate from code
- Easier CI/CD deployments

## ConfigMap Architecture
```
Application Container
       |
       | Reads Config
       v
+------------------+
|   ConfigMap      |
| key=value pairs  |
+------------------+
```

## Create ConfigMap Using Command Line
**From Literal Values**
```
kubectl create configmap app-config \
  --from-literal=APP_ENV=dev \
  --from-literal=LOG_LEVEL=debug
```

**From File**
```
kubectl create configmap app-config --from-file=app.properties
```

**From Directory**
```
kubectl create configmap app-config --from-file=config/
```

## Create ConfigMap Using YAML
```
apiVersion: v1
kind: ConfigMap
metadata:
  name: app-config
data:
  APP_ENV: dev
  LOG_LEVEL: info
  app.properties: |
    server.port=8080
    db.host=mysql
    db.port=3306
```

## Use ConfigMap as Environment Variables
```
apiVersion: v1
kind: Pod
metadata:
  name: nginx-pod
spec:
  containers:
  - name: nginx
    image: nginx
    env:
    - name: APP_ENV
      valueFrom:
        configMapKeyRef:
          name: app-config
          key: APP_ENV
```

## Use Entire ConfigMap as Env Variables
```
apiVersion: v1
kind: Pod
metadata:
  name: app-pod
spec:
  containers:
  - name: app
    image: nginx
    envFrom:
    - configMapRef:
        name: app-config
```

## Use ConfigMap as Volume
```
apiVersion: v1
kind: Pod
metadata:
  name: config-pod
spec:
  containers:
  - name: app
    image: nginx
    volumeMounts:
    - name: config-volume
      mountPath: /etc/config
  volumes:
  - name: config-volume
    configMap:
      name: app-config
```

## Important Note on Updates
- Mounted ConfigMap volumes may update automatically after some time.
- Environment variables do not auto-refresh.
- Restart Pod to reload env variable values.

## ConfigMap vs Secret

Feature | ConfigMap | Secret
-- | -- | --
Purpose | Non-sensitive config | Sensitive data
Storage | Plain text | Base64 encoded
Example | URLs, Ports | Passwords, Tokens

Use Secrets for:
- DB passwords
- API keys
- Certificates

## Best Practices
- Keep configs externalized
- Use Secrets for confidential data
- Use separate ConfigMaps per app/environment
- Version configs in Git
- Restart apps when env values change

## Summary
ConfigMaps allow Kubernetes applications to consume external configuration without rebuilding images.
They can be used as:
- Environment variables
- Files inside containers
- Command arguments

ConfigMaps are essential for clean, scalable, and production-ready Kubernetes deployments.