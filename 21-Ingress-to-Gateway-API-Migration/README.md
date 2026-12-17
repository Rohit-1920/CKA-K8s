# ☸️ Migrating from Kubernetes Ingress to Gateway API

> Learn how to migrate existing Kubernetes Ingress configurations to Gateway API, convert routing rules, handle TLS Secrets and certificates, and move production traffic safely.

---

## 1. Why Migrate from Ingress to Gateway API?

Ingress is still a valid Kubernetes API, but it has limitations:

- Limited built-in routing capabilities.
- Advanced features often depend on controller-specific annotations.
- Different Ingress controllers may implement annotations differently.
- Infrastructure configuration and application routing are not cleanly separated.
- Limited support for advanced traffic management.

Gateway API provides a more expressive and standardized approach to managing network traffic.

### Ingress vs Gateway API

| Ingress | Gateway API |
|---|---|
| `Ingress` | `Gateway` + `HTTPRoute` |
| `IngressClass` | `GatewayClass` |
| Host and path rules | Hostnames and route matches |
| TLS configuration in Ingress | TLS configuration on Gateway listener |
| Controller-specific annotations | Standardized route features and policies |
| Mostly one resource for application routing | Separate infrastructure and application resources |

**Important:** Gateway API does not automatically replace or convert existing Ingress resources. Migration requires creating and validating equivalent Gateway API resources.

---

## 2. Understand the Migration Architecture

Before migration, understand which resources are involved.

### Existing Ingress architecture

```text
                    External Client
                          |
                          v
                   Load Balancer
                          |
                          v
                  Ingress Controller
                          |
                          v
                  Ingress Resource
                    /          \
                   v            v
              Frontend       Backend
               Service       Service
                   |            |
                   v            v
              Frontend       Backend
                Pods           Pods

          TLS Secret is referenced
             by the Ingress
```

### Gateway API architecture

```text
                    External Client
                          |
                          v
                   Load Balancer
                          |
                          v
                   Gateway Controller
                          |
                          v
                       Gateway
                          |
                    HTTPRoute
                    /        \
                   v          v
              Frontend     Backend
               Service     Service
                  |            |
                  v            v
              Frontend     Backend
                Pods          Pods

          TLS Secret is referenced
             by the Gateway listener
```

### Resource mapping

| Existing resource | Gateway API equivalent |
|---|---|
| IngressClass | GatewayClass |
| Ingress | Gateway + HTTPRoute |
| Ingress host rules | HTTPRoute hostnames |
| Ingress path rules | HTTPRoute matches |
| Ingress backend | HTTPRoute backendRefs |
| Ingress TLS configuration | Gateway HTTPS listener |
| Kubernetes TLS Secret | Kubernetes TLS Secret (reused or copied) |

**Remember:** The TLS Secret itself is not converted into a Gateway API resource.

---

## 3. Understand What Happens to Existing Resources

Migration does not mean deleting the old resources and recreating everything.

Your application resources normally remain unchanged.

| Resource | What happens during migration? |
|---|---|
| Deployments | Reused |
| Pods | Reused |
| ClusterIP Services | Reused |
| Application ConfigMaps | Reused |
| Application Secrets | Reused |
| TLS Secrets | Reused or copied, depending on namespace |
| Ingress | Replaced after successful migration |
| Ingress Controller | Removed only after traffic has moved |
| IngressClass | No longer needed after migration |
| GatewayClass | New resource |
| Gateway | New resource |
| HTTPRoute | New resource |

**Important:** You do not need to redeploy your frontend or backend applications just because you are changing the traffic-routing API.

---

## 4. Understand TLS Secret Migration

This is one of the most important parts of the migration.

In an Ingress configuration, TLS is usually configured directly inside the Ingress resource.

Example:

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: app-ingress
  namespace: app
spec:
  ingressClassName: nginx

  tls:
    - hosts:
        - app.example.com
      secretName: app-tls

  rules:
    - host: app.example.com
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: frontend
                port:
                  number: 80
```

The Ingress references a Secret named `app-tls`.

Inspect the existing Secret:

```bash
kubectl get secret app-tls -n app
```

Inspect its metadata and type:

```bash
kubectl describe secret app-tls -n app
```

A Kubernetes TLS Secret generally contains:

| Key | Purpose |
|---|---|
| `tls.crt` | TLS certificate |
| `tls.key` | Private key |

Its type is:

```yaml
type: kubernetes.io/tls
```

### Where does the Secret go in Gateway API?

In Gateway API, the HTTPS listener references the TLS Secret.

Example:

```yaml
apiVersion: gateway.networking.k8s.io/v1
kind: Gateway
metadata:
  name: app-gateway
  namespace: app
spec:
  gatewayClassName: example-gateway-class

  listeners:
    - name: https
      hostname: app.example.com
      port: 443
      protocol: HTTPS

      tls:
        mode: Terminate
        certificateRefs:
          - kind: Secret
            name: app-tls
```

Notice the difference:

**Ingress:**

```yaml
spec:
  tls:
    - hosts:
        - app.example.com
      secretName: app-tls
```

**Gateway API:**

```yaml
spec:
  listeners:
    - name: https
      port: 443
      protocol: HTTPS
      tls:
        mode: Terminate
        certificateRefs:
          - kind: Secret
            name: app-tls
```

The Secret remains a Kubernetes Secret. The Gateway listener now references it.

---

## 5. Do We Need to Copy the TLS Secret?

It depends on the namespace.

### Case 1: Gateway and Secret are in the same namespace

Suppose:

```text
Namespace: app

  Gateway
    |
    +---- app-tls Secret

  HTTPRoute
    |
    +---- frontend Service
```

The Gateway can reference the existing Secret directly.

```yaml
certificateRefs:
  - kind: Secret
    name: app-tls
```

No Secret copying is required.

### Case 2: Gateway and Secret are in different namespaces

Suppose:

```text
Namespace: app
  |
  +---- app-tls Secret
  |
  +---- HTTPRoute

Namespace: gateway-system
  |
  +---- Gateway
```

The Gateway listener's certificate reference is namespace-scoped. A Secret in another namespace cannot simply be referenced by changing the namespace field.

For a standard Gateway API listener certificate reference, keep the Secret in the Gateway's namespace.

You have two practical choices:

1. Copy the TLS Secret into the Gateway namespace.
2. Place the Gateway in the same namespace as the existing TLS Secret.

**Important:** `ReferenceGrant` is used for permitted cross-namespace references such as an HTTPRoute referencing a backend Service in another namespace. It does not make a cross-namespace Gateway listener certificate reference valid.

### Copying a TLS Secret

First, inspect the existing Secret:

```bash
kubectl get secret app-tls -n app -o yaml
```

Create an equivalent Secret in the Gateway namespace without printing or manually exposing the private key:

```bash
kubectl get secret app-tls -n app -o json \
  | jq 'del(.metadata.uid,
            .metadata.resourceVersion,
            .metadata.creationTimestamp,
            .metadata.managedFields,
            .metadata.ownerReferences)
        | .metadata.namespace = "gateway-system"' \
  | kubectl apply -f -
```

Verify the copied Secret:

```bash
kubectl get secret app-tls -n gateway-system
```

Check its type:

```bash
kubectl get secret app-tls -n gateway-system \
  -o jsonpath='{.type}{"\n"}'
```

Expected:

```text
kubernetes.io/tls
```

**Security notes:**

- Do not commit TLS private keys to GitHub.
- Avoid printing `tls.key` in terminal output or logs.
- Use a secure transfer method when moving Secret data between clusters.
- If cert-manager manages the certificate, consider configuring certificate issuance in the Gateway namespace instead of manually copying a Secret.
- If you copy a Secret manually, remember that future certificate renewals will not automatically update the copied Secret.

---

## 6. Prepare the Gateway API Environment

Before converting Ingress resources, install a Gateway API implementation.

Gateway API has two separate requirements:

1. Gateway API CRDs define the Kubernetes resource types.
2. A Gateway controller implements those resources and manages traffic.

Check whether Gateway API CRDs are installed:

```bash
kubectl get crds | grep gateway.networking.k8s.io
```

Check available GatewayClasses:

```bash
kubectl get gatewayclass
```

If no suitable GatewayClass exists, install and configure a compatible Gateway controller.

**Important:** Installing Gateway API CRDs alone does not install a controller or provide a working external load balancer.

The controller and its GatewayClass are implementation-specific.

---

## 7. Convert Existing Ingress Resources

There are two main approaches.

### Method 1: Manual conversion

You inspect the existing Ingress configuration and create equivalent Gateway and HTTPRoute resources.

This is useful for understanding the mapping and reviewing implementation-specific configuration.

### Method 2: Automated conversion using ingress2gateway

`ingress2gateway` is a Kubernetes SIG-Network project that helps convert Ingress resources and supported provider-specific resources into Gateway API resources.

Install it using Go:

```bash
go install github.com/kubernetes-sigs/ingress2gateway@latest
```

Convert resources from the current namespace:

```bash
ingress2gateway print --providers=ingress-nginx
```

Convert resources across all namespaces:

```bash
ingress2gateway print \
  --providers=ingress-nginx \
  --all-namespaces
```

Convert from a YAML file:

```bash
ingress2gateway print \
  --providers=ingress-nginx \
  --input-file=ingress.yaml
```

Save the generated configuration:

```bash
ingress2gateway print \
  --providers=ingress-nginx \
  --all-namespaces \
  > gateway-api-resources.yaml
```

Review the output:

```bash
cat gateway-api-resources.yaml
```

**Important limitations:**

- The tool generates Gateway API resources; it does not perform a complete production migration.
- Not every controller-specific annotation or feature is supported.
- It does not automatically copy TLS Secret data.
- Generated resources must be reviewed and adapted to your GatewayClass, controller, namespaces, and environment.
- Do not blindly apply the generated YAML.

Official project: https://github.com/kubernetes-sigs/ingress2gateway

---

## 8. Convert Ingress Routing Rules into HTTPRoute

Consider an existing Ingress with:

- Host: `app.example.com`
- `/` routes to the frontend Service.
- `/api` routes to the backend Service.

### Existing Ingress

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: app-ingress
  namespace: app
spec:
  ingressClassName: nginx

  rules:
    - host: app.example.com
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: frontend
                port:
                  number: 80

          - path: /api
            pathType: Prefix
            backend:
              service:
                name: backend
                port:
                  number: 8080
```

### New Gateway

```yaml
apiVersion: gateway.networking.k8s.io/v1
kind: Gateway
metadata:
  name: app-gateway
  namespace: app
spec:
  gatewayClassName: example-gateway-class

  listeners:
    - name: http
      hostname: app.example.com
      port: 80
      protocol: HTTP

    - name: https
      hostname: app.example.com
      port: 443
      protocol: HTTPS
      tls:
        mode: Terminate
        certificateRefs:
          - kind: Secret
            name: app-tls
```

Replace `example-gateway-class` with the actual GatewayClass provided by your controller.

### New HTTPRoute

```yaml
apiVersion: gateway.networking.k8s.io/v1
kind: HTTPRoute
metadata:
  name: app-route
  namespace: app
spec:
  parentRefs:
    - name: app-gateway

  hostnames:
    - app.example.com

  rules:
    - matches:
        - path:
            type: PathPrefix
            value: /api
      backendRefs:
        - name: backend
          port: 8080

    - matches:
        - path:
            type: PathPrefix
            value: /
      backendRefs:
        - name: frontend
          port: 80
```

### Understand the conversion

| Ingress field | HTTPRoute field |
|---|---|
| `rules[].host` | `spec.hostnames` |
| `paths[].path` | `rules[].matches[].path.value` |
| `pathType: Prefix` | `type: PathPrefix` |
| `backend.service.name` | `backendRefs[].name` |
| `backend.service.port.number` | `backendRefs[].port` |
| `ingressClassName` | Gateway's `gatewayClassName` (not a direct one-to-one field mapping) |

**Remember:** `GatewayClass` identifies the Gateway controller implementation. `HTTPRoute` attaches to a Gateway using `parentRefs`.

---

## 9. What Happens to Cross-Namespace Backend Services?

Suppose your Gateway is in `gateway-system`, while your application and its Service are in `app`.

```text
Namespace: gateway-system
  |
  +---- Gateway
          |
          +---- HTTPRoute attachment allowed?

Namespace: app
  |
  +---- HTTPRoute
  |
  +---- frontend Service
```

An HTTPRoute can attach to a Gateway in another namespace when the Gateway listener's `allowedRoutes` permits it.

For example, the Gateway can allow HTTPRoutes from all namespaces:

```yaml
listeners:
  - name: https
    hostname: app.example.com
    port: 443
    protocol: HTTPS

    allowedRoutes:
      namespaces:
        from: All

    tls:
      mode: Terminate
      certificateRefs:
        - kind: Secret
          name: app-tls
```

The HTTPRoute then references the Gateway:

```yaml
apiVersion: gateway.networking.k8s.io/v1
kind: HTTPRoute
metadata:
  name: app-route
  namespace: app
spec:
  parentRefs:
    - name: app-gateway
      namespace: gateway-system
      sectionName: https

  hostnames:
    - app.example.com

  rules:
    - backendRefs:
        - name: frontend
          port: 80
```

Here, the HTTPRoute and backend Service are in the same namespace, so no cross-namespace backend permission is needed.

If an HTTPRoute references a Service in another namespace, a `ReferenceGrant` in the backend Service's namespace is required.

Example: allow the `app` namespace to reference a Service in the `backend` namespace.

```yaml
apiVersion: gateway.networking.k8s.io/v1
kind: ReferenceGrant
metadata:
  name: allow-app-route
  namespace: backend
spec:
  from:
    - group: gateway.networking.k8s.io
      kind: HTTPRoute
      namespace: app

  to:
    - group: ""
      kind: Service
```

**Remember the difference:**

| Requirement | Mechanism |
|---|---|
| HTTPRoute attaches to Gateway in another namespace | Gateway listener `allowedRoutes` |
| HTTPRoute references backend Service in another namespace | `ReferenceGrant` in the backend namespace |
| Gateway references its TLS certificate | Secret in the Gateway's namespace |

---

## 10. Migrate Traffic Without Immediate Downtime

Do not delete the old Ingress immediately after generating the new resources.

A safer migration process is:

```text
Existing Ingress is serving traffic
                |
                v
      Install Gateway controller
                |
                v
        Create GatewayClass
                |
                v
          Create Gateway
                |
                v
          Create HTTPRoute
                |
                v
       Configure TLS Secret
                |
                v
        Validate Gateway status
                |
                v
       Test application traffic
                |
                v
     Switch external traffic to
       the new Gateway address
                |
                v
       Monitor application traffic
                |
                v
       Remove old Ingress setup
       after successful migration
```

### Step 1: Keep the existing Ingress running

```bash
kubectl get ingress -A
```

Do not remove the old controller or Ingress resources yet.

### Step 2: Deploy the new Gateway configuration

```bash
kubectl apply -f gateway.yaml
kubectl apply -f httproute.yaml
```

### Step 3: Check Gateway status

```bash
kubectl get gateway -n app
```

Describe the Gateway:

```bash
kubectl describe gateway app-gateway -n app
```

Check the Gateway conditions:

- `Accepted=True`: Gateway configuration was accepted.
- `Programmed=True`: Gateway configuration was programmed by the controller.

### Step 4: Check HTTPRoute status

```bash
kubectl get httproute -n app
```

```bash
kubectl describe httproute app-route -n app
```

Check whether the route is accepted and has a resolved reference.

### Step 5: Get the Gateway address

```bash
kubectl get gateway app-gateway -n app \
  -o jsonpath='{.status.addresses[*].value}{"\n"}'
```

The address is assigned by the Gateway implementation or its infrastructure integration.

### Step 6: Test the new Gateway before changing DNS

You can test using the Gateway address while sending the expected hostname:

```bash
curl -i \
  --resolve app.example.com:443:GATEWAY_IP \
  https://app.example.com/
```

For certificate validation, make sure the certificate is trusted by your client. Do not use `-k` as the final TLS validation.

Test the API path too:

```bash
curl -i \
  --resolve app.example.com:443:GATEWAY_IP \
  https://app.example.com/api
```

Replace `GATEWAY_IP` with the actual address.

### Step 7: Move external traffic

Once the new Gateway works:

- Update DNS to point to the new Gateway address, or
- Update the external load balancer or traffic-routing layer.

The exact method depends on your environment.

### Step 8: Monitor and remove old resources

After traffic has successfully moved and the new Gateway is stable:

```bash
kubectl delete ingress app-ingress -n app
```

Remove the old Ingress controller only after confirming that no other Ingress resources depend on it.

**Important:** DNS caching, load balancer behavior, and connection draining affect the actual cutover. A parallel deployment reduces risk, but does not guarantee zero downtime.

---

## 11. Verify the Migration

Useful commands:

| Purpose | Command |
|---|---|
| List Ingress resources | `kubectl get ingress -A` |
| List GatewayClasses | `kubectl get gatewayclass` |
| List Gateways | `kubectl get gateway -A` |
| List HTTPRoutes | `kubectl get httproute -A` |
| Inspect Gateway | `kubectl describe gateway app-gateway -n app` |
| Inspect HTTPRoute | `kubectl describe httproute app-route -n app` |
| Check TLS Secret | `kubectl get secret app-tls -n app` |
| Check Services | `kubectl get svc -n app` |
| Check Gateway controller | `kubectl get pods -A` |

### Common migration problems

| Problem | Possible reason | What to check |
|---|---|---|
| Gateway not programmed | Controller unavailable or configuration invalid | Gateway conditions and controller logs |
| HTTPRoute not accepted | Listener does not allow the route | `allowedRoutes` and `parentRefs` |
| TLS certificate not loaded | Secret missing, wrong namespace, or invalid format | `certificateRefs` and Secret |
| HTTPS certificate mismatch | Hostname does not match certificate | Certificate SANs and listener hostname |
| Route has unresolved references | Backend Service or port is invalid | `backendRefs` and Service |
| Cross-namespace route rejected | Listener does not permit attachment | `allowedRoutes` |
| Cross-namespace backend rejected | Missing ReferenceGrant | ReferenceGrant in backend namespace |
| Traffic reaches wrong application | Incorrect hostname, path, or route match | HTTPRoute rules |
| Old traffic still reaches Ingress | DNS caching or old load balancer endpoint | DNS records and external traffic path |

---

## 12. Quick Revision

| Question | Answer |
|---|---|
| Does Gateway API automatically convert Ingress? | No |
| Can we use ingress2gateway? | Yes, as a conversion starting point |
| Do Deployments need to be recreated? | No |
| Do Services need to be recreated? | Usually no |
| Does TLS Secret become an HTTPRoute? | No |
| Where does Gateway API configure TLS? | Gateway HTTPS listener |
| Can Gateway reuse an existing TLS Secret? | Yes, when it is in the Gateway's namespace |
| Does ReferenceGrant permit cross-namespace certificate references? | No |
| What permits HTTPRoute attachment across namespaces? | `allowedRoutes` |
| What permits cross-namespace backend references? | `ReferenceGrant` |
| Should Ingress be deleted immediately? | No, remove it after successful traffic migration |

---

## 13. Official Documentation

1. [Gateway API – Migrating from Ingress](https://gateway-api.sigs.k8s.io/guides/getting-started/migrating-from-ingress/)
2. [Gateway API – Migrating from Ingress-NGINX](https://gateway-api.sigs.k8s.io/guides/getting-started/migrating-from-ingress-nginx/)
3. [Ingress2Gateway – Official GitHub Repository](https://github.com/kubernetes-sigs/ingress2gateway)
4. [Gateway API – TLS Configuration](https://gateway-api.sigs.k8s.io/guides/user-guides/tls/)
5. [Gateway API – ReferenceGrant](https://gateway-api.sigs.k8s.io/api-types/referencegrant/)

**Final takeaway:** Ingress migration is primarily a routing and infrastructure migration. Your application workloads and Services generally remain in place. The key changes are GatewayClass, Gateway, HTTPRoute, TLS listener configuration, Secret placement, cross-namespace permissions, and external traffic cutover.
