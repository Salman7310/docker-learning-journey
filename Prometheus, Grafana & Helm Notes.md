# Day 09: Prometheus, Grafana and Helm on Kubernetes

> **Source:** CloudDevOpsHub Batch 45, Session 36 (27 Nov 2026), instructor notes and lecture transcript. GitHub-ready study notes, practical commands, troubleshooting and interview practice. This is a guided lab, not a claim of production experience.

## Learning goals

1. Explain why continuous monitoring is essential after deploying microservices.
2. Distinguish infrastructure, application and network monitoring.
3. Understand Prometheus, Grafana, exporters, kube-state-metrics and PromQL.
4. Install kube-prometheus-stack with Helm in a dedicated GKE namespace.
5. Access Grafana safely, inspect metrics, import dashboards and troubleshoot missing data.
6. Explain monitoring architecture in an interview.

---

## 1. Why monitoring matters

Deploying an application is only the beginning. We also need to know **whether it is healthy, how quickly it responds, how much CPU/memory it uses, and when something is about to fail**.

- **Scale:** Manually checking hundreds of Pods or servers does not scale.
- **Ephemeral infrastructure:** Pod and node replacement can remove local logs and temporary data.
- **Incident response:** Historical metrics reveal when a problem began and what changed.
- **Security:** Exported, access-controlled logs can preserve evidence even if a machine is compromised.
- **Capacity and cost:** Low utilization suggests possible right-sizing; high utilization may indicate saturation.
- **Alerts:** Detect disk exhaustion, CPU/memory pressure, elevated errors, latency and network failures.

**Crucial distinction:** Prometheus primarily collects **metrics**, not general application logs. For centralized logs, use a logging pipeline such as Fluent Bit → Loki/Elasticsearch/Cloud Logging. Traces require tracing tools such as OpenTelemetry/Tempo/Jaeger. These are complementary observability signals.

### Three monitoring categories

| Type | Examples | Typical signals |
|---|---|---|
| Infrastructure | Nodes, VMs, disks, containers | CPU, memory, disk usage, filesystem pressure |
| Application | E-commerce frontend, checkout, payment | Request rate, error rate, p95 latency, failed payments |
| Network | Load balancers, routers, links | Throughput, packet loss, DNS errors, connection failures |

**Linux quick checks:**

```bash
top                 # live process/CPU overview
free -h             # RAM and swap
df -h               # filesystem space
du -sh /var/log/*   # approximate log directory sizes; permissions may be needed
ss -tuln            # listening TCP/UDP ports
```

## 2. Monitoring tools: choose by purpose

- **Prometheus + Grafana:** Kubernetes-friendly metrics, PromQL, dashboards and alerts.
- **ELK / Elastic Stack and Loki:** Centralized logs and search.
- **Splunk:** Enterprise analytics and logs.
- **Datadog, Dynatrace, AppDynamics:** Commercial full-stack observability/APM.
- **CloudWatch / Google Cloud Monitoring:** Managed cloud observability.
- **Nagios, Zabbix, SolarWinds:** Infrastructure and network monitoring.

**Correction:** Zabbix is not necessarily enterprise-only or agent-only, and ELK does not inherently fail whenever one component fails. Open-source software also has infrastructure, storage and maintenance costs. Choose based on requirements, team expertise, integrations and total cost.

## 3. Prometheus + Grafana architecture

**Data flow:**

1. **node-exporter** exposes host/node CPU, memory and filesystem metrics.
2. **kube-state-metrics** exposes Kubernetes object state: Deployment replicas, Pod status, namespace resources, etc.
3. **Prometheus** periodically **scrapes HTTP metrics endpoints** and stores timestamped numeric samples in a time-series database.
4. **PromQL** queries those time series.
5. **Grafana** uses Prometheus as a data source to display panels and dashboards; alerting can use Grafana Alerting or Prometheus Alertmanager.

Other components of `kube-prometheus-stack` commonly include **Prometheus Operator**, Alertmanager, ServiceMonitors/PodMonitors and preconfigured rules. The operator manages Prometheus-related custom resources.

**Metric format correction:** Prometheus exposition commonly uses text or OpenMetrics formats, not arbitrary JSON key-value logs. A metric sample has a name, optional labels, value and timestamp.

### Metrics examples

```promql
up
sum(rate(container_cpu_usage_seconds_total{container!="",image!=""}[5m])) by (namespace)
sum(kube_pod_status_phase{phase="Running"}) by (namespace)
```

Metric names/labels vary with enabled scrape targets and chart configuration. Start with `up` to inspect whether targets are being scraped.

## 4. Helm essentials

Helm is a **Kubernetes package manager**. A **chart** is a reusable bundle of templates and defaults. A **release** is an installed instance of that chart. `values.yaml` customizes the generated Kubernetes resources.

- `helm repo add`: register chart repository.
- `helm repo update`: refresh metadata.
- `helm show values`: inspect default configuration.
- `helm install`: create a release.
- `helm upgrade`: update a release.
- `helm rollback`: revert Helm release revision.
- `helm uninstall`: remove release-managed resources (not necessarily all persistent data).

**Historical correction:** Helm v2 used **Tiller**, a server-side component. Helm v3 and later do **not** use Tiller; the client communicates with Kubernetes API using credentials/RBAC. Artifact Hub catalogs many kinds of cloud-native packages, not only Helm charts.

```bash
helm version
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo update
helm show values prometheus-community/kube-prometheus-stack > values-reference.yaml
```

## 5. Hands-on GKE lab: install monitoring stack

**Prerequisites:** GKE cluster, authenticated `kubectl`, Helm installed, sufficient node capacity and a billing budget. Instructor used GKE **Standard**, a small lab cluster and namespace `monitor`. A one-node cluster may be too small for the full chart; check Pod scheduling and resource requirements.

```bash
# 1. Verify you are in the intended cluster
kubectl config current-context
kubectl get nodes

# 2. Create a dedicated namespace
kubectl create namespace monitor
kubectl get ns

# 3. Add chart repo and install
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo update
helm install prometheus prometheus-community/kube-prometheus-stack -n monitor

# 4. Verify release and workloads
helm list -n monitor
helm status prometheus -n monitor
kubectl get pods -n monitor
kubectl get svc -n monitor
kubectl get events -n monitor --sort-by=.lastTimestamp
```

**Expected:** Operator, Prometheus, Grafana, exporters and supporting components become available. **Do not assume exactly five Pods**: count varies by node count, chart version and settings. For production, pin a tested chart version and manage a reviewed values file in Git.

### 5.1 Customize with `values.yaml`

```yaml
# Example values-monitor.yaml (review chart defaults before use)
grafana:
  service:
    type: ClusterIP
prometheus:
  prometheusSpec:
    retention: 7d
```

```bash
helm upgrade prometheus prometheus-community/kube-prometheus-stack   -n monitor -f values-monitor.yaml
helm history prometheus -n monitor
```

These values illustrate the mechanism, not a complete production configuration. Consider storage, requests/limits, retention, ingress/TLS, RBAC and alert receivers.

## 6. Open Grafana safely

First identify the actual Grafana Service name:

```bash
kubectl get svc -n monitor | grep grafana
# Common name for this release: prometheus-grafana
kubectl port-forward -n monitor svc/prometheus-grafana 3000:80
```

Open `http://localhost:3000` locally or Cloud Shell Web Preview on port 3000. **Grafana's application listens on port 3000 inside its container, but the Helm Service commonly exposes port 80**, so `3000:80` is often correct. Confirm using `kubectl get svc` instead of assuming `3000:3000`.

### 6.1 Retrieve Grafana admin credentials

```bash
kubectl get secrets -n monitor | grep grafana
# For the typical chart-created Secret:
kubectl get secret prometheus-grafana -n monitor   -o jsonpath='{.data.admin-password}' | base64 --decode
printf '
'
```

Treat the password as confidential. Avoid pasting it into chat or recording it in Git. Base64 is **encoding, not encryption**. Change credentials and configure authentication for non-lab use.

**Safer than public LoadBalancer:** Use port-forward for the lab. If external access is necessary, protect it with TLS, authentication, restricted source IPs/private networking and proper approvals. A public Grafana LoadBalancer is billable and increases attack surface.

## 7. Explore dashboards and PromQL

1. Log into Grafana.
2. Confirm **Prometheus** appears under **Connections → Data sources** (UI labels may vary).
3. Open **Explore**, select Prometheus and query `up`.
4. Review Kubernetes dashboards installed with the chart.
5. To import a community dashboard, choose **Dashboards → New → Import**, enter dashboard ID **11594** (instructor example), and select the Prometheus data source.
6. Confirm each panel's metric names and labels exist in your cluster.

**Why a panel shows “No data”:** scrape target down, wrong time range, label filter mismatch, missing exporter, metric renamed or absent, or query errors. **Do not arbitrarily divide values by 1000** to make a chart appear; first verify units and the query.

### PromQL starter examples

```promql
up
count(kube_node_info)
sum(kube_deployment_status_replicas_available) by (namespace)
rate(prometheus_http_requests_total[5m])
```

The last example describes Prometheus's own HTTP requests, **not** your e-commerce application's traffic. Application request metrics require application instrumentation or a suitable exporter.

## 8. Troubleshooting playbook

| Symptom | Check | Likely action |
|---|---|---|
| Helm install fails | `helm status`, `kubectl get events` | Check chart version, RBAC, policy, quota |
| Pods Pending | `kubectl describe pod -n monitor POD` | Node CPU/memory, taints, PVC/storage |
| Pod CrashLoopBackOff | `kubectl logs -n monitor POD --previous` | Fix config, memory, probes |
| Grafana page unavailable | Service name/port, port-forward output | Correct Service port and tunnel |
| Grafana login fails | Secret name and password, chart values | Verify credentials safely |
| No data | Grafana Explore `up`, Prometheus targets | Check scrape status and labels |
| Grafana slow/browser errors | Node usage, browser console, logs | Reduce dashboard load, right-size cluster |
| GKE Autopilot forbidden | Admission/policy error details | Check compatible chart configuration; Standard is an option, not universal requirement |

```bash
kubectl get pods -n monitor -o wide
kubectl describe pod POD_NAME -n monitor
kubectl logs POD_NAME -n monitor --previous
kubectl top nodes
kubectl top pods -n monitor
helm status prometheus -n monitor
```

**Multi-cluster monitoring:** Options include Prometheus per cluster with Grafana querying multiple data sources, or remote-write/federation to a central metrics backend. Consider tenant isolation, retention, network connectivity and authentication; there is no requirement to expose each cluster's Prometheus publicly.

## 9. Monitoring vs logging vs tracing

| Signal | Question answered | Tools |
|---|---|---|
| Metrics | “How many errors? CPU high?” | Prometheus, Grafana |
| Logs | “What exception occurred?” | Loki, Elasticsearch, Cloud Logging |
| Traces | “Which service slowed checkout?” | OpenTelemetry, Jaeger, Tempo |

**Practical e-commerce example:** A checkout failure alert fires because HTTP 5xx rate rises. Grafana shows the spike; logs reveal a payment timeout; a trace identifies the slow downstream call. Monitoring complements the layered `kubectl get/describe/logs` troubleshooting workflow from the previous session.

## 10. Interview questions with simple answers

1. **Why monitor continuously?** To detect faults early, investigate historical behavior, plan capacity and alert without manually inspecting every node.
2. **Three monitoring types?** Infrastructure, application and network.
3. **Prometheus vs Grafana?** Prometheus collects/stores/query metrics; Grafana visualizes data sources and can alert.
4. **What is time-series data?** Measurements indexed by time, with metric names and labels.
5. **What is node-exporter?** Exporter for host/node OS and hardware metrics.
6. **What is kube-state-metrics?** Exposes Kubernetes object state as metrics.
7. **What is Prometheus Operator?** Controller that manages Prometheus-related Kubernetes custom resources.
8. **What is Helm?** Chart-based package manager for Kubernetes releases.
9. **What is `values.yaml`?** Chart configuration overrides for rendered resources.
10. **What is Artifact Hub?** Catalog of cloud-native packages including Helm charts.
11. **What was Tiller?** Helm v2 server component removed in Helm v3.
12. **What is PromQL?** Prometheus query language for time-series data.
13. **How does Grafana connect to Prometheus?** Through a configured Prometheus data source URL and appropriate access.
14. **Why dedicated namespace?** Easier resource organization, RBAC, quotas and policies; not automatic network isolation.
15. **How access Grafana in lab?** Port-forward the Grafana Service to local port 3000.
16. **Where is the admin password?** Typically in a Kubernetes Secret created by the chart.
17. **Why no data?** Missing metric, scrape failure, labels/time range or query mismatch.
18. **How monitor multiple clusters?** Per-cluster scraping with central Grafana or remote-write/federation.
19. **Are Prometheus metrics the same as logs?** No. Prometheus is primarily for numeric metrics; use a log backend for logs.
20. **What happens if a node disappears?** Local ephemeral data may be lost; off-node metrics/log retention and alerts improve investigation.

## 11. Practice checklist

- [ ] Explain why monitoring follows Kubernetes deployment.
- [ ] Run `top`, `free -h`, `df -h` on a Linux machine.
- [ ] Create/verify a GKE Standard lab cluster with enough resources.
- [ ] Create `monitor` namespace.
- [ ] Add Prometheus Helm repo and inspect chart values.
- [ ] Install kube-prometheus-stack and verify Helm release, Pods and Services.
- [ ] Identify the actual Grafana Service port.
- [ ] Retrieve Grafana password securely from its Secret.
- [ ] Port-forward Grafana and sign in.
- [ ] Run `up` in Grafana Explore.
- [ ] Import dashboard ID 11594 and verify metric compatibility.
- [ ] Identify one node metric and one Kubernetes object-state metric.
- [ ] Troubleshoot one intentionally wrong PromQL query.
- [ ] Explain how a checkout-service failure would be detected and investigated.
- [ ] Uninstall the lab stack and remove billable resources.

## 12. Cleanup (disposable lab only)

```bash
helm uninstall prometheus -n monitor
kubectl get pvc -n monitor  # check retained storage before deleting anything
kubectl delete namespace monitor
# Separately delete the GKE lab cluster in the console or with gcloud,
# then verify disks, reserved IPs, load balancers and billing.
```

**Do not run cleanup on shared or production clusters.** Helm uninstall may leave PVCs/disks depending on retention policies.

## 13. Important instructor-note corrections

- Prometheus **does not serve as a general log database**; its primary data is metrics.
- Grafana's **container port 3000** and Kubernetes **Service port** can differ.
- Helm v3+ has **no Tiller**.
- A monitoring namespace organizes resources but does **not** automatically enforce network isolation.
- `kube-prometheus-stack` Pod counts depend on chart version and cluster size, not a fixed five.
- GKE Autopilot compatibility depends on chart settings and current policies; do not assume every installation is forbidden.
- Public LoadBalancer exposure for Grafana is **not** a default security recommendation.
- Prometheus/Grafana are open source but not necessarily free to operate.
- HPA CPU utilization uses CPU **requests**, not simply the CPU limit; lowering a limit to force a demonstration can harm the workload.
- “No data” needs root-cause investigation, not arbitrary mathematical scaling.
- Claims of a specific Helm version, chart count, dashboard count, or cloud cost from class are time-dependent; verify before relying on them.

## Suggested Git commit

`docs: add Prometheus Grafana Helm monitoring study notes and GKE lab`

## Source

CloudDevOpsHub Session 36, Day 1 Prometheus & Grafana (27 Nov 2026), instructor Git notes and user-provided lecture transcript. Technical corrections and practice guidance added for accuracy.
