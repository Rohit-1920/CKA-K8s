# ☸️ Kubernetes DNS and CoreDNS

> Understand how Kubernetes provides service discovery through DNS, how CoreDNS resolves Service and Pod names, and how to configure and troubleshoot DNS inside a Kubernetes cluster.

---

## 1. What is DNS in Kubernetes?

DNS (Domain Name System) translates human-readable names into IP addresses.

In Kubernetes, DNS allows Pods to communicate with Services using names instead of remembering their ClusterIP addresses.

For example, instead of accessing a backend Service using its IP:

```bash
curl http://10.96.120.15
```

A Pod can access it using its Service name:

```bash
curl http://backend
```

Kubernetes automatically provides DNS records for Services and other supported resources.

### Why do we need DNS?

- Pods are temporary and their IP addresses can change.
- Services provide stable network identities.
- Applications should communicate using Service names rather than hardcoded IP addresses.
- DNS supports service discovery across Namespaces.

---

## 2. What is CoreDNS?

**CoreDNS** is the DNS server commonly used by Kubernetes clusters.

It runs as Pods inside the cluster and answers DNS queries from applications.

CoreDNS:

- Resolves Kubernetes Service names.
- Provides DNS-based service discovery.
- Resolves supported Pod DNS records.
- Uses the Kubernetes API to discover Services and Endpoints.
- Can forward DNS queries to external DNS servers.

**Important:** CoreDNS is usually deployed in the `kube-system` Namespace.

---

## 3. CoreDNS Architecture

When a Pod tries to access a Service using its DNS name, the DNS request is sent to the cluster DNS Service, which forwards it to a CoreDNS Pod.

```text
             Frontend Pod
                   |
                   |
             DNS Query
                   |
                   v
            /etc/resolv.conf
                   |
                   v
          Kubernetes DNS Service
             (ClusterIP)
                   |
                   v
              CoreDNS Pods
                   |
                   |
          Kubernetes Plugin
                   |
                   v
           Kubernetes API Server
                   |
                   v
       Service / Endpoint Information
                   |
                   v
             DNS Response
                   |
                   v
              Frontend Pod
```

### How does it work?

1. A Pod wants to communicate with `backend`.
2. The application makes a DNS lookup.
3. The Pod's DNS configuration sends the query to the cluster DNS Service.
4. The DNS Service forwards the request to a CoreDNS Pod.
5. CoreDNS uses its Kubernetes plugin and cluster information to resolve the name.
6. CoreDNS returns the DNS response.
7. The application connects to the returned Service IP.

**Remember:** CoreDNS resolves the name. Kubernetes Service networking handles the actual traffic forwarding to backend Pods.

---

## 4. Kubernetes DNS Naming Convention

Kubernetes Services have DNS names based on their Service name and Namespace.

The standard Service DNS format is:

```text
<service-name>.<namespace>.svc.cluster.local
```

| Component | Meaning |
|---|---|
| `service-name` | Name of the Service |
| `namespace` | Namespace containing the Service |
| `svc` | Identifies a Service DNS record |
| `cluster.local` | Default cluster DNS domain |

**Note:** `cluster.local` is the common default cluster domain, but it can be configured differently.

### Example

Suppose we have:

- Service name: `backend`
- Namespace: `production`
- Cluster domain: `cluster.local`

Its full DNS name is:

```text
backend.production.svc.cluster.local
```

### Accessing Services

| Where the request originates | DNS name |
|---|---|
| Same Namespace | `backend` |
| Different Namespace | `backend.production` |
| Fully Qualified Domain Name | `backend.production.svc.cluster.local` |

Kubernetes configures DNS search domains so that shorter names can be resolved in common cases.

---

## 5. Creating a Service and Testing DNS

Let's create a backend application and expose it through a ClusterIP Service.

### Step 1: Create a Deployment

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: backend
  labels:
    app: backend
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
          image: nginx
          ports:
            - containerPort: 80
```

Save as `backend-deployment.yaml`.

```bash
kubectl apply -f backend-deployment.yaml
```

### Step 2: Create a Service

```yaml
apiVersion: v1
kind: Service
metadata:
  name: backend
spec:
  type: ClusterIP
  selector:
    app: backend
  ports:
    - port: 80
      targetPort: 80
      protocol: TCP
```

Save as `backend-service.yaml`.

```bash
kubectl apply -f backend-service.yaml
```

### Step 3: Create a Test Pod

```bash
kubectl run dns-test \
  --image=busybox:1.36 \
  --restart=Never \
  -- sleep 3600
```

### Step 4: Test DNS Resolution

```bash
kubectl exec dns-test -- nslookup backend
```

You can also use the complete DNS name:

```bash
kubectl exec dns-test -- \
  nslookup backend.default.svc.cluster.local
```

### Step 5: Test Application Connectivity

```bash
kubectl exec dns-test -- \
  wget -qO- http://backend
```

If DNS and Service networking are configured correctly, you should receive the Nginx response.

---

## 6. DNS Resolution Across Namespaces

Kubernetes DNS supports Service discovery across Namespaces.

Suppose:

- Backend Service exists in `production`.
- Frontend Pod exists in `development`.

The frontend Pod can access the backend Service using:

```bash
curl http://backend.production
```

Or its complete DNS name:

```bash
curl http://backend.production.svc.cluster.local
```

### Example Namespace Structure

```text
Kubernetes Cluster
|
+-- development
|   |
|   +-- frontend Pod
|
+-- production
    |
    +-- backend Service
        |
        +-- backend Pods
```

**Important:** DNS resolution does not automatically grant network access. NetworkPolicies and other networking controls can still block communication.

---

## 7. Headless Service DNS

A normal ClusterIP Service resolves to its ClusterIP address.

A **Headless Service** does not allocate a ClusterIP. It is created using:

```yaml
clusterIP: None
```

Instead of returning a single Service ClusterIP, DNS can return the IP addresses of the backing Pods.

### Example

```yaml
apiVersion: v1
kind: Service
metadata:
  name: database
spec:
  clusterIP: None
  selector:
    app: database
  ports:
    - port: 5432
      targetPort: 5432
```

Save as `database-headless-service.yaml`.

```bash
kubectl apply -f database-headless-service.yaml
```

### DNS Behavior

| Service Type | DNS Response |
|---|---|
| Normal ClusterIP | Service ClusterIP |
| Headless Service | Backing Pod IP addresses |

### Architecture

```text
       Client Pod
            |
            |
       DNS Query
            |
            v
    database.default.svc.cluster.local
            |
            v
      Headless Service
            |
       +----+----+
       |         |
       v         v
    Pod IP 1   Pod IP 2
```

Headless Services are commonly used with StatefulSets because they provide DNS records that can identify individual Pods.

---

## 8. Pod DNS Records

Kubernetes can also provide DNS records for Pods, depending on the DNS configuration and Pod networking.

A common Pod DNS format is:

```text
<pod-ip-with-dashes>.<namespace>.pod.cluster.local
```

For example, a Pod IP:

```text
10.244.1.5
```

Can be represented as:

```text
10-244-1-5.default.pod.cluster.local
```

**Important:** Pod DNS records are not the usual way applications communicate. Services are preferred because Pod IP addresses are temporary.

---

## 9. Fully Qualified Domain Name (FQDN)

An FQDN is the complete DNS name of a resource.

Example:

```text
backend.production.svc.cluster.local
```

A Pod can also use a trailing dot to represent an absolute DNS name:

```text
backend.production.svc.cluster.local.
```

The trailing dot indicates that the name is complete and should not be extended using DNS search domains.

### Why does this matter?

A Pod's `/etc/resolv.conf` may contain search domains.

Example:

```text
search default.svc.cluster.local svc.cluster.local cluster.local
options ndots:5
```

When an application looks up a short name such as `backend`, the resolver may try different search-domain combinations before making an absolute lookup.

---

## 10. Pod DNS Configuration

Kubernetes allows you to configure DNS behavior using `dnsPolicy` and `dnsConfig`.

### A. dnsPolicy

`dnsPolicy` determines how DNS settings are configured for a Pod.

| Policy | Description |
|---|---|
| `ClusterFirst` | Uses cluster DNS for queries, forwarding external queries as configured by the cluster DNS server. |
| `Default` | Inherits DNS configuration from the node. |
| `ClusterFirstWithHostNet` | Uses cluster DNS for Pods running with `hostNetwork: true`. |
| `None` | Ignores the default DNS configuration and uses explicitly provided DNS settings. |

### Default Behavior

If you do not specify `dnsPolicy`, Kubernetes normally uses:

```yaml
dnsPolicy: ClusterFirst
```

### Example: ClusterFirst

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: dns-pod
spec:
  containers:
    - name: nginx
      image: nginx
  dnsPolicy: ClusterFirst
```

### Example: Default

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: dns-default
spec:
  containers:
    - name: nginx
      image: nginx
  dnsPolicy: Default
```

### Example: ClusterFirstWithHostNet

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: host-network-pod
spec:
  hostNetwork: true
  dnsPolicy: ClusterFirstWithHostNet
  containers:
    - name: nginx
      image: nginx
```

### Example: None

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: custom-dns-pod
spec:
  dnsPolicy: None
  dnsConfig:
    nameservers:
      - 8.8.8.8
    searches:
      - example.com
    options:
      - name: ndots
        value: "2"
  containers:
    - name: nginx
      image: nginx
```

**Important:** With `dnsPolicy: None`, you must provide the DNS settings required by the Pod.

---

## 11. CoreDNS Configuration

CoreDNS configuration is commonly stored in a ConfigMap named `coredns` in the `kube-system` Namespace.

Check the ConfigMap:

```bash
kubectl get configmap coredns -n kube-system
```

View its configuration:

```bash
kubectl get configmap coredns -n kube-system -o yaml
```

### Understanding the Corefile

A typical CoreDNS configuration looks like this:

```text
.:53 {
    errors
    health {
        lameduck 5s
    }
    ready
    kubernetes cluster.local in-addr.arpa ip6.arpa {
        pods insecure
        fallthrough in-addr.arpa ip6.arpa
        ttl 30
    }
    prometheus :9153
    forward . /etc/resolv.conf
    cache 30
    loop
    reload
    loadbalance
}
```

### Important Plugins

| Plugin | Purpose |
|---|---|
| `errors` | Logs DNS errors. |
| `health` | Provides health checking. |
| `ready` | Reports readiness. |
| `kubernetes` | Resolves Kubernetes Service and supported Pod records. |
| `forward` | Forwards queries to another DNS server. |
| `cache` | Caches DNS responses. |
| `loop` | Detects forwarding loops. |
| `reload` | Reloads configuration after changes. |
| `loadbalance` | Helps distribute DNS response ordering. |
| `prometheus` | Exposes DNS metrics. |

**Note:** This is an illustrative Corefile. Actual configuration can vary by Kubernetes distribution and CoreDNS version.

---

## 12. CoreDNS Deployment and Service

CoreDNS usually runs as a Deployment in `kube-system`.

### Check CoreDNS Pods

```bash
kubectl get pods -n kube-system -l k8s-app=kube-dns
```

### Check CoreDNS Deployment

```bash
kubectl get deployment coredns -n kube-system
```

### Check CoreDNS Service

```bash
kubectl get service kube-dns -n kube-system
```

The Service is commonly named `kube-dns`, even when CoreDNS is the actual DNS implementation.

### Inspect CoreDNS Service

```bash
kubectl describe service kube-dns -n kube-system
```

### View CoreDNS Logs

```bash
kubectl logs -n kube-system deployment/coredns
```

### Architecture

```text
           Application Pods
                  |
                  |
             DNS Queries
                  |
                  v
           kube-dns Service
              (ClusterIP)
                  |
           +------+------+
           |             |
           v             v
       CoreDNS Pod   CoreDNS Pod
           |             |
           +------+------+
                  |
                  v
          Kubernetes API
```

**Remember:** `kube-dns` is the conventional Service name; CoreDNS is the DNS server implementation.

---

## 13. DNS Search Domains and resolv.conf

Each Pod normally receives a DNS configuration file at:

```text
/etc/resolv.conf
```

Inspect it:

```bash
kubectl exec dns-test -- cat /etc/resolv.conf
```

Example:

```text
nameserver 10.96.0.10
search default.svc.cluster.local svc.cluster.local cluster.local
options ndots:5
```

| Entry | Meaning |
|---|---|
| `nameserver` | DNS server IP used by the Pod. |
| `search` | Domains appended during short-name lookups. |
| `ndots` | Number of dots required before a name is treated as absolute by the resolver. |

The actual DNS Service IP and search domains depend on cluster configuration.

---

## 14. Important DNS Testing Commands

### Check DNS from a Pod

```bash
kubectl exec dns-test -- nslookup kubernetes.default
```

### Resolve a Service FQDN

```bash
kubectl exec dns-test -- \
  nslookup backend.default.svc.cluster.local
```

### Check DNS Configuration

```bash
kubectl exec dns-test -- cat /etc/resolv.conf
```

### Check CoreDNS Pods

```bash
kubectl get pods -n kube-system -l k8s-app=kube-dns
```

### Check DNS Service

```bash
kubectl get svc kube-dns -n kube-system
```

### Check CoreDNS Logs

```bash
kubectl logs -n kube-system deployment/coredns
```

### Check Service Endpoints

```bash
kubectl get endpointslices
```

### Clean Up Test Pod

```bash
kubectl delete pod dns-test
```

---

## 15. Troubleshooting DNS

| Problem | Possible Cause | What to Check |
|---|---|---|
| Service name cannot resolve | CoreDNS unavailable | Check CoreDNS Pods and logs. |
| DNS query times out | DNS Service or network connectivity issue | Check kube-dns Service and CNI. |
| Short Service name fails | Wrong Namespace | Use `service.namespace`. |
| External domain cannot resolve | Forwarding configuration problem | Check Corefile `forward` plugin. |
| Service resolves but application fails | Service networking or application issue | Check Service endpoints and ports. |
| CoreDNS Pods are not Ready | Configuration or resource issue | Inspect Pod events and logs. |
| DNS fails after default-deny Egress | DNS traffic is blocked | Allow UDP and TCP port 53 to CoreDNS. |

### Useful Diagnostic Commands

```bash
kubectl get pods -n kube-system
```

```bash
kubectl describe pod -n kube-system <coredns-pod-name>
```

```bash
kubectl logs -n kube-system <coredns-pod-name>
```

```bash
kubectl get svc kube-dns -n kube-system -o wide
```

```bash
kubectl get endpointslices -n kube-system
```

---

## 16. Quick Revision

| Concept | Remember |
|---|---|
| DNS | Resolves names to IP addresses. |
| CoreDNS | Common Kubernetes DNS server. |
| `kube-dns` | Common Service name for cluster DNS. |
| Service DNS | `service.namespace.svc.cluster.local` |
| Same Namespace | Access using Service name. |
| Different Namespace | Use `service.namespace`. |
| Headless Service | DNS returns backing Pod addresses instead of a ClusterIP. |
| FQDN | Complete DNS name. |
| `dnsPolicy` | Controls Pod DNS behavior. |
| `dnsConfig` | Customizes DNS settings. |
| Corefile | CoreDNS configuration file. |
| `forward` | Forwards DNS queries to upstream servers. |
| `kubernetes` | Resolves Kubernetes resources. |
| `/etc/resolv.conf` | Pod DNS configuration file. |

---

## 17. Official Documentation

- [Kubernetes – DNS for Services and Pods](https://kubernetes.io/docs/concepts/services-networking/dns-pod-service/)
- [Kubernetes – Pod DNS Configuration](https://kubernetes.io/docs/concepts/services-networking/dns-pod-service/#pod-s-dns-policy)
- [Kubernetes – Debugging DNS Resolution](https://kubernetes.io/docs/tasks/administer-cluster/dns-debugging-resolution/)
- [CoreDNS Documentation](https://coredns.io/manual/toc/)
