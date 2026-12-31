# Conversion of Suwayomi

From `docker-compose.yml`, by `maitre catalog add`.

## Needs a person

The entry is unfinished until these are decided and its `unfinished:` list is removed.

- suwayomi: [Service] StartLimitBurst= (from x-systemd) is not carried over; it would run on the Node itself
- Write the entry's summary and description

## Changed for you

Done differently from the Compose file; check they suit the app.

- flaresolverr: container_name "flaresolverr" is dropped; Maître names the container, and other containers reach it as "flaresolverr"
- flaresolverr: TZ=Etc/UTC is replaced by the TZ setting, the Node's time zone unless changed
- suwayomi: TZ=Etc/UTC is replaced by the TZ setting, the Node's time zone unless changed
- suwayomi: the folder ./data is the Service volume "data", kept in a Storage Space
- restart: policies are replaced by Maître's: each container restarts when it fails

## Notes

- No project: for the entry's popularity; add the app's repository on GitHub, Codeberg or GitLab
- Podman's Quadlet is not installed here, so it has not read the units; `maitre catalog-check` does, on a Node or in CI

## Edited by hand

After the conversion, for the Catalog:

- The Compose file is the Suwayomi-Server-docker repository's, at its commit a44c088; that repository has no tags.
- The summary and description are in the Catalog's words.
- project: https://github.com/Suwayomi/Suwayomi-Server; category: media.
- One container: the file's second service, Byparr (a FlareSolverr stand-in for sites behind Cloudflare), is dropped with FLARESOLVERR_ENABLED and FLARESOLVERR_URL. FlareSolverr is its own entry in the Catalog, and can be set as Suwayomi's under Settings.
- The image is pinned to v2.4.2373-stable, the latest release, instead of the file's `preview`. The plain v2.4.N tags include preview builds; the -stable suffix keeps `maitre catalog outdated` on releases.
- The image runs as the user suwayomi, so its data volume mounts with `:Z,U`.
- The file's restart limit (on-failure:3) is not carried over; Maître restarts each container when it fails.
- Health is `/`.
