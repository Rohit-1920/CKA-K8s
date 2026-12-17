# ☸️ Kubernetes Taints and Tolerations

> **Taints and Tolerations** control which Pods can be scheduled on which Nodes.

---

## 1. What are Taints and Tolerations?

- **Taint:** Applied to a Node to repel Pods that do not tolerate it.
- **Toleration:** Added to a Pod to allow it to be scheduled on a Node with a matching taint.

**Remember:** A toleration allows a Pod to be scheduled on a tainted Node. It does not guarantee that the Pod will be scheduled there.

### How They Work

```text
          Node
     Taint: dedicated=cka:NoSchedule
              |
              |
       Kubernetes Scheduler
              |
       +------+------+
       |             |
   Pod A          Pod B
 No toleration   Matching toleration
       |             |
    Rejected       Allowed
```

---

## 2. Taint Effects

Kubernetes supports three taint effects.

| Effect | Behaviour |
|---|---|
| `NoSchedule` | New Pods without a matching toleration will not be scheduled on the Node. |
| `PreferNoSchedule` | Kubernetes tries to avoid scheduling Pods without a matching toleration on the Node, but it is not guaranteed. |
| `NoExecute` | New Pods without a matching toleration are not scheduled, and existing non-tolerating Pods are evicted. |

### Important Difference

- `NoSchedule` does not evict already-running Pods.
- `PreferNoSchedule` is a soft scheduling preference.
- `NoExecute` can evict existing Pods.

---

## 3. Applying Taints to Nodes

### Taint Syntax

```bash
kubectl taint nodes <node-name> key=value:effect
```

### Example: Apply a NoSchedule Taint

```bash
kubectl taint nodes worker-1 dedicated=cka:NoSchedule
```

Applies the `dedicated=cka:NoSchedule` taint to `worker-1`.

### Other Effects

```bash
kubectl taint nodes worker-1 dedicated=cka:PreferNoSchedule
```

Applies a soft scheduling preference.

```bash
kubectl taint nodes worker-1 maintenance=true:NoExecute
```

Prevents new non-tolerating Pods from scheduling and evicts existing non-tolerating Pods.

### View Node Taints

```bash
kubectl describe node worker-1
```

Displays node details, including its taints.

```bash
kubectl get nodes -o custom-columns=NAME:.metadata.name,TAINTS:.spec.taints
```

Displays taints for all Nodes.

---

## 4. Adding Tolerations to Pods

A Pod needs a matching toleration to be eligible for scheduling on a Node with a corresponding taint.

### Example: Tolerating NoSchedule

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: nginx
spec:
  tolerations:
    - key: "dedicated"
      operator: "Equal"
      value: "cka"
      effect: "NoSchedule"
  containers:
    - name: nginx
      image: nginx
```

**Explanation:**

| Field | Meaning |
|---|---|
| `key` | Taint key to tolerate. |
| `operator` | How the key and value are matched. |
| `value` | Expected taint value when using `Equal`. |
| `effect` | Taint effect to tolerate. |

This Pod tolerates the taint:

```text
dedicated=cka:NoSchedule
```

### Apply and Verify

```bash
kubectl apply -f pod.yaml
```

Creates the Pod using the YAML file.

```bash
kubectl get pods -o wide
```

Displays the Pod and the Node where it is scheduled.

---

## 5. Toleration Operators

Two important operators are used in tolerations.

| Operator | Behaviour |
|---|---|
| `Equal` | Taint key and value must match the toleration. |
| `Exists` | Taint key must exist; value is not checked. |

### Equal Operator

```yaml
tolerations:
  - key: "dedicated"
    operator: "Equal"
    value: "cka"
    effect: "NoSchedule"
```

Matches `dedicated=cka:NoSchedule`.

### Exists Operator

```yaml
tolerations:
  - key: "dedicated"
    operator: "Exists"
    effect: "NoSchedule"
```

Tolerates a `NoSchedule` taint with the key `dedicated`, regardless of its value.

### Important Points

- `Equal` is the default operator if `operator` is omitted.
- With `Exists`, the `value` field must be empty.
- If `effect` is omitted, the toleration can match taints with that key and any effect.
- An empty key with `Exists` can match all taint keys, so use it carefully.

---

## 6. NoExecute and Toleration Seconds

`NoExecute` is different because it can evict Pods that are already running on a Node.

You can use `tolerationSeconds` to specify how long a Pod can remain on the Node after the taint is applied.

### Example

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: nginx
spec:
  tolerations:
    - key: "maintenance"
      operator: "Equal"
      value: "true"
      effect: "NoExecute"
      tolerationSeconds: 60
  containers:
    - name: nginx
      image: nginx
```

**Behaviour:**

- The Pod tolerates the matching `NoExecute` taint.
- If the taint is applied while the Pod is running, it can remain for 60 seconds.
- After 60 seconds, it is evicted if the taint remains.
- If `tolerationSeconds` is omitted, the Pod can tolerate the taint indefinitely.

---

## 7. Removing Taints

### Remove a Specific Taint

```bash
kubectl taint nodes worker-1 dedicated=cka:NoSchedule-
```

Removes the specified taint from the Node.

### Verify Removal

```bash
kubectl describe node worker-1
```

Check the `Taints` section to confirm removal.

---

## 8. Important Commands

| Command | Purpose |
|---|---|
| `kubectl describe node worker-1` | View Node taints. |
| `kubectl get nodes -o wide` | List Nodes. |
| `kubectl get pods -o wide` | Check Pod placement. |
| `kubectl describe pod nginx` | Inspect Pod scheduling events. |
| `kubectl taint nodes worker-1 dedicated=cka:NoSchedule` | Add a taint. |
| `kubectl taint nodes worker-1 dedicated=cka:NoSchedule-` | Remove a taint. |
| `kubectl apply -f pod.yaml` | Create or update a Pod. |
| `kubectl get events --sort-by=.metadata.creationTimestamp` | Inspect recent cluster events. |

---

## 9. Troubleshooting

### Pod remains Pending

**Possible reason:** The Node has a taint that the Pod does not tolerate.

```bash
kubectl describe pod nginx
```

Check the Events section for scheduling messages.

### Pod is evicted

**Possible reason:** The Node has a `NoExecute` taint that the Pod does not tolerate, or its `tolerationSeconds` has expired.

```bash
kubectl describe node worker-1
```

Check the Node's taints.

### Pod is not scheduled on the expected Node

**Remember:** A toleration does not attract a Pod to a Node. It only removes the taint as a scheduling restriction. Other scheduling requirements still apply.

---

## 10. Quick Revision

| Concept | Remember |
|---|---|
| Taint | Applied to a Node to repel Pods. |
| Toleration | Added to a Pod to tolerate a matching taint. |
| `NoSchedule` | Blocks new non-tolerating Pods. |
| `PreferNoSchedule` | Softly avoids non-tolerating Pods. |
| `NoExecute` | Blocks new Pods and evicts existing non-tolerating Pods. |
| `Equal` | Matches key and value. |
| `Exists` | Matches key regardless of value. |
| `tolerationSeconds` | Controls how long a Pod tolerates a `NoExecute` taint. |
| Toleration | Does not guarantee scheduling on a Node. |

---

## 📚 Official Documentation

- [Kubernetes – Taints and Tolerations](https://kubernetes.io/docs/concepts/scheduling-eviction/taint-and-toleration/)
- [Kubernetes – Assigning Pods to Nodes](https://kubernetes.io/docs/concepts/scheduling-eviction/assign-pod-node/)
