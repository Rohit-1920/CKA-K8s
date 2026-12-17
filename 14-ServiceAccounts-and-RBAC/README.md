# ☸️ Kubernetes ServiceAccounts and RBAC

> ServiceAccounts provide identities to workloads, while RBAC (Role-Based Access Control) controls what those identities and users are allowed to do inside a Kubernetes cluster.

---

## 1. What is a ServiceAccount?

A **ServiceAccount (SA)** provides an identity to a process running inside a Pod.

When an application inside a Pod communicates with the Kubernetes API server, it uses a ServiceAccount to authenticate.

**Why do we use it?**
- To give Pods an identity.
- To allow applications to interact with the Kubernetes API.
- To control what a Pod can access using RBAC.

**Example:** A monitoring application running inside a Pod may need permission to read Pods and Nodes.

---

## 2. Default ServiceAccount

Every Kubernetes namespace automatically gets a ServiceAccount named `default`.

- If you don't specify a ServiceAccount, the Pod uses the namespace's `default` ServiceAccount.
- Each namespace has its own `default` ServiceAccount.
- By default, it does not have additional permissions beyond the permissions available to authenticated identities through the cluster's RBAC configuration.

```bash
kubectl get serviceaccounts
# Lists ServiceAccounts in the current namespace

kubectl get sa -n kube-system
# Lists ServiceAccounts in kube-system

kubectl describe sa default
# Displays details of the default ServiceAccount
```

---

## 3. Creating a ServiceAccount

**Imperative way:**

```bash
kubectl create serviceaccount my-sa
# Creates a ServiceAccount named my-sa
```

**Declarative way:**

```yaml
apiVersion: v1
kind: ServiceAccount
metadata:
  name: my-sa
  namespace: default
```

```bash
kubectl apply -f serviceaccount.yaml
# Creates or updates the ServiceAccount
```

**Verify:**

```bash
kubectl get sa
# Lists ServiceAccounts

kubectl describe sa my-sa
# Displays ServiceAccount details
```

---

## 4. Assigning a ServiceAccount to a Pod

Use `serviceAccountName` inside the Pod specification to assign a ServiceAccount.

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: sa-pod
spec:
  serviceAccountName: my-sa
  containers:
    - name: nginx
      image: nginx
```

```bash
kubectl apply -f pod.yaml
# Creates the Pod using my-sa

kubectl get pod sa-pod -o yaml
# Checks the Pod specification
```

**Important:**

- `serviceAccountName` specifies which ServiceAccount the Pod uses.
- If omitted, Kubernetes assigns the namespace's `default` ServiceAccount.
- The ServiceAccount must exist in the same namespace as the Pod.
- Kubernetes normally provides short-lived, rotating API credentials through projected ServiceAccount tokens when token automounting is enabled.
- You can disable automatic token mounting using `automountServiceAccountToken: false` when the Pod does not need Kubernetes API access.

---

## 5. What is RBAC?

**RBAC (Role-Based Access Control)** controls who can perform which actions on Kubernetes resources.

RBAC uses four main objects:

| Object | Purpose |
|---|---|
| Role | Defines permissions within a namespace |
| RoleBinding | Grants a Role's permissions to a user, group, or ServiceAccount |
| ClusterRole | Defines permissions at cluster scope or reusable permissions |
| ClusterRoleBinding | Grants ClusterRole permissions across the cluster |

**RBAC permissions are additive.** There are no deny rules in standard Kubernetes RBAC.

### Creating a Role

A Role defines permissions within a particular namespace.

Example: Allow reading Pods in the `default` namespace.

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: pod-reader
  namespace: default
rules:
  - apiGroups: [""]
    resources: ["pods"]
    verbs: ["get", "list", "watch"]
```

**Understanding the fields:**

| Field | Meaning |
|---|---|
| `apiGroups: [""]` | Core API group containing Pods |
| `resources: ["pods"]` | Resource on which permissions apply |
| `verbs` | Allowed operations |
| `get` | Read a specific resource |
| `list` | List resources |
| `watch` | Watch resource changes |

**Common verbs:**

| Verb | Purpose |
|---|---|
| get | Read a resource |
| list | List resources |
| watch | Monitor changes |
| create | Create resources |
| update | Update resources |
| patch | Partially modify resources |
| delete | Delete resources |

```bash
kubectl apply -f role.yaml
# Creates the Role

kubectl get roles
# Lists Roles in the current namespace
```

### Creating a RoleBinding

A RoleBinding connects a Role to a subject such as a ServiceAccount, user, or group.

Example: Give `my-sa` permission to read Pods using the `pod-reader` Role.

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: pod-reader-binding
  namespace: default
subjects:
  - kind: ServiceAccount
    name: my-sa
    namespace: default
roleRef:
  apiGroup: rbac.authorization.k8s.io
  kind: Role
  name: pod-reader
```

**Understanding the fields:**

| Field | Meaning |
|---|---|
| `subjects` | Who receives the permissions |
| `kind` | Subject type: ServiceAccount, User, or Group |
| `name` | Subject name |
| `namespace` | Namespace of the ServiceAccount |
| `roleRef` | Role or ClusterRole being referenced |
| `kind: Role` | References a Role |
| `name: pod-reader` | Name of the Role |

```bash
kubectl apply -f rolebinding.yaml
# Creates the RoleBinding

kubectl get rolebindings
# Lists RoleBindings in the current namespace
```

**Result:** `my-sa` can now get, list, and watch Pods in the `default` namespace.

---

## 6. ClusterRole and ClusterRoleBinding

### ClusterRole

A ClusterRole defines permissions that can be used at cluster scope.

It can grant access to:
- Cluster-scoped resources such as Nodes and PersistentVolumes.
- Namespaced resources across namespaces when used with a ClusterRoleBinding.
- Namespaced resources within one namespace when referenced by a RoleBinding.

Example: Allow reading Nodes.

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRole
metadata:
  name: node-reader
rules:
  - apiGroups: [""]
    resources: ["nodes"]
    verbs: ["get", "list", "watch"]
```

```bash
kubectl apply -f clusterrole.yaml
# Creates the ClusterRole

kubectl get clusterroles
# Lists ClusterRoles
```

### ClusterRoleBinding

A ClusterRoleBinding grants the permissions of a ClusterRole across the cluster.

Example: Grant the `node-reader` ClusterRole to `my-sa`.

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRoleBinding
metadata:
  name: node-reader-binding
subjects:
  - kind: ServiceAccount
    name: my-sa
    namespace: default
roleRef:
  apiGroup: rbac.authorization.k8s.io
  kind: ClusterRole
  name: node-reader
```

```bash
kubectl apply -f clusterrolebinding.yaml
# Creates the ClusterRoleBinding

kubectl get clusterrolebindings
# Lists ClusterRoleBindings
```

**Result:** `my-sa` can read Nodes across the cluster.

---

## 7. Role vs ClusterRole

| Feature | Role | ClusterRole |
|---|---|---|
| Scope | Namespace | Cluster |
| Namespace required in metadata | Yes | No |
| Namespaced resources | Yes | Yes |
| Cluster-scoped resources | No | Yes |
| Can be used with RoleBinding | Yes | Yes |
| Can be used with ClusterRoleBinding | No | Yes |

**Important distinction:**

- A RoleBinding can reference either a Role or a ClusterRole.
- Even when a RoleBinding references a ClusterRole, permissions apply only within the RoleBinding's namespace.
- A ClusterRoleBinding grants the referenced ClusterRole permissions at cluster scope.

---

## 8. Checking Permissions with kubectl auth can-i

Use `kubectl auth can-i` to check whether a user or ServiceAccount is allowed to perform an operation.

**Basic syntax:**

```bash
kubectl auth can-i <verb> <resource>
```

**Examples:**

```bash
kubectl auth can-i get pods
# Checks whether your current identity can get Pods

kubectl auth can-i create deployments
# Checks whether your current identity can create Deployments

kubectl auth can-i get pods --as=system:serviceaccount:default:my-sa
# Checks whether my-sa can get Pods

kubectl auth can-i list pods -n kube-system --as=system:serviceaccount:default:my-sa
# Checks whether my-sa can list Pods in kube-system

kubectl auth can-i --list --as=system:serviceaccount:default:my-sa
# Lists permissions available to my-sa in the current namespace

kubectl auth can-i get nodes --as=system:serviceaccount:default:my-sa
# Checks whether my-sa can read Nodes
```

**Possible results:**

- `yes` – The operation is allowed.
- `no` – The operation is not allowed.

**Note:** Impersonating another identity with `--as` requires your current identity to have permission to impersonate that user or ServiceAccount.

---

## 9. Important Commands

| Command | Purpose |
|---|---|
| `kubectl get sa` | List ServiceAccounts |
| `kubectl describe sa my-sa` | Describe a ServiceAccount |
| `kubectl create sa my-sa` | Create a ServiceAccount |
| `kubectl get roles` | List Roles |
| `kubectl get rolebindings` | List RoleBindings |
| `kubectl get clusterroles` | List ClusterRoles |
| `kubectl get clusterrolebindings` | List ClusterRoleBindings |
| `kubectl describe role pod-reader` | Describe a Role |
| `kubectl describe rolebinding pod-reader-binding` | Describe a RoleBinding |
| `kubectl auth can-i get pods` | Check permissions |
| `kubectl auth can-i --list` | List permissions for current identity |

---

## 10. Troubleshooting

| Problem | Possible Reason | Solution |
|---|---|---|
| Pod uses wrong ServiceAccount | `serviceAccountName` missing or incorrect | Check Pod specification |
| ServiceAccount not found | Wrong namespace or name | Verify with `kubectl get sa` |
| `Forbidden` error | Missing RBAC permission | Check Role and RoleBinding |
| `can-i` returns `no` | Permission not granted | Verify verbs, resources, and bindings |
| Cannot read Nodes | Role used instead of ClusterRole | Use ClusterRole and ClusterRoleBinding |
| RoleBinding not working | Incorrect subject or `roleRef` | Verify names and namespaces |
| Token unavailable | Token automounting disabled or no token projected | Check automount settings and token projection |

**Useful debugging commands:**

```bash
kubectl get sa
# Verify ServiceAccount exists

kubectl get role,rolebinding
# Check namespaced RBAC objects

kubectl get clusterrole,clusterrolebinding
# Check cluster-wide RBAC objects

kubectl describe rolebinding pod-reader-binding
# Inspect the subject and referenced Role

kubectl auth can-i get pods --as=system:serviceaccount:default:my-sa
# Test the ServiceAccount's permission
```

---

## 11. Quick Revision

| Concept | Remember |
|---|---|
| ServiceAccount | Identity for a Pod or workload |
| Default ServiceAccount | Automatically assigned when none is specified |
| `serviceAccountName` | Assigns a ServiceAccount to a Pod |
| Role | Defines namespace-level permissions |
| RoleBinding | Grants Role or ClusterRole permissions within one namespace |
| ClusterRole | Defines cluster-scoped or reusable permissions |
| ClusterRoleBinding | Grants ClusterRole permissions cluster-wide |
| `kubectl auth can-i` | Checks whether an operation is allowed |
| RBAC | Controls access through roles and bindings |

**Remember the flow:**

`Pod → ServiceAccount → RoleBinding → Role → Permissions`

For cluster-wide access:

`Pod → ServiceAccount → ClusterRoleBinding → ClusterRole → Permissions`

---

## 12. Official Documentation

- [Service Accounts](https://kubernetes.io/docs/concepts/security/service-accounts/)
- [Using RBAC Authorization](https://kubernetes.io/docs/reference/access-authn-authz/rbac/)
- [Configure Service Accounts for Pods](https://kubernetes.io/docs/tasks/configure-pod-container/configure-service-account/)
- [kubectl auth can-i](https://kubernetes.io/docs/reference/kubectl/generated/kubectl_auth/kubectl_auth_can-i/)

---

**Keep in mind:** Authentication identifies who is making the request; authorization determines what that identity is allowed to do. ServiceAccounts provide workload identity, and RBAC provides authorization.
