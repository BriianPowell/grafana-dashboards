# grafana-dashboards

Grafana dashboards for the k3s homelab ([k3s-collective](https://github.com/BriianPowell/k3s-collective)).

## Log dashboards (`dashboards/logs/`)

Panels query Loki with **Kubernetes labels**, aligned with Alloy in `apps/monitoring/alloy/config.yaml`:

```logql
{namespace="media", pod=~"deluge.*"}
```

Legacy selectors used `job="loki.source.kubernetes.<component>"`; those no longer match after the Alloy allowlist refactor.

Each log dashboard has the same layout: a log-volume chart by `detected_level`, an errors-and-warnings panel, then one logs panel per component. The `search` box (case-insensitive regex) and `level` filter apply to every panel, and dashboards refresh every 30s.

### Provisioned in Grafana

Wired from `apps/monitoring/grafana/helm-release.yaml` sidecar URLs:

- **App Logs** — adguard, atuin, home-assistant, keycloak, nextcloud, ntfy
- **Infra Logs** — cert-manager, cloudnative-pg, crowdsec, flux-system, kube-system, renovate, traefik
- **Media Logs** — *arr, deluge, plex, etc.

**Not provisioned** (no Alloy log shipping): `dashboards/logs/games/`, `dashboards/logs/monitoring/`, error-pages, nvidia, reflector, reloader. JSON files remain for reference or if collection is re-enabled.

## System dashboards (`dashboards/system/`)

Prometheus-backed, all provisioned in the **System** folder. Most are upstream exports, trimmed and pointed at the pinned datasource:

| Dashboard | Source |
| --- | --- |
| `alloy/` | Written here: log shipping to Loki, dropped lines, latency, memory (Loki's own metrics are not scraped) |
| `apiserver/` | [Grafana 15761](https://grafana.com/grafana/dashboards/15761) (dotdc), `cluster` label removed |
| `adguard/` | [henrywhitaker3/adguard-exporter](https://github.com/henrywhitaker3/adguard-exporter) |
| `cert-manager/` | [Grafana 20842](https://grafana.com/grafana/dashboards/20842), `cluster` label and ACME panels removed |
| `cloudnative-pg/` | [Grafana 20417](https://grafana.com/grafana/dashboards/20417) |
| `coredns/` | [Grafana 15762](https://grafana.com/grafana/dashboards/15762) (dotdc), `cluster` label removed |
| `crowdsec/` | [crowdsecurity/grafana-dashboards](https://github.com/crowdsecurity/grafana-dashboards) (v5 overview) |
| `deluge/` | [Grafana 17748](https://grafana.com/grafana/dashboards/17748) |
| `etcd/` | [Grafana 21473](https://grafana.com/grafana/dashboards/21473), `[1m]` windows widened for the 60s scrape |
| `exportarr/` | [onedr0p/exportarr](https://github.com/onedr0p/exportarr) `dashboard2.json`, SABnzbd row removed |
| `flux/` | Flux cluster and control-plane stats (datasource variable `${DS_PROMETHEUS}`) |
| `grafana/` | [Grafana 3590](https://grafana.com/grafana/dashboards/3590) (Grafana Internals), `grafana_build_info` and `pod` labels |
| `home-assistant/` | Written here from the `hass_*` metrics: availability, state-change noise, power, energy, batteries |
| `k3s/` | Container panels rewritten for containerd cAdvisor labels |
| `keycloak/` | Written here from the `keycloak_*` Quarkus metrics (the community dashboards use older WildFly names) |
| `loki/` | Written here from Loki's own `loki_*` metrics (ingest, push and query latency, discarded samples, streams, retention) |
| `node-exporter/` | [Grafana 1860](https://grafana.com/grafana/dashboards/1860) (Node Exporter Full) |
| `nextcloud/` | [Grafana 11033](https://grafana.com/grafana/dashboards/11033) |
| `ntfy/` | ntfy server metrics |
| `oauth2-proxy/` | Written here (no community dashboard covers the Prometheus metrics): status codes, denials, latency |
| `plex/` | [Grafana 17891](https://grafana.com/grafana/dashboards/17891), download panels removed (metric not exported) |
| `prometheus/` | [Grafana 3662](https://grafana.com/grafana/dashboards/3662) (Prometheus 2.0 Overview) |
| `seerr/` | Written here from `overseerr_*`; per-user panels left out (the metric carries email addresses) |
| `smartctl/` | [Grafana 22604](https://grafana.com/grafana/dashboards/22604) |
| `tautulli/` | Written here from `tautulli_*`: streams, transcodes, bandwidth |
| `traefik/` | [Grafana 17347](https://grafana.com/grafana/dashboards/17347) |
| `zfs/` | [Grafana 24987](https://grafana.com/grafana/dashboards/24987) (ZFS / Overview), SMART panels removed (smartctl's `instance` is a pod IP) |

Prometheus scrapes most targets every 60s, but exporters that poll an app API on each scrape (exportarr, Plex, Tautulli, Seerr, Keycloak, Home Assistant, …) run at 4m. A rate window needs two samples, so use `$__rate_interval` rather than fixed `[1m]`/`[5m]` windows, and set a panel min interval of `8m` on dashboards for 4m targets (as `exportarr/`, `keycloak/` and others do; the 8m interval gives a 9m rate window).

## Workflow

Grafana downloads each provisioned dashboard from its raw GitHub URL on `main`, so merging to `main` deploys it. To add or change a dashboard:

1. Edit or export it from Grafana, remove the top-level `id` and `uid`, and point Loki panels at the pinned datasource uid `P8E80F9AEF21F6940`.
2. Run `pre-commit run --all-files`. `scripts/check-dashboards.py` checks the format (`json.dumps(indent=2)`), uids, Loki selectors and datasource; it reports problems and never rewrites files.
3. For a new or renamed dashboard, add or update its URL in `apps/monitoring/grafana/helm-release.yaml` in [k3s-collective](https://github.com/BriianPowell/k3s-collective).
4. Open a pull request; the `pre-commit` check must pass before merging.
