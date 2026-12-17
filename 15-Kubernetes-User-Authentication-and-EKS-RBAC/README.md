# ☸️ Kubernetes User Authentication and EKS RBAC

> Learn how human users authenticate with Kubernetes, how administrators grant permissions, and how developers access Amazon EKS using IAM and Kubernetes RBAC.

---

# Part A — Kubernetes User Authentication

## 1. Does Kubernetes Have a User Resource?

Unlike ServiceAccounts, Kubernetes does not have a built-in API resource for creating normal human users.

Kubernetes handles identities differently:

| Identity | Managed By | Purpose |
|---|---|---|
| ServiceAccount | Kubernetes | Identity for Pods and applications |
| Normal User | External authentication system | Identity for human users |
| Group | Authentication system | Organizes users for permission management |

For example, a company has a developer named `john` who needs access to a Kubernetes cluster.

The administrator must:

1. Create or configure John's identity outside Kubernetes.
2. Configure an authentication mechanism.
3. Grant permissions using Kubernetes RBAC.
4. Provide John with the required cluster connection and credentials.

**Important:** Kubernetes does not provide a `kubectl create user` command.

---

## 2. Authentication vs Authorization

These are different stages of Kubernetes access management.

| Concept | Meaning | Example |
|---|---|---|
| Authentication | Who are you? | Identifies the user as `john` |
| Authorization | What can you do? | Allows John to read Pods |
| Admission Control | Is this request allowed by applicable policies? | Checks whether a Deployment violates a policy |

**Remember:**
- Authentication identifies the caller.
- Authorization checks permissions.
- Admission control evaluates applicable policies before an accepted change is persisted.

---

## 3. Who Creates What?

Understand which operations happen outside the cluster and which happen through the Kubernetes API.

| Item | Who Creates It? | Where? |
|---|---|---|
| User identity | Administrator / Identity Provider | Outside cluster |
| Private key | User or administrator | Outside cluster |
| CSR | User or administrator | Outside cluster |
| Signed certificate | Trusted CA administrator | Outside cluster |
| Kubeconfig | User or administrator | User's machine |
| Role | Cluster administrator | Through Kubernetes API |
| RoleBinding | Cluster administrator | Through Kubernetes API |
| User API request | Developer | Through kubectl |

**Important:** A normal Kubernetes user is not created as a Kubernetes object. The API server identifies the user from the authentication credentials presented with the request.

---

## 4. Creating a User Using Client Certificates

One way to authenticate a normal Kubernetes user is through an X.509 client certificate.

We will create a user named `john`.

There are two possible workflows.

### Workflow 1 — Administrator Generates Everything

In this workflow, the administrator creates the private key, generates the CSR, and signs the certificate.

All these steps happen outside the Kubernetes cluster on a secure administrator machine.

**Step 1: Generate John's Private Key**

```bash
openssl genrsa -out john.key 2048
```

Generates a private key for John.

**Step 2: Generate a Certificate Signing Request**

```bash
openssl req -new -key john.key -out john.csr -subj "/CN=john"
```

Creates a CSR with `john` as the Common Name.

The Common Name becomes the Kubernetes username when the certificate is authenticated.

**Step 3: Sign the Certificate**

The administrator signs the CSR using the trusted Kubernetes client CA.

For a kubeadm-style cluster, the CA files are commonly located at:

```text
/etc/kubernetes/pki/ca.crt
/etc/kubernetes/pki/ca.key
```

Run this on the secure machine where the CA private key is available:

```bash
openssl x509 -req -in john.csr \
  -CA /etc/kubernetes/pki/ca.crt \
  -CAkey /etc/kubernetes/pki/ca.key \
  -CAcreateserial \
  -out john.crt \
  -days 365
```

Signs the CSR and generates John's client certificate.

**Step 4: Provide Credentials to John**

The administrator securely provides John with:

- `john.key` — Private key.
- `john.crt` — Signed client certificate.
- `ca.crt` — Trusted CA certificate.

John then configures kubeconfig on his machine.

**Note:** This workflow is easy to understand, but the administrator handles the user's private key. That is not the preferred production approach.

### Workflow 2 — User Generates Their Own Private Key (Recommended)

In this workflow, John generates and keeps his private key on his own machine.

The administrator receives only the CSR and signs it.

**Step 1: John Generates His Private Key**

Run on John's machine:

```bash
openssl genrsa -out john.key 2048
```

Generates John's private key locally.

**Step 2: John Generates a CSR**

```bash
openssl req -new -key john.key -out john.csr -subj "/CN=john"
```

Creates a CSR containing John's requested identity.

**Step 3: John Sends the CSR to the Administrator**

John securely sends only:

```text
john.csr
```

The private key `john.key` never leaves his machine.

**Step 4: Administrator Signs the CSR**

The administrator receives the CSR and signs it using the trusted Kubernetes client CA.

```bash
openssl x509 -req -in john.csr \
  -CA /etc/kubernetes/pki/ca.crt \
  -CAkey /etc/kubernetes/pki/ca.key \
  -CAcreateserial \
  -out john.crt \
  -days 365
```

Creates John's signed client certificate.

**Step 5: Administrator Returns the Signed Certificate**

The administrator securely sends:

```text
john.crt
```

John already has his private key, so he now has the credentials required for certificate authentication.

### Who Keeps Which File?

| File | Owner / Responsibility |
|---|---|
| `john.key` | John keeps it private |
| `john.csr` | John generates and sends it to the administrator |
| `john.crt` | Administrator signs it; John receives it |
| `ca.key` | Trusted administrator only |
| `ca.crt` | Distributed to clients as a trusted CA certificate |

<text color="success" weight="semibold" size="sm">Production recommendation</text>

Prefer Workflow 2. A user's private key should never leave their machine. The CA private key must also remain protected and must never be distributed to users.

**Important:** These commands demonstrate client-certificate authentication. This is not the normal human authentication process used by Amazon EKS.

---

## 5. Configuring Kubeconfig for the User

After receiving the signed certificate, John configures kubectl on his own machine.

A kubeconfig tells kubectl:

- Which cluster to connect to.
- Which credentials to use.
- Which context and namespace to select.

First, obtain the cluster endpoint and trusted CA certificate from the administrator.

Set the cluster details:

```bash
CLUSTER_NAME=kubernetes
SERVER=https://<API-SERVER-ENDPOINT>
```

Configure John's credentials:

```bash
kubectl config set-credentials john \
  --client-certificate=john.crt \
  --client-key=john.key \
  --embed-certs=true
```

Adds John's certificate and private key to kubeconfig.

Add the cluster:

```bash
kubectl config set-cluster kubernetes \
  --server="$SERVER" \
  --certificate-authority=ca.crt \
  --embed-certs=true
```

Adds the API endpoint and trusted CA certificate.

Create a context:

```bash
kubectl config set-context john-context \
  --cluster=kubernetes \
  --user=john \
  --namespace=default
```

Connects the cluster and user credentials.

Switch to John's context:

```bash
kubectl config use-context john-context
```

Selects John's context for subsequent kubectl commands.

**Important:**
- Kubeconfig is stored on the user's machine.
- It contains cluster connection and authentication configuration.
- It does not create a user.
- It does not grant permissions.

John still needs RBAC permissions to access protected resources.

---

## 6. How Does Authentication Happen?

Now John has a kubeconfig containing his client certificate and private key.

When John runs:

```bash
kubectl get pods
```

The following happens:

1. kubectl reads John's kubeconfig.
2. It identifies the API server endpoint.
3. It uses John's client certificate to authenticate.
4. The request is sent to the API server over HTTPS.
5. The API server verifies the certificate against its trusted client CA.
6. The certificate's Common Name identifies the user as `john`.
7. The API server now has an authenticated identity.

The API server then checks whether John is authorized to perform the requested operation.

**Important:** Authentication does not automatically grant access to Kubernetes resources.

---

## 7. Granting Permissions to a Kubernetes User

Now that John can authenticate, we can grant permissions using RBAC.

Example: Allow John to read Pods in the `development` namespace.

### Step 1: Create a Namespace

```bash
kubectl create namespace development
```

Creates the development namespace.

### Step 2: Create a Role

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: pod-reader
  namespace: development
rules:
  - apiGroups: [""]
    resources: ["pods"]
    verbs: ["get", "list", "watch"]
```

Defines read-only access to Pods in the development namespace.

### Understanding the Fields

| Field | Meaning |
|---|---|
| `apiGroups: [""]` | Core API group |
| `resources` | Resources on which permissions apply |
| `verbs` | Allowed operations |
| `get` | Read a specific resource |
| `list` | List resources |
| `watch` | Watch resource changes |

Apply the Role:

```bash
kubectl apply -f role.yaml
```

Creates the Role.

### Step 3: Create a RoleBinding

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: john-pod-reader
  namespace: development
subjects:
  - kind: User
    name: john
    apiGroup: rbac.authorization.k8s.io
roleRef:
  kind: Role
  name: pod-reader
  apiGroup: rbac.authorization.k8s.io
```

Connects John to the `pod-reader` Role.

Apply it:

```bash
kubectl apply -f rolebinding.yaml
```

Creates the RoleBinding.

**Result:** John can get, list, and watch Pods in the development namespace.

---

## 8. Testing User Permissions

Switch to John's context:

```bash
kubectl config use-context john-context
```

Check permissions:

```bash
kubectl auth can-i get pods -n development
# Expected: yes

kubectl auth can-i create pods -n development
# Expected: no

kubectl auth can-i delete pods -n development
# Expected: no

kubectl auth can-i get pods -n default
# Expected: no, unless another permission grants access
```

Check the authenticated identity:

```bash
kubectl auth whoami
```

Displays the current authenticated identity.

**Remember:** A RoleBinding grants permissions only within its namespace.

---

# Part B — Amazon EKS User Access

## 1. Does EKS Require an IAM User?

No. EKS supports both IAM Users and IAM Roles as identities for Kubernetes API access.

| Identity | Supported? | Typical Use |
|---|---|---|
| IAM User | Yes | Individual user or learning environment |
| IAM Role | Yes | Federated users and temporary credentials |
| IAM Identity Center user | Yes, through an assigned IAM Role | Workforce access |

### Why Do We Prefer IAM Roles?

An IAM User can have long-term access keys. If those credentials are exposed, someone may use them until they are disabled or rotated.

An IAM Role provides temporary credentials when assumed by an authorized identity.

**For this documentation:**
- We will first use an IAM User to understand the complete EKS access flow.
- Then we will cover IAM Roles and IAM Identity Center as the recommended production approach.

---

## 2. Administrator Actions — Prepare EKS Access

The administrator performs these steps before the developer attempts to access the cluster.

### Step 1 — Create an IAM User

The AWS administrator creates an IAM User outside Kubernetes.

Example:

```text
IAM User: developer
```

The administrator can create this user through the AWS IAM Console.

For this learning example, create an access key and secret access key for programmatic AWS CLI access.

**Security note:** Long-term IAM User access keys are useful for understanding the authentication flow in a controlled lab. Avoid using them as the default authentication method for production human access.

The IAM identity also needs the AWS permissions required for the operations it performs. For example, retrieving cluster details through `aws eks update-kubeconfig` requires permission to describe the cluster.

**Important distinction:**

- IAM permissions control access to AWS services and APIs.
- EKS Access Entries connect an IAM identity to a Kubernetes cluster.
- Kubernetes RBAC or EKS Access Policies control access to Kubernetes resources.

### Step 2 — Check EKS Authentication Mode

EKS supports three authentication modes:

| Mode | Meaning |
|---|---|
| `CONFIG_MAP` | Uses legacy aws-auth ConfigMap |
| `API` | Uses EKS Access Entries |
| `API_AND_CONFIG_MAP` | Supports both methods |

Check the current authentication mode:

```bash
aws eks describe-cluster \
  --name my-cluster \
  --region ap-south-1 \
  --query "cluster.accessConfig.authenticationMode"
```

Displays the authentication mode.

If Access Entries are not enabled, the administrator can enable them on a compatible cluster:

```bash
aws eks update-cluster-config \
  --name my-cluster \
  --region ap-south-1 \
  --access-config authenticationMode=API_AND_CONFIG_MAP
```

Enables both Access Entries and the legacy ConfigMap method.

Wait for the cluster update to finish before proceeding.

**Important:** Changing the authentication mode to include the Access Entry API is a one-way change. It cannot be disabled afterward.

### Step 3 — Get the IAM User ARN

The administrator can retrieve the IAM User ARN from the IAM Console or use AWS CLI with the administrator's own credentials.

For example:

```bash
aws iam get-user \
  --user-name developer \
  --query "User.Arn" \
  --output text
```

Returns the IAM User ARN.

Example:

```text
arn:aws:iam::123456789012:user/developer
```

This is the principal that will be associated with the EKS cluster.

### Step 4 — Create an EKS Access Entry

An Access Entry connects an AWS IAM identity to an EKS cluster.

The cluster administrator creates the Access Entry:

```bash
aws eks create-access-entry \
  --cluster-name my-cluster \
  --region ap-south-1 \
  --principal-arn arn:aws:iam::123456789012:user/developer \
  --type STANDARD \
  --username developer \
  --kubernetes-groups developers
```

Associates the IAM User with the EKS cluster and maps it to the Kubernetes group `developers`.

Verify:

```bash
aws eks list-access-entries \
  --cluster-name my-cluster \
  --region ap-south-1
```

Lists the cluster's Access Entries.

**Important:**
- The Access Entry is created by a cluster administrator.
- The IAM User must already exist.
- The principal ARN identifies the IAM User.
- `developers` is a Kubernetes group, not an AWS IAM group.
- Creating an Access Entry does not automatically grant custom RBAC permissions to that group.

### Step 5 — Grant Permissions Using Kubernetes RBAC

We have created an Access Entry that maps the IAM User to the Kubernetes group `developers`.

Now the Kubernetes administrator grants that group permissions.

**Create a Namespace**

```bash
kubectl create namespace development
```

Creates the development namespace if it does not already exist.

**Create a Role**

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: developer-pod-reader
  namespace: development
rules:
  - apiGroups: [""]
    resources: ["pods", "services"]
    verbs: ["get", "list", "watch"]
```

Defines read-only access to Pods and Services in the development namespace.

Apply it:

```bash
kubectl apply -f role.yaml
```

Creates the Role.

**Create a RoleBinding**

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: developers-binding
  namespace: development
subjects:
  - kind: Group
    name: developers
    apiGroup: rbac.authorization.k8s.io
roleRef:
  kind: Role
  name: developer-pod-reader
  apiGroup: rbac.authorization.k8s.io
```

Grants the Role's permissions to authenticated identities in the `developers` group.

Apply it:

```bash
kubectl apply -f rolebinding.yaml
```

Creates the RoleBinding.

**Result:** The IAM User mapped to `developers` can read Pods and Services in the development namespace.

### Step 6 — Alternative: Grant Permissions Using EKS Access Policies

Instead of creating Kubernetes Roles and RoleBindings, an administrator can associate an AWS-managed EKS Access Policy with an Access Entry.

Common policies include:

| Access Policy | Purpose |
|---|---|
| `AmazonEKSViewPolicy` | Read-only access to supported Kubernetes resources |
| `AmazonEKSEditPolicy` | Edit access to supported Kubernetes resources |
| `AmazonEKSAdminPolicy` | Administrative permissions within its assigned scope |
| `AmazonEKSClusterAdminPolicy` | Cluster-wide administrative permissions |

Example: Give the IAM User view access in the `development` namespace.

```bash
aws eks associate-access-policy \
  --cluster-name my-cluster \
  --region ap-south-1 \
  --principal-arn arn:aws:iam::123456789012:user/developer \
  --policy-arn arn:aws:eks::aws:cluster-access-policy/AmazonEKSViewPolicy \
  --access-scope type=namespace,namespaces=development
```

Associates the AWS-managed view policy with the IAM User's Access Entry.

Verify:

```bash
aws eks list-associated-access-policies \
  --cluster-name my-cluster \
  --region ap-south-1 \
  --principal-arn arn:aws:iam::123456789012:user/developer
```

Lists policies associated with the IAM identity.

### Access Scope

| Scope | Meaning |
|---|---|
| `namespace` | Applies to specified namespaces |
| `cluster` | Applies across the cluster |

**Important:**
- AWS manages these policies.
- You cannot customize their individual verbs and resources.
- EKS Access Policies do not require Kubernetes RoleBindings.
- Kubernetes RBAC is preferable when you need custom permissions.

---

## 3. Developer Actions — Access the EKS Cluster

The administrator has now:

- Created the IAM User.
- Enabled Access Entries.
- Created an Access Entry for the IAM User.
- Granted Kubernetes permissions using RBAC or an EKS Access Policy.

Now the developer can configure their machine and access the cluster.

### Step 1 — Configure AWS CLI

On the developer's machine:

```bash
aws configure --profile developer
```

Enter the IAM User's access key, secret access key, default region, and output format when prompted.

This creates a named AWS CLI profile called `developer`.

Verify the identity:

```bash
aws sts get-caller-identity --profile developer
```

Displays the active AWS identity.

Expected ARN format:

```text
arn:aws:iam::123456789012:user/developer
```

This confirms that the AWS CLI is using the IAM User.

### Step 2 — Configure Kubeconfig

Run:

```bash
aws eks update-kubeconfig \
  --region ap-south-1 \
  --name my-cluster \
  --profile developer
```

Updates kubeconfig with the EKS cluster endpoint, certificate authority data, and AWS CLI authentication configuration.

Check available contexts:

```bash
kubectl config get-contexts
```

Lists available cluster contexts.

Switch to the EKS context if needed:

```bash
kubectl config use-context <EKS-CONTEXT>
```

Selects the EKS cluster context.

### What Happens Behind the Scenes?

1. AWS CLI uses the `developer` profile.
2. It retrieves the EKS cluster endpoint and CA data.
3. It updates the local kubeconfig.
4. The kubeconfig contains an `exec` authentication configuration.
5. When kubectl needs credentials, it runs `aws eks get-token`.
6. The AWS CLI generates a signed authentication token using the active AWS credentials.
7. kubectl sends the token to the EKS API server.
8. EKS validates the IAM identity and proceeds to authorization.

**Important:** `update-kubeconfig` does not create an Access Entry or grant Kubernetes permissions.

### Step 3 — Verify Cluster Access

Check the cluster connection:

```bash
kubectl get nodes
```

Lists the cluster's Nodes if the user has permission.

Check the developer's permissions:

```bash
kubectl auth can-i get pods -n development
# Expected: yes

kubectl auth can-i create pods -n development
# Expected: no

kubectl auth can-i get pods -n default
# Expected: no, unless another permission grants access
```

Checks whether the developer can perform the specified operations.

**Important:** `kubectl auth can-i --list` does not show permissions granted through EKS Access Policies. Test individual operations when using those policies.

---

## 4. Recommended Production Approach — IAM Roles and IAM Identity Center

For production human access, AWS recommends temporary credentials through IAM Roles rather than long-term IAM User access keys.

A common approach is AWS IAM Identity Center.

### Who Does What?

1. The identity administrator creates or connects the workforce identity in IAM Identity Center.
2. The AWS administrator assigns the user access to an AWS account and permission set.
3. IAM Identity Center provides access through an IAM Role.
4. The cluster administrator creates an EKS Access Entry for that IAM Role.
5. The administrator grants permissions using an EKS Access Policy or Kubernetes RBAC.
6. The developer signs in through IAM Identity Center and accesses EKS.

### Step 1 — Configure IAM Identity Center Profile

Install or update to the current AWS CLI v2.

Run:

```bash
aws configure sso
```

The wizard asks for details such as:

- SSO session name.
- SSO start URL or issuer URL.
- SSO region.
- AWS account.
- Permission set / role.
- Default CLI region.

This creates the IAM Identity Center profile in the AWS CLI configuration.

### Step 2 — Sign In

```bash
aws sso login --profile developer
```

Opens the browser-based IAM Identity Center sign-in flow and retrieves credentials for the configured profile.

**Important:** `aws sso login` is still the current AWS CLI command. AWS renamed the service to IAM Identity Center, but the CLI command retains `sso` in its name.

### Step 3 — Verify the Identity

```bash
aws sts get-caller-identity --profile developer
```

Displays the assumed IAM Role identity associated with the permission set.

### Step 4 — Create an Access Entry for the IAM Role

The cluster administrator uses the IAM Role ARN obtained from the assigned IAM Identity Center permission set.

Example:

```bash
aws eks create-access-entry \
  --cluster-name my-cluster \
  --region ap-south-1 \
  --principal-arn arn:aws:iam::123456789012:role/DeveloperRole \
  --type STANDARD \
  --kubernetes-groups developers
```

Associates the IAM Role with the EKS cluster and maps it to the `developers` group.

**Note:** Use the actual IAM Role ARN assigned through your organization's Identity Center configuration. The example ARN is illustrative.

The administrator must also grant permissions to the `developers` group through Kubernetes RBAC, or associate an EKS Access Policy.

### Step 5 — Configure Kubeconfig

```bash
aws eks update-kubeconfig \
  --region ap-south-1 \
  --name my-cluster \
  --profile developer
```

Configures kubectl to use the IAM Identity Center profile for EKS authentication.

The same Kubernetes RBAC or EKS Access Policy authorization methods apply.

---

## 5. EKS Access Policies vs Kubernetes RBAC

| Feature | EKS Access Policies | Kubernetes RBAC |
|---|---|---|
| Managed by | AWS | Kubernetes |
| Permission definition | AWS-managed | Customizable |
| Role / RoleBinding required | No | Yes |
| Namespace scope | Supported | Supported |
| Cluster scope | Supported | Supported |
| Custom verbs and resources | No | Yes |
| Best use | Common access requirements | Fine-grained access |

**Important:** Both authorization mechanisms can grant permissions. Their permissions are additive: an allow from either mechanism can grant access.

---

## 6. Legacy Method — aws-auth ConfigMap

Before Access Entries, EKS used the `aws-auth` ConfigMap to map IAM users and roles to Kubernetes usernames and groups.

This method is deprecated. Understand it for existing clusters, but prefer Access Entries for new implementations.

View the ConfigMap:

```bash
kubectl get configmap aws-auth -n kube-system -o yaml
```

Displays the existing IAM mappings.

Edit it:

```bash
kubectl edit configmap aws-auth -n kube-system
```

Opens the ConfigMap for editing.

Example IAM User mapping:

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: aws-auth
  namespace: kube-system
data:
  mapUsers: |
    - userarn: arn:aws:iam::123456789012:user/developer
      username: developer
      groups:
        - developers
```

Maps the IAM User to the Kubernetes username `developer` and group `developers`.

A RoleBinding or ClusterRoleBinding is still needed to grant Kubernetes RBAC permissions to that group.

**Remember:** `aws-auth` and Access Entries are separate mechanisms. Their configurations are not automatically synchronized.

---

## 7. Complete EKS Request Lifecycle

Consider a developer running:

```bash
kubectl get pods -n development
```

What happens behind the scenes?

| Step | Component | What Happens |
|---|---|---|
| 1 | Developer's machine | Runs kubectl |
| 2 | Kubeconfig | Identifies cluster and authentication configuration |
| 3 | AWS CLI | Generates an EKS authentication token |
| 4 | EKS API Server | Receives HTTPS request |
| 5 | IAM Authentication | Validates the IAM identity |
| 6 | Authorization | Checks EKS Access Policies and/or Kubernetes RBAC |
| 7 | API Server | Allows or denies the request |
| 8 | kubectl | Displays the result |

### What Happens When Access Is Denied?

Suppose the developer can read Pods but attempts to delete one.

```bash
kubectl delete pod nginx -n development
```

1. EKS authenticates the IAM identity.
2. The authorization process checks the user's permissions.
3. No matching permission allows deletion.
4. The API server rejects the request.
5. kubectl displays a `Forbidden` error.

**Remember:**
- `Unauthorized` generally indicates an authentication problem.
- `Forbidden` indicates the identity was authenticated but lacks authorization.

---

## 8. Important EKS Commands

| Command | Purpose |
|---|---|
| `aws configure --profile developer` | Configures an IAM User profile |
| `aws configure sso` | Configures an IAM Identity Center profile |
| `aws sso login --profile developer` | Signs in through IAM Identity Center |
| `aws sts get-caller-identity` | Shows current IAM identity |
| `aws eks describe-cluster` | Checks cluster configuration |
| `aws eks update-kubeconfig` | Configures cluster access |
| `aws eks create-access-entry` | Creates an Access Entry |
| `aws eks list-access-entries` | Lists Access Entries |
| `aws eks associate-access-policy` | Associates an EKS Access Policy |
| `aws eks list-associated-access-policies` | Lists associated policies |
| `aws eks delete-access-entry` | Removes an Access Entry |
| `kubectl auth can-i` | Checks Kubernetes permissions |

---

## 9. Troubleshooting

| Problem | Possible Reason | Solution |
|---|---|---|
| `Unauthorized` | Invalid AWS credentials | Verify the active AWS identity |
| `Forbidden` | Missing authorization permissions | Check RBAC or EKS policies |
| User cannot access namespace | RoleBinding is missing or incorrect | Verify namespace and subject |
| Access Entry creation fails | Unsupported authentication mode or invalid ARN | Check cluster configuration and IAM ARN |
| EKS connection fails | Incorrect endpoint or kubeconfig | Run `aws eks update-kubeconfig` |
| Access Entry exists but no access | No policy or RBAC permissions | Associate a policy or configure RBAC |
| `can-i --list` does not show EKS policy permissions | EKS Access Policy permissions are not listed | Test individual operations |
| Developer can read but cannot create | Only read permissions were granted | Add required permissions |
| IAM User cannot retrieve cluster details | Missing AWS permissions such as `eks:DescribeCluster` | Ask the AWS administrator to grant the required AWS permissions |
| IAM Identity Center login fails | Profile or SSO session configuration problem | Reconfigure using `aws configure sso` and sign in again |

---

## 10. Quick Revision

| Concept | Remember |
|---|---|
| IAM User | AWS identity that can authenticate to EKS |
| IAM Role | AWS identity commonly used with temporary credentials |
| IAM Identity Center | Centralized workforce access and sign-in |
| AWS CLI | Uses AWS credentials to authenticate |
| `aws eks get-token` | Generates an EKS authentication token |
| Kubeconfig | Stores cluster and authentication configuration |
| Access Entry | Connects an IAM identity to EKS |
| EKS Access Policy | AWS-managed Kubernetes permissions |
| Kubernetes RBAC | Custom permissions using Roles and Bindings |
| Role | Namespace-level permissions |
| RoleBinding | Grants permissions to users or groups |
| aws-auth | Legacy, deprecated EKS access method |

---

# Part C — Kubernetes vs EKS

## 1. Authentication Comparison

| Feature | Self-managed Kubernetes | Amazon EKS |
|---|---|---|
| Human identity | External identity system | AWS IAM / Identity Center |
| Authentication | Certificates, OIDC, etc. | IAM-based authentication |
| User creation | External | AWS IAM / identity provider |
| Access configuration | Kubeconfig and authentication setup | EKS Access Entry |
| Authorization | Kubernetes RBAC | EKS Access Policies or Kubernetes RBAC |
| Permission binding | RoleBinding / ClusterRoleBinding | RoleBinding / ClusterRoleBinding or EKS policies |

## 2. Important Differences

| Concept | Self-managed Kubernetes | EKS |
|---|---|---|
| User identity | External authentication provider | IAM User or IAM Role |
| Private key / certificate | May be used for client authentication | Not the normal IAM-based human access method |
| Kubeconfig | Contains cluster and authentication configuration | Contains cluster information and AWS CLI exec authentication |
| Authentication authority | Configured Kubernetes authentication mechanism | EKS IAM authentication |
| Access mapping | Authenticated username or groups | Access Entry maps IAM principal |
| Authorization | Kubernetes RBAC | EKS Access Policies and/or Kubernetes RBAC |

---

# Official Documentation

### Kubernetes
- [Authentication](https://kubernetes.io/docs/reference/access-authn-authz/authentication/)
- [RBAC Authorization](https://kubernetes.io/docs/reference/access-authn-authz/rbac/)
- [Configure Access to Multiple Clusters](https://kubernetes.io/docs/tasks/access-application-cluster/configure-access-multiple-clusters/)

### Amazon EKS
- [Grant IAM Users and Roles Access](https://docs.aws.amazon.com/eks/latest/userguide/grant-k8s-access.html)
- [Create EKS Access Entries](https://docs.aws.amazon.com/eks/latest/userguide/creating-access-entries.html)
- [EKS Access Policies](https://docs.aws.amazon.com/eks/latest/userguide/access-policies.html)
- [Access Entries with Kubernetes Groups](https://docs.aws.amazon.com/eks/latest/userguide/create-k8s-group-access-entry.html)
- [Legacy aws-auth ConfigMap](https://docs.aws.amazon.com/eks/latest/userguide/auth-configmap.html)

### AWS CLI and IAM Identity Center
- [Configure IAM Identity Center with AWS CLI](https://docs.aws.amazon.com/cli/latest/userguide/cli-configure-sso.html)
- [AWS CLI — sso login](https://docs.aws.amazon.com/cli/latest/reference/sso/login.html)
- [AWS CLI — update-kubeconfig](https://docs.aws.amazon.com/cli/latest/reference/eks/update-kubeconfig.html)

---

**Final takeaway:**

In self-managed Kubernetes, human identities are authenticated through certificates or external identity providers, and RBAC controls permissions.

In EKS, both IAM Users and IAM Roles can authenticate to the cluster. Administrators create Access Entries and grant permissions through EKS Access Policies or Kubernetes RBAC.

For learning, an IAM User is a valid way to understand the flow. For production, prefer IAM Roles with temporary credentials through federation or IAM Identity Center.
