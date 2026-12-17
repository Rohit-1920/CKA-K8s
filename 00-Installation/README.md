# Kubernetes Installation Guide

![Kubernetes](https://img.shields.io/badge/Kubernetes-Installation-326CE5?logo=kubernetes&logoColor=white)
![Linux](https://img.shields.io/badge/OS-Ubuntu-orange?logo=ubuntu&logoColor=white)
![AWS](https://img.shields.io/badge/Cloud-AWS-232F3E?logo=amazonaws&logoColor=white)

This guide covers two Kubernetes installation methods:

- **Kubeadm:** Self-managed Kubernetes cluster.
- **Amazon EKS:** Managed Kubernetes service on AWS.

---

## 1. Kubernetes Architecture

A Kubernetes cluster consists of a Control Plane and Worker Nodes.

### Architecture Diagram

## Kubernetes Cluster Architecture

## 1. Kubernetes Cluster Architecture

![Kubernetes Cluster Architecture](https://cms.cloudoptimo.com/uploads/K8s_Cluster_02d8b2cbac.jpg)

### Control Plane Components

| Component | Responsibility |
|---|---|
| API Server | Entry point for Kubernetes API requests. |
| etcd | Stores cluster state and configuration. |
| Scheduler | Assigns Pods to suitable Worker Nodes. |
| Controller Manager | Maintains the desired cluster state. |

### Worker Node Components

| Component | Responsibility |
|---|---|
| kubelet | Ensures Pods are running on the node. |
| kube-proxy | Implements Kubernetes Service networking. |
| Container Runtime | Runs containers, such as containerd. |

---

## 2. Kubernetes Installation Using Kubeadm

### What is Kubeadm?

Kubeadm is a Kubernetes tool used to initialize and configure a Kubernetes cluster.

**Cluster setup:**

| Node | Role |
|---|---|
| Control Plane | Manages the cluster |
| Worker Node 1 | Runs workloads |
| Worker Node 2 | Runs workloads |

### Prerequisites

- Three Ubuntu Linux machines.
- Minimum 2 CPUs and 2 GB RAM per machine.
- Network connectivity between all nodes.
- Unique hostname and IP address for each node.

### Step 1: Prepare All Nodes

Run on all three machines.

Update packages:

```bash
sudo apt update && sudo apt upgrade -y
```

Set hostname on each machine:

```bash
sudo hostnamectl set-hostname control-plane
```

Use `worker-1` and `worker-2` on the respective Worker Nodes.

Disable swap:

```bash
sudo swapoff -a
```

Load kernel modules:

```bash
sudo modprobe overlay
sudo modprobe br_netfilter
```

Configure networking:

```bash
cat <<EOF | sudo tee /etc/sysctl.d/k8s.conf
net.bridge.bridge-nf-call-iptables = 1
net.ipv4.ip_forward = 1
EOF

sudo sysctl --system
```

### Step 2: Install Container Runtime

We will use containerd as the container runtime.

```bash
sudo apt install -y containerd
```

Generate the default configuration:

```bash
sudo mkdir -p /etc/containerd

sudo containerd config default | sudo tee /etc/containerd/config.toml
```

Enable systemd cgroups:

```bash
sudo sed -i 's/SystemdCgroup = false/SystemdCgroup = true/' /etc/containerd/config.toml
```

Restart and enable containerd:

```bash
sudo systemctl restart containerd
sudo systemctl enable containerd
```

### Step 3: Install Kubernetes Components

Run on all nodes.

Install dependencies:

```bash
sudo apt install -y apt-transport-https ca-certificates curl gpg
```

Add the Kubernetes repository. Replace `v1.XX` with your selected Kubernetes minor version.

```bash
sudo mkdir -p /etc/apt/keyrings

curl -fsSL https://pkgs.k8s.io/core:/stable:/v1.XX/deb/Release.key \
| sudo gpg --dearmor -o /etc/apt/keyrings/kubernetes-apt-keyring.gpg

echo 'deb [signed-by=/etc/apt/keyrings/kubernetes-apt-keyring.gpg] https://pkgs.k8s.io/core:/stable:/v1.XX/deb/ /' \
| sudo tee /etc/apt/sources.list.d/kubernetes.list
```

Install Kubernetes tools:

```bash
sudo apt update

sudo apt install -y kubelet kubeadm kubectl

sudo apt-mark hold kubelet kubeadm kubectl
```

**Tools:**

- `kubeadm` – Initializes the cluster.
- `kubelet` – Manages Pods on nodes.
- `kubectl` – Interacts with the cluster.

### Step 4: Initialize the Control Plane

Run only on the Control Plane:

```bash
sudo kubeadm init --pod-network-cidr=10.244.0.0/16
```

Configure kubectl:

```bash
mkdir -p $HOME/.kube

sudo cp -i /etc/kubernetes/admin.conf $HOME/.kube/config

sudo chown $(id -u):$(id -g) $HOME/.kube/config
```

### Step 5: Install Network Plugin

Kubernetes requires a CNI plugin for communication between Pods.

We will use Flannel:

```bash
kubectl apply -f https://github.com/flannel-io/flannel/releases/latest/download/kube-flannel.yml
```

### Step 6: Join Worker Nodes

After initializing the Control Plane, kubeadm displays a `kubeadm join` command.

Run that exact command with `sudo` on both Worker Nodes.

To generate a new join command:

```bash
sudo kubeadm token create --print-join-command
```

### Step 7: Verify the Cluster

Run on the Control Plane:

```bash
kubectl get nodes
```

Check Pods:

```bash
kubectl get pods -A
```

Deploy a test application:

```bash
kubectl create deployment nginx --image=nginx
```

Expose it:

```bash
kubectl expose deployment nginx --port=80 --type=NodePort
```

Verify:

```bash
kubectl get deployments
kubectl get services
```

**Official Documentation:** https://kubernetes.io/docs/setup/production-environment/tools/kubeadm/

---

## 3. Kubernetes Installation Using Amazon EKS

### What is Amazon EKS?

Amazon Elastic Kubernetes Service (EKS) is a managed Kubernetes service provided by AWS.

AWS manages the Kubernetes Control Plane, while we manage the Worker Nodes and applications.

### Prerequisites

- AWS account.
- AWS CLI.
- kubectl.
- eksctl.
- Required IAM permissions.

### Step 1: Install AWS CLI

For Linux x86_64:

```bash
curl "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" -o "awscliv2.zip"

unzip awscliv2.zip

sudo ./aws/install
```

Verify:

```bash
aws --version
```

Configure AWS credentials:

```bash
aws configure
```

Check your AWS identity:

```bash
aws sts get-caller-identity
```

### Step 2: Install kubectl

Install kubectl compatible with your intended EKS cluster version.

Official documentation:

https://kubernetes.io/docs/tasks/tools/install-kubectl-linux/

Verify:

```bash
kubectl version --client
```

### Step 3: Install eksctl

Follow the official installation guide:

https://eksctl.io/installation/

Verify:

```bash
eksctl version
```

### Step 4: Create an EKS Cluster

Create an EKS cluster with two Worker Nodes:

```bash
eksctl create cluster \
  --name devops-eks-cluster \
  --region ap-south-1 \
  --nodes 2 \
  --node-type t3.medium
```

This creates the EKS cluster and its managed node group.

### Step 5: Connect kubectl to EKS

Update kubeconfig:

```bash
aws eks update-kubeconfig \
  --region ap-south-1 \
  --name devops-eks-cluster
```

Verify:

```bash
kubectl get nodes
```

Check system Pods:

```bash
kubectl get pods -A
```

### Step 6: Deploy an Application

Create an Nginx deployment:

```bash
kubectl create deployment nginx --image=nginx
```

Expose the application:

```bash
kubectl expose deployment nginx \
  --port=80 \
  --type=LoadBalancer
```

Check the service:

```bash
kubectl get services
```

**Note:** AWS provisions a load balancer for this service, which creates additional charges.

### Step 7: Delete the EKS Cluster

Delete the cluster when you finish practising:

```bash
eksctl delete cluster \
  --name devops-eks-cluster \
  --region ap-south-1
```

**Official Documentation:** https://docs.aws.amazon.com/eks/latest/userguide/what-is-eks.html

---

## 4. Kubeadm vs Amazon EKS

| Feature | Kubeadm | Amazon EKS |
|---|---|---|
| Control Plane | Self-managed | AWS-managed |
| Worker Nodes | Self-managed | Customer-managed |
| Infrastructure | Own machines or VMs | AWS |
| Setup | Manual configuration | Simplified with eksctl |
| Maintenance | Your responsibility | AWS manages Control Plane |
| Cost | Infrastructure cost | AWS service and infrastructure charges |

---

## 5. Important Kubernetes Commands

| Command | Purpose |
|---|---|
| `kubectl get nodes` | List cluster nodes |
| `kubectl get pods -A` | List Pods in all namespaces |
| `kubectl get deployments` | List deployments |
| `kubectl get services` | List services |
| `kubectl describe node` | View node details |
| `kubectl cluster-info` | Display cluster information |
| `kubeadm token create --print-join-command` | Generate worker join command |
| `eksctl get clusters` | List EKS clusters |

---

## 6. Windows References

The installation steps above primarily use Linux.

For Windows users:

- [Install kubectl on Windows](https://kubernetes.io/docs/tasks/tools/install-kubectl-windows/)
- [AWS CLI on Windows](https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html)
- [eksctl Installation](https://eksctl.io/installation/)

---

## 7. Official References

- [Kubernetes Documentation](https://kubernetes.io/docs/)
- [Kubeadm Installation](https://kubernetes.io/docs/setup/production-environment/tools/kubeadm/)
- [Amazon EKS Documentation](https://docs.aws.amazon.com/eks/)
- [kubectl Reference](https://kubernetes.io/docs/reference/kubectl/)
- [eksctl Documentation](https://eksctl.io/)
