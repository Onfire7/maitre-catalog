# Conversion of Wg Easy

From `docker-compose.yml`, by `maitre catalog add`.

## Needs a person

The entry is unfinished until these are decided and its `unfinished:` list is removed.

- wg-easy mounts the Node's own folder /lib/modules; point it at a Service volume, or keep it and declare it under grants: with why
- Write the entry's summary and description
- wg-easy asks for AddCapability=NET_ADMIN, which a Trusted Device must allow at install; keep it only if the app needs it, and declare it under grants: with why (optional: if the app works without it)
- wg-easy asks for AddCapability=SYS_MODULE, which a Trusted Device must allow at install; keep it only if the app needs it, and declare it under grants: with why (optional: if the app works without it)
- wg-easy asks for Sysctl=net.ipv4.conf.all.src_valid_mark=1, which a Trusted Device must allow at install; keep it only if the app needs it, and declare it under grants: with why (optional: if the app works without it)
- wg-easy asks for Sysctl=net.ipv4.ip_forward=1, which a Trusted Device must allow at install; keep it only if the app needs it, and declare it under grants: with why (optional: if the app works without it)
- wg-easy asks for Sysctl=net.ipv6.conf.all.disable_ipv6=0, which a Trusted Device must allow at install; keep it only if the app needs it, and declare it under grants: with why (optional: if the app works without it)
- wg-easy asks for Sysctl=net.ipv6.conf.all.forwarding=1, which a Trusted Device must allow at install; keep it only if the app needs it, and declare it under grants: with why (optional: if the app works without it)
- wg-easy asks for Sysctl=net.ipv6.conf.default.forwarding=1, which a Trusted Device must allow at install; keep it only if the app needs it, and declare it under grants: with why (optional: if the app works without it)

## Changed for you

Done differently from the Compose file; check they suit the app.

- wg-easy: container_name "wg-easy" is dropped; Maître names the container, and other containers reach it as "wg-easy"
- wg-easy: the volume etc_wireguard is the Service volume "etc_wireguard", kept in a Storage Space
- restart: policies are replaced by Maître's: each container restarts when it fails

## Notes

- project: https://github.com/wg-easy/wg-easy, from the image's source label; its stars are the entry's popularity
- Podman's Quadlet is not installed here, so it has not read the units; `maitre catalog-check` does, on a Node or in CI

## Edited by hand

After the conversion, for the Catalog:

- The summary and description are in the Catalog's words. They say what the first visit asks, and that the port must be reached from the internet.
- The image is pinned at 15.5.0, the release the Compose file is taken from (the same digest as `15`).
- **Grants**, each required and declared with why: `AddCapability=NET_ADMIN`, `AddCapability=NET_RAW`, and the sysctls `net.ipv4.ip_forward=1` and `net.ipv4.conf.all.src_valid_mark=1`. NET_RAW is not in the Compose file but is in wg-easy's own Podman guide (`docs/content/examples/tutorials/podman-nft.md` at v15.5.0): the image's iptables is the legacy one, which uses a raw socket, and Podman, unlike Docker, leaves NET_RAW out by default.
- **Left out**: `AddCapability=SYS_MODULE` and the Node's `/lib/modules`, mounted so the container can load kernel modules itself. That is power over the whole Node; its kernel loads the WireGuard and firewall modules itself when the container first asks for them. `/dev/net/tun` is not added either: the issue lists it, but the Compose file and the Podman guide do not ask for it, since WireGuard runs in the kernel; it would only be wanted by wireguard-go, the image's fallback when the kernel has no WireGuard, which a Node's kernel has.
- **IPv6 off** (`DISABLE_IPV6=true`), with the file's three IPv6 sysctls dropped: Maître's network for a Service has no IPv6, and wg-easy then leaves out its ip6tables hooks. Devices still get full access over IPv4.
- The file's own network with fixed addresses (10.42.42.0/24) is dropped; the Service uses Maître's network.
- `INSECURE=true`, as the Podman guide sets it: wg-easy 15 refuses its page over plain HTTP otherwise, and the Service's page is `http://<name>.local`.
- **Port forwarding**: `host_ports: [51820/udp]` with `port_forward: true`, so the Console offers "Reachable from the internet" and the Node asks the router over UPnP to forward the UDP port, as Minecraft's entry does for TCP (decision 115; `portmap.Mapping` carries `udp`). The issue's worry that Maître cannot forward a port for a Service does not hold, so no issue is filed for it. The web page's port 51821 is not forwarded; it is served through the Node at `<name>.local` like any other page.
- The volume is named config. The image starts as root, so it needs no `U`.
- `own_login: true`: the first visit makes the administrator. Health is `/`.
