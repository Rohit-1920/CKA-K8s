# ☸️ Kubernetes Node Affinity, Pod Affinity & Pod Anti-Affinity

> **Affinity and Anti-Affinity** control Pod placement by defining where Pods should or should not be scheduled.

---

## 1. What is Affinity?

Affinity provides more flexible scheduling rules than `nodeSelector`.

Kubernetes supports three main types:

| Type | Purpose |
|---|---|
| Node Affinity | Schedule Pods on Nodes with specific labels. |
| Pod Affinity | Schedule Pods close to other matching Pods. |
| Pod Anti-Affinity | Schedule Pods away from other matching Pods. |

### Basic Difference

- **Node Affinity:** Selects Nodes based on their labels.
- **Pod Affinity:** Places Pods together based on other Pods' labels.
- **Pod Anti-Affinity:** Spreads Pods apart based on other Pods' labels.

---

## 2. Node Affinity

Node Affinity allows you to schedule Pods on Nodes based on their labels.

It is more expressive than `nodeSelector` because it supports operators and both mandatory and preferred scheduling rules.

### Types of Node Affinity

| Type | Behaviour |
|---|---|
| `requiredDuringSchedulingIgnoredDuringExecution` | Mandatory rule. Pod is scheduled only if the condition is satisfied. |
| `preferredDuringSchedulingIgnoredDuringExecution` | Preferred rule. Scheduler tries to satisfy it but can schedule elsewhere. |

### Required Node Affinity

The Pod must be scheduled on a Node that matches the specified rule.

**Example:**

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: nginx-required
spec:
  affinity:
    nodeAffinity:
      requiredDuringSchedulingIgnoredDuringExecution:
        nodeSelectorTerms:
          - matchExpressions:
              - key: disktype
                operator: In
                values:
                  - ssd
  containers:
    - name: nginx
      image: nginx
```

**Explanation:**

- `nodeAffinity`: Defines Node Affinity rules.
- `requiredDuringSchedulingIgnoredDuringExecution`: Makes the rule mandatory during scheduling.
- `nodeSelectorTerms`: Contains the Node selection conditions.
- `matchExpressions`: Defines label matching requirements.
- `In`: Matches Nodes whose `disktype` label has the value `ssd`.

**Result:** The Pod can only be scheduled on a Node with `disktype=ssd`.

If no matching Node is available, the Pod remains Pending.

### Preferred Node Affinity

The Pod prefers a matching Node, but the scheduler can choose another Node if necessary.

**Example:**

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: nginx-preferred
spec:
  affinity:
    nodeAffinity:
      preferredDuringSchedulingIgnoredDuringExecution:
        - weight: 80
          preference:
            matchExpressions:
              - key: disktype
                operator: In
                values:
                  - ssd
  containers:
    - name: nginx
      image: nginx
```

**Explanation:**

- `preferredDuringSchedulingIgnoredDuringExecution`: Defines a soft scheduling preference.
- `weight`: Assigns a preference weight from 1 to 100.
- `preference`: Contains the preferred matching conditions.
- The scheduler considers this preference when scoring Nodes.

**Result:** Kubernetes prefers Nodes with `disktype=ssd`, but can schedule the Pod on another suitable Node.

### Important Node Affinity Operators

| Operator | Meaning |
|---|---|
| `In` | Label value must match one of the specified values. |
| `NotIn` | Label value must not match the specified values. |
| `Exists` | Label key must exist. |
| `DoesNotExist` | Label key must not exist. |
| `Gt` | Numeric label value must be greater than the specified value. |
| `Lt` | Numeric label value must be less than the specified value. |

**Remember:**
- `In` and `NotIn` require values.
- `Exists` and `DoesNotExist` do not use values.
- `Gt` and `Lt` compare integer label values.
- Multiple expressions within one `matchExpressions` list are combined using AND.
- Multiple `nodeSelectorTerms` are combined using OR.

### Important Scheduling Behaviour

`IgnoredDuringExecution` means that if a Node's labels change after the Pod is scheduled, Kubernetes does not automatically evict the running Pod because the affinity rule is no longer satisfied.

---

## 3. Pod Affinity

Pod Affinity allows a Pod to be scheduled in the same topology domain as other matching Pods.

For example, you may want an application Pod to run in the same availability zone as its cache Pod.

### Example: Required Pod Affinity

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: app
  labels:
    app: frontend
spec:
  affinity:
    podAffinity:
      requiredDuringSchedulingIgnoredDuringExecution:
        - labelSelector:
            matchExpressions:
              - key: app
                operator: In
                values:
                  - cache
          topologyKey: kubernetes.io/hostname
  containers:
    - name: app
      image: nginx
```

**Explanation:**

| Field | Meaning |
|---|---|
| `podAffinity` | Defines Pod Affinity rules. |
| `requiredDuringSchedulingIgnoredDuringExecution` | Makes the placement rule mandatory. |
| `labelSelector` | Identifies the Pods to associate with. |
| `matchExpressions` | Defines matching label conditions. |
| `topologyKey` | Defines the topology domain used for placement. |

**Result:** The `app` Pod must be scheduled on a Node that has a matching `app=cache` Pod.

Here, `kubernetes.io/hostname` means the matching Pod must be on the same Node.

### Preferred Pod Affinity

Use this when you want Pods to be placed together if possible, but do not want to make it mandatory.

```yaml
affinity:
  podAffinity:
    preferredDuringSchedulingIgnoredDuringExecution:
      - weight: 80
        podAffinityTerm:
          labelSelector:
            matchLabels:
              app: cache
          topologyKey: topology.kubernetes.io/zone
```

**Result:** Kubernetes prefers scheduling the Pod in the same availability zone as matching cache Pods.

---

## 4. Pod Anti-Affinity

Pod Anti-Affinity does the opposite of Pod Affinity.

It allows you to avoid placing matching Pods in the same topology domain.

For example, you may want application replicas to run on different Nodes for better availability.

### Required Pod Anti-Affinity

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: app-1
  labels:
    app: frontend
spec:
  affinity:
    podAntiAffinity:
      requiredDuringSchedulingIgnoredDuringExecution:
        - labelSelector:
            matchLabels:
              app: frontend
          topologyKey: kubernetes.io/hostname
  containers:
    - name: app
      image: nginx
```

**Explanation:**

- `podAntiAffinity`: Defines Pod Anti-Affinity rules.
- `requiredDuringSchedulingIgnoredDuringExecution`: Makes the separation mandatory.
- `labelSelector`: Identifies the Pods to avoid.
- `topologyKey`: Defines the domain in which matching Pods must be avoided.

**Result:** This Pod cannot be scheduled on a Node that already has a matching `app=frontend` Pod.

### Preferred Pod Anti-Affinity

Use this when you prefer matching Pods to run separately, but allow them to share a topology domain if necessary.

```yaml
affinity:
  podAntiAffinity:
    preferredDuringSchedulingIgnoredDuringExecution:
      - weight: 100
        podAffinityTerm:
          labelSelector:
            matchLabels:
              app: frontend
          topologyKey: kubernetes.io/hostname
```

**Result:** Kubernetes tries to place matching frontend Pods on different Nodes, but this is not mandatory.

---

## 5. Understanding topologyKey

`topologyKey` defines the topology domain used by Pod Affinity and Anti-Affinity.

It refers to a label key on Nodes.

| topologyKey | Meaning |
|---|---|
| `kubernetes.io/hostname` | Same or different Node. |
| `topology.kubernetes.io/zone` | Same or different availability zone. |
| `topology.kubernetes.io/region` | Same or different region. |

### Example

Suppose three Nodes have these labels:

| Node | Zone |
|---|---|
| worker-1 | zone-a |
| worker-2 | zone-a |
| worker-3 | zone-b |

- With `kubernetes.io/hostname`, placement is evaluated per Node.
- With `topology.kubernetes.io/zone`, placement is evaluated per availability zone.

**Remember:** `topologyKey` is used in Pod Affinity and Pod Anti-Affinity, not Node Affinity.

---

## 6. Important Commands

### Add Labels to Nodes

```bash
kubectl label nodes worker-1 disktype=ssd
```

Adds the label `disktype=ssd` to a Node.

```bash
kubectl label nodes worker-1 disktype=ssd --overwrite
```

Adds or updates the label if it already exists.

### View Node Labels

```bash
kubectl get nodes --show-labels
```

Displays all Node labels.

```bash
kubectl describe node worker-1
```

Displays detailed Node information and labels.

### Remove a Node Label

```bash
kubectl label nodes worker-1 disktype-
```

Removes the `disktype` label.

### Check Pod Placement

```bash
kubectl get pods -o wide
```

Displays the Nodes on which Pods are running.

### Inspect Scheduling Events

```bash
kubectl describe pod app
```

Displays Pod details and scheduling events.

---

## 7. Node Affinity vs Pod Affinity vs Pod Anti-Affinity

| Feature | Node Affinity | Pod Affinity | Pod Anti-Affinity |
|---|---|---|---|
| Based on | Node labels | Pod labels | Pod labels |
| Purpose | Select Nodes | Place Pods together | Separate Pods |
| Uses `topologyKey` | No | Yes | Yes |
| Required rules | Supported | Supported | Supported |
| Preferred rules | Supported | Supported | Supported |

### Required vs Preferred

| Required | Preferred |
|---|---|
| Hard scheduling rule | Soft scheduling preference |
| Must be satisfied | Scheduler tries to satisfy it |
| Pod can remain Pending if no suitable placement exists | Pod can be scheduled elsewhere |

---

## 8. Troubleshooting

### Pod remains Pending

**Possible reason:** Required affinity or anti-affinity conditions cannot be satisfied.

```bash
kubectl describe pod app
```

Check the Events section for scheduling failures.

### Node Affinity is not matching

**Possible reason:** Node does not have the required label or its value does not match.

```bash
kubectl get nodes --show-labels
```

Verify the Node labels.

### Pod Affinity is not matching

**Possible reason:** No matching Pod exists in the required topology domain.

```bash
kubectl get pods -A --show-labels -o wide
```

Check Pod labels, namespaces and Node placement.

### Pod Anti-Affinity prevents scheduling

**Possible reason:** All available Nodes already contain matching Pods in the required topology domain.

Check existing Pod placement and the configured `topologyKey`.

---

## 9. Quick Revision

| Concept | Remember |
|---|---|
| Node Affinity | Selects Nodes using Node labels. |
| Pod Affinity | Places matching Pods together. |
| Pod Anti-Affinity | Keeps matching Pods apart. |
| `requiredDuringSchedulingIgnoredDuringExecution` | Mandatory scheduling rule. |
| `preferredDuringSchedulingIgnoredDuringExecution` | Preferred scheduling rule. |
| `In` | Matches specified values. |
| `NotIn` | Excludes specified values. |
| `Exists` | Checks whether a label key exists. |
| `DoesNotExist` | Checks whether a label key is absent. |
| `Gt` / `Lt` | Numeric comparisons. |
| `topologyKey` | Defines the topology domain for Pod Affinity and Anti-Affinity. |
| `IgnoredDuringExecution` | Does not evict an already-scheduled Pod when the rule stops matching. |

---

## 📚 Official Documentation

- [Kubernetes – Assigning Pods to Nodes](https://kubernetes.io/docs/concepts/scheduling-eviction/assign-pod-node/)
- [Kubernetes – Pod Affinity and Anti-Affinity](https://kubernetes.io/docs/concepts/scheduling-eviction/assign-pod-node/#affinity-and-anti-affinity)
