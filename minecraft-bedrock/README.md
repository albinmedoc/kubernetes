# Minecraft Bedrock: flexflix

## Runtime

- Namespace: `minecraft-bedrock`
- Server: Minecraft Bedrock Dedicated Server `1.26.71.1`
- Transport: NetherNet
- MetalLB address: `192.168.86.7`
- Public hostname: `mc.flexflix.top`
- World data: `minecraft-bedrock-data` on `truenas-iscsi`
- Local backups: `minecraft-bedrock-backups` on `truenas-iscsi`

## Required external network configuration

Create a public DNS `A` record:

```text
mc.flexflix.top -> public WAN IPv4 address
```

Configure UniFi destination NAT rules:

```text
TCP 19132       -> 192.168.86.2:19132
UDP 19140-19159 -> 192.168.86.7:19140-19159
```

TCP enters through Traefik so `mc.flexflix.top` can use a publicly trusted
Let's Encrypt certificate for NetherNet signaling and console compatibility
experiments. UDP gameplay goes directly to the Minecraft MetalLB service.

The Minecraft LoadBalancer also exposes plaintext TCP 19132 on
`192.168.86.7` for direct LAN diagnostics. Do not forward public TCP traffic
to that address when TLS signaling is being tested through Traefik.

## Allowlist and operators

The server intentionally starts with an empty allowlist, so no player can join
until explicitly added. Runtime changes are stored on the persistent server
volume.

```bash
kubectl -n minecraft-bedrock exec deployment/minecraft-bedrock -c server -- \
  send-command 'allowlist add "Xbox Gamertag"'

kubectl -n minecraft-bedrock exec deployment/minecraft-bedrock -c server -- \
  send-command 'op "Xbox Gamertag"'
```

Review the server logs after adding a player and confirm their XUID before
assigning operator permissions.

## Backups

Bedrockifier creates an application-consistent `.mcworld` backup every day at
03:00 Europe/Stockholm and retains 14 days. It communicates with the server
through a loopback-only SSH remote console and performs the Bedrock save
sequence before copying the world.

The existing Velero weekly PVC schedule includes this namespace and retains
offsite PVC backups for 56 days. The existing monthly schedule provides the
longer retention tier.

## Console support

Windows and mobile clients can connect directly to `mc.flexflix.top:19132`.
Xbox, PlayStation, and Switch require a separate BedrockConnect/Add Friend
pilot. BedrockConnect credentials are deliberately not included in this
application and should be deployed separately after testing with an actual
console.
