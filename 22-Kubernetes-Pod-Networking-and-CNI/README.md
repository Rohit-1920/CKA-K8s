# ☸️ Kubernetes Pod Networking and CNI

> Understand how Kubernetes Pods communicate with each other, how Pod IP addresses are assigned, how networking works across nodes, and how Container Network Interface (CNI) plugins provide connectivity.

---

## 1. Understanding Kubernetes Networking

Kubernetes networking allows communication between:

- Containers inside the same Pod.
- Different Pods on the same node.
- Pods running on different nodes.
- Pods and Services.
- Pods and external networks.

Kubernetes defines a networking model, but it does not implement the complete Pod networking system itself.

A Container Network Interface (CNI) plugin is commonly used to provide Pod networking.

### Kubernetes Networking Model

Kubernetes expects the following networking behavior:

1. Every Pod gets its own IP address.
2. Containers inside the same Pod share the same network namespace and IP address.
3. Pods can communicate with other Pods using their IP addresses without requiring Network Address Translation (NAT) for Pod-to-Pod traffic.
4. Pods should be able to communicate across nodes without NAT.
5. Nodes can communicate with Pods.

**Remember:** Kubernetes defines the networking requirements. The networking implementation is provided by the cluster's network infrastructure and CNI implementation.

---

## 2. How Pod Networking Works

Every Pod receives its own IP address.

Containers inside the same Pod share the Pod's network namespace.

This means containers in one Pod share:

- IP address.
- Network interfaces.
- Port space.
- Routing table.
- Network namespace.

They can communicate with each other using `localhost`.

### Example: Two Containers in the Same Pod

```text
                 Kubernetes Pod
              IP: 10.244.0.5
          Network Namespace
          +-------------------+
          |                   |
          |  Container A      |
          |  Port: 8080       |
          |                   |
          |  Container B      |
          |  Port: 9090       |
          |                   |
          +-------------------+
                   |
                   v
             Shared Network
                Namespace
```

Container A can communicate with Container B using:

```bash
curl http://localhost:9090
```

**Important:** Two containers in the same Pod cannot bind to the same IP address and port combination because they share the same network namespace.

---

## 3. Pod-to-Pod Communication on the Same Node

Consider two Pods running on the same Kubernetes node.

```text
                  Worker Node
             IP: 192.168.1.10
          +------------------------+
          |                        |
          |      Pod A             |
          |      10.244.0.2        |
          |          |             |
          |          |             |
          |     CNI Networking     |
          |          |             |
          |          |             |
          |      Pod B             |
          |      10.244.0.3        |
          |                        |
          +------------------------+
```

Pod A can directly communicate with Pod B using its Pod IP.

Example:

```bash
kubectl get pods -o wide
```

Output:

```text
NAME       READY   STATUS    IP           NODE
pod-a      1/1     Running   10.244.0.2   worker-1
pod-b      1/1     Running   10.244.0.3   worker-1
```

Test connectivity:

```bash
kubectl exec pod-a -- ping -c 3 10.244.0.3
```

Or test an application port:

```bash
kubectl exec pod-a -- curl http://10.244.0.3:80
```

The application must actually be listening on the destination port, and network policies or other network controls must permit the traffic.

---

## 4. Pod-to-Pod Communication Across Different Nodes

Now consider two Pods running on different worker nodes.

```text
                  Kubernetes Cluster
+------------------------------------------------------+
|                                                      |
|  Worker Node 1                 Worker Node 2         |
|  192.168.1.10                  192.168.1.11          |
|                                                      |
|  +-------------+               +-------------+      |
|  |   Pod A     |               |   Pod B     |      |
|  | 10.244.1.2  |               | 10.244.2.2  |      |
|  +------+------+               +------+------+      |
|         |                             |              |
|         v                             v              |
|  +-------------+               +-------------+      |
|  | CNI Network |<------------->| CNI Network |      |
|  +-------------+               +-------------+      |
|                                                      |
+------------------------------------------------------+
```

When Pod A communicates with Pod B:

1. Pod A sends traffic to Pod B's IP address.
2. The source node's networking system determines how to reach the destination Pod network.
3. Traffic is forwarded through the underlying network or an overlay tunnel, depending on the CNI implementation.
4. The destination node delivers the traffic to Pod B.

The exact packet path depends on the CNI plugin.

### Two common networking approaches

| Approach | How it works |
|---|---|
| Overlay networking | Encapsulates Pod traffic inside another network packet to transport it between nodes. |
| Direct routing | Uses the underlying network's routing capabilities to route traffic to Pod IP addresses. |

**Remember:** Not every CNI uses an overlay network. Some use native routing, cloud networking, or a combination of approaches.

---

## 5. What Is CNI?

CNI stands for **Container Network Interface**.

It is a specification that defines how container runtimes and networking plugins interact to configure container networking.

In Kubernetes, CNI plugins are commonly responsible for:

- Creating network connectivity for Pods.
- Configuring network interfaces.
- Assigning IP addresses, often through an IP Address Management (IPAM) component.
- Configuring routes and other networking details.
- Removing network resources when a Pod is deleted.

### Why Do We Need CNI?

Kubernetes does not hardcode one networking implementation.

Different environments require different networking approaches.

For example:

- A local cluster may use a bridge or overlay network.
- A cloud cluster may use cloud-native networking.
- A large production cluster may use an eBPF-based networking implementation.

CNI provides a common interface for connecting container workloads to these networking implementations.

---

## 6. How CNI Works When a Pod Is Created

When Kubernetes creates a Pod, the container runtime prepares its sandbox and configures networking.

A simplified flow:

```text
        User creates Pod
               |
               v
        API Server stores Pod
               |
               v
        Scheduler selects Node
               |
               v
        Kubelet receives Pod
               |
               v
        Kubelet calls Container Runtime
               |
               v
        Runtime creates Pod Sandbox
               |
               v
        Runtime invokes CNI plugin
               |
               v
        CNI configures networking
               |
               v
        IP address is assigned
               |
               v
        Network interface and routes
        are configured
               |
               v
        Containers start
               |
               v
        Pod becomes network-ready
```

**Important:** This is a simplified lifecycle. The exact ordering and implementation details depend on the container runtime and CNI setup.

### What happens when a Pod is deleted?

The runtime invokes the CNI cleanup operation to remove the networking resources associated with the Pod sandbox.

The plugin may remove:

- Virtual network interfaces.
- IP address allocations.
- Routes.
- Other network configuration created for the Pod.

---

## 7. CNI Plugin Operations

The CNI specification defines operations that a runtime can invoke on a plugin.

| Operation | Purpose |
|---|---|
| `ADD` | Configure networking for a container or Pod sandbox. |
| `DEL` | Remove networking configuration. |
| `CHECK` | Validate existing network configuration. |
| `VERSION` | Report supported CNI specification versions. |

The plugin receives configuration and runtime information from the container runtime.

**Remember:** Kubernetes does not normally require administrators to manually execute CNI `ADD` and `DEL` operations for every Pod. The container runtime manages these operations.

---

## 8. Understanding Network Interfaces and veth Pairs

A common Linux networking technique used by CNI implementations is a virtual Ethernet pair, also called a `veth` pair.

A veth pair acts like a virtual cable connecting two network namespaces.

One end can exist inside the Pod's network namespace, while the other end exists in the host's network namespace.

### Example Architecture

```text
                  Worker Node
+----------------------------------------------+
|                                              |
|              Host Network Namespace          |
|                                              |
|       +---------------------------+          |
|       |       Linux Bridge        |          |
|       +-------------+-------------+          |
|                     |                        |
|                   veth                       |
|                     |                        |
|       +-------------+-------------+          |
|       |                           |          |
|       |     Pod Network Namespace |          |
|       |                           |          |
|       |       eth0                |          |
|       |       10.244.0.2          |          |
|       |                           |          |
|       +---------------------------+          |
|                                              |
+----------------------------------------------+
```

The Pod usually sees an interface named `eth0`.

The host sees the corresponding veth interface.

The CNI implementation configures the remaining connectivity, such as bridges, routes, tunnels, or other forwarding mechanisms.

**Important:** Not every CNI uses a Linux bridge and veth pair in exactly this way. This is a common conceptual model, not a universal architecture.

---

## 9. Understanding CNI Plugins

Different CNI plugins implement Kubernetes networking in different ways.

| CNI Plugin | Networking Approach / Purpose |
|---|---|
| Flannel | Simple Pod networking, commonly using overlay networking. |
| Calico | Routing-based networking and NetworkPolicy enforcement; supports multiple dataplanes. |
| Cilium | eBPF-based networking, security, and observability. |
| Amazon VPC CNI | Assigns Pod IP addresses from the VPC network and integrates Pods with AWS VPC networking. |
| Antrea | Kubernetes networking and NetworkPolicy implementation using Open vSwitch. |

### Important differences

**Flannel**
- Commonly uses VXLAN overlay networking.
- Provides Pod connectivity.
- Does not provide Kubernetes NetworkPolicy enforcement by itself in its standard deployment.

**Calico**
- Supports Pod networking through different dataplanes.
- Can use BGP and routing-based approaches.
- Supports Kubernetes NetworkPolicies and additional policy capabilities.

**Cilium**
- Uses eBPF for networking and security features.
- Provides network observability.
- Supports Kubernetes NetworkPolicies and additional policy capabilities.

**Amazon VPC CNI**
- Integrates Kubernetes Pod networking with AWS VPC networking.
- Assigns VPC-routable addresses to Pods.
- Does not follow the same overlay networking model as Flannel.

---

## 10. CNI vs kube-proxy vs CSI

These three components solve different problems.

| Component | Responsibility |
|---|---|
| CNI | Provides Pod network connectivity. |
| kube-proxy | Implements Service networking behavior in clusters using kube-proxy. |
| CSI | Provides storage integration for container workloads. |

### Example

```text
              Kubernetes Cluster
                     |
       +-------------+-------------+
       |             |             |
       v             v             v
      CNI         kube-proxy       CSI
       |             |             |
       v             v             v
   Pod Network    Service       Persistent
   Connectivity   Networking     Storage
```

**Important:** kube-proxy is not a CNI plugin.

Also, some networking implementations replace kube-proxy functionality, so kube-proxy is not necessarily present in every cluster.

---

## 11. Inspecting Pod Networking

Let's inspect the networking configuration of a running Pod.

### Step 1: List Pods with their IP addresses

```bash
kubectl get pods -o wide
```

### Step 2: Inspect a Pod's network configuration

```bash
kubectl describe pod <pod-name>
```

### Step 3: Inspect network interfaces inside a Pod

If the container has the `ip` command:

```bash
kubectl exec <pod-name> -- ip addr
```

### Step 4: Inspect the routing table

```bash
kubectl exec <pod-name> -- ip route
```

### Step 5: Inspect DNS configuration

```bash
kubectl exec <pod-name> -- cat /etc/resolv.conf
```

### Step 6: Test Pod-to-Pod connectivity

```bash
kubectl exec <source-pod> -- ping -c 3 <destination-pod-ip>
```

For an application-level test:

```bash
kubectl exec <source-pod> -- curl http://<destination-pod-ip>:<port>
```

**Note:** Minimal application images may not include `ip`, `ping`, or `curl`. Use an appropriate temporary debugging Pod when necessary. ICMP traffic may also be blocked even when application traffic works.

---

## 12. Inspecting Node Networking

CNI networking is configured on Kubernetes nodes.

You can inspect the node's network interfaces and routes.

On a Linux worker node:

```bash
ip addr
```

Inspect routing:

```bash
ip route
```

Inspect network interfaces:

```bash
ip link
```

Inspect CNI configuration files:

```bash
ls -l /etc/cni/net.d/
```

Inspect CNI plugin binaries:

```bash
ls -l /opt/cni/bin/
```

The exact paths can vary depending on the container runtime and distribution.

### Inspect CNI Pods

```bash
kubectl get pods -A -o wide
```

Search for networking components:

```bash
kubectl get pods -A | grep -Ei 'calico|flannel|cilium|antrea|aws-node'
```

**Remember:** Some CNI implementations run as DaemonSets, with an agent or networking Pod on each node.

---

## 13. Understanding Pod CIDR and Node CIDR

A Pod IP address belongs to a network range used for Pod networking.

A Pod CIDR is a range of IP addresses allocated for Pods.

For example:

```text
Cluster Pod Network: 10.244.0.0/16

Worker Node 1:
Pod CIDR: 10.244.1.0/24

Worker Node 2:
Pod CIDR: 10.244.2.0/24
```

Example:

```text
             Cluster Pod Network
                10.244.0.0/16
                       |
             +---------+---------+
             |                   |
             v                   v
        Worker Node 1        Worker Node 2
        10.244.1.0/24        10.244.2.0/24
             |                   |
        +----+----+         +----+----+
        |         |         |         |
        v         v         v         v
      Pod A     Pod B     Pod C     Pod D
      .1.2      .1.3      .2.2      .2.3
```

Check node Pod CIDR information:

```bash
kubectl get nodes -o wide
```

```bash
kubectl get node <node-name> \
  -o jsonpath='{.spec.podCIDR}{"\n"}'
```

Check Pod IP addresses:

```bash
kubectl get pods -A -o wide
```

**Important:** Pod CIDR allocation and address management depend on the cluster and CNI implementation. Not every cluster allocates Pod CIDRs in the same way. For example, Amazon VPC CNI manages Pod IP allocation through VPC networking rather than a conventional overlay Pod CIDR model.

---

## 14. Common Pod Networking Problems

| Problem | Possible Cause | What to Check |
|---|---|---|
| Pod has no IP address | CNI plugin failure | CNI Pods and node logs |
| Pod stuck in ContainerCreating | Network setup failure | Pod events and runtime logs |
| Pods on same node cannot communicate | Local CNI or network configuration issue | Interfaces, routes, CNI logs |
| Pods across nodes cannot communicate | Routing, overlay, firewall, or MTU issue | Node routes and CNI configuration |
| Pod cannot reach external network | Routing, NAT, firewall, or egress configuration | Node routes and network policies |
| Pod IP changes after recreation | New Pod receives a new IP | Use a Service for stable access |
| `ping` fails | ICMP blocked or unsupported | Test application connectivity |
| CNI Pods are not running | Configuration or image problem | DaemonSet and node events |

### Useful diagnostic commands

```bash
kubectl get pods -A -o wide
```

```bash
kubectl describe pod <pod-name>
```

```bash
kubectl get nodes -o wide
```

```bash
kubectl get events -A --sort-by=.metadata.creationTimestamp
```

```bash
kubectl logs -n kube-system <cni-pod-name>
```

The CNI Pod namespace and log locations depend on the networking implementation.

---

## 15. Quick Revision

| Concept | Key Point |
|---|---|
| Pod IP | Every Pod receives its own IP address. |
| Network Namespace | Containers in the same Pod share one network namespace. |
| `localhost` | Containers in the same Pod can communicate through localhost. |
| Pod-to-Pod | Pods can communicate across nodes without NAT under the Kubernetes networking model. |
| CNI | Standard interface used by container runtimes to configure networking. |
| CNI ADD | Configures network connectivity. |
| CNI DEL | Removes network configuration. |
| veth pair | Virtual connection between network namespaces. |
| Overlay | Encapsulates traffic to transport it between nodes. |
| Direct routing | Routes Pod traffic through the underlying network. |
| Pod CIDR | IP address range used for Pods. |
| kube-proxy | Implements Service networking in clusters using kube-proxy. |
| CSI | Provides storage integration. |

---

## 16. Official Documentation

1. [Kubernetes – Cluster Networking](https://kubernetes.io/docs/concepts/cluster-administration/networking/)
2. [Kubernetes – Network Plugins](https://kubernetes.io/docs/concepts/extend-kubernetes/compute-storage-net/network-plugins/)
3. [CNI – Container Network Interface Specification](https://github.com/containernetworking/cni)
4. [Kubernetes – Debugging Services](https://kubernetes.io/docs/tasks/debug/debug-application/debug-service/)
5. [Kubernetes – Network Policies](https://kubernetes.io/docs/concepts/services-networking/network-policies/)

**Final takeaway:** Kubernetes provides a networking model, while CNI implementations provide Pod connectivity. Understanding Pod IPs, network namespaces, veth pairs, Pod CIDRs, and cross-node traffic is essential before learning how to restrict traffic using NetworkPolicies.
