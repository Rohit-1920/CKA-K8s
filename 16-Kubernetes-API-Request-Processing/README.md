# 16. Kubernetes API Request Processing

Understand how the Kubernetes API Server receives, authenticates, authorizes, validates, and processes requests.

---

## 1. What Happens When You Run kubectl?

Whenever you execute a command such as:

```bash
kubectl create deployment nginx --image=nginx
```

`kubectl` sends an HTTP request to the Kubernetes API Server.

The API Server acts as the central entry point for communication with the Kubernetes cluster.

It processes the request before the requested object is stored in `etcd`.

---

## 2. Complete API Request Processing Flow

A typical request that creates or updates a Kubernetes resource passes through these stages:

1. Authentication
2. Authorization
3. Admission Control
4. Validation
5. Persistence in etcd

**Request flow:**

```text
kubectl
   |
   v
Kubernetes API Server
   |
   v
Authentication
   |
   | Who are you?
   v
Authorization
   |
   | Are you allowed?
   v
Admission Control
   |
   | Should this request be modified or rejected?
   v
Validation
   |
   | Is the object valid?
   v
etcd
   |
   v
Object Stored
```

If a stage rejects the request, processing stops and the API Server returns an error.

---

## 3. Authentication – Who Are You?

Authentication identifies the user or service account making the API request.

Kubernetes supports multiple authentication methods:

| Method | Purpose |
|---|---|
| Client Certificates | Authenticate using TLS client certificates |
| Bearer Tokens | Authenticate using tokens |
| OIDC | Authenticate using an external identity provider |
| Authentication Webhook | Delegate authentication to an external service |
| Authenticating Proxy | Use an authenticated identity supplied by a trusted proxy |

**Example:**

```bash
kubectl get pods
```

The API Server identifies the caller using the credentials configured in the active kubeconfig context.

For example:

- A client certificate can identify a user.
- A ServiceAccount token can identify a workload.
- An OIDC token can identify an externally authenticated user.

If authentication fails, the request is rejected with `401 Unauthorized`.

**Remember:** Authentication answers *Who are you?* It does not decide what resources you can access.

---

## 4. Authorization – Are You Allowed?

After authentication, the API Server checks whether the identified user is allowed to perform the requested operation.

Kubernetes supports authorization modes such as:

- RBAC
- Node
- Webhook
- ABAC (legacy authorization mode)

RBAC is commonly used to control access.

**Example:**

A developer attempts:

```bash
kubectl get pods
```

The API Server checks whether the developer has permission to list Pods in the requested namespace.

Check permissions using:

```bash
kubectl auth can-i get pods
```

Check access in a specific namespace:

```bash
kubectl auth can-i get pods -n default
```

If authorization fails, the API Server returns `403 Forbidden`.

**Remember:** Authorization answers *What are you allowed to do?*

---

## 5. Admission Control – Should This Request Be Accepted?

Admission controllers intercept requests after authentication and authorization.

They can:

- Modify incoming objects.
- Validate incoming objects.
- Reject requests that violate cluster policies.
- Apply security or configuration rules.

There are two important types:

### A. Mutating Admission Controllers

These can modify an object before it is persisted.

**Example:**

A Pod is submitted without a specific default setting.

A mutating admission controller can add that setting automatically.

### B. Validating Admission Controllers

These inspect an object and decide whether it should be accepted or rejected.

**Example:**

A policy can reject a Pod that violates an organization's security requirements.

| Type | Responsibility |
|---|---|
| Mutating | Modify the incoming object |
| Validating | Accept or reject the object |

Admission controllers generally apply to requests that create, update, or delete resources. They do not normally intercept read-only requests such as `kubectl get pods`.

---

## 6. Validation – Is the Object Valid?

The API Server also performs API-level validation.

It checks whether the submitted object satisfies the resource's API requirements.

For example:

- Required fields are present.
- Field values have valid formats.
- Specified values satisfy API constraints.
- The object conforms to its resource schema.

**Example:**

```bash
kubectl create deployment nginx --image=nginx
```

The API Server validates the Deployment specification before accepting it.

An invalid object is rejected with an appropriate error.

---

## 7. Persistence – Store the Object in etcd

After the request passes the required processing stages, the API Server persists the accepted object in `etcd`.

`etcd` is Kubernetes' distributed key-value store.

It stores cluster state, including:

- Pods
- Deployments
- Services
- ConfigMaps
- Secrets
- Other Kubernetes resources

**Important:** The API Server communicates with `etcd`. Users and normal Kubernetes components should interact with cluster state through the API Server rather than accessing `etcd` directly.

---

## 8. What Happens After a Deployment Is Created?

Consider:

```bash
kubectl create deployment nginx --image=nginx --replicas=3
```

After the Deployment is accepted and stored:

1. The Deployment Controller observes the new Deployment.
2. It creates a ReplicaSet.
3. The ReplicaSet Controller creates three Pods.
4. The Scheduler assigns suitable nodes to the unscheduled Pods.
5. Kubelets on those nodes start the containers.
6. The API Server receives status updates from cluster components.

**Important:** The API Server does not directly create containers or schedule Pods. Controllers, the scheduler, and kubelets perform their respective responsibilities.

---

## 9. Important HTTP Status Codes

| Status Code | Meaning |
|---|---|
| 200 OK | Request succeeded |
| 201 Created | Resource created |
| 401 Unauthorized | Authentication failed |
| 403 Forbidden | Authorization denied |
| 404 Not Found | Resource not found |
| 409 Conflict | Request conflicts with existing state |
| 422 Unprocessable Entity | Object failed validation |

---

## 10. Quick Revision

| Stage | Main Question | Responsibility |
|---|---|---|
| Authentication | Who are you? | Identifies caller |
| Authorization | Are you allowed? | Checks permissions |
| Admission | Should this request be accepted or modified? | Enforces policies |
| Validation | Is the object valid? | Checks API requirements |
| Persistence | Where is the accepted object stored? | etcd |

### Key Points for CKA

- The API Server is the central entry point for Kubernetes API requests.
- Authentication identifies the caller.
- Authorization determines whether the caller has permission.
- RBAC is an authorization mechanism, not an authentication mechanism.
- Mutating admission controllers can modify objects.
- Validating admission controllers can reject objects.
- Admission control is not generally involved in read-only requests.
- The API Server persists accepted objects in etcd.
- Controllers and the scheduler react to changes asynchronously.
- The API Server does not directly run containers.

---

## Official Documentation

- [Kubernetes API Concepts](https://kubernetes.io/docs/reference/using-api/api-concepts/)
- [Authentication](https://kubernetes.io/docs/reference/access-authn-authz/authentication/)
- [Authorization](https://kubernetes.io/docs/reference/access-authn-authz/authorization/)
- [Admission Controllers](https://kubernetes.io/docs/reference/access-authn-authz/admission-controllers/)
- [etcd in Kubernetes](https://kubernetes.io/docs/concepts/overview/components/#etcd)
