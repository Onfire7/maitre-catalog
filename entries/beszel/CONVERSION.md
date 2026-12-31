# Conversion of Beszel

From `docker-compose.yml`, by `maitre catalog add`.

## Needs a person

The entry is unfinished until these are decided and its `unfinished:` list is removed.

- Write the entry's summary and description

## Changed for you

Done differently from the Compose file; check they suit the app.

- beszel: container_name "beszel" is dropped; Maître names the container, and other containers reach it as "beszel"
- beszel: the folder ./beszel_data is the Service volume "beszel_data", kept in a Storage Space
- restart: policies are replaced by Maître's: each container restarts when it fails

## Notes

- project: https://github.com/henrygd/beszel, from the image's source label; its stars are the entry's popularity
- Podman's Quadlet is not installed here, so it has not read the units; `maitre catalog-check` does, on a Node or in CI

## Edited by hand

After the conversion, for the Catalog:

- **Beszel is two entries, beszel (the hub) and beszel-agent.** The issue asks for one with a hub and an agent, the agent on the Node's network. Maître does not yet support `Network=host` for one component of several (`catalog-check`: it needs to leave that component's own networks out and reach the others through the Node), so the agent is its own single-container entry with the required grant. That also lets an agent run on every Node of the Fleet while one hub watches them all, as Beszel is meant to be used. This file is the project's hub-only Compose file at v0.22.0.
- The image is pinned at 0.22.0, the release (the same digest as `latest`).
- The summary and description are in the Catalog's words. They say how to add the Node: the hub's Add System shows the public key that Beszel Agent asks for at install, and the host is 10.90.0.1, the Node's own address on every Maître network (ADR 0010), for an agent on the hub's Node, since the agent listens on port 45876 of the Node's own network.
- `APP_URL` is `http://{{ .Name }}.local`, the Service's own address, for the links in its alerts.
- The volume is named data. The image starts as root, so it needs no `U`.
- `own_login: true`: the first visit makes the administrator. Health is `/api/health`, PocketBase's own.
