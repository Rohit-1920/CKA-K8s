# ☸️ Kubernetes ConfigMaps and Secrets

> **ConfigMaps and Secrets** allow you to store configuration data separately from container images and consume it inside Pods.

---

## 1. What are ConfigMaps and Secrets?

### ConfigMap

- Stores non-sensitive configuration data.
- Keeps application configuration separate from container images.
- Can be consumed as environment variables or mounted as files.

**Example:** Application settings, database hostnames and configuration files.

### Secret

- Stores sensitive information such as passwords, tokens and credentials.
- Can be consumed as environment variables or mounted as files.
- Kubernetes Secrets are base64-encoded by default, not encrypted automatically.

**Example:** Database passwords, API tokens and TLS certificates.

### ConfigMap vs Secret

| ConfigMap | Secret |
|---|---|
| Stores non-sensitive data. | Stores sensitive data. |
| Data is stored as plain text. | Data is base64-encoded by default. |
| Used for application configuration. | Used for credentials and sensitive information. |
| `configMapKeyRef` | `secretKeyRef` |

**Important:** Base64 encoding is not encryption. Enable encryption at rest and restrict access using RBAC when handling sensitive data.

---

## 2. Creating a ConfigMap

ConfigMaps can be created using imperative commands or YAML.

### Method 1: Using Imperative Commands

```bash
kubectl create configmap app-config --from-literal=APP_COLOR=blue
```

Creates a ConfigMap with a key-value pair.

```bash
kubectl create configmap app-config --from-literal=APP_COLOR=blue --from-literal=APP_ENV=production
```

Creates a ConfigMap with multiple key-value pairs.

### Method 2: Using YAML

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: app-config
data:
  APP_COLOR: blue
  APP_ENV: production
```

**Explanation:**

- `kind: ConfigMap`: Creates a ConfigMap resource.
- `metadata.name`: Defines the ConfigMap name.
- `data`: Stores configuration values as key-value pairs.

### Apply and Verify

```bash
kubectl apply -f configmap.yaml
```

Creates or updates the ConfigMap.

```bash
kubectl get configmaps
```

Lists all ConfigMaps.

```bash
kubectl describe configmap app-config
```

Displays ConfigMap details.

```bash
kubectl get configmap app-config -o yaml
```

Displays the complete ConfigMap YAML.

---

## 3. Using ConfigMap as Environment Variables

A Pod can consume ConfigMap values as environment variables.

### Example: Pod YAML

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: nginx-config
spec:
  containers:
    - name: nginx
      image: nginx
      env:
        - name: APP_COLOR
          valueFrom:
            configMapKeyRef:
              name: app-config
              key: APP_COLOR
```

**Explanation:**

| Field | Meaning |
|---|---|
| `env` | Defines container environment variables. |
| `valueFrom` | Gets the value from another Kubernetes resource. |
| `configMapKeyRef` | References a specific ConfigMap key. |
| `name` | ConfigMap name. |
| `key` | Key whose value is required. |

### Apply and Verify

```bash
kubectl apply -f pod.yaml
```

Creates the Pod using the ConfigMap value.

```bash
kubectl exec nginx-config -- printenv APP_COLOR
```

Displays the environment variable inside the container.

### Using All ConfigMap Values

Instead of defining every environment variable separately, use `envFrom`.

```yaml
envFrom:
  - configMapRef:
      name: app-config
```

Imports all key-value pairs from the ConfigMap as environment variables.

---

## 4. Mounting ConfigMap as a Volume

A ConfigMap can also be mounted as files inside a container.

### Example: Pod YAML

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: nginx-config-volume
spec:
  containers:
    - name: nginx
      image: nginx
      volumeMounts:
        - name: config-volume
          mountPath: /etc/app-config
  volumes:
    - name: config-volume
      configMap:
        name: app-config
```

**Explanation:**

- `volumes`: Defines a volume for the Pod.
- `configMap`: Uses the specified ConfigMap as the volume source.
- `volumeMounts`: Mounts the volume inside the container.
- `mountPath`: Directory where ConfigMap keys appear as files.

**Result:** Each ConfigMap key becomes a file inside `/etc/app-config`.

### Verify

```bash
kubectl exec nginx-config-volume -- ls /etc/app-config
```

Lists the mounted configuration files.

```bash
kubectl exec nginx-config-volume -- cat /etc/app-config/APP_COLOR
```

Displays the contents of the mounted file.

---

## 5. Creating a Secret

Secrets can also be created using imperative commands or YAML.

### Method 1: Using Imperative Commands

```bash
kubectl create secret generic db-secret --from-literal=DB_PASSWORD=myPassword123
```

Creates a generic Secret containing a database password.

```bash
kubectl get secrets
```

Lists all Secrets.

### Method 2: Using YAML

Secret values in the `data` field must be base64-encoded.

First, encode the value:

```bash
echo -n 'myPassword123' | base64
```

Encodes the password without adding a newline.

Example output:

```text
bXlQYXNzd29yZDEyMw==
```

### Secret YAML

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: db-secret
type: Opaque
data:
  DB_PASSWORD: bXlQYXNzd29yZDEyMw==
```

**Explanation:**

| Field | Meaning |
|---|---|
| `kind: Secret` | Creates a Secret resource. |
| `type: Opaque` | Generic Secret type. |
| `data` | Stores base64-encoded values. |

**Alternative:** Use `stringData` to provide plain-text values in YAML. Kubernetes converts them into the Secret's stored data representation.

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: db-secret
type: Opaque
stringData:
  DB_PASSWORD: myPassword123
```

**Important:** Do not commit real credentials or passwords to GitHub, even if they are base64-encoded.

### Apply and Verify

```bash
kubectl apply -f secret.yaml
```

Creates or updates the Secret.

```bash
kubectl get secrets
```

Lists all Secrets.

```bash
kubectl describe secret db-secret
```

Displays Secret metadata and key names without showing the actual values.

```bash
kubectl get secret db-secret -o yaml
```

Displays the Secret YAML, including base64-encoded values.

---

## 6. Using Secret as Environment Variables

A Pod can consume Secret values as environment variables.

### Example: Pod YAML

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: nginx-secret
spec:
  containers:
    - name: nginx
      image: nginx
      env:
        - name: DB_PASSWORD
          valueFrom:
            secretKeyRef:
              name: db-secret
              key: DB_PASSWORD
```

**Explanation:**

| Field | Meaning |
|---|---|
| `env` | Defines environment variables. |
| `valueFrom` | Gets the value from another resource. |
| `secretKeyRef` | References a specific Secret key. |
| `name` | Secret name. |
| `key` | Secret key to retrieve. |

### Apply and Verify

```bash
kubectl apply -f pod.yaml
```

Creates the Pod using the Secret.

```bash
kubectl exec nginx-secret -- printenv DB_PASSWORD
```

Displays the environment variable inside the container. Avoid running this with real credentials in shared terminals or logs.

### Using All Secret Values

```yaml
envFrom:
  - secretRef:
      name: db-secret
```

Imports all Secret key-value pairs as environment variables.

---

## 7. Mounting Secret as a Volume

Secrets can also be mounted as files inside containers.

### Example: Pod YAML

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: nginx-secret-volume
spec:
  containers:
    - name: nginx
      image: nginx
      volumeMounts:
        - name: secret-volume
          mountPath: /etc/db-secret
          readOnly: true
  volumes:
    - name: secret-volume
      secret:
        secretName: db-secret
```

**Explanation:**

- `secret`: Defines the Secret as a volume source.
- `secretName`: Specifies the Secret to mount.
- `volumeMounts`: Mounts the Secret volume inside the container.
- `readOnly: true`: Prevents writes through this mount.

**Result:** Each Secret key becomes a file inside `/etc/db-secret`.

### Verify

```bash
kubectl exec nginx-secret-volume -- ls /etc/db-secret
```

Lists the mounted Secret files.

```bash
kubectl exec nginx-secret-volume -- cat /etc/db-secret/DB_PASSWORD
```

Displays the Secret value. Avoid exposing real credentials in terminal output or logs.

---

## 8. Updating ConfigMaps and Secrets

ConfigMaps and Secrets can be updated when application configuration or credentials change.

### Update ConfigMap

```bash
kubectl edit configmap app-config
```

Opens the ConfigMap for editing.

### Update Secret

```bash
kubectl edit secret db-secret
```

Opens the Secret for editing. Values in `data` must be base64-encoded.

### Important Behaviour

| Consumption Method | Update Behaviour |
|---|---|
| Environment variables | Existing container environment variables do not update automatically. |
| Volume mounts | Mounted files are eventually updated by Kubernetes. |
| `subPath` volume mounts | Updates are not propagated automatically. |

**Remember:** Even when mounted files are updated, the application may need to reload its configuration to use the new values.

For environment variables, recreate or restart the Pod to consume updated values.

---

## 9. Important Commands

| Command | Purpose |
|---|---|
| `kubectl create configmap app-config --from-literal=KEY=value` | Creates a ConfigMap imperatively. |
| `kubectl get configmaps` | Lists ConfigMaps. |
| `kubectl describe configmap app-config` | Displays ConfigMap details. |
| `kubectl create secret generic db-secret --from-literal=KEY=value` | Creates a generic Secret. |
| `kubectl get secrets` | Lists Secrets. |
| `kubectl describe secret db-secret` | Displays Secret metadata and keys. |
| `kubectl get secret db-secret -o yaml` | Displays Secret YAML. |
| `kubectl edit configmap app-config` | Edits a ConfigMap. |
| `kubectl edit secret db-secret` | Edits a Secret. |
| `kubectl exec <pod-name> -- printenv KEY` | Checks an environment variable. |
| `kubectl exec <pod-name> -- ls <path>` | Lists mounted files. |

---

## 10. Troubleshooting

### Pod remains in CreateContainerConfigError

**Possible reason:** Referenced ConfigMap or Secret does not exist, or the requested key is missing.

```bash
kubectl describe pod <pod-name>
```

Check Events for missing configuration references.

### Environment variable is empty or unavailable

**Possible reason:**
- Incorrect ConfigMap or Secret name.
- Incorrect key name.
- Referenced resource does not exist.

```bash
kubectl describe pod <pod-name>
```

Inspect the Pod configuration and events.

### ConfigMap or Secret volume is not mounted

**Possible reason:**
- Incorrect volume source name.
- Incorrect `volumeMounts` configuration.
- Missing ConfigMap or Secret.

```bash
kubectl describe pod <pod-name>
```

Check volume-related events.

### Updated environment variable is not reflected

**Reason:** Environment variables are populated when the container starts.

Recreate or restart the Pod to consume the updated value.

---

## 11. Quick Revision

| Concept | Remember |
|---|---|
| ConfigMap | Stores non-sensitive configuration. |
| Secret | Stores sensitive configuration. |
| `data` | Stores ConfigMap values and base64-encoded Secret values. |
| `stringData` | Allows plain-text Secret values in YAML. |
| `configMapKeyRef` | Imports one ConfigMap key as an environment variable. |
| `secretKeyRef` | Imports one Secret key as an environment variable. |
| `configMapRef` | Imports all ConfigMap values using `envFrom`. |
| `secretRef` | Imports all Secret values using `envFrom`. |
| ConfigMap volume | Exposes configuration as files. |
| Secret volume | Exposes Secret values as files. |
| Environment variable update | Requires container restart or recreation. |
| Mounted volume update | Files are eventually updated, except `subPath` mounts. |

---

## 📚 Official Documentation

- [Kubernetes – ConfigMaps](https://kubernetes.io/docs/concepts/configuration/configmap/)
- [Kubernetes – Secrets](https://kubernetes.io/docs/concepts/configuration/secret/)
- [Kubernetes – Distribute Credentials Securely](https://kubernetes.io/docs/tasks/inject-data-application/distribute-credentials-secure/)
