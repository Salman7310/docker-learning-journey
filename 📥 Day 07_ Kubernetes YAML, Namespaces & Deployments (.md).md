# Day 07: Kubernetes YAML, Namespaces, Deployments and Scaling

> **Learning journey:** Docker to Kubernetes | **Level:** Beginner to intermediate  
> **Based on:** Supplied lecture transcript and two CloudDevOpsHub instructor note sets (Kubernetes Session 34).  
> **Goal:** Write manifests, isolate workloads, manage replicas, understand storage and networking, and practise safely.

## Learning outcomes

After this session you should be able to:

1. Create a Kubernetes Namespace using CLI and YAML.
2. Understand `apiVersion`, `kind`, `metadata` and `spec`.
3. Set container CPU and memory requests/limits.
4. Create a Deployment and scale it to multiple replicas.
5. Explain why deleted Deployment Pods are recreated.
6. Use Services and DNS rather than hardcoded Pod IP addresses.
7. Distinguish Deployment, ReplicaSet, StatefulSet, PV and PVC.
8. Perform safe cleanup and explain common interview scenarios.

---

## 1. Quick architecture recap

Kubernetes has two major parts:

| Control plane | Purpose |
|---|---|
| API server | Receives and validates requests from `kubectl` and controllers |
| etcd | Stores cluster configuration and desired/current object state |
| Scheduler | Assigns unscheduled Pods to suitable nodes |
| Controller manager | Runs reconciliation controllers that maintain desired state |

| Worker node | Purpose |
|---|---|
| Kubelet | Ensures assigned Pod containers run and reports their status |
| Container runtime | Runs containers, commonly `containerd` |
| Networking implementation | Enables Pod networking and Service routing; may include kube-proxy |

**Flow:** `kubectl → API server → etcd/controllers → scheduler → kubelet → container runtime → Pod`.

Kubernetes does not require Docker Engine on nodes. A Docker-built OCI image can still run with `containerd`.

## 2. GKE Standard cluster setup (optional cloud lab)

The lecture used **Google Kubernetes Engine (GKE) Standard** to practise managing node pools. Autopilot is another valid mode that reduces node-management work.

1. Open Google Cloud Console → **Kubernetes Engine → Clusters → Create**.
2. Choose **Standard**, a project, region or zone, and supported Kubernetes version.
3. For a small learning cluster, choose a modest node pool and disk (the instructor demonstrated **30 GB per node**). Check the estimate before creating.
4. A regional pool with **3 nodes per zone across 3 zones** has **9 worker nodes**. A zonal cluster can be much smaller.
5. Create the cluster, then select **Connect** to obtain the actual credentials command.

```bash
# Replace placeholders with values from your GKE Connect screen.
gcloud container clusters get-credentials CLUSTER_NAME \
  --zone ZONE --project PROJECT_ID
kubectl cluster-info
kubectl get nodes -o wide
kubectl config current-context
```

For a regional cluster, use `--region REGION` instead of `--zone ZONE`.

**From your laptop:** Install Google Cloud CLI and the GKE authentication plugin, authenticate with `gcloud auth login`, set the project, and run the generated credentials command. Do not commit `~/.kube/config` to GitHub.

> **Cost warning:** GKE nodes, disks, load balancers, IP addresses and backups can incur charges even during practice. Delete disposable clusters and inspect leftover resources. Free credits do not mean all resources are free.

## 3. Kubernetes YAML basics

A Kubernetes YAML file is called a **manifest**. It describes the desired resource state.

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: nginx-demo
  labels:
    app: nginx-demo
spec:
  containers:
    - name: nginx
      image: nginx:stable
      ports:
        - containerPort: 80
      resources:
        requests:
          cpu: "100m"
          memory: "128Mi"
        limits:
          cpu: "500m"
          memory: "256Mi"
```

| Field | Meaning |
|---|---|
| `apiVersion` | Kubernetes API group/version, e.g. `v1` for Pod |
| `kind` | Resource type: Pod, Namespace, Deployment, Service, etc. |
| `metadata.name` | Name of the object |
| `metadata.labels` | Key-value tags for grouping and selection |
| `spec` | Desired configuration |
| `containers` | Container image, name, ports and resource settings |

**Formatting:** YAML indentation matters. Use spaces, not tabs. `.yaml` and `.yml` both work. `---` separates multiple YAML documents.

### CPU and memory explained

- `100m` CPU = **0.1 CPU core**; `500m` = **0.5 CPU core**.
- `128Mi` = **128 mebibytes** (binary units); it is not the same notation as `128M`.
- **Request:** resource amount used for scheduling and reserved capacity calculations.
- **Limit:** upper bound enforced by the runtime; CPU may be throttled, while exceeding memory can lead to OOM termination.

**Practical:** Don't set limits randomly. Measure actual application usage and adjust for startup spikes and workload requirements.

## 4. Namespaces: logical organization

A Namespace groups namespaced Kubernetes resources inside one cluster. Teams commonly use namespaces such as `dev`, `qa`, `monitoring`, or `ci-cd`.

**CLI method:**

```bash
kubectl create namespace docker-learning
kubectl get namespaces
kubectl get pods -n docker-learning
```

**YAML method:** Save as `namespace.yaml`:

```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: docker-learning
  labels:
    purpose: practice
```

```bash
kubectl apply -f namespace.yaml
kubectl get ns
```

`kubectl apply -f` can create **or update** a resource declaratively. You do not need to use `create` the first time and `apply` only later.

### Does a namespace provide full isolation?

**No.** It scopes resource names and helps with organization, RBAC, quotas and policies. It does **not** automatically block network traffic between namespaces or create separate nodes. For stronger separation, configure:

- **RBAC:** who can access resources.
- **NetworkPolicy:** permitted Pod traffic, with a compatible CNI.
- **ResourceQuota/LimitRange:** resource usage boundaries.
- **Pod Security Admission:** workload security restrictions.
- **Separate clusters:** when production needs a stronger security or failure boundary.

## 5. Deployments: manage replicas automatically

A **bare Pod** created with `kubectl run` is not automatically replaced after deletion. A **ReplicaSet** maintains the requested number of Pods. A **Deployment** manages ReplicaSets and adds rollout and rollback features.

### Create a Deployment from the CLI

```bash
kubectl -n docker-learning create deployment nginx-web \
  --image=nginx:stable --replicas=3
kubectl -n docker-learning get deployments
kubectl -n docker-learning get replicasets
kubectl -n docker-learning get pods -o wide
```

### Deployment manifest

Save as `nginx-deployment.yaml`:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx-web
  namespace: docker-learning
spec:
  replicas: 3
  selector:
    matchLabels:
      app: nginx-web
  template:
    metadata:
      labels:
        app: nginx-web
    spec:
      containers:
        - name: nginx
          image: nginx:stable
          ports:
            - containerPort: 80
          resources:
            requests:
              cpu: "100m"
              memory: "128Mi"
            limits:
              cpu: "500m"
              memory: "256Mi"
```

```bash
kubectl apply -f nginx-deployment.yaml
kubectl -n docker-learning rollout status deployment/nginx-web
kubectl -n docker-learning get pods
```

**Choose one creation method for a fresh lab.** If you already created `nginx-web` with the CLI, applying the YAML will update the same resource.

### Scaling and self-healing practice

```bash
kubectl -n docker-learning scale deployment/nginx-web --replicas=5
kubectl -n docker-learning get pods

# Choose one Pod name from the output, then delete only that Pod:
kubectl -n docker-learning delete pod POD_NAME
kubectl -n docker-learning get pods -w
```

The ReplicaSet controller creates a replacement Pod to return to the desired replica count. **Recovery is not necessarily instantaneous**, and replicas do not guarantee zero downtime unless readiness, distribution and sufficient capacity are configured.

To change the image, update the manifest or use `kubectl set image`; check rollout status and retain a known-good version for rollback.

## 6. Why Kubernetes Services matter

Pod IPs can change after rescheduling, scaling or replacement. A **Service** provides a stable DNS name and a stable endpoint for a selected set of Pods.

| Type | Purpose |
|---|---|
| `ClusterIP` | Default internal Service, useful for service-to-service communication |
| `NodePort` | Publishes a port on eligible node IPs; external reachability depends on network/firewall |
| `LoadBalancer` | Requests a provider load balancer; may be public or internal and may incur charges |

Create an internal Service:

```bash
kubectl -n docker-learning expose deployment nginx-web \
  --name=nginx-service --port=80 --target-port=80 --type=ClusterIP
kubectl -n docker-learning get svc
kubectl -n docker-learning get endpointslices
kubectl -n docker-learning port-forward service/nginx-service 8080:80
```

Open `http://localhost:8080` while port-forward is running.

Other workloads in the same namespace can use `http://nginx-service:80`; across namespaces use `nginx-service.docker-learning.svc.cluster.local`.

**Important:** Services can be deleted or misconfigured and can have no healthy endpoints. They provide stable discovery, not a guarantee that an application never fails.

## 7. Deployment vs StatefulSet: don't confuse them

| Deployment | StatefulSet |
|---|---|
| Interchangeable Pod replicas | Stable Pod identities such as `db-0`, `db-1` |
| Rolling updates and ReplicaSet management | Ordered deployment/scaling where configured |
| Common for stateless web/API workloads | Common for databases, brokers and clustered stateful software |
| Storage can still be mounted | Often uses `volumeClaimTemplates` for per-Pod persistent storage |

**Correction from the lecture:** Different Android/iOS/TV frontends or different subscription experiences do **not** automatically require StatefulSets. Those are usually separate application Deployments or application-level feature/configuration decisions. StatefulSet is about **stable identity and storage**, not personalized UI.

### PV, PVC and StorageClass

- **PersistentVolume (PV):** Kubernetes representation of provisioned storage.
- **PersistentVolumeClaim (PVC):** request for storage capacity and access mode.
- **StorageClass:** defines a storage provisioner and parameters for dynamic provisioning.

A PVC is **not** a user watching a movie, and a PV is **not** the movie itself. The Netflix analogy is useful only for remembering that an application requests durable storage.

Check storage resources:

```bash
kubectl get pv
kubectl -n docker-learning get pvc
kubectl get storageclass
```

Persistent storage is important for databases and Jenkins state. Always plan backups and reclaim policies; deleting a PVC can delete underlying dynamically provisioned storage depending on its reclaim policy.

## 8. Security and access management

The lecture demonstrated sharing access to a Google Cloud project. In real environments:

1. Grant only the required **Google Cloud IAM role**, not Owner by default.
2. Use **Kubernetes RBAC** for Kubernetes API permissions.
3. Prefer time-limited access where supported and review access regularly.
4. Do not share personal credentials, kubeconfig files or access tokens publicly.
5. Store passwords/API keys in an approved secret-management solution.

**ConfigMap vs Secret:** ConfigMaps hold non-sensitive configuration. Kubernetes Secrets hold sensitive values, but base64 encoding is not encryption. Use RBAC, encryption at rest and external secret managers such as Google Secret Manager or HashiCorp Vault as appropriate.

## 9. Optional advanced topics introduced

- **HPA (Horizontal Pod Autoscaler):** adjusts replica count using CPU/memory or custom metrics.
- **Cluster Autoscaler:** adds/removes worker nodes when capacity is needed.
- **KEDA:** scales workloads using event signals such as queue length.
- **Ingress/Gateway API:** HTTP routing, TLS and shared external entry points.
- **Job/CronJob:** one-time or scheduled batch work.
- **Helm:** Kubernetes application packaging and release management.

These are related, but not interchangeable: HPA scales **Pods**, while Cluster Autoscaler scales **nodes**.

## 10. Troubleshooting checklist

| Symptom | Useful commands | Check |
|---|---|---|
| Pod Pending | `kubectl describe pod POD -n docker-learning` | Scheduling events, requests, taints, quotas |
| ImagePullBackOff | `kubectl describe pod POD -n docker-learning` | Image tag, registry auth, network |
| CrashLoopBackOff | `kubectl logs POD --previous -n docker-learning` | App errors, probes, OOM |
| Deployment not ready | `kubectl rollout status deploy/nginx-web -n docker-learning` | Replica readiness and events |
| Service unreachable | `kubectl get svc,endpointslices -n docker-learning` | Selector, endpoints, ports, network |
| PVC Pending | `kubectl describe pvc PVC -n docker-learning` | StorageClass, quota, access mode |

```bash
kubectl -n docker-learning get events --sort-by=.lastTimestamp
kubectl -n docker-learning describe deployment nginx-web
kubectl -n docker-learning logs deployment/nginx-web --tail=50
```

## 11. Daily practice plan (45–60 minutes)

| Session | Practice | Evidence to save in GitHub |
|---|---|---|
| 1 | Connect to cluster; inspect nodes and context | `kubectl cluster-info`, `get nodes` |
| 2 | Create Namespace with CLI and YAML | `kubectl get ns` |
| 3 | Write a Pod YAML with CPU/memory requests and limits | YAML + `describe pod` |
| 4 | Create Deployment with 3 replicas | `get deploy,rs,pods` |
| 5 | Scale to 5; delete one Pod; watch replacement | Before/after Pod list |
| 6 | Create ClusterIP Service and port-forward | Service/endpoints + browser test |
| 7 | Inspect PV/PVC/StorageClass; explain StatefulSet | Command output + comparison notes |
| 8 | Deliberately use a wrong image tag and diagnose | `describe pod` Events |
| 9 | Review RBAC, quotas and namespace security | Short explanation of isolation boundaries |
| 10 | Repeat end-to-end without notes, then clean up | Commands, errors, lessons learned |

### Final cleanup (only on your own lab cluster)

```bash
kubectl delete namespace docker-learning
```

If using a disposable GKE cluster, delete it separately through the GKE console or approved `gcloud container clusters delete` command. Verify remaining disks, static IPs, load balancers and billing resources.

## 12. Interview Q&A: short, accurate answers

1. **What is YAML?** A human-readable format used to declare Kubernetes resources.
2. **What is `kind`?** The resource type, e.g. Pod or Deployment.
3. **`create` vs `apply`?** Create creates a new object; apply declaratively creates or updates desired state.
4. **What is a Namespace?** Logical scope for namespaced resources; not complete security isolation.
5. **What is a Deployment?** Controller-managed resource for replicas and rolling updates.
6. **What is a ReplicaSet?** Controller that maintains the desired count of matching Pods.
7. **What happens if a Deployment Pod is deleted?** Its ReplicaSet creates a replacement.
8. **Does a bare Pod automatically return?** No, not without a controller.
9. **What is `100m` CPU?** One-tenth of a CPU core.
10. **What is `128Mi` memory?** 128 mebibytes.
11. **Request vs limit?** Scheduling reservation versus enforced runtime ceiling.
12. **Why use Services?** Stable discovery and traffic routing to changing Pods.
13. **Deployment vs StatefulSet?** Interchangeable replicas versus stable identities and often per-Pod storage.
14. **PV vs PVC?** Storage resource versus a claim requesting storage.
15. **What is HPA?** Automatic Pod replica scaling based on metrics.
16. **What is Cluster Autoscaler?** Automatic node-capacity adjustment.
17. **Why not store secrets in ConfigMaps?** They are not designed for sensitive data.
18. **Is prod always required to have a separate cluster?** No universal rule, but separation often improves security, compliance and blast-radius control.
19. **Can a Namespace prevent network access?** Not by itself; use NetworkPolicy and supported CNI enforcement.
20. **What is the safest production workflow?** Store manifests in Git, review changes, use CI/GitOps, monitor rollout and retain rollback options.

## 13. Common technical corrections from the lecture

- A ReplicaSet **does** recreate failed/deleted Pods. Deployments manage ReplicaSets and add rollout features.
- StatefulSets are for stable identity and storage, **not** different user interfaces.
- Namespaces are not independent mini-clusters or complete security boundaries.
- Services can be removed or fail to route traffic; they are not immortal.
- Pod IPs are not guaranteed to remain stable; use Service DNS.
- One Pod can contain multiple containers; there is no universal “one container and one volume” rule.
- The Pod limit per node depends on GKE configuration; **110 is not a universal maximum**.
- `e2-standard-2` means **2 vCPUs and 8 GB RAM**, not 1 vCPU.
- Kubernetes resource limits use units such as `m` for CPU and `Mi`/`Gi` for memory.
- Cloud cost, supported versions, node OS defaults and backup capabilities change. Verify them for the selected project and region.

## References

- [CloudDevOpsHub Session 34: Kubernetes Components and GKE](https://github.com/CloudDevOpsHub/MultiCloud-DevOps-AI-Challenge/tree/main/Session-34-Kubernetes-Components-GKE)
- [Kubernetes Namespaces](https://kubernetes.io/docs/concepts/overview/working-with-objects/namespaces/)
- [Kubernetes Deployments](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/)
- [Kubernetes StatefulSets](https://kubernetes.io/docs/concepts/workloads/controllers/statefulset/)
- [Kubernetes Resource Management](https://kubernetes.io/docs/concepts/configuration/manage-resources-containers/)
- [Kubernetes Services](https://kubernetes.io/docs/concepts/services-networking/service/)

*Adapted from the user-supplied lecture and two instructor note sets. Repeated conversation removed, technical inaccuracies corrected, and reproducible lab exercises added. Commands have not been executed on your infrastructure.*
