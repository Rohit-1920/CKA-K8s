# ☸️ Kubernetes Network Policies

> Learn how Kubernetes NetworkPolicies control communication between Pods, Namespaces, and external endpoints by defining allowed ingress and egress traffic.

---

## 1. What is a NetworkPolicy?

A **NetworkPolicy** is a Kubernetes resource used to control network traffic to and from Pods.

It defines:

- Which Pods can communicate with a particular Pod.
- Which Namespaces can access selected Pods.
- Which IP addresses or CIDR ranges are allowed.
- Which ports and protocols are permitted.
- Which outgoing connections a Pod can make.

NetworkPolicies act like firewall rules for Kubernetes Pods.

**Important:** NetworkPolicies are enforced by the network plugin (CNI). Not every CNI implementation supports NetworkPolicy enforcement.

---

## 2. Understanding Ingress and Egress

Before creating NetworkPolicies, understand the two directions of network traffic.

- **Ingress = Incoming traffic:** Traffic entering a Pod.
- **Egress = Outgoing traffic:** Traffic leaving a Pod.

### Example: Frontend communicating with Backend

```text
       Frontend Pod                  Backend Pod
      +------------+                +------------+
      |            |                |            |
      |   Egress   | -------------> |   Ingress  |
      |  (Sending) |                | (Receiving)|
      |            |                |            |
      +------------+                +------------+
```

The same connection has two perspectives:

| Pod | Traffic Direction |
|---|---|
| Frontend | Egress (sending request) |
| Backend | Ingress (receiving request) |

**Remember:**

- Ingress uses `from` to define allowed sources.
- Egress uses `to` to define allowed destinations.

For a connection between two isolated Pods, both the source Pod's Egress policy and destination Pod's Ingress policy must allow the traffic.

---

## 3. How NetworkPolicy Works

By default, Kubernetes allows Pod-to-Pod communication unless NetworkPolicies restrict it.

A NetworkPolicy selects Pods using labels and defines which traffic is allowed.

```text
             NetworkPolicy
                   |
                   |
             Pod Selector
                   |
                   v
             Backend Pod
                   |
          +--------+--------+
          |                 |
       Ingress            Egress
          |                 |
     Incoming Traffic   Outgoing Traffic
          |                 |
     Allowed Sources    Allowed Destinations
```

A NetworkPolicy does not directly assign firewall rules to a node. It describes the desired traffic rules, which the CNI plugin enforces.

---

## 4. Important NetworkPolicy Fields

| Field | Description |
|---|---|
| `podSelector` | Selects Pods to which the policy applies. |
| `policyTypes` | Defines whether the policy controls Ingress, Egress, or both. |
| `ingress` | Defines allowed incoming traffic. |
| `egress` | Defines allowed outgoing traffic. |
| `from` | Defines allowed sources for ingress. |
| `to` | Defines allowed destinations for egress. |
| `ports` | Defines allowed ports and protocols. |
| `namespaceSelector` | Selects Namespaces using labels. |
| `ipBlock` | Defines allowed IP ranges using CIDR notation. |

---

## 5. Creating a NetworkPolicy

NetworkPolicies use the `networking.k8s.io/v1` API version.

### Basic Structure

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: example-policy
  namespace: default
spec:
  podSelector:
    matchLabels:
      app: backend

  policyTypes:
    - Ingress

  ingress:
    - from:
        - podSelector:
            matchLabels:
              app: frontend
      ports:
        - protocol: TCP
          port: 8080
```

### Explanation

| Field | Meaning |
|---|---|
| `podSelector` | Selects backend Pods. |
| `policyTypes` | Applies ingress traffic restrictions. |
| `from` | Allows traffic from frontend Pods. |
| `protocol` | Allows TCP traffic. |
| `port` | Allows traffic on port 8080. |

This policy allows only selected frontend Pods to connect to selected backend Pods on TCP port 8080, subject to other applicable policies.

---

## 6. Ingress NetworkPolicy

An Ingress policy controls incoming traffic to selected Pods.

### Scenario

Allow frontend Pods to communicate with backend Pods on TCP port 8080.

```text
       Frontend Pod
       app: frontend
             |
             | TCP 8080
             v
       Backend Pod
       app: backend
             |
       Ingress Policy
       Allows Frontend
```

### Create Deployments

```bash
kubectl create deployment frontend --image=nginx

kubectl create deployment backend --image=nginx
```

### Label the Pods

```bash
kubectl label deployment frontend app=frontend --overwrite

kubectl label deployment backend app=backend --overwrite
```

### Create the NetworkPolicy

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: backend-ingress-policy
spec:
  podSelector:
    matchLabels:
      app: backend

  policyTypes:
    - Ingress

  ingress:
    - from:
        - podSelector:
            matchLabels:
              app: frontend
      ports:
        - protocol: TCP
          port: 80
```

Save as `backend-ingress.yaml`.

```bash
kubectl apply -f backend-ingress.yaml
```

**Result:** Only frontend Pods selected by the policy can initiate connections to backend Pods on TCP port 80, subject to other applicable policies.

---

## 7. Egress NetworkPolicy

An Egress policy controls outgoing traffic from selected Pods.

### Scenario

Allow frontend Pods to communicate with backend Pods on TCP port 80.

```text
       Frontend Pod
       app: frontend
             |
        Egress Policy
        Allows Backend
             |
             | TCP 80
             v
       Backend Pod
       app: backend
```

### Create the NetworkPolicy

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: frontend-egress-policy
spec:
  podSelector:
    matchLabels:
      app: frontend

  policyTypes:
    - Egress

  egress:
    - to:
        - podSelector:
            matchLabels:
              app: backend
      ports:
        - protocol: TCP
          port: 80
```

Save as `frontend-egress.yaml`.

```bash
kubectl apply -f frontend-egress.yaml
```

**Result:** Frontend Pods can initiate connections to backend Pods on TCP port 80, subject to other applicable policies.

---

## 8. Using NamespaceSelector

A `namespaceSelector` allows traffic from or to Pods in Namespaces matching specific labels.

### Example: Allow traffic from a Namespace

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-monitoring-namespace
spec:
  podSelector:
    matchLabels:
      app: backend

  policyTypes:
    - Ingress

  ingress:
    - from:
        - namespaceSelector:
            matchLabels:
              environment: monitoring
```

This allows ingress traffic from all Pods in Namespaces labeled `environment: monitoring`.

### Add a Label to a Namespace

```bash
kubectl label namespace monitoring environment=monitoring
```

### Verify Namespace Labels

```bash
kubectl get namespaces --show-labels
```

---

## 9. Combining PodSelector and NamespaceSelector

You can combine `podSelector` and `namespaceSelector` to select specific Pods within specific Namespaces.

### Example

Allow traffic only from Pods labeled `app: frontend` inside Namespaces labeled `environment: production`.

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-production-frontend
spec:
  podSelector:
    matchLabels:
      app: backend

  policyTypes:
    - Ingress

  ingress:
    - from:
        - namespaceSelector:
            matchLabels:
              environment: production
          podSelector:
            matchLabels:
              app: frontend
```

**Important:** When `namespaceSelector` and `podSelector` are placed inside the same list item, both conditions must match (AND).

### Understanding AND vs OR

**AND – Same list item**

```yaml
from:
  - namespaceSelector:
      matchLabels:
        environment: production
    podSelector:
      matchLabels:
        app: frontend
```

Both Namespace and Pod labels must match.

**OR – Separate list items**

```yaml
from:
  - namespaceSelector:
      matchLabels:
        environment: production

  - podSelector:
      matchLabels:
        app: frontend
```

Either condition can match.

---

## 10. Using IPBlock

`ipBlock` allows or denies traffic based on IP ranges.

It uses CIDR notation.

### Example: Allow traffic from a CIDR range

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-specific-ip
spec:
  podSelector:
    matchLabels:
      app: backend

  policyTypes:
    - Ingress

  ingress:
    - from:
        - ipBlock:
            cidr: 192.168.1.0/24
```

This allows ingress traffic from the specified IP range.

### Using Except

You can exclude specific CIDR ranges from an allowed IP block.

```yaml
from:
  - ipBlock:
      cidr: 192.168.1.0/24
      except:
        - 192.168.1.10/32
```

This allows traffic from the specified CIDR range except `192.168.1.10`.

**Note:** The source IP observed by the network plugin can depend on routing, NAT, and the CNI implementation.

---

## 11. Default Deny NetworkPolicies

A default-deny policy blocks a traffic direction for selected Pods unless another applicable NetworkPolicy allows that traffic.

### A. Default Deny Ingress

Blocks all incoming traffic to selected Pods.

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: default-deny-ingress
spec:
  podSelector: {}

  policyTypes:
    - Ingress
```

### B. Default Deny Egress

Blocks all outgoing traffic from selected Pods.

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: default-deny-egress
spec:
  podSelector: {}

  policyTypes:
    - Egress
```

### C. Default Deny Both

Blocks both incoming and outgoing traffic.

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: default-deny-all
spec:
  podSelector: {}

  policyTypes:
    - Ingress
    - Egress
```

**Important:** `podSelector: {}` selects all Pods in the Namespace where the policy is created.

---

## 12. Allow DNS Traffic

When you apply a default-deny Egress policy, DNS requests may also be blocked.

Pods typically need DNS access to resolve Kubernetes Service names.

### Example: Allow DNS to CoreDNS

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-dns
spec:
  podSelector: {}

  policyTypes:
    - Egress

  egress:
    - to:
        - namespaceSelector:
            matchLabels:
              kubernetes.io/metadata.name: kube-system
          podSelector:
            matchLabels:
              k8s-app: kube-dns
      ports:
        - protocol: UDP
          port: 53
        - protocol: TCP
          port: 53
```

This allows selected Pods to send DNS requests to CoreDNS over UDP and TCP port 53.

**Note:** CoreDNS labels can vary depending on the Kubernetes distribution. Verify the actual labels before applying this policy.

```bash
kubectl get pods -n kube-system --show-labels
```

---

## 13. Understanding Additive NetworkPolicies

NetworkPolicies are additive.

This means multiple NetworkPolicies selecting the same Pod combine their allowed traffic rules.

There is no explicit deny rule in the standard Kubernetes NetworkPolicy API.

### Example

Suppose two policies select the same backend Pod:

- Policy 1 allows traffic from frontend Pods.
- Policy 2 allows traffic from monitoring Pods.

The backend Pod can receive traffic from both frontend and monitoring Pods.

```text
             Backend Pod
                  |
          +-------+-------+
          |               |
       Policy 1         Policy 2
          |               |
       Frontend        Monitoring
          |               |
          +-------+-------+
                  |
           Allowed Traffic
```

**Remember:** An additional policy does not override an existing allow rule. Applicable policies contribute to the combined allowed traffic.

---

## 14. Important Rule: Both Ingress and Egress Must Allow Traffic

When both the source and destination Pods are isolated by NetworkPolicies, both directions must permit the connection.

### Example

Frontend sends a request to Backend.

```text
       Frontend Pod                  Backend Pod
      +------------+                +------------+
      |            |                |            |
      |   Egress   | -------------> |   Ingress  |
      |   ALLOW    |                |    ALLOW   |
      |            |                |            |
      +------------+                +------------+
```

For the connection to work:

1. Frontend's Egress policy must allow the connection.
2. Backend's Ingress policy must allow the connection.

If either side blocks the connection, communication fails.

**Important:** A Pod that is not isolated for a particular traffic direction allows traffic in that direction by default.

---

## 15. Three-Tier Application NetworkPolicy

Consider an application with three components:

- Frontend
- Backend
- Database

The desired communication is:

```text
             External Traffic
                    |
                    v
             +-------------+
             |  Frontend   |
             +-------------+
                    |
                    | TCP 8080
                    v
             +-------------+
             |   Backend   |
             +-------------+
                    |
                    | TCP 5432
                    v
             +-------------+
             |  Database   |
             +-------------+
```

### Required Communication

| Source | Destination | Port | Purpose |
|---|---|---:|---|
| External clients | Frontend | 80 | Web access |
| Frontend | Backend | 8080 | Application API |
| Backend | Database | 5432 | Database access |

### Step 1: Default Deny All

Apply a default-deny policy to isolate all Pods in the application Namespace.

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: default-deny-all
spec:
  podSelector: {}
  policyTypes:
    - Ingress
    - Egress
```

### Step 2: Allow Frontend Ingress

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: frontend-ingress
spec:
  podSelector:
    matchLabels:
      app: frontend

  policyTypes:
    - Ingress

  ingress:
    - ports:
        - protocol: TCP
          port: 80
```

This allows ingress traffic on TCP port 80 to frontend Pods from any source.

### Step 3: Allow Frontend to Backend

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: frontend-to-backend
spec:
  podSelector:
    matchLabels:
      app: frontend

  policyTypes:
    - Egress

  egress:
    - to:
        - podSelector:
            matchLabels:
              app: backend
      ports:
        - protocol: TCP
          port: 8080
```

### Step 4: Allow Backend Ingress from Frontend

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: backend-ingress
spec:
  podSelector:
    matchLabels:
      app: backend

  policyTypes:
    - Ingress

  ingress:
    - from:
        - podSelector:
            matchLabels:
              app: frontend
      ports:
        - protocol: TCP
          port: 8080
```

### Step 5: Allow Backend to Database

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: backend-to-database
spec:
  podSelector:
    matchLabels:
      app: backend

  policyTypes:
    - Egress

  egress:
    - to:
        - podSelector:
            matchLabels:
              app: database
      ports:
        - protocol: TCP
          port: 5432
```

### Step 6: Allow Database Ingress from Backend

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: database-ingress
spec:
  podSelector:
    matchLabels:
      app: database

  policyTypes:
    - Ingress

  ingress:
    - from:
        - podSelector:
            matchLabels:
              app: backend
      ports:
        - protocol: TCP
          port: 5432
```

**Note:** This example focuses on the application communication rules. With default-deny Egress, add DNS and any other required outbound rules. Return traffic for an allowed connection is handled as part of the connection by standard NetworkPolicy implementations.

---

## 16. NetworkPolicy Commands

### List NetworkPolicies

```bash
kubectl get networkpolicies
```

```bash
kubectl get netpol
```

### Describe a NetworkPolicy

```bash
kubectl describe networkpolicy backend-ingress-policy
```

### Get NetworkPolicy YAML

```bash
kubectl get networkpolicy backend-ingress-policy -o yaml
```

### Create a NetworkPolicy

```bash
kubectl apply -f network-policy.yaml
```

### Delete a NetworkPolicy

```bash
kubectl delete networkpolicy backend-ingress-policy
```

### List Pods with Labels

```bash
kubectl get pods --show-labels
```

### Get Namespaces with Labels

```bash
kubectl get namespaces --show-labels
```

---

## 17. Testing NetworkPolicies

You can use temporary Pods to test network connectivity.

### Create a Test Pod

```bash
kubectl run test-pod --image=busybox:1.36 --restart=Never -- sleep 3600
```

### Test DNS Resolution

```bash
kubectl exec test-pod -- nslookup kubernetes.default
```

### Test Connectivity

```bash
kubectl exec test-pod -- wget -qO- --timeout=3 http://backend
```

The test depends on the target Service, application, and port being configured.

### Delete the Test Pod

```bash
kubectl delete pod test-pod
```

**Important:** A failed connection does not always mean NetworkPolicy blocked it. Check DNS, Service selectors, endpoints, Pod readiness, application ports, and CNI enforcement.

---

## 18. Troubleshooting NetworkPolicies

| Problem | Possible Cause | What to Check |
|---|---|---|
| Pod cannot connect to another Pod | Ingress or Egress policy blocks traffic | Inspect applicable policies |
| DNS resolution fails | Egress DNS traffic is blocked | Allow DNS to CoreDNS |
| Policy has no effect | CNI does not support NetworkPolicy | Verify CNI capabilities |
| Traffic from a Namespace is blocked | Namespace labels do not match | Check `kubectl get ns --show-labels` |
| Traffic from a Pod is blocked | Pod labels do not match | Check `kubectl get pods --show-labels` |
| Application connection fails | Wrong port or protocol | Verify application listening port |
| Service cannot reach backend | Service selectors or endpoints are incorrect | Check Service and EndpointSlices |

### Useful Diagnostic Commands

```bash
kubectl get netpol -A
```

```bash
kubectl describe netpol <policy-name>
```

```bash
kubectl get pods -o wide
```

```bash
kubectl get svc
```

```bash
kubectl get endpointslices
```

---

## 19. Quick Revision

| Concept | Remember |
|---|---|
| NetworkPolicy | Controls Pod network traffic |
| Ingress | Incoming traffic to a Pod |
| Egress | Outgoing traffic from a Pod |
| `podSelector` | Selects Pods protected by the policy |
| `from` | Allowed ingress sources |
| `to` | Allowed egress destinations |
| `namespaceSelector` | Selects Namespaces using labels |
| `ipBlock` | Allows traffic from or to CIDR ranges |
| Default Deny Ingress | Blocks incoming traffic |
| Default Deny Egress | Blocks outgoing traffic |
| Default Deny All | Blocks both directions |
| Additive Policies | Allowed traffic is the union of applicable rules |
| CNI | Enforces NetworkPolicies |
| Both-Sides Rule | Isolated source Egress and destination Ingress must allow the connection |

---

## 20. Official Documentation

- [Kubernetes – Network Policies](https://kubernetes.io/docs/concepts/services-networking/network-policies/)
- [Kubernetes – NetworkPolicy API Reference](https://kubernetes.io/docs/reference/kubernetes-api/networking/network-policy-v1/)
- [Kubernetes – Cluster Networking](https://kubernetes.io/docs/concepts/cluster-administration/networking/)
