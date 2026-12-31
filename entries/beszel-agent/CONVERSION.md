# Conversion of Beszel Agent

From `docker-compose.yml`, by `maitre catalog add`.

## Needs a person

The entry is unfinished until these are decided and its `unfinished:` list is removed.

- beszel-agent: KEY is written into the file; make it a setting (default: generate) unless the app relies on this value
- beszel-agent: TOKEN is written into the file; make it a setting (default: generate) unless the app relies on this value
- No service publishes a port, so the entry has no web page; add web: if it should have one
- beszel-agent mounts the Node's own /var/run/docker.sock, which Maître does not support yet (it needs SELinux letting a container use the Node's Podman socket (container_t to container_runtime_t) without turning SELinux off for it, and a warning that says the socket is root on the Node); drop it if the app works without it, or leave the entry out
- Write the entry's summary and description
- beszel-agent asks for Network=host, which a Trusted Device must allow at install; keep it only if the app needs it, and declare it under grants: with why (optional: if the app works without it)

## Changed for you

Done differently from the Compose file; check they suit the app.

- beszel-agent: container_name "beszel-agent" is dropped; Maître names the container, and other containers reach it as "beszel-agent"
- beszel-agent: the folder ./beszel_agent_data is the Service volume "beszel_agent_data", kept in a Storage Space
- restart: policies are replaced by Maître's: each container restarts when it fails

## Notes

- project: https://github.com/henrygd/beszel, from the image's source label; its stars are the entry's popularity
- Podman's Quadlet is not installed here, so it has not read the units; `maitre catalog-check` does, on a Node or in CI

## Edited by hand

After the conversion, for the Catalog:

- **Its own entry, beside beszel (the hub)**: Maître does not yet support `Network=host` for one component of several, so the agent cannot be a component of the hub's entry. See beszel's CONVERSION.md.
- The image is pinned at 0.22.0, the release (the same digest as `latest`).
- The summary and description are in the Catalog's words, and say the order of setup: the hub first, then this.
- `Network=host` is a required grant, declared with why: the agent reports the network traffic of the Node's own interfaces, which it sees only there, and the hub reaches it on port 45876 of the Node (`LISTEN=45876`, as in the file). Its processor, memory, disk and temperature readings come from `/proc` and `/sys`, which show the Node's figures in any container.
- **The hub's key is a setting, asked at install** (KEY, empty by default): Beszel's hub makes its key pair at its first start, and Add System shows the public half. The issue called for a Setup step (ADR 0010); a setting does the same with less to explain, since the Console asks for it in the install sheet and it can be changed later. Until it is given, the agent exits for want of a key and Maître restarts it.
- The agent's other values are dropped: `HUB_URL` and `TOKEN` are for the agent dialling the hub over WebSocket, which needs the hub's address from the Node's own network; the hub dialling the agent at 10.90.0.1 or the Node's address is simpler and always there.
- **No Podman socket.** The file mounts the Docker socket for its per-container figures; Maître does not support handing a container the Node's Podman socket yet (`catalog-check`: SELinux, and the socket is root on the Node), so it is dropped and the description says those figures are missing. The Console shows each Service's own.
- The entry has no page (the Compose file publishes none) and no health check: `agent health` reports only whether the hub has connected lately, which fails until the system is added in the hub.
- The volume is named data (the agent's fingerprint). The image starts as root, so it needs no `U`.
- The icon is Beszel's, the same as the hub's.
