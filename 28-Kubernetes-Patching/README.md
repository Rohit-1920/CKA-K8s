# ☸️ Kubernetes Patching

> Learn how to modify existing Kubernetes resources using `kubectl patch` without replacing the entire resource manifest.

---

## 1. What is Patching in Kubernetes?

Patching means updating specific fields of an existing Kubernetes resource without modifying the complete YAML manifest.

For example, suppose a Deployment has:

```yaml
spec:
  replicas: 2
```

You want to increase replicas to 5.

Instead of editing the complete Deployment YAML and applying it again, you can patch only the replica field.

```bash
kubectl patch deployment nginx -p '{"spec":{"replicas":5}}'
```

Verify:

```bash
kubectl get deployment nginx
```

**Remember:** Patching updates selected fields of an existing resource through the Kubernetes API.

---

## 2. Why Do We Use Patching?

| Situation | How Patching Helps |
|---|---|
| Change replica count | Modify replicas directly |
| Update container image | Change image without editing the full manifest |
| Change environment variables | Modify container configuration |
| Add labels or annotations | Update metadata |
| Cordon a node | Mark node as unschedulable |
| Update Service configuration | Modify selected Service fields |

---

## 3. kubectl patch Syntax

General syntax:

```bash
kubectl patch RESOURCE_TYPE RESOURCE_NAME \
  --type=PATCH_TYPE \
  -p 'PATCH_DATA'
```

Example:

```bash
kubectl patch deployment nginx \
  --type=strategic \
  -p '{"spec":{"replicas":3}}'
```

### Important Arguments

| Argument | Meaning |
|---|---|
| `kubectl patch` | Performs a patch operation |
| Resource type | Deployment, Pod, Service, Node, etc. |
| Resource name | Name of the resource |
| `--type` | Defines the patch strategy |
| `-p` | Supplies patch data |
| `--patch-file` | Reads patch data from a file |
| `-o yaml` | Displays resource output in YAML format |

### Three Main Patch Types

| Patch Type | Description |
|---|---|
| Strategic Merge Patch | Merges selected fields using Kubernetes-specific merge rules |
| JSON Merge Patch | Merges JSON objects; arrays are generally replaced |
| JSON Patch | Performs explicit operations such as add, remove, replace and test |

---

## 4. Strategic Merge Patch

Strategic Merge Patch is Kubernetes-specific.

It merges selected fields into an existing resource while preserving other fields according to Kubernetes merge rules.

It is the default patch type used by `kubectl patch`.

### Example: Update Deployment Replicas

Existing Deployment:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx
spec:
  replicas: 2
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
          image: nginx:1.27
```

Patch:

```bash
kubectl patch deployment nginx \
  --type=strategic \
  -p '{"spec":{"replicas":5}}'
```

Only the replica count changes.

Final result:

```yaml
spec:
  replicas: 5
```

Other Deployment fields remain unchanged.

### Example: Update Container Image

```bash
kubectl patch deployment nginx \
  --type=strategic \
  -p '{"spec":{"template":{"spec":{"containers":[{"name":"nginx","image":"nginx:1.28"}]}}}}'
```

Here:

- `spec.template.spec.containers` identifies the container list.
- `name: nginx` identifies the container.
- `image: nginx:1.28` updates its image.

**Important:** For built-in Kubernetes resources, strategic merge patch understands specific list merge rules. For containers, the container name acts as a merge key, so the matching container is updated instead of replacing the entire list.

**Limitation:** Strategic Merge Patch is not supported for Custom Resources defined through CRDs.

---

## 5. JSON Merge Patch

JSON Merge Patch follows RFC 7386.

It merges the supplied JSON object with the existing resource.

Unlike Strategic Merge Patch, arrays are generally replaced as a whole rather than merged by an item key.

### Example: Update Replicas

```bash
kubectl patch deployment nginx \
  --type=merge \
  -p '{"spec":{"replicas":4}}'
```

The replica count becomes 4.

### Example: Update Container Image

```bash
kubectl patch deployment nginx \
  --type=merge \
  -p '{"spec":{"template":{"spec":{"containers":[{"name":"nginx","image":"nginx:1.28"}]}}}}'
```

**Important:** The containers array is replaced by the supplied array. If the existing Pod template has multiple containers, this patch can remove the other container entries.

Use JSON Merge Patch carefully when modifying arrays.

### Removing a Field

In JSON Merge Patch, setting a field to `null` removes that field from the resulting object when the field is optional and removable.

Example:

```bash
kubectl patch deployment nginx \
  --type=merge \
  -p '{"metadata":{"annotations":{"example.com/owner":null}}}'
```

This removes the specified annotation key.

---

## 6. JSON Patch

JSON Patch follows RFC 6902.

Instead of supplying a partial object, we specify a sequence of operations to perform on the resource.

### Supported Operations

| Operation | Meaning |
|---|---|
| `add` | Adds a field or array element |
| `remove` | Removes a field or array element |
| `replace` | Replaces an existing field |
| `move` | Moves a value from one path to another |
| `copy` | Copies a value from one path to another |
| `test` | Checks whether a value matches the expected value |

### Example: Replace Replica Count

```bash
kubectl patch deployment nginx \
  --type=json \
  -p='[
    {
      "op": "replace",
      "path": "/spec/replicas",
      "value": 5
    }
  ]'
```

Here:

- `op` defines the operation.
- `path` identifies the field.
- `value` specifies the new value.

### Example: Add an Annotation

```bash
kubectl patch deployment nginx \
  --type=json \
  -p='[
    {
      "op": "add",
      "path": "/metadata/annotations/example.com~1owner",
      "value": "devops-team"
    }
  ]'
```

In JSON Pointer paths, `/` inside a key is escaped as `~1`.

### Example: Remove an Annotation

```bash
kubectl patch deployment nginx \
  --type=json \
  -p='[
    {
      "op": "remove",
      "path": "/metadata/annotations/example.com~1owner"
    }
  ]'
```

### Example: Replace Container Image

```bash
kubectl patch deployment nginx \
  --type=json \
  -p='[
    {
      "op": "replace",
      "path": "/spec/template/spec/containers/0/image",
      "value": "nginx:1.28"
    }
  ]'
```

**Important:** JSON Patch array paths use numeric indexes. Make sure you are targeting the correct container.

---

## 7. Strategic Merge vs JSON Merge vs JSON Patch

| Feature | Strategic Merge | JSON Merge | JSON Patch |
|---|---|---|---|
| Type | Kubernetes-specific | RFC 7386 | RFC 6902 |
| Syntax | JSON or YAML | JSON or YAML | JSON operation array |
| Field update | Supported | Supported | Supported |
| Array behavior | Kubernetes-specific merge rules | Generally replaces array | Explicit array operations |
| Add/remove operations | Through merge semantics | Through object merge and null | Explicit operations |
| Custom Resources | Not supported | Supported | Supported |
| Default kubectl patch type | Yes | No | No |

**Remember:**

- Strategic Merge Patch: useful for Kubernetes built-in resources and merge-aware lists.
- JSON Merge Patch: useful for straightforward partial object updates.
- JSON Patch: useful when you need precise control over individual operations and array elements.

---

## 8. Patching Using a YAML File

Instead of writing patch data directly in the command, we can store it in a separate file.

Create `replica-patch.yaml`:

```yaml
spec:
  replicas: 5
```

Apply:

```bash
kubectl patch deployment nginx \
  --type=strategic \
  --patch-file replica-patch.yaml
```

Verify:

```bash
kubectl get deployment nginx
```

This is useful when patches are larger or need to be reused.

---

## 9. Practical Patching Examples

### A. Change Deployment Replicas

```bash
kubectl patch deployment nginx \
  -p '{"spec":{"replicas":3}}'
```

### B. Update Deployment Image

```bash
kubectl patch deployment nginx \
  -p '{"spec":{"template":{"spec":{"containers":[{"name":"nginx","image":"nginx:1.28"}]}}}}'
```

### C. Add a Label

```bash
kubectl patch deployment nginx \
  -p '{"metadata":{"labels":{"environment":"production"}}}'
```

### D. Add an Annotation

```bash
kubectl patch deployment nginx \
  -p '{"metadata":{"annotations":{"owner":"platform-team"}}}'
```

### E. Change Service Type

```bash
kubectl patch service nginx \
  -p '{"spec":{"type":"NodePort"}}'
```

### F. Change a Node to Unschedulable

```bash
kubectl patch node worker-1 \
  -p '{"spec":{"unschedulable":true}}'
```

This prevents new Pods from being scheduled onto the node.

Equivalent command:

```bash
kubectl cordon worker-1
```

### G. Make a Node Schedulable Again

```bash
kubectl patch node worker-1 \
  -p '{"spec":{"unschedulable":false}}'
```

Equivalent command:

```bash
kubectl uncordon worker-1
```

---

## 10. Patching and Deployment Rollouts

Not every patch causes a Deployment rollout.

For example, changing replicas:

```bash
kubectl patch deployment nginx \
  -p '{"spec":{"replicas":5}}'
```

This changes the desired replica count but does not change the Pod template.

Updating the image:

```bash
kubectl patch deployment nginx \
  -p '{"spec":{"template":{"spec":{"containers":[{"name":"nginx","image":"nginx:1.28"}]}}}}'
```

This changes the Pod template and triggers a new Deployment rollout.

Check rollout status:

```bash
kubectl rollout status deployment nginx
```

Check rollout history:

```bash
kubectl rollout history deployment nginx
```

**Remember:** A change under `spec.template` in a Deployment normally triggers a rollout because the Pod template has changed.

---

## 11. Dry Run and Verification

Before making a change, inspect the existing resource:

```bash
kubectl get deployment nginx -o yaml
```

Use client-side dry run:

```bash
kubectl patch deployment nginx \
  --type=strategic \
  -p '{"spec":{"replicas":5}}' \
  --dry-run=client \
  -o yaml
```

Use server-side dry run:

```bash
kubectl patch deployment nginx \
  --type=strategic \
  -p '{"spec":{"replicas":5}}' \
  --dry-run=server \
  -o yaml
```

### Difference

| Option | Meaning |
|---|---|
| `--dry-run=client` | Shows the locally calculated result without persisting it |
| `--dry-run=server` | Sends the request to the API server for validation without persisting it |
| No dry run | Applies the patch to the live resource |

Verify after patching:

```bash
kubectl get deployment nginx -o yaml
```

---

## 12. Important Notes and Limitations

1. `kubectl patch` modifies an existing resource; it does not create a missing resource.
2. Strategic Merge Patch is not supported for CRDs.
3. JSON Merge Patch replaces arrays rather than merging their elements.
4. JSON Patch uses paths to identify fields and array indexes.
5. Patching a Deployment's Pod template can trigger a rollout.
6. Patching replicas alone does not trigger a Pod template rollout.
7. Patching a resource requires appropriate Kubernetes RBAC permissions.
8. Always inspect the final resource after important changes.
9. Avoid patching fields owned by another controller because the controller may reconcile them back to its desired state.

**Important:** Server-Side Apply is a separate declarative management mechanism. It uses apply semantics and tracks field ownership; it should not be confused with the three patch types used by `kubectl patch`.

---

## 13. Important Patching Commands – Quick Revision

| Command | Purpose |
|---|---|
| `kubectl patch deployment nginx -p '...'` | Patch a Deployment |
| `--type=strategic` | Strategic Merge Patch |
| `--type=merge` | JSON Merge Patch |
| `--type=json` | JSON Patch |
| `-p` | Provide patch data |
| `--patch-file` | Use patch file |
| `--dry-run=client` | Client-side dry run |
| `--dry-run=server` | Server-side dry run |
| `kubectl get deployment nginx -o yaml` | Inspect updated resource |
| `kubectl rollout status deployment nginx` | Check Deployment rollout |

---

## 14. Troubleshooting

| Problem | Possible Reason | What to Check |
|---|---|---|
| Resource not found | Wrong resource name or namespace | `kubectl get` |
| Invalid patch | Incorrect JSON/YAML syntax | Check patch structure |
| Container image not updated | Incorrect container name | Inspect container names |
| Other containers disappeared | JSON Merge Patch replaced the array | Use Strategic Merge Patch or JSON Patch |
| JSON Patch path error | Incorrect JSON Pointer path | Check field path and array index |
| Permission denied | Missing RBAC permissions | `kubectl auth can-i patch deployments` |
| Change reverted | Controller reconciled the resource | Inspect the managing controller |
| Rollout not triggered | Pod template was not modified | Check `spec.template` |

---

## 15. Quick Revision

| Concept | Remember |
|---|---|
| Patching | Partially updates an existing resource |
| Strategic Merge Patch | Kubernetes-specific merge behavior |
| JSON Merge Patch | Merges objects; replaces arrays |
| JSON Patch | Explicit add, remove, replace, move, copy and test |
| `kubectl patch` default | Strategic Merge Patch |
| `--patch-file` | Reads patch from a file |
| `--dry-run=server` | Validates through API server without saving |
| CRDs | Strategic Merge Patch is not supported |
| Deployment replicas | Scaling does not change Pod template |
| Deployment image | Changing Pod template triggers rollout |
| Node unschedulable | Can also use `kubectl cordon` |
| Node schedulable | Can also use `kubectl uncordon` |

---

## 16. Official Documentation

- [kubectl patch command reference](https://kubernetes.io/docs/reference/kubectl/generated/kubectl_patch/)
- [Update API Objects Using kubectl patch](https://kubernetes.io/docs/tasks/manage-kubernetes-objects/update-api-object-kubectl-patch/)
- [Kubernetes API Concepts – Patch Operations](https://kubernetes.io/docs/reference/using-api/api-concepts/)

---

**Final takeaway:** `kubectl patch` lets us update specific Kubernetes resource fields without replacing the entire manifest. Understand Strategic Merge Patch, JSON Merge Patch and JSON Patch, especially their differences in handling arrays and fields.
