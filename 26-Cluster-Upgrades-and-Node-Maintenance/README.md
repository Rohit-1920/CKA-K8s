# ☸️ Kubernetes Cluster Upgrades and Node Maintenance

> Learn how to upgrade Kubernetes clusters using kubeadm and Amazon EKS, maintain worker nodes safely, and manage workloads during planned maintenance.

---

## 1. What is a Kubernetes Cluster Upgrade?

A Kubernetes cluster upgrade means moving the cluster components from one Kubernetes version to another.

For example:

```text
Kubernetes v1.36
       |
       | Upgrade
       v
Kubernetes v1.37
```

A cluster upgrade may involve:

- Kubernetes control plane components.
- kubelet on control-plane and worker nodes.
- kubectl.
- Container runtime compatibility.
- Kubernetes add-ons such as CoreDNS and kube-proxy.
- CNI plugins and other networking components.

**Important:** Upgrading the control plane does not automatically upgrade every worker node or add-on.

---

## 2. Kubernetes Cluster Architecture

Before upgrading, understand which components are running on the control plane and worker nodes.

```text
                 Kubernetes Cluster
                         |
          +--------------+--------------+
          |                             |
          v                             v
   Control Plane                    Worker Nodes
          |                             |
   +------+------+              +-------+-------+
   |      |      |              |       |       |
 API   Scheduler Controller   kubelet kubelet kubelet
Server          Manager         |       |       |
   |                            v       v       v
 etcd                         Pods    Pods    Pods
```

### Control Plane Components

| Component | Responsibility |
|---|---|
| kube-apiserver | Exposes the Kubernetes API |
| etcd | Stores cluster state |
| kube-scheduler | Assigns Pods to nodes |
| kube-controller-manager | Runs controllers |
| cloud-controller-manager | Integrates with cloud providers when used |

### Worker Node Components

| Component | Responsibility |
|---|---|
| kubelet | Communicates with API server and manages Pods |
| kube-proxy | Implements Service networking when deployed |
| Container Runtime | Runs containers, such as containerd |

---

## 3. Kubernetes Versioning

Kubernetes follows semantic versioning.

Example:

```text
v1.37.2
 | | |
 | | +---- Patch version
 | +------ Minor version
 +-------- Major version
```

| Version Type | Meaning |
|---|---|
| Major | Major architectural changes |
| Minor | New features and changes |
| Patch | Bug fixes and security fixes |

### Upgrade Example

```text
v1.36.0 → v1.36.1    Patch upgrade
v1.36.1 → v1.37.0    Minor upgrade
```

**Important:** Kubernetes does not support arbitrary version jumps. Follow the supported upgrade path and version-skew policy.

For kubeadm upgrades, minor versions are upgraded sequentially.

Example:

```text
v1.35 → v1.36 → v1.37
```

Do not skip directly from v1.35 to v1.37.

---

## 4. Kubernetes Version Skew Policy

Kubernetes components do not always need to run at exactly the same version.

However, supported version differences must be followed.

| Component | Version Relationship |
|---|---|
| kube-apiserver | Control-plane version |
| kubelet | Must not be newer than kube-apiserver |
| kubectl | Supports a limited version difference from API server |
| kube-controller-manager | Must follow supported API server version-skew rules |
| kube-scheduler | Must follow supported API server version-skew rules |

**Remember:** kubelet must never be newer than the API server.

Always check the official version-skew policy before upgrading.

---

# Part A – Kubernetes Cluster Upgrade Using kubeadm

## 5. What is kubeadm?

`kubeadm` is a Kubernetes tool used to bootstrap and manage Kubernetes clusters.

It helps with:

- Initializing a control-plane node.
- Joining worker nodes.
- Managing certificates.
- Upgrading Kubernetes clusters.
- Managing cluster lifecycle operations.

For kubeadm-based clusters, the upgrade process is performed node by node.

---

## 6. Pre-Upgrade Checks

Before upgrading, inspect the existing cluster.

### Step 1: Check Kubernetes Version

```bash
kubectl version
```

Check the nodes:

```bash
kubectl get nodes -o wide
```

### Step 2: Check Node Status

```bash
kubectl get nodes
```

Expected:

```text
NAME           STATUS   ROLES           VERSION
control-plane  Ready    control-plane   v1.36.x
worker-1       Ready    <none>          v1.36.x
worker-2       Ready    <none>          v1.36.x
```

### Step 3: Check Running Workloads

```bash
kubectl get pods -A
```

Check deployments:

```bash
kubectl get deployments -A
```

### Step 4: Check kubeadm Version

On the control-plane node:

```bash
kubeadm version
```

### Step 5: Check Available Upgrade Versions

```bash
sudo kubeadm upgrade plan
```

This displays available upgrade versions and upgrade information.

**Important:** Back up etcd and important application data before upgrading. Review the official upgrade instructions for your specific Kubernetes version.

---

## 7. kubeadm Upgrade Architecture

A simplified upgrade process:

```text
          Existing Cluster
                 |
                 v
        Check Current Version
                 |
                 v
         Check Upgrade Plan
                 |
                 v
       Upgrade First Control Plane
                 |
                 v
       Upgrade Additional Control
             Plane Nodes
                 |
                 v
         Upgrade Worker Nodes
                 |
                 v
        Verify Cluster Health
```

The first control-plane node is upgraded before the remaining nodes.

---

## 8. Upgrade the First Control-Plane Node

Assume the cluster currently runs Kubernetes v1.36 and you want to upgrade to v1.37.

The following example uses Ubuntu/Debian with APT and a version-specific Kubernetes package repository.

### Step 1: Check Available kubeadm Versions

```bash
apt-cache madison kubeadm
```

Find the target version you want to install.

### Step 2: Install the Target kubeadm Version

Example:

```bash
sudo apt-mark unhold kubeadm

sudo apt-get update

sudo apt-get install -y kubeadm='1.37.x-*'

sudo apt-mark hold kubeadm
```

Replace `1.37.x-*` with the actual available package version.

### Step 3: Check Upgrade Plan

```bash
sudo kubeadm upgrade plan
```

### Step 4: Apply the Upgrade

```bash
sudo kubeadm upgrade apply v1.37.x
```

This upgrades the control-plane components managed by kubeadm and updates the cluster configuration.

### Step 5: Upgrade kubelet and kubectl

```bash
sudo apt-mark unhold kubelet kubectl

sudo apt-get update

sudo apt-get install -y kubelet='1.37.x-*' kubectl='1.37.x-*'

sudo apt-mark hold kubelet kubectl
```

### Step 6: Restart kubelet

```bash
sudo systemctl daemon-reload

sudo systemctl restart kubelet
```

### Step 7: Verify

```bash
kubectl get nodes
```

```bash
kubectl get pods -A
```

**Remember:** `kubeadm upgrade apply` is run on the first control-plane node. It does not automatically upgrade kubelet packages on the nodes.

---

## 9. Upgrade Additional Control-Plane Nodes

In a highly available cluster, additional control-plane nodes must also be upgraded.

On each additional control-plane node:

### Step 1: Upgrade kubeadm

Install the target kubeadm package version.

### Step 2: Upgrade the Local Node Configuration

```bash
sudo kubeadm upgrade node
```

This upgrades the local node's control-plane configuration.

### Step 3: Upgrade kubelet and kubectl

Install the target versions using the package manager.

### Step 4: Restart kubelet

```bash
sudo systemctl daemon-reload

sudo systemctl restart kubelet
```

Repeat for each additional control-plane node.

---

## 10. Upgrade Worker Nodes

Worker nodes are upgraded individually.

### Step 1: Cordon the Worker Node

From a machine with cluster administrator access:

```bash
kubectl cordon worker-1
```

This prevents new Pods from being scheduled on the node.

### Step 2: Drain the Worker Node

```bash
kubectl drain worker-1 --ignore-daemonsets
```

This evicts eligible Pods from the node so maintenance can be performed.

If Pods use `emptyDir` and you have confirmed that deleting this local data is acceptable:

```bash
kubectl drain worker-1 --ignore-daemonsets --delete-emptydir-data
```

**Important:**

- DaemonSet-managed Pods are not removed by normal drain behavior.
- PodDisruptionBudgets can block eviction.
- Unmanaged Pods may require additional handling.
- Do not bypass disruption protections without understanding the impact.

### Step 3: Upgrade kubeadm

On the worker node, install the target kubeadm version.

### Step 4: Upgrade the Node Configuration

```bash
sudo kubeadm upgrade node
```

### Step 5: Upgrade kubelet

Install the target kubelet package version.

### Step 6: Restart kubelet

```bash
sudo systemctl daemon-reload

sudo systemctl restart kubelet
```

### Step 7: Uncordon the Node

```bash
kubectl uncordon worker-1
```

The node becomes schedulable again.

### Step 8: Verify

```bash
kubectl get nodes
```

Repeat the process for each worker node.

---

## 11. kubeadm Upgrade Summary

| Node Type | Upgrade Commands |
|---|---|
| First control plane | `kubeadm upgrade apply` |
| Additional control plane | `kubeadm upgrade node` |
| Worker node | `kubeadm upgrade node` |
| All nodes | Upgrade kubelet package and restart kubelet |
| Worker maintenance | Cordon, drain, upgrade, uncordon |

**Remember:** The first control-plane node uses `kubeadm upgrade apply`. Other nodes use `kubeadm upgrade node`.

---

# Part B – Kubernetes Node Maintenance

## 12. What is Node Maintenance?

Node maintenance means temporarily taking a node out of normal workload scheduling to perform operations such as:

- OS patching.
- Kernel upgrades.
- Kubernetes upgrades.
- Hardware maintenance.
- Troubleshooting.
- Node replacement.

During maintenance, we need to protect running workloads and avoid unnecessary application downtime.

Kubernetes provides three important commands:

| Command | Purpose |
|---|---|
| cordon | Prevent new Pods from being scheduled |
| drain | Evict eligible Pods from the node |
| uncordon | Allow Pods to be scheduled again |

---

## 13. Cordon a Node

```bash
kubectl cordon worker-1
```

Cordon marks a node as unschedulable.

```text
Before Cordon:

worker-1: Ready, Schedulable
       |
       v
New Pods can be scheduled


After Cordon:

worker-1: Ready, Unschedulable
       |
       v
New Pods cannot be scheduled
Existing Pods continue running
```

Check the node:

```bash
kubectl get nodes
```

The node will show:

```text
worker-1   Ready,SchedulingDisabled
```

**Important:** Cordon does not evict existing Pods.

---

## 14. Drain a Node

```bash
kubectl drain worker-1 --ignore-daemonsets
```

Drain performs a controlled eviction of eligible Pods.

```text
             kubectl drain
                   |
                   v
          Evict eligible Pods
                   |
                   v
        Workloads recreated elsewhere
                   |
                   v
           Node is drained
```

What happens to Pods?

| Pod Type | Drain Behavior |
|---|---|
| Deployment-managed Pod | Usually recreated on another suitable node |
| ReplicaSet-managed Pod | Usually recreated on another suitable node |
| StatefulSet Pod | Can be recreated according to StatefulSet behavior |
| DaemonSet Pod | Ignored with `--ignore-daemonsets` |
| Static Pod | Not managed through normal eviction |
| Unmanaged Pod | May require `--force` |

**Important:** A drain operation does not guarantee that every Pod will move successfully. Scheduling constraints, storage attachment, resource availability and PDBs can affect the process.

---

## 15. Uncordon a Node

After maintenance:

```bash
kubectl uncordon worker-1
```

This makes the node schedulable again.

```text
       Node Maintenance Completed
                   |
                   v
          kubectl uncordon
                   |
                   v
           Node is schedulable
                   |
                   v
        New Pods can be scheduled
```

Uncordon does not automatically move Pods back to that node.

---

## 16. Complete Node Maintenance Workflow

```text
              Select Node
                   |
                   v
            kubectl cordon
                   |
                   v
             kubectl drain
                   |
                   v
         Perform Maintenance
                   |
          +--------+--------+
          |                 |
          v                 v
      OS Update       K8s Upgrade
          |                 |
          +--------+--------+
                   |
                   v
          Verify Node Health
                   |
                   v
           kubectl uncordon
                   |
                   v
          Node Ready Again
```

Commands:

```bash
kubectl cordon worker-1

kubectl drain worker-1 --ignore-daemonsets

# Perform maintenance

kubectl get nodes

kubectl uncordon worker-1
```

---

## 17. PodDisruptionBudget (PDB)

A PodDisruptionBudget helps protect application availability during voluntary disruptions.

For example, suppose an application has three replicas.

```text
             Application
                  |
       +----------+----------+
       |          |          |
       v          v          v
     Pod-1      Pod-2      Pod-3

              3 Replicas
```

You want at least two Pods to remain available during maintenance.

Create a PDB:

```yaml
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata:
  name: frontend-pdb
spec:
  minAvailable: 2
  selector:
    matchLabels:
      app: frontend
```

Apply:

```bash
kubectl apply -f pdb.yaml
```

Check:

```bash
kubectl get pdb
```

### minAvailable vs maxUnavailable

| Field | Meaning |
|---|---|
| minAvailable | Minimum number of Pods that must remain available |
| maxUnavailable | Maximum number of Pods that can be unavailable |

Example:

```yaml
spec:
  minAvailable: 2
```

Means at least two selected Pods should remain available during voluntary disruptions.

**Important:** PDBs can block `kubectl drain` if evicting a Pod would violate the budget. A PDB does not prevent involuntary disruptions such as node failure.

---

# Part C – Amazon EKS Cluster Upgrade

## 18. What is Amazon EKS?

Amazon Elastic Kubernetes Service (EKS) is AWS's managed Kubernetes service.

AWS manages the Kubernetes control plane, while customers manage worker compute resources and workloads.

```text
                  Amazon EKS
                      |
          +-----------+-----------+
          |                       |
          v                       v
    AWS Managed               Customer
    Control Plane             Managed Nodes
          |                       |
    +-----+------+          +------+------+
    |     |      |          |      |      |
   API   etcd  Scheduler   kubelet kubelet kubelet
   Server                   |      |      |
                            v      v      v
                           Pods   Pods   Pods
```

### EKS Responsibilities

| Component | Managed By |
|---|---|
| Kubernetes API Server | AWS |
| etcd | AWS |
| Control-plane availability | AWS |
| Worker nodes | Customer / AWS managed node groups |
| Application workloads | Customer |
| Cluster add-ons | Customer manages versions and configuration |
| Networking configuration | Customer, with AWS-managed infrastructure components |

**Important:** EKS manages the control plane, but you are still responsible for planning and coordinating node and add-on upgrades.

---

## 19. EKS Upgrade Architecture

EKS upgrades are performed in stages.

```text
             Existing EKS Cluster
                      |
                      v
             Check Cluster Version
                      |
                      v
             Review Compatibility
                      |
                      v
              Upgrade Control Plane
                      |
                      v
             Upgrade Managed Nodes
                      |
                      v
              Upgrade EKS Add-ons
                      |
                      v
           Upgrade Other Components
                      |
                      v
              Verify Cluster Health
```

Unlike a kubeadm cluster, you do not SSH into the EKS control-plane nodes and upgrade the API server yourself.

AWS manages the control-plane upgrade through the EKS service.

---

## 20. EKS Upgrade Step-by-Step

Assume your cluster currently runs Kubernetes v1.36 and you want to upgrade to v1.37.

The commands below use AWS CLI and assume you have the necessary IAM permissions and AWS CLI configuration.

### Step 1: Check Existing Cluster Version

```bash
aws eks describe-cluster \
  --name my-cluster \
  --region ap-south-1 \
  --query "cluster.version"
```

Example output:

```text
"1.36"
```

Check cluster details:

```bash
aws eks describe-cluster \
  --name my-cluster \
  --region ap-south-1
```

### Step 2: Check Upgrade Compatibility

Before upgrading, verify:

- Target Kubernetes version support.
- Add-on compatibility.
- Node group compatibility.
- API deprecations.
- Workload compatibility.
- Networking and storage compatibility.

Check supported Kubernetes versions and upgrade paths in the AWS EKS documentation.

### Step 3: Review EKS Upgrade Insights

EKS provides upgrade insights to identify potential upgrade issues.

In the AWS Console:

```text
EKS
 |
 +-- Clusters
       |
       +-- Select Cluster
              |
              +-- Upgrade Insights
```

Review the findings before proceeding.

### Step 4: Back Up Important Data

Back up important application data and persistent volumes according to your storage and backup strategy.

For example:

- EBS volume snapshots.
- EFS backups.
- Database backups.
- Kubernetes application manifests.
- Important cluster configuration.

**Remember:** An EKS control-plane upgrade is not a substitute for application data backups.

### Step 5: Upgrade the EKS Control Plane

Use AWS CLI:

```bash
aws eks update-cluster-version \
  --name my-cluster \
  --kubernetes-version 1.37 \
  --region ap-south-1
```

This starts the control-plane upgrade.

Check upgrade status:

```bash
aws eks describe-update \
  --name my-cluster \
  --update-id UPDATE_ID \
  --region ap-south-1
```

You can also monitor the cluster in the AWS Console.

**Important:** The command starts an asynchronous update. Wait for the update to complete successfully before upgrading node groups.

### Step 6: Upgrade Managed Node Groups

After the control plane is upgraded, upgrade the managed node groups.

List node groups:

```bash
aws eks list-nodegroups \
  --cluster-name my-cluster \
  --region ap-south-1
```

Check node group details:

```bash
aws eks describe-nodegroup \
  --cluster-name my-cluster \
  --nodegroup-name my-nodegroup \
  --region ap-south-1
```

Start node group version update:

```bash
aws eks update-nodegroup-version \
  --cluster-name my-cluster \
  --nodegroup-name my-nodegroup \
  --kubernetes-version 1.37 \
  --region ap-south-1
```

This starts an asynchronous managed node group update.

AWS manages the rolling replacement of nodes according to the node group's update configuration.

**Important:**

- Check the node group's scaling and update configuration.
- Ensure sufficient capacity for workload availability.
- Review PodDisruptionBudgets.
- Check storage and application scheduling constraints.
- Update self-managed nodes separately if your cluster uses them.

### Step 7: Upgrade EKS Add-ons

EKS add-ons include components such as:

| Add-on | Purpose |
|---|---|
| VPC CNI | Pod networking |
| CoreDNS | Cluster DNS |
| kube-proxy | Service networking |
| EBS CSI Driver | EBS persistent volume integration |

List installed add-ons:

```bash
aws eks list-addons \
  --cluster-name my-cluster \
  --region ap-south-1
```

Check available versions:

```bash
aws eks describe-addon-versions \
  --addon-name vpc-cni \
  --kubernetes-version 1.37 \
  --region ap-south-1
```

Check the installed add-on:

```bash
aws eks describe-addon \
  --cluster-name my-cluster \
  --addon-name vpc-cni \
  --region ap-south-1
```

Upgrade an add-on:

```bash
aws eks update-addon \
  --cluster-name my-cluster \
  --addon-name vpc-cni \
  --addon-version ADDON_VERSION \
  --region ap-south-1
```

Replace `ADDON_VERSION` with a compatible version.

Repeat for the other installed add-ons.

**Important:** Check compatibility and configuration conflicts before upgrading. An add-on update can require conflict resolution if its configuration differs from the EKS-managed configuration.

### Step 8: Upgrade Other Cluster Components

Depending on your cluster setup, also review:

- Self-managed node groups.
- Fargate workloads and related configurations.
- AWS Load Balancer Controller.
- Cluster Autoscaler or Karpenter.
- EBS CSI driver if installed separately.
- Metrics Server.
- Monitoring and logging agents.
- CNI and other networking components.

Not every component is an EKS-managed add-on. Some are installed and upgraded separately using Helm or other deployment tools.

### Step 9: Update kubectl

Check the current version:

```bash
kubectl version
```

Install a kubectl version supported by the upgraded API server.

For example, if the cluster is running v1.37, use a compatible kubectl version within the Kubernetes version-skew policy.

### Step 10: Verify the EKS Cluster

Check the cluster version:

```bash
aws eks describe-cluster \
  --name my-cluster \
  --region ap-south-1 \
  --query "cluster.version"
```

Check nodes:

```bash
kubectl get nodes -o wide
```

Check workloads:

```bash
kubectl get pods -A
```

Check add-ons:

```bash
aws eks list-addons \
  --cluster-name my-cluster \
  --region ap-south-1
```

Check cluster events:

```bash
kubectl get events -A --sort-by=.lastTimestamp
```

---

## 21. EKS Node Maintenance

Node maintenance in EKS depends on the node type.

### A. EKS Managed Node Groups

AWS manages the EC2 instance lifecycle and rolling node replacement for managed node group updates.

You can also use Kubernetes node maintenance commands when you need to perform controlled maintenance.

```bash
kubectl cordon <node-name>

kubectl drain <node-name> --ignore-daemonsets
```

After maintenance:

```bash
kubectl uncordon <node-name>
```

For managed node groups, be careful not to manually terminate instances without understanding the node group's desired capacity and replacement behavior.

### B. Self-Managed Node Groups

For self-managed nodes, you are responsible for:

- Updating the launch template or AMI.
- Replacing old EC2 instances.
- Draining workloads.
- Ensuring new instances join the cluster.
- Verifying node health.

A typical replacement workflow:

```text
      Existing EC2 Worker Node
                 |
                 v
           Cordon Node
                 |
                 v
           Drain Workloads
                 |
                 v
        Launch Updated EC2 Node
                 |
                 v
          New Node Joins EKS
                 |
                 v
          Verify Node Readiness
                 |
                 v
       Retire Old Node Safely
```

### C. EKS Fargate

Fargate does not expose worker nodes for normal node-level maintenance.

AWS manages the underlying compute infrastructure. You manage the Pods and their configuration.

---

## 22. kubeadm vs Amazon EKS Upgrade

| Feature | kubeadm Cluster | Amazon EKS |
|---|---|---|
| Control-plane management | You manage it | AWS manages it |
| Control-plane upgrade | `kubeadm upgrade apply` | `aws eks update-cluster-version` |
| Worker upgrade | Upgrade kubeadm and kubelet | Update node groups or replace self-managed nodes |
| Node maintenance | Cordon and drain | Cordon and drain when applicable |
| etcd backup | Managed by cluster administrator | AWS manages the control-plane etcd |
| Add-on upgrades | Administrator-managed | EKS add-ons or separately installed components |
| Infrastructure management | You manage infrastructure | AWS manages EKS control-plane infrastructure |

**Key difference:** With kubeadm, you manage the Kubernetes control plane and its upgrade process. With EKS, AWS manages the control plane, while you coordinate worker nodes, add-ons and workloads.

---

## 23. Important Commands – Quick Revision

| Command | Purpose |
|---|---|
| `kubectl get nodes` | List cluster nodes |
| `kubectl cordon NODE` | Mark node unschedulable |
| `kubectl drain NODE --ignore-daemonsets` | Evict eligible Pods |
| `kubectl uncordon NODE` | Make node schedulable |
| `kubectl get pdb` | List PodDisruptionBudgets |
| `kubeadm upgrade plan` | Check available kubeadm upgrades |
| `kubeadm upgrade apply VERSION` | Upgrade first control-plane node |
| `kubeadm upgrade node` | Upgrade local node configuration |
| `aws eks describe-cluster` | Inspect EKS cluster |
| `aws eks update-cluster-version` | Start EKS control-plane upgrade |
| `aws eks update-nodegroup-version` | Start managed node group upgrade |
| `aws eks list-addons` | List installed EKS add-ons |
| `aws eks update-addon` | Start EKS add-on upgrade |

---

## 24. Troubleshooting

| Problem | Possible Reason | What to Check |
|---|---|---|
| `kubeadm upgrade plan` fails | Unsupported version or configuration | Check current version and upgrade path |
| kubelet does not start | Version mismatch or configuration issue | Check `systemctl status kubelet` and logs |
| Node remains NotReady | CNI, kubelet or runtime issue | Check node conditions and system logs |
| Drain gets blocked | PDB or eviction restrictions | Inspect `kubectl get pdb` |
| Pods remain Pending | Insufficient capacity or scheduling constraints | Check `kubectl describe pod` |
| EKS control-plane upgrade fails | Compatibility or cluster health issue | Review EKS update status and upgrade insights |
| Managed node group update fails | Capacity, launch template or health issue | Inspect node group health and update errors |
| DNS fails after upgrade | CoreDNS or networking issue | Check CoreDNS Pods and logs |
| Applications become unavailable | Insufficient replicas or disruption protection | Check Deployments, PDBs and node capacity |

Useful commands:

```bash
kubectl describe node worker-1

kubectl get pods -A

kubectl get pdb -A

kubectl get events -A --sort-by=.lastTimestamp

sudo systemctl status kubelet

sudo journalctl -u kubelet -f
```

For EKS:

```bash
aws eks describe-update \
  --name my-cluster \
  --update-id UPDATE_ID \
  --region ap-south-1

aws eks describe-nodegroup \
  --cluster-name my-cluster \
  --nodegroup-name my-nodegroup \
  --region ap-south-1
```

---

## 25. Quick Revision

| Topic | Remember |
|---|---|
| kubeadm | Tool for bootstrapping and managing Kubernetes clusters |
| `kubeadm upgrade apply` | Used on the first control-plane node |
| `kubeadm upgrade node` | Used on additional control-plane and worker nodes |
| kubelet upgrade | Performed separately on each node |
| Cordon | Stops new Pods from being scheduled |
| Drain | Evicts eligible Pods for maintenance |
| Uncordon | Makes node schedulable again |
| PDB | Protects availability during voluntary disruptions |
| EKS control-plane upgrade | Managed through AWS EKS |
| EKS managed node group upgrade | Managed through node group update |
| EKS add-ons | Must be checked and upgraded for compatibility |
| Version skew | Kubernetes components must follow supported version relationships |

---

## 26. Official Documentation

### Kubernetes

- [Kubernetes Cluster Upgrade with kubeadm](https://kubernetes.io/docs/tasks/administer-cluster/kubeadm/kubeadm-upgrade/)
- [Kubernetes Version Skew Policy](https://kubernetes.io/releases/version-skew-policy/)
- [Safely Drain a Node](https://kubernetes.io/docs/tasks/administer-cluster/safely-drain-node/)
- [Pod Disruption Budgets](https://kubernetes.io/docs/concepts/workloads/pods/disruptions/)
- [kubectl Cordon](https://kubernetes.io/docs/reference/kubectl/generated/kubectl_cordon/)
- [kubectl Drain](https://kubernetes.io/docs/reference/kubectl/generated/kubectl_drain/)
- [kubectl Uncordon](https://kubernetes.io/docs/reference/kubectl/generated/kubectl_uncordon/)

### Amazon EKS

- [Update an Amazon EKS Cluster](https://docs.aws.amazon.com/eks/latest/userguide/update-cluster.html)
- [Update Managed Node Groups](https://docs.aws.amazon.com/eks/latest/userguide/update-managed-node-group.html)
- [Update EKS Add-ons](https://docs.aws.amazon.com/eks/latest/userguide/updating-an-add-on.html)
- [EKS Upgrade Insights](https://docs.aws.amazon.com/eks/latest/userguide/cluster-insights.html)
- [EKS Kubernetes Versions](https://docs.aws.amazon.com/eks/latest/userguide/kubernetes-versions.html)

---

**Final takeaway:** Understand the kubeadm upgrade lifecycle, the role of cordon/drain/uncordon, and how EKS separates AWS-managed control-plane upgrades from customer-managed node and add-on upgrades.
