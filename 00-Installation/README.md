# Kubernetes Installation

Kubernetes clusters can be created using different installation methods. This document covers two common approaches:

1. **kubeadm** – Install and configure a Kubernetes cluster manually on Linux machines.
2. **Amazon EKS** – Create and manage a Kubernetes cluster using AWS's managed Kubernetes service.

**Operating system focus:** The practical installation steps in this documentation primarily use Ubuntu Linux. Windows is covered as an optional administration workstation, with links to its official installation documentation.

---

# Part 1: Kubernetes Installation Using kubeadm

## 1. What is kubeadm?

`kubeadm` is a command-line tool used to bootstrap and configure a Kubernetes cluster.

It automates the process of setting up the Kubernetes control plane and joining worker nodes to the cluster.

Using kubeadm, we can:

- Initialize a Kubernetes control plane.
- Configure Kubernetes certificates and authentication.
- Generate the required Kubernetes configuration files.
- Join worker nodes to an existing cluster.
- Upgrade and manage the cluster lifecycle.

### Important Tools

| Tool | Purpose |
|---|---|
| kubeadm | Initializes and configures the cluster |
| kubelet | Runs on every node and manages Pods |
| kubectl | Communicates with the Kubernetes API server |
| containerd | Runs containers on Kubernetes nodes |
| CNI plugin | Provides Pod networking |

## 2. kubeadm Cluster Architecture

A Kubernetes cluster installed using kubeadm consists of one Control Plane Node and multiple Worker Nodes.

The Control Plane manages the cluster, while Worker Nodes run application workloads inside Pods.

### 2.1 Architecture Diagram

```text
                       +----------------------+
                       |     CONTROL PLANE    |
                       |                      |
                       |  +----------------+  |
                       |  |   API Server   |  |
                       |  +----------------+  |
                       |          |           |
                       |  +----------------+  |
                       |  |   Scheduler    |  |
                       |  +----------------+  |
                       |          |           |
                       |  +----------------+  |
                       |  |  Controller    |  |
                       |  |   Manager      |  |
                       |  +----------------+  |
                       |          |           |
                       |  +----------------+  |
                       |  |      etcd      |  |
                       |  +----------------+  |
                       +----------+-----------+
                                  |
                    Kubernetes API Communication
                         /                 \
                        /                   \
                       v                     v
          +------------------------+  +------------------------+
          |      WORKER NODE 1     |  |      WORKER NODE 2     |
          |                        |  |                        |
          |  +------------------+  |  |  +------------------+  |
          |  |     kubelet      |  |  |  |     kubelet      |  |
          |  +------------------+  |  |  +------------------+  |
          |                        |  |                        |
          |  +------------------+  |  |  +------------------+  |
          |  |    kube-proxy    |  |  |  |    kube-proxy    |  |
          |  +------------------+  |  |  +------------------+  |
          |                        |  |                        |
          |  +------------------+  |  |  +------------------+  |
          |  |    containerd    |  |  |  |    containerd    |  |
          |  +------------------+  |  |  +------------------+  |
          |                        |  |                        |
          |  +------------------+  |  |  +------------------+  |
          |  |   CNI Plugin     |  |  |  |   CNI Plugin     |  |
          |  +------------------+  |  |  +------------------+  |
          |                        |  |                        |
          |  +------------------+  |  |  +------------------+  |
          |  |       Pod        |  |  |  |       Pod        |  |
          |  |   Application    |  |  |  |   Application    |  |
          |  |   Container      |  |  |  |   Container      |  |
          |  +------------------+  |  |  +------------------+  |
          +------------------------+  +------------------------+
```

### 2.2 Control Plane Components

| Component | Responsibility |
|---|---|
| API Server | Entry point for Kubernetes API requests and communication |
| etcd | Stores cluster state and configuration data |
| Scheduler | Assigns newly created Pods to suitable worker nodes |
| Controller Manager | Runs controllers to maintain the desired cluster state |

### 2.3 Worker Node Components

| Component | Responsibility |
|---|---|
| kubelet | Communicates with the API Server and ensures assigned Pods are running |
| kube-proxy | Manages network rules for Kubernetes Services |
| containerd | Container runtime responsible for running containers |
| CNI Plugin | Provides networking and IP addresses to Pods |
| Pods | Run application containers |

### 2.4 How the Architecture Works

1. The administrator sends a request to the API Server using kubectl.
2. The API Server processes the request and stores the cluster state in etcd.
3. The Scheduler selects a suitable worker node for a newly created Pod.
4. The API Server records the selected worker node.
5. The kubelet on that worker node detects the Pod assignment.
6. kubelet communicates with containerd to start the application container.
7. The CNI plugin provides networking to the Pod.
8. kubelet reports the Pod status back to the API Server.

### 2.5 Important Points

- The Control Plane manages the Kubernetes cluster.
- Worker Nodes execute application workloads.
- The API Server is the central communication point.
- etcd stores the cluster state.
- Scheduler selects the worker node for a Pod.
- kubelet manages Pods on its assigned node.
- containerd runs containers.
- CNI provides Pod networking.
- kube-proxy manages Service networking rules.

**Note:** This is a single-control-plane architecture. It is suitable for learning and lab environments, but production clusters commonly use multiple control-plane instances for high availability.

## 3. Prerequisites

For this installation, we will use Ubuntu Linux machines.

| Requirement | Recommendation |
|---|---|
| Operating system | Ubuntu 24.04 LTS |
| Control plane CPU | 2 CPUs or more |
| Memory | 2 GB or more per machine |
| Container runtime | containerd |
| Network | Connectivity between all nodes |
| Hostname | Unique on every node |
| Swap | Disabled for this setup |

We need:

- One control-plane node.
- Two worker nodes.
- Network connectivity between all nodes.
- Sudo privileges.

**Note:** These are learning-lab minimums, not production sizing recommendations.

## 4. Prepare the Linux Nodes

Perform the following steps on every node, including the control plane and workers.

### 4.1 Update the system

```bash
sudo apt update
sudo apt upgrade -y
```

Updates the package index and installs available system updates.

### 4.2 Set unique hostnames

On the control-plane node:

```bash
sudo hostnamectl set-hostname control-plane
```

On worker node 1:

```bash
sudo hostnamectl set-hostname worker-1
```

On worker node 2:

```bash
sudo hostnamectl set-hostname worker-2
```

Each node must have a unique hostname.

### 4.3 Disable swap

```bash
sudo swapoff -a
```

This disables swap immediately.

To disable swap permanently, edit:

```bash
sudo nano /etc/fstab
```

Comment out the swap entry by adding `#` at the beginning of its line.

Kubernetes requires swap to be disabled for this standard kubeadm configuration.

### 4.4 Load required kernel modules

```bash
sudo modprobe overlay
sudo modprobe br_netfilter
```

- `overlay`: Supports overlay filesystems used by container storage.
- `br_netfilter`: Allows bridged network traffic to be processed by iptables.

Make these modules load automatically after reboot:

```bash
cat <<EOF | sudo tee /etc/modules-load.d/k8s.conf
overlay
br_netfilter
EOF
```

### 4.5 Configure network parameters

```bash
cat <<EOF | sudo tee /etc/sysctl.d/k8s.conf
net.bridge.bridge-nf-call-iptables = 1
net.bridge.bridge-nf-call-ip6tables = 1
net.ipv4.ip_forward = 1
EOF
```

Apply the settings:

```bash
sudo sysctl --system
```

These settings enable the network forwarding and packet filtering required by Kubernetes networking.

## 5. Install containerd

Kubernetes requires a container runtime to run containers.

We will use containerd.

### 5.1 Install containerd

```bash
sudo apt update
sudo apt install -y containerd
```

### 5.2 Generate the containerd configuration

```bash
sudo mkdir -p /etc/containerd

sudo containerd config default | sudo tee /etc/containerd/config.toml
```

This generates the default containerd configuration file.

### 5.3 Enable systemd cgroup driver

Open the configuration:

```bash
sudo nano /etc/containerd/config.toml
```

Find:

```toml
SystemdCgroup = false
```

Change it to:

```toml
SystemdCgroup = true
```

The systemd cgroup driver allows containerd and kubelet to use the same cgroup management approach.

### 5.4 Restart containerd

```bash
sudo systemctl restart containerd
sudo systemctl enable containerd
```

Verify:

```bash
sudo systemctl status containerd
```

## 6. Install kubeadm, kubelet and kubectl

Install these tools on every Linux node.

### 6.1 Install dependencies

```bash
sudo apt update

sudo apt install -y apt-transport-https ca-certificates curl gpg
```

### 6.2 Add the Kubernetes package repository

Create the keyring directory:

```bash
sudo mkdir -p -m 755 /etc/apt/keyrings
```

Download and add the repository signing key:

```bash
curl -fsSL https://pkgs.k8s.io/core:/stable:/v1.37/deb/Release.key | \
sudo gpg --dearmor -o /etc/apt/keyrings/kubernetes-apt-keyring.gpg
```

Add the Kubernetes repository:

```bash
echo 'deb [signed-by=/etc/apt/keyrings/kubernetes-apt-keyring.gpg] https://pkgs.k8s.io/core:/stable:/v1.37/deb/ /' | \
sudo tee /etc/apt/sources.list.d/kubernetes.list
```

### 6.3 Install Kubernetes components

```bash
sudo apt update

sudo apt install -y kubelet kubeadm kubectl
```

**What do these components do?**

- `kubeadm`: Initializes the cluster and joins nodes.
- `kubelet`: Communicates with the API Server and manages Pods on its node.
- `kubectl`: Allows administrators to interact with the Kubernetes cluster.

### 6.4 Prevent automatic package upgrades

```bash
sudo apt-mark hold kubelet kubeadm kubectl
```

This prevents these packages from being upgraded automatically through normal package upgrades.

Verify the installation:

```bash
kubeadm version
kubelet --version
kubectl version --client
```

## 7. Initialize the Control Plane

Perform this step only on the control-plane node.

```bash
sudo kubeadm init --pod-network-cidr=10.244.0.0/16
```

### What happens during kubeadm init?

1. Performs preflight checks.
2. Generates Kubernetes certificates.
3. Configures the API Server.
4. Generates control-plane component manifests.
5. Starts the control-plane components.
6. Configures cluster authentication.
7. Generates a token and join command for additional nodes.

The `--pod-network-cidr` option specifies the IP address range used by the Pod network.

We are using `10.244.0.0/16` because the next step uses Flannel as the CNI plugin.

**Important:** Save the `kubeadm join` command printed at the end. We will use it on the worker nodes.

## 8. Configure kubectl

After initializing the control plane, configure kubectl for the current Linux user.

```bash
mkdir -p $HOME/.kube

sudo cp -i /etc/kubernetes/admin.conf $HOME/.kube/config

sudo chown $(id -u):$(id -g) $HOME/.kube/config
```

This copies the administrator kubeconfig file to the user's home directory.

Verify:

```bash
kubectl get nodes
```

The control-plane node may show `NotReady` because we have not installed a Pod network plugin yet.

## 9. Install a CNI Plugin

CNI stands for Container Network Interface.

A CNI plugin provides networking for Kubernetes Pods and enables communication between Pods across different nodes.

For this installation, we will use Flannel.

Apply the Flannel manifest:

```bash
kubectl apply -f https://github.com/flannel-io/flannel/releases/latest/download/kube-flannel.yml
```

Check the system Pods:

```bash
kubectl get pods -n kube-flannel
```

Check the nodes:

```bash
kubectl get nodes
```

Once networking is ready, the control-plane node should become `Ready`.

## 10. Join Worker Nodes

Move to each worker node.

Run the `kubeadm join` command generated during `kubeadm init`.

Example:

```bash
sudo kubeadm join <CONTROL_PLANE_IP>:6443 \
--token <TOKEN> \
--discovery-token-ca-cert-hash sha256:<HASH>
```

Replace the placeholders with the actual values generated by kubeadm.

The join operation:

1. Connects the worker to the control-plane API Server.
2. Validates the control-plane CA certificate.
3. Performs TLS bootstrap.
4. Registers the worker node with the cluster.

Run the command on both worker nodes.

If the original token expires, generate a new join command on the control plane:

```bash
sudo kubeadm token create --print-join-command
```

## 11. Verify the Cluster

Run these commands on the control-plane node.

### Check nodes

```bash
kubectl get nodes -o wide
```

### Check system Pods

```bash
kubectl get pods -A
```

### Check cluster information

```bash
kubectl cluster-info
```

### Check node details

```bash
kubectl describe node <NODE_NAME>
```

All three nodes should eventually show `Ready`.

## 12. Deploy a Test Application

Create an Nginx deployment:

```bash
kubectl create deployment nginx --image=nginx
```

Expose it using a NodePort service:

```bash
kubectl expose deployment nginx \
--port=80 \
--type=NodePort
```

Verify:

```bash
kubectl get deployments
kubectl get pods
kubectl get services
```

This confirms that the cluster can schedule and run an application.

## 13. Common Troubleshooting Commands

| Problem | Command |
|---|---|
| Check node status | `kubectl get nodes` |
| Check all Pods | `kubectl get pods -A` |
| Inspect a Pod | `kubectl describe pod <POD>` |
| Check kubelet | `sudo systemctl status kubelet` |
| Check containerd | `sudo systemctl status containerd` |
| View kubelet logs | `sudo journalctl -u kubelet -f` |
| Check container runtime | `sudo crictl info` |
| Check cluster events | `kubectl get events -A` |

## 14. Reset a kubeadm Node

If you want to reset a node and start again:

```bash
sudo kubeadm reset -f
```

Remove the local kubeconfig:

```bash
rm -rf $HOME/.kube
```

Additional CNI cleanup may be required before reusing the machine. Resetting a cluster does not automatically undo every network or runtime configuration change.

## 15. Windows as an Administration Workstation (Optional)

The kubeadm control plane and the standard worker-node setup in this guide use Linux.

However, you can use a Windows machine to manage the Linux cluster through kubectl.

Official Windows kubectl installation documentation:

[Install and Set Up kubectl on Windows](https://kubernetes.io/docs/tasks/tools/install-kubectl-windows/)

For example, after installing kubectl, open PowerShell:

```powershell
kubectl version --client
```

To access the Linux cluster, you need a kubeconfig file from the control plane.

The default Linux kubeconfig location is:

```bash
$HOME/.kube/config
```

The administrator configuration is:

```bash
/etc/kubernetes/admin.conf
```

**Security note:** `admin.conf` provides highly privileged cluster access. Avoid copying it to a personal workstation for routine administration. Use an appropriately restricted Kubernetes user or certificate-based identity instead.

Windows Server worker nodes are also supported in Kubernetes, but require additional configuration and are outside this basic Linux kubeadm lab.

---

# Part 2: Kubernetes Installation Using Amazon EKS

## 1. What is Amazon EKS?

Amazon Elastic Kubernetes Service (EKS) is a managed Kubernetes service provided by AWS.

AWS manages the Kubernetes control plane, including the API Server and its availability, while we configure and manage the worker compute resources and workloads.

With EKS, we do not manually initialize the control plane using kubeadm.

### kubeadm vs EKS

| Feature | kubeadm | Amazon EKS |
|---|---|---|
| Cluster management | Self-managed | AWS-managed control plane |
| Control plane | We configure and maintain it | AWS manages it |
| etcd | We manage it | AWS manages it |
| Worker nodes | We provision and manage them | Managed node groups or other compute options |
| API Server | We operate it | AWS operates it |
| Networking | We configure CNI | AWS VPC CNI is commonly used |
| Infrastructure | Linux machines or VMs | AWS infrastructure |

## 2. EKS Architecture

```text
                 ADMINISTRATOR
                       |
                     kubectl
                       |
                AWS IAM Authentication
                       |
                       v
              +----------------------+
              |   EKS CONTROL PLANE  |
              |                      |
              |  +----------------+  |
              |  |   API Server   |  |
              |  +----------------+  |
              |          |           |
              |  +----------------+  |
              |  |   Scheduler    |  |
              |  +----------------+  |
              |          |           |
              |  +----------------+  |
              |  |  Controller    |  |
              |  |   Manager      |  |
              |  +----------------+  |
              |          |           |
              |  +----------------+  |
              |  |      etcd      |  |
              |  +----------------+  |
              +----------+-----------+
                         |
                  AWS VPC Network
                         |
                 +-------+-------+
                 |               |
                 v               v
        +----------------+  +----------------+
        |  WORKER NODE 1 |  |  WORKER NODE 2 |
        |                |  |                |
        |    kubelet     |  |    kubelet     |
        |    kube-proxy  |  |    kube-proxy  |
        |    containerd  |  |    containerd  |
        |    VPC CNI     |  |    VPC CNI     |
        |                |  |                |
        |  +----------+  |  |  +----------+  |
        |  |   Pod    |  |  |  |   Pod    |  |
        |  +----------+  |  |  +----------+  |
        +----------------+  +----------------+
```

**Important:** The EKS control plane runs in AWS-managed infrastructure. Worker nodes run in your AWS account's VPC.

## 3. Prerequisites

Before creating an EKS cluster, we need:

- An AWS account.
- An IAM identity with the required permissions.
- AWS CLI.
- kubectl.
- eksctl.
- An AWS Region.
- Sufficient AWS service quotas and permissions.

For this lab, we will use:

| Configuration | Value |
|---|---|
| Region | ap-south-1 (Mumbai) |
| Cluster name | devops-eks-cluster |
| Node type | t3.medium |
| Desired nodes | 2 |
| Minimum nodes | 1 |
| Maximum nodes | 3 |
| Compute | EC2 managed node group |

**Cost warning:** EKS has control-plane charges, and EC2 instances, storage, networking, and other resources can incur additional costs. Delete the cluster after completing the lab.

## 4. Install AWS CLI on Linux

AWS CLI allows us to interact with AWS services from the terminal.

### 4.1 Download AWS CLI

For Linux x86_64 systems:

```bash
curl "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" \
-o "awscliv2.zip"
```

### 4.2 Unzip the downloaded file

```bash
sudo apt update
sudo apt install -y unzip

unzip awscliv2.zip
```

### 4.3 Install AWS CLI

```bash
sudo ./aws/install
```

### 4.4 Verify installation

```bash
aws --version
```

## 5. Configure AWS CLI

Run:

```bash
aws configure
```

Provide the requested values:

```text
AWS Access Key ID: <ACCESS_KEY>
AWS Secret Access Key: <SECRET_KEY>
Default region name: ap-south-1
Default output format: json
```

Use an appropriately authorized IAM identity. Prefer temporary credentials or IAM Identity Center where available instead of long-lived access keys.

Verify your identity:

```bash
aws sts get-caller-identity
```

This command displays information about the AWS identity currently being used.

## 6. Install kubectl on Linux

`kubectl` is the command-line tool used to communicate with the Kubernetes API Server.

Install a kubectl version within one minor version of your EKS cluster's Kubernetes version.

### 6.1 Download kubectl

For Linux x86_64:

```bash
curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl"
```

### 6.2 Download the checksum

```bash
curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl.sha256"
```

### 6.3 Verify the download

```bash
echo "$(cat kubectl.sha256)  kubectl" | sha256sum --check
```

### 6.4 Install kubectl

```bash
sudo install -o root -g root -m 0755 kubectl /usr/local/bin/kubectl
```

### 6.5 Verify installation

```bash
kubectl version --client
```

## 7. Install eksctl on Linux

`eksctl` is a command-line tool used to create and manage EKS clusters.

### 7.1 Download eksctl

For Linux AMD64:

```bash
ARCH=amd64
PLATFORM=$(uname -s)_$ARCH

curl -sLO "https://github.com/eksctl-io/eksctl/releases/latest/download/eksctl_$PLATFORM.tar.gz"
```

### 7.2 Extract the downloaded file

```bash
tar -xzf eksctl_${PLATFORM}.tar.gz -C /tmp
```

### 7.3 Install eksctl

```bash
sudo install -m 0755 /tmp/eksctl /usr/local/bin/eksctl
```

### 7.4 Verify installation

```bash
eksctl version
```

## 8. Create an EKS Cluster

Run the following command on your Linux terminal:

```bash
eksctl create cluster \
  --name devops-eks-cluster \
  --region ap-south-1 \
  --nodegroup-name workers \
  --node-type t3.medium \
  --nodes 2 \
  --nodes-min 1 \
  --nodes-max 3 \
  --managed
```

### What does this command do?

| Argument | Purpose |
|---|---|
| `create cluster` | Creates an EKS cluster |
| `--name` | Defines the cluster name |
| `--region` | Specifies the AWS Region |
| `--nodegroup-name` | Defines the managed node group name |
| `--node-type` | Specifies the EC2 instance type |
| `--nodes` | Sets the desired number of worker nodes |
| `--nodes-min` | Sets the minimum node count |
| `--nodes-max` | Sets the maximum node count |
| `--managed` | Creates an EKS managed node group |

`eksctl` provisions the required AWS resources, including the EKS control plane, networking resources, and managed node group.

Cluster creation can take several minutes.

## 9. Configure kubectl Access

After the cluster is created, configure your kubeconfig:

```bash
aws eks update-kubeconfig \
  --region ap-south-1 \
  --name devops-eks-cluster
```

This command updates the local kubeconfig file so kubectl can connect to the EKS cluster.

The kubeconfig is normally stored at:

```bash
$HOME/.kube/config
```

Verify the connection:

```bash
kubectl cluster-info
```

Check the nodes:

```bash
kubectl get nodes -o wide
```

Check all system Pods:

```bash
kubectl get pods -A
```

## 10. Understand EKS Networking

EKS commonly uses the AWS VPC CNI plugin for Pod networking.

The VPC CNI plugin allows Kubernetes Pods to receive IP addresses from the VPC network.

Important networking components include:

| Component | Purpose |
|---|---|
| VPC | Provides the network environment |
| Subnets | Provide IP address ranges for resources |
| Security Groups | Control network traffic |
| VPC CNI | Provides Pod networking |
| CoreDNS | Provides DNS service discovery |
| kube-proxy | Implements Kubernetes Service networking rules |

Check the installed EKS add-ons:

```bash
aws eks list-addons \
  --cluster-name devops-eks-cluster \
  --region ap-south-1
```

Check system Pods:

```bash
kubectl get pods -n kube-system
```

## 11. Deploy a Test Application

Create an Nginx deployment:

```bash
kubectl create deployment nginx --image=nginx
```

Expose it using a LoadBalancer service:

```bash
kubectl expose deployment nginx \
  --port=80 \
  --type=LoadBalancer
```

Check the service:

```bash
kubectl get services
```

Wait for the external address:

```bash
kubectl get svc nginx -w
```

Once an external address is assigned, open it in a browser to test the application.

**Note:** A LoadBalancer service can provision an AWS load balancer and incur additional charges. Delete the test service when finished.

## 12. Delete the EKS Cluster

After completing the lab, delete the cluster:

```bash
eksctl delete cluster \
  --name devops-eks-cluster \
  --region ap-south-1
```

Verify in the AWS Console that the resources created for the lab have been removed.

Check for any remaining load balancers, EBS volumes, Elastic IP addresses, or other billable resources.

## 13. Windows as an Optional EKS Administration Workstation

You can also manage an EKS cluster from Windows using PowerShell.

For Windows installations, refer to the official documentation:

- [AWS CLI for Windows](https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html)
- [Install kubectl on Windows](https://kubernetes.io/docs/tasks/tools/install-kubectl-windows/)
- [Install eksctl](https://eksctl.io/installation/)

After installing the tools, verify them in PowerShell:

```powershell
aws --version
kubectl version --client
eksctl version
```

Configure AWS credentials:

```powershell
aws configure
```

Configure access to the EKS cluster:

```powershell
aws eks update-kubeconfig --region ap-south-1 --name devops-eks-cluster
```

Verify:

```powershell
kubectl get nodes
```

The cluster itself remains hosted in AWS. PowerShell is simply being used to administer it.

---

# 3. Important Differences to Remember

| Topic | kubeadm | EKS |
|---|---|---|
| Cluster initialization | `kubeadm init` | `eksctl create cluster` |
| Add worker node | `kubeadm join` | Managed node group |
| Cluster access | Admin kubeconfig or configured user credentials | AWS IAM authentication and kubeconfig |
| Networking | Install a CNI plugin | Commonly AWS VPC CNI |
| Control plane | Self-managed | AWS-managed |
| Infrastructure | Linux machines/VMs | AWS resources |
| Reset/delete | `kubeadm reset` plus cleanup | `eksctl delete cluster` |

# 4. Official Documentation

### Kubernetes / kubeadm

- [Installing kubeadm](https://kubernetes.io/docs/setup/production-environment/tools/kubeadm/install-kubeadm/)
- [Creating a cluster with kubeadm](https://kubernetes.io/docs/setup/production-environment/tools/kubeadm/create-cluster-kubeadm/)
- [kubeadm init](https://kubernetes.io/docs/reference/setup-tools/kubeadm/kubeadm-init/)
- [kubeadm join](https://kubernetes.io/docs/reference/setup-tools/kubeadm/kubeadm-join/)
- [Install kubectl on Windows](https://kubernetes.io/docs/tasks/tools/install-kubectl-windows/)

### Amazon EKS

- [Get started with Amazon EKS](https://docs.aws.amazon.com/eks/latest/userguide/getting-started.html)
- [Get started using eksctl](https://docs.aws.amazon.com/eks/latest/userguide/getting-started-eksctl.html)
- [Install AWS CLI](https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html)
- [Install kubectl](https://docs.aws.amazon.com/eks/latest/userguide/install-kubectl.html)
- [Install eksctl](https://eksctl.io/installation/)
- [Configure kubeconfig](https://docs.aws.amazon.com/eks/latest/userguide/create-kubeconfig.html)

---

**End of Installation Documentation**
