# Day 06: Kubernetes Architecture, Pods, Services and Troubleshooting

> **Docker Learning Journey → Kubernetes**  
> Based on the supplied lecture transcript and instructor reference notes.  
> **Goal:** Understand what happens after `kubectl` sends a request, deploy an application, expose it, and diagnose common failures.

## Learning outcomes

By the end, you should be able to:
- Explain the **control plane** and **worker-node** components.
- Follow the workflow **source → artifact → image → registry → Pod → Service**.
- Use `kubectl` to create, inspect and troubleshoot Pods.
- Understand `ClusterIP`, `NodePort` and `LoadBalancer` Services.
- Run Nginx and optionally Jenkins on a practice cluster.
- Explain why a Pod fails with `ImagePullBackOff`.

## 1. Recap: From code to Kubernetes

1. A developer commits source code to GitHub or GitLab.
2. Jenkins (or another CI system) runs tests and builds an artifact.
   - Java: commonly JAR/WAR.
   - Python: may be a wheel, source distribution, packaged app, or simply application source. There is no mandatory single artifact extension.
3. A `Dockerfile` packages the application and dependencies into an image.
4. CI tags and pushes the image to a registry such as Docker Hub, Amazon ECR, or Google Artifact Registry.
5. A Kubernetes manifest references the image and declares the desired workload.
6. Kubernetes schedules Pods; the node's runtime pulls the image and starts containers.
7. A Service gives clients a stable way to reach the Pods.

**Remember:** `kubectl apply` does **not** build an image. A Pod is not the same thing as a container: one Pod can hold one or more containers.

## 2. Kubernetes architecture in plain English

### Control plane: the cluster's decision-making components

| Component | Job |
|---|---|
| **kube-apiserver** | Receives Kubernetes API requests; validates, authenticates and authorizes them |
| **etcd** | Stores Kubernetes cluster state as consistent key-value data |
| **kube-scheduler** | Selects an appropriate node for Pods that have not been scheduled |
| **kube-controller-manager** | Runs controllers that reconcile actual state toward desired state |
| **cloud-controller-manager** | Connects cloud resources such as load balancers and nodes when applicable |

### Worker node: where application Pods run

| Component | Job |
|---|---|
| **kubelet** | Makes sure containers for assigned Pods are running and reports status |
| **container runtime** | Runs containers (often containerd or CRI-O) |
| **kube-proxy / networking implementation** | Helps implement Service traffic routing; some CNIs replace kube-proxy functionality |
| **Pods** | Hold the actual application containers |

### What happens when you create a Pod?

1. `kubectl` sends a request to **kube-apiserver** using your kubeconfig context.
2. The API server validates the request and persists the desired object state in **etcd**.
3. The **scheduler** selects a worker node for the unscheduled Pod.
4. The assigned node's **kubelet** asks the container runtime to pull the image and start the container.
5. Kubelet reports status back through the API server; controllers continuously reconcile the desired state.

**Accuracy note:** The scheduler chooses placement, while kubelet and the container runtime start containers. The controller manager does not directly create containers on a node. Kubernetes is not simply a central master issuing every container command.

## 3. Connect to a cluster safely

Use an existing local learning cluster (kind, minikube, Docker Desktop) or an authorized Google Kubernetes Engine (GKE) cluster. A managed cloud cluster can incur compute, storage, network and load-balancer charges.

```bash
kubectl config get-contexts
kubectl config current-context
kubectl cluster-info
kubectl get nodes -o wide
kubectl get pods -A
```

For GKE, use the **Connect** instructions for your actual cluster, or:

```bash
gcloud container clusters get-credentials CLUSTER_NAME \
  --zone ZONE --project PROJECT_ID
```

This updates kubeconfig (often `~/.kube/config`). **Never commit kubeconfig or access tokens to GitHub.**

### GKE details from the lecture

- The instructor demonstrated a **GKE Standard** cluster, Container-Optimized OS (COS), a small node pool and 30 GB node boot disks.
- Node size (CPU/RAM), node count, zones and disk sizes are **workload-dependent**, not universal interview answers.
- Regional clusters may have nodes across multiple zones; a zonal one-node lab is simpler and often cheaper.
- **110 Pods per node is not a universal limit.** The maximum depends on cluster networking and configuration.
- Delete temporary GKE clusters after practice and check for remaining disks, static IPs and load balancers.

## 4. First lab: Run Nginx as a Pod

Use a dedicated namespace to keep this exercise isolated:

```bash
kubectl create namespace docker-learning
kubectl -n docker-learning run nginx-demo --image=nginx:stable --port=80
kubectl -n docker-learning get pods -o wide
kubectl -n docker-learning describe pod nginx-demo
kubectl -n docker-learning logs nginx-demo
```

- `run` creates a **Pod** directly for a quick demo. For real applications, prefer a **Deployment** for replica management and rolling updates.
- `get pods` shows current state.
- `describe pod` shows node assignment, container state, image details and **Events**.
- `logs` reads container stdout/stderr; it is **not** `kubectl get logs`.

### Test access without creating a public load balancer

```bash
kubectl -n docker-learning port-forward pod/nginx-demo 8080:80
```

Open `http://localhost:8080` in a browser. Stop port-forwarding with Ctrl+C.

## 5. Services: ClusterIP, NodePort and LoadBalancer

A Pod IP is ephemeral. A Kubernetes **Service** selects Pods by labels and offers a stable endpoint.

| Service type | Purpose | Reachability |
|---|---|---|
| **ClusterIP** | Default internal Service | Within cluster or via port-forward/proxy |
| **NodePort** | Opens a port on eligible node IPs | Potentially external if networking/firewall allows |
| **LoadBalancer** | Requests an external/internal load balancer from provider | Based on provider, annotations and firewall settings |

**Important:** These are **Service types**, not “three types of kube-proxy.” `kube-proxy` helps implement Service networking but does not itself allocate cloud load balancers.

### Expose the Nginx Pod internally

```bash
kubectl -n docker-learning expose pod nginx-demo \
  --name=nginx-service --port=80 --target-port=80 --type=ClusterIP
kubectl -n docker-learning get svc
kubectl -n docker-learning get endpointslices
kubectl -n docker-learning port-forward service/nginx-service 8081:80
```

Open `http://localhost:8081`. Use Ctrl+C to stop the forwarding.

### Optional: LoadBalancer on a disposable cloud cluster

```bash
kubectl -n docker-learning expose pod nginx-demo \
  --name=nginx-public --port=80 --target-port=80 --type=LoadBalancer
kubectl -n docker-learning get svc -w
```

The `EXTERNAL-IP` may initially show `<pending>` while the cloud provider provisions the load balancer. On a local cluster it may remain pending without a load-balancer implementation. **This may incur charges and expose your app publicly.** Delete the Service after the lab:

```bash
kubectl -n docker-learning delete svc nginx-public
```

## 6. Troubleshooting: ImagePullBackOff

Deliberately create a Pod with a nonexistent image tag:

```bash
kubectl -n docker-learning run broken-nginx --image=nginx:tag-does-not-exist
kubectl -n docker-learning get pods
kubectl -n docker-learning describe pod broken-nginx
```

Look at **Events** near the bottom of the `describe` output. You may see `ErrImagePull` followed by `ImagePullBackOff`.

### Common causes

1. Wrong image name, repository or tag.
2. Private registry without valid `imagePullSecrets` or workload identity.
3. Registry unavailable, network/DNS issue or rate limiting.
4. Unsupported platform or registry policy issues.

### Fix the demo

```bash
kubectl -n docker-learning delete pod broken-nginx
kubectl -n docker-learning run broken-nginx --image=nginx:stable
kubectl -n docker-learning get pods
```

**Interview answer:** Start with `kubectl describe pod POD_NAME` and read Events. Don't assume a private-registry permission issue before checking the actual error.

## 7. Optional lab: Jenkins in Kubernetes

The lecture ran Jenkins as a Pod and exposed it through a LoadBalancer. For a **learning-only** test, use a Deployment with persistent storage if you need to retain Jenkins state; a bare Pod with no volume will lose data when replaced.

For a quick, disposable experiment:

```bash
kubectl -n docker-learning create deployment jenkins-demo \
  --image=jenkins/jenkins:lts
kubectl -n docker-learning get pods
kubectl -n docker-learning port-forward deployment/jenkins-demo 8082:8080
```

Open `http://localhost:8082`. In another terminal, find the Pod and retrieve the initial password:

```bash
kubectl -n docker-learning get pods -l app=jenkins-demo
kubectl -n docker-learning exec POD_NAME -- \
  cat /var/jenkins_home/secrets/initialAdminPassword
```

Replace `POD_NAME` with the actual Pod name. Startup can take time. Do not share the password. This disposable example **does not configure persistence** and is not a production Jenkins installation.

Cleanup:

```bash
kubectl -n docker-learning delete deployment jenkins-demo
```

## 8. Commands you must remember

| Goal | Command |
|---|---|
| Cluster details | `kubectl cluster-info` |
| Current context | `kubectl config current-context` |
| All contexts | `kubectl config get-contexts` |
| List nodes | `kubectl get nodes -o wide` |
| Node details | `kubectl describe node NODE_NAME` |
| List Pods | `kubectl get pods -A` |
| Pod details | `kubectl describe pod POD_NAME` |
| Pod logs | `kubectl logs POD_NAME` |
| Previous crash logs | `kubectl logs POD_NAME --previous` |
| Follow logs | `kubectl logs -f POD_NAME` |
| Enter container | `kubectl exec -it POD_NAME -- sh` |
| Execute without shell | `kubectl exec POD_NAME -- cat /etc/os-release` |
| List Services | `kubectl get svc -A` |
| Watch changes | `kubectl get svc -w` |
| Apply manifest | `kubectl apply -f deployment.yaml` |
| Deployment rollout | `kubectl rollout status deployment/NAME` |
| CPU/memory usage | `kubectl top nodes` / `kubectl top pods` (needs metrics-server) |
| Events | `kubectl get events -A --sort-by=.lastTimestamp` |

**Namespace tip:** Commands without `-n` use the current context's default namespace. For these exercises, add `-n docker-learning`.

## 9. Real-world troubleshooting scenarios

### A. Pod is Pending

```bash
kubectl -n docker-learning describe pod POD_NAME
kubectl get nodes
```

Check resource requests, taints/tolerations, node selectors, quotas and scheduling Events.

### B. Pod is CrashLoopBackOff

```bash
kubectl -n docker-learning logs POD_NAME --previous
kubectl -n docker-learning describe pod POD_NAME
```

Check startup command, application exceptions, probes, missing configuration and OOM indicators.

### C. Service exists but the page is unreachable

```bash
kubectl -n docker-learning get svc
kubectl -n docker-learning get pods --show-labels
kubectl -n docker-learning get endpointslices
```

Check selector labels, Pod readiness, target port, network policies and cloud firewall rules.

### D. Node shows NotReady

```bash
kubectl describe node NODE_NAME
kubectl get events -A --sort-by=.lastTimestamp
```

Check kubelet, node networking, disk/memory pressure and cloud VM health. Use approved node-level diagnostics if needed.

## 10. Quick interview Q&A

1. **What is Kubernetes?** An orchestration platform for deploying, scaling and managing containerized workloads.
2. **What is a control plane?** API server, state store and controllers/scheduler that manage desired cluster state.
3. **What is etcd?** Consistent key-value store holding cluster state.
4. **What does the scheduler do?** Selects a node for an unscheduled Pod.
5. **What does kubelet do?** Ensures assigned Pod containers run on its node.
6. **What is kube-proxy?** One possible implementation of Service traffic routing on nodes.
7. **Pod vs container?** Pod is Kubernetes' deployable unit containing one or more containers.
8. **Why use a Service?** Stable networking for a changing set of Pods.
9. **ClusterIP vs NodePort vs LoadBalancer?** Internal virtual IP, node-published port, provider-managed load balancer.
10. **What is `ImagePullBackOff`?** Kubernetes is backing off repeated failed image pulls.
11. **How do you see Pod Events?** `kubectl describe pod POD_NAME`.
12. **How do you see Pod logs?** `kubectl logs POD_NAME`.
13. **What is kubeconfig?** Client cluster/context/authentication configuration; protect it.
14. **Can worker node count be even?** Yes; odd quorum rules concern etcd/control plane, not worker count.
15. **Does a LoadBalancer always get an external IP?** No; depends on cloud/provider, configuration, quotas and network setup.

## 11. Daily practice checklist

- [ ] Connect to an authorized local or cloud practice cluster.
- [ ] Run `kubectl cluster-info` and `kubectl get nodes`.
- [ ] Create a dedicated namespace.
- [ ] Run Nginx as a Pod and inspect its Events/logs.
- [ ] Port-forward and open Nginx locally.
- [ ] Create a ClusterIP Service and verify its endpoints.
- [ ] Deliberately trigger and diagnose an image-pull failure.
- [ ] Optional: create a LoadBalancer Service on a disposable cloud cluster, then delete it.
- [ ] Optional: run Jenkins temporarily and inspect its initial setup.
- [ ] Record commands, outputs, errors and fixes in GitHub.
- [ ] Delete the namespace and cloud resources when finished.

### Final cleanup

```bash
kubectl delete namespace docker-learning
```

Run only against **your own practice cluster**. On GKE, also delete the disposable cluster after completing the exercise and check billing for leftover infrastructure.

## 12. Corrections from the lecture worth remembering

- The API server is the API entry point; it does not directly run containers.
- The scheduler selects nodes; kubelet and the container runtime start containers.
- Service types are not types of kube-proxy.
- `kubectl logs` is the correct command, not `kubectl get logs`.
- `kubectl exec POD -- COMMAND` runs a command; `-it` is optional and useful for interactive shells.
- `ClusterIP` is internal by default; `NodePort` can be externally reachable; `LoadBalancer` may provision cloud infrastructure and cost money.
- A bare Pod is fine for practice, but a Deployment is better for managed, replicated applications.
- Node CPU/RAM, OS image, Pod limits and Kubernetes version depend on the provider and cluster settings. Do not memorize the instructor's demonstration values as universal defaults.

## References

- [CloudDevOpsHub Kubernetes Introduction](https://github.com/CloudDevOpsHub/MultiCloud-DevOps-AI-Challenge/tree/main/Session-33-Kubernetes-Introduction)
- [Kubernetes Components](https://kubernetes.io/docs/concepts/overview/components/)
- [Kubernetes Services](https://kubernetes.io/docs/concepts/services-networking/service/)
- [kubectl Quick Reference](https://kubernetes.io/docs/reference/kubectl/quick-reference/)
- [GKE Documentation](https://cloud.google.com/kubernetes-engine/docs)

*Reorganized from the supplied lecture transcript and instructor notes. Repetitions removed, commands normalized, technical inaccuracies corrected, and hands-on practice added. No cloud resources were created or changed.*
