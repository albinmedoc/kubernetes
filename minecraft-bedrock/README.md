# Minecraft Bedrock: flexflix

## Runtime

- Namespace: `minecraft-bedrock`
- Server: Minecraft Bedrock Dedicated Server `1.26.71.1`
- Transport: NetherNet
- MetalLB address: `192.168.86.7`
- Public hostname: `mc.flexflix.top`
- World data: `minecraft-bedrock-data` on `truenas-iscsi`

## Required external network configuration

Create a public DNS `A` record:

```text
mc.flexflix.top -> public WAN IPv4 address
```

Configure UniFi destination NAT rules:

```text
TCP 19132       -> 192.168.86.7:19132
UDP 19140-19159 -> 192.168.86.7:19140-19159
```

TCP signaling and UDP gameplay go directly to the Minecraft MetalLB service.
Traefik is intentionally not part of the connection path.

`<public_ipv4>` in `SERVER_UDP_PORTS` is resolved automatically at container
startup. Replace it only if automatic public-IP discovery is unavailable or a
specific fixed WAN address must be advertised.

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

## Console support

Windows and mobile clients can connect directly to `mc.flexflix.top:19132`.
Xbox, PlayStation, and Switch require a separate BedrockConnect/Add Friend
pilot. BedrockConnect credentials are deliberately not included in this
application and should be deployed separately after testing with an actual
console.
