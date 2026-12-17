# ☸️ Kubernetes Manual Scheduling & Node Selector

> Kubernetes provides different ways to control which node runs a Pod. Manual Scheduling allows direct node assignment, while Node Selector uses node labels to select suitable nodes.

---

## 1. Manual Scheduling Using nodeName

Normally, the Kubernetes Scheduler (`kube-scheduler`) selects a suitable node for a newly created Pod.

Using `nodeName`, you can directly specify which node should run your Pod.

### Pod YAML

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: nginx
spec:
  nodeName: worker-1
  containers:
    - name: nginx
      image: nginx
```

### Apply the configuration

```bash
kubectl apply -f pod.yaml
```
Creates the Pod and assigns it directly to `worker-1`.

```bash
kubectl get pods -o wide
```
Verifies the node on which the Pod is assigned.

### Important points

- `nodeName` directly assigns the Pod to the specified node.
- The default scheduler is bypassed for this Pod.
- Normal scheduler filtering and placement are not performed.
- If the specified node does not exist, the Pod cannot run.
- Resource availability is not checked by the scheduler before this direct assignment.

---

## 2. Node Labels

Node Selector uses labels to identify which nodes are suitable for a Pod.

Before using Node Selector, you need to understand node labels.

### View node labels

```bash
kubectl get nodes --show-labels
```
Displays all labels assigned to cluster nodes.

### Add a label to a node

```bash
kubectl label nodes worker-1 disktype=ssd
```
Adds the label `disktype=ssd` to `worker-1`.

### Verify the label

```bash
kubectl get nodes --show-labels
```
Confirms that the label has been added.

### Remove a label

```bash
kubectl label nodes worker-1 disktype-
```
Removes the `disktype` label from the node.

---

## 3. Node Selector

**Node Selector** is the simplest way to schedule a Pod on a node based on its labels.

It tells Kubernetes to schedule the Pod only on nodes that match the specified key-value pairs.

### Example

Suppose your cluster has three nodes:

| Node | Label |
|---|---|
| worker-1 | `disktype=ssd` |
| worker-2 | `disktype=hdd` |
| worker-3 | `disktype=ssd` |

You want your Pod to run only on nodes with SSD storage.

### Pod YAML

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: nginx
spec:
  nodeSelector:
    disktype: ssd
  containers:
    - name: nginx
      image: nginx
```

### Apply and verify

```bash
kubectl apply -f pod.yaml
```
Creates the Pod with the Node Selector rule.

```bash
kubectl get pods -o wide
```
Checks which node the Pod is running on.

The Pod can be scheduled on `worker-1` or `worker-3` because both have the matching label.

### Important points

- Uses key-value labels to select nodes.
- All specified labels must match.
- If no node matches, the Pod remains Pending.
- It is simpler but less flexible than Node Affinity.

---

## 4. nodeName vs nodeSelector

| nodeName | nodeSelector |
|---|---|
| Directly specifies a node name | Selects nodes using labels |
| Bypasses the scheduler | Uses the scheduler |
| No label matching required | Requires matching labels |
| Assigns to one specified node | Can match multiple nodes |
| Used for direct assignment | Used for label-based scheduling |

**Remember:** `nodeName` directly assigns a Pod to a node, whereas `nodeSelector` allows the scheduler to choose a node based on matching labels.

---

## 5. Important Commands

| Command | Purpose |
|---|---|
| `kubectl get nodes` | Lists all nodes |
| `kubectl get nodes --show-labels` | Displays node labels |
| `kubectl label nodes <node> key=value` | Adds a node label |
| `kubectl label nodes <node> key-` | Removes a node label |
| `kubectl get pods -o wide` | Shows Pod-to-node assignment |
| `kubectl describe pod <name>` | Shows Pod details and scheduling events |
| `kubectl get pod <name> -o yaml` | Displays the Pod specification |

---

## 6. Troubleshooting

| Problem | Possible reason |
|---|---|
| Pod remains Pending | No node matches the Node Selector |
| Pod is assigned to the wrong node | Incorrect or unexpected node labels |
| Pod cannot run with `nodeName` | Specified node does not exist or is unavailable |
| Pod remains Pending due to resources | Insufficient node resources or other scheduling constraints |

### Useful commands

```bash
kubectl describe pod <pod-name>
```
Checks scheduling events and reasons why the Pod cannot be scheduled.

```bash
kubectl get nodes --show-labels
```
Verifies node labels and their values.

```bash
kubectl get pods -o wide
```
Checks which node a Pod is assigned to.

---

## 7. Quick Revision

| Concept | Remember |
|---|---|
| kube-scheduler | Selects a suitable node |
| `nodeName` | Directly assigns a Pod to a node |
| Node Labels | Key-value pairs assigned to nodes |
| `nodeSelector` | Schedules Pods using matching node labels |
| No matching node | Pod remains Pending |
| `nodeName` | Bypasses normal scheduler placement |
| `nodeSelector` | Uses the scheduler |

---

## 📚 Official Documentation

- [Kubernetes – Assigning Pods to Nodes](https://kubernetes.io/docs/concepts/scheduling-eviction/assign-pod-node/)

---

**Remember:** Use `nodeName` for direct node assignment and `nodeSelector` for label-based node selection.
