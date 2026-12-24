# Monitoring

The three Argo CD Applications belong to the `monitoring` project and share the `monitoring` namespace.

| Application | Chart | Resources |
| --- | --- | --- |
| `prometheus` | [Prometheus](prometheus/) | Prometheus, Alertmanager, exporters, and the stack's dashboard ConfigMaps |
| `grafana` | [Grafana](grafana/) | Grafana, its existing PVC, Authentik configuration, and data sources |
| `loki` | [Loki](loki/) | Loki and Alloy for Kubernetes pod logs |

## Moving Argo CD Applications

Keep the existing Helm release names when moving live resources between Argo CD Applications. Pause automatic sync on the old Applications and sync the replacements with pruning and force disabled. Verify that storage claims retain their UIDs and that the replacement Applications track the resources. Remove the old Application records with non-cascading deletion after the handoff.

## Kubernetes pod logs

One Alloy replica streams pod logs across all Kubernetes namespaces through the Kubernetes API. Loki stores logs on a 20 GiB `truenas-iscsi` volume and retains them for seven days. The Loki gateway uses an internal ClusterIP service.

Sync the `loki` Application manually to start collecting logs. Then select **Loki** in **Grafana → Explore** and run `{namespace="monitoring"}`. Narrow the query with the `pod` and `container` labels.

## Docker logs from the LAN

The `loki-gateway-lan` LoadBalancer at `192.168.86.3:80` exposes the Loki gateway over HTTP, with an allowed source range of `192.168.86.0/24`. It gives clients in that range access to the gateway API without credentials, including the read and write endpoints. Grafana and in-cluster Alloy use the `loki-gateway` ClusterIP service.

## Grafana OIDC

Grafana is exposed at `https://grafana.albinmedoc.se` and uses Authentik through Grafana's native Generic OAuth support.

Create an Authentik OAuth2/OpenID provider with this redirect URI:

```text
https://grafana.albinmedoc.se/login/generic_oauth
```

The non-secret Grafana OIDC settings live in `grafana/templates/grafana-configmap.yaml`. Use `grafana/templates/grafana-secrets.yaml.example` as the plaintext template for Grafana admin credentials and OAuth credentials, then commit only the generated SealedSecret under `monitoring/grafana/templates/`. The chart `.helmignore` excludes example and plaintext secret files from Helm rendering.

The sealed secret must contain these keys:

- `GF_SECURITY_ADMIN_USER`
- `GF_SECURITY_ADMIN_PASSWORD`
- `GF_AUTH_GENERIC_OAUTH_CLIENT_ID`
- `GF_AUTH_GENERIC_OAUTH_CLIENT_SECRET`

```bash
cp monitoring/grafana/templates/grafana-secrets.yaml.example monitoring/grafana/templates/grafana-secrets.yaml
kubeseal -f monitoring/grafana/templates/grafana-secrets.yaml -w monitoring/grafana/templates/grafana-sealed-secrets.yaml -o yaml
```

The Grafana role mapping expects this Authentik group name:

- `Grafana Admin` -> `GrafanaAdmin`
- all other authenticated users -> `Viewer`

## Plex Exporter

The Plex Media Server exporter scrapes the Plex server at `http://192.168.86.122:32400` and exposes Prometheus metrics on port `9594`.

Create and seal the Plex token secret before syncing the exporter:

```bash
cp monitoring/prometheus/templates/exporters/plex-media-server-exporter/plex-media-server-exporter-secrets.yaml.example \
  monitoring/prometheus/templates/exporters/plex-media-server-exporter/plex-media-server-exporter-secrets.yaml
kubeseal -f monitoring/prometheus/templates/exporters/plex-media-server-exporter/plex-media-server-exporter-secrets.yaml \
  -w monitoring/prometheus/templates/exporters/plex-media-server-exporter/plex-media-server-exporter-sealed-secrets.yaml \
  -o yaml
```

## Homelab alerts

The Prometheus chart defines homelab-specific alerts in `prometheus/templates/homelab-critical-alerts.yaml`.

The alert set covers:

- Plex availability through the Plex exporter and a direct blackbox probe of `/identity`.
- Large Plex library item-count drops, which can indicate unavailable media mounts during a scan.
- Proxmox storage usage and 24-hour fill forecasts.
- Plex and `docker-arr` root filesystem usage through the Glances APIs and JSON exporter.
- Velero backup status, backup-location availability, and stale daily, weekly, or monthly schedules.
- Proxmox backup-job coverage for TrueNAS, Plex, `docker-arr`, and `docker-arr-media`.
- `docker-arr`, `docker-arr-media`, Scraparr, Sonarr, Radarr, and Prowlarr availability.

Custom warning alerts use `notification: telegram`. This keeps the default kube-prometheus warning set quiet while still forwarding selected warnings. The built-in Kubernetes persistent-volume filling alerts are also forwarded. Critical alerts continue to use the global critical route.

Bazarr is excluded from the arr availability rule because the current Scraparr target reports the configured Bazarr instances as disabled. Add it to the rule when Bazarr is intentionally restored.

The direct Plex probe and Plex library-count alert do not prove that every NFS path is readable. A path-level sentinel probe requires a host-side metric or Glances folder configuration on the Plex VM.

## Upgrading

Update the dependency version in the relevant `Chart.yaml`, review the upstream upgrade notes, then sync the corresponding Application.

Pay special attention to Prometheus Operator CRD changes during upgrades.
