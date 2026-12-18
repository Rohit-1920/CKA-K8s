# ☸️ Kubernetes Helm

> Learn how Helm simplifies Kubernetes application deployment by packaging Kubernetes manifests into reusable charts and managing application releases.

---

## 1. What is Helm?

Helm is a package manager for Kubernetes.

It helps us install, configure, upgrade, rollback and manage Kubernetes applications.

Without Helm, we manually maintain multiple Kubernetes YAML files.

For example, deploying an application may require:

- Deployment
- Service
- ConfigMap
- Secret
- Ingress

Helm packages these resources into a reusable unit called a **Helm Chart**.

### Without Helm

```text
Application
    |
    +-- deployment.yaml
    |
    +-- service.yaml
    |
    +-- configmap.yaml
    |
    +-- ingress.yaml
```

We manually apply each manifest:

```bash
kubectl apply -f deployment.yaml
kubectl apply -f service.yaml
kubectl apply -f configmap.yaml
kubectl apply -f ingress.yaml
```

### With Helm

```text
          Helm Chart
              |
      +-------+-------+
      |       |       |
      v       v       v
  Deployment Service ConfigMap
              |
              v
       Kubernetes Cluster
```

We install the application using one Helm command:

```bash
helm install my-app ./my-chart
```

---

## 2. Why Do We Use Helm?

| Problem Without Helm | How Helm Helps |
|---|---|
| Many YAML files | Packages resources into a chart |
| Repeated configurations | Uses reusable templates |
| Different environments | Supports environment-specific values |
| Manual upgrades | Provides release upgrades |
| Difficult rollback | Supports release rollback |
| Repeated application installation | Charts can be reused |
| Configuration management | Uses `values.yaml` |

### Example: Different Environments

**Development values:**

```yaml
replicaCount: 1

image:
  repository: nginx
  tag: "1.27"

service:
  type: ClusterIP
```

**Production values:**

```yaml
replicaCount: 3

image:
  repository: nginx
  tag: "1.27"

service:
  type: LoadBalancer
```

The same Helm chart can deploy both environments with different configurations.

---

## 3. Important Helm Components

| Component | Description |
|---|---|
| Helm CLI | Command-line tool used to manage charts and releases |
| Chart | Package containing Kubernetes templates and configuration |
| Release | An installed instance of a chart |
| values.yaml | Default configuration values |
| templates/ | Contains Kubernetes manifest templates |
| Chart.yaml | Chart metadata and version information |
| Repository | Location where charts are stored and distributed |

### Chart vs Release

**Chart:** The package containing application templates and configuration.

**Release:** An installed instance of that chart in a Kubernetes cluster.

```text
             nginx Chart
                  |
          +-------+-------+
          |               |
          v               v
     Release 1        Release 2
      nginx-dev       nginx-prod
          |               |
       1 replica        3 replicas
```

The same chart can create multiple releases with different configurations.

---

## 4. Install Helm

Helm can be installed on Linux, Windows and macOS.

Official installation documentation:

https://helm.sh/docs/intro/install/

### A. Linux Installation – Ubuntu/Debian

There are two common methods to install Helm on Linux.

#### Method 1: Official Installation Script

**Step 1. Download the installation script**

```bash
curl -fsSL -o get_helm.sh \
https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-4
```

**Step 2. Give execution permission**

```bash
chmod 700 get_helm.sh
```

**Step 3. Run the installation script**

```bash
./get_helm.sh
```

**Step 4. Verify installation**

```bash
helm version
```

This script downloads and installs the Helm binary.

**Note:** Review the installation script before executing it, particularly on production machines.

#### Method 2: Install Using APT

This method configures the official Helm Debian package repository.

**Step 1. Install required packages**

```bash
sudo apt-get update

sudo apt-get install curl gpg --yes
```

**Step 2. Download the repository signing key**

```bash
curl -fsSL \
https://packages.buildkite.com/helm-linux/helm-debian/gpgkey \
-o /tmp/helm.asc
```

**Step 3. Verify the signing key fingerprint**

```bash
gpg --import --import-options=show-only \
--with-colons /tmp/helm.asc |
awk -F: '$1 == "fpr" {print $10}' | head -n 1
```

Verify that the fingerprint matches the official repository documentation before trusting the key.

**Step 4. Add the signing key**

```bash
sudo install -m 0644 -Dt /etc/apt/keyrings/ /tmp/helm.asc
```

**Step 5. Add the Helm APT repository**

```bash
sudo tee /etc/apt/sources.list.d/helm-stable-debian.sources > /dev/null <<EOF
Types: deb
URIs: https://packages.buildkite.com/helm-linux/helm-debian/any/
Suites: any
Components: main
Signed-By: /etc/apt/keyrings/helm.asc
EOF
```

**Step 6. Update package information**

```bash
sudo apt-get update
```

**Step 7. Install Helm**

```bash
sudo apt-get install helm
```

**Step 8. Verify installation**

```bash
helm version
```

**Important:** If the repository signing key or repository configuration changes, follow the latest official Helm installation instructions rather than bypassing signature verification.

### B. Windows Installation

Using Winget:

```powershell
winget install Helm.Helm
```

Verify:

```powershell
helm version
```

### C. Verify Helm Installation

Run:

```bash
helm version
```

Check the binary location:

```bash
which helm
```

Display available commands:

```bash
helm help
```

---

## 5. Helm Chart Structure

Create a chart:

```bash
helm create my-chart
```

This generates a chart directory.

```text
my-chart/
|
+-- Chart.yaml
|
+-- values.yaml
|
+-- charts/
|
+-- templates/
|    |
|    +-- deployment.yaml
|    +-- service.yaml
|    +-- ingress.yaml
|    +-- hpa.yaml
|    +-- serviceaccount.yaml
|    +-- _helpers.tpl
|    +-- NOTES.txt
|
+-- .helmignore
```

### Important Files

| File / Directory | Purpose |
|---|---|
| Chart.yaml | Chart name, version and metadata |
| values.yaml | Default configuration values |
| templates/ | Kubernetes manifest templates |
| charts/ | Dependency charts |
| templates/_helpers.tpl | Reusable template helpers |
| templates/NOTES.txt | Instructions displayed after installation |
| .helmignore | Files excluded when packaging the chart |

---

## 6. Chart.yaml

`Chart.yaml` contains metadata about the chart.

Example:

```yaml
apiVersion: v2
name: my-chart
description: A Helm chart for deploying an application
type: application
version: 0.1.0
appVersion: "1.0.0"
```

### Important Fields

| Field | Meaning |
|---|---|
| apiVersion | Helm chart format version |
| name | Chart name |
| description | Description of the chart |
| type | application or library |
| version | Helm chart version |
| appVersion | Version of the application |

**Important:**

- `version` changes when the chart itself changes.
- `appVersion` represents the application version.
- They are independent values.

---

## 7. values.yaml

`values.yaml` contains the default configuration values used by chart templates.

Example:

```yaml
replicaCount: 2

image:
  repository: nginx
  tag: "1.27"
  pullPolicy: IfNotPresent

service:
  type: ClusterIP
  port: 80
```

Instead of hardcoding these values in Kubernetes manifests, we reference them in templates.

For example:

```yaml
replicas: {{ .Values.replicaCount }}
```

Helm replaces the template expression with the value from `values.yaml`.

The rendered output becomes:

```yaml
replicas: 2
```

---

## 8. Helm Templates

Helm uses Go templates to generate Kubernetes YAML manifests.

Example `templates/deployment.yaml`:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: {{ .Release.Name }}
spec:
  replicas: {{ .Values.replicaCount }}
  selector:
    matchLabels:
      app: {{ .Release.Name }}
  template:
    metadata:
      labels:
        app: {{ .Release.Name }}
    spec:
      containers:
        - name: nginx
          image: "{{ .Values.image.repository }}:{{ .Values.image.tag }}"
          ports:
            - containerPort: 80
```

### Important Template Variables

| Expression | Meaning |
|---|---|
| `.Values` | Values from values.yaml or supplied overrides |
| `.Release.Name` | Installed release name |
| `.Release.Namespace` | Release namespace |
| `.Chart.Name` | Chart name |
| `.Chart.Version` | Chart version |
| `.Capabilities` | Kubernetes and API capabilities available to Helm |

Example:

```yaml
metadata:
  name: {{ .Release.Name }}
```

If the release name is `frontend`, the rendered resource name becomes:

```yaml
metadata:
  name: frontend
```

---

## 9. Install a Helm Chart

Create a chart:

```bash
helm create my-chart
```

Install the chart:

```bash
helm install my-app ./my-chart
```

Here:

| Part | Meaning |
|---|---|
| `helm install` | Installs a chart |
| `my-app` | Release name |
| `./my-chart` | Local chart directory |

Check releases:

```bash
helm list
```

Check Kubernetes resources:

```bash
kubectl get all
```

**Note:** `kubectl get all` does not display every Kubernetes resource type.

---

## 10. Install Helm Chart in a Specific Namespace

Create a namespace:

```bash
kubectl create namespace dev
```

Install the chart:

```bash
helm install my-app ./my-chart -n dev
```

Create the namespace automatically if it does not exist:

```bash
helm install my-app ./my-chart -n dev --create-namespace
```

Check releases in a namespace:

```bash
helm list -n dev
```

Check releases across all namespaces:

```bash
helm list -A
```

---

## 11. Override values.yaml

Helm allows us to override default configuration values during installation.

Suppose `values.yaml` contains:

```yaml
replicaCount: 2
```

We can override it:

```bash
helm install my-app ./my-chart --set replicaCount=5
```

Now the release uses five replicas.

### Override Using a Custom Values File

Create `production-values.yaml`:

```yaml
replicaCount: 5

image:
  repository: nginx
  tag: "1.27"

service:
  type: LoadBalancer
  port: 80
```

Install:

```bash
helm install my-app ./my-chart -f production-values.yaml
```

### Values Precedence

A simplified precedence order from lowest to highest:

```text
Chart default values
        |
        v
Parent chart values
        |
        v
User-supplied values files
        |
        v
Command-line --set overrides
```

If the same value is defined multiple times, the higher-precedence value wins.

---

## 12. Upgrade a Helm Release

Suppose the application is already installed and you want to change the replica count.

Update `values.yaml`:

```yaml
replicaCount: 4
```

Upgrade:

```bash
helm upgrade my-app ./my-chart
```

Alternatively, override during upgrade:

```bash
helm upgrade my-app ./my-chart --set replicaCount=4
```

Check release status:

```bash
helm status my-app
```

Check release history:

```bash
helm history my-app
```

**Remember:** `helm upgrade` updates an existing release. It does not create a new release with a different name.

---

## 13. Rollback a Helm Release

Suppose an upgrade introduces a problem.

Helm maintains release revision history, allowing you to roll back to a previous revision.

Check history:

```bash
helm history my-app
```

Example:

```text
REVISION  STATUS      DESCRIPTION
1         superseded  Install complete
2         superseded  Upgrade complete
3         deployed    Upgrade complete
```

Rollback to revision 2:

```bash
helm rollback my-app 2
```

Check status:

```bash
helm status my-app
```

The rollback creates a new release revision that restores the selected previous configuration.

```text
Revision 1
    |
    v
Revision 2
    |
    v
Revision 3 (Current)
    |
    | Rollback to revision 2
    v
Revision 4 (Restored from revision 2)
```

---

## 14. Uninstall a Helm Release

Remove the release:

```bash
helm uninstall my-app
```

For a specific namespace:

```bash
helm uninstall my-app -n dev
```

Check releases:

```bash
helm list -A
```

**Important:** Uninstalling a release removes the resources managed by that release, subject to resource policies and special lifecycle behavior. Persistent data may have separate retention behavior.

---

## 15. Helm Repositories

A Helm repository stores and distributes Helm charts.

For example, Bitnami provides many commonly used application charts.

Add a repository:

```bash
helm repo add bitnami https://charts.bitnami.com/bitnami
```

Update repository information:

```bash
helm repo update
```

List repositories:

```bash
helm repo list
```

Search for a chart:

```bash
helm search repo nginx
```

Search remote repositories:

```bash
helm search hub nginx
```

Install a chart from a repository:

```bash
helm install my-nginx bitnami/nginx
```

### Important Repository Commands

| Command | Purpose |
|---|---|
| `helm repo add` | Add a chart repository |
| `helm repo update` | Refresh chart information |
| `helm repo list` | List configured repositories |
| `helm repo remove` | Remove a repository |
| `helm search repo` | Search configured repositories |
| `helm search hub` | Search Artifact Hub |

---

## 16. Helm Template and Debugging

Before installing a chart, we can inspect the Kubernetes YAML that Helm will generate.

### Render Templates

```bash
helm template my-app ./my-chart
```

This renders the templates locally without installing the release.

### Dry Run

```bash
helm install my-app ./my-chart --dry-run
```

This simulates installation and helps identify template or validation problems.

For more diagnostic output:

```bash
helm install my-app ./my-chart --dry-run --debug
```

### Lint a Chart

```bash
helm lint ./my-chart
```

This checks a chart for common issues.

### Useful Commands

| Command | Purpose |
|---|---|
| `helm template` | Render templates locally |
| `helm lint` | Check chart structure and common errors |
| `helm install --dry-run` | Simulate installation |
| `helm install --debug` | Show diagnostic output |
| `helm get values` | Display release values |
| `helm get manifest` | Display rendered release manifests |
| `helm get notes` | Display release notes |

---

## 17. Helm Dependencies

A chart can depend on other charts.

For example, an application chart may depend on Redis.

Example `Chart.yaml`:

```yaml
apiVersion: v2
name: my-application
version: 0.1.0

dependencies:
  - name: redis
    version: "20.x.x"
    repository: https://charts.bitnami.com/bitnami
```

Download dependencies:

```bash
helm dependency update ./my-application
```

Build dependencies:

```bash
helm dependency build ./my-application
```

List dependencies:

```bash
helm dependency list ./my-application
```

**Remember:** Dependency charts are stored under the chart's `charts/` directory after they are downloaded or built.

---

## 18. Helm Hooks

Helm hooks allow us to run Kubernetes resources at specific points in a release lifecycle.

| Hook | When It Runs |
|---|---|
| `pre-install` | Before installation |
| `post-install` | After installation |
| `pre-upgrade` | Before upgrade |
| `post-upgrade` | After upgrade |
| `pre-delete` | Before deletion |
| `post-delete` | After deletion |
| `pre-rollback` | Before rollback |
| `post-rollback` | After rollback |
| `test` | When Helm tests are executed |

Example:

```yaml
apiVersion: batch/v1
kind: Job
metadata:
  name: database-migration
  annotations:
    helm.sh/hook: pre-upgrade
spec:
  template:
    spec:
      restartPolicy: Never
      containers:
        - name: migration
          image: busybox:1.36
          command: ["sh", "-c", "echo Running migration"]
```

This Job runs before the Helm upgrade.

**Important:** Hooks have their own lifecycle and cleanup behavior. Configure hook deletion policies or Job TTL carefully to avoid leaving completed resources behind.

---

## 19. Helm Tests

Helm supports chart tests using Kubernetes resources, commonly Jobs.

A test template can use the `test` hook.

Example:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: "{{ .Release.Name }}-test"
  annotations:
    helm.sh/hook: test
spec:
  containers:
    - name: test
      image: busybox:1.36
      command: ["sh", "-c", "echo Application test successful"]
  restartPolicy: Never
```

Run tests:

```bash
helm test my-app
```

Check the result:

```bash
kubectl get pods
```

---

## 20. Helm Secrets and Security

Helm values files may contain sensitive configuration.

Avoid committing plaintext passwords, API keys or access tokens to Git repositories.

Recommended practices:

- Use Kubernetes Secrets or an external secret manager.
- Use External Secrets Operator where appropriate.
- Restrict access to Helm release information.
- Avoid exposing secret values in CI/CD logs.
- Use trusted chart repositories.
- Pin chart versions and review chart contents before installation.

**Important:** Helm is not itself a secret-management system. Helm release information can contain rendered Kubernetes manifests and values, so protect access to the underlying release storage.

---

## 21. Helm in CI/CD and GitOps

Helm is commonly used in deployment pipelines.

### Helm with CI/CD

```text
       Developer Pushes Code
                 |
                 v
           CI Pipeline
                 |
                 v
        Build Docker Image
                 |
                 v
       Push Image to Registry
                 |
                 v
       Update Helm Values
                 |
                 v
          helm upgrade
                 |
                 v
        Kubernetes Cluster
```

Example deployment command:

```bash
helm upgrade --install my-app ./helm/my-chart \
  --namespace production \
  --create-namespace \
  --set image.repository=my-registry/my-app \
  --set image.tag=1.0.2
```

### Helm with Argo CD

Argo CD supports Helm charts as an application source.

```text
              Git Repository
                    |
                    v
               Helm Chart
                    |
                    v
                 Argo CD
                    |
                    v
           Kubernetes Cluster
                    |
                    v
              Application
```

**Important:** When Argo CD deploys a Helm chart, it uses Helm to render the manifests. Argo CD manages application synchronization and lifecycle; it does not normally manage the application as a Helm release through `helm install` and `helm upgrade`.

---

## 22. Helm vs Kustomize

| Feature | Helm | Kustomize |
|---|---|---|
| Main purpose | Package and manage applications | Customize Kubernetes manifests |
| Configuration | Templates and values | Base and overlays |
| Reusability | Charts | Bases and components |
| Release management | Yes | No built-in release management |
| Rollback | Helm release history | Depends on deployment tool |
| Package repositories | Supported | Not its primary model |
| Common usage | Application packaging | Environment-specific customization |

**Remember:**

- Helm uses templates to generate manifests.
- Kustomize modifies existing Kubernetes YAML through overlays and patches.

---

## 23. Important Helm Commands – Quick Revision

| Command | Purpose |
|---|---|
| `helm version` | Check Helm version |
| `helm create my-chart` | Create a chart |
| `helm install RELEASE CHART` | Install a chart |
| `helm list -A` | List releases across namespaces |
| `helm upgrade RELEASE CHART` | Upgrade a release |
| `helm rollback RELEASE REVISION` | Roll back a release |
| `helm uninstall RELEASE` | Uninstall a release |
| `helm status RELEASE` | Check release status |
| `helm history RELEASE` | View release history |
| `helm get values RELEASE` | Get release values |
| `helm get manifest RELEASE` | Get rendered manifests |
| `helm template RELEASE CHART` | Render templates |
| `helm lint CHART` | Validate chart |
| `helm repo add` | Add a repository |
| `helm repo update` | Update repository metadata |
| `helm search repo` | Search repositories |
| `helm dependency update` | Update dependencies |
| `helm test RELEASE` | Run chart tests |

---

## 24. Troubleshooting

| Problem | Possible Reason | What to Check |
|---|---|---|
| Chart installation fails | Invalid chart or YAML | Run `helm lint` |
| Release already exists | Release name is already used | Run `helm list -A` |
| Incorrect replica count | Wrong values or override | Run `helm get values` |
| Upgrade fails | Invalid template or Kubernetes resource | Use `helm upgrade --dry-run --debug` |
| Release stuck in pending state | Previous operation or hook problem | Check `helm status` and Kubernetes Jobs |
| Chart not found | Repository not added or updated | Run `helm repo update` |
| Dependency missing | Dependencies not downloaded | Run `helm dependency update` |
| Application not working | Kubernetes workload issue | Run `kubectl describe` and inspect logs |

Useful commands:

```bash
helm list -A

helm status my-app

helm history my-app

helm get values my-app

helm get manifest my-app

kubectl get pods -A

kubectl get events -A --sort-by=.lastTimestamp
```

---

## 25. Quick Revision

| Topic | Remember |
|---|---|
| Helm | Kubernetes package manager |
| Chart | Package containing templates and configuration |
| Release | Installed instance of a chart |
| Chart.yaml | Chart metadata |
| values.yaml | Default configuration values |
| templates/ | Kubernetes manifest templates |
| `helm install` | Installs a chart |
| `helm upgrade` | Updates an existing release |
| `helm rollback` | Restores a previous revision |
| `helm uninstall` | Removes a release |
| `helm repo` | Manages chart repositories |
| `helm template` | Renders templates locally |
| `helm lint` | Checks chart for common issues |
| `helm dependency` | Manages chart dependencies |
| Helm Hooks | Run resources during release lifecycle |
| Helm with Argo CD | Argo CD renders and synchronizes Helm chart manifests |

---

## 26. Official Documentation

### Helm

- [Helm Documentation](https://helm.sh/docs/)
- [Installing Helm](https://helm.sh/docs/intro/install/)
- [Helm Charts](https://helm.sh/docs/topics/charts/)
- [Helm Commands](https://helm.sh/docs/helm/)
- [Helm Hooks](https://helm.sh/docs/topics/charts_hooks/)
- [Helm Chart Tests](https://helm.sh/docs/topics/chart_tests/)
- [Helm Dependencies](https://helm.sh/docs/helm/helm_dependency/)

### Argo CD

- [Helm with Argo CD](https://argo-cd.readthedocs.io/en/stable/user-guide/helm/)

---

**Final takeaway:** Helm packages Kubernetes manifests into reusable charts and manages their releases. Learn chart structure, values, templates, installation, upgrades, rollback and debugging commands to confidently manage Kubernetes applications.
