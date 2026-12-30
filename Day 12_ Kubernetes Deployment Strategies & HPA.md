# Day 12: Kubernetes Deployment Strategies and Horizontal Pod Autoscaling (HPA)

> **DevOps learning journey | GitHub-ready notes**  
> Prepared from the supplied course transcript. Commands are practice examples, not evidence of production work. The transcript includes interruptions and some inaccurate explanations; corrections are clearly noted below.

## Learning objectives

By the end, you should be able to:

1. Compare RollingUpdate, Recreate, Blue-Green, Canary and A/B testing.
2. Explain `maxSurge`, `maxUnavailable`, rollout status, revision history and rollback.
3. Deploy an NGINX workload with resource requests/limits on GKE.
4. Configure CPU-based HPA with Metrics Server.
5. Generate controlled load and observe scale-out/scale-in.
6. Explain HPA vs node autoscaling and troubleshoot missing metrics or Pending Pods.
7. Answer real-world interview questions without overstating practical experience.

---

# Part 1: Deployment and release strategies

## 1. Why deployment strategies matter

A release changes a running application from version **v1** to **v2**. A deployment strategy controls **how new instances become available, how traffic moves, and how failures are reversed**.

Choose based on availability requirements, risk, cost, capacity, application compatibility, monitoring and rollback complexity. Kubernetes Deployment supports **RollingUpdate** and **Recreate** directly. Blue-Green and Canary generally require multiple Deployments plus traffic-management tooling or operational orchestration; A/B testing is a product experiment rather than a native Kubernetes Deployment strategy.

| Strategy | How it works | Main benefit | Trade-off |
|---|---|---|---|
| **RollingUpdate** | Gradually replaces old Pods with new ones | Default, capacity-efficient | Mixed versions temporarily coexist; requires compatibility |
| **Recreate** | Terminates old Pods before creating new ones | Simple, avoids mixed versions | Usually causes downtime |
| **Blue-Green** | Runs two environments; switches traffic after validation | Fast traffic rollback | Extra capacity and state coordination |
| **Canary** | Sends a small, controlled portion of traffic to v2 | Limits exposure to new release | Requires traffic splitting and monitoring |
| **A/B testing** | Assigns user cohorts to variants and measures outcomes | Product/UX experimentation | Requires stable cohort assignment and analytics |

**Important:** RollingUpdate is the default strategy for Kubernetes Deployments. Neither it nor any other strategy guarantees zero downtime by itself. Readiness probes, capacity, graceful shutdown, application compatibility and dependency health are essential.

## 2. RollingUpdate

Imagine 4 replicas of `web:v1`. A RollingUpdate introduces `web:v2` gradually while keeping enough available Pods.

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web
spec:
  replicas: 4
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1
      maxUnavailable: 0
  selector:
    matchLabels:
      app: web
  template:
    metadata:
      labels:
        app: web
    spec:
      containers:
        - name: web
          image: nginx:1.27
          ports:
            - containerPort: 80
          readinessProbe:
            httpGet:
              path: /
              port: 80
            periodSeconds: 5
          resources:
            requests:
              cpu: 100m
              memory: 128Mi
            limits:
              cpu: 500m
              memory: 256Mi
```

- `maxSurge: 1`: Kubernetes may create **one additional Pod** above the desired count during the rollout.
- `maxUnavailable: 0`: Kubernetes aims to keep all 4 desired replicas available during the update. This requires spare capacity and working readiness checks.
- The default values when unspecified are generally **25% maxSurge** and **25% maxUnavailable**, with rounding rules.

```bash
kubectl apply -f web-deployment.yaml
kubectl rollout status deployment/web
kubectl get pods -l app=web -w

# Example update; use a tested image tag available in your registry
kubectl set image deployment/web web=nginx:1.28
kubectl rollout status deployment/web
kubectl rollout history deployment/web

# Roll back to the previous revision after checking history/approval
kubectl rollout undo deployment/web
kubectl rollout status deployment/web
```

**Interview explanation:** “A Deployment creates a new ReplicaSet and gradually scales it up while scaling the old ReplicaSet down, subject to rollout strategy and readiness.”

## 3. Recreate

```yaml
strategy:
  type: Recreate
```

The old Pods are removed before the new ones start. This can be appropriate for applications that cannot safely run two versions simultaneously, but it normally creates a service interruption. A maintenance window and user communication may be necessary.

## 4. Blue-Green

- **Blue** = currently serving release.
- **Green** = new release deployed separately.
- Validate Green using test routes or internal access.
- Switch the production Service/Gateway routing to Green when approved.
- Keep Blue available briefly for a fast rollback, then retire it when safe.

**Conceptual example:** Two Deployments, `web-blue` and `web-green`, each with distinct labels. A Service selector or Gateway route determines which one receives production traffic. Do not switch selectors blindly in a shared cluster.

**Cost:** Both environments consume capacity during overlap. They do **not** need to run permanently, but exact cost savings are workload-dependent. A traffic switch cannot reverse incompatible database migrations.

## 5. Canary

Canary gradually exposes a new version to a subset of traffic, for example 5% → 20% → 50% → 100%, based on health checks and approval.

Typical approach:

1. Keep stable Deployment `v1`.
2. Deploy `v2` as a separate canary workload.
3. Configure weighted routing with a supported Gateway API, service mesh or rollout controller (for example Argo Rollouts).
4. Monitor **latency, errors, traffic and saturation**.
5. Promote or abort based on measured outcomes.

**Correction:** Two Deployments behind a normal Kubernetes Service do not provide an exact guaranteed 10% traffic split merely because their replica counts are in a 9:1 ratio. For precise weighting, use traffic-routing support. Country/region-based release targeting may also require application or edge routing rules.

### Canary vs A/B testing

- **Canary:** release safety, “Is v2 healthy under limited real traffic?”
- **A/B:** experimentation, “Which feature variant produces a better outcome?”

They can use similar routing technology but answer different questions.

## 6. Rollout verification and rollback

```bash
kubectl get deployments,replicasets,pods
kubectl describe deployment web
kubectl rollout status deployment/web
kubectl rollout history deployment/web
kubectl rollout undo deployment/web
# Optional, when a specific known-good revision is confirmed:
# kubectl rollout undo deployment/web --to-revision=REVISION
```

After rollback, verify Pod readiness, Service endpoints, logs, error rates and user-facing behavior. The immediately previous revision is **not automatically guaranteed to be stable**. If GitOps/CI/CD manages the cluster, update the source of truth so it does not reapply the broken release.

---

# Part 2: Horizontal Pod Autoscaling

## 7. What is HPA?

**Horizontal Pod Autoscaler (HPA)** automatically changes the replica count of a scalable workload (usually a Deployment) based on observed metrics. It **adds or removes Pods**, not CPU cores on an existing Pod and not worker nodes.

| Mechanism | What changes |
|---|---|
| HPA | Pod replica count |
| VPA | Pod CPU/memory resource recommendations or settings, depending on mode/support |
| Cluster Autoscaler | Worker-node count when Pods cannot be scheduled |
| KEDA | Event-driven workload scaling, often via HPA |

**Example:** A web Deployment has 2 replicas, min 2, max 10, and a CPU utilization target of 70%. If sustained average CPU usage exceeds the target relative to **requested CPU**, HPA may increase replicas, subject to metrics availability, tolerance and scheduling capacity.

## 8. HPA prerequisites

1. A controller-managed workload such as a Deployment.
2. A valid metrics pipeline. For CPU/memory resource metrics, the Kubernetes Metrics API must work (often provided by Metrics Server or a managed equivalent).
3. **CPU requests** on relevant containers for percentage-based CPU HPA. CPU **limits are not required** for the utilization calculation.
4. Sufficient node capacity or Cluster Autoscaler.
5. Readiness probes and realistic workload behavior.

### CPU and memory units

```yaml
resources:
  requests:
    cpu: "100m"       # 0.1 CPU core
    memory: "128Mi"
  limits:
    cpu: "500m"       # 0.5 CPU core
    memory: "256Mi"
```

- `1000m` = 1 CPU core.
- `1Gi` = 1024Mi.
- **Request** is used for scheduling and HPA utilization denominator.
- **CPU limit** can throttle; **memory limit** can lead to OOMKilled when exceeded.

**Calculation example:** A Pod requests `200m` CPU. A target of **70%** corresponds to **140m** average usage per Pod. HPA's simplified formula is:

`desiredReplicas = ceil(currentReplicas × currentUtilization / targetUtilization)`

Actual HPA behavior includes tolerance, missing metrics, startup/readiness adjustments, stabilization windows and rate limits. Scaling is not guaranteed at the exact instant a target is crossed.

## 9. Hands-on GKE lab: NGINX + HPA

**Safety:** This is a disposable lab. GKE nodes, disks and external load balancers are billable. Verify the cluster and namespace before running commands.

### Step 1: Connect and inspect

```bash
# Use the actual Connect command from GKE Console
kubectl config current-context
kubectl get nodes -o wide
kubectl create namespace hpa-lab
kubectl config set-context --current --namespace=hpa-lab
```

For a regional GKE node pool, `1 node per zone × 3 zones = 3 nodes`; a zonal cluster may have a different count. The instructor used 30 GB per node as an example.

### Step 2: Create the Deployment

Save as `nginx-deployment.yaml`:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx-deployment
spec:
  replicas: 2
  selector:
    matchLabels:
      app: nginx-hpa
  template:
    metadata:
      labels:
        app: nginx-hpa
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
              cpu: 500m
              memory: 256Mi
          readinessProbe:
            httpGet:
              path: /
              port: 80
            periodSeconds: 5
```

```bash
kubectl apply -f nginx-deployment.yaml
kubectl rollout status deployment/nginx-deployment
kubectl get deploy,pods
```

### Step 3: Expose internally

For this HPA test, an external LoadBalancer is **not required**. A ClusterIP Service allows the load generator to access NGINX from inside the cluster.

```bash
kubectl expose deployment nginx-deployment \
  --name=nginx-service --port=80 --target-port=80 --type=ClusterIP
kubectl get svc nginx-service
```

To view the web page locally, optionally use:

```bash
kubectl port-forward svc/nginx-service 8080:80
# Open http://localhost:8080
```

### Step 4: Check Metrics API

```bash
kubectl top nodes
kubectl top pods
kubectl get apiservices | grep metrics
```

If `kubectl top` works, resource metrics are available. **Do not install a second Metrics Server blindly on GKE**. If missing, inspect the managed-cluster configuration and documentation first. For a self-managed cluster, the official Metrics Server manifest may be needed, subject to version compatibility and security review.

### Step 5: Create HPA

**Recommended declarative approach:** save as `nginx-hpa.yaml`:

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
          averageUtilization: 70
  behavior:
    scaleDown:
      stabilizationWindowSeconds: 300
```

```bash
kubectl apply -f nginx-hpa.yaml
kubectl get hpa
kubectl describe hpa nginx-hpa
```

**Equivalent imperative lab command (choose one approach, not both):**

```bash
kubectl autoscale deployment nginx-deployment \
  --cpu-percent=70 --min=2 --max=10
```

The instructor used an unusually low **2%** CPU target to demonstrate scaling. This is a **teaching-only setting** and can cause excessive scaling. Do not copy it into production.

### Step 6: Generate controlled traffic

```bash
kubectl run load-generator --image=busybox:1.36 --restart=Never \
  -- /bin/sh -c 'while true; do wget -q -O- http://nginx-service >/dev/null; sleep 0.1; done'
```

In another terminal:

```bash
kubectl get hpa -w
kubectl get pods -l app=nginx-hpa
kubectl top pods
```

**Important:** NGINX is lightweight, so a simple BusyBox loop **may not create enough CPU demand to trigger HPA**. Do not claim a particular replica count or timing without observing it. Use a purpose-built CPU-intensive test app or approved load tool if the objective is to reliably demonstrate scaling.

### Step 7: Stop load and observe scale-down

```bash
kubectl delete pod load-generator --ignore-not-found
kubectl get hpa -w
```

HPA may take several minutes to reduce replicas. A typical default scale-down stabilization window is **300 seconds**, but configuration and metrics affect behavior.

## 10. Common HPA troubleshooting

| Symptom | Check | Likely resolution |
|---|---|---|
| `TARGETS <unknown>` | `kubectl describe hpa`, `kubectl top`, CPU requests | Fix metrics API, resource requests or HPA configuration |
| HPA exists but replicas stay at 2 | Actual CPU usage and target, HPA conditions | Load may be too low; use a realistic test workload |
| New replicas are `Pending` | `kubectl describe pod`, node allocatable resources | Increase node capacity, fix scheduling constraints |
| Scale-out causes HTTP 503 | Readiness probes, Service endpoints, app startup | Add/tune readiness and startup probes |
| CPU high but HPA not reacting | Metric availability, utilization formula, HPA events | Diagnose metric source and requests |
| Scale-down slow | Stabilization window and HPA behavior | Expected in many cases; tune carefully |
| Manual `kubectl scale` reverts | HPA and GitOps reconciliation | Update desired state in the appropriate controller/Git source |

```bash
kubectl describe hpa nginx-hpa
kubectl get events --sort-by=.lastTimestamp
kubectl describe deployment nginx-deployment
kubectl get pods -o wide
kubectl describe pod POD_NAME
kubectl logs POD_NAME --previous
kubectl top nodes
```

**HPA does not create new nodes.** If replicas increase but Pods cannot schedule, Cluster Autoscaler/node-pool capacity is the next layer to investigate.

---

# Part 3: Production and interview preparation

## 11. Choosing a release strategy

- **Low-risk stateless API update:** RollingUpdate with readiness probes and a tested rollback plan.
- **High-risk feature:** Canary with weighted routing and error/latency monitoring.
- **Fast traffic switch with spare capacity:** Blue-Green.
- **Incompatible versions cannot coexist:** Recreate during an approved maintenance window, or redesign for compatibility.
- **Feature experiment:** A/B assignment with product metrics and consistent user cohorts.

Strategies can be combined. For example, use RollingUpdate inside a canary Deployment while gradually increasing its traffic weight. Choose based on evidence, not unsupported claims such as “80% of companies use X.”

## 12. Interview questions and concise answers

1. **What is the default Kubernetes Deployment strategy?** RollingUpdate.
2. **RollingUpdate vs Recreate?** Gradual replacement versus old Pods removed before new ones start.
3. **What does `maxSurge` mean?** Extra Pods allowed above desired replicas during a rollout.
4. **What does `maxUnavailable` mean?** Maximum desired Pods allowed to be unavailable during the rollout.
5. **What is Blue-Green?** Two separately deployed versions with a controlled traffic switch.
6. **What is Canary?** Limited traffic exposure to a new release, expanded after validation.
7. **Canary vs A/B?** Release health/risk control versus user-experience experimentation.
8. **Does RollingUpdate guarantee zero downtime?** No; readiness, capacity, termination handling and compatibility are required.
9. **How do you roll back?** Inspect history, select a known-good revision, `kubectl rollout undo`, then verify health.
10. **What is HPA?** A controller that adjusts workload replica count based on metrics.
11. **HPA vs Cluster Autoscaler?** Pods versus worker nodes.
12. **What is Metrics Server?** A resource-metrics provider for Kubernetes Metrics API.
13. **Why define CPU requests?** Percentage-based CPU HPA uses them as the denominator.
14. **What is the meaning of `100m`?** One-tenth of a CPU core.
15. **What if HPA shows `<unknown>`?** Inspect metrics availability, resource requests and HPA conditions.
16. **What happens if HPA wants 10 Pods but nodes are full?** New Pods remain Pending until capacity/constraints are resolved.
17. **Why does HPA scale down slowly?** Stabilization prevents rapid flapping.
18. **How to test HPA?** Deploy with requests, create HPA, generate controlled CPU load, observe metrics and replicas.
19. **Why use a Service for load generation?** Stable discovery/routing to available Pods.
20. **What is the safest production approach?** Reviewed manifests, probes, monitoring, capacity checks, approvals and rollback readiness.

## 13. Scenario practice

### Scenario A: New release causes 503 errors

Check rollout status, readiness probes, Pod logs and EndpointSlices. Stop or roll back the release if impact is unacceptable, then fix startup/termination behavior before retrying.

### Scenario B: Canary has higher error rate

Pause promotion, compare v1/v2 latency and errors, inspect traces/logs, shift traffic back to stable and investigate the cause.

### Scenario C: HPA says `<unknown>/70%`

Check `kubectl top pods`, Metrics API, `kubectl describe hpa`, and CPU requests. Fix the missing metric or configuration rather than lowering thresholds blindly.

### Scenario D: HPA scales but new Pods stay Pending

Inspect scheduler events, resource requests, node capacity, taints and affinity. Enable or tune node autoscaling if appropriate.

### Scenario E: Rollback completes but application still fails

Check database migrations, ConfigMaps/Secrets, dependencies, Service routing and application-level health. Kubernetes rollback does not reverse every external change.

## 14. Hands-on checklist

- [ ] Explain all five release approaches without notes.
- [ ] Write a RollingUpdate Deployment YAML with `maxSurge` and `maxUnavailable`.
- [ ] Observe ReplicaSets during a version update.
- [ ] Run rollout history and a safe rollback in a disposable namespace.
- [ ] Explain how a weighted Canary differs from replica-ratio routing.
- [ ] Connect to a GKE lab cluster and confirm node count.
- [ ] Create NGINX Deployment with CPU/memory requests and limits.
- [ ] Expose via ClusterIP and test with port-forward.
- [ ] Verify Metrics API before installing anything.
- [ ] Create CPU-based HPA and inspect its status.
- [ ] Generate controlled traffic and record actual CPU/replica changes.
- [ ] Stop traffic and observe stabilization/scale-down.
- [ ] Troubleshoot one HPA condition using `describe` and events.
- [ ] Clean up the lab and check cloud billing.

## 15. Lab cleanup

```bash
kubectl delete pod load-generator --ignore-not-found
kubectl delete hpa nginx-hpa --ignore-not-found
kubectl delete deployment nginx-deployment --ignore-not-found
kubectl delete service nginx-service --ignore-not-found
kubectl delete namespace hpa-lab --ignore-not-found
# Delete the GKE lab cluster only after verifying its project/location and ownership.
```

## 16. Important technical corrections from the lecture

- RollingUpdate is default, but **zero downtime is not automatic**.
- Recreate intentionally removes old Pods before new Pods are ready and can cause downtime.
- Blue-Green and Canary are **not native Deployment strategy values**; they need additional resources/routing control.
- Exact Canary percentages require supported weighted traffic routing; replica count alone is not precise traffic weighting.
- A/B testing is a product experiment, not simply another Kubernetes rollout mode.
- HPA scales **Pods**, not nodes; Cluster Autoscaler handles node capacity.
- CPU-based HPA requires **CPU requests**, not necessarily CPU limits.
- The instructor's **2% HPA target** is a demonstration value, not a production recommendation.
- A lightweight NGINX + BusyBox loop may not trigger scaling reliably.
- Metrics Server availability depends on the cluster; do not duplicate managed components blindly.
- Cloud costs, discounts, rollout percentages and creation times vary; do not treat classroom figures as universal facts.

---

## Suggested GitHub commit

```bash
git add Day-12-Kubernetes-Deployment-Strategies-HPA.md
git commit -m "docs: add Kubernetes deployment strategies and HPA lab notes"
git push origin main
```

## Source attribution

- User-provided course lecture transcript on RollingUpdate, Recreate, Canary, Blue-Green, A/B testing and HPA demonstration.
- Educational corrections and lab examples added for technical accuracy. No cluster was created while preparing this file.
