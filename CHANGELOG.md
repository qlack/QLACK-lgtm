# Changelog

All notable changes to this project will be documented in this file.

The format is inspired by [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project currently tracks chart-level release notes for the Helm chart in this repository.

## [0.1.0] - 2026-12-15

### Added
- SeaweedFS (`seaweedfs` 4.58.0, all-in-one mode: one pod, one volume) as the
  S3-compatible object store for Mimir. Buckets `mimir-blocks`, `mimir-ruler`
  and `mimir-alertmanager` are created by the Job `qlack-lgtm-create-buckets-<version>`
  (`seaweedfsBuckets`). It is a regular Job, not the SeaweedFS post-install hook:
  `helm install --wait` and Argo CD run post-install hooks only after every pod is
  Ready, and Mimir cannot become Ready before its buckets exist.
- Template `grafana-provisioning-configmap.yaml`: Grafana datasources and the
  dashboard provider are rendered by this chart and mounted through
  `grafana.extraConfigmapMounts`. Datasources (and the Tempo trace links) are
  provisioned only for the enabled backends, with the same UIDs as before.
- Top-level `qlackDashboard.enabled` to switch the built-in dashboard off.
- `kubeVersion: ">=1.32.0-0"` in `Chart.yaml` (required by `mimir-distributed` 6.1+).
- Collector resource requests (`200m` / `512Mi`).
- `helm/values.no-traces.yaml`: example override for metrics and logs only.

### Changed
- **Mimir storage moved from `filesystem` to S3 (SeaweedFS).** Each Mimir
  component has its own volume, so the filesystem backend never shared blocks
  between ingester, store-gateway and compactor: data older than about 13h could
  not be queried and retention did not run. Blocks, ruler and alertmanager
  storage now use the shared object store (`common.storage` in
  `mimir.mimir.structuredConfig`). Credentials come from the Secret
  `lgtm-s3-credentials`, which must exist before installing.
- Upgraded all dependencies:

  | Chart | 0.0.4 | 0.1.0 | App version |
  |---|---|---|---|
  | `opentelemetry-collector` | 0.158.0 | 0.185.0 | Collector 0.167.0 |
  | `loki` | 16.0.0 | 22.1.1 | Loki 3.7.11 |
  | `mimir-distributed` | 6.0.6 | 6.2.3 | Mimir 3.2.7 |
  | `tempo` | 2.2.0 | 3.2.2 | Tempo 3.1.2 |
  | `grafana` | 12.4.1 | 15.0.0 | Grafana 13.4.0 |
  | `seaweedfs` | - | 4.58.0 | SeaweedFS 4.58 |

- Collector component names follow the current Collector naming:
  `otlphttp/*` exporters are now `otlp_http/*`.
- Every collector pipeline runs `memory_limiter` before `batch`.
- Tempo metrics-generator WAL moved from `/tmp/tempo` to the persistent
  `/var/tempo/metrics`.
- All dependency archives and `Chart.lock` are committed under `helm/charts/`.

### Removed
- Grafana `extraInitContainers` "wait-for-observability-stack": Grafana starts
  without waiting for the backends (it also waited forever on a disabled Tempo).
- `grafana.datasources`, `grafana.dashboardProviders`, `grafana.dashboardsConfigMaps`
  (replaced by the provisioning template above).
- `grafana.dashboards.qlackOverview.enabled` (replaced by `qlackDashboard.enabled`;
  the old key broke the Grafana subchart when set).
- `tempo.tempo.memBallastSizeMbs` (removed from the Tempo chart),
  `mimir.ruler.persistentVolume` (not supported by the Mimir chart),
  `loki.loki.ruler.enable_api`, and the `X-Scope-OrgID` header on the Loki
  datasource (Loki runs single-tenant).

### Fixed
- `grafana.admin.create: true` with an empty `grafana.admin.existingSecret`
  rendered a Secret without a name; it now fails with a clear message.
- Metrics from the collector presets collided in Mimir: kubelet and host
  metrics of different pods/nodes had identical labels (host metrics were
  rejected as out-of-order). Mimir now promotes the `k8s.*` resource attributes
  to labels (`limits.promote_otel_resource_attributes`), and the collector adds
  its node name to metrics without one (`resource/node` processor).
- Tempo `stream_over_http_enabled` is on, as Grafana's Tempo datasource streams
  TraceQL search results.

### Upgrade notes
- Create the `lgtm-s3-credentials` Secret before upgrading (see README
  "Object storage credentials").
- Mimir data from 0.0.x is not migrated: recent data in the ingester is
  uploaded to the new bucket; older blocks become unreadable.
- Rename collector exporters in your overrides (`otlphttp/loki` ->
  `otlp_http/loki`, etc.). Old receiver/processor names (`filelog`,
  `kubeletstats`, `k8sattributes`) are still rewritten by the collector chart,
  but use the new ones (`file_log`, `kubelet_stats`, `k8s_attributes`).
- Remove overrides of `grafana.datasources` or `grafana.extraInitContainers`
  that only existed to drop Tempo.
- Requires Kubernetes 1.32 or newer.

## [0.0.4] - 2026-06-09

### Changed
- Changed the default Grafana admin credential handling in `helm/values.yaml` to
  ship with inline `adminUser: admin` / `adminPassword: admin` defaults for easy
  first-time access, with `grafana.admin.existingSecret` now defaulting to `""`
  so the inline credentials are used unless an existing Secret is supplied.
- Disabled the OpenTelemetry Collector Kubernetes and node metrics presets by
  default in `helm/values.yaml`, setting `hostMetrics`, `kubeletMetrics`, and
  `clusterMetrics` to `enabled: false`, and documented how to re-enable each.

### Documentation
- Updated `README.md` to clarify the new default settings:
  - Grafana admin credentials now default to `admin` / `admin`, with guidance to
    supply a real Kubernetes Secret (Option A) or a chart-managed Secret
    (Option B) for any non-throwaway deployment.
  - OpenTelemetry Collector host, kubelet, and cluster metrics collection is
    documented as disabled by default, with instructions on how to enable it.
  - Reworked the login section into minimal-install and custom-Secret scenarios.
  - Updated the configuration reference table to match the new defaults
    (`hostMetrics`/`kubeletMetrics`/`clusterMetrics` off and an empty
    `grafana.admin.existingSecret`).
- Added a `Troubleshooting` section to `README.md` describing the Grafana
  `initChownData` init container failure and how to work around it via
  `grafana.initChownData.enabled: false`.

## [0.0.3] - 2026-06-05

### Added
- Added a new "Recent application logs (all)" panel to the provisioned
  `QLACK OTEL-LGTM Observability Overview` dashboard, showing the full Loki log
  stream of all severities for the selected log service, namespace, and pod
  filters to provide context around the errors surfaced in the existing
  "Recent application errors" panel.

### Changed
- Refocused the dashboard's resource usage section (renamed to "OTEL-LGTM pod
  usage and overall node usage"):
  - The pod CPU and memory panels are now filtered to OTEL-LGTM-related
    components (OpenTelemetry Collector, Grafana, Loki, Mimir, and Tempo) and
    grouped by the `instance` label.
  - The node CPU and memory panels are clarified as overall per-node usage
    across all workloads, not OTEL-LGTM-specific.

## [0.0.2] - 2026-06-04

### Added
- Added optional per-component StorageClass configuration for all persistent
  volumes (Loki, Mimir ingester/store-gateway/compactor/ruler/alertmanager,
  Tempo, and Grafana). Each persistence section exposes a commented-out
  `storageClass`/`storageClassName` field that defaults to the cluster's default
  StorageClass and can be set to override it when desired.

### Documentation
- Documented optional StorageClass configuration in `README.md`.

## [0.0.1] - 2026-06-03

Initial release of the `qlack-lgtm` Helm chart, which installs the QLACK LGTM observability stack (OpenTelemetry Collector, Grafana Loki, Grafana Mimir, Grafana Tempo, and Grafana).

### Added
- Bundled the following Grafana stack dependency versions:
  - `opentelemetry-collector` `0.158.0`,
  - `tempo` `2.2.0`,
  - `grafana` `12.4.1`.
- Sourced the `tempo` and `grafana` dependencies from the `oci://ghcr.io/grafana-community/helm-charts` OCI registry.
- Added a built-in optional Helm-managed Grafana admin secret template via `grafana.admin.create`, while preserving support for externally managed secrets through `grafana.admin.existingSecret`.
- Added persistent Grafana storage defaults so Grafana state, including admin password changes and dashboard state, survives pod recreation.
- Added expanded Tempo TraceQL troubleshooting coverage in the provisioned Grafana dashboard, including:
  - trace drilldown panels,
  - root-cause hint panels,
  - slow/error trace views,
  - HTTP 5xx trace views,
  - downstream/client span views,
  - exception and large-trace discovery panels.

### Changed
- Updated the provisioned `QLACK OTEL-LGTM Observability Overview` dashboard layout:
  - removed OTEL-LGTM stack pod CPU and memory panels,
  - removed runtime stat summary panels for observed pods, node CPU used, node memory used, and stack restarts in range,
  - repositioned the `Kubernetes and OTEL-LGTM stack runtime` section so it appears above `Operational notes`,
  - tightened downstream panel positioning to eliminate empty dashboard space.
- Switched Grafana admin credential handling away from inline default password values and onto secret-based configuration.
- Sanitized public chart defaults in `helm/values.yaml` for GitHub/public use:
  - removed private-registry-specific pull secret assumptions,
  - replaced cluster-specific resolver defaults with generic Kubernetes defaults,
  - disabled Grafana ingress by default,
  - replaced organization-specific ingress host values with generic examples.

### Documentation
- Reworked `README.md` to document the correct chart path (`./helm`) and recommended install/upgrade flow.
- Clarified when `helm dependency build ./helm` is needed and when vendored dependencies are sufficient.
- Updated deployment examples to use namespace `lgtm`.
- Documented both Grafana admin credential modes:
  - externally created Kubernetes secret, and
  - optional chart-managed secret creation.
- Updated README defaults and prerequisites to match the current public-safe values file.

### Operational Notes
- The chart version for this release is `0.0.1`.
- Default Grafana ingress is now disabled and must be explicitly enabled with user-provided host/TLS settings.
- Default image pull secret lists are empty; private-registry credentials must be supplied by the user when needed.

