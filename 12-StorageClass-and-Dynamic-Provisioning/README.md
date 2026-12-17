# ☸️ Kubernetes StorageClass and Dynamic Volume Provisioning

> **StorageClass** provides a way to define different types of storage and dynamically provision PersistentVolumes when applications request storage through PVCs.

---

## 1. What is a StorageClass?

A StorageClass allows administrators to define how storage should be provisioned in a Kubernetes cluster.

Instead of manually creating a PV for every PVC, Kubernetes can automatically create a PV when a PVC requests storage through a StorageClass.

### Why Do We Need StorageClass?

Without dynamic provisioning:
- Administrator manually creates PVs.
- Users create PVCs.
- Kubernetes binds suitable PVs to PVCs.

With dynamic provisioning:
- Administrator configures a StorageClass.
- User creates a PVC referencing that StorageClass.
- Kubernetes automatically provisions a PV.

---

## 2. Static vs Dynamic Provisioning

| Static Provisioning | Dynamic Provisioning |
|---|---|
| PV is created manually. | PV is created automatically. |
| Administrator manages available PVs. | Storage provisioner creates storage when requested. |
| PVC binds to an existing PV. | PVC triggers provisioning through a StorageClass. |
| Requires advance storage preparation. | Storage is provisioned on demand. |

### Dynamic Provisioning Architecture

```text
          Administrator
                |
                v
          StorageClass
                |
                |
             User
                |
                v
       PersistentVolumeClaim
                |
                v
       Kubernetes Provisioner
                |
                v
       Dynamic PersistentVolume
                |
                v
             Bound PVC
                |
                v
               Pod
```

**Remember:** A StorageClass does not represent actual storage. It defines how storage should be provisioned.

---

## 3. Creating a StorageClass

A StorageClass specifies the provisioner and configuration used to create storage.

### Example: StorageClass YAML

```yaml
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: fast-storage
provisioner: kubernetes.io/no-provisioner
volumeBindingMode: WaitForFirstConsumer
```

**Important:** This is a static local-volume StorageClass example. `kubernetes.io/no-provisioner` does not dynamically create storage. It is used with manually created local PVs.

For actual dynamic provisioning, a compatible CSI driver or cloud storage provisioner is required.

### Important Fields

| Field | Meaning |
|---|---|
| `provisioner` | Identifies the storage provisioner or CSI driver. |
| `parameters` | Provides provisioner-specific configuration. |
| `reclaimPolicy` | Defines what happens to dynamically provisioned PVs after PVC deletion. |
| `volumeBindingMode` | Determines when volume binding and provisioning occur. |
| `allowVolumeExpansion` | Allows supported volumes to be expanded. |

---

## 4. Dynamic Provisioning Workflow

When a PVC references a StorageClass with a dynamic provisioner:

1. User creates a PVC.
2. PVC references a StorageClass.
3. Kubernetes requests storage from the provisioner.
4. The provisioner creates the storage volume.
5. Kubernetes creates a corresponding PV.
6. PV gets bound to the PVC.
7. Pod uses the PVC.

**Important:** Dynamic provisioning requires a working provisioner or CSI driver. Creating a StorageClass alone does not create storage.

---

## 5. PVC Using StorageClass

A PVC can request dynamically provisioned storage by specifying `storageClassName`.

### Example: PVC YAML

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: dynamic-pvc
spec:
  accessModes:
    - ReadWriteOnce
  storageClassName: fast-storage
  resources:
    requests:
      storage: 5Gi
```

**Explanation:**

- `storageClassName`: Selects the StorageClass.
- `accessModes`: Defines the requested access mode.
- `resources.requests.storage`: Requests 5Gi of storage.

If `fast-storage` has a working dynamic provisioner, Kubernetes requests a new volume automatically.

### Create and Verify

```bash
kubectl apply -f pvc.yaml
```

Creates the PVC.

```bash
kubectl get pvc
```

Checks whether the PVC is Pending or Bound.

```bash
kubectl get pv
```

Displays the PV created by the provisioner.

```bash
kubectl describe pvc dynamic-pvc
```

Displays PVC details and provisioning events.

---

## 6. Volume Binding Mode

Volume Binding Mode determines when volume binding or dynamic provisioning happens.

| Mode | Behaviour |
|---|---|
| `Immediate` | Binding or provisioning starts as soon as the PVC is created. |
| `WaitForFirstConsumer` | Binding or provisioning waits until a Pod using the PVC is scheduled. |

### Immediate

```yaml
volumeBindingMode: Immediate
```

- Provisioning starts immediately after PVC creation.
- Does not wait for a Pod.
- Can cause topology-related scheduling problems with zonal storage.

### WaitForFirstConsumer

```yaml
volumeBindingMode: WaitForFirstConsumer
```

- Waits until a Pod uses the PVC.
- Kubernetes considers Pod scheduling requirements.
- Helps select storage in a suitable topology location.

**Example:** If a Pod needs to run in a particular availability zone, storage can be provisioned in a compatible zone.

**Remember:** `WaitForFirstConsumer` is useful for topology-constrained storage.

---

## 7. Reclaim Policy in StorageClass

StorageClass can define the reclaim policy for dynamically provisioned PVs.

| Policy | Behaviour |
|---|---|
| `Delete` | Deletes the dynamically provisioned PV and underlying storage when supported. |
| `Retain` | Preserves the storage after the PVC is deleted. |

### Example

```yaml
reclaimPolicy: Retain
```

Keeps the underlying storage after PVC deletion.

**Important:** If `reclaimPolicy` is not specified, the default is `Delete`.

The reclaim policy in a StorageClass applies to dynamically provisioned PVs. Manually created PVs have their own reclaim policy.

---

## 8. Default StorageClass

A cluster can have a default StorageClass.

When a PVC does not specify `storageClassName`, Kubernetes can use the default StorageClass to provision storage dynamically.

### Example: Default StorageClass

```yaml
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: standard
  annotations:
    storageclass.kubernetes.io/is-default-class: "true"
provisioner: example.com/csi-driver
volumeBindingMode: Immediate
```

**Note:** `example.com/csi-driver` is a placeholder. A real installed provisioner must be used.

### PVC Without StorageClass Name

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: default-pvc
spec:
  accessModes:
    - ReadWriteOnce
  resources:
    requests:
      storage: 2Gi
```

Kubernetes uses the default StorageClass if one is configured.

### Important Points

- A PVC can explicitly select a StorageClass using `storageClassName`.
- A PVC with `storageClassName: ""` disables dynamic StorageClass selection.
- If multiple StorageClasses are marked as default, Kubernetes uses the most recently created default for new PVCs that do not specify a class.
- If no default StorageClass exists, a PVC without `storageClassName` will not automatically use a dynamically provisioned class.

---

## 9. Allowing Volume Expansion

Some storage provisioners support expanding existing volumes.

### StorageClass Configuration

```yaml
allowVolumeExpansion: true
```

Enables volume expansion when supported by the provisioner and storage driver.

### Update PVC Request

```yaml
spec:
  resources:
    requests:
      storage: 10Gi
```

Increasing the requested capacity from the original value can trigger expansion.

**Remember:** Expansion support depends on the storage backend. Shrinking a PVC is not supported.

---

## 10. Important Commands

| Command | Purpose |
|---|---|
| `kubectl get storageclass` | Lists StorageClasses. |
| `kubectl get sc` | Short form to list StorageClasses. |
| `kubectl describe storageclass fast-storage` | Displays StorageClass details. |
| `kubectl get pvc` | Lists PVCs. |
| `kubectl get pv` | Lists PVs. |
| `kubectl get pv,pvc,sc` | Displays storage resources together. |
| `kubectl describe pvc dynamic-pvc` | Checks provisioning and binding events. |
| `kubectl get storageclass -o yaml` | Displays complete StorageClass configuration. |
| `kubectl get storageclass -o wide` | Displays StorageClasses in wide format. |

---

## 11. Troubleshooting

### PVC remains Pending

**Possible reasons:**
- StorageClass does not exist.
- Provisioner is unavailable.
- CSI driver is not installed or functioning.
- Provisioning failed.
- `WaitForFirstConsumer` is waiting for a Pod to use the PVC.

```bash
kubectl describe pvc dynamic-pvc
```

Check Events for provisioning errors.

### StorageClass has no provisioner

**Possible reason:** Incorrect provisioner configuration or a static provisioning class using `kubernetes.io/no-provisioner`.

```bash
kubectl describe storageclass fast-storage
```

Check the provisioner and binding mode.

### Pod remains Pending with WaitForFirstConsumer

**Possible reason:** No suitable Node is available for the Pod, so volume provisioning or binding cannot proceed.

```bash
kubectl describe pod <pod-name>
```

Check scheduling events.

### PVC requests a non-existent StorageClass

**Possible reason:** Incorrect `storageClassName`.

```bash
kubectl get storageclass
```

Verify the available StorageClass names.

---

## 12. Quick Revision

| Concept | Remember |
|---|---|
| StorageClass | Defines how storage is provisioned. |
| Static Provisioning | PVs are created manually. |
| Dynamic Provisioning | PVs are created automatically through a provisioner. |
| Provisioner | Creates or manages storage volumes. |
| `storageClassName` | Connects a PVC to a StorageClass. |
| `Immediate` | Provisioning starts when PVC is created. |
| `WaitForFirstConsumer` | Waits for a Pod using the PVC. |
| `Delete` | Deletes provisioned storage when supported. |
| `Retain` | Preserves provisioned storage. |
| Default StorageClass | Used by PVCs without an explicitly specified class. |
| `allowVolumeExpansion` | Enables supported volume expansion. |

---

## 📚 Official Documentation

- [Kubernetes – Storage Classes](https://kubernetes.io/docs/concepts/storage/storage-classes/)
- [Kubernetes – Persistent Volumes](https://kubernetes.io/docs/concepts/storage/persistent-volumes/)
- [Kubernetes – CSI](https://kubernetes.io/docs/concepts/storage/volumes/#csi)
