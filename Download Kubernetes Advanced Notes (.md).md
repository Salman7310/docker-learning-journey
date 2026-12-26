# Kubernetes Advanced Notes: GKE, HPA, Operations & Monitoring

> **Learning notes from CloudDevOpsHub Batch 45 instructor material, Parts 1–3 (23–26 Nov 2026).** Organized for revision, hands-on practice, and accurate technical explanations. Examples are labs, not claims of completed work.

## Learning roadmap

1. **Foundation:** architecture, GKE, namespaces, Pods, Deployments, Services, storage and Jenkins.
2. **Production operations:** resource sizing, HPA, Metrics Server, node maintenance, probes, PDB, scheduling and troubleshooting.
3. **End-to-end workshop:** Secrets, ConfigMaps, NGINX, ClusterIP, Ingress, rollout/rollback, monitoring and cleanup.

---

# Part 1: Kubernetes Foundations and GKE

## 1. Architecture in plain English

Kubernetes orchestrates containers across a **cluster**. The **control plane** decides what should happen; **worker nodes** run application Pods.

| Component | What it does |
|---|---|
| `kubectl` | CLI that sends API requests using kubeconfig |
| API server | Authenticates, authorizes and processes Kubernetes API requests |
| etcd | Stores cluster configuration and state |
| Scheduler | Assigns unscheduled Pods to suitable nodes |
| Controller manager | Reconciles actual state toward desired state |
| kubelet | Worker-node agent; coordinates container runtime, probes and status |
| kube-proxy | Implements Service traffic routing where used |
| containerd | Common Kubernetes container runtime, including on GKE |

**Creation flow:** `kubectl apply` → API server → desired state persisted → controllers create ReplicaSet/Pods → scheduler selects node → kubelet/containerd start containers.

## 2. GKE Standard cluster practice

1. Google Cloud Console → Kubernetes Engine → Clusters → Create → **Standard**.
2. Choose cluster location and node pool. For a **regional** pool across 3 zones, **1 node per zone = 3 nodes**; **3 per zone = 9 nodes**. A zonal cluster differs.
3. Choose a suitable machine type, for example `e2-standard-2` (**2 vCPU, 8 GiB RAM**), and a disk size such as 30 GB per node. This is billable, not a guaranteed free tier.
4. Use the cluster's **Connect** command in Cloud Shell. Local laptop setup needs Google Cloud CLI, login, and GKE authentication plugin.

```bash
# Local setup after installing Google Cloud CLI and kubectl
gcloud init
gcloud components install gke-gcloud-auth-plugin
gcloud container clusters get-credentials CLUSTER_NAME --region REGION --project PROJECT_ID
kubectl config current-context
kubectl cluster-info
kubectl get nodes -o wide
```

For zonal clusters, use `--zone ZONE` instead of `--region REGION`. Cloud Shell often has necessary tools preinstalled. **Always verify billing and quotas**; instructor claims of fixed promotional credits or guaranteed creation times should not be assumed.

## 3. Namespaces: logical organization, not full isolation

Namespaces separate names and enable scoped RBAC, quotas and policies. They **do not automatically block network traffic** between namespaces. Use NetworkPolicies and other controls for isolation; separate production clusters when risk/compliance warrants it.

```bash
kubectl create namespace dev
kubectl create namespace monitoring
kubectl get namespaces
kubectl config set-context --current --namespace=dev
kubectl config view --minify
kubectl get pods -n monitoring
```

Example: `dev`, `qa`, `ci-cd`, `monitoring`. Namespaces save organizational overhead, but they do not guarantee cost isolation.

## 4. Pod, ReplicaSet, Deployment and StatefulSet

| Resource | Main purpose | What happens when a Pod is deleted? |
|---|---|---|
| Bare Pod (`kubectl run`) | One unmanaged workload | Not automatically recreated |
| ReplicaSet | Maintains desired number of matching Pods | Recreates missing Pod |
| Deployment | Manages ReplicaSets, rollouts and rollback | Recreates missing Pod through ReplicaSet |
| StatefulSet | Stable identity and ordered lifecycle for stateful Pods | Recreates Pod preserving stable identity; PVC retention depends on policy |

**Important correction:** ReplicaSets are **not obsolete** and **do self-heal**. Deployments are normally preferred for stateless applications because they manage ReplicaSets and versioned rollouts. Different iOS/Android/web app variants typically use **separate Deployments**, not StatefulSets.

```bash
kubectl create deployment web --image=nginx:stable --replicas=3
kubectl get deployments,replicasets,pods
kubectl scale deployment web --replicas=5
kubectl rollout status deployment/web
kubectl get deployment web -o yaml
kubectl edit deployment web
kubectl delete deployment web
```

**Desired-state trap:** `kubectl scale` changes the live Deployment; applying a Git manifest that still specifies `replicas: 3` may reset it. Keep the manifest/GitOps source of truth updated. HPA may also control replicas.

## 5. Services and stable DNS

Pod IPs change when Pods are recreated. Use a Service name instead of hardcoded Pod IPs.

| Service type | Reachability | Typical use |
|---|---|---|
| `ClusterIP` | Internal cluster address | Backend APIs and databases |
| `NodePort` | A port on **each eligible node** | Lab/on-prem access, subject to networking/firewall |
| `LoadBalancer` | Cloud load balancer, possibly public or internal | Expose application; usually billable |

A Service named `web` in namespace `dev` can be resolved as `web.dev.svc.cluster.local` within cluster DNS. A Service is stable **as a logical endpoint**, not guaranteed immune to deletion or misconfiguration.

```bash
kubectl expose deployment web --name=web --port=80 --target-port=80 --type=ClusterIP
kubectl get svc web
kubectl get endpointslices -l kubernetes.io/service-name=web
kubectl port-forward svc/web 8080:80
# Open http://localhost:8080 in the environment running port-forward
```

**Ingress/Gateway:** HTTP(S) host/path routing to several internal Services behind fewer external load balancers. Requires a supported controller or Gateway implementation. Ingress API is stable but frozen; Gateway API is a newer option.

## 6. Persistent storage

- **PV:** Kubernetes representation of persistent storage.
- **PVC:** A request for storage capacity/access mode.
- **StorageClass:** Rules for dynamic provisioning.
- **Mount:** Make a volume available at a filesystem path in a container.
- **Headless Service:** `clusterIP: None`; useful for stable per-Pod DNS in StatefulSets.

**Netflix analogy caution:** A movie file is *not* literally a PV, and a viewer's watch session is *not* a PVC. A PVC is a storage claim created by a workload/operator, not normally one claim per video viewer.

```bash
kubectl get storageclass
kubectl get pv,pvc -A
kubectl describe pvc PVC_NAME -n dev
```

## 7. Jenkins demonstration and production distinction

Classroom demo:

```bash
kubectl run jenkins --image=jenkins/jenkins:lts --port=8080
kubectl get pod jenkins
kubectl expose pod jenkins --name=jenkins --port=8080 --target-port=8080 --type=LoadBalancer
kubectl get svc jenkins -w
kubectl exec jenkins -- cat /var/jenkins_home/secrets/initialAdminPassword
```

This creates a **bare Pod** with no controller or persistent Jenkins home. For durable use, prefer a supported Jenkins Helm chart or managed Deployment/StatefulSet **with a PVC**, backups, authentication, and TLS. A public Jenkins endpoint is risky; prefer private access or controlled ingress. Delete lab Service and Pod afterward.

---

# Part 2: Autoscaling and Cluster Operations

## 8. HPA vs VPA vs Cluster Autoscaler vs KEDA

| Tool | Changes | Best fit |
|---|---|---|
| HPA | Number of Pod replicas | CPU/memory/custom-metric scaling |
| VPA | Resource requests (and sometimes limits) per Pod | Right-sizing; update mode may recreate Pods, in-place resize depends on support |
| Cluster Autoscaler | Number of worker nodes | Unschedulable Pods due to insufficient node capacity |
| KEDA | Event-driven workload replicas, often via HPA | Queue length, Kafka lag, Pub/Sub, scheduled scaling |

**No autoscaler guarantees zero downtime.** Readiness probes, capacity, application behavior and graceful termination matter.

## 9. Resource requests and limits

```yaml
resources:
  requests:
    cpu: "100m"
    memory: "128Mi"
  limits:
    cpu: "500m"
    memory: "512Mi"
```

- `1000m = 1 CPU`; `100m = 0.1 CPU`.
- `1Gi = 1024Mi`; `Mi` is mebibytes, not decimal MB.
- **Request:** scheduler reserves capacity based on it; CPU utilization HPA needs a CPU request for percentage-based scaling.
- **CPU limit:** typically throttles CPU; **memory limit:** exceeding it can result in OOMKilled (often exit code 137).
- HPA based on CPU **does not require CPU limits**, but it does need usable CPU requests and metrics.

Example: CPU request = `200m`, HPA target = 50%, target usage = `100m` average per Pod. Simplified HPA rule:

`desiredReplicas = ceil(currentReplicas × currentMetric / targetMetric)`

Real HPA calculations also account for tolerance, readiness and missing metrics.

## 10. Hands-on HPA lab

**File: `nginx-deployment.yaml`**

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx-deployment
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
          image: nginx:stable
          ports:
            - containerPort: 80
          resources:
            requests:
              cpu: 100m
              memory: 128Mi
            limits:
              cpu: 300m
              memory: 256Mi
```

**File: `hpa.yaml`**

```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: nginx-hpa
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: nginx-deployment
  minReplicas: 2
  maxReplicas: 10
  metrics:
    - type: Resource
      resource:
        name: cpu
        target:
          type: Utilization
          averageUtilization: 50
  behavior:
    scaleDown:
      stabilizationWindowSeconds: 300
```

```bash
kubectl apply -f nginx-deployment.yaml
kubectl expose deployment nginx-deployment --name=nginx-service --port=80 --target-port=80
kubectl apply -f hpa.yaml
kubectl top nodes
kubectl top pods
kubectl get hpa -w
```

**Controlled load, lab only:**

```bash
kubectl run load-generator --image=busybox:1.36 --restart=Never -- /bin/sh -c 'while true; do wget -q -O- http://nginx-service >/dev/null; sleep 0.1; done'
# In another terminal:
kubectl get hpa
kubectl get pods -l app=nginx
# Stop load promptly:
kubectl delete pod load-generator
```

**Expected observation:** HPA may increase replicas **if the generated load raises CPU utilization sufficiently**. NGINX is lightweight, so this loop may not trigger scaling; do not treat the instructor's 2→5→8 numbers or timing as guaranteed results. Scale-down commonly uses a default **300-second stabilization window**; observe instead of assuming exact timing.

**Metrics troubleshooting:**

```bash
kubectl top pods
kubectl describe hpa nginx-hpa
kubectl get apiservices | grep metrics
kubectl get pods -n kube-system | grep metrics
```

If `TARGETS` shows `<unknown>`, check metrics availability, CPU requests, and HPA conditions. On managed clusters, verify which metrics pipeline is enabled before installing anything.

## 11. Safe node maintenance

1. **Check health/capacity and PodDisruptionBudgets.** Ensure workloads have somewhere to reschedule.
2. `kubectl cordon NODE`: stop new ordinary scheduling, leave current Pods running.
3. `kubectl drain NODE --ignore-daemonsets`: request graceful eviction, respecting PDBs.
4. Patch/reboot/upgrade node and verify `Ready`.
5. `kubectl uncordon NODE`: resume scheduling.

```bash
kubectl get nodes
kubectl get pdb -A
kubectl cordon NODE_NAME
kubectl drain NODE_NAME --ignore-daemonsets
kubectl describe node NODE_NAME
kubectl uncordon NODE_NAME
```

`--delete-emptydir-data` explicitly permits loss of `emptyDir` contents; use only after confirming this is acceptable. Avoid `--force` unless you understand unmanaged Pods and have an approved recovery plan. Uncordoning **does not automatically move existing Pods back**.

## 12. Resilience and scheduling

- **PodDisruptionBudget (PDB):** controls voluntary evictions, not unexpected node failure.
- **Readiness probe:** keeps unready Pods out of Service endpoints.
- **Liveness probe:** restarts a failing container.
- **Startup probe:** protects slow-starting apps from premature liveness failures.
- **Taint:** repels Pods from nodes; **toleration:** permits a Pod onto matching tainted nodes; **nodeSelector/affinity:** constrains/prefer placement.
- **Pod anti-affinity/topology spread:** distributes replicas across failure domains.

**PDB example:**

```yaml
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata:
  name: web-pdb
spec:
  minAvailable: 1
  selector:
    matchLabels:
      app: nginx
```

PDB alone does not ensure high availability; use multiple Ready replicas on different nodes.

## 13. Troubleshooting checklist

```bash
kubectl get pods -A -o wide
kubectl describe pod POD_NAME -n NAMESPACE
kubectl logs POD_NAME -n NAMESPACE --previous
kubectl get events -n NAMESPACE --sort-by=.lastTimestamp
kubectl describe node NODE_NAME
kubectl top nodes
kubectl get pvc -A
```

| Symptom | Investigate | Typical fix |
|---|---|---|
| `Pending` | Events: insufficient CPU/memory, taints, affinity, PVC | Adjust requests/capacity, tolerations or storage |
| `ImagePullBackOff` | Image/tag, registry credentials, network, rate limit | Fix image, pull Secret or access |
| `CrashLoopBackOff` | `logs --previous`, startup command, dependencies, probes | Fix app/config/probes |
| `OOMKilled` | `describe pod`, memory metrics, heap usage | Profile leaks and right-size memory |
| `ContainerCreating` | Volume mount/attach events, CNI, image pull | Fix underlying mount/network issue |
| `NotReady` node | Node conditions, kubelet/network/disk | Restore node or replace safely |
| `DiskPressure` | Node filesystem/image/log usage | Cleanup with supported runtime tooling; expand disk |
| HPA `<unknown>` | Metrics API, requests, HPA conditions | Restore metrics, define requests |

**Exit codes:** 137 often indicates SIGKILL, but confirm `Reason: OOMKilled` rather than assuming; 127 commonly means command not found. `CrashLoopBackOff` is a restart-backoff state, not a unique root cause.

---

# Part 3: End-to-End Kubernetes Workshop

## 14. Namespace and safe configuration

```bash
kubectl create namespace k8s-workshop
kubectl config set-context --current --namespace=k8s-workshop
kubectl config view --minify
```

**ConfigMap** = non-sensitive configuration. **Secret** = sensitive data object, but base64 is encoding, **not encryption**. Never commit real credentials, tokens, or unencrypted Secret manifests. Use RBAC, encryption at rest and external secret stores (GCP Secret Manager, HashiCorp Vault, AWS Secrets Manager) as appropriate.

```bash
kubectl create configmap web-content --from-file=index.html
kubectl get configmaps
kubectl describe configmap web-content
# Example only; do not put real passwords into shell history:
kubectl create secret generic db-secret --from-literal=username=demo --from-literal=password=demo-only
kubectl describe secret db-secret
```

To mount a custom `index.html` in NGINX, add this **inside the Deployment's Pod template**:

```yaml
spec:
  containers:
    - name: nginx
      image: nginx:stable
      volumeMounts:
        - name: web-content
          mountPath: /usr/share/nginx/html/index.html
          subPath: index.html
  volumes:
    - name: web-content
      configMap:
        name: web-content
```

This snippet replaces/extends the `containers` and `volumes` portion of a full Deployment manifest. `subPath` mounts **do not receive live ConfigMap updates**, so a rollout restart is appropriate after changes.

## 15. Deploy, inspect, scale, update and rollback

```bash
kubectl apply -f deployment.yaml
kubectl apply -f service.yaml
kubectl get deploy,pods,svc
kubectl scale deployment nginx-deployment --replicas=5
kubectl rollout status deployment/nginx-deployment
kubectl rollout history deployment/nginx-deployment
kubectl rollout restart deployment/nginx-deployment
kubectl rollout undo deployment/nginx-deployment
kubectl port-forward svc/nginx-service 8080:80
```

**Important:** `kubectl rollout restart` alone does not necessarily reset `replicas` to the count in a local YAML file. **Reapplying that YAML** (or GitOps reconciliation) does if it specifies a different count.

## 16. Release strategies

| Strategy | Behavior | Trade-off |
|---|---|---|
| RollingUpdate | Gradually replace Pods within a Deployment | Efficient, needs correct probes/capacity |
| Blue-green | Maintain old and new environments; switch routing | Fast rollback, higher temporary cost |
| Canary | Route a small share of traffic to new version | Gradual validation; needs traffic controls |

For resilient rolling updates, consider `maxUnavailable: 0`, suitable `maxSurge`, readiness/startup probes, graceful shutdown and sufficient node capacity. **No configuration alone guarantees zero dropped sessions**.

## 17. Monitoring with Prometheus and Grafana

- **Prometheus:** scrapes and stores time-series metrics; PromQL for querying.
- **Grafana:** dashboards and alerting based on data sources.
- **kube-state-metrics:** Kubernetes object state; **node-exporter:** host metrics.
- **Helm:** Kubernetes package manager. Common stack: `prometheus-community/kube-prometheus-stack`.

```bash
kubectl create namespace monitoring
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo update
helm install monitoring prometheus-community/kube-prometheus-stack -n monitoring
kubectl get pods -n monitoring
```

This is a learning example; check chart values, resource needs, persistent storage, RBAC, ingress/TLS, versions and costs before deployment. **Metrics monitoring is not a complete substitute for application log management**. Alerts require configured notification integrations.

## 18. Practical study checklist

- [ ] Explain control plane vs worker node in your own words.
- [ ] Create a small GKE Standard cluster; confirm exact node count and billable resources.
- [ ] Connect from Cloud Shell and, separately, from local `gcloud`.
- [ ] Create a namespace and verify active context.
- [ ] Deploy NGINX as a Deployment with CPU/memory requests and limits.
- [ ] Delete one managed Pod; observe ReplicaSet replacement.
- [ ] Expose via ClusterIP and test with port-forward.
- [ ] Create ConfigMap and mount custom `index.html`.
- [ ] Create a **dummy** Secret; explain base64 and RBAC risks.
- [ ] Create HPA; inspect metrics and generate controlled test traffic.
- [ ] Observe scale-down stabilization and explain HPA vs node autoscaling.
- [ ] Inspect Pending, ImagePullBackOff and CrashLoopBackOff diagnostics in a disposable lab.
- [ ] Practice cordon/drain/uncordon **only** on a safe multi-node lab.
- [ ] Configure a PDB and test voluntary disruption behavior.
- [ ] Practice rollout history, update and undo.
- [ ] Explore Helm monitoring installation and uninstall.
- [ ] Remove all lab workloads, external load balancers, disks and cluster; inspect billing.

## 19. Short interview answers to rehearse

1. **Why Deployment instead of bare Pod?** Controller-managed replica recovery, rollouts and rollback.
2. **Does ReplicaSet self-heal?** Yes; it maintains desired replica count. Deployment manages ReplicaSets.
3. **Why Service DNS?** Pod IPs are ephemeral; Service discovery provides a stable endpoint.
4. **Is a Namespace secure isolation?** No, not by itself; add RBAC, NetworkPolicy and resource controls.
5. **StatefulSet vs Deployment?** Stable per-Pod identity/storage vs interchangeable Pods.
6. **PV vs PVC?** Storage resource vs request for storage.
7. **What does HPA scale?** Workload replica count based on metrics.
8. **Why CPU requests for CPU-based HPA?** They provide the utilization denominator.
9. **What if Pods scale but stay Pending?** Node capacity/scheduling constraints; consider Cluster Autoscaler.
10. **What is HPA stabilization?** Prevents rapid oscillation during fluctuating load.
11. **Cordon vs drain?** Cordon blocks new scheduling; drain requests evictions and cordons.
12. **What is PDB?** Budget for voluntary disruption, not protection from all failures.
13. **Readiness vs liveness?** Route traffic vs restart unhealthy container.
14. **Why startup probe?** Avoid restarting a slow-starting app prematurely.
15. **CPU vs memory limit?** CPU throttling vs possible OOM termination.
16. **What is ImagePullBackOff?** Image fetch failure with retry backoff.
17. **Why `logs --previous`?** Inspect the previous crashed container instance.
18. **How to prevent exposed PAT damage?** Revoke/rotate immediately; investigate abuse and move credentials to secure storage.
19. **Why Ingress/Gateway?** Route many HTTP services via shared entry points.
20. **Prometheus vs Grafana?** Metrics collection/query vs visualization/alerting.

## 20. Five scenarios to practice aloud

**A. HPA shows `<unknown>/50%`:** `kubectl describe hpa`, check metrics API and CPU requests; do not assume one cause.

**B. Pods Pending after scale-out:** `kubectl describe pod`, check `Insufficient cpu`, taints, node selectors and PVC; increase appropriate capacity.

**C. Production Pods restart with exit 137:** verify `OOMKilled`, compare working set with memory limit, profile leaks and tune resources.

**D. Node drain would disrupt a singleton:** check PDB and workload capability; add a healthy replica on another node before voluntary maintenance if application supports it.

**E. New version causes HTTP 503:** check readiness/startup probes, EndpointSlices, backend logs, rollout status and termination grace period; roll back if needed.

## 21. Safety, accuracy and cost reminders

- GKE machine types, quotas, pricing, version availability and free credits vary. **Never assume a specific credit balance**.
- `kubectl apply -f` can **create or update** resources. It is not necessary to run `create -f` first.
- The Kubernetes Ingress API is stable/frozen, not simply removed. Select a supported implementation.
- `NodePort` is reachable through nodes according to network/firewall configuration, not just from the same node.
- Production and nonproduction cluster separation is a strong recommendation, not a universal Kubernetes requirement.
- HPA may not scale from a lightweight NGINX load test; verify actual metrics.
- PDBs only govern voluntary disruptions and cannot guarantee uptime alone.
- Kubernetes Secrets are not automatically safe merely because they use base64.
- Avoid destructive runtime pruning, forced drains and public Jenkins exposure on shared or production clusters.

## 22. Cleanup commands (lab only)

```bash
kubectl delete hpa nginx-hpa --ignore-not-found
kubectl delete deployment nginx-deployment --ignore-not-found
kubectl delete service nginx-service --ignore-not-found
kubectl delete pod load-generator --ignore-not-found
kubectl delete namespace k8s-workshop --ignore-not-found
# Verify cluster name/location/project before deleting:
gcloud container clusters list --project PROJECT_ID
gcloud container clusters delete CLUSTER_NAME --region REGION --project PROJECT_ID
```

Check for retained disks, reserved IPs, load balancers and monitoring resources in the cloud console after cluster deletion.

---

## Source material

- CloudDevOpsHub, **Session 35, Day 3.1**, 23 Nov 2026: GKE, Deployments, storage and Jenkins.
- CloudDevOpsHub, **Day 5 / Day 10**, 25 Nov 2026: HPA, operations, node maintenance, production scenarios.
- CloudDevOpsHub, **Day 6 / Day 11**, 26 Nov 2026: `k8s-demo`, ConfigMaps, Secrets, Ingress, rollouts and monitoring.

These notes reorganize the instructor-provided text and explicitly correct simplified or inaccurate claims. Practical examples should be checked against the Kubernetes and cloud versions used in your own lab.
