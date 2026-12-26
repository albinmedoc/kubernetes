# Cloudflare Tunnel

Runs two `cloudflared` connectors in Kubernetes and forwards Cloudflare Tunnel traffic to a dedicated, cluster-internal Traefik entrypoint.

## Traffic path

```text
Cloudflare edge
  -> cloudflared Deployment (namespace: cloudflared)
  -> traefik.traefik.svc.cluster.local:80
  -> Traefik entrypoint cloudflare (:445)
  -> IngressRoute using entryPoints: [cloudflare]
```

The `cloudflare` entrypoint is exposed on port 80 of the existing internal `traefik` ClusterIP Service. It is not exposed by the LAN LoadBalancer or the Tailscale Service. Port 8080 on the same internal Service remains Traefik's dashboard/API entrypoint and must not be used as the tunnel origin.

## Tunnel configuration

Create a remotely managed tunnel dedicated to Kubernetes. Do not reuse the Docker tunnel unless every configured origin is reachable from both connector locations; Cloudflare may send requests to either connector.

Configure each public hostname to use this origin service:

```text
http://traefik.traefik.svc.cluster.local:80
```

End the tunnel ingress configuration with `http_status:404`.

## Secret

The Deployment expects this Secret:

```text
namespace: cloudflared
name: cloudflared-secrets
key: TUNNEL_TOKEN
```

Generate and commit a SealedSecret before merging this deployment:

```bash
export KUBECONFIG=/home/hermes/.kube/homelab-readonly.yaml
read -rsp 'Cloudflare tunnel token: ' TUNNEL_TOKEN; echo
kubectl create secret generic cloudflared-secrets \
  --namespace cloudflared \
  --from-literal=TUNNEL_TOKEN="$TUNNEL_TOKEN" \
  --dry-run=client -o yaml \
| kubeseal \
  --controller-name sealed-secrets-controller \
  --controller-namespace kube-system \
  --format yaml \
  > cloudflared/cloudflared-sealed-secrets.yaml
unset TUNNEL_TOKEN
```

Never commit the plaintext token. Remove `cloudflared-sealed-secrets.yaml.example` after adding the real sealed manifest.

## Publishing an application

A public application must explicitly use the Cloudflare entrypoint:

```yaml
spec:
  entryPoints:
    - cloudflare
```

Keep application authentication enabled. Cloudflare Tunnel hides the origin address; it does not by itself authorize users. Use Cloudflare Access and/or the existing Authentik middleware.

## Network boundary

The cluster uses Flannel, so Kubernetes NetworkPolicy is not currently an enforcing security boundary. The dedicated Service and entrypoint prevent accidental exposure through the configured LAN and Tailscale Services, but other cluster workloads can still reach both the ClusterIP and the Traefik pod IP on port 445.

The existing `web` and `websecure` entrypoints are explicitly marked as Traefik defaults. This keeps routers that omit `spec.entryPoints` away from the `cloudflare` entrypoint; public routes must opt in explicitly.
