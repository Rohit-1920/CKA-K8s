# ☸️ Kubernetes Kustomize

> Learn how Kustomize customizes Kubernetes YAML manifests for different environments without using templates or duplicating complete configuration files.

---

## 1. What is Kustomize?

Kustomize is a Kubernetes configuration management tool.

It allows us to customize Kubernetes YAML manifests for different environments without modifying the original files.

For example, suppose we deploy the same application in:

- Development
- Testing
- Production

The application Deployment may remain the same, but the configurations can differ.

| Configuration | Development | Production |
|---|---|---|
| Replicas | 1 | 3 |
| Image | nginx:1.27 | nginx:1.28 |
| Service | ClusterIP | LoadBalancer |
| Namespace | dev | production |

Without Kustomize, we may maintain separate YAML files for every environment.

With Kustomize, we maintain a common configuration called **Base** and environment-specific configurations called **Overlays**.

### How Kustomize Works

```text
                Base
                 |
       +---------+---------+
       |         |         |
       v         v         v
   Development  Testing  Production
    Overlay     Overlay    Overlay
       |         |         |
       v         v         v
   Customized Kubernetes Manifests
```

**Important:** Kustomize is built into `kubectl`. We can use it without installing a separate tool.

---

## 2. Why Do We Use Kustomize?

| Problem | How Kustomize Helps |
|---|---|
| Duplicate YAML files | Reuses common configuration |
| Different environments | Uses overlays |
| Manual configuration changes | Applies patches |
| Different image versions | Supports image transformations |
| Repeated labels | Supports common labels |
| ConfigMap and Secret generation | Generates resources from files or literals |
| Configuration management | Keeps base manifests reusable |

### Without Kustomize

```text
project/
|
+-- dev/
|   +-- deployment.yaml
|   +-- service.yaml
|
+-- staging/
|   +-- deployment.yaml
|   +-- service.yaml
|
+-- production/
    +-- deployment.yaml
    +-- service.yaml
```

The same Deployment and Service definitions are repeated.

### With Kustomize

```text
project/
|
+-- base/
|   +-- deployment.yaml
|   +-- service.yaml
|   +-- kustomization.yaml
|
+-- overlays/
    |
    +-- dev/
    |   +-- kustomization.yaml
    |
    +-- staging/
    |   +-- kustomization.yaml
    |
    +-- production/
        +-- kustomization.yaml
```

The base contains common resources, and overlays contain environment-specific changes.

---

## 3. Important Kustomize Components

| Component | Description |
|---|---|
| Base | Common Kubernetes configuration |
| Overlay | Environment-specific customization |
| kustomization.yaml | File that defines resources and customizations |
| Resources | Kubernetes YAML files included in a build |
| Patches | Modify selected fields in existing resources |
| ConfigMap Generator | Generates ConfigMaps |
| Secret Generator | Generates Secrets |
| Namespace | Sets namespace for generated resources |
| Images | Changes container image names, tags or digests |
| Common Labels | Adds common labels to resources |

**Remember:** Kustomize works with normal Kubernetes YAML files. It does not require Go templates like Helm.

---

## 4. Install Kustomize

Kustomize is integrated into modern `kubectl` versions.

### Step 1. Verify kubectl

```bash
kubectl version --client
```

### Step 2. Check Kustomize Version

```bash
kubectl kustomize --help
```

### Step 3. Check Standalone Kustomize (Optional)

If you want to use the standalone CLI:

```bash
kustomize version
```

You can install it using the official installation instructions:

https://kubectl.docs.kubernetes.io/installation/kustomize/

**Important:** For normal Kubernetes usage and CKA practice, `kubectl kustomize` and `kubectl apply -k` are sufficient.

---

## 5. Understanding kustomization.yaml

`kustomization.yaml` is the main configuration file used by Kustomize.

It tells Kustomize which resources to include and what customizations to apply.

Example:

```yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization

resources:
  - deployment.yaml
  - service.yaml
```

### Important Fields

| Field | Purpose |
|---|---|
| `apiVersion` | Kustomize configuration API version |
| `kind` | Always `Kustomization` |
| `resources` | Lists Kubernetes resource files or bases |
| `namespace` | Sets namespace for resources |
| `namePrefix` | Adds prefix to resource names |
| `nameSuffix` | Adds suffix to resource names |
| `commonLabels` | Adds common labels |
| `commonAnnotations` | Adds common annotations |
| `images` | Changes container image information |
| `patches` | Modifies existing resources |
| `configMapGenerator` | Generates ConfigMaps |
| `secretGenerator` | Generates Secrets |

---

## 6. Create a Basic Kustomize Project

Let's create a simple application using Deployment and Service.

### Step 1. Create Project Directory

```bash
mkdir kustomize-demo
cd kustomize-demo
```

### Step 2. Create Deployment

Create `deployment.yaml`:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx
spec:
  replicas: 2
  selector:
    matchLabels:
      app: nginx
  template:
    metadata:
      labels:
        app: nginx
    spec:
      containers:
        - name: nginx
          image: nginx:1.27
          ports:
            - containerPort: 80
```

### Step 3. Create Service

Create `service.yaml`:

```yaml
apiVersion: v1
kind: Service
metadata:
  name: nginx
spec:
  type: ClusterIP
  selector:
    app: nginx
  ports:
    - port: 80
      targetPort: 80
```

### Step 4. Create kustomization.yaml

```yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization

resources:
  - deployment.yaml
  - service.yaml
```

Project structure:

```text
kustomize-demo/
|
+-- deployment.yaml
+-- service.yaml
+-- kustomization.yaml
```

### Step 5. Build the Configuration

```bash
kubectl kustomize .
```

This renders the final Kubernetes YAML after applying Kustomize configuration.

It does not deploy anything to the cluster.

### Step 6. Apply the Configuration

```bash
kubectl apply -k .
```

The `-k` option tells kubectl to process a Kustomize directory.

### Step 7. Verify

```bash
kubectl get deployments
kubectl get services
kubectl get pods
```

**Remember:**

- `kubectl kustomize` renders the final YAML.
- `kubectl apply -k` builds and applies the resources.

---

## 7. Understanding Base and Overlays

This is one of the most important concepts in Kustomize.

### Base

Base contains common Kubernetes resources shared across environments.

Example structure:

```text
project/
|
+-- base/
|   +-- deployment.yaml
|   +-- service.yaml
|   +-- kustomization.yaml
|
+-- overlays/
    |
    +-- dev/
    |   +-- kustomization.yaml
    |
    +-- production/
        +-- kustomization.yaml
```

The base contains the default Deployment and Service.

### Base kustomization.yaml

```yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization

resources:
  - deployment.yaml
  - service.yaml
```

### Development Overlay

Create `overlays/dev/kustomization.yaml`:

```yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization

resources:
  - ../../base

namespace: dev

replicas:
  - name: nginx
    count: 1
```

### Production Overlay

Create `overlays/production/kustomization.yaml`:

```yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization

resources:
  - ../../base

namespace: production

replicas:
  - name: nginx
    count: 3
```

### Final Structure

```text
project/
|
+-- base/
|   +-- deployment.yaml
|   +-- service.yaml
|   +-- kustomization.yaml
|
+-- overlays/
    |
    +-- dev/
    |   +-- kustomization.yaml
    |
    +-- production/
        +-- kustomization.yaml
```

### Build Development Configuration

```bash
kubectl kustomize overlays/dev
```

### Build Production Configuration

```bash
kubectl kustomize overlays/production
```

### Deploy Development

```bash
kubectl apply -k overlays/dev
```

### Deploy Production

```bash
kubectl apply -k overlays/production
```

The same base manifests are reused, but each overlay applies different configurations.

---

## 8. Patches in Kustomize

Patches allow us to modify existing Kubernetes resources without changing the original base files.

For example, the base Deployment has two replicas.

We want:

- Development: 1 replica
- Production: 5 replicas

We can use patches to change the replica count.

Kustomize supports different patch styles, including strategic merge patches and JSON 6902 patches.

### A. Strategic Merge Patch

Create `overlays/dev/replica-patch.yaml`:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx
spec:
  replicas: 1
```

Update `overlays/dev/kustomization.yaml`:

```yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization

resources:
  - ../../base

patches:
  - path: replica-patch.yaml

namespace: dev
```

The patch changes only the replica count.

Other Deployment fields remain inherited from the base.

### B. JSON 6902 Patch

JSON 6902 patches allow us to modify specific fields using operations such as `add`, `replace` and `remove`.

Example:

```yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization

resources:
  - ../../base

patches:
  - target:
      group: apps
      version: v1
      kind: Deployment
      name: nginx
    patch: |-
      - op: replace
        path: /spec/replicas
        value: 4
```

Here:

- `target` identifies the Kubernetes resource.
- `op` specifies the operation.
- `path` identifies the field.
- `value` provides the new value.

**Remember:** Strategic merge and JSON 6902 patches are both supported through the `patches` field.

---

## 9. Changing Container Images

Kustomize allows us to change container image names, tags and digests without editing the original Deployment.

Suppose the base Deployment contains:

```yaml
containers:
  - name: nginx
    image: nginx:1.27
```

In the production overlay:

```yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization

resources:
  - ../../base

images:
  - name: nginx
    newName: myregistry/nginx
    newTag: "2.0"
```

Build the production configuration:

```bash
kubectl kustomize overlays/production
```

The resulting image becomes:

```yaml
image: myregistry/nginx:2.0
```

This is useful when the same application needs different image versions across environments.

---

## 10. Namespace Customization

Kustomize can assign a namespace to resources.

Example:

```yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization

resources:
  - deployment.yaml
  - service.yaml

namespace: production
```

When built, namespaced resources receive the `production` namespace.

Apply:

```bash
kubectl apply -k .
```

Verify:

```bash
kubectl get all -n production
```

**Important:** The namespace field does not create the Namespace resource itself. If the namespace does not exist, create it separately or include a Namespace manifest in the resources.

---

## 11. Name Prefix and Suffix

Kustomize can add prefixes or suffixes to resource names.

### Name Prefix

```yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization

resources:
  - deployment.yaml
  - service.yaml

namePrefix: dev-
```

A resource named `nginx` becomes:

```text
dev-nginx
```

### Name Suffix

```yaml
nameSuffix: -v1
```

A resource named `nginx` becomes:

```text
nginx-v1
```

Kustomize also updates many recognized references to renamed resources, such as Service selectors and workload references, when supported by its built-in transformations.

---

## 12. Common Labels and Annotations

Kustomize can add common labels and annotations to resources.

### Common Labels

```yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization

resources:
  - deployment.yaml
  - service.yaml

commonLabels:
  environment: production
  team: platform
```

### Common Annotations

```yaml
commonAnnotations:
  managed-by: kustomize
  owner: devops-team
```

**Note:** `commonLabels` is a legacy field in current Kustomize usage. Prefer `labels` for new configurations, especially when controlling whether labels should be added to selectors.

Example:

```yaml
labels:
  - pairs:
      environment: production
      team: platform
    includeSelectors: false
```

---

## 13. ConfigMap Generator

Kustomize can generate ConfigMaps from literals or files.

### Generate ConfigMap from Literals

Add this to `kustomization.yaml`:

```yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization

configMapGenerator:
  - name: app-config
    literals:
      - APP_ENV=production
      - LOG_LEVEL=info
```

Build:

```bash
kubectl kustomize .
```

Kustomize generates a ConfigMap containing the specified values.

### Generate ConfigMap from a File

Create `application.properties`:

```properties
APP_ENV=production
LOG_LEVEL=info
```

Update `kustomization.yaml`:

```yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization

configMapGenerator:
  - name: app-config
    files:
      - application.properties
```

Apply:

```bash
kubectl apply -k .
```

Verify:

```bash
kubectl get configmaps
```

**Important:** Kustomize normally adds a content hash suffix to generated ConfigMap names. It also updates recognized references to generated ConfigMaps in supported workload resources. When the content changes, the generated name changes, which can trigger a Deployment rollout.

---

## 14. Secret Generator

Kustomize can generate Kubernetes Secrets from literals or files.

Example:

```yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization

secretGenerator:
  - name: app-secret
    literals:
      - username=admin
      - password=example-password
```

Apply:

```bash
kubectl apply -k .
```

Verify:

```bash
kubectl get secrets
```

**Security warning:** Do not commit real passwords, tokens or credentials in plaintext to Git. Kustomize Secret generation does not encrypt secrets. Use an external secret manager or an encrypted secrets workflow for production.

---

## 15. Components in Kustomize

Kustomize Components allow reusable configuration features to be applied to different overlays.

For example, we may want to enable monitoring in both development and production without duplicating the monitoring configuration.

Example structure:

```text
project/
|
+-- base/
|
+-- components/
|   |
|   +-- monitoring/
|       +-- kustomization.yaml
|       +-- monitoring-config.yaml
|
+-- overlays/
    |
    +-- dev/
    |   +-- kustomization.yaml
    |
    +-- production/
        +-- kustomization.yaml
```

Example component:

```yaml
apiVersion: kustomize.config.k8s.io/v1alpha1
kind: Component

resources:
  - monitoring-config.yaml
```

Reference it from an overlay:

```yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization

resources:
  - ../../base

components:
  - ../../components/monitoring
```

Components allow optional configuration to be shared across multiple overlays.

**Note:** Component support depends on the Kustomize version available in your environment.

---

## 16. Kustomize in CI/CD and GitOps

Kustomize is commonly used in CI/CD pipelines and GitOps workflows.

### Kustomize with CI/CD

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
        Update Kustomize Overlay
                  |
                  v
          kubectl apply -k
                  |
                  v
         Kubernetes Cluster
```

Example deployment command:

```bash
kubectl apply -k overlays/production
```

### Kustomize with Argo CD

Argo CD supports Kustomize natively.

```text
              Git Repository
                    |
                    v
              Kustomize Base
                    |
                    v
             Production Overlay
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

Argo CD reads the Git repository, builds the Kustomize configuration and synchronizes the resulting manifests with the Kubernetes cluster.

**Important:** With GitOps, the Git repository acts as the source of truth. Changes are committed to Git, and Argo CD reconciles the cluster with the desired configuration.

---

## 17. Important Kustomize Commands – Quick Revision

| Command | Purpose |
|---|---|
| `kubectl kustomize .` | Build and render Kustomize configuration |
| `kubectl apply -k .` | Build and apply configuration |
| `kubectl delete -k .` | Delete resources defined by the Kustomize build |
| `kubectl diff -k .` | Show differences between desired and live resources |
| `kustomize build .` | Build using standalone Kustomize CLI |
| `kubectl get all -n dev` | View common resources in a namespace |
| `kubectl describe deployment nginx` | Inspect a Deployment |
| `kubectl get kustomizations` | Not a standard command unless an additional controller provides this resource |

---

## 18. Helm vs Kustomize

Both tools help manage Kubernetes configurations, but they solve different problems.

| Feature | Helm | Kustomize |
|---|---|---|
| Main purpose | Package and manage applications | Customize Kubernetes manifests |
| Configuration | Templates and values | Base and overlays |
| Reusability | Charts | Bases and components |
| Templating | Go templates | No template engine required |
| Environment customization | Values files | Overlays and patches |
| Release management | Yes | No built-in release management |
| Rollback | Helm release history | Depends on deployment tool |
| Built into kubectl | No | Yes |
| Common usage | Application packaging | Environment-specific customization |

### When to Use Helm?

Use Helm when:

- Installing third-party applications.
- Packaging reusable applications.
- Managing application releases.
- Sharing charts across teams.

### When to Use Kustomize?

Use Kustomize when:

- Maintaining plain Kubernetes YAML.
- Deploying the same application across environments.
- Applying environment-specific patches.
- Avoiding duplicated manifests.

**Remember:** Helm and Kustomize can also be used together. For example, Kustomize can customize a Helm chart through its Helm integration when configured and supported by the installed Kustomize version.

---

## 19. Troubleshooting

| Problem | Possible Reason | What to Check |
|---|---|---|
| `kustomization.yaml` not found | Wrong directory or filename | Check current directory and filename |
| Resource not found | Incorrect resource path | Check `resources` entries |
| Invalid patch | Incorrect target or patch format | Validate patch YAML |
| Namespace does not exist | Namespace resource not created | Create namespace or include its manifest |
| Changes not applied | Incorrect overlay or build | Run `kubectl kustomize` |
| Image not updated | Image name does not match the original image | Check the `images` field |
| ConfigMap not updated | Wrong generator input or directory | Rebuild and inspect generated output |
| Apply fails | Kubernetes validation or permission issue | Inspect error and use `kubectl describe` |

Useful commands:

```bash
kubectl kustomize overlays/dev

kubectl diff -k overlays/dev

kubectl apply -k overlays/dev

kubectl get pods -n dev

kubectl get events -n dev --sort-by=.lastTimestamp
```

---

## 20. Quick Revision

| Topic | Remember |
|---|---|
| Kustomize | Kubernetes configuration customization tool |
| Base | Common Kubernetes manifests |
| Overlay | Environment-specific customization |
| kustomization.yaml | Main configuration file |
| Patches | Modify existing resources |
| Strategic Merge Patch | Changes selected resource fields |
| JSON 6902 Patch | Uses add, replace and remove operations |
| ConfigMap Generator | Generates ConfigMaps |
| Secret Generator | Generates Secrets |
| Images | Changes image names, tags or digests |
| Namespace | Sets namespace for resources |
| Components | Reusable optional configurations |
| `kubectl kustomize` | Renders configuration |
| `kubectl apply -k` | Applies configuration |
| Argo CD | Supports Kustomize natively |

---

## 21. Official Documentation

### Kubernetes

- [Kustomize Documentation](https://kubernetes.io/docs/tasks/manage-kubernetes-objects/kustomization/)
- [Kustomize Reference](https://kubectl.docs.kubernetes.io/references/kustomize/)
- [Kustomize Installation](https://kubectl.docs.kubernetes.io/installation/kustomize/)

### Argo CD

- [Kustomize with Argo CD](https://argo-cd.readthedocs.io/en/stable/user-guide/kustomize/)

---

**Final takeaway:** Kustomize allows us to reuse common Kubernetes manifests and customize them for different environments using bases, overlays and patches. Understand `kustomization.yaml`, `kubectl apply -k`, image transformations and environment overlays to manage Kubernetes configurations effectively.
