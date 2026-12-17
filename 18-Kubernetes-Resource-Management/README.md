# 18. Kubernetes Resource Management

Learn how Kubernetes manages CPU and memory resources, schedules Pods based on resource requests, enforces resource limits, and controls resource consumption across namespaces.

---

## 1. Why Resource Management?

Every container consumes resources such as:

- CPU
- Memory

Without resource management, a single workload could consume excessive resources and affect other workloads running on the same node.

Kubernetes provides:

| Feature | Purpose |
|---|---|
| Requests | Resources required for scheduling |
| Limits | Maximum resource usage allowed |
| QoS Classes | Classify Pods based on resource configuration |
| ResourceQuota | Restrict total resource consumption in a namespace |
| LimitRange | Set default and maximum/minimum resource constraints |

---

## 2. CPU and Memory Units

Before configuring resources, understand their units.

### CPU

CPU resources are measured in cores.

| Value | Meaning |
|---|---|
| `1` | 1 CPU core |
| `500m` | 0.5 CPU core |
| `250m` | 0.25 CPU core |
| `100m` | 0.1 CPU core |

`m` stands for millicores.

**Example:**

```yaml
resources:
  requests:
    cpu: "500m"
```

The container requests half a CPU core.

### Memory

Memory is measured in bytes. Kubernetes commonly uses binary or decimal units.

| Unit | Meaning |
|---|---|
| `Ki` | Kibibyte |
| `Mi` | Mebibyte |
| `Gi` | Gibibyte |
| `K` | Kilobyte |
| `M` | Megabyte |
| `G` | Gigabyte |

**Example:**

```yaml
resources:
  requests:
    memory: "256Mi"
```

The container requests 256 MiB of memory.

**Remember:** `Mi` and `M` are not the same. `Mi` is binary, while `M` is decimal.

---

## 3. Resource Requests

A resource request specifies the amount of CPU or memory that a container requires.

The Kubernetes Scheduler uses resource requests when deciding which node can accommodate a Pod.

### Example

**File: `pod-requests.yaml`**

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: nginx-requests
spec:
  containers:
    - name: nginx
      image: nginx
      resources:
        requests:
          cpu: "500m"
          memory: "256Mi"
```

Apply:

```bash
kubectl apply -f pod-requests.yaml
```

Verify:

```bash
kubectl describe pod nginx-requests
```

### How Scheduling Uses Requests

Assume a node has 4 CPU cores available for scheduling.

| Existing Requested CPU | New Pod Request | Scheduling Result |
|---|---|---|
| 2 CPU | 1 CPU | Can fit |
| 3 CPU | 1 CPU | Can fit |
| 3.5 CPU | 1 CPU | Cannot fit |

The scheduler considers the node's allocatable resources and the requests of already scheduled Pods.

**Important:**

- Requests influence scheduling.
- Requests do not reserve CPU or memory exclusively for a container.
- A Pod can remain Pending if no suitable node has enough available requested resources.

---

## 4. Resource Limits

A resource limit defines the maximum resource usage allowed for a container.

### CPU Limit

CPU limits are enforced through CPU throttling.

If a container tries to use more CPU than its limit allows, the kernel throttles its CPU usage.

### Memory Limit

Memory limits are enforced by the Linux kernel.

If a container exceeds its memory limit, it may be terminated by an out-of-memory (OOM) kill.

### Example

**File: `pod-limits.yaml`**

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: nginx-limits
spec:
  containers:
    - name: nginx
      image: nginx
      resources:
        requests:
          cpu: "250m"
          memory: "128Mi"
        limits:
          cpu: "500m"
          memory: "256Mi"
```

Apply:

```bash
kubectl apply -f pod-limits.yaml
```

Verify:

```bash
kubectl describe pod nginx-limits
```

### Requests vs Limits

| Requests | Limits |
|---|---|
| Used by the scheduler | Enforced at runtime |
| Represents required resources | Represents maximum allowed resources |
| Affects Pod placement | Controls resource consumption |
| Can be lower than limits | Can be higher than requests |

**Remember:**

- CPU exceeding its limit causes throttling.
- Memory exceeding its limit can cause an OOM kill.
- A memory limit is not a guarantee that the container will receive that amount of memory.

---

## 5. Resource Requests and Limits at Pod Level

Resource settings are configured under each container.

A Pod can contain multiple containers, and each container can have its own requests and limits.

The total Pod resource request is generally the sum of the requests of its regular containers, with additional scheduling considerations for init containers and Pod overhead.

### Example: Multi-Container Pod

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: multi-container-pod
spec:
  containers:
    - name: nginx
      image: nginx
      resources:
        requests:
          cpu: "250m"
          memory: "128Mi"
        limits:
          cpu: "500m"
          memory: "256Mi"

    - name: busybox
      image: busybox:1.36
      command: ["sh", "-c", "sleep 3600"]
      resources:
        requests:
          cpu: "100m"
          memory: "64Mi"
        limits:
          cpu: "200m"
          memory: "128Mi"
```

The combined regular-container requests are:

- CPU: `350m`
- Memory: `192Mi`

---

## 6. Quality of Service (QoS) Classes

Kubernetes assigns every Pod a Quality of Service (QoS) class based on its resource requests and limits.

There are three QoS classes:

1. Guaranteed
2. Burstable
3. BestEffort

QoS classes help Kubernetes determine which Pods are more likely to be evicted when a node experiences resource pressure.

### A. Guaranteed

A Pod receives the Guaranteed QoS class when:

- Every container has CPU and memory requests specified.
- Every container has CPU and memory limits specified.
- For each container, CPU request equals CPU limit.
- For each container, memory request equals memory limit.

**Example:**

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: guaranteed-pod
spec:
  containers:
    - name: nginx
      image: nginx
      resources:
        requests:
          cpu: "500m"
          memory: "256Mi"
        limits:
          cpu: "500m"
          memory: "256Mi"
```

Check:

```bash
kubectl get pod guaranteed-pod -o jsonpath='{.status.qosClass}'
```

Output:

```text
Guaranteed
```

### B. Burstable

A Pod receives the Burstable QoS class when it does not qualify as Guaranteed but at least one container has a CPU or memory request or limit specified.

**Example:**

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: burstable-pod
spec:
  containers:
    - name: nginx
      image: nginx
      resources:
        requests:
          cpu: "250m"
          memory: "128Mi"
        limits:
          cpu: "500m"
          memory: "256Mi"
```

Check:

```bash
kubectl get pod burstable-pod -o jsonpath='{.status.qosClass}'
```

Output:

```text
Burstable
```

### C. BestEffort

A Pod receives the BestEffort QoS class when none of its containers specify CPU or memory requests or limits.

**Example:**

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: besteffort-pod
spec:
  containers:
    - name: nginx
      image: nginx
```

Check:

```bash
kubectl get pod besteffort-pod -o jsonpath='{.status.qosClass}'
```

Output:

```text
BestEffort
```

### QoS Comparison

| QoS Class | Resource Configuration | Eviction Priority |
|---|---|---|
| Guaranteed | CPU and memory requests equal limits for every container | Lowest eviction priority |
| Burstable | At least one request or limit, but not Guaranteed | Intermediate |
| BestEffort | No CPU or memory requests or limits | Highest eviction priority |

**Important:** QoS class is one factor in eviction decisions. Kubernetes also considers whether a Pod exceeds its requests and its priority.

---

## 7. ResourceQuota

A ResourceQuota restricts the total amount of resources that can be consumed by objects in a namespace.

It helps prevent one namespace from consuming all available cluster resources.

### Example: Create a Namespace

```bash
kubectl create namespace dev-team
```

### Create ResourceQuota

**File: `resource-quota.yaml`**

```yaml
apiVersion: v1
kind: ResourceQuota
metadata:
  name: dev-quota
  namespace: dev-team
spec:
  hard:
    requests.cpu: "2"
    requests.memory: "2Gi"
    limits.cpu: "4"
    limits.memory: "4Gi"
    pods: "10"
```

Apply:

```bash
kubectl apply -f resource-quota.yaml
```

Verify:

```bash
kubectl get resourcequota -n dev-team
```

Detailed usage:

```bash
kubectl describe resourcequota dev-quota -n dev-team
```

### Understanding the Quota

| Resource | Maximum |
|---|---|
| Total CPU requests | 2 CPU |
| Total memory requests | 2 Gi |
| Total CPU limits | 4 CPU |
| Total memory limits | 4 Gi |
| Number of Pods | 10 |

If a new resource causes the quota to be exceeded, the API Server rejects the request.

**Important:** A ResourceQuota does not automatically assign requests or limits to containers. Use LimitRange when you want defaults.

---

## 8. LimitRange

A LimitRange sets minimum, maximum, and default resource constraints for containers or Pods within a namespace.

It can also define default requests and limits.

### Example: Create LimitRange

**File: `limit-range.yaml`**

```yaml
apiVersion: v1
kind: LimitRange
metadata:
  name: container-limits
  namespace: dev-team
spec:
  limits:
    - type: Container
      default:
        cpu: "500m"
        memory: "512Mi"
      defaultRequest:
        cpu: "250m"
        memory: "256Mi"
      min:
        cpu: "100m"
        memory: "128Mi"
      max:
        cpu: "1"
        memory: "1Gi"
```

Apply:

```bash
kubectl apply -f limit-range.yaml
```

Verify:

```bash
kubectl get limitrange -n dev-team
kubectl describe limitrange container-limits -n dev-team
```

### Understanding the Configuration

| Field | Meaning |
|---|---|
| `default` | Default container limits |
| `defaultRequest` | Default container requests |
| `min` | Minimum allowed resources |
| `max` | Maximum allowed resources |

### Test the Defaults

Create a Pod without resource settings.

**File: `nginx-default.yaml`**

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: nginx-default
  namespace: dev-team
spec:
  containers:
    - name: nginx
      image: nginx
```

Apply:

```bash
kubectl apply -f nginx-default.yaml
```

Inspect:

```bash
kubectl describe pod nginx-default -n dev-team
```

The LimitRange admission mechanism applies the configured default request and limit values.

**Important:**

- LimitRange applies within a namespace.
- ResourceQuota controls aggregate namespace consumption.
- LimitRange controls individual resource constraints and defaults.
- Existing Pods are not automatically modified when a LimitRange is created or updated.

---

## 9. ResourceQuota vs LimitRange

| ResourceQuota | LimitRange |
|---|---|
| Controls total namespace consumption | Controls individual resource constraints |
| Applies aggregate limits | Applies minimum, maximum and defaults |
| Can restrict Pod count | Can set default CPU and memory |
| Prevents excessive namespace usage | Prevents oversized or undersized individual resources |

**Easy way to remember:**

- ResourceQuota = How much can the namespace consume?
- LimitRange = How much can an individual resource request or use?

---

## 10. Monitor Resource Usage

Kubernetes provides `kubectl top` to display current CPU and memory usage.

It requires the Metrics API to be available, commonly provided by Metrics Server.

### Check Node Usage

```bash
kubectl top nodes
```

### Check Pod Usage

```bash
kubectl top pods
```

### Check Usage in a Namespace

```bash
kubectl top pods -n dev-team
```

### Display Container-Level Usage

```bash
kubectl top pods --containers -n dev-team
```

**Important:** `kubectl top` shows current observed usage, not the configured requests or limits.

To inspect configured resources:

```bash
kubectl describe pod nginx-default -n dev-team
```

---

## 11. Important Troubleshooting

### A. Pod Stuck in Pending

Possible reason: No node has enough allocatable resources to satisfy the Pod's requests.

Check:

```bash
kubectl describe pod <pod-name>
kubectl describe nodes
```

Look for scheduling events such as:

```text
Insufficient cpu
Insufficient memory
```

### B. Container OOMKilled

A container may be terminated because it exceeded its memory limit.

Check:

```bash
kubectl describe pod <pod-name>
```

Look for:

```text
Reason: OOMKilled
```

### C. CPU Throttling

A container may experience CPU throttling when it tries to use more CPU than its configured limit.

Inspect resource configuration:

```bash
kubectl describe pod <pod-name>
```

For detailed CPU throttling metrics, use container or node monitoring tools.

### D. ResourceQuota Exceeded

Check:

```bash
kubectl describe resourcequota -n dev-team
```

Look for quota usage and exceeded resource errors.

### E. LimitRange Constraint Violation

Check:

```bash
kubectl describe limitrange -n dev-team
```

Ensure the Pod's resource settings satisfy the configured minimum and maximum values.

---

## 12. Important Commands – Quick Reference

| Command | Purpose |
|---|---|
| `kubectl describe pod <name>` | Inspect Pod resource configuration and events |
| `kubectl top nodes` | Display node resource usage |
| `kubectl top pods` | Display Pod resource usage |
| `kubectl top pods --containers` | Display container resource usage |
| `kubectl get resourcequota -A` | List ResourceQuotas |
| `kubectl describe resourcequota <name>` | Inspect quota usage |
| `kubectl get limitrange -A` | List LimitRanges |
| `kubectl describe limitrange <name>` | Inspect resource constraints |
| `kubectl get pod <name> -o yaml` | Inspect complete Pod specification |

---

## 13. Quick Revision – CKA

- Requests are used by the scheduler when placing Pods.
- Limits control maximum CPU and memory usage.
- CPU limit violations cause throttling.
- Memory limit violations can result in OOMKilled.
- Guaranteed, Burstable, and BestEffort are the three QoS classes.
- Guaranteed requires CPU and memory requests to equal limits for every container.
- ResourceQuota restricts aggregate namespace resource consumption.
- LimitRange defines default, minimum, and maximum resource constraints.
- `kubectl top` displays current resource usage.
- Metrics Server commonly provides the Metrics API used by `kubectl top`.

---

## Official Documentation

- [Resource Management for Pods and Containers](https://kubernetes.io/docs/concepts/configuration/manage-resources-containers/)
- [Configure Quality of Service](https://kubernetes.io/docs/tasks/configure-pod-container/quality-service-pod/)
- [Resource Quotas](https://kubernetes.io/docs/concepts/policy/resource-quotas/)
- [Limit Ranges](https://kubernetes.io/docs/concepts/policy/limit-range/)
- [Metrics Server](https://github.com/kubernetes-sigs/metrics-server)
