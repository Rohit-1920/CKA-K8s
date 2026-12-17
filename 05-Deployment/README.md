# ☸️ Kubernetes Deployments

> **A Deployment manages stateless applications in Kubernetes.** It manages ReplicaSets and provides declarative updates, scaling, rolling updates, rollbacks and revision history.

---

## 1. What is a Deployment?

A Deployment is a Kubernetes resource used to manage application Pods.

- Maintains the desired number of Pod replicas.
- Creates and manages ReplicaSets.
- Automatically replaces Pods when they fail or are deleted.
- Supports scaling, rolling updates and rollbacks.
- Uses a declarative approach to manage application configurations.

**Example:** If you need three Nginx Pods running, a Deployment ensures that three replicas are maintained.

## 2. Why Do We Need Deployments?

| Without Deployments | With Deployments |
|---|---|
| Pods must be managed manually. | Automatically manages Pods through ReplicaSets. |
| Failed Pods need manual replacement. | Replaces failed Pods automatically. |
| Scaling requires manual Pod creation. | Easily scales replicas. |
| Application updates are difficult to manage. | Supports rolling updates. |
| Rollbacks require manual changes. | Supports revision history and rollbacks. |

## 3. How Deployments Work

A Deployment does not directly manage Pods. It manages ReplicaSets, which manage Pods.

**Working:**

1. You create a Deployment using a YAML file or command.
2. The API Server stores the Deployment configuration.
3. The Deployment Controller creates a ReplicaSet.
4. The ReplicaSet creates the required Pods.
5. If a Pod fails or is deleted, the ReplicaSet creates a replacement.
6. When the Pod template changes, the Deployment creates a new ReplicaSet and manages the update.

**Architecture:**

```text
              Deployment
                   |
                   v
              ReplicaSet
                   |
          -------------------
          |        |        |
          v        v        v
        Pod 1    Pod 2    Pod 3
```

<badge color="success">Key Point</badge> Deployment → ReplicaSet → Pods.

## 4. Why Deployment Over ReplicaSet?

A ReplicaSet ensures that the desired number of Pods are running. However, it does not provide the complete application update and rollback management needed in production.

A Deployment manages ReplicaSets and provides additional capabilities.

### ReplicaSet vs Deployment

| ReplicaSet | Deployment |
|---|---|
| Maintains the desired number of Pods. | Manages ReplicaSets and Pods. |
| Supports scaling. | Supports scaling. |
| Does not manage rolling updates between application versions. | Supports rolling updates. |
| Does not provide Deployment revision history and rollback commands. | Maintains revision history and supports rollbacks. |
| Requires manual management when changing versions. | Automatically manages ReplicaSets during updates. |

### Example: Updating an Application

Suppose you are running three Nginx Pods using version `1.27` and want to update to `1.28`.

**If you use a ReplicaSet directly:**

- You need to manage the transition between old and new Pods yourself.
- Changing the ReplicaSet's Pod template does not automatically replace its existing Pods.
- You need to handle the update process manually.

**If you use a Deployment:**

1. Update the container image.
2. Deployment creates a new ReplicaSet.
3. New Pods are gradually created.
4. Old Pods are gradually removed.
5. Previous ReplicaSets are retained for possible rollback.

<badge color="success">Remember</badge> Use Deployments for managing stateless applications. ReplicaSets are generally managed by Deployments rather than created directly.

## 5. Creating a Deployment

Deployments can be created using imperative commands or declarative YAML files.

### Imperative Method

```bash
kubectl create deployment nginx --image=nginx
```
Creates a Deployment named `nginx` using the Nginx image.

```bash
kubectl create deployment nginx --image=nginx --replicas=3
```
Creates a Deployment with three replicas.

### Declarative Method

Create a file named `deployment.yaml`.

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx-deployment
spec:
  replicas: 3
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
          ports:
            - containerPort: 80
```

Apply the configuration:

```bash
kubectl apply -f deployment.yaml
```
Creates or updates the Deployment using the YAML file.

```bash
kubectl get deployments
```
Displays Deployments in the current namespace.

## 6. Deployment YAML Structure

Important fields in a Deployment manifest:

| Field | Description |
|---|---|
| `apiVersion` | API version (`apps/v1`) |
| `kind` | Resource type (`Deployment`) |
| `metadata` | Deployment name and metadata |
| `spec` | Deployment configuration |
| `replicas` | Desired number of Pods |
| `selector` | Identifies the Pods managed by the Deployment |
| `template` | Pod template used to create Pods |
| `strategy` | Defines how updates are performed |
| `revisionHistoryLimit` | Number of old ReplicaSets retained for rollback |
| `minReadySeconds` | Time a Pod must be ready before being considered available |

### Important: Selector and Labels

The Deployment selector must match the labels in the Pod template.

```yaml
selector:
  matchLabels:
    app: nginx

template:
  metadata:
    labels:
      app: nginx
```

> **Remember:** The selector identifies which Pods belong to the Deployment. In `apps/v1`, the selector is required and immutable after creation.

## 7. Scaling Deployments

Scaling means increasing or decreasing the number of Pod replicas.

### Imperative Scaling

```bash
kubectl scale deployment nginx-deployment --replicas=5
```
Scales the Deployment to five replicas.

```bash
kubectl scale deployment nginx-deployment --replicas=2
```
Scales the Deployment down to two replicas.

### Declarative Scaling

Update the replica count in `deployment.yaml`:

```yaml
spec:
  replicas: 5
```

Apply the updated configuration:

```bash
kubectl apply -f deployment.yaml
```
Updates the Deployment to maintain five replicas.

**Verify scaling:**

```bash
kubectl get deployments
```
Displays the desired, current and available replica counts.

```bash
kubectl get pods
```
Displays the Pods created by the Deployment.

## 8. Rolling Updates

A Rolling Update gradually replaces old Pods with new Pods without taking the application completely offline, provided enough replicas remain available.

**Working:**

1. Update the container image in the Deployment.
2. The Deployment creates a new ReplicaSet.
3. New Pods are gradually created.
4. Old Pods are gradually terminated.
5. The update continues until the desired state is reached.

**Example:**

```bash
kubectl set image deployment/nginx-deployment nginx=nginx:1.28
```
Updates the Nginx container image in the Deployment.

```bash
kubectl rollout status deployment/nginx-deployment
```
Checks whether the rolling update has completed successfully.

```bash
kubectl get rs
```
Displays the old and new ReplicaSets.

### Rolling Update Strategy

Kubernetes uses the RollingUpdate strategy by default.

Two important parameters:

| Parameter | Description |
|---|---|
| `maxSurge` | Maximum number of extra Pods that can be created during an update. |
| `maxUnavailable` | Maximum number of Pods that can be unavailable during an update. |

**Example YAML:**

```yaml
spec:
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1
      maxUnavailable: 1
```

- `maxSurge: 1` allows one extra Pod above the desired replica count.
- `maxUnavailable: 1` allows one Pod to be unavailable during the update.

## 9. Deployment Strategies

Kubernetes Deployments support two update strategies.

### RollingUpdate

- Default Deployment strategy.
- Gradually replaces old Pods with new Pods.
- Allows the application to remain available during updates, provided enough replicas remain ready.

### Recreate

- Terminates all existing Pods before creating new Pods.
- Causes application downtime during the transition.
- Useful when old and new versions cannot run simultaneously.

**YAML Example:**

```yaml
spec:
  strategy:
    type: Recreate
```

### Comparison

| RollingUpdate | Recreate |
|---|---|
| Gradually replaces Pods | Deletes old Pods first |
| Usually avoids downtime | Causes downtime |
| Default strategy | Must be configured |
| Supports gradual updates | Creates the new version after removing the old one |

## 10. Rollbacks and Deployment Revisions

A Deployment creates a new revision when its Pod template changes, such as when the container image is updated.

If an update causes problems, you can roll back to a previous revision.

### Check Rollout History

```bash
kubectl rollout history deployment/nginx-deployment
```
Displays the revision history of the Deployment.

```bash
kubectl rollout history deployment/nginx-deployment --revision=2
```
Displays details of a specific revision.

### Rollback

```bash
kubectl rollout undo deployment/nginx-deployment
```
Rolls back the Deployment to its previous revision.

```bash
kubectl rollout undo deployment/nginx-deployment --to-revision=2
```
Rolls back the Deployment to revision 2.

### Verify Rollback

```bash
kubectl rollout status deployment/nginx-deployment
```
Checks whether the rollback has completed.

```bash
kubectl get rs
```
Displays the ReplicaSets associated with the Deployment.

<badge color="info">Important</badge> Rollbacks restore the previous Pod template. Changes to external resources, such as ConfigMaps or Secrets, are not automatically reversed.

## 11. Pause and Resume Deployments

You can pause a Deployment to stop processing further changes to its Pod template temporarily.

### Pause

```bash
kubectl rollout pause deployment/nginx-deployment
```
Pauses the Deployment rollout.

### Resume

```bash
kubectl rollout resume deployment/nginx-deployment
```
Resumes the Deployment rollout and processes pending changes.

### Check Status

```bash
kubectl rollout status deployment/nginx-deployment
```
Checks the rollout status.

## 12. Important kubectl Commands

### View Deployments

| Command | Description |
|---|---|
| `kubectl get deployments` | Lists Deployments in the current namespace. |
| `kubectl get deploy` | Short form of `get deployments`. |
| `kubectl get deploy -o wide` | Displays additional Deployment information. |
| `kubectl get deploy -A` | Lists Deployments across all namespaces. |
| `kubectl describe deploy <name>` | Displays detailed Deployment information. |
| `kubectl get deploy <name> -o yaml` | Displays Deployment configuration in YAML. |

### Manage Deployments

```bash
kubectl apply -f deployment.yaml
```
Creates or updates a Deployment.

```bash
kubectl delete deployment nginx-deployment
```
Deletes a Deployment and its managed resources.

```bash
kubectl edit deployment nginx-deployment
```
Opens the Deployment configuration for editing.

```bash
kubectl set image deployment/nginx-deployment nginx=nginx:1.28
```
Updates the container image.

```bash
kubectl scale deployment nginx-deployment --replicas=4
```
Changes the desired number of replicas to four.

### Rollout Commands

| Command | Description |
|---|---|
| `kubectl rollout status deployment/<name>` | Checks rollout status. |
| `kubectl rollout history deployment/<name>` | Displays revision history. |
| `kubectl rollout undo deployment/<name>` | Rolls back to the previous revision. |
| `kubectl rollout restart deployment/<name>` | Restarts Pods managed by the Deployment. |
| `kubectl rollout pause deployment/<name>` | Pauses the rollout. |
| `kubectl rollout resume deployment/<name>` | Resumes a paused rollout. |

## 13. Deployment Troubleshooting

| Problem | Possible Cause | What to Check |
|---|---|---|
| Deployment has fewer replicas | Pods cannot be scheduled or started | Check Pod status and events |
| ImagePullBackOff | Incorrect image name or registry access issue | Check Pod events and image |
| CrashLoopBackOff | Application repeatedly crashes | Check container logs |
| Rollout stuck | New Pods are not becoming available | Check readiness probes and Pod events |
| Pods not created | Incorrect selector or Pod template configuration | Describe the Deployment |
| Deployment unavailable | Pods are not ready | Check Pod status and application health |

### Important Troubleshooting Commands

```bash
kubectl get deployments
```
Checks Deployment replica and availability status.

```bash
kubectl describe deployment nginx-deployment
```
Displays Deployment details and events.

```bash
kubectl get rs
```
Checks ReplicaSets managed by Deployments.

```bash
kubectl get pods -o wide
```
Checks Pod status and the nodes where Pods are running.

```bash
kubectl describe pod <pod-name>
```
Displays Pod details and scheduling or container events.

```bash
kubectl logs <pod-name>
```
Displays container logs.

```bash
kubectl rollout status deployment/nginx-deployment
```
Checks whether the Deployment rollout is progressing.

```bash
kubectl get events --sort-by=.metadata.creationTimestamp
```
Displays cluster events in chronological order.

---

## ⚡ Quick Revision

| Concept | Remember |
|---|---|
| Deployment | Manages ReplicaSets and application Pods |
| ReplicaSet | Maintains the desired number of Pods |
| Deployment over ReplicaSet | Provides rolling updates, revisions and rollbacks |
| Pod Template | Defines how Pods are created |
| Selector | Identifies Pods managed by the Deployment |
| Scaling | Changes the number of replicas |
| RollingUpdate | Gradually replaces old Pods |
| Recreate | Deletes old Pods before creating new ones |
| `maxSurge` | Maximum extra Pods during an update |
| `maxUnavailable` | Maximum unavailable Pods during an update |
| Rollback | Returns to a previous Deployment revision |
| Pause | Temporarily pauses rollout processing |
| Resume | Continues a paused rollout |

## 📚 Official Documentation

- [Kubernetes Deployments](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/)
- [ReplicaSets](https://kubernetes.io/docs/concepts/workloads/controllers/replicaset/)
- [Updating a Deployment](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/#updating-a-deployment)
- [Rolling Back a Deployment](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/#rolling-back-a-deployment)
- [Scaling a Deployment](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/#scaling-a-deployment)
