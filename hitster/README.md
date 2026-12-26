# Hitster

Self-hosted deployment of [Timtam/hitster](https://github.com/Timtam/hitster).

## Endpoint

- `https://hitster.albinmedoc.se`

The ingress is protected by the shared Authentik forward-auth middleware. This is
the fail-closed cluster-side guard if DNS or a Cloudflare Tunnel is pointed at the
route before Cloudflare Access is ready.

The intended external access path is Cloudflare Tunnel plus Cloudflare Access
with an allowlisted email one-time PIN policy. Configure and verify that policy
before removing the Authentik middleware. Until then, friends need an Authentik
account as well as external reachability.

The current wildcard DNS response for `*.albinmedoc.se` does not route this
hostname to the Kubernetes ingress. DNS/Tunnel configuration is therefore a
separate prerequisite before the endpoint becomes usable externally.

## Persistence

The `hitster-data` PVC stores:

- `/data/hitster.sqlite` — users, permissions, sessions, custom hits and packs
- `/data/hits` — downloaded and processed audio clips

The Deployment uses `Recreate` because the PVC is `ReadWriteOnce` and SQLite must remain single-writer.

The `truenas-iscsi` StorageClass has a `Delete` reclaim policy. Add verified
snapshot or backup coverage before treating custom packs as irreplaceable data.

## Secrets

`hitster-secrets` is managed through Sealed Secrets and contains:

- `ROCKET_SECRET_KEY`
- `ALTCHA_KEY`

Do not enable debug logging because upstream debug messages can include session tokens.

## Runtime security

- The Hitster image is pinned to OCI index digest
  `sha256:ebf171565a9e029c8ca38ce3561c3a87e827506f628de1bf356da809bb2a3bc1`.
- The index includes `linux/amd64`, matching the current cluster nodes.
- The Pod does not receive a Kubernetes service-account token, added Linux
  capabilities, host networking, host mounts, or privileged access.
- The upstream s6-based image currently runs as root. Privilege escalation and
  Linux capabilities are disabled, but moving to a tested non-root derivative
  image would further reduce impact from a downloader or media-processing flaw.
- The cluster currently uses Flannel without an enforcing NetworkPolicy engine.
  Namespace separation is organizational, not a network security boundary; the
  Authentik/Cloudflare front door remains required.

## Administrator account

After the first successful deployment, create the initial administrator interactively:

```bash
kubectl -n hitster exec -it deploy/hitster -- /hitster/cli users create -a <username>
```

The CLI prompts for the password. Do not put the password in Git or command-line arguments.

## Music management

An administrator can create and edit packs, add songs using YouTube URLs, select playback offsets, and assign songs to one or more packs. Game creators select the packs used for each game.
