# Hitster

Self-hosted deployment of [Timtam/hitster](https://github.com/Timtam/hitster).

## Endpoint

- `https://hitster.albinmedoc.se`

The ingress is attached only to Traefik's `cloudflare` entrypoint and is intended
to be reached through Cloudflare Tunnel. Configure a published application for
`hitster.albinmedoc.se` with the internal service URL
`http://traefik.traefik.svc.cluster.local:80`.

The route does not use Authentik. Cloudflare Access can be added separately if
an external access policy is wanted; otherwise the hostname is publicly
reachable and Hitster's own application permissions remain the access boundary.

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

- The Hitster image uses the versioned tag `2025.12.16-1`.
- The Pod does not receive a Kubernetes service-account token, added Linux
  capabilities, host networking, host mounts, or privileged access.
- The upstream s6-based image currently runs as root. Privilege escalation and
  Linux capabilities are disabled, but moving to a tested non-root derivative
  image would further reduce impact from a downloader or media-processing flaw.
- The cluster currently uses Flannel without an enforcing NetworkPolicy engine.
  Namespace separation is organizational, not a network security boundary.

## Administrator account

After the first successful deployment, create the initial administrator interactively:

```bash
kubectl -n hitster exec -it deploy/hitster -- /hitster/cli users create -a <username>
```

The CLI prompts for the password. Do not put the password in Git or command-line arguments.

## Music management

An administrator can create and edit packs, add songs using YouTube URLs, select playback offsets, and assign songs to one or more packs. Game creators select the packs used for each game.
