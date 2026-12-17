# ☸️ Kubernetes Gateway API and HTTPRoute

> Gateway API is the modern Kubernetes API for managing traffic entering a cluster. It improves upon Ingress with advanced routing capabilities, role-based resource separation, better extensibility, and standardized traffic management.

---

## 1. What is Gateway API?

Gateway API is a collection of Kubernetes API resources designed to manage how external traffic enters a Kubernetes cluster and reaches backend applications.

It was introduced to overcome limitations in the traditional Ingress API.

Consider an application running multiple services:

- Frontend
- Backend API
- Payment API

We want to manage incoming traffic, configure listeners, apply routing rules, and distribute traffic between application versions.

Gateway API provides a structured way to achieve this.

### Traditional Ingress

```text
                    Internet
                       |
                Ingress Controller
                       |
                 Ingress Resource
                  /           \
                 /             \
          Frontend Service   Backend Service
```

Ingress combines external routing configuration into a single resource.

### Gateway API

```text
                    Internet
                       |
                  Gateway
                       |
              +--------+--------+
              |                 |
          HTTPRoute         HTTPRoute
              |                 |
       Frontend Service    Backend Service
```

Gateway API separates infrastructure configuration from application routing.

**Remember:** Gateway API does not eliminate the need for a controller. A compatible Gateway Controller implements the Gateway API resources.

---

## 2. Why was Gateway API introduced?

Ingress is useful for basic HTTP/HTTPS routing, but it has limitations when applications require advanced traffic management or multiple teams share the same infrastructure.

### 2.1 Limitations of Ingress

**Problem 1: Limited routing capabilities**

Ingress natively supports basic host-based and path-based HTTP routing.

Advanced routing features such as header-based matching and traffic splitting commonly require controller-specific annotations.

**Problem 2: Dependency on annotations**

Different Ingress Controllers may use different annotations.

For example, NGINX and Traefik may configure the same advanced routing feature differently.

This creates portability problems when changing controllers.

**Problem 3: Infrastructure and application responsibilities are mixed**

Ingress uses one primary resource to define routing configuration.

It does not provide the same structured separation between infrastructure administrators and application developers.

**Problem 4: Limited protocol support**

Ingress is designed for HTTP and HTTPS traffic. It does not provide a general standardized resource model for TCP, UDP and other protocols.

### 2.2 How Gateway API solves these problems

| Ingress limitation | Gateway API improvement |
|---|---|
| Basic host and path routing | Header, query parameter and method matching |
| Advanced features require annotations | Structured routing rules and filters |
| Traffic splitting depends on controller-specific features | Weighted backend references |
| Infrastructure and application configuration are mixed | Separate Gateway and Route resources |
| HTTP/HTTPS-focused API | Additional protocol-specific Route resources |
| Inconsistent rule merging behavior | Standardized route attachment and conflict resolution |

**Important:** Gateway API improves portability for standardized features, but actual support still depends on the Gateway Controller and its conformance level.

---

## 3. Gateway API Architecture

Gateway API has three primary resources:

1. GatewayClass
2. Gateway
3. HTTPRoute

The Gateway Controller watches these resources and implements the desired traffic configuration.

### Architecture Diagram

```text
              Gateway Controller
                     |
                     |
                GatewayClass
                     |
                     |
                  Gateway
                     |
              +------+------+
              |             |
          HTTPRoute      HTTPRoute
              |             |
              |             |
        Frontend Svc    Backend Svc
              |             |
          Frontend Pods  Backend Pods
```

### 3.1 GatewayClass

GatewayClass defines a class of Gateway implementations.

It identifies which Gateway Controller manages Gateways belonging to that class.

Example:

```yaml
apiVersion: gateway.networking.k8s.io/v1
kind: GatewayClass
metadata:
  name: example-gateway-class
spec:
  controllerName: example.com/gateway-controller
```

**Important:**

- `controllerName` identifies the controller implementation.
- The controller must recognize this name.
- GatewayClass is generally managed by the infrastructure or platform administrator.
- The `controllerName` above is illustrative, not a real controller installation.

Think of GatewayClass as defining which implementation will manage your Gateways.

### 3.2 Gateway

Gateway represents an instance of traffic-handling infrastructure.

It defines:

- Which GatewayClass to use.
- Which ports to listen on.
- Which protocols to support.
- Which Routes are allowed to attach.

Example:

```yaml
apiVersion: gateway.networking.k8s.io/v1
kind: Gateway
metadata:
  name: main-gateway
  namespace: default
spec:
  gatewayClassName: example-gateway-class
  listeners:
    - name: http
      protocol: HTTP
      port: 80
      allowedRoutes:
        namespaces:
          from: Same
        kinds:
          - kind: HTTPRoute
```

Explanation:

| Field | Purpose |
|---|---|
| `gatewayClassName` | Selects the GatewayClass |
| `listeners` | Defines incoming traffic listeners |
| `name` | Identifies the listener |
| `protocol` | Specifies HTTP or HTTPS |
| `port` | Port on which the Gateway listens |
| `allowedRoutes` | Controls which Routes can attach |

**Remember:** Gateway defines the entry point, while HTTPRoute defines what happens to incoming requests.

### 3.3 HTTPRoute

HTTPRoute defines how HTTP requests received by a Gateway are forwarded to backend Services.

It supports:

- Hostname matching.
- Path matching.
- Header matching.
- Query parameter matching.
- Traffic splitting.
- Request and response header modification.
- Redirects and rewrites.

Example:

```yaml
apiVersion: gateway.networking.k8s.io/v1
kind: HTTPRoute
metadata:
  name: frontend-route
  namespace: default
spec:
  parentRefs:
    - name: main-gateway
  hostnames:
    - example.com
  rules:
    - matches:
        - path:
            type: PathPrefix
            value: /
      backendRefs:
        - name: frontend-service
          port: 80
```

Explanation:

| Field | Purpose |
|---|---|
| `parentRefs` | Identifies the Gateway to attach to |
| `hostnames` | Specifies the hostname to match |
| `rules` | Defines routing rules |
| `matches` | Defines request matching conditions |
| `backendRefs` | Identifies backend Services |

In this example:

```text
https://example.com/
          |
        Gateway
          |
     HTTPRoute
          |
   frontend-service
          |
     Frontend Pods
```

---

## 4. How Gateway API Works

Consider a user accessing:

```text
https://example.com/api
```

The request flow is:

1. DNS resolves the hostname to the Gateway's external address.
2. Traffic reaches the Gateway listener.
3. The Gateway Controller implements the configured Gateway.
4. The Gateway selects an attached HTTPRoute.
5. HTTPRoute evaluates the hostname and path.
6. The matching rule forwards the request to the backend Service.
7. The Service forwards traffic to its backend Pods.

```text
                    User
                      |
             https://example.com/api
                      |
                     DNS
                      |
              External Address
                      |
                   Gateway
                      |
                  HTTPRoute
                      |
               backend-service
                      |
                 Backend Pods
```

**Remember:** Gateway receives traffic; HTTPRoute defines routing; Service provides access to backend Pods.

---

## 5. Install Gateway API and a Gateway Controller

Gateway API is an add-on API. Its CRDs and a compatible Gateway Controller must be available in the cluster.

These are separate requirements:

| Component | Responsibility |
|---|---|
| Gateway API CRDs | Register Gateway API resource types with Kubernetes |
| Gateway Controller | Implements the Gateway API and manages traffic infrastructure |

### 5.1 Check whether Gateway API resources exist

```bash
kubectl get crds | grep gateway.networking.k8s.io
```

Check the available resource types:

```bash
kubectl api-resources --api-group=gateway.networking.k8s.io
```

### 5.2 Install Gateway API CRDs

For a learning environment, the official Standard Channel installation manifest can be used:

```bash
kubectl apply -f \
  https://github.com/kubernetes-sigs/gateway-api/releases/download/v1.4.0/standard-install.yaml
```

**Note:** Check the official Gateway API release documentation before choosing a version. A controller may require a particular Gateway API version or additional experimental CRDs.

### 5.3 Install a Gateway Controller

Installing the CRDs alone does not implement Gateway functionality.

You also need a compatible implementation, such as:

- Envoy Gateway
- Istio
- Traefik
- Kong

Follow the selected controller's official installation guide.

After installation, check:

```bash
kubectl get pods -A
kubectl get gatewayclass
```

**Important:** GatewayClass is normally created or managed by the installed Gateway Controller. Do not assume that creating a GatewayClass YAML installs a controller.

---

## 6. Deploy an Application for Gateway API

Let's use two applications:

- Frontend application
- Backend application

Each application will have a Deployment and a ClusterIP Service.

### 6.1 Application Architecture

```text
                       Internet
                          |
                       Gateway
                          |
                    HTTPRoute Rules
                     /          \
                    /            \
          frontend-service    backend-service
                  |                  |
             Frontend Pods       Backend Pods
              (2 replicas)        (2 replicas)
```

### 6.2 Create Frontend Deployment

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

### 6.3 Create Backend Deployment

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

### 6.4 Create Services

Frontend Service:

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

Backend Service:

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

Apply:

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

---

## 7. Configure Gateway

Before creating HTTPRoute, we need a Gateway.

The following example assumes the installed controller has created a GatewayClass named `example-gateway-class`.

Create `gateway.yaml`:

```yaml
apiVersion: gateway.networking.k8s.io/v1
kind: Gateway
metadata:
  name: main-gateway
spec:
  gatewayClassName: example-gateway-class
  listeners:
    - name: http
      protocol: HTTP
      port: 80
      allowedRoutes:
        namespaces:
          from: Same
        kinds:
          - kind: HTTPRoute
```

Apply:

```bash
kubectl apply -f gateway.yaml
```

Verify:

```bash
kubectl get gateway
kubectl describe gateway main-gateway
```

Check its status:

```bash
kubectl get gateway main-gateway -o yaml
```

Look for conditions such as:

- `Accepted`
- `Programmed`

**Important:** The GatewayClass name must match a real class provided by your installed controller. A Gateway may exist as an API object without being successfully programmed.

---

## 8. Host-Based Routing with HTTPRoute

Host-based routing directs requests to Services based on the requested hostname.

Example:

| Hostname | Backend |
|---|---|
| `frontend.example.com` | frontend-service |
| `api.example.com` | backend-service |

Create `host-route.yaml`:

```yaml
apiVersion: gateway.networking.k8s.io/v1
kind: HTTPRoute
metadata:
  name: host-route
spec:
  parentRefs:
    - name: main-gateway
  hostnames:
    - frontend.example.com
  rules:
    - backendRefs:
        - name: frontend-service
          port: 80
---
apiVersion: gateway.networking.k8s.io/v1
kind: HTTPRoute
metadata:
  name: api-route
spec:
  parentRefs:
    - name: main-gateway
  hostnames:
    - api.example.com
  rules:
    - backendRefs:
        - name: backend-service
          port: 80
```

Apply:

```bash
kubectl apply -f host-route.yaml
```

Now:

```text
frontend.example.com
          |
       Gateway
          |
    frontend-route
          |
   frontend-service
```

```text
api.example.com
       |
    Gateway
       |
     api-route
       |
  backend-service
```

---

## 9. Path-Based Routing with HTTPRoute

Path-based routing directs requests to different Services based on their URL paths.

Example:

| Request | Backend |
|---|---|
| `example.com/` | frontend-service |
| `example.com/api` | backend-service |

Create `path-route.yaml`:

```yaml
apiVersion: gateway.networking.k8s.io/v1
kind: HTTPRoute
metadata:
  name: path-route
spec:
  parentRefs:
    - name: main-gateway
  hostnames:
    - example.com
  rules:
    - matches:
        - path:
            type: PathPrefix
            value: /api
      backendRefs:
        - name: backend-service
          port: 80

    - matches:
        - path:
            type: PathPrefix
            value: /
      backendRefs:
        - name: frontend-service
          port: 80
```

Apply:

```bash
kubectl apply -f path-route.yaml
```

**Remember:** Gateway API supports `PathPrefix`, `Exact`, and `RegularExpression` path matching. Regular expression matching is an implementation-specific feature and is not universally required.

---

## 10. Header-Based Routing

One major improvement over basic Ingress is standardized header matching.

Imagine you have a beta version of your application.

You want:

- Normal requests to reach the production backend.
- Requests with `x-version: beta` to reach the beta backend.

Example:

```yaml
apiVersion: gateway.networking.k8s.io/v1
kind: HTTPRoute
metadata:
  name: header-route
spec:
  parentRefs:
    - name: main-gateway
  hostnames:
    - example.com
  rules:
    - matches:
        - headers:
            - name: x-version
              value: beta
      backendRefs:
        - name: backend-v2
          port: 80

    - backendRefs:
        - name: backend-v1
          port: 80
```

The request:

```http
GET /api
Host: example.com
x-version: beta
```

Will be routed to `backend-v2`.

Requests that do not match the beta header rule will use `backend-v1`.

**Remember:** Header matching is part of the HTTPRoute API, not a controller-specific annotation.

---

## 11. Traffic Splitting

Gateway API supports weighted traffic distribution between backend Services.

Imagine you deploy two versions:

- Backend v1
- Backend v2

You want to send:

- 90% of traffic to v1.
- 10% of traffic to v2.

Example:

```yaml
apiVersion: gateway.networking.k8s.io/v1
kind: HTTPRoute
metadata:
  name: traffic-splitting
spec:
  parentRefs:
    - name: main-gateway
  hostnames:
    - example.com
  rules:
    - backendRefs:
        - name: backend-v1
          port: 80
          weight: 90
        - name: backend-v2
          port: 80
          weight: 10
```

### How traffic splitting works

```text
                 Incoming Traffic
                        |
                     Gateway
                        |
                    HTTPRoute
                        |
              +---------+---------+
              |                   |
           90% Traffic         10% Traffic
              |                   |
          Backend v1          Backend v2
```

This is useful for:

- Canary deployments.
- Gradual application releases.
- Testing new versions.
- Reducing deployment risk.

**Important:** Traffic weights are relative proportions, not guaranteed exact request counts. Actual distribution depends on the implementation and traffic volume.

---

## 12. HTTPRoute Filters

HTTPRoute supports filters that modify or redirect requests.

Some common filters include:

| Filter | Purpose |
|---|---|
| RequestHeaderModifier | Add, remove or modify request headers |
| ResponseHeaderModifier | Modify response headers |
| RequestRedirect | Redirect a request |
| URLRewrite | Rewrite the request URL |
| RequestMirror | Mirror traffic to another backend |

Example: Add a request header.

```yaml
apiVersion: gateway.networking.k8s.io/v1
kind: HTTPRoute
metadata:
  name: header-modification
spec:
  parentRefs:
    - name: main-gateway
  rules:
    - filters:
        - type: RequestHeaderModifier
          requestHeaderModifier:
            add:
              - name: X-Environment
                value: production
      backendRefs:
        - name: backend-service
          port: 80
```

The Gateway implementation adds the header before forwarding the request to the backend.

**Note:** Filter support varies by feature conformance level and Gateway Controller.

---

## 13. Gateway API and TLS

Gateway API supports TLS configuration through Gateway listeners.

For HTTPS, the Gateway can terminate TLS using a Kubernetes Secret containing the certificate and private key.

### Step 1: Create a TLS Secret

```bash
kubectl create secret tls app-tls \
  --cert=tls.crt \
  --key=tls.key
```

### Step 2: Configure an HTTPS Listener

```yaml
apiVersion: gateway.networking.k8s.io/v1
kind: Gateway
metadata:
  name: secure-gateway
spec:
  gatewayClassName: example-gateway-class
  listeners:
    - name: https
      protocol: HTTPS
      port: 443
      hostname: example.com
      tls:
        mode: Terminate
        certificateRefs:
          - kind: Secret
            name: app-tls
      allowedRoutes:
        namespaces:
          from: Same
        kinds:
          - kind: HTTPRoute
```

**Important:**

- The TLS Secret must be in the same namespace as the Gateway in this example.
- `Terminate` means TLS is terminated at the Gateway.
- The Gateway Controller must support the listener configuration.
- The HTTPS listener can then accept HTTPRoute resources.

---

## 14. Cross-Namespace Routing

Gateway API supports controlled attachment of Routes from different namespaces.

For example:

```text
Namespace: infrastructure
    |
    Gateway
    |
    +--------------------------+
                               |
Namespace: frontend            | Namespace: backend
    |                          |
HTTPRoute                      HTTPRoute
    |                          |
frontend-service               backend-service
```

This allows a platform team to manage a shared Gateway while application teams manage their own Routes.

However, cross-namespace attachment is controlled by:

- Gateway listener `allowedRoutes`.
- Route `parentRefs`.
- Namespace selectors where configured.
- ReferenceGrant for permitted cross-namespace backend references.

**Remember:** Cross-namespace routing is not unrestricted. Explicit permissions and attachment rules control which resources can connect.

---

## 15. Ingress vs Gateway API

| Feature | Ingress | Gateway API |
|---|---|---|
| Basic HTTP routing | Yes | Yes |
| Host-based routing | Yes | Yes |
| Path-based routing | Yes | Yes |
| Header-based routing | Often annotations | Standard HTTPRoute matching |
| Traffic splitting | Controller-specific extensions | Weighted backend references |
| Request redirects | Often annotations | Standard filters |
| Header modification | Often annotations | Standard filters |
| Multiple protocols | HTTP/HTTPS focused | HTTP, TLS, TCP, UDP and gRPC route types, depending on implementation |
| Infrastructure separation | Limited | GatewayClass and Gateway |
| Application routing separation | Limited | HTTPRoute |
| Cross-namespace attachment | Limited model | Controlled route attachment |
| Extensibility | Primarily annotations and controller-specific extensions | Structured extension points |

### What Gateway API actually overcomes

1. **Annotation dependency:** Common advanced routing capabilities have standardized fields instead of requiring controller-specific annotations.

2. **Limited routing:** Supports header matching, weighted backends, redirects, rewrites and more.

3. **Mixed responsibilities:** Infrastructure teams manage Gateways while application teams manage Routes.

4. **Limited protocol scope:** Additional Route resources support protocols beyond HTTP/HTTPS.

5. **Inconsistent configuration:** Standardized resources and conformance testing improve portability across implementations.

**Important:** Gateway API is not automatically better for every deployment. For a simple application requiring only hostname and path routing, Ingress may still be sufficient.

---

## 16. Important Gateway API Commands

| Command | Purpose |
|---|---|
| `kubectl get gatewayclass` | List GatewayClasses |
| `kubectl get gateway` | List Gateways |
| `kubectl get httproute` | List HTTPRoutes |
| `kubectl get gateways -A` | List Gateways across namespaces |
| `kubectl get httproutes -A` | List HTTPRoutes across namespaces |
| `kubectl describe gateway <name>` | Inspect Gateway configuration |
| `kubectl describe httproute <name>` | Inspect HTTPRoute configuration |
| `kubectl get gateway -o yaml` | View Gateway YAML |
| `kubectl get httproute -o yaml` | View HTTPRoute YAML |
| `kubectl get crds` | Inspect installed CRDs |

Check Gateway status:

```bash
kubectl describe gateway main-gateway
```

Check Route status:

```bash
kubectl describe httproute frontend-route
```

Look for conditions such as:

- `Accepted`
- `ResolvedRefs`
- `Programmed` on Gateway resources where applicable

---

## 17. Troubleshooting Gateway API

| Problem | Possible Cause | What to Check |
|---|---|---|
| GatewayClass missing | Controller not installed or class not created | Controller installation |
| Gateway not programmed | Invalid class or controller issue | Gateway status conditions |
| HTTPRoute not accepted | Gateway does not allow the Route | `allowedRoutes` and `parentRefs` |
| HTTPRoute not attached | Hostname or listener mismatch | Listener hostname and Route hostname |
| Backend unavailable | Wrong Service or port | `backendRefs`, Service and endpoints |
| Cross-namespace reference rejected | Missing ReferenceGrant | ReferenceGrant configuration |
| Traffic not reaching application | Controller or listener issue | Controller logs and Gateway status |
| TLS not working | Incorrect certificate reference | Secret and listener configuration |

Useful commands:

```bash
kubectl get gatewayclass
kubectl get gateway -A
kubectl get httproute -A
kubectl describe gateway main-gateway
kubectl describe httproute frontend-route
kubectl get svc
kubectl get endpoints
kubectl get events --sort-by=.metadata.creationTimestamp
```

**Troubleshooting approach:** First check whether the Gateway is accepted and programmed. Then verify that the HTTPRoute is accepted and attached, its references resolve, and the backend Service has healthy endpoints.

---

## 18. Quick Revision

| Concept | Remember |
|---|---|
| Gateway API | Modern Kubernetes traffic-management API |
| GatewayClass | Defines the Gateway implementation |
| Gateway | Defines traffic entry points and listeners |
| HTTPRoute | Defines HTTP routing rules |
| Gateway Controller | Implements Gateway API resources |
| `parentRefs` | Attaches a Route to a Gateway |
| `hostnames` | Matches HTTP hostnames |
| `matches` | Defines request matching conditions |
| `backendRefs` | Identifies backend Services |
| Header matching | Routes based on HTTP headers |
| Traffic splitting | Distributes traffic using weights |
| Filters | Modify or redirect HTTP requests |
| ReferenceGrant | Controls permitted cross-namespace references |
| Ingress | Older, simpler HTTP/HTTPS routing API |

---

## 19. Official Documentation

- [Kubernetes – Gateway API](https://kubernetes.io/docs/concepts/services-networking/gateway/)
- [Gateway API – Official Documentation](https://gateway-api.sigs.k8s.io/)
- [Gateway API – HTTPRoute](https://gateway-api.sigs.k8s.io/api-types/httproute/)
- [Gateway API – Migrating from Ingress](https://gateway-api.sigs.k8s.io/guides/getting-started/migrating-from-ingress/)
- [Gateway API – Getting Started](https://gateway-api.sigs.k8s.io/guides/)

**Final Note:** Understand the relationship between GatewayClass, Gateway and HTTPRoute. The most important improvement over Ingress is the separation of infrastructure and application routing, combined with standardized advanced routing capabilities.
