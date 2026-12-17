# ☸️ Kubernetes ReplicationController

> A ReplicationController ensures that a specified number of identical Pods are running at all times.

---

## 1. What is a ReplicationController?

A **ReplicationController (RC)** is a Kubernetes controller that maintains the desired number of Pod replicas.

If a Pod is deleted or enters the `Failed` phase, the ReplicationController creates a replacement to maintain the desired count.

### Why do we need it?

Imagine an application requires 3 running Pod instances.

- If one Pod gets deleted, only 2 remain.
- The ReplicationController detects the missing Pod.
- It creates another Pod to maintain the desired count of 3.

**Key Point:** ReplicationController helps maintain application availability by keeping the required number of Pod replicas.

---

## 2. How ReplicationController Works

The ReplicationController continuously monitors the number of matching Pods and compares it with the desired replica count.

### Architecture

```text
          ReplicationController
             Replicas: 3
                  |
          Monitors Pod Count
                  |
        +---------+---------+
        |         |         |
      Pod 1     Pod 2     Pod 3
        |         |         |
      Running   Running   Running
```

If the actual number of Pods becomes lower than the desired count, the controller creates replacement Pods.

---

## 3. Create a ReplicationController

Create a file named `rc.yaml`.

### rc.yaml

```yaml
apiVersion: v1
kind: ReplicationController
metadata:
  name: nginx-rc
spec:
  replicas: 3
  selector:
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
| `metadata.name` | Name of the ReplicationController. |
| `replicas` | Desired number of Pods. |
| `selector` | Identifies Pods managed by the controller. |
| `template` | Defines how new Pods should be created. |
| `containers` | Defines the containers inside each Pod. |

**Important:** The selector must match the labels defined inside the Pod template.

### Create the ReplicationController

```bash
kubectl apply -f rc.yaml
```
Creates the ReplicationController using the YAML file.

```bash
kubectl get rc
```
Displays the available ReplicationControllers.

```bash
kubectl get pods
```
Displays the Pods created by the controller.

```bash
kubectl describe rc nginx-rc
```
Displays detailed information, including events and replica status.

---

## 4. Scaling ReplicationController

You can increase or decrease the number of Pods by changing the replica count.

### Scale Up

```bash
kubectl scale rc nginx-rc --replicas=5
```
Increases the desired number of Pods to 5.

### Scale Down

```bash
kubectl scale rc nginx-rc --replicas=2
```
Decreases the desired number of Pods to 2.

### Verify Scaling

```bash
kubectl get rc
```
Checks the desired and actual replica counts.

```bash
kubectl get pods
```
Checks the number of Pods currently present.

---

## 5. How ReplicationController Manages Pods

A ReplicationController uses its **selector** to identify the Pods it manages.

For example:

```yaml
selector:
  app: nginx
```

It manages Pods with the matching label:

```yaml
labels:
  app: nginx
```

### Pod Adoption

A ReplicationController can also adopt an existing Pod if:

- The Pod matches its selector.
- The Pod is not already controlled by another controller.

This means it does not always need to create every Pod itself.

**Key Point:** The selector determines which Pods belong to the ReplicationController.

---

## 6. What Happens When a Pod Is Deleted?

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

### Step 3: ReplicationController creates a replacement

The controller detects that only 2 matching Pods remain and creates a new Pod.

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
 Controller Detects Missing Pod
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
- If only a container inside a Pod crashes, the kubelet normally handles the container restart according to the Pod's restart policy. ReplicationController is responsible for maintaining the Pod count.

---

## 7. Important Commands

| Command | Purpose |
|---|---|
| `kubectl get rc` | Lists ReplicationControllers. |
| `kubectl describe rc nginx-rc` | Shows detailed controller information. |
| `kubectl get pods` | Lists Pods. |
| `kubectl get pods -l app=nginx` | Lists Pods matching the label. |
| `kubectl scale rc nginx-rc --replicas=5` | Scales the controller to 5 Pods. |
| `kubectl edit rc nginx-rc` | Edits the controller configuration. |
| `kubectl delete rc nginx-rc` | Deletes the controller and its dependent Pods. |

---

## 8. Troubleshooting

| Problem | What to Check |
|---|---|
| Pods are not created | Check the ReplicationController YAML and events. |
| Incorrect number of Pods | Verify the desired replica count. |
| Existing Pods are not managed | Check their labels and ownership. |
| Pods are not starting | Check Pod events and container logs. |

### Useful Commands

```bash
kubectl describe rc nginx-rc
```
Checks controller events and replica information.

```bash
kubectl describe pod <pod-name>
```
Checks Pod details and events.

```bash
kubectl logs <pod-name>
```
Displays container logs.

---

## 9. Quick Revision

| Concept | Remember |
|---|---|
| ReplicationController | Maintains the desired number of Pods. |
| Replicas | Number of Pods to maintain. |
| Selector | Identifies the Pods managed by the controller. |
| Template | Defines how replacement Pods are created. |
| Scaling | Changes the desired number of Pods. |
| Pod deletion | Controller creates a replacement Pod when required. |
| Pod adoption | Can adopt matching, unowned Pods. |

---

## 📚 Official Documentation

- [Kubernetes – ReplicationController](https://kubernetes.io/docs/concepts/workloads/controllers/replicationcontroller/)

