# Monitoring

The three Argo CD Applications share the `monitoring` namespace.

| Application | Chart | Resources |
| --- | --- | --- |
| `monitoring` | [Prometheus](prometheus/) | Prometheus, Alertmanager, exporters, and the stack's dashboard ConfigMaps |
| `monitoring-grafana` | [Grafana](grafana/) | Grafana, its existing PVC, Authentik configuration, and data sources |
| `monitoring-loki` | [Loki](loki/) | Loki and Alloy for Kubernetes pod logs |

## Move an existing Grafana installation

Argo CD currently tracks the existing Grafana resources under the `monitoring` Application. The new Application applies the same Kubernetes resource names in the same namespace and updates their Argo CD tracking annotation. Grafana continues to use the PVC `monitoring/kube-prometheus-stack-grafana` and its data.

1. Publish a pause-only change to the existing `monitoring` Application that sets `spec.syncPolicy.automated.enabled: false`. Keep its existing source path and chart in that change. Confirm the pause has reached the live Application and any running sync has finished before publishing the directory split. Record the current Grafana Deployment and PVC UIDs for comparison.
2. Publish the directory split. Confirm the live `monitoring` Application now points at `monitoring/prometheus`, auto-sync is still paused, and `monitoring-grafana` points at `monitoring/grafana`.
3. Review the `monitoring-grafana` diff and run a regular manual sync with Prune and Force unchecked. Verify that its Deployment and PVC retain the recorded UIDs and the tracking annotation starts with `monitoring-grafana:`. Open Grafana and check a Prometheus dashboard. Once Loki has synced, check the Loki data source in Explore.
4. Confirm the `monitoring` Application no longer lists Grafana's Deployment, Service, or PVC for pruning. Restore its automated sync and pruning. Enable automated sync for `monitoring-grafana` when ready.

## Kubernetes pod logs

One Alloy replica streams pod logs across all Kubernetes namespaces through the Kubernetes API. Loki stores logs on a 20 GiB `truenas-iscsi` volume and retains them for seven days. The Loki gateway uses an internal ClusterIP service.

Once Grafana and Loki have synced, select **Loki** in **Grafana → Explore** and run `{namespace="monitoring"}`. Narrow the query with the `pod` and `container` labels.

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

## Upgrading

Update the dependency version in the relevant `Chart.yaml`, review the upstream upgrade notes, then sync the corresponding Application.

Pay special attention to Prometheus Operator CRD changes during upgrades.
