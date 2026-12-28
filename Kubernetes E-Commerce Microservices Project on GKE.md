# Day 08: Kubernetes E-Commerce Microservices Project on GKE

> **Learning notes | CloudDevOpsHub session | 28 Dec 2026**  
> Based on today's lecture and previously saved interview-reference screenshots. This is a **practice project narrative**, not a claim that I performed these activities in my employer's production environment.

## Learning objectives

By the end, explain **why microservices**, identify an e-commerce request flow, understand a **monorepo**, deploy multiple services on **GKE**, test Kubernetes self-healing, distinguish Pod/Deployment/Service deletion, troubleshoot failures, describe a Jenkins CI/CD pipeline, and answer project-based interview follow-ups.

## 1. Monolith vs microservices

| Topic | Monolith | Microservices |
|---|---|---|
| Structure | Business modules deployed together | Business capabilities deployed as separate services |
| Scaling | Usually scale the application as a unit | Scale busy services independently |
| Release | Coordinated application release | Independently deployable services, if contracts permit |
| Failure | A fault may affect a larger application | Better fault isolation is possible, but cascading failures still occur |
| Complexity | Simpler local development and operations | Adds networking, observability, data consistency and CI/CD complexity |
| Technology | Often one stack | Services may use different languages |

**E-commerce example:** Instead of one application handling everything, create a frontend, product catalog, cart, checkout, payment, shipping, currency conversion, recommendations and email/notification services. Each has a defined responsibility and communicates through APIs/events.

**Why choose microservices?** Different business capabilities have different traffic and release needs. If the product catalog receives a spike, its replicas can be increased without scaling every component. However, this does **not** mean all services are independent of each other at runtime: checkout may still depend on payment, cart and inventory.

**Important correction:** Kubernetes does not magically reduce 100 VMs to three. Actual node count depends on CPU, memory, availability, storage, network and capacity. Microservices also do not eliminate infrastructure management; GKE Standard still requires node-pool/workload management.

## 2. E-commerce request flow

1. Customer opens the **frontend** through an external entry point (LoadBalancer or Gateway/Ingress).
2. Frontend calls **product catalog** to display items.
3. **Recommendation** service may suggest related items.
4. **Cart** tracks selected products.
5. **Checkout** coordinates order confirmation.
6. **Payment** handles transaction processing through an appropriate payment provider.
7. **Shipping** processes delivery information.
8. **Email/notification** sends confirmation.
9. **Currency** service converts display prices where needed.

Example: customer searches for a laptop → views catalog → adds it to cart → checks out → pays → receives confirmation. The services may be written in Go, Java, Python, Node.js or other languages; each image packages its own runtime.

**Design note:** Payment failures may block checkout; email failure should ideally not invalidate a completed order. Use timeouts, retries with backoff, idempotency, queues and circuit breakers where appropriate.

## 3. Project structure: source vs release

The instructor demonstrated an open-source-style e-commerce microservices repository with application code under `src/` and Kubernetes deployment definitions under `release/`.

```text
microservices-demo/
├── src/
│   ├── frontend/
│   ├── productcatalogservice/
│   ├── cartservice/
│   ├── checkoutservice/
│   ├── paymentservice/
│   └── ... other services
└── release/
    └── kubernetes-manifests.yaml  # illustrative filename; inspect the repo
```

A **monorepo** stores multiple services in one Git repository. It is **not** the same as a monolithic application. A monorepo can still contain independently deployed microservices. A **multi-repo** approach uses one repository per service.

The class used a combined YAML manifest for convenience. In real projects, separate per-service manifests, **Kustomize** overlays or **Helm** charts can make updates, reviews and rollbacks more targeted.

> **Repository identity:** The transcript describes an official Google microservices demo, but does not provide an exact URL or commit. Do not invent the clone URL or assume a particular manifest filename. Inspect the repository before running commands.

## 4. Prerequisites and GKE setup

- Google Cloud project with billing and suitable quota.
- GKE **Standard** cluster; choose a region/zone and supported Kubernetes version.
- Google Cloud Shell or local Google Cloud CLI + `kubectl` + GKE auth plugin.
- Git, YAML familiarity, container images and access to the repository.

The instructor selected a larger practice node type, approximately **2 vCPU / 8 GiB RAM** (such as `e2-standard-2`). A regional cluster with **one node per zone in three zones has three nodes**, while **three nodes per zone gives nine nodes**. Verify the GKE node pool settings before creating it. Nodes, disks and external load balancers are billable.

```bash
# Replace placeholders with actual values from the GKE Console
PROJECT_ID=your-project-id
CLUSTER_NAME=your-cluster
REGION=your-region

gcloud config set project "$PROJECT_ID"
gcloud container clusters get-credentials "$CLUSTER_NAME" --region "$REGION" --project "$PROJECT_ID"
kubectl config current-context
kubectl cluster-info
kubectl get nodes -o wide
```

**Access:** Use least-privilege IAM and Kubernetes RBAC. Do **not** give Project Owner to classmates merely to access a cluster. Authentication to GCP and authorization to Kubernetes resources are separate concerns.

## 5. Hands-on deployment workflow

**Step A: Inspect the repo before applying.**

```bash
# Use the actual instructor-provided repository URL
# git clone REPOSITORY_URL
# cd microservices-demo
pwd
find . -maxdepth 2 -type f | head -40
kubectl get deployments,services,pods
```

**Step B: Prefer a dedicated namespace.** If the manifest hardcodes namespaces, inspect and adapt it first.

```bash
kubectl create namespace ecommerce-lab
kubectl config set-context --current --namespace=ecommerce-lab
kubectl config view --minify
```

**Step C: Validate manifests, then deploy.** Replace `MANIFEST_FILE.yaml` with the actual path discovered in the repository.

```bash
kubectl apply --dry-run=client -f MANIFEST_FILE.yaml
kubectl apply -f MANIFEST_FILE.yaml
kubectl get deployments
kubectl get pods -o wide
kubectl get services
kubectl get events --sort-by=.lastTimestamp
```

`kubectl apply` **creates missing objects and updates existing ones**. `kubectl create -f` is not required first and commonly reports `AlreadyExists` on re-run. Avoid applying a large combined manifest blindly in production.

**Step D: Verify the storefront.** Identify the external frontend Service, if the demo defines one:

```bash
kubectl get svc
kubectl describe svc frontend-external  # only if this exact name exists
kubectl get pods -w
```

An external LoadBalancer may take time to provision. Open its address only after verifying that the frontend Pods are **Ready** and the Service has healthy endpoints. Other internal services should usually remain `ClusterIP`.

## 6. Kubernetes self-healing demonstration

### Test 1: Delete a Pod managed by a Deployment

```bash
kubectl get pods
kubectl get pod POD_NAME -o jsonpath='{.metadata.ownerReferences[*].kind}'
kubectl delete pod POD_NAME
kubectl get pods -w
kubectl get deployment DEPLOYMENT_NAME
```

**Expected:** If the Pod belongs to a ReplicaSet managed by a Deployment, the controller creates a replacement to restore the desired replica count. The new Pod may have a different name and IP. Recovery is **not necessarily instant**, and the application may briefly lose capacity.

### Test 2: Delete one Deployment (disposable lab only)

```bash
kubectl delete deployment emailservice
kubectl get deployments,pods,services
```

**Expected:** Pods owned by that Deployment are removed; the separate Service object can remain, but may have **no ready endpoints**. Features depending on email can fail even if catalog/frontend still work. Other services may also fail if they synchronously depend on the deleted service.

### Restore only the missing resource

```bash
# Preferred: apply the specific service manifest if available
kubectl apply -f path/to/emailservice-deployment.yaml
kubectl rollout status deployment/emailservice
```

If only a combined manifest exists, applying it can reconcile missing objects, but review changes first. **Do not use `kubectl create -f` to overwrite an existing resource.** If a GitOps controller or pipeline manages the cluster, restore through Git/CI/CD instead of making untracked manual changes.

### Test 3: Delete a Service separately

```bash
kubectl delete service SERVICE_NAME
kubectl get services
```

Deleting a Service **does not automatically delete** its Deployment/Pods. However, clients lose that stable Service endpoint until it is restored.

| Delete | Automatic recreation? | What remains? |
|---|---|---|
| Deployment-owned Pod | Usually yes, via ReplicaSet | Deployment, ReplicaSet, Service |
| Bare Pod created with `kubectl run` | No | Other independent objects |
| Deployment | No, unless external GitOps/operator reconciles | Service may remain without endpoints |
| Service | No, unless external reconciler restores it | Deployment and Pods remain |

## 7. Layer-by-layer troubleshooting: deployment succeeded, app fails

**Interview answer:** “I would investigate layer by layer rather than immediately changing configuration.”

```bash
# 1. Workload status
kubectl get deployments,pods -o wide
kubectl describe pod POD_NAME
kubectl logs POD_NAME --tail=100
kubectl logs POD_NAME --previous  # if the container restarted

# 2. Networking and endpoints
kubectl get svc
kubectl describe svc SERVICE_NAME
kubectl get endpointslices -l kubernetes.io/service-name=SERVICE_NAME

# 3. Rollout
kubectl rollout status deployment/DEPLOYMENT_NAME
kubectl rollout history deployment/DEPLOYMENT_NAME

# 4. Config and events
kubectl get configmaps,secrets
kubectl get events --sort-by=.lastTimestamp
```

Check in order:

1. **Pod state:** `Pending`, `ImagePullBackOff`, `CrashLoopBackOff`, `OOMKilled`, `Running` but not Ready.
2. **Events/logs:** image pull, startup exception, missing dependency, failed probes.
3. **Service:** correct `selector`, matching Pod labels, `port`/`targetPort`, nonempty ready EndpointSlices.
4. **Ingress/Gateway/LoadBalancer:** routes, host/path, DNS, TLS, firewall.
5. **Configuration:** ConfigMaps, Secret references, environment variables and mounts (do not expose Secret values).
6. **Dependencies:** database, payment API, DNS, NetworkPolicy and service-to-service connectivity.
7. **Recent changes:** image tag, release, resource requests/limits, pipeline and rollout history.

**Remember:** `Running` does not mean the application is healthy. Readiness probes and end-to-end checks matter.

## 8. Failed deployment rollback

```bash
kubectl rollout status deployment/product-service
kubectl rollout history deployment/product-service
# After approval and verifying the target revision:
kubectl rollout undo deployment/product-service
# Or choose a known revision:
# kubectl rollout undo deployment/product-service --to-revision=REVISION
kubectl rollout status deployment/product-service
kubectl get pods -l app=product-service
```

The previous revision is **not automatically guaranteed stable**. Verify the desired image/revision and follow change-management approvals. A rollback of Kubernetes objects may not undo database migrations or external changes. Afterwards, check Pod readiness, application endpoints and error rates, then investigate why CI tests did not catch the issue.

## 9. CI/CD flow explained clearly

**Git push → Jenkins trigger → checkout → build → unit/integration tests → Docker image build → security scan → image registry → deployment manifest/image update → Kubernetes rollout → smoke/health checks → monitoring.**

- **Git:** source code and deployment configuration.
- **Jenkins:** pipeline orchestration and automated checks.
- **Dockerfile:** reproducible image build.
- **Registry:** stores versioned container images (Artifact Registry, ECR, ACR, etc.).
- **Kubernetes:** reconciles the desired Deployment and schedules Pods.
- **Post-deploy:** check rollout, endpoints, health, logs and metrics.

For production, use immutable image digests/tags, approvals, credential management, rollback plans and GitOps/Helm where appropriate. The transcript's actual hands-on was **manual YAML deployment**, not evidence that a Jenkins pipeline was built in this session.

## 10. Interview practice: concise Q&A

### Q1. Why did you choose microservices?
Because catalog, cart, checkout, payment and shipping have separate responsibilities and scaling needs. Microservices allow independent releases and targeted scaling, while requiring careful management of interservice dependencies.

### Q2. What Kubernetes objects were used?
Deployments maintain desired Pod replicas and support rollouts; Services provide stable networking. ConfigMaps and Secrets supply configuration; Ingress/Gateway routes external HTTP traffic where configured.

### Q3. What is the relation between monorepo and microservices?
Monorepo is a **source-control organization strategy**; microservices is a **runtime/application architecture**. Multiple independent services can live in one repository.

### Q4. What happens if you delete a Pod?
A Deployment's ReplicaSet replaces it. A standalone Pod has no controller and is not recreated automatically.

### Q5. What happens if you delete a Deployment?
Its managed Pods are removed; its Service can remain without endpoints. Restore the Deployment through its manifest or GitOps source.

### Q6. What happens if you delete a Service?
The Service endpoint disappears, but the Deployment/Pods remain. Reapply the Service definition.

### Q7. Why use `ClusterIP` for internal services?
It provides internal discovery and traffic routing without allocating a public load balancer for every backend.

### Q8. `create` vs `apply`?
`create` creates a new object and errors if it exists. `apply` declaratively creates or updates to match the supplied configuration.

### Q9. How do you troubleshoot an application that is down?
Inspect Pods and events, logs, Service selectors/endpoints, ingress and configuration, then dependencies and recent changes. Fix based on evidence, not guesses.

### Q10. How do you roll back?
Inspect `rollout status` and `rollout history`, choose a known good revision, run `rollout undo` with approval, and verify application health.

### Q11. Why use gRPC instead of REST?
gRPC with Protocol Buffers can be efficient for strongly typed, low-latency internal service calls and streaming; REST/HTTP+JSON is often simpler for public APIs and browser integration. Choose based on requirements, not as a universal rule.

### Q12. What is serverless compared with microservices?
They describe different dimensions: **microservices** splits an application by business capability; **serverless** is an execution/operations model where the provider manages more infrastructure. Microservices can run on serverless platforms too.

## 11. Sample project introduction (practice script, not a CV claim)

> “In this Kubernetes lab, I explored an e-commerce application similar in functionality to a large online marketplace. It was organized into independent services such as frontend, product catalog, cart, checkout, payment and notifications. I reviewed the source code and Kubernetes manifests, connected to a GKE cluster, deployed the application, checked Pods and Services, and tested how the system behaves when a Pod or Deployment is removed. I also practiced the troubleshooting and rollback commands and mapped out how Jenkins could automate build, test, image publishing and deployment.”

**Only replace “lab” with “my company project” if that is genuinely your experience.** The instructor's first-person “DevOps Engineer / Kubernetes Administrator” narrative is a model answer, not evidence of your own role. For interviews and your CV, describe work you personally performed.

## 12. Today's practical checklist

- [ ] Identify the exact source repository and inspect `src/` and `release/`.
- [ ] Create a cost-controlled GKE Standard cluster; verify location, node count and machine type.
- [ ] Connect `kubectl` and confirm the active namespace.
- [ ] Inspect manifest types, labels, selectors, images and Service exposure.
- [ ] Apply manifests in a disposable namespace and check Deployments, Pods, Services and events.
- [ ] Open the frontend and test catalog → cart → checkout in the lab.
- [ ] Delete one Deployment-owned Pod and observe replacement.
- [ ] Delete an email/notification Deployment and record what fails; restore only that resource.
- [ ] Check a Service's EndpointSlices and selector/labels.
- [ ] Inspect rollout history and practice rollback on a deliberately changed test Deployment.
- [ ] Explain the Git/Jenkins/Docker/registry/Kubernetes flow aloud.
- [ ] Write down actual observations, commands and screenshots for GitHub notes.
- [ ] Clean up the cluster and verify remaining disks, IPs and load balancers.

## 13. Quick command cheat sheet

```bash
kubectl get nodes
kubectl get deploy,pods,svc -o wide
kubectl describe pod POD_NAME
kubectl logs POD_NAME --tail=100
kubectl logs POD_NAME --previous
kubectl describe svc SERVICE_NAME
kubectl get endpointslices -l kubernetes.io/service-name=SERVICE_NAME
kubectl apply -f MANIFEST_FILE.yaml
kubectl rollout status deployment/DEPLOYMENT_NAME
kubectl rollout history deployment/DEPLOYMENT_NAME
kubectl rollout undo deployment/DEPLOYMENT_NAME
kubectl get events --sort-by=.lastTimestamp
```

## 14. Key technical corrections from the lecture

- A single failed microservice **can** affect dependent features; isolation is not absolute.
- GKE/Kubernetes capacity is not a fixed “3 VMs for 100 services” rule.
- A Service is not deleted merely because its Deployment is deleted.
- `kubectl create -f` is **not** an overwrite/update command; `apply` supports create/update.
- Self-healing comes from controllers reconciling desired state, not from Kubernetes detecting and fixing arbitrary application bugs.
- A successful Deployment object does not prove successful user transactions.
- A rollback must target a validated revision and may not reverse database changes.
- The exact official repository URL, image tags, manifest path and observed timings were **not recoverable from the transcript**; check the class GitHub link before execution.

## Suggested GitHub commit

`docs: add Kubernetes e-commerce microservices GKE project lab notes`

## Sources

- User-provided lecture transcript: Kubernetes e-commerce microservices deployment, failure tests, troubleshooting and interview discussion.
- User-saved screenshots: microservices rationale; Git/Jenkins/Docker/Kubernetes CI/CD; Kubernetes objects; layered troubleshooting; rollout status/history/undo.
- Previous instructor notes supplied in this conversation: GKE, Deployments, Services, HPA and Kubernetes operations.
