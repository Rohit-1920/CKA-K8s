# 18. Kubernetes Namespaces and Contexts

Learn how Kubernetes organizes resources using Namespaces and how to manage cluster access using kubeconfig contexts.

---

## 1. What Is a Namespace?

A Namespace provides a way to logically organize and separate Kubernetes resources within a cluster.

Instead of keeping every resource in the same namespace, you can create separate namespaces for different applications, teams, or environments.

**Example:**

- `development` – Development workloads
- `testing` – Testing workloads
- `production` – Production workloads

### Default Namespaces

Kubernetes creates several namespaces automatically.

```bash
kubectl get namespaces
```

| Namespace | Purpose |
|---|---|
| `default` | Namespace used when none is specified |
| `kube-system` | Kubernetes system components |
| `kube-public` | Publicly readable resources |
| `kube-node-lease` | Node heartbeat Lease objects |

---

## 2. Create a Namespace

### Method 1: Imperative Command

```bash
# Create a namespace
kubectl create namespace development

# List namespaces
kubectl get namespaces

# Get details
kubectl describe namespace development
```

### Method 2: Declarative YAML

**File: `development-namespace.yaml`**

```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: development
```

Apply:

```bash
kubectl apply -f development-namespace.yaml
```

---

## 3. Create Resources Inside a Namespace

By default, Kubernetes commands use the `default` namespace unless you specify another namespace or change the active context.

### Create a Pod in a Specific Namespace

```bash
kubectl run nginx \
  --image=nginx \
  --namespace=development
```

The short form is:

```bash
kubectl run nginx --image=nginx -n development
```

### List Resources in a Namespace

```bash
# List Pods in development
kubectl get pods -n development

# List all Pods across namespaces
kubectl get pods -A

# List Deployments in development
kubectl get deployments -n development

# List all resources in a namespace
kubectl get all -n development
```

**Remember:**

- `-n` specifies a namespace.
- `-A` lists resources across all namespaces.
- `kubectl get all` does not literally show every Kubernetes resource type.

---

## 4. Namespace in YAML

You can specify the namespace directly in a resource manifest.

**File: `nginx-pod.yaml`**

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: nginx
  namespace: development
spec:
  containers:
    - name: nginx
      image: nginx
      ports:
        - containerPort: 80
```

Apply:

```bash
kubectl apply -f nginx-pod.yaml
```

Verify:

```bash
kubectl get pods -n development
```

**Important:** If the `namespace` field is omitted, the resource is created in the namespace selected by the current kubectl context, or `default` if no namespace is configured in that context.

---

## 5. Delete a Namespace

```bash
# Delete the namespace
kubectl delete namespace development
```

Deleting a namespace also deletes the namespaced resources inside it.

**Caution:** Namespace deletion is destructive. It can remove Pods, Deployments, Services, ConfigMaps, and other namespaced resources.

---

## 6. What Is a Kubeconfig File?

A kubeconfig file stores the information required by `kubectl` to connect to Kubernetes clusters.

It contains three important concepts:

| Component | Purpose |
|---|---|
| Clusters | Cluster API server endpoint and certificate information |
| Users | Authentication information |
| Contexts | Connect a cluster, user, and optional namespace |

The default kubeconfig location is:

```text
~/.kube/config
```

You can also specify another kubeconfig file using:

```bash
kubectl --kubeconfig=/path/to/config get nodes
```

---

## 7. What Is a Context?

A context is a combination of:

- Cluster
- User
- Namespace (optional)

It tells `kubectl` which cluster and user to use, and which namespace to use by default.

**Example:**

A context named `development-context` could contain:

- Cluster: `development-cluster`
- User: `developer`
- Namespace: `development`

Another context could point to the production cluster and namespace.

This allows you to switch between environments without repeatedly specifying the cluster and user.

---

## 8. View Existing Contexts

```bash
# List all contexts
kubectl config get-contexts

# Display the current context
kubectl config current-context

# Display kubeconfig configuration
kubectl config view
```

Example output of `kubectl config get-contexts`:

```text
CURRENT   NAME                  CLUSTER               AUTHINFO       NAMESPACE
*         development-context   development-cluster   developer      development
          production-context    production-cluster    admin          production
```

The `*` indicates the currently active context.

---

## 9. Create a Context

Use `kubectl config set-context` to create or modify a context.

**Syntax:**

```bash
kubectl config set-context CONTEXT_NAME \
  --cluster=CLUSTER_NAME \
  --user=USER_NAME \
  --namespace=NAMESPACE
```

**Example:**

```bash
kubectl config set-context development-context \
  --cluster=development-cluster \
  --user=developer \
  --namespace=development
```

This creates or updates the context in the kubeconfig file.

**Important:** Creating a context does not create a cluster or user. The referenced cluster and user entries must already exist in kubeconfig.

---

## 10. Switch Between Contexts

Use `kubectl config use-context` to change the active context.

```bash
# Switch to development
kubectl config use-context development-context

# Verify current context
kubectl config current-context

# Switch to production
kubectl config use-context production-context
```

After switching, kubectl uses the cluster and user configured in that context.

---

## 11. Change the Namespace of the Current Context

You do not need to create another context just to change its default namespace.

Use:

```bash
kubectl config set-context --current --namespace=development
```

Verify:

```bash
kubectl config view --minify
```

Now commands without an explicit `-n` use the `development` namespace.

```bash
kubectl get pods
```

To change the default namespace again:

```bash
kubectl config set-context --current --namespace=production
```

**Remember:** This changes the namespace associated with the current context. It does not move existing resources between namespaces.

---

## 12. Complete Context Example

Assume your kubeconfig already contains:

- Cluster: `kind-kind`
- User: `kind-kind`

Create two contexts using the same cluster and user.

### Step 1: Create Development Context

```bash
kubectl config set-context dev-context \
  --cluster=kind-kind \
  --user=kind-kind \
  --namespace=development
```

### Step 2: Create Production Context

```bash
kubectl config set-context prod-context \
  --cluster=kind-kind \
  --user=kind-kind \
  --namespace=production
```

### Step 3: Switch to Development

```bash
kubectl config use-context dev-context
```

### Step 4: Verify

```bash
kubectl config current-context
kubectl get pods
```

The second command uses the `development` namespace.

### Step 5: Switch to Production

```bash
kubectl config use-context prod-context
kubectl get pods
```

Now the commands use the `production` namespace.

**Note:** These example contexts use the same cluster and user. In a real multi-environment setup, the contexts can point to different clusters and credentials.

---

## 13. Important kubectl config Commands

| Command | Purpose |
|---|---|
| `kubectl config view` | Display kubeconfig |
| `kubectl config get-contexts` | List contexts |
| `kubectl config current-context` | Show active context |
| `kubectl config use-context NAME` | Switch context |
| `kubectl config set-context NAME ...` | Create or modify a context |
| `kubectl config set-context --current --namespace=NAME` | Change current context's namespace |
| `kubectl config delete-context NAME` | Delete a context |
| `kubectl config rename-context OLD NEW` | Rename a context |
| `kubectl config unset users.NAME` | Remove a user entry |
| `kubectl config unset clusters.NAME` | Remove a cluster entry |

---

## 14. Namespace vs Context

| Namespace | Context |
|---|---|
| Organizes resources inside a cluster | Selects cluster, user, and optional namespace |
| Provides logical resource separation | Provides a convenient connection configuration |
| Created as a Kubernetes resource | Stored in kubeconfig |
| Example: `development` | Example: `dev-context` |

**Key distinction:** A namespace does not provide complete security isolation by itself. Use RBAC, NetworkPolicies, ResourceQuotas, and other controls when stronger separation is required.

---

## 15. Quick Revision – CKA

- `kubectl get namespaces` – List namespaces.
- `kubectl create namespace NAME` – Create a namespace.
- `kubectl get pods -A` – List Pods across namespaces.
- `kubectl get pods -n NAME` – List Pods in a namespace.
- `kubectl config get-contexts` – List contexts.
- `kubectl config current-context` – Display active context.
- `kubectl config use-context NAME` – Switch context.
- `kubectl config set-context --current --namespace=NAME` – Change default namespace.
- Deleting a namespace deletes its namespaced resources.
- A context combines a cluster, user, and optional namespace.
- A context is not an authorization mechanism; permissions are still enforced by the cluster.

---

## Official Documentation

- [Namespaces](https://kubernetes.io/docs/concepts/overview/working-with-objects/namespaces/)
- [Configure Access to Multiple Clusters](https://kubernetes.io/docs/tasks/access-application-cluster/configure-access-multiple-clusters/)
- [kubectl config](https://kubernetes.io/docs/reference/kubectl/generated/kubectl_config/)
- [kubectl Cheat Sheet](https://kubernetes.io/docs/reference/kubectl/cheatsheet/)
