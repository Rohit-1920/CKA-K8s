# ☸️ Kubernetes DaemonSet

> A **DaemonSet** ensures that a copy of a Pod runs on every eligible node in a Kubernetes cluster.

DaemonSets are commonly used for node-level services such as log collection, monitoring agents, and networking components.

---

## 1. What is a DaemonSet?

A DaemonSet automatically maintains one Pod on each eligible node.

- When a new eligible node joins, a Pod is created on that node.
- When a node is removed, its DaemonSet Pod is no longer needed.
- If a DaemonSet Pod is deleted, Kubernetes creates a replacement.
- The number of Pods depends on the number of eligible nodes.

**Common use cases:**

| Use case | Example |
|---|---|
| Log collection | Fluentd, Fluent Bit |
| Monitoring | Prometheus Node Exporter |
| Networking | CNI components |
| Storage | Node-level storage agents |

---

## 2. Deployment vs DaemonSet

| Deployment | DaemonSet |
|---|---|
| Maintains a specified number of replicas | Maintains one Pod per eligible node |
| Pods can run on eligible nodes | Ensures node-level Pod coverage |
| Used for application workloads | Used for node-level services |
| Supports replica scaling | Pod count follows eligible nodes |

**Key Point:** Use a Deployment for application replicas and a DaemonSet for services that need to run on individual nodes.

---

## 3. How DaemonSet Works

Suppose a cluster has one control-plane node and two worker nodes.

A DaemonSet creates one Pod on each eligible node.

```text
                 DaemonSet
                     |
          -----------------------
          |          |          |
       Node 1      Node 2     Node 3
          |          |          |
        Pod 1      Pod 2      Pod 3
```

If another eligible node joins the cluster, the DaemonSet automatically creates another Pod.

**Important:** A DaemonSet does not use `replicas`. It manages Pods according to eligible nodes.

---

## 4. Creating a Fluentd DaemonSet

**Fluentd** is a log collection tool commonly deployed using a DaemonSet.

It runs one Fluentd Pod on every eligible node, collects container logs from that node, and forwards them to a centralized logging system.

### Fluentd DaemonSet YAML

Create a file named `fluentd-daemonset.yaml`.

```yaml
apiVersion: apps/v1
kind: DaemonSet
metadata:
  name: fluentd
  namespace: kube-system
spec:
  selector:
    matchLabels:
      app: fluentd
  template:
    metadata:
      labels:
        app: fluentd
    spec:
      containers:
        - name: fluentd
          image: fluent/fluentd:v1.16-1
          volumeMounts:
            - name: varlog
              mountPath: /var/log
              readOnly: true
      volumes:
        - name: varlog
          hostPath:
            path: /var/log
```

### Important fields

| Field | Purpose |
|---|---|
| `kind: DaemonSet` | Runs Fluentd on eligible nodes |
| `selector` | Identifies Pods managed by the DaemonSet |
| `template` | Defines the Pod specification |
| `hostPath` | Exposes the node's log directory |
| `volumeMounts` | Makes node logs accessible inside Fluentd |
| `readOnly: true` | Prevents modification of mounted logs |

**How it works:**

1. Each eligible node gets a Fluentd Pod.
2. Fluentd reads container logs from the node.
3. It collects logs from applications running on that node.
4. Fluentd forwards logs to a centralized logging backend such as Elasticsearch.

**Note:** This is a simplified DaemonSet example. Actual log collection and forwarding require a suitable Fluentd configuration, plugins, and a configured logging destination. The container image must support the required configuration.

### Apply the configuration

```bash
kubectl apply -f fluentd-daemonset.yaml
```
Creates the Fluentd DaemonSet.

```bash
kubectl get daemonsets -n kube-system
```
Lists DaemonSets and their desired and available Pod counts.

```bash
kubectl get pods -n kube-system -o wide
```
Displays Fluentd Pods and the nodes on which they are running.

```bash
kubectl describe daemonset fluentd -n kube-system
```
Shows detailed DaemonSet information and events.

```bash
kubectl logs -n kube-system <fluentd-pod-name>
```
Checks Fluentd container logs.

---

## 5. What Happens When Nodes Join or Leave?

| Event | DaemonSet behavior |
|---|---|
| New eligible node joins | Creates a Pod on the node |
| Node is removed | Its DaemonSet Pod is no longer required |
| DaemonSet Pod is deleted | Creates a replacement Pod |
| Node becomes ineligible | The Pod may be removed from that node |
| Node becomes eligible | A Pod can be created on that node |

**Key Point:** DaemonSet continuously works to maintain the desired node-level Pod distribution.

---

## 6. DaemonSet Update Strategies

DaemonSets support two update strategies.

### RollingUpdate

This is the default strategy.

Kubernetes gradually replaces existing Pods with new Pods when the DaemonSet template changes.

```yaml
spec:
  updateStrategy:
    type: RollingUpdate
    rollingUpdate:
      maxUnavailable: 1
```

`maxUnavailable: 1` means that at most one DaemonSet Pod can be unavailable due to the rolling update at a time.

### OnDelete

Existing Pods are not automatically replaced when the DaemonSet template changes.

You must manually delete the existing Pods. Kubernetes then creates replacement Pods using the updated template.

```yaml
spec:
  updateStrategy:
    type: OnDelete
```

### Difference

| RollingUpdate | OnDelete |
|---|---|
| Automatically updates existing Pods | Requires manual Pod deletion |
| Gradually replaces Pods | Replaces Pods when they are deleted |
| Default strategy | Manual update control |

---

## 7. Important Commands

| Command | Purpose |
|---|---|
| `kubectl get ds` | Lists DaemonSets |
| `kubectl get ds -A` | Lists DaemonSets across all namespaces |
| `kubectl describe ds <name>` | Shows DaemonSet details |
| `kubectl get pods -o wide` | Shows Pods and their nodes |
| `kubectl edit ds <name>` | Edits a DaemonSet |
| `kubectl delete ds <name>` | Deletes a DaemonSet |
| `kubectl rollout status ds/<name>` | Checks rollout status |
| `kubectl rollout history ds/<name>` | Shows rollout history |
| `kubectl rollout undo ds/<name>` | Rolls back to a previous revision, if available |

**Scaling note:** DaemonSets do not support manual replica scaling like Deployments. The number of Pods is determined by the number of eligible nodes.

---

## 8. Troubleshooting

| Problem | Possible reason |
|---|---|
| Pod not created on a node | Node is not eligible for the DaemonSet |
| Pod remains Pending | Resource constraints or scheduling restrictions |
| DaemonSet Pod keeps restarting | Container configuration or application error |
| Expected number of Pods is missing | Some nodes may not be eligible |

### Useful commands

```bash
kubectl describe ds <daemonset-name>
```
Checks DaemonSet events and scheduling details.

```bash
kubectl get pods -o wide
```
Checks which nodes have DaemonSet Pods.

```bash
kubectl describe pod <pod-name>
```
Checks Pod events and scheduling errors.

```bash
kubectl logs <pod-name>
```
Checks container logs for application errors.

---

## 9. Quick Revision

| Concept | Remember |
|---|---|
| DaemonSet | One Pod per eligible node |
| Replicas | Not specified manually |
| New node | DaemonSet creates a Pod |
| Pod deletion | Replacement Pod is created |
| Update strategy | RollingUpdate or OnDelete |
| Scaling | Automatically follows eligible nodes |
| Common use | Logging, monitoring, networking agents |

---

## 📚 Official Documentation

- [Kubernetes - DaemonSets](https://kubernetes.io/docs/concepts/workloads/controllers/daemonset/)

---

**Remember:** A Deployment manages application replicas, whereas a DaemonSet ensures that a Pod runs on every eligible node.
