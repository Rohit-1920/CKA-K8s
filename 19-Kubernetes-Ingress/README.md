# ☸️ Kubernetes Ingress

> Kubernetes Ingress manages external HTTP and HTTPS access to Services inside a cluster. It allows you to expose multiple applications through a single entry point using host-based and path-based routing.

---

## 1. What is Ingress?

Imagine you are running multiple applications inside a Kubernetes cluster:

- `frontend-service`
- `backend-service`
- `payment-service`

You want users to access these applications from outside the cluster.

You could expose every application using a separate LoadBalancer Service, but this may require multiple load balancers and increase infrastructure costs.

**Ingress solves this by providing an HTTP/HTTPS entry point that routes traffic to different Services based on rules.**

### Without Ingress

```text
                    Internet
                       |
          +------------+------------+
          |            |            |
       LoadBalancer LoadBalancer LoadBalancer
          |            |            |
       Frontend     Backend      Payment
       Service      Service      Service
```

### With Ingress

```text
                    Internet
                       |
                External Load Balancer
                       |
               Ingress Controller
                       |
                Ingress Resource
                 /      |      \
                /       |       \
          Frontend   Backend   Payment
          Service    Service   Service
```

**Remember:** Ingress provides HTTP/HTTPS routing rules. It does not handle traffic by itself; an Ingress Controller implements those rules.

---

## 2. Ingress Resource vs Ingress Controller

These are two different components.

| Component | Responsibility |
|---|---|
| Ingress Resource | Defines routing rules |
| Ingress Controller | Implements those rules and routes traffic |
| Service | Provides a stable endpoint to access Pods |

### 2.1 Ingress Resource

An Ingress Resource is a Kubernetes API object that defines how external HTTP/HTTPS traffic should reach Services.

It can define:

- Host-based routing
- Path-based routing
- TLS configuration
- Default backend behavior

Example:

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: app-ingress
spec:
  rules:
    - host: example.com
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: frontend-service
                port:
                  number: 80
```

This rule tells the Ingress Controller to route requests for `example.com/` to `frontend-service` on port `80`.

### 2.2 Ingress Controller

An Ingress Controller watches Ingress resources and configures a data-plane proxy or load balancer to implement their routing rules.

Examples include:

- NGINX-based Ingress Controllers
- Traefik
- HAProxy
- AWS Load Balancer Controller

**Important:** Creating an Ingress Resource without an appropriate Ingress Controller does not automatically expose your application.

---

## 3. How Ingress Works

Consider a user accessing:

```text
https://example.com/api
```

The traffic flow is:

1. DNS resolves `example.com` to the external load balancer address.
2. The request reaches the load balancer.
3. Traffic is forwarded to the Ingress Controller.
4. The controller evaluates the configured Ingress rules.
5. The matching rule forwards the request to `backend-service`.
6. The Service forwards traffic to one of its backend Pods.

```text
User
 |
 | https://example.com/api
 |
DNS
 |
External Load Balancer
 |
Ingress Controller
 |
Ingress Routing Rules
 |
backend-service
 |
Backend Pod
```

**Remember:** Ingress routes traffic to Services, not directly to Pods.

---

## 4. Install an Ingress Controller

Kubernetes does not provide an Ingress Controller by default. You must install one that is compatible with your cluster.

The installation method depends on your cluster environment.

For example:
- Local Kubernetes clusters can use a compatible controller installation.
- Amazon EKS can use the AWS Load Balancer Controller to provision and manage AWS Application Load Balancers for Ingress resources.

Official documentation:

- [Kubernetes Ingress Controllers](https://kubernetes.io/docs/concepts/services-networking/ingress-controllers/)
- [AWS Load Balancer Controller](https://kubernetes-sigs.github.io/aws-load-balancer-controller/)

Check whether a controller is running:

```bash
kubectl get pods -A
```

Check available IngressClasses:

```bash
kubectl get ingressclass
```

**Important:** Installing an Ingress Controller and creating an Ingress Resource are separate tasks.

---

## 5. Deploy an Application for Ingress

Before creating an Ingress Resource, we need an application and a Service.

Let's deploy two applications:

- Frontend application
- Backend application

Each application will have a Deployment and a ClusterIP Service.

### 5.1 Understand the Architecture

First, understand how the Kubernetes resources connect.

```text
                       Internet
                          |
                   External Load Balancer
                          |
                  Ingress Controller
                          |
                   Ingress Resource
                    /           \
              /                  \
       frontend-service       backend-service
            |                       |
       Service selects         Service selects
            |                       |
       Frontend Pods           Backend Pods
        (2 replicas)            (2 replicas)
```

**Understand the responsibility of each resource:**

| Resource | Responsibility |
|---|---|
| Deployment | Creates and maintains the required number of Pods |
| Pods | Run the application containers |
| Service | Provides a stable endpoint and selects matching Pods |
| Ingress | Defines how external HTTP/HTTPS requests reach Services |
| Ingress Controller | Implements the Ingress routing rules |

**Important:** The Deployment does not expose the application externally. The Service provides internal access, and Ingress defines external HTTP/HTTPS routing.

### 5.2 Create Frontend Deployment

Create `frontend.yaml`:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: frontend
spec:
  replicas: 2
  selector:
    matchLabels:
      app: frontend
  template:
    metadata:
      labels:
        app: frontend
    spec:
      containers:
        - name: frontend
          image: hashicorp/http-echo:1.0.0
          args:
            - "-text=Frontend Application"
          ports:
            - containerPort: 5678
```

This Deployment creates two frontend Pods.

### 5.3 Create Backend Deployment

Create `backend.yaml`:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: backend
spec:
  replicas: 2
  selector:
    matchLabels:
      app: backend
  template:
    metadata:
      labels:
        app: backend
    spec:
      containers:
        - name: backend
          image: hashicorp/http-echo:1.0.0
          args:
            - "-text=Backend Application"
          ports:
            - containerPort: 5678
```

This Deployment creates two backend Pods.

### 5.4 Create Frontend Service

Create `frontend-service.yaml`:

```yaml
apiVersion: v1
kind: Service
metadata:
  name: frontend-service
spec:
  type: ClusterIP
  selector:
    app: frontend
  ports:
    - port: 80
      targetPort: 5678
```

The Service selects Pods with the label `app: frontend`.

- `port: 80` is the Service port.
- `targetPort: 5678` is the application container port.

### 5.5 Create Backend Service

Create `backend-service.yaml`:

```yaml
apiVersion: v1
kind: Service
metadata:
  name: backend-service
spec:
  type: ClusterIP
  selector:
    app: backend
  ports:
    - port: 80
      targetPort: 5678
```

The Service selects Pods with the label `app: backend`.

### 5.6 Apply the Manifests

```bash
kubectl apply -f frontend.yaml
kubectl apply -f backend.yaml

kubectl apply -f frontend-service.yaml
kubectl apply -f backend-service.yaml
```

Verify:

```bash
kubectl get deployments
kubectl get pods
kubectl get services
kubectl get endpoints
```

**Why ClusterIP?**

The Ingress Controller communicates with backend Services inside the cluster. The applications do not each need their own external LoadBalancer.

---

## 6. Host-Based Routing

Host-based routing sends traffic to different Services depending on the requested hostname.

For example:

| Hostname | Backend Service |
|---|---|
| `frontend.example.com` | frontend-service |
| `api.example.com` | backend-service |

Ingress manifest:

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: host-ingress
spec:
  ingressClassName: nginx
  rules:
    - host: frontend.example.com
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: frontend-service
                port:
                  number: 80

    - host: api.example.com
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: backend-service
                port:
                  number: 80
```

Apply:

```bash
kubectl apply -f host-ingress.yaml
```

Verify:

```bash
kubectl get ingress
kubectl describe ingress host-ingress
```

**How it works:**

- Requests to `frontend.example.com` go to `frontend-service`.
- Requests to `api.example.com` go to `backend-service`.

**Note:** The `nginx` IngressClass must exist, and a compatible controller must be installed and configured to handle it.

---

## 7. Path-Based Routing

Path-based routing sends requests to different Services depending on the URL path.

For example:

| Request Path | Backend Service |
|---|---|
| `/` | frontend-service |
| `/api` | backend-service |

Ingress manifest:

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: path-ingress
spec:
  ingressClassName: nginx
  rules:
    - host: example.com
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: frontend-service
                port:
                  number: 80

          - path: /api
            pathType: Prefix
            backend:
              service:
                name: backend-service
                port:
                  number: 80
```

Apply:

```bash
kubectl apply -f path-ingress.yaml
```

Now:

- `example.com/` routes to `frontend-service`.
- `example.com/api` routes to `backend-service`.

**Remember:** The Ingress Controller determines the actual proxy behavior. Path rewriting, if required, is implementation-specific and may need controller-specific configuration.

---

## 8. Understanding pathType

The `pathType` field determines how an Ingress path is matched.

Kubernetes supports three path types:

| pathType | Description |
|---|---|
| Exact | Matches the exact URL path |
| Prefix | Matches based on URL path elements |
| ImplementationSpecific | Matching behavior is defined by the Ingress Controller |

### 8.1 Exact

```yaml
path: /api
pathType: Exact
```

Matches:

```text
/api
```

Does not match:

```text
/api/
/api/users
```

### 8.2 Prefix

```yaml
path: /api
pathType: Prefix
```

Matches:

```text
/api
/api/
/api/users
```

Prefix matching is based on URL path elements, not simply arbitrary string prefixes.

For example, `/api` does not match `/apiv2`.

### 8.3 ImplementationSpecific

```yaml
path: /api
pathType: ImplementationSpecific
```

The controller decides how matching is handled.

**CKA Tip:** Understand the difference between `Exact`, `Prefix`, and `ImplementationSpecific`.

---

## 9. Default Backend

A default backend handles requests that do not match any configured Ingress rule, when the controller supports and configures that behavior.

Example:

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: default-backend-ingress
spec:
  defaultBackend:
    service:
      name: frontend-service
      port:
        number: 80
```

**Remember:** A default backend is not the same as a default rule for a particular hostname. Controller behavior and configuration can also affect unmatched requests.

---

## 10. TLS Configuration

Ingress can configure HTTPS access using a TLS certificate stored in a Kubernetes Secret.

### Step 1: Create a TLS Secret

If you already have a certificate and private key:

```bash
kubectl create secret tls app-tls \
  --cert=tls.crt \
  --key=tls.key
```

Verify:

```bash
kubectl get secrets
```

### Step 2: Configure TLS in Ingress

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: secure-ingress
spec:
  ingressClassName: nginx
  tls:
    - hosts:
        - example.com
      secretName: app-tls
  rules:
    - host: example.com
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: frontend-service
                port:
                  number: 80
```

Apply:

```bash
kubectl apply -f secure-ingress.yaml
```

### How TLS Works

1. The client sends an HTTPS request.
2. The Ingress Controller handles the TLS connection.
3. The controller uses the configured certificate and private key.
4. The controller forwards the request to the backend Service.

**Important:**

- The TLS Secret must be in the same namespace as the Ingress Resource.
- The Secret must be of type `kubernetes.io/tls`.
- The certificate must be valid for the configured hostname.
- TLS termination behavior depends on the Ingress Controller.

---

## 11. IngressClass

An IngressClass identifies the Ingress Controller implementation responsible for handling an Ingress Resource.

Check available classes:

```bash
kubectl get ingressclass
```

Example:

```yaml
apiVersion: networking.k8s.io/v1
kind: IngressClass
metadata:
  name: nginx
spec:
  controller: example.com/ingress-nginx
```

An Ingress can refer to the class:

```yaml
spec:
  ingressClassName: nginx
```

**Remember:**

- IngressClass identifies the controller implementation.
- `ingressClassName` associates an Ingress Resource with an IngressClass.
- The controller must be installed and configured to handle that class.
- The controller field in an IngressClass must match the controller's implementation identifier.

---

## 12. Important Ingress Commands

| Command | Purpose |
|---|---|
| `kubectl get ingress` | List Ingress resources |
| `kubectl get ingress -A` | List Ingress resources across namespaces |
| `kubectl describe ingress <name>` | Inspect an Ingress |
| `kubectl get ingressclass` | List IngressClasses |
| `kubectl get pods -A` | Check controller Pods |
| `kubectl get svc -A` | Inspect Services |
| `kubectl get endpoints` | Inspect Service endpoints |
| `kubectl get secrets` | List Secrets |
| `kubectl get ingress -o yaml` | View complete Ingress configuration |

---

## 13. Troubleshooting Ingress

| Problem | Possible Cause | What to Check |
|---|---|---|
| Ingress has no address | Controller or external load balancer not ready | Controller Pods and Services |
| Application is unreachable | Incorrect backend Service or port | Ingress rules and Service |
| 404 Not Found | Host or path does not match | Hostname and path rules |
| 502 Bad Gateway | Backend unavailable or incorrect upstream configuration | Service endpoints and controller logs |
| 503 Service Unavailable | No healthy backend endpoints | Pod readiness and Service selectors |
| HTTPS not working | Incorrect TLS Secret or certificate | Secret, hostname and controller logs |
| Ingress ignored | Wrong or missing IngressClass | `ingressClassName` and controller configuration |

Useful commands:

```bash
kubectl describe ingress <ingress-name>
kubectl get ingressclass
kubectl get pods -A
kubectl get svc
kubectl get endpoints
kubectl get events --sort-by=.metadata.creationTimestamp
```

Check controller logs:

```bash
kubectl logs -n <controller-namespace> <controller-pod>
```

**Troubleshooting approach:** First verify that the Ingress rule matches the request. Then check the Ingress Controller, backend Service, endpoints and Pods.

---

## 14. Ingress vs Service

| Feature | Service | Ingress |
|---|---|---|
| Main purpose | Exposes and provides access to Pods | Routes external HTTP/HTTPS traffic |
| Layer | Primarily L4 networking | L7 HTTP/HTTPS routing |
| Host-based routing | No | Yes |
| Path-based routing | No | Yes |
| TLS termination | Not provided by a normal ClusterIP Service | Supported through controller configuration |
| External access | NodePort or LoadBalancer can expose it | Requires an Ingress Controller and usually an external entry point |

**Important:** Ingress does not replace Services. It routes requests to Services.

---

## 15. Ingress vs Gateway API

Gateway API is the newer, more expressive Kubernetes API for traffic management.

| Feature | Ingress | Gateway API |
|---|---|---|
| Main resource | Ingress | Gateway, HTTPRoute |
| Routing configuration | Host and path rules | More expressive routing rules |
| Separation of responsibilities | Limited | GatewayClass, Gateway and Route separation |
| Extensibility | Limited | Designed for extensibility |
| Protocol support | Primarily HTTP/HTTPS | HTTP, HTTPS, TCP, TLS and other capabilities depending on implementation |

**Remember:** Ingress remains a stable Kubernetes API, but it is frozen. Gateway API is the recommended direction for new Kubernetes traffic-management capabilities.

---

## 16. Quick Revision

| Concept | Remember |
|---|---|
| Ingress | Defines external HTTP/HTTPS routing rules |
| Ingress Controller | Implements Ingress rules |
| IngressClass | Identifies the controller implementation |
| Host-based routing | Routes using hostname |
| Path-based routing | Routes using URL path |
| Exact | Matches the exact path |
| Prefix | Matches URL path elements |
| ImplementationSpecific | Controller-defined matching |
| TLS | Configures HTTPS using a TLS Secret |
| Default Backend | Handles unmatched requests when configured |
| Backend | Ingress routes to a Service |
| Gateway API | More expressive API for traffic management |

---

## 17. Official Documentation

- [Kubernetes – Ingress](https://kubernetes.io/docs/concepts/services-networking/ingress/)
- [Kubernetes – Ingress Controllers](https://kubernetes.io/docs/concepts/services-networking/ingress-controllers/)
- [Kubernetes – IngressClass](https://kubernetes.io/docs/concepts/services-networking/ingress/#ingress-class)
- [Kubernetes – TLS Secrets](https://kubernetes.io/docs/concepts/configuration/secret/)
- [Kubernetes – Gateway API](https://kubernetes.io/docs/concepts/services-networking/gateway/)

**Final Note:** Focus on understanding how an Ingress Controller receives traffic, evaluates routing rules, and forwards requests to backend Services.
