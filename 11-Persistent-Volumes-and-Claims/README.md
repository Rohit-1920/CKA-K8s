# ☸️ Kubernetes Persistent Volumes (PV) and Persistent Volume Claims (PVC)

> **Persistent Volumes and Persistent Volume Claims** provide storage to Pods that persists beyond the lifecycle of individual containers and Pods.

---

## 1. Why Do We Need Persistent Storage?

By default, data stored inside a container's writable layer is lost when the container is replaced.

Persistent storage allows applications to retain data even when Pods are deleted or recreated.

**Example:** A database Pod needs persistent storage to retain its data after restarting.

---

## 2. What are PV and PVC?

### PersistentVolume (PV)

- A PV is a piece of storage available in the Kubernetes cluster.
- It is provisioned by an administrator or dynamically through a storage system.
- Its lifecycle is independent of an individual Pod.

### PersistentVolumeClaim (PVC)

- A PVC is a request for storage made by a user or application.
- It requests a specific storage capacity and access mode.
- Kubernetes binds a suitable PV to the PVC.

### PV vs PVC

| PersistentVolume (PV) | PersistentVolumeClaim (PVC) |
|---|---|
| Represents actual storage | Requests storage |
| Cluster-level resource | Namespaced resource |
| Created by administrator or provisioner | Created by user or application |
| Provides capacity and access modes | Specifies required capacity and access modes |

---

## 3. PV and PVC Architecture

```text
          Kubernetes Cluster
                  |
                  v
        PersistentVolume (PV)
          5Gi Storage
                  |
                  |
            Binding
                  |
                  v
       PersistentVolumeClaim
              5Gi
                  |
                  |
             Mounted
                  |
                  v
                Pod
                  |
                  v
             Container
```

**Important:** A Pod uses a PVC, not a PV directly. The PVC is bound to a suitable PV.

---

## 4. Creating a PersistentVolume

A PV defines the storage resource available in the cluster.

### Example: PersistentVolume YAML

```yaml
apiVersion: v1
kind: PersistentVolume
metadata:
  name: pv-storage
spec:
  capacity:
    storage: 5Gi
  volumeMode: Filesystem
  accessModes:
    - ReadWriteOnce
  persistentVolumeReclaimPolicy: Retain
  storageClassName: manual
  hostPath:
    path: /mnt/data
```

### Important Fields

| Field | Meaning |
|---|---|
| `capacity` | Total storage capacity. |
| `volumeMode` | Defines whether storage is exposed as a filesystem or block device. |
| `accessModes` | Defines how the volume can be mounted. |
| `persistentVolumeReclaimPolicy` | Defines what happens to the PV after its PVC is deleted. |
| `storageClassName` | Identifies the StorageClass associated with the PV. |
| `hostPath` | Uses a directory from the Node's filesystem. |

**Note:** `hostPath` is useful for local learning environments, but it is not suitable as a general production storage solution. The data is tied to the Node.

### Create the PV

```bash
kubectl apply -f pv.yaml
```

Creates the PersistentVolume.

```bash
kubectl get pv
```

Lists all PersistentVolumes.

```bash
kubectl describe pv pv-storage
```

Displays detailed PV information.

---

## 5. Creating a PersistentVolumeClaim

A PVC requests storage from the cluster.

### Example: PVC YAML

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: my-pvc
spec:
  accessModes:
    - ReadWriteOnce
  volumeMode: Filesystem
  storageClassName: manual
  resources:
    requests:
      storage: 3Gi
```

### Important Fields

| Field | Meaning |
|---|---|
| `accessModes` | Required access mode. |
| `volumeMode` | Requested volume mode. |
| `storageClassName` | Requests a PV with the matching StorageClass. |
| `resources.requests.storage` | Requested storage capacity. |

**Result:** Kubernetes looks for a suitable PV that satisfies the PVC requirements.

Here, the PVC requests `3Gi`, and the available PV provides `5Gi`. The PV can satisfy this request.

### Create and Verify PVC

```bash
kubectl apply -f pvc.yaml
```

Creates the PersistentVolumeClaim.

```bash
kubectl get pvc
```

Displays PVC status and binding information.

```bash
kubectl describe pvc my-pvc
```

Shows claim details and events.

---

## 6. PV and PVC Binding

Kubernetes automatically binds a PVC to a suitable PV.

A PV must satisfy the PVC requirements, including:

- Sufficient storage capacity.
- Compatible access modes.
- Compatible volume mode.
- Matching StorageClass.
- Availability of the PV.

### PVC Status

| Status | Meaning |
|---|---|
| `Pending` | No suitable PV is currently available or binding is waiting for a required condition. |
| `Bound` | PVC is successfully bound to a PV. |
| `Lost` | The previously bound PV is no longer available. |

### Check Binding

```bash
kubectl get pv,pvc
```

Displays PV and PVC resources together.

```bash
kubectl get pvc my-pvc -o wide
```

Shows the PV name bound to the PVC.

**Important:** A PV can be bound to only one PVC at a time.

---

## 7. Using PVC Inside a Pod

After a PVC is bound, a Pod can use it through `persistentVolumeClaim`.

### Example: Pod YAML

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: nginx-pod
spec:
  containers:
    - name: nginx
      image: nginx
      volumeMounts:
        - name: storage
          mountPath: /usr/share/nginx/html
  volumes:
    - name: storage
      persistentVolumeClaim:
        claimName: my-pvc
```

### Important Fields

| Field | Meaning |
|---|---|
| `volumes` | Defines the volumes available to the Pod. |
| `persistentVolumeClaim` | Connects the Pod to an existing PVC. |
| `claimName` | Name of the PVC to use. |
| `volumeMounts` | Mounts the volume inside a container. |
| `mountPath` | Directory where the volume is mounted. |

### Create and Verify

```bash
kubectl apply -f pod.yaml
```

Creates the Pod using the PVC.

```bash
kubectl get pods -o wide
```

Checks Pod status and placement.

```bash
kubectl describe pod nginx-pod
```

Displays volume mounting and Pod events.

---

## 8. Access Modes

Access modes define how a volume can be mounted by Nodes.

| Access Mode | Meaning |
|---|---|
| `ReadWriteOnce (RWO)` | Volume can be mounted as read-write by a single Node. Multiple Pods on that Node may access it. |
| `ReadOnlyMany (ROX)` | Volume can be mounted read-only by multiple Nodes. |
| `ReadWriteMany (RWX)` | Volume can be mounted read-write by multiple Nodes. |
| `ReadWriteOncePod (RWOP)` | Volume can be mounted read-write by a single Pod cluster-wide. |

### Important Points

- Access modes depend on the storage backend.
- Not every storage solution supports every access mode.
- `ReadWriteOnce` does not mean only one Pod can use the volume.
- `ReadWriteOncePod` is stricter and is supported by compatible CSI volumes.

---

## 9. Reclaim Policies

Reclaim policies define what happens to the underlying storage after a PVC is deleted.

| Policy | Behaviour |
|---|---|
| `Retain` | PV remains and storage is preserved for manual recovery or cleanup. |
| `Delete` | PV and the associated storage asset are deleted when supported by the provisioner. |
| `Recycle` | Performs a basic scrub of the volume before making it available again. This is deprecated and no longer supported in current Kubernetes versions. |

### Example

```yaml
persistentVolumeReclaimPolicy: Retain
```

Keeps the storage after the PVC is deleted.

**Remember:** With `Retain`, the PV typically enters the `Released` state. It is not automatically available for a new PVC until an administrator handles the old claim reference and prepares it for reuse.

---

## 10. Volume Binding Mode

Volume Binding Mode determines when a PV is bound to a PVC or when dynamic provisioning is triggered.

It is configured in a StorageClass.

| Mode | Behaviour |
|---|---|
| `Immediate` | Volume binding or provisioning happens as soon as the PVC is created. |
| `WaitForFirstConsumer` | Binding or provisioning waits until a Pod using the PVC is scheduled. |

### Immediate

```yaml
volumeBindingMode: Immediate
```

- Binding or provisioning starts when the PVC is created.
- It does not wait for a Pod to consume the volume.
- Depending on storage topology, the provisioned volume might not be suitable for the eventual Pod's Node.

### WaitForFirstConsumer

```yaml
volumeBindingMode: WaitForFirstConsumer
```

- Binding or provisioning waits until a Pod uses the PVC.
- Kubernetes considers the Pod's scheduling requirements and storage topology.
- Helps ensure that storage is provisioned in a suitable location for the Pod.

**Important:** `WaitForFirstConsumer` is particularly useful for topology-constrained storage, such as zonal disks.

**CKA Note:** Volume Binding Mode belongs to the StorageClass, not the PV or PVC specification. We'll cover the complete StorageClass configuration in the next section.

---

## 11. Important Commands

| Command | Purpose |
|---|---|
| `kubectl get pv` | List PersistentVolumes. |
| `kubectl get pvc` | List PersistentVolumeClaims. |
| `kubectl get pv,pvc` | View PVs and PVCs together. |
| `kubectl describe pv pv-storage` | Inspect a PV. |
| `kubectl describe pvc my-pvc` | Inspect a PVC and its events. |
| `kubectl get pods -o wide` | Check Pod placement. |
| `kubectl describe pod nginx-pod` | Inspect Pod volume details. |
| `kubectl delete pod nginx-pod` | Delete the Pod. |
| `kubectl delete pvc my-pvc` | Delete the PVC. |
| `kubectl delete pv pv-storage` | Delete the PV. |

---

## 12. Troubleshooting

### PVC remains Pending

**Possible reasons:**
- No available PV satisfies the request.
- Requested storage capacity is too large.
- Access modes do not match.
- StorageClass does not match.
- `WaitForFirstConsumer` is waiting for a Pod to be scheduled.

```bash
kubectl describe pvc my-pvc
```

Check Events for the reason.

### Pod remains Pending

**Possible reasons:**
- PVC is not bound.
- Volume cannot be mounted.
- Storage topology conflicts with Pod scheduling requirements.

```bash
kubectl describe pod nginx-pod
```

Check scheduling and volume-related events.

### Pod cannot mount the volume

**Possible reasons:**
- PVC name is incorrect.
- Volume is unavailable.
- Access mode or storage driver restrictions prevent mounting.

```bash
kubectl describe pod nginx-pod
```

Inspect the Events section for mount errors.

### PV remains Released

**Possible reason:** The PVC was deleted while the PV uses the `Retain` reclaim policy.

The PV requires administrator cleanup before it can be reused.

---

## 13. Quick Revision

| Concept | Remember |
|---|---|
| PV | Represents cluster storage. |
| PVC | Requests storage. |
| Binding | Connects a PVC to a suitable PV. |
| Pod | Uses a PVC to mount storage. |
| `RWO` | Read-write from a single Node. |
| `ROX` | Read-only from multiple Nodes. |
| `RWX` | Read-write from multiple Nodes. |
| `RWOP` | Read-write from a single Pod. |
| `Retain` | Preserves storage after claim deletion. |
| `Delete` | Deletes the storage asset when supported. |
| `Recycle` | Deprecated legacy policy. |
| `Immediate` | Binding starts when PVC is created. |
| `WaitForFirstConsumer` | Waits until a Pod uses the PVC. |

---

## 📚 Official Documentation

- [Kubernetes – Persistent Volumes](https://kubernetes.io/docs/concepts/storage/persistent-volumes/)
- [Kubernetes – Storage Classes](https://kubernetes.io/docs/concepts/storage/storage-classes/)
- [Kubernetes – Volumes](https://kubernetes.io/docs/concepts/storage/volumes/)
