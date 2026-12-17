# ☸️ Kubernetes StatefulSet

> A StatefulSet manages stateful applications by providing stable Pod identities, persistent storage, and ordered deployment and scaling.

---

## 1. What is a StatefulSet?

A **StatefulSet** is a Kubernetes workload controller used to manage applications that require a stable identity and persistent storage.

Unlike ordinary stateless workloads, stateful applications need to maintain their identity and data even when Pods are recreated.

### Why do we need StatefulSets?

Consider a database application with 3 replicas.

Each instance may need:
- A stable hostname.
- Its own persistent storage.
- A predictable identity.
- Ordered startup and termination.

A StatefulSet provides these capabilities.

### Common Use Cases

- Databases such as MySQL and PostgreSQL.
- Distributed databases such as Cassandra.
- Messaging systems such as Kafka.
- Distributed storage systems.
- Applications requiring stable network identities.

**Key Point:** StatefulSets are designed for applications where Pod identity and persistent data matter.

---

## 2. Deployment vs StatefulSet

Both Deployment and StatefulSet manage multiple Pod replicas, but they handle Pod identity and storage differently.

| Feature | Deployment | StatefulSet |
|---|---|---|
| Pod identity | Interchangeable | Stable and unique |
| Pod names | Generated names | Predictable ordinal names |
| Pod startup | No guaranteed ordering | Ordered by default |
| Storage | Usually shared or independently configured | Can provide dedicated PVCs per Pod |
| Network identity | Not guaranteed to remain stable | Stable network identity |
| Common use | Stateless applications | Stateful applications |

### Example

**Deployment Pods:**

```text
nginx-7d9f8c6b5-x2abc
nginx-7d9f8c6b5-y3def
nginx-7d9f8c6b5-z4ghi
```

**StatefulSet Pods:**

```text
mysql-0
mysql-1
mysql-2
```

StatefulSet Pods receive predictable names using ordinal numbers.

**Remember:** Use Deployments for interchangeable application replicas and StatefulSets when stable identity and storage are required.

---

## 3. How StatefulSet Works

A StatefulSet creates Pods with unique, predictable identities.

For a StatefulSet named `mysql` with 3 replicas:

```text
             StatefulSet
             Replicas: 3
                  |
        +---------+---------+
        |         |         |
      mysql-0   mysql-1   mysql-2
        |         |         |
      PVC-0     PVC-1     PVC-2
        |         |         |
      Volume    Volume    Volume
```

Each Pod gets:
- A stable ordinal identity.
- A stable network identity.
- Its own persistent storage when configured with `volumeClaimTemplates`.

### StatefulSet Pod Naming

| Replica | Pod Name |
|---|---|
| First | `mysql-0` |
| Second | `mysql-1` |
| Third | `mysql-2` |

If `mysql-1` is deleted, StatefulSet recreates it with the same name and identity.

**Important:** The recreated Pod is a new Pod object, but it receives the same ordinal identity and can reconnect to its previously associated persistent storage.

---

## 4. Headless Service

A StatefulSet commonly uses a **Headless Service** to provide stable network identities to its Pods.

Unlike a normal Service, a Headless Service does not provide a single ClusterIP for load balancing.

It allows DNS records to resolve directly to individual Pods.

### Headless Service YAML

Create a file named `service.yaml`.

```yaml
apiVersion: v1
kind: Service
metadata:
  name: mysql
spec:
  clusterIP: None
  selector:
    app: mysql
  ports:
    - port: 3306
      name: mysql
```

### Important Fields

| Field | Description |
|---|---|
| `kind: Service` | Creates a Kubernetes Service. |
| `clusterIP: None` | Makes the Service headless. |
| `selector` | Identifies the Pods belonging to the Service. |
| `port` | Port exposed by the Service. |
| `name` | Names the Service port. |

### DNS Identity

Assuming the Service is named `mysql` and the namespace is `default`:

```text
mysql-0.mysql.default.svc.cluster.local
mysql-1.mysql.default.svc.cluster.local
mysql-2.mysql.default.svc.cluster.local
```

Each Pod gets a stable DNS identity based on:

```text
<pod-name>.<service-name>.<namespace>.svc.cluster.local
```

**Key Point:** The Headless Service provides stable DNS identities, while the StatefulSet manages the Pods.

---

## 5. Create a StatefulSet

Create a file named `statefulset.yaml`.

### statefulset.yaml

```yaml
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: mysql
spec:
  serviceName: mysql
  replicas: 3
  selector:
    matchLabels:
      app: mysql
  template:
    metadata:
      labels:
        app: mysql
    spec:
      containers:
        - name: mysql
          image: mysql:8.0
          ports:
            - containerPort: 3306
              name: mysql
          env:
            - name: MYSQL_ROOT_PASSWORD
              value: "example-password"
          volumeMounts:
            - name: mysql-data
              mountPath: /var/lib/mysql
  volumeClaimTemplates:
    - metadata:
        name: mysql-data
      spec:
        accessModes:
          - ReadWriteOnce
        resources:
          requests:
            storage: 1Gi
```

**Note:** This is a learning example. Do not use a hardcoded database password in production. Use an appropriate secret-management approach.

### Important YAML Fields

| Field | Description |
|---|---|
| `kind: StatefulSet` | Defines the workload type. |
| `serviceName` | Associates the StatefulSet with its governing Service. |
| `replicas` | Desired number of Pods. |
| `selector` | Identifies the Pods managed by the StatefulSet. |
| `template` | Defines the Pod configuration. |
| `volumeMounts` | Mounts persistent storage inside the container. |
| `volumeClaimTemplates` | Automatically creates a separate PVC for each Pod. |
| `accessModes` | Defines how the volume can be accessed. |
| `storage` | Requested storage capacity. |

**Important:** The `serviceName` should refer to the Headless Service created for the StatefulSet.

### Create the Resources

```bash
kubectl apply -f service.yaml
```
Creates the Headless Service.

```bash
kubectl apply -f statefulset.yaml
```
Creates the StatefulSet.

```bash
kubectl get statefulsets
```
Displays the available StatefulSets.

```bash
kubectl get pods
```
Displays the StatefulSet Pods.

```bash
kubectl get pvc
```
Displays the PersistentVolumeClaims created for each Pod.

---

## 6. volumeClaimTemplates

`volumeClaimTemplates` is one of the most important features of StatefulSets.

It automatically creates a separate PersistentVolumeClaim (PVC) for each Pod.

### Example

For 3 replicas, Kubernetes creates:

| Pod | PVC |
|---|---|
| `mysql-0` | `mysql-data-mysql-0` |
| `mysql-1` | `mysql-data-mysql-1` |
| `mysql-2` | `mysql-data-mysql-2` |

The actual PVC names follow this format:

```text
<volumeClaimTemplate-name>-<statefulset-name>-<ordinal>
```

### Storage Architecture

```text
              StatefulSet
                   |
        +----------+----------+
        |          |          |
      mysql-0    mysql-1    mysql-2
        |          |          |
       PVC-0      PVC-1      PVC-2
        |          |          |
       PV-0       PV-1       PV-2
        |          |          |
     Storage    Storage    Storage
     Volume     Volume     Volume
```

### Why Separate PVCs?

Imagine a database cluster with three Pods.

Each Pod needs its own data directory and persistent storage.

If all Pods shared the same storage without appropriate coordination, data consistency and application behavior could become problematic.

With StatefulSets, each Pod gets its own PVC.

**Important:**
- PVCs are created automatically from the template.
- When a Pod is recreated, it can use its existing PVC.
- Scaling down does not automatically delete the associated PVCs by default.
- PVC retention behavior can be configured using StatefulSet PVC retention policies.
- Persistent storage survives Pod deletion, but actual data durability depends on the underlying storage system.

---

## 7. Ordered Deployment and Scaling

By default, StatefulSets use the `OrderedReady` Pod management policy.

This means Pods are created and terminated in a predictable order.

### Scaling Up

Suppose the StatefulSet has 3 replicas.

```text
mysql-0 → Running
mysql-1 → Running
mysql-2 → Running
```

When scaling to 4 replicas:

```bash
kubectl scale statefulset mysql --replicas=4
```

Kubernetes creates the next Pod:

```text
mysql-3 → Created after mysql-2 becomes Ready
```

### Scaling Down

```bash
kubectl scale statefulset mysql --replicas=2
```

With the default ordered policy, the highest ordinal Pods are terminated first.

```text
mysql-3 → Terminated
mysql-2 → Terminated

mysql-0 → Running
mysql-1 → Running
```

### Pod Management Policies

StatefulSets support two Pod management policies:

| Policy | Description |
|---|---|
| `OrderedReady` | Creates Pods sequentially and waits for each to become Ready before creating the next. |
| `Parallel` | Creates and terminates Pods in parallel when scaling. |

### Example: Parallel Policy

```yaml
spec:
  podManagementPolicy: Parallel
```

This allows Pods to be created or terminated without waiting for each preceding Pod to become Ready.

**Important:** `OrderedReady` is the default. The `Parallel` policy changes scaling behavior but does not remove the stable identity provided by StatefulSets.

---

## 8. What Happens When a StatefulSet Pod Is Deleted?

Suppose the StatefulSet has 3 replicas.

### Step 1: Initially, 3 Pods are running

| Pod | Status |
|---|---|
| mysql-0 | Running |
| mysql-1 | Running |
| mysql-2 | Running |

**Desired:** 3 | **Actual:** 3

### Step 2: Delete one Pod

```bash
kubectl delete pod mysql-1
```
Deletes the Pod named `mysql-1`.

| Pod | Status |
|---|---|
| mysql-0 | Running |
| mysql-1 | Deleted |
| mysql-2 | Running |

### Step 3: StatefulSet recreates the Pod

StatefulSet creates another Pod with the same identity.

| Pod | Status |
|---|---|
| mysql-0 | Running |
| mysql-1 | Running (Recreated) |
| mysql-2 | Running |

The recreated Pod can reconnect to its existing PVC.

### Replacement Flow

```text
       3 Pods Running
              |
              v
        mysql-1 Deleted
              |
              v
   StatefulSet Detects Missing Pod
              |
              v
      Creates mysql-1 Again
              |
              v
     Reuses Existing PVC
              |
              v
       3 Pods Maintained
```

**Key Point:** Pod identity and persistent storage are maintained across Pod recreation, but a Pod's local ephemeral data is not preserved.

---

## 9. StatefulSet Update Strategies

StatefulSets support two update strategies.

| Strategy | Description |
|---|---|
| `RollingUpdate` | Updates Pods gradually, following StatefulSet ordering. |
| `OnDelete` | Updates Pods only after they are manually deleted. |

### RollingUpdate

This is the default update strategy.

```yaml
spec:
  updateStrategy:
    type: RollingUpdate
```

Kubernetes updates Pods in reverse ordinal order by default.

For example:

```text
mysql-2 → Updated
mysql-1 → Updated
mysql-0 → Updated
```

The controller waits for updated Pods to become Ready before proceeding.

### OnDelete

```yaml
spec:
  updateStrategy:
    type: OnDelete
```

With this strategy, changing the Pod template does not automatically replace existing Pods.

You must manually delete Pods to trigger their recreation using the updated template.

---

## 10. Important Commands

| Command | Purpose |
|---|---|
| `kubectl get statefulsets` | Lists StatefulSets. |
| `kubectl get sts` | Short form for StatefulSets. |
| `kubectl describe sts mysql` | Shows detailed StatefulSet information. |
| `kubectl get pods` | Lists Pods. |
| `kubectl get pvc` | Lists PersistentVolumeClaims. |
| `kubectl get pv` | Lists PersistentVolumes. |
| `kubectl get svc` | Lists Services. |
| `kubectl scale sts mysql --replicas=5` | Scales the StatefulSet to 5 Pods. |
| `kubectl delete pod mysql-1` | Deletes a specific Pod. |
| `kubectl rollout status sts/mysql` | Checks StatefulSet rollout status. |
| `kubectl rollout history sts/mysql` | Displays StatefulSet rollout history. |
| `kubectl edit sts mysql` | Edits the StatefulSet configuration. |

### Inspect Pod Identity

```bash
kubectl get pods -o wide
```
Displays Pod names, IP addresses, and node placement.

### Inspect PVCs

```bash
kubectl describe pvc mysql-data-mysql-0
```
Displays details about the PVC associated with `mysql-0`.

### Inspect DNS

```bash
kubectl get svc mysql
```
Checks the Headless Service configuration.

---

## 11. Troubleshooting

| Problem | What to Check |
|---|---|
| StatefulSet Pods are not created | Check StatefulSet events and configuration. |
| Pods are stuck in Pending | Check PVC binding, storage availability, and scheduling. |
| PVC remains Pending | Check StorageClass and available PersistentVolumes. |
| Pods are stuck during ordered creation | Check whether the previous Pod becomes Ready. |
| DNS name is not resolving | Verify the Headless Service and Pod labels. |
| Data is not available after recreation | Check PVC attachment and underlying storage. |
| Rolling update is stuck | Check Pod readiness, events, and container logs. |

### Useful Commands

```bash
kubectl describe sts mysql
```
Checks StatefulSet events and status.

```bash
kubectl describe pod mysql-0
```
Checks Pod scheduling and container events.

```bash
kubectl describe pvc mysql-data-mysql-0
```
Checks PVC binding and storage details.

```bash
kubectl get events --sort-by=.metadata.creationTimestamp
```
Displays recent Kubernetes events in chronological order.

---

## 12. Quick Revision

| Concept | Remember |
|---|---|
| StatefulSet | Manages stateful applications. |
| Stable identity | Pods receive predictable names and ordinals. |
| Headless Service | Provides stable Pod DNS identities. |
| `volumeClaimTemplates` | Creates a separate PVC for each Pod. |
| Persistent storage | Allows data to survive Pod recreation when backed by persistent storage. |
| OrderedReady | Default sequential Pod creation and termination. |
| Parallel | Allows parallel scaling operations. |
| RollingUpdate | Updates Pods gradually. |
| OnDelete | Requires manual Pod deletion to trigger updates. |
| Pod recreation | Same Pod identity, new Pod object. |

---

## 📚 Official Documentation

- [Kubernetes – StatefulSets](https://kubernetes.io/docs/concepts/workloads/controllers/statefulset/)
- [Kubernetes – Headless Services](https://kubernetes.io/docs/concepts/services-networking/service/#headless-services)
- [Kubernetes – Persistent Volumes](https://kubernetes.io/docs/concepts/storage/persistent-volumes/)
- [Kubernetes – Storage Classes](https://kubernetes.io/docs/concepts/storage/storage-classes/)
