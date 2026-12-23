# Day 05: Kubernetes Fundamentals, GKE and Docker AI

> **Docker Learning Journey** | Transition from Docker to Kubernetes  
> Based on the supplied lecture transcript and instructor notes (Batch 45, 17 November 2026).  
> Goal: Understand the end-to-end deployment flow and safely explore a Kubernetes cluster.

## Learning outcomes

- Explain why teams use Kubernetes for microservices.
- Distinguish **container, Pod, node, cluster, control plane, kubectl and kubelet**.
- Describe **code → artifact → image → registry → Kubernetes Deployment → Pods**.
- Connect to a GKE cluster using kubeconfig and inspect its nodes.
- Understand Docker Gordon, restart policies and basic troubleshooting.

## 1. Why Kubernetes?

Docker packages and runs applications in containers. **Kubernetes** is an open-source container orchestration system that automates scheduling, scaling, rollout and recovery of workloads across machines.

### Monolith vs microservices

| Monolith | Microservices |
|---|---|
| One deployable application | Multiple independently deployable services |
| Simpler deployment and local debugging | Independent releases and scaling |
| Changes may require redeploying whole application | Teams can update a service separately |
| Fewer network boundaries | More distributed-system complexity |

Example: an e-commerce application may have frontend, catalog, checkout and payment services. A payment-service failure **can still affect checkout**: microservices do not automatically guarantee isolation. Use timeouts, retries, circuit breakers and observability.

## 2. Kubernetes vocabulary

| Term | Easy explanation |
|---|---|
| **Container** | Isolated application process created from an image |
| **Pod** | Smallest deployable Kubernetes unit; contains one or more closely coupled containers sharing network and storage resources |
| **Node** | Worker machine (VM or physical) that runs Pods |
| **Cluster** | Kubernetes control plane plus worker nodes |
| **Control plane** | Manages desired state, API requests and scheduling |
| **kubectl** | CLI for interacting with Kubernetes API |
| **kubelet** | Node agent that ensures assigned Pods' containers are running |
| **kube-proxy** | Implements some Service networking rules; implementations can differ |
| **CoreDNS** | Provides DNS-based service discovery inside the cluster |
| **Deployment** | Declaratively manages replicated application Pods through ReplicaSets |
| **Service** | Stable network endpoint for a set of Pods |
| **Manifest** | YAML/JSON declaration of desired Kubernetes resources |

**Container is not equal to Pod.** A Pod often contains one application container, but it can include sidecars. A node is not simply “any VM with software installed”; it must be registered as a Kubernetes worker.

**Node counts:** One worker is enough for a small learning cluster. Three workers are **not universally required**, and workers do **not** need an odd count. Odd numbers are often relevant to **etcd/control-plane quorum**, not worker-node scheduling. Pod limits per node vary by cluster configuration and cloud networking; **110 is not a universal maximum**.

## 3. Kubernetes architecture

### Control plane

- **API server:** Entry point for kubectl and other clients; authenticates and authorizes requests.
- **etcd:** Consistent key-value store for cluster state.
- **Scheduler:** Selects a suitable node for a new Pod.
- **Controller manager:** Reconciles actual state toward desired state.
- **Cloud controller manager:** Integrates cloud-specific infrastructure where applicable.

### Worker node

- **kubelet:** Manages assigned Pods through a container runtime.
- **Container runtime:** Commonly containerd or CRI-O; Kubernetes does not require Docker Engine.
- **Networking components:** Connect Pods and Services using the chosen CNI/network implementation.

**Request flow:** `kubectl → API server → desired state stored → scheduler selects node → kubelet starts Pod via runtime → status reported to API server`.

## 4. End-to-end CI/CD deployment flow

1. Developer writes application code and commits to GitHub/GitLab.
2. Jenkins or another CI tool builds and tests the code.
3. CI produces an artifact (for Java, often a JAR/WAR).
4. Dockerfile packages the artifact into an OCI-compatible container image.
5. CI tags, scans and pushes the image to a registry (Docker Hub, Amazon ECR, Google Artifact Registry, Azure Container Registry).
6. A Kubernetes **Deployment manifest** refers to the published image and desired replica count.
7. `kubectl apply -f deployment.yaml` sends the declaration to the Kubernetes API.
8. Kubernetes schedules Pods; nodes pull the image and start containers.
9. A Service exposes the workload internally; Ingress/Gateway or a LoadBalancer may provide external access.
10. Observe rollout, health, logs and metrics; roll back if necessary.

**Important:** `kubectl apply` does not build a Docker image. The image must already be available to the cluster (or be supplied through a separate build workflow).

## 5. First Kubernetes manifest

Create `deployment.yaml`:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx-demo
spec:
  replicas: 2
  selector:
    matchLabels:
      app: nginx-demo
  template:
    metadata:
      labels:
        app: nginx-demo
    spec:
      containers:
        - name: nginx
          image: nginx:stable
          ports:
            - containerPort: 80
          readinessProbe:
            httpGet:
              path: /
              port: 80
            initialDelaySeconds: 2
            periodSeconds: 5
---
apiVersion: v1
kind: Service
metadata:
  name: nginx-demo
spec:
  selector:
    app: nginx-demo
  ports:
    - port: 80
      targetPort: 80
  type: ClusterIP
```

Run on an **existing, authorized practice cluster**:

```bash
kubectl apply -f deployment.yaml
kubectl get deployments,pods,services
kubectl rollout status deployment/nginx-demo
kubectl port-forward service/nginx-demo 8080:80
# Open http://localhost:8080 in another terminal/browser
```

Clean up when finished:

```bash
kubectl delete -f deployment.yaml
```

`apply` is normally preferred for declarative changes whether a resource is new or already exists. `create` is useful for explicitly creating a new resource, but is not required for a first deployment.

## 6. GKE hands-on: create, connect, verify, delete

**GKE = Google Kubernetes Engine.** Other managed services include **Amazon EKS** and **Azure AKS**. Local alternatives include kind, minikube, k3s and Docker Desktop Kubernetes. Cloud clusters are useful for learning IAM and infrastructure, but local clusters are valid and often cheaper.

### A. Before creating a cluster

- Choose a Google Cloud project with billing and GKE API enabled.
- Check quotas, region/zone, VM sizes and current pricing. **Free credits are not a guarantee of zero cost.**
- For a modest lab, use a **zonal Standard** cluster with **one small worker node** if available; the instructor used a 30 GB boot disk. Defaults and minimums vary.
- Restrict API endpoint/network access and follow least-privilege IAM.

### B. Console workflow

1. Google Cloud Console → **Kubernetes Engine → Clusters → Create**.
2. Choose **Standard** for learning node-pool configuration. **Autopilot** is another valid managed option, not an inferior one.
3. Select region/zone, node pool count, machine type and disk size based on quotas and budget.
4. Review estimated costs, create, and wait until cluster status is ready.
5. Use **Connect** to obtain the generated `gcloud container clusters get-credentials ...` command.

### C. Connect using Cloud Shell or configured local CLI

```bash
# Replace placeholders with your real project/cluster/zone.
gcloud container clusters get-credentials CLUSTER_NAME \
  --zone ZONE --project PROJECT_ID

kubectl cluster-info
kubectl get nodes -o wide
kubectl get pods -A
kubectl config current-context
```

`get-credentials` updates your **kubeconfig** (commonly `~/.kube/config`) with cluster connection information. Kubeconfig can contain sensitive authentication information; do not upload it to a public GitHub repository.

### D. Delete after the lab

Delete the cluster from the console or, if authorized:

```bash
gcloud container clusters delete CLUSTER_NAME \
  --zone ZONE --project PROJECT_ID
```

Then check for leftover disks, load balancers, static IPs and other billable resources. **Never delete a shared or production cluster.**

## 7. Docker AI (Gordon) from the lecture

Docker Desktop's AI assistant **Gordon** was used to generate an Nginx-based travel-booking demo, create a Dockerfile/HTML, run a container, and troubleshoot a port conflict. Availability and `docker ai` CLI behavior depend on the installed Docker Desktop version, entitlement and configuration; verify against your installation rather than assuming offline access or a fixed minimum version.

**Example task:** “Create a simple static travel-booking landing page using Nginx, build the image, and publish it on host port 9090.”

Manual verification commands:

```bash
docker ps -a
docker logs <container>
docker port <container>
docker inspect <container>
curl http://localhost:9090
```

**Port conflict fix:** If host port 80 is occupied, a container listening internally on 80 can usually be published as `-p 9090:80`; editing Nginx's internal listening port is **not** necessary just to change the host port. Review any AI-proposed deletion, overwrite or privileged command before approval.

## 8. Docker restart policies recap

| Policy | Behavior |
|---|---|
| `no` | No automatic restart (default) |
| `on-failure` | Restart after nonzero exit (optionally with retry limit) |
| `always` | Restart on exit and after daemon restart, with manual-stop nuances |
| `unless-stopped` | Restart except when deliberately stopped |

```bash
docker run -d --name restart-web --restart unless-stopped -p 9090:80 nginx:stable
docker inspect -f '{{.HostConfig.RestartPolicy.Name}}' restart-web
docker update --restart unless-stopped restart-web
# On Ubuntu VM, ensure Docker starts at boot:
sudo systemctl enable --now docker
# Clean up:
docker rm -f restart-web
```

A restart policy does not replace monitoring, readiness checks or VM recovery.

## 9. Kubernetes troubleshooting quick reference

| Problem | First checks |
|---|---|
| Cannot reach cluster | `kubectl config current-context`, `kubectl cluster-info`, credentials, IAM, network endpoint |
| Node not ready | `kubectl get nodes`, `kubectl describe node NODE` |
| Pod Pending | `kubectl describe pod POD`, scheduling events, quotas/resources |
| ImagePullBackOff | Image name/tag, registry permissions, pull secrets |
| CrashLoopBackOff | `kubectl logs POD --previous`, `kubectl describe pod POD`, exit codes, probes |
| Service not reachable | `kubectl get svc,endpointslices`, labels/selectors, network policy |
| Deployment stuck | `kubectl rollout status deployment/NAME`, `kubectl describe deployment NAME` |

Useful commands:

```bash
kubectl get pods -A
kubectl describe pod POD_NAME
kubectl logs POD_NAME --tail=100
kubectl get events -A --sort-by=.lastTimestamp
kubectl rollout status deployment/nginx-demo
```

## 10. Interview questions (short answers)

1. **Docker vs Kubernetes?** Docker builds/runs containers; Kubernetes orchestrates container workloads.
2. **Container vs Pod?** A Pod wraps one or more co-located containers with shared networking/storage context.
3. **What is a node?** Registered worker machine running Pods.
4. **What is a cluster?** Control plane and worker capacity managed as one Kubernetes system.
5. **What is kubectl?** CLI client for the Kubernetes API.
6. **What is kubelet?** Agent that ensures assigned Pods run on a node.
7. **Who schedules Pods?** Kubernetes scheduler, not kubelet.
8. **What is kubeconfig?** Cluster endpoint/context and authentication configuration for clients.
9. **What is a manifest?** Declarative YAML/JSON resource specification.
10. **`kubectl apply` vs `docker run`?** Apply declares Kubernetes resources; run directly creates/starts a Docker container.
11. **Are three worker nodes mandatory?** No. Worker count depends on availability and capacity needs.
12. **Why use a Deployment?** Replica management and controlled rolling updates.
13. **What are GKE/EKS/AKS?** Managed Kubernetes services on Google Cloud, AWS and Azure.
14. **Can databases run in Kubernetes?** Yes, with suitable StatefulSets/operators, persistent storage, backups and operational expertise; managed databases are often simpler.
15. **How do you verify a cluster?** `kubectl cluster-info`, `kubectl get nodes`, `kubectl get pods -A`.

## 11. Practice checklist

- [ ] Explain the code → artifact → image → registry → Pod flow aloud.
- [ ] Distinguish Pod, container, node, control plane and cluster.
- [ ] Create `deployment.yaml` and apply it to a local or authorized lab cluster.
- [ ] Verify two Nginx Pods and access through `kubectl port-forward`.
- [ ] Inspect Pod events/logs and test rollout status.
- [ ] Review a Docker Gordon-generated workflow and explain each CLI action.
- [ ] Configure and inspect a Docker restart policy.
- [ ] Optional: create a **small GKE lab cluster**, connect with kubeconfig and inspect nodes.
- [ ] Delete all temporary resources and check cloud billing.
- [ ] Save actual commands, errors and screenshots in your GitHub practice folder.

## Key corrections to remember

- A Pod is **not** a container, and worker nodes do not require an odd count.
- GKE Standard worker nodes are visible; Google manages the control plane.
- `EXPOSE` documents a port; `-p` publishes it.
- Kubernetes supports stateful databases when storage and operations are designed correctly.
- Managed Kubernetes offerings differ in networking, IAM, pricing and supported features, not only their UI.
- Version numbers, node limits, pricing and Docker AI features change. Check current provider documentation for your environment.

## References

- [Instructor's Kubernetes introduction session](https://github.com/CloudDevOpsHub/MultiCloud-DevOps-AI-Challenge/tree/main/Session-33-Kubernetes-Introduction)
- [Kubernetes concepts](https://kubernetes.io/docs/concepts/)
- [Kubernetes kubectl reference](https://kubernetes.io/docs/reference/kubectl/)
- [Google Kubernetes Engine documentation](https://cloud.google.com/kubernetes-engine/docs)
- [Docker restart policies](https://docs.docker.com/engine/containers/start-containers-automatically/)

*Reorganized from the supplied lecture and instructor notes. Repeated conversation removed, technical inaccuracies clarified, and practical examples added. No cluster was created or commands run on your infrastructure.*
