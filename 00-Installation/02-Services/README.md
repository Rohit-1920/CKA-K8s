# ☸️ Kubernetes Services

> **A Kubernetes Service provides a stable network endpoint to access a group of Pods.** It allows applications to communicate with Pods without depending on their changing IP addresses.

---

## 1. What is a Service?

- Pods are created and destroyed dynamically.
- Every Pod gets its own IP address, which can change when the Pod is recreated.
- A Service provides a **stable IP address and DNS name** to access a group of Pods.
- It uses **labels and selectors** to identify the Pods that receive traffic.

**Example:** If three application Pods are running, a Service can provide a single endpoint to access all three.

## 2. Why Do We Need Services?

| Without Services | With Services |
|---|---|
| Pod IP addresses can change. | Provides a stable IP address and DNS name. |
| Applications must track individual Pod IPs. | Distributes traffic across selected Pods. |
| Communication becomes difficult to manage. | Enables easy communication between applications. |
| Applications depend on individual Pods. | Decouples communication from Pod lifecycles. |

## 3. How Services Work

1. A Service is created through the API Server.
2. Kubernetes identifies matching Pods using label selectors.
3. Endpoints maintain information about the selected Pod IP addresses and ports.
4. kube-proxy or another Service networking implementation handles traffic routing.
5. Traffic sent to the Service is forwarded to an available backend Pod.

**Architecture:**

```text
                  Client
                    |
                    v
             Service (Port 80)
                    |
          ---------------------
          |         |         |
          v         v         v
        Pod 1     Pod 2     Pod 3
       :8080     :8080     :8080
```

<text> <badge color="success">Key Point</badge> A Service provides a stable endpoint while the backend Pods can change.</text>

## 4. Types of Services

Kubernetes provides four main Service types.

### ClusterIP

<badge color="success">Default Type</badge>

- Exposes the Service inside the cluster.
- Accessible by other Pods within the cluster.
- Not directly accessible from outside the cluster.

```yaml
apiVersion: v1
kind: Service
metadata:
  name: nginx-service
spec:
  type: ClusterIP
  selector:
    app: nginx
  ports:
    - port: 80
      targetPort: 8080
```

### NodePort

- Exposes the Service on a port across the cluster nodes.
- Accessible from outside the cluster using `NodeIP:NodePort`.
- NodePort range is `30000-32767` by default.
- Also creates a ClusterIP Service.

```yaml
apiVersion: v1
kind: Service
metadata:
  name: nginx-service
spec:
  type: NodePort
  selector:
    app: nginx
  ports:
    - port: 80
      targetPort: 8080
      nodePort: 30080
```

**Access:** `http://<NodeIP>:30080`

### LoadBalancer

- Exposes the Service externally through a cloud provider's load balancer integration.
- Commonly used in AWS, Azure and GCP.
- In the standard implementation, also creates NodePort and ClusterIP Services.
- Requires a supported load balancer implementation.

```yaml
apiVersion: v1
kind: Service
metadata:
  name: nginx-service
spec:
  type: LoadBalancer
  selector:
    app: nginx
  ports:
    - port: 80
      targetPort: 8080
```

### ExternalName

- Maps a Service to an external DNS name.
- Uses a DNS CNAME record.
- Does not proxy traffic to Pods.
- Does not use selectors.

```yaml
apiVersion: v1
kind: Service
metadata:
  name: external-service
spec:
  type: ExternalName
  externalName: example.com
```

### Service Types at a Glance

| Type | Accessibility | Main Purpose |
|---|---|---|
| ClusterIP | Inside cluster | Internal communication |
| NodePort | Outside through node IP and port | External access |
| LoadBalancer | Outside through load balancer | External access in cloud |
| ExternalName | DNS mapping | External service discovery |

## 5. Service YAML Structure

Important fields in a Service manifest:

| Field | Description |
|---|---|
| `apiVersion` | Kubernetes API version (`v1`) |
| `kind` | Resource type (`Service`) |
| `metadata` | Service name and metadata |
| `spec` | Service configuration |
| `type` | Service type |
| `selector` | Identifies matching Pods |
| `ports` | Defines Service and backend ports |
| `port` | Port exposed by the Service |
| `targetPort` | Port on the backend Pod |
| `nodePort` | Port exposed on cluster nodes |

### Difference Between port, targetPort and nodePort

Consider a NodePort Service:

```yaml
ports:
  - port: 80
    targetPort: 8080
    nodePort: 30080
```

| Field | Value | Meaning |
|---|---:|---|
| `port` | 80 | Service port |
| `targetPort` | 8080 | Application port inside the Pod |
| `nodePort` | 30080 | Port exposed on each node |

**Traffic Flow:**

```text
Client
  |
  | NodeIP:30080
  v
NodePort: 30080
  |
  v
Service: 80
  |
  v
Pod: 8080
```

> **Remember:** `targetPort` defaults to the value of `port` if it is not specified.

## 6. Selectors and Endpoints

### Selectors

- Services use label selectors to identify backend Pods.
- The selector must match the labels on the Pods.
- If no Pods match the selector, the Service will not have usable backend endpoints.

**Example Pod labels:**

```yaml
metadata:
  labels:
    app: nginx
```

**Matching Service selector:**

```yaml
selector:
  app: nginx
```

The Service selects Pods with the matching label.

### Endpoints

- Endpoints represent the IP addresses and ports of backend Pods.
- Kubernetes maintains endpoint information for selector-based Services.
- They help Kubernetes route traffic to the correct Pods.

**Important Commands:**

```bash
kubectl get endpoints
```
Lists Endpoints for all Services in the current namespace.

```bash
kubectl get endpoints <service-name>
```
Displays backend IP addresses and ports for a specific Service.

```bash
kubectl describe endpoints <service-name>
```
Shows detailed endpoint information.

## 7. Headless Services

A Headless Service does not allocate a ClusterIP.

- Created by setting `clusterIP: None`.
- DNS returns individual Pod IP addresses instead of a single Service IP.
- Useful when applications need to discover and communicate with individual Pods.
- Commonly used with StatefulSets.

**YAML Example:**

```yaml
apiVersion: v1
kind: Service
metadata:
  name: nginx-headless
spec:
  clusterIP: None
  selector:
    app: nginx
  ports:
    - port: 80
      targetPort: 8080
```

### Normal Service vs Headless Service

| Normal Service | Headless Service |
|---|---|
| Gets a ClusterIP | No ClusterIP |
| Provides a stable Service IP | DNS returns Pod IPs |
| Provides access through Service IP | Enables direct Pod discovery |

## 8. Service Discovery and DNS

Kubernetes provides DNS-based Service discovery through its cluster DNS system, commonly **CoreDNS**.

Every Service gets a DNS name.

**DNS Format:**

```text
<service-name>.<namespace>.svc.cluster.local
```

**Example:**

```text
nginx-service.default.svc.cluster.local
```

- Pods in the same namespace can access a Service using just its name.
- Pods in different namespaces can use the Service name with its namespace.
- DNS allows applications to communicate without knowing Service IP addresses.

**Important Commands:**

```bash
nslookup nginx-service
```
Resolves the Service DNS name.

```bash
curl http://nginx-service
```
Sends an HTTP request to the Service.

```bash
curl http://nginx-service.default
```
Accesses the Service using its name and namespace.

## 9. Important kubectl Commands

### View Services

| Command | Description |
|---|---|
| `kubectl get services` | Lists Services in the current namespace. |
| `kubectl get svc` | Short form of `get services`. |
| `kubectl get svc -o wide` | Displays additional Service information. |
| `kubectl get svc -n <namespace>` | Lists Services in a specific namespace. |
| `kubectl get svc -A` | Lists Services across all namespaces. |
| `kubectl describe svc <service-name>` | Displays detailed Service information. |
| `kubectl get svc <service-name> -o yaml` | Displays Service configuration in YAML. |

### Create and Delete Services

```bash
kubectl expose pod nginx --port=80 --target-port=8080
```
Creates a ClusterIP Service exposing a Pod.

```bash
kubectl expose deployment nginx --port=80 --target-port=8080
```
Creates a Service for a Deployment.

```bash
kubectl apply -f service.yaml
```
Creates or updates a Service using a YAML file.

```bash
kubectl delete svc <service-name>
```
Deletes a Service.

**Create a NodePort Service imperatively:**

```bash
kubectl expose deployment nginx \
  --type=NodePort \
  --port=80 \
  --target-port=8080
```
Creates a NodePort Service for a Deployment.

### Inspect Endpoints

| Command | Description |
|---|---|
| `kubectl get endpoints` | Lists Endpoints in the current namespace. |
| `kubectl get endpoints <service-name>` | Shows backend endpoints for a Service. |
| `kubectl describe endpoints <service-name>` | Displays detailed endpoint information. |

### Test Service Connectivity

**Start a temporary BusyBox Pod:**

```bash
kubectl run test-pod --image=busybox:1.36 -it --rm --restart=Never -- sh
```
Creates a temporary Pod and opens its shell.

**Inside the container:**

```bash
nslookup nginx-service
```
Tests DNS resolution of the Service.

```bash
wget -qO- http://nginx-service
```
Sends an HTTP request to the Service and displays the response.

## 10. Service Troubleshooting

| Problem | Possible Cause | What to Check |
|---|---|---|
| No endpoints | Selector does not match Pod labels | Check Service selector and Pod labels |
| Connection refused | Wrong targetPort or application not listening | Check Pod ports and application |
| Service inaccessible | Incorrect Service configuration | Describe the Service |
| DNS resolution failure | CoreDNS issue or incorrect Service name | Check DNS and namespace |
| NodePort inaccessible | Firewall, network or node issue | Check NodePort and node connectivity |
| LoadBalancer pending | Load balancer integration unavailable or provisioning issue | Check Service events |

### Important Troubleshooting Commands

```bash
kubectl get svc
```
Checks whether the Service exists.

```bash
kubectl describe svc <service-name>
```
Checks Service configuration and events.

```bash
kubectl get pods --show-labels
```
Displays Pod labels to verify selector matching.

```bash
kubectl get endpoints <service-name>
```
Checks whether backend Pod endpoints are available.

```bash
kubectl get events --sort-by=.metadata.creationTimestamp
```
Displays cluster events in chronological order.

```bash
kubectl logs -n kube-system -l k8s-app=kube-dns
```
Checks CoreDNS logs when DNS resolution is failing.

---

## ⚡ Quick Revision

| Concept | Remember |
|---|---|
| Service | Stable endpoint for accessing Pods |
| ClusterIP | Default Service type |
| NodePort | Exposes Service on node ports |
| LoadBalancer | Exposes Service through an external load balancer |
| ExternalName | Maps Service to external DNS name |
| Selector | Matches Pods using labels |
| Endpoint | Backend Pod IP and port information |
| Headless Service | Service without ClusterIP |
| CoreDNS | Provides DNS-based Service discovery |
| `port` | Service port |
| `targetPort` | Backend Pod port |
| `nodePort` | Node-level exposed port |

## 📚 Official Documentation

- [Kubernetes Services](https://kubernetes.io/docs/concepts/services-networking/service/)
- [Service Types](https://kubernetes.io/docs/concepts/services-networking/service/#publishing-services-service-types)
- [DNS for Services and Pods](https://kubernetes.io/docs/concepts/services-networking/dns-pod-service/)
