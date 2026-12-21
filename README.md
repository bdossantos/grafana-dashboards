# Grafana dashboards

A collection of Grafana dashboards backed by [Prometheus](https://prometheus.io/) data sources.

## Dashboards

| Dashboard | Description |
| --- | --- |
| [BIND](prometheus/bind.json) | ISC BIND 9 DNS server metrics via the Prometheus bind exporter |
| [CoreDNS](prometheus/coredns.json) | CoreDNS server metrics via the built-in Prometheus plugin |
| [HAProxy](prometheus/haproxy-2-full.json) | HAProxy metrics via the Prometheus exporter (HAProxy 2.x) |
| [Loki / Bloom Build](prometheus/loki-bloom-build.json) | Grafana Loki bloom filter build metrics |
| [Loki / Bloom Gateway](prometheus/loki-bloom-gateway.json) | Grafana Loki bloom gateway metrics |
| [Loki / Chunks](prometheus/loki-chunks.json) | Grafana Loki chunk and ingester flush metrics |
| [Loki / Deletion](prometheus/loki-deletion.json) | Grafana Loki log deletion request metrics |
| [Loki / Logs](prometheus/loki-logs.json) | Grafana Loki component logs and runtime metrics |
| [Loki / Object Store Thanos](prometheus/loki-thanos-object-storage.json) | Grafana Loki Thanos object store metrics |
| [Loki / Operational](prometheus/loki-operational.json) | Grafana Loki operational overview |
| [Loki / Reads](prometheus/loki-reads.json) | Grafana Loki reads path overview |
| [Loki / Reads Resources](prometheus/loki-reads-resources.json) | Grafana Loki reads path resource usage |
| [Loki / Recording Rules](prometheus/loki-mixin-recording-rules.json) | Grafana Loki Ruler recording rules and remote-write metrics |
| [Loki / Retention](prometheus/loki-retention.json) | Grafana Loki retention and compaction metrics |
| [Loki / Writes](prometheus/loki-writes.json) | Grafana Loki writes path overview |
| [Loki / Writes Resources](prometheus/loki-writes-resources.json) | Grafana Loki writes path resource usage |
| [Mimir / Alertmanager](prometheus/mimir-alertmanager.json) | Grafana Mimir Alertmanager overview |
| [Mimir / Alertmanager Resources](prometheus/mimir-alertmanager-resources.json) | Grafana Mimir Alertmanager resource usage |
| [Mimir / Compactor](prometheus/mimir-compactor.json) | Grafana Mimir Compactor overview |
| [Mimir / Compactor Resources](prometheus/mimir-compactor-resources.json) | Grafana Mimir Compactor resource usage |
| [Mimir / Config](prometheus/mimir-config.json) | Grafana Mimir configuration |
| [Mimir / Object Store](prometheus/mimir-object-store.json) | Grafana Mimir object store metrics |
| [Mimir / Overrides](prometheus/mimir-overrides.json) | Grafana Mimir per-tenant overrides |
| [Mimir / Overview](prometheus/mimir-overview.json) | Grafana Mimir high-level overview |
| [Mimir / Overview Networking](prometheus/mimir-overview-networking.json) | Grafana Mimir overview networking |
| [Mimir / Overview Resources](prometheus/mimir-overview-resources.json) | Grafana Mimir overview resource usage |
| [Mimir / Queries](prometheus/mimir-queries.json) | Grafana Mimir query path metrics |
| [Mimir / Reads](prometheus/mimir-reads.json) | Grafana Mimir reads path overview |
| [Mimir / Reads Networking](prometheus/mimir-reads-networking.json) | Grafana Mimir reads path networking |
| [Mimir / Reads Resources](prometheus/mimir-reads-resources.json) | Grafana Mimir reads path resource usage |
| [Mimir / Remote Ruler Reads](prometheus/mimir-remote-ruler-reads.json) | Grafana Mimir remote ruler reads |
| [Mimir / Remote Ruler Reads Networking](prometheus/mimir-remote-ruler-reads-networking.json) | Grafana Mimir remote ruler reads networking |
| [Mimir / Remote Ruler Reads Resources](prometheus/mimir-remote-ruler-reads-resources.json) | Grafana Mimir remote ruler reads resource usage |
| [Mimir / Rollout Progress](prometheus/mimir-rollout-progress.json) | Grafana Mimir rollout progress |
| [Mimir / Ruler](prometheus/mimir-ruler.json) | Grafana Mimir Ruler metrics |
| [Mimir / Scaling](prometheus/mimir-scaling.json) | Grafana Mimir scaling recommendations |
| [Mimir / Slow Queries](prometheus/mimir-slow-queries.json) | Grafana Mimir slow query analysis |
| [Mimir / Tenants](prometheus/mimir-tenants.json) | Grafana Mimir per-tenant metrics |
| [Mimir / Top Tenants](prometheus/mimir-top-tenants.json) | Grafana Mimir top tenants by usage |
| [Mimir / Writes](prometheus/mimir-writes.json) | Grafana Mimir writes path overview |
| [Mimir / Writes Networking](prometheus/mimir-writes-networking.json) | Grafana Mimir writes path networking |
| [Mimir / Writes Resources](prometheus/mimir-writes-resources.json) | Grafana Mimir writes path resource usage |
| [Memcached](prometheus/memcached.json) | Memcached metrics via the Prometheus memcached exporter |
| [MySQL](prometheus/mysql-overview.json) | MySQL server metrics via the Prometheus mysqld exporter |
| [Node Exporter Full](prometheus/node-exporter-full.json) | Comprehensive host metrics via the Prometheus node exporter |
| [Redis](prometheus/redis.json) | Redis metrics via the Prometheus Redis Exporter 1.x |
| [Storage Health](prometheus/storage-health.json) | Fleet NVMe / SSD / HDD health via the node exporter textfile collector |
| [Thumbor](prometheus/thumbor.json) | Thumbor image service metrics via Prometheus |

## Usage

1. In Grafana, go to **Dashboards → Import**.
2. Click **Upload JSON file** and select the desired `.json` file from the `prometheus/` directory, or paste the raw JSON content.
3. Select the Prometheus data source and click **Import**.

### BIND

The BIND dashboard uses metrics from [`prometheus-community/bind_exporter`](https://github.com/prometheus-community/bind_exporter).
Enable BIND's `statistics-channels` endpoint in `named.conf`, point `bind_exporter` at it (default `--bind.stats-url=http://localhost:8053/`, `--bind.stats-groups=server,view`), and scrape `bind_exporter` (default port `9119`) with Prometheus.

Select **Prometheus**, then use the multi-select **Job** and **Instance** filters for a fleet or individual servers. **View** filters resolver, cache, and zone panels only.

- `bind_resolver_query_duration_seconds` exports BIND's fixed `QryRTT` buckets (`10ms`, `100ms`, `500ms`, `800ms`, `1600ms`, `+Inf`) and sets `_sum` to `NaN`; latency panels compute quantiles exclusively via `histogram_quantile()` on `_bucket`.
- `bind_recursive_clients` and `bind_zone_serial` are emitted as `CounterValue` by `bind_exporter` even though they represent point-in-time counts and SOA serials; neither is queried with `rate()`. Zone serial drift uses RFC 1982 32-bit modular arithmetic across selected instances (undefined / `-` if active serials span `2^31` or more).
- `bind_process_*` panels require `--bind.pid-file` (default `/run/named/named.pid`) pointing to a readable PID file on Linux.
- `bind_response_rcodes_total`, `bind_response_policy_zone_rewrites_total` (`v0.8.0+`), and `bind_zone_serial` depend on exporter build and BIND configuration; panels show `No data` when absent.
- Legacy task manager metrics (`bind_tasks_running`, `bind_worker_threads`) are disabled by default in `bind_exporter >= v0.8.0` and removed in BIND 9.18+, so they are placed in the collapsed **Exporter & Legacy Task Manager** row.

### CoreDNS

The CoreDNS dashboard uses metrics from CoreDNS's built-in [`prometheus` plugin](https://coredns.io/plugins/metrics/).
Enable `prometheus :9153` in your `Corefile` and scrape `:9153/metrics` with Prometheus.

Select **Prometheus**, then use the multi-select **Job** and **Instance** filters for a fleet or individual servers. **Server** filters server-block metrics (`coredns_dns_*`, `coredns_cache_*`, `coredns_plugin_enabled`, `coredns_acl_*`, and `coredns_dnssec_*`); **Zone** filters `coredns_dns_*`, `coredns_plugin_enabled`, and zone-labeled `acl` panels only.

- CoreDNS exposes metrics in-process without a dedicated `coredns_up` metric, so scrape health uses Prometheus `up` scoped to targets that emitted `coredns_build_info` within the selected time range (`$__range`). Targets down longer than the selected time range are not counted in **Instances Down**; widen the time range or alert directly on `up`. All `process_*` and `go_*` runtime panels are scoped to active `coredns_build_info` targets so shared jobs or `Job = All` never pull in unrelated exporters.
- `coredns_cache_*` emits a joined plural `zones` label rather than a per-query `zone` label, so cache panels filter by **Job**, **Instance**, and **Server** only (never **Zone**) to avoid dropping multi-zone cache blocks.
- Forwarding and cache queries target CoreDNS `>= 1.11` (`coredns_proxy_*{proxy_name="forward"}`, `coredns_cache_requests_total`, `coredns_cache_entries`) with automatic per-target PromQL fallbacks for pre-1.11 releases (`coredns_forward_*`, `coredns_cache_misses_total`, `coredns_cache_size`). The `plugin` label on `coredns_dns_responses_total` requires CoreDNS `>= 1.8`.
- Plugin panels (`cache`, `forward`, `health`, `reload`, and the collapsed **Optional Plugins: ACL & DNSSEC** and **Optional Plugins: Hosts** rows) depend on the corresponding Corefile plugins being enabled and show `No data` when absent. `coredns_acl_allowed_requests_total` has no `zone` label, and `go_gc_duration_seconds` is exported as a Prometheus Summary (`0.5` / `0.75` / `1` quantiles) rather than a histogram.

### Storage Health

The Storage Health dashboard uses metrics from [`nvme_metrics.sh`](https://github.com/bdossantos/prometheus-alert-rules/blob/master/textfile-collector/nvme_metrics.sh) and [`smartmon.sh`](https://github.com/bdossantos/prometheus-alert-rules/blob/master/textfile-collector/smartmon.sh).
Schedule the appropriate scripts on each server, write their output atomically to `.prom` files in node exporter's configured `--collector.textfile.directory`, and scrape node exporter with Prometheus. The NVMe script requires root, `nvme-cli` and `jq`; the SMART script requires `smartctl` and permission to access the drives. Either collector can be used alone; panels for the other collector will have no data.

Select **Prometheus**, then use the multi-select **Job** and **Instance** filters for a fleet or individual hosts. **NVMe device** filters the NVMe collector's `device` label (such as `nvme0n1`); **SMART disk** independently filters the SMART collector's `disk` label (such as `/dev/sda`). The dashboard includes fleet counts, per-drive health and identity, temperature, NVMe endurance/spare/media errors, SMART sector errors and SSD lifetime indicators, power-on time, and collector diagnostics.

- NVMe and SMART device counts can overlap: do not sum them. SMART's `type` is a transport (such as `sat` or `scsi`), not an SSD/HDD classification.
- Missing metrics are not treated as healthy or zero. Sleeping/inactive SMART devices may have no health or attribute samples; consult the inactive-device count and collector diagnostics.
- SMART attributes and their encoding vary by vendor, model and transport. SSD lifetime indicators are normalized vendor scores, not universally comparable percentages. Temperature thresholds are illustrative and should be adapted to drive specifications.
- `nvme_critical_warning_total` is a current warning bitmask despite its name, so it is not queried with `rate` or `increase`. NVMe endurance and spare metrics are ratios (`1` = 100%).
- SMART collection age is based on `smartmon_smartctl_run`; compare it with your script schedule. The NVMe script has no run timestamp. Textfile scrape errors cover all textfiles on the selected targets and cannot detect a missing or stale NVMe file; monitor expected file modification times (`node_textfile_mtime_seconds`) and missing targets separately.

## Development

After updating dashboard JSON files, run [Prettier](https://prettier.io/) to keep formatting consistent:

```sh
prettier --write "prometheus/**/*.json"
```

## Resources

* https://github.com/grafana/loki/tree/main/production/loki-mixin-compiled/dashboards
* https://github.com/grafana/mimir/tree/main/operations/mimir-mixin-compiled-baremetal/dashboards
* https://github.com/percona/grafana-dashboards
* https://github.com/rfrail3/grafana-dashboards
* https://github.com/oliver006/redis_exporter/blob/master/contrib/grafana_prometheus_redis_dashboard.json
