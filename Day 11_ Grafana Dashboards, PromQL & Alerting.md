# Day 11: Grafana Dashboards, PromQL, Alerting & Access Management

> **DevOps learning journey | Session 37, Grafana Dashboards**  
> Prepared from the supplied lecture transcript and instructor Git notes (Batch 44, 18 Aug 2026). This is a **study and lab guide**, not a record of production work performed. HPA was mentioned but its complete practical was deferred.

## Learning outcomes

- Explain the Kubernetes monitoring data flow.
- Install and inspect `kube-prometheus-stack` with Helm.
- Connect Grafana to Prometheus and import community dashboards.
- Use dashboard variables, edit panels, and test PromQL in Explore.
- Manage Grafana users, teams, roles and service accounts.
- Create alert rules, contact points, routing and maintenance silences.
- Apply the four golden signals: latency, traffic, errors and saturation.
- Diagnose common monitoring failures and describe them in interviews.

---

## 1. Architecture: who does what?

| Component | Purpose |
|---|---|
| **node-exporter** | Exposes OS/node metrics such as CPU, memory, filesystem and network counters. |
| **kube-state-metrics** | Exposes **Kubernetes object state**, such as desired/available Deployment replicas, Pod phases and node conditions. It does **not** measure actual container CPU usage by itself. |
| **kubelet/cAdvisor metrics** | Supply container resource usage when scraped/configured. |
| **Prometheus** | Scrapes metrics endpoints and stores labeled, timestamped numeric samples in its time-series database (TSDB). |
| **Prometheus Operator** | Manages Prometheus-related Kubernetes custom resources. |
| **Grafana** | Queries data sources and displays panels, dashboards and alerts. |
| **Alertmanager** | Groups, routes, inhibits and silences Prometheus-style alerts. Grafana also has its own alerting system. |
| **PVC/PV** | Optional persistent storage for Prometheus TSDB. A PVC is a **storage request**, not the database itself. |

**Flow:** Kubernetes objects/nodes/containers → exporters and metrics endpoints → Prometheus scrape → TSDB → PromQL query → Grafana dashboard → alert/notification.

**Technical correction:** Prometheus metrics are not generic key-value logs. The TSDB stores time series identified by metric names and labels. Prometheus does not replace centralized log storage such as Loki, Elasticsearch or Cloud Logging.

## 2. GKE Standard lab and Helm installation

The instructor demonstrated a regional GKE Standard cluster with **1 node per zone across 3 zones = 3 nodes**, each with an example **30 GB disk** (90 GB total). Actual zones, quotas, available Kubernetes versions, cost and provisioning time depend on configuration. This is **billable**.

Before installing, connect to the correct cluster using the **Connect** command from GKE, then verify:

```bash
kubectl config current-context
kubectl get nodes -o wide
helm version
kubectl create namespace monitor
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo update
helm install kube-prometheus-stack prometheus-community/kube-prometheus-stack -n monitor
```

Here:
- `kube-prometheus-stack` (first occurrence) = **Helm release name**.
- `prometheus-community/kube-prometheus-stack` = **repository/chart**.
- `monitor` = Kubernetes namespace.

```bash
helm status kube-prometheus-stack -n monitor
helm list -n monitor
kubectl get pods,deploy,svc -n monitor
kubectl get events -n monitor --sort-by=.lastTimestamp
helm show values prometheus-community/kube-prometheus-stack > values-reference.yaml
```

**Tip:** The actual number of Pods depends on chart version, nodes and settings. Do not expect a fixed count. In a team environment, pin a tested chart version and review `values.yaml` in Git.

## 3. Grafana access: use port-forward for the lab

Find the Grafana Service and its actual **Service port**:

```bash
kubectl get svc -n monitor | grep grafana
```

A common service name for this release is `kube-prometheus-stack-grafana`; its Service port is often **80**, even though Grafana listens on **3000 inside the container**. Confirm your output first.

```bash
# Example only, adjust name and service port after inspection:
kubectl port-forward -n monitor svc/kube-prometheus-stack-grafana 3000:80
```

Open `http://localhost:3000`, or use Cloud Shell Web Preview on port 3000.

### Retrieve the initial admin password securely

```bash
kubectl get secrets -n monitor | grep grafana
# Typical secret name for this release; verify first:
kubectl get secret kube-prometheus-stack-grafana -n monitor   -o jsonpath='{.data.admin-password}' | base64 --decode
printf '
'
```

Username is commonly `admin` unless customized. **Base64 is encoding, not encryption.** Do not share the password in chat, screenshots or Git; change it and use SSO/MFA as appropriate.

The class demonstrated a public `LoadBalancer` Service. For learning, **port-forward is safer and cheaper**. Public Grafana needs HTTPS, strong authentication, network restrictions and review. A LoadBalancer may create billable cloud resources.

## 4. Grafana data sources

Grafana can query Prometheus and many other supported data sources, including CloudWatch, Azure Monitor, PostgreSQL and others. The Helm chart usually provisions a Prometheus data source automatically.

**Workflow:** Grafana → **Connections → Data sources** → choose Prometheus → inspect URL → **Save & test**.

- Prometheus commonly listens on port **9090** internally; the actual Service DNS/name depends on the Helm release.
- `ClusterIP` is generally reachable within the cluster, not directly over the public internet.
- Use authenticated connections where required; never embed credentials in exported dashboard JSON.
- Data-source access and plugin availability depend on the installed Grafana edition and version.

## 5. Importing community dashboards

**Option A: Import by ID**

1. Browse the Grafana community dashboard catalog.
2. Choose a dashboard compatible with your metrics/exporters.
3. In Grafana, open **Dashboards → New → Import** (UI wording varies).
4. Enter a community dashboard ID, such as **747** (instructor's Pod Metrics example) or **1860** (Node Exporter Full example).
5. Load, select the Prometheus data source, then import.

**Option B: Import JSON**

1. Download dashboard JSON from a trusted source.
2. Inspect it before importing, including data-source references and any unexpected links.
3. Upload the JSON in Grafana's Import screen.
4. Resolve duplicate dashboard **UID** conflicts by choosing a new UID or deliberately replacing the existing dashboard.

**Remember:** Grafana dashboard definitions are JSON. Grafana's implementation language does not mean dashboard JSON is Go source code. You can create/edit dashboards in the UI without writing hundreds of lines by hand.

### Dashboard variables

A variable such as `$namespace`, `$pod` or `$node` creates a reusable dashboard that can filter multiple resources. Instead of 100 dashboards for 100 Pods, use one dashboard with dropdowns and PromQL label filters.

Example (only if your metric has these labels):

```promql
sum(rate(container_cpu_usage_seconds_total{namespace=~"$namespace",pod=~"$pod",container!="",image!=""}[5m])) by (pod)
```

**Why `=~`?** It accepts a regex-style Grafana multi-select variable. Check variable escaping and metric labels before use.

## 6. PromQL and custom panels

**Best workflow:** Explore → select Prometheus → test a metric/query → verify returned series → copy into a panel → choose visualization → set units/thresholds → save.

| What to inspect | Example PromQL | Notes |
|---|---|---|
| Scrape health | `up` | 1 = scraped successfully, 0 = scrape failed |
| Running Pods | `sum(kube_pod_status_phase{phase="Running"}) by (namespace)` | Requires kube-state-metrics |
| Node CPU activity | `sum by (instance) (rate(node_cpu_seconds_total{mode!="idle"}[5m]))` | CPU-seconds per second; check units/core count |
| Container CPU | `sum by (namespace,pod) (rate(container_cpu_usage_seconds_total{container!="",image!=""}[5m]))` | CPU cores consumed; requires container metrics |
| Network receive | `sum by (namespace,pod) (rate(container_network_receive_bytes_total[5m]))` | Bytes/sec; only if metric is exposed |
| Network transmit | `sum by (namespace,pod) (rate(container_network_transmit_bytes_total[5m]))` | Bytes/sec; only if metric is exposed |

**Why `rate()`?** Counter metrics ending in `_total` accumulate over time. `rate(metric[5m])` estimates per-second change over five minutes.

### Create a custom network panel

1. Open **Explore** and query `container_network_receive_bytes_total`.
2. If present, try `sum by (namespace,pod) (rate(container_network_receive_bytes_total[5m]))`.
3. Create a new dashboard panel or duplicate an existing panel.
4. Set title **Network Receive Rate** and unit **bytes/sec**.
5. Add namespace/pod variables if needed.
6. Save and verify time range and refresh behavior.

**No data does not necessarily mean Prometheus is down.** The metric may be absent, filtered out, outside retention/time range, or not scraped.

## 7. Grafana users, teams and service accounts

- **Viewer:** read-only dashboards as permitted.
- **Editor:** can edit permitted dashboards/resources.
- **Admin:** administrative access in the applicable scope.
- **Team:** group of users; access comes from organization roles and explicit resource permissions, not automatically identical access to everything.
- **Service account:** non-human identity for automation; assign scoped permissions and rotate/revoke tokens.

Typical path: **Administration → Users and access**. UI labels and fine-grained permissions depend on Grafana version/edition.

**Best practice:** Developers may get Viewer access, monitoring engineers Editor permissions for relevant folders, and a small group Admin access. Prefer SSO and audited access over shared usernames/passwords. Force-logout/revoke sessions when appropriate.

## 8. Grafana alerting, notifications and maintenance

**Flow:** metric → PromQL query → condition → evaluation → pending period → firing alert → notification policy → contact point → team.

Example alert intent: “Notify if checkout-service 5xx error rate exceeds the agreed threshold for five minutes.” Use actual instrumented application metrics and an approved threshold.

### Steps to create an alert

1. Open **Alerting → Alert rules → New alert rule**.
2. Name the rule and choose a Prometheus query.
3. Define a numerical condition and evaluation interval.
4. Set a **pending period** (`for`) to reduce noise.
5. Choose folder/group and labels such as `team=payments`, `severity=warning`.
6. Configure **notification policies** to route to a contact point.
7. Test the rule and verify recovery behavior.

**Keep firing** means retaining a firing state for a configured time after the condition clears; it is **not** the same as the pending duration before an alert starts firing.

### Contact points

Destinations may include email, Slack, Microsoft Teams or webhooks, depending on the installed integrations. Email requires working SMTP configuration. Keep webhook URLs and tokens secret. Test delivery with a nonproduction alert.

### Silences vs mute timings

- **Silence:** suppresses notifications for matching alert labels during a specific period.
- **Mute timing:** reusable scheduled notification suppression.
- **Important:** A silence generally suppresses **notifications**, not metric collection or the underlying alert evaluation. Do not silence all critical alerts indiscriminately during maintenance.

### Avoid alert fatigue

- Alert on **actionable symptoms**, not every transient spike.
- Route by service owner/severity; group related notifications.
- Use appropriate evaluation windows and deduplication.
- Separate warning from paging-critical incidents.
- Review noisy rules after incidents and maintenance.

## 9. Four golden signals (LETS)

| Signal | What it asks | E-commerce example |
|---|---|---|
| **Latency** | How long do requests take? | Checkout p95 latency above SLO |
| **Errors** | How many requests fail? | Payment 5xx or failed transactions |
| **Traffic** | How much demand arrives? | Requests/sec to product catalog |
| **Saturation** | How close are resources to limits? | CPU throttling, memory pressure, queue depth |

**Interview answer:** “I prioritize latency, errors, traffic and saturation. I set thresholds based on service SLOs and historical baselines, then route actionable alerts to the responsible team.”

## 10. Monitoring troubleshooting scenarios

### A. Grafana dashboard shows No Data

1. Check dashboard time range, selected data source and namespace/pod variables.
2. Run the query in **Explore**; try `up`.
3. Check Prometheus target health and whether the metric exists.
4. Inspect exporter and Prometheus Pods, Services and logs.
5. Correct metric names, labels, scrape config or query; do not arbitrarily divide values.

```bash
kubectl get pods,svc -n monitor
kubectl get events -n monitor --sort-by=.lastTimestamp
kubectl logs -n monitor POD_NAME --tail=100
```

### B. High node CPU

Check Grafana node metrics → identify Pod/node → `kubectl top nodes` / `kubectl top pods -A` → inspect recent deployments, traffic and CPU throttling → right-size or scale after identifying cause.

### C. Grafana returns HTTP 500

Check Grafana Pod readiness, logs, Service and port-forward, database/storage permissions, plugins and resource pressure. Do not reinstall blindly; preserve dashboard/config data.

### D. Hundreds of alerts during maintenance

Identify shared root cause, group related alerts, apply narrowly scoped maintenance silence, keep essential safety monitoring, and review notification policies.

### E. Alert not reaching Teams/email

Check alert state, notification policy, contact point test, SMTP/webhook credentials, network egress, and Grafana alerting logs. Treat webhook URLs as secrets.

### F. Monitoring a VM outside Kubernetes

Use node-exporter for host metrics; use cAdvisor or an appropriate exporter for container metrics. Ensure Prometheus can securely scrape the endpoint, or use a supported remote-write/agent architecture. Grafana queries the resulting Prometheus data source. Logs need a separate collector/backend.

## 11. Interview Q&A: quick revision

1. **What is Prometheus?** A metrics scraper, TSDB and PromQL query engine.
2. **What is Grafana?** A visualization and alerting platform for data sources.
3. **What is kube-state-metrics?** Kubernetes object-state metrics, not live container CPU by itself.
4. **What is node-exporter?** Host OS/hardware metrics exporter.
5. **Why Helm?** Repeatable chart-based installation and upgrades.
6. **What is a PVC?** A claim for persistent storage, not the TSDB itself.
7. **How is Grafana connected to Prometheus?** A configured data source URL with required access.
8. **How import dashboards?** Community ID or reviewed JSON, then select data source.
9. **What is PromQL?** Prometheus query language for time-series data.
10. **What are dashboard variables?** Dynamic filters such as namespace, Pod and node.
11. **What is a contact point?** Notification destination for alerts.
12. **Pending vs keep firing?** Delay before firing vs retained firing state after recovery.
13. **What is a silence?** Temporary suppression of matching notifications.
14. **How avoid alert fatigue?** Actionable thresholds, grouping, routing and maintenance silences.
15. **What are golden signals?** Latency, traffic, errors and saturation.
16. **Viewer vs Editor vs Admin?** Different scopes of viewing, editing and administration.
17. **Why service accounts?** Non-human identities for scoped automation.
18. **How debug No Data?** Check source, metric, labels, time range and scrape targets.
19. **What does `ClusterIP` mean?** Internal Service exposure, not a public IP.
20. **Was HPA implemented today?** No complete HPA practical was demonstrated; it was planned for a later session.

## 12. Practice checklist

- [ ] Connect to the correct GKE cluster and confirm node count.
- [ ] Create `monitor` namespace and install Helm chart.
- [ ] Inspect Pods, Services and Helm release status.
- [ ] Access Grafana privately with port-forward.
- [ ] Retrieve admin credentials securely and change them.
- [ ] Verify Prometheus data source and query `up`.
- [ ] Import a community dashboard by ID.
- [ ] Import a reviewed JSON dashboard and resolve UID conflict.
- [ ] Add namespace/Pod variables to a dashboard.
- [ ] Create a network-rate panel using `rate()`.
- [ ] Create a nonproduction alert with a contact point.
- [ ] Test a targeted silence and notification routing.
- [ ] Practice explaining the four golden signals aloud.
- [ ] Clean up the lab and check remaining cloud resources.

## 13. Cleanup (disposable lab only)

```bash
helm list -n monitor
helm uninstall kube-prometheus-stack -n monitor
kubectl get pvc -n monitor  # check retention before deleting storage
# Delete namespace/cluster only after verifying ownership and approvals.
```

**Cost and security:** A GKE cluster, disks, load balancers and public IPs may incur charges. Avoid public Grafana/Prometheus exposure for practice; verify retained volumes after uninstall. Do not delete shared infrastructure.

## 14. Technical corrections to remember

- **Prometheus** stores labeled time-series metrics; **PVC** is only a storage claim.
- **kube-state-metrics** reports object state; actual container CPU usage comes from other metrics sources.
- Grafana dashboards are **JSON definitions**, not Go programs.
- Grafana Service port may be **80**, while container listens on **3000**; inspect before forwarding/exposing.
- Prometheus commonly listens on **9090**; Alertmanager commonly on **9093**, but Service mappings can differ.
- Grafana's initial password is **base64-encoded**, not encrypted by base64.
- Helm chart installation does not guarantee every desired metric exists.
- Silences suppress notifications, not necessarily alert evaluation.
- Teams, user and service-account permissions should follow least privilege.
- HPA was **deferred**, not a completed hands-on outcome of this session.

## Suggested GitHub commit

```bash
git add Day-11-Grafana-Dashboards-PromQL-Alerting.md
git commit -m "docs: add Day 11 Grafana dashboards PromQL and alerting notes"
git push origin main
```

## Source attribution

- User-supplied Session 37 lecture transcript: Helm installation, Grafana access, dashboard import, PromQL, access management and alerting.
- User-supplied instructor Git notes: **Session-37-Grafana-Dashboards**, Batch 44, 18 Aug 2026.
- Practical examples and corrections are educational additions. No actual cloud resources were created while preparing these notes.
