# ☸️ Kubernetes ReplicaSet

> A ReplicaSet ensures that a specified number of identical Pods are running at all times.

---

## 1. What is a ReplicaSet?

A **ReplicaSet (RS)** is a Kubernetes controller that maintains the desired number of Pod replicas.

It continuously monitors the Pods matching its selector and creates or deletes Pods to maintain the required count.

### Why do we need ReplicaSets?

Imagine an application requires 3 Pod instances.

- If one Pod gets deleted, only 2 remain.
- ReplicaSet detects the missing Pod.
- It creates a replacement Pod to maintain the desired count of 3.

**Key Point:** ReplicaSet helps maintain application availability by ensuring the desired number of Pods exists.

---

## 2. ReplicaSet vs ReplicationController

Both ReplicaSet and ReplicationController maintain the desired number of Pods, but ReplicaSet provides more flexible Pod selection.

### Why use ReplicaSet over ReplicationController?

The main advantage is **set-based selector support**.

| Feature | ReplicationController | ReplicaSet |
|---|---|---|
| Maintains Pod replicas | Yes | Yes |
| Equality-based selectors | Yes | Yes |
| Set-based selectors | No | Yes |
| `matchLabels` | No | Yes |
| `matchExpressions` | No | Yes |
| Selector flexibility | Limited | More flexible |

### Understanding the Difference

ReplicationController supports equality-based selectors:

```yaml
selector:
  app: nginx
```

This matches Pods having the label `app=nginx`.

ReplicaSet supports both equality-based and set-based selectors:

```yaml
selector:
  matchExpressions:
    - key: environment
      operator: In
      values:
        - production
        - staging
```

This matches Pods whose `environment` label is either `production` or `staging`.

**Why ReplicaSet is preferred:**

- More flexible Pod selection.
- Supports multiple selector conditions.
- Allows selection based on a set of label values.
- Is the controller used by Deployments to manage Pod replicas.

**Important:** In real-world applications, we generally use a Deployment rather than creating a ReplicaSet directly. A Deployment manages ReplicaSets and provides rolling updates, revision history, and rollback capabilities.

---

## 3. How ReplicaSet Works

A ReplicaSet continuously compares the desired number of replicas with the actual number of matching Pods.

### Architecture

```text
              ReplicaSet
             Replicas: 3
                  |
           Checks Pod Count
                  |
        +---------+---------+
        |         |         |
      Pod 1     Pod 2     Pod 3
        |         |         |
      Running   Running   Running
```

If the number of matching Pods becomes lower than the desired count, ReplicaSet creates replacement Pods.

If the number becomes higher, it removes excess Pods.

---

## 4. Create a ReplicaSet

Create a file named `rs.yaml`.

### rs.yaml

```yaml
apiVersion: apps/v1
kind: ReplicaSet
metadata:
  name: nginx-rs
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
          image: nginx:latest
          ports:
            - containerPort: 80
```

### Important YAML Fields

| Field | Description |
|---|---|
| `apiVersion` | API version used to create the resource. |
| `kind` | Specifies the resource type. |
| `metadata.name` | Name of the ReplicaSet. |
| `replicas` | Desired number of Pods. |
| `selector` | Identifies the Pods managed by the ReplicaSet. |
| `matchLabels` | Matches Pods with the specified labels. |
| `template` | Defines how new Pods should be created. |
| `containers` | Defines containers inside each Pod. |

**Important:** The selector must match the labels defined inside the Pod template.

### Create the ReplicaSet

```bash
kubectl apply -f rs.yaml
```
Creates the ReplicaSet using the YAML file.

```bash
kubectl get rs
```
Displays the available ReplicaSets.

```bash
kubectl get pods
```
Displays the Pods created by the ReplicaSet.

```bash
kubectl describe rs nginx-rs
```
Displays detailed information, including events and replica status.

---

## 5. ReplicaSet Selectors

A selector determines which Pods a ReplicaSet manages.

ReplicaSet supports two types of selector conditions:

1. `matchLabels`
2. `matchExpressions`

### A. matchLabels

`matchLabels` uses equality-based matching.

Example:

```yaml
selector:
  matchLabels:
    app: nginx
    environment: production
```

This matches Pods having both labels:

```yaml
labels:
  app: nginx
  environment: production
```

**Important:** All labels specified in `matchLabels` must match.

### B. matchExpressions

`matchExpressions` provides set-based matching.

It allows you to select Pods based on whether a label value belongs to a set, does not belong to a set, exists, or does not exist.

ReplicaSet supports four operators:

| Operator | Meaning |
|---|---|
| `In` | Label value must be one of the specified values. |
| `NotIn` | Label value must not be one of the specified values. |
| `Exists` | Label key must exist, regardless of its value. |
| `DoesNotExist` | Label key must not exist. |

### 1. In Operator

Matches Pods when the specified label has one of the values in the list.

```yaml
selector:
  matchExpressions:
    - key: environment
      operator: In
      values:
        - production
        - staging
```

**Matches:**

```yaml
labels:
  environment: production
```

```yaml
labels:
  environment: staging
```

**Does not match:**

```yaml
labels:
  environment: development
```

**Remember:** `In` means the label value must belong to the given set.

### 2. NotIn Operator

Matches Pods when the specified label exists and its value is not in the given list.

```yaml
selector:
  matchExpressions:
    - key: environment
      operator: NotIn
      values:
        - development
        - testing
```

**Matches:**

```yaml
labels:
  environment: production
```

**Does not match:**

```yaml
labels:
  environment: development
```

**Remember:** `NotIn` excludes the specified values. The label key must exist.

### 3. Exists Operator

Matches Pods if the specified label key exists, regardless of its value.

```yaml
selector:
  matchExpressions:
    - key: environment
      operator: Exists
```

**Matches:**

```yaml
labels:
  environment: production
```

```yaml
labels:
  environment: testing
```

**Does not match:**

```yaml
labels:
  app: nginx
```

**Remember:** `Exists` checks only whether the label key is present. It does not check its value.

### 4. DoesNotExist Operator

Matches Pods if the specified label key is absent.

```yaml
selector:
  matchExpressions:
    - key: environment
      operator: DoesNotExist
```

**Matches:**

```yaml
labels:
  app: nginx
```

**Does not match:**

```yaml
labels:
  environment: production
```

**Remember:** `DoesNotExist` checks that the specified label key is not present.

### Operator Quick Revision

| Operator | Example | Condition |
|---|---|---|
| `In` | `environment In (prod, staging)` | Value must be prod or staging. |
| `NotIn` | `environment NotIn (dev, test)` | Key must exist and value must not be dev or test. |
| `Exists` | `environment Exists` | Key must exist. |
| `DoesNotExist` | `environment DoesNotExist` | Key must be absent. |

---

## 6. Combining matchLabels and matchExpressions

You can use both `matchLabels` and `matchExpressions` inside the same selector.

All conditions must match because they are combined using logical AND.

### Example

```yaml
selector:
  matchLabels:
    app: nginx
  matchExpressions:
    - key: environment
      operator: In
      values:
        - production
        - staging
    - key: tier
      operator: Exists
```

### What does this selector mean?

A Pod must satisfy all three conditions:

1. `app` must equal `nginx`.
2. `environment` must be either `production` or `staging`.
3. `tier` label must exist.

### Matching Pod

```yaml
labels:
  app: nginx
  environment: production
  tier: frontend
```

<badge color="success">Matches</badge>

### Non-matching Pod

```yaml
labels:
  app: nginx
  environment: development
  tier: frontend
```

<badge color="danger">Does not match</badge>

The environment value is not included in the allowed set.

**Key Point:** Multiple requirements inside a selector are combined using AND, not OR.

---

## 7. Scaling ReplicaSet

You can increase or decrease the number of Pods by changing the replica count.

### Scale Up

```bash
kubectl scale rs nginx-rs --replicas=5
```
Increases the desired number of Pods to 5.

### Scale Down

```bash
kubectl scale rs nginx-rs --replicas=2
```
Decreases the desired number of Pods to 2.

### Verify Scaling

```bash
kubectl get rs
```
Checks the desired and actual replica counts.

```bash
kubectl get pods
```
Checks the Pods currently present.

---

## 8. How ReplicaSet Manages Pods

ReplicaSet uses its selector to identify the Pods it manages.

For example:

```yaml
selector:
  matchLabels:
    app: nginx
```

It manages Pods with the matching label:

```yaml
labels:
  app: nginx
```

### Pod Adoption

A ReplicaSet can adopt an existing Pod if:

- The Pod matches its selector.
- The Pod is not already controlled by another controller.
- The Pod is eligible for adoption.

This means ReplicaSet does not always need to create every Pod itself.

**Important:** Avoid creating multiple controllers with overlapping selectors because they can compete to manage the same Pods.

---

## 9. What Happens When a Pod Is Deleted?

Suppose the desired replica count is 3.

### Step 1: Initially, 3 Pods are running

| Pod | Status |
|---|---|
| nginx-1 | Running |
| nginx-2 | Running |
| nginx-3 | Running |

**Desired:** 3 | **Actual:** 3

### Step 2: One Pod is deleted

```bash
kubectl delete pod <pod-name>
```
Deletes the specified Pod.

| Pod | Status |
|---|---|
| nginx-1 | Running |
| nginx-2 | Running |
| nginx-3 | Deleted |

**Desired:** 3 | **Actual:** 2

### Step 3: ReplicaSet creates a replacement

The controller detects that only 2 matching Pods remain and creates another Pod.

| Pod | Status |
|---|---|
| nginx-1 | Running |
| nginx-2 | Running |
| New Pod | Running |

**Desired:** 3 | **Actual:** 3

### Replacement Flow

```text
       3 Pods Running
              |
              v
        1 Pod Deleted
              |
              v
       2 Pods Remaining
              |
              v
    ReplicaSet Detects Difference
              |
              v
    Creates Replacement Pod
              |
              v
       3 Pods Maintained
```

**Important:**
- The replacement Pod gets a new name.
- Kubernetes does not bring back the deleted Pod itself.
- If only a container inside a Pod crashes, the kubelet normally handles the container restart according to the Pod's restart policy. ReplicaSet maintains the Pod count.

---

## 10. Important Commands

| Command | Purpose |
|---|---|
| `kubectl get rs` | Lists ReplicaSets. |
| `kubectl describe rs nginx-rs` | Shows detailed ReplicaSet information. |
| `kubectl get pods` | Lists Pods. |
| `kubectl get pods --show-labels` | Displays Pods with their labels. |
| `kubectl get pods -l app=nginx` | Lists Pods matching a label. |
| `kubectl scale rs nginx-rs --replicas=5` | Scales ReplicaSet to 5 Pods. |
| `kubectl edit rs nginx-rs` | Edits the ReplicaSet configuration. |
| `kubectl delete rs nginx-rs` | Deletes the ReplicaSet and its dependent Pods. |

### Inspect Selector Configuration

```bash
kubectl explain rs.spec.selector
```
Explains the ReplicaSet selector fields.

```bash
kubectl get rs nginx-rs -o yaml
```
Displays the complete ReplicaSet configuration.

---

## 11. Troubleshooting

| Problem | What to Check |
|---|---|
| Pods are not created | Check ReplicaSet YAML and events. |
| Incorrect number of Pods | Verify the desired replica count. |
| Existing Pods are not managed | Check labels, selector, and ownership. |
| Selector does not match | Verify `matchLabels` and `matchExpressions`. |
| Pods are not starting | Check Pod events and container logs. |
| ReplicaSet creation fails | Verify the selector and Pod template configuration. |

### Useful Commands

```bash
kubectl describe rs nginx-rs
```
Checks ReplicaSet events and replica information.

```bash
kubectl describe pod <pod-name>
```
Checks Pod details and events.

```bash
kubectl logs <pod-name>
```
Displays container logs.

---

## 12. Quick Revision

| Concept | Remember |
|---|---|
| ReplicaSet | Maintains the desired number of Pods. |
| ReplicationController vs ReplicaSet | ReplicaSet supports set-based selectors. |
| matchLabels | Equality-based matching. |
| matchExpressions | Set-based matching. |
| In | Value must belong to the given set. |
| NotIn | Existing key's value must not belong to the given set. |
| Exists | Label key must exist. |
| DoesNotExist | Label key must not exist. |
| Multiple conditions | All conditions must match (AND). |
| Pod adoption | Can adopt matching, unowned Pods. |
| Deployment | Manages ReplicaSets and provides rolling updates and rollback. |

---

## 📚 Official Documentation

- [Kubernetes – ReplicaSet](https://kubernetes.io/docs/concepts/workloads/controllers/replicaset/)
- [Kubernetes – Labels and Selectors](https://kubernetes.io/docs/concepts/overview/working-with-objects/labels/)
- [Kubernetes – Deployments](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/)
