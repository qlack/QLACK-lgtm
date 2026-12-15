# QLACK-lgtm Helm Chart

This repository contains the `qlack-lgtm` Helm chart, which deploys a complete observability stack built around Grafana **Loki**, **Mimir**, **Tempo**, **Grafana**, and the **OpenTelemetry Collector**, with **SeaweedFS** as the S3-compatible object store for Mimir.

The chart itself lives in [`helm/`](./helm), and the chart name in [`helm/Chart.yaml`](./helm/Chart.yaml) is **`qlack-lgtm`**.

## What this chart deploys

The chart installs and wires together the following components:

| Component | Values key | Chart (version) | Purpose |
|---|---|---|---|
| **OpenTelemetry Collector** | `otelCollector` | `opentelemetry-collector` 0.185.0 (Collector 0.167.0, k8s distribution) | Ingests OTLP telemetry from applications; optional Kubernetes, node and log collection |
| **Grafana Loki** | `loki` | `loki` 22.1.1 (Loki 3.7.11) | Log storage and querying |
| **Grafana Mimir** | `mimir` | `mimir-distributed` 6.2.3 (Mimir 3.2.7) | Prometheus-compatible metrics storage |
| **SeaweedFS** | `seaweedfs` | `seaweedfs` 4.58.0 | S3-compatible object storage shared by all Mimir components |
| **Grafana Tempo** | `tempo` | `tempo` 3.2.2 (Tempo 3.1.2) | Distributed tracing |
| **Grafana** | `grafana` | `grafana` 15.0.0 (Grafana 13.4.0) | Dashboards, with pre-provisioned datasources and a built-in QLACK dashboard |

Every component can be switched off with `<key>.enabled: false`.

## Architecture summary

By default, the deployment works like this:

1. **Collection**
   - The OpenTelemetry Collector runs as a **DaemonSet**.
   - It accepts **OTLP traces, metrics, and logs** from applications on ports `4317` and `4318`.
   - Container log scraping and host, kubelet and cluster metrics collection are supported, but disabled by default.
2. **Processing**
   - The collector applies memory limiting and batching in every pipeline.
3. **Export**
   - Logs are exported to **Loki**
   - Metrics are exported to **Mimir**
   - Traces are exported to **Tempo**
4. **Storage**
   - Loki runs as a single binary and stores logs on its own persistent volume.
   - Mimir runs as separate components (distributor, ingester, querier, store-gateway, compactor, ...). They share one
     **S3 bucket per purpose in SeaweedFS** (`mimir-blocks`, `mimir-ruler`, `mimir-alertmanager`). SeaweedFS runs in
     all-in-one mode: one pod, one persistent volume.
   - Tempo runs as a single binary and stores traces on its own persistent volume.
5. **Visualization**
   - Grafana is pre-configured with **Loki**, **Prometheus/Mimir**, and **Tempo** datasources (only for the enabled backends).
   - A built-in dashboard is provisioned from [`helm/files/dashboards/qlack-overview.json`](./helm/files/dashboards/qlack-overview.json).

> **Why an object store for Mimir?** Each Mimir component runs in its own pod with its own volume. With a
> `filesystem` backend every pod would have a private "bucket": the store-gateway would never see the blocks the
> ingester uploads, and metrics older than about 13 hours could not be queried. SeaweedFS gives all components one
> shared S3 store. To use an external S3-compatible store instead, see [Using an external object store](#using-an-external-object-store).

## Dashboard overview

Grafana ships with a pre-provisioned **QLACK OTEL-LGTM Observability Overview** dashboard (set as the Grafana home page). It correlates metrics, logs, and traces from the LGTM stack in a single view. The screenshots below highlight its main sections.

> Panels may show **No data** until applications start sending OTLP telemetry to the collector.

### Application RED signals

Rate, Errors, and Duration summary derived from Tempo metrics-generator span metrics, including request rate, error rate, p95/p99 latency, and trace/log counts for the selected range.

![Application RED signals from Tempo metrics-generator](docs/images/1.png)

### Service performance

Per-service request rate, error rate, and p95 duration over time, plus tables of the slowest and most error-prone operations.

![Service performance panels](docs/images/2.png)

### Logs from Loki

Log volume and error logs broken down by service, alongside a live view of recent application errors.

![Logs from Loki panels](docs/images/3.png)

### Trace drilldown in Tempo

Tempo-backed trace tables for exploring recent, slow, error, and HTTP 5xx traces, with root-cause hint panels for deeper investigation.

![Trace drilldown in Tempo panels](docs/images/4.png)

> Most dashboard sections are built on traces (Tempo span metrics and TraceQL). In a metrics-and-logs-only
> installation (`tempo.enabled: false`) only the Loki and resource-usage sections show data.

## Important default behavior

Before deploying, note these defaults from [`helm/values.yaml`](./helm/values.yaml):

- **The object storage credentials Secret must exist before installing**:
  - Mimir and SeaweedFS read their S3 keys from the Secret `lgtm-s3-credentials`. See [Object storage credentials](#object-storage-credentials).
- **Container log scraping is disabled by default**:
  - `otelCollector.presets.logsCollection.enabled: false`
  - This means application logs are expected to arrive via **OTLP**, unless you explicitly enable collector log scraping.
- **Kubernetes and node metrics collection is disabled by default**:
    - `otelCollector.presets.hostMetrics.enabled: false`
    - `otelCollector.presets.kubeletMetrics.enabled: false`
    - `otelCollector.presets.clusterMetrics.enabled: false`
    - Enable these values if you want the collector to collect host, kubelet, and cluster-level Kubernetes metrics.
      `clusterMetrics` (and `kubernetesEvents`) should only run in a single collector: in daemonset mode every node
      would report the same cluster-wide data.
- **Grafana Ingress is disabled by default**:
  - Enable it and set your own host/TLS values if you want external access through an ingress controller.
- **Grafana persistence is enabled by default**:
  - Grafana data is stored on a PVC so password changes and other state survive pod recreation.
- **Grafana admin credentials default to `admin` / `admin`**:
  - Out of the box the chart sets `adminUser: admin` and `adminPassword: admin` for easy first-time access.
  - For real deployments either supply an existing Kubernetes Secret (Option A) or let this chart create one (Option B) — see the [Quick start](#quick-start-with-a-custom-values-file) section.
- **Image pull secrets are empty by default**:
  - Set `global.imagePullSecrets`, `loki.imagePullSecrets`, `mimir.image.pullSecrets`, `tempo.tempo.pullSecrets` or `seaweedfs.global.imagePullSecrets` only if your environment uses private registries.
- **Storage sizes and retention are small evaluation defaults**:
  - Loki 10Gi, SeaweedFS 20Gi, Tempo 10Gi, Grafana 10Gi. Loki and Mimir keep data until you set a retention
    (`loki.loki.limits_config.retention_period`, `mimir.mimir.structuredConfig.limits.compactor_blocks_retention_period`).
    Tempo keeps traces for 24h (`tempo.tempo.retention`).

## Prerequisites

- Kubernetes `1.32+` (required by `mimir-distributed` 6.1 and newer)
- Helm `3.x` or `4.x`
- A StorageClass / persistent volumes suitable for the stateful components
- An Ingress controller if you set `grafana.ingress.enabled=true`
- The object storage credentials Secret, see [Object storage credentials](#object-storage-credentials)
- Grafana admin credentials — see the [Grafana admin credentials](#quick-start-with-a-custom-values-file) section below. The chart works out of the box with Grafana's built-in defaults (`admin` / `admin`), but you should supply real credentials for any non-throwaway deployment.
- When the collector scrapes container logs or host metrics (`logsCollection`, `hostMetrics`), its pods mount host
  paths (`/var/log/pods`, `/`). Namespaces that enforce the Pod Security `baseline` or `restricted` level reject them;
  label the namespace `pod-security.kubernetes.io/enforce=privileged` (or exempt it in your cluster policy).

## Object storage credentials

Mimir and SeaweedFS use the same S3 keys, read from one Secret that you create before installing. Nothing secret is
stored in values, and the keys stay stable across `helm upgrade` and Argo CD syncs.

```bash
kubectl -n lgtm create secret generic lgtm-s3-credentials \
  --from-literal=admin_access_key_id="$(openssl rand -hex 10)" \
  --from-literal=admin_secret_access_key="$(openssl rand -hex 20)" \
  --from-literal=read_access_key_id="$(openssl rand -hex 10)" \
  --from-literal=read_secret_access_key="$(openssl rand -hex 20)"
```

- The `admin_*` keys are the read/write identity used by Mimir.
- The `read_*` keys are a read-only identity created by SeaweedFS (useful for debugging with an S3 client).

The Secret name is set in three places, change all of them if you use another name:
`mimir.global.extraEnvFrom[0].secretRef.name`, `seaweedfs.s3.credentials.admin.existingSecret` and
`seaweedfs.s3.credentials.read.existingSecret`.

## The commands to deploy this chart

This is the most important part: the chart path in this repository is **`./helm`**, not `./helm/qlack-lgtm`.

### Recommended deployment command

From the repository root, after creating the namespace and the [object storage credentials](#object-storage-credentials):

```bash
helm upgrade --install qlack-lgtm ./helm \
  --namespace lgtm \
  --create-namespace
```

This is the recommended command because it works for both first install and later upgrades.

### Minimal install command

If you prefer a plain install and the release does not already exist:

```bash
helm install qlack-lgtm ./helm \
  --namespace lgtm \
  --create-namespace
```

### Validate before deploying

These commands are safe and useful before a real install:

```bash
helm dependency list ./helm
helm lint ./helm
helm template qlack-lgtm ./helm > rendered.yaml
helm upgrade --install qlack-lgtm ./helm \
  --namespace lgtm \
  --create-namespace \
  --dry-run --debug
```

### Deploying with Argo CD

Use the Git repository as the chart source (`path: helm`, `targetRevision: <tag>`) and your values file as a second
source. Argo CD renders the chart with `helm template`, so:

- The Mimir buckets are created by a regular Job (`qlack-lgtm-create-buckets-<chart version>`), not by a hook, so
  the first sync does not wait on itself.
- `helm test` hooks (Mimir smoke test, Grafana test) are not run.
- Create the Secrets referenced by the values before the first sync.

## Dependencies and repositories

All dependency charts are vendored under [`helm/charts/`](./helm/charts) together with [`helm/Chart.lock`](./helm/Chart.lock),
so you can deploy directly from `./helm` without network access to the chart repositories.

| Dependency | Repository |
|---|---|
| `opentelemetry-collector` | `https://open-telemetry.github.io/opentelemetry-helm-charts` |
| `loki`, `tempo`, `grafana` | `oci://ghcr.io/grafana-community/helm-charts` |
| `mimir-distributed` | `https://grafana.github.io/helm-charts` (moves to `grafana-community` after 6.3.0) |
| `seaweedfs` | `https://seaweedfs.github.io/seaweedfs/helm` |

To refresh the vendored archives after changing a version in `Chart.yaml`:

```bash
helm repo add open-telemetry https://open-telemetry.github.io/opentelemetry-helm-charts
helm repo add grafana https://grafana.github.io/helm-charts
helm repo add seaweedfs https://seaweedfs.github.io/seaweedfs/helm
helm repo update
helm dependency update ./helm
```

`helm dependency build ./helm` rebuilds `helm/charts/` exactly from `Chart.lock`.

## Quick start with a custom values file

By default, the chart sets `adminUser: admin` and `adminPassword: admin` for easy first-time access. 
This is suitable for quick evaluation only. For any shared or long-lived deployment, configure your own Grafana admin credentials using one of the options below.

### Option A: use an existing Kubernetes Secret for Grafana admin credentials

Example `values.override.yaml`:

```yaml
grafana:
  ingress:
    enabled: true
    hosts:
      - grafana.example.com
    tls:
      - hosts:
          - grafana.example.com
  admin:
    existingSecret: grafana-admin
    userKey: admin-user
    passwordKey: admin-password

global:
  imagePullSecrets:
    - name: my-registry-secret
```

Create the secret before installing:

```bash
kubectl -n lgtm create secret generic grafana-admin \
  --from-literal=admin-user=admin \
  --from-literal=admin-password='change-me'
```

### Option B: let this chart create the Grafana admin Secret

Example `values.override.yaml`:

```yaml
grafana:
  ingress:
    enabled: false
  admin:
    create: true
    existingSecret: grafana-admin
    userKey: admin-user
    passwordKey: admin-password
    username: admin
    password: change-me

global:
  imagePullSecrets: []
```

With this option, you do not need to create the secret manually. `existingSecret` (the name of the Secret to create)
and `password` are required when `create: true`.

Then deploy with:

```bash
helm upgrade --install qlack-lgtm ./helm \
  --namespace lgtm \
  --create-namespace \
  -f values.override.yaml
```

## Metrics and logs only (no traces)

To run without Tempo, disable it and give the collector's traces pipeline an exporter that does not need Tempo.
When the collector chart is used as a subchart, setting a pipeline to `null` does not remove it.

```yaml
tempo:
  enabled: false
otelCollector:
  config:
    service:
      pipelines:
        traces:
          receivers: [otlp]
          processors: [memory_limiter, batch]
          exporters: [debug]   # accept and drop traces
```

Grafana's Tempo datasource is removed automatically.

> Grafana reads its provisioned datasources only at startup. After enabling or disabling Loki, Mimir or Tempo on
> an existing installation, restart Grafana: `kubectl -n <namespace> rollout restart deploy/<release>-grafana`.

## Configuring the StorageClass

By default every persistent volume (Loki, Mimir, SeaweedFS, Tempo and Grafana) is
provisioned using each cluster's **default StorageClass**, so no configuration is
required. If you want specific components to use a particular StorageClass, set
the relevant field(s) — for example in a `values.override.yaml`:

```yaml
loki:
  singleBinary:
    persistence:
      storageClass: fast-ssd
mimir:
  ingester:
    persistentVolume:
      storageClass: fast-ssd
  store_gateway:
    persistentVolume:
      storageClass: fast-ssd
  compactor:
    persistentVolume:
      storageClass: fast-ssd
  alertmanager:
    persistentVolume:
      storageClass: fast-ssd
seaweedfs:
  allInOne:
    data:
      storageClass: fast-ssd
tempo:
  persistence:
    storageClassName: fast-ssd
grafana:
  persistence:
    storageClassName: fast-ssd
```

You only need to set the components you care about; any field left unset keeps
using the cluster's default StorageClass. The same fields are also present (as
commented-out examples) in [`helm/values.yaml`](./helm/values.yaml).

## Using an external object store

To store Mimir data in an existing S3-compatible service instead of the bundled SeaweedFS:

```yaml
seaweedfs:
  enabled: false
mimir:
  mimir:
    structuredConfig:
      common:
        storage:
          s3:
            endpoint: s3.example.com
            insecure: false
            # access_key_id / secret_access_key keep reading ${admin_access_key_id} / ${admin_secret_access_key}
            # from the lgtm-s3-credentials Secret
```

Create the buckets `mimir-blocks`, `mimir-ruler` and `mimir-alertmanager` (or change the `bucket_name` values).

## Key configuration defaults

The full configuration lives in [`helm/values.yaml`](./helm/values.yaml). The table below highlights defaults that are especially important when deploying.

| Parameter | Default | Notes |
|---|---|---|
| `global.imagePullSecrets` | `[]` | Set only if your environment uses private registries |
| `otelCollector.enabled` | `true` | Collector is enabled by default |
| `otelCollector.mode` | `daemonset` | One collector pod per node |
| `otelCollector.resources.requests` | `200m` / `512Mi` | Reserved on every node |
| `otelCollector.presets.logsCollection.enabled` | `false` | Pod stdout/stderr scraping is off by default |
| `otelCollector.presets.hostMetrics.enabled` | `false` | Host metrics |
| `otelCollector.presets.kubeletMetrics.enabled` | `false` | Kubelet metrics |
| `otelCollector.presets.clusterMetrics.enabled` | `false` | Cluster metrics |
| `loki.enabled` | `true` | Loki enabled |
| `loki.deploymentMode` | `Monolithic` | Single-binary style deployment |
| `loki.loki.storage.type` | `filesystem` | Local filesystem storage on the Loki volume |
| `mimir.enabled` | `true` | Mimir enabled |
| `mimir.mimir.structuredConfig.common.storage.backend` | `s3` | Object storage shared by all Mimir components |
| `mimir.mimir.structuredConfig.common.storage.s3.endpoint` | `seaweedfs-all-in-one:8333` | The bundled SeaweedFS |
| `seaweedfs.enabled` | `true` | Bundled S3-compatible object store for Mimir |
| `seaweedfs.allInOne.data.size` | `20Gi` | Holds all Mimir blocks |
| `seaweedfsBuckets` | `[mimir-blocks, mimir-ruler, mimir-alertmanager]` | Created by the Job `qlack-lgtm-create-buckets-<version>` |
| `tempo.enabled` | `true` | Tempo enabled |
| `tempo.tempo.storage.trace.backend` | `local` | Local trace storage |
| `tempo.tempo.metricsGenerator.enabled` | `true` | Tempo generates span metrics and service graph metrics |
| `grafana.enabled` | `true` | Grafana enabled |
| `grafana.ingress.enabled` | `false` | Enable and set your own ingress host/TLS values if needed |
| `grafana.ingress.hosts[0]` | `grafana.example.com` | Example host used when ingress is enabled |
| `grafana.persistence.enabled` | `true` | Grafana state is stored on a PVC |
| `grafana.admin.create` | `false` | When true, this chart creates the Grafana admin secret |
| `grafana.admin.existingSecret` | `""` | Leave empty to use `adminUser`/`adminPassword`; set to a Secret name to use your own |
| `grafana.admin.userKey` | `admin-user` | Username key inside the secret |
| `grafana.admin.passwordKey` | `admin-password` | Password key inside the secret |
| `grafana.grafana.ini.dashboards.default_home_dashboard_path` | `/var/lib/grafana/dashboards/qlack/qlack-overview.json` | Built-in dashboard is the Grafana home page |
| `qlackDashboard.enabled` | `true` | Ships the built-in dashboard; when `false`, also remove the home dashboard path above |

## Accessing Grafana after deployment

### Option 1: Use the configured Ingress

If you enable ingress, point DNS for your chosen hostname to your ingress controller and open Grafana there.

### Option 2: Port-forward Grafana

If you disable ingress, or just want quick local access:

```bash
kubectl -n lgtm port-forward svc/qlack-lgtm-grafana 8080:80
```

Then open:

```text
http://localhost:8080
```

## Login

### Scenario 1: Minimal installation

If you installed the chart without configuring a custom Grafana admin Secret, use the default credentials:

- **User:** `admin`
- **Password:** `admin`

> ⚠️ On first login Grafana will prompt you to change the password. Use the new password for all subsequent logins.

### Scenario 2: Custom Grafana admin Secret

If you configured `grafana.admin.existingSecret`, use the credentials stored in that Secret.

If you also set `grafana.admin.create: true`, this chart creates the Secret using:

- `grafana.admin.username`
- `grafana.admin.password`

> Grafana stores the admin password in its database (on the persistent volume) at first start. Changing
> `adminPassword` or the Secret later does not change the password of an existing installation.

## After login

In Grafana you can:

- Open the default **QLACK** dashboard
- Use **Explore** with:
  - **Loki** for logs
  - **Prometheus** for metrics stored in Mimir
  - **Tempo** for traces

## Notes about telemetry ingestion

- Applications should send OTLP telemetry to the OpenTelemetry Collector on:
  - `4317` for OTLP/gRPC
  - `4318` for OTLP/HTTP
- The built-in dashboard expects:
  - traces in Tempo
  - Tempo metrics-generator metrics in Mimir
  - logs in Loki labeled appropriately
- Because container log scraping is disabled by default, log panels will stay empty unless:
  - your applications send logs via OTLP, or
  - you change the collector configuration to enable Kubernetes/container log collection
- Collector component names follow the current Collector naming (`otlp_http`, `k8s_attributes`, `file_log`,
  `kubelet_stats`, `host_metrics`). The collector chart still rewrites the old names (`otlphttp`, `filelog`, ...),
  but use the new names in your values.

## Troubleshooting

### Grafana `initChownData` init container failure

When Grafana persistence is enabled, the upstream Grafana Helm chart may run an
`init-chown-data` init container before starting Grafana. This init container tries to
recursively change the ownership of `/var/lib/grafana` so that the main Grafana container
can write to the persistent volume.

On some storage backends, especially pre-provisioned volumes, NFS-backed volumes, or volumes
with restrictive ownership settings, this ownership change may fail with errors such as
`permission denied`, `operation not permitted`, or `read-only file system`.

If the Grafana pod fails during the `init-chown-data` step and the volume is already writable
by the Grafana container user, you can disable the init container:

```yaml
grafana:

  initChownData:
    enabled: false
```

### Mimir gateway cannot resolve upstreams (RKE2 / non kube-dns clusters)

The Mimir and Loki nginx gateways resolve upstream services through the cluster DNS Service named in
`<chart>.global.dnsService` (default `kube-dns` in `kube-system`). RKE2 clusters name it differently:

```yaml
loki:
  global:
    dnsService: rke2-coredns-rke2-coredns
mimir:
  global:
    dnsService: rke2-coredns-rke2-coredns
```

### Mimir pods fail with S3 authentication or "bucket does not exist" errors

- Check that the Secret `lgtm-s3-credentials` exists in the release namespace before the pods start
  (Mimir reads it as environment variables at container start).
- The buckets are created by the Job `qlack-lgtm-create-buckets-<chart version>`, which runs with the release
  (`kubectl -n lgtm logs job/qlack-lgtm-create-buckets-0-1-0`). Mimir pods that use object storage restart until it
  has finished; that is expected during the first minutes of an install.

## Upgrading from 0.0.x

0.1.0 changes the Mimir storage backend and upgrades every dependency by one or more major versions. See
[CHANGELOG.md](./CHANGELOG.md) for the full list. In short:

- Create the [object storage credentials](#object-storage-credentials) Secret before upgrading.
- Mimir data written by 0.0.x (filesystem backend on each component's volume) is not migrated. Recent data held by
  the ingester is uploaded to the new bucket; older blocks are not readable after the upgrade.
- If your values override collector exporters such as `otlphttp/loki`, rename them to `otlp_http/loki`.
- If your values set `grafana.datasources` or `grafana.extraInitContainers` only to drop Tempo, remove them: the chart
  now provisions datasources for the enabled backends only and no longer runs a wait-for-backends init container.
- `grafana.dashboards.qlackOverview.enabled` is replaced by `qlackDashboard.enabled`.

## Uninstall

```bash
helm uninstall qlack-lgtm -n lgtm
```

Persistent volume claims of StatefulSets (Loki, Mimir, Tempo) are kept; delete them to remove the data.
The Grafana and SeaweedFS PVCs are part of the release and are **deleted with it** (SeaweedFS holds all Mimir
blocks). To keep them, back them up first or set the reclaim policy of their PersistentVolumes to `Retain`.

## Maintainer

- European Dynamics SA: https://www.eurodyn.com
