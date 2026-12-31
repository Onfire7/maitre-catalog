# Conversion of Homebridge

From `Homebridge`, by `maitre catalog add`.

## Needs a person

The entry is unfinished until these are decided and its `unfinished:` list is removed.

- homebridge asks for Network=host, which a Trusted Device must allow at install; keep it only if the app needs it, and declare it under grants: with why (optional: if the app works without it)

## Changed for you

Done differently from the Compose file; check they suit the app.

- homebridge: CasaOS's /DATA/AppData/homebridge/config is the Service volume "config", kept in a Storage Space
- restart: policies are replaced by Maître's: each container restarts when it fails

## Notes

- Compose: /home/dev/tmp-batch11/casaos/Apps/Homebridge/docker-compose.yml: the attribute `version` is obsolete, it will be ignored, please remove it to avoid potential confusion
- No project: for the entry's popularity; add the app's repository on GitHub, Codeberg or GitLab
- Podman's Quadlet is not installed here, so it has not read the units; `maitre catalog-check` does, on a Node or in CI

## Edited by hand

After the conversion, for the Catalog:

- The summary and description are in the Catalog's words, and say that the page is also open on the home network.
- `Network=host` is a required grant, declared with why: HomeKit pairing and discovery use mDNS, which does not reach a container on Maître's own network. Without it Apple Home cannot find the bridge, so it is not optional.
- The image is pinned at 2026-12-22, the dated tag with the same digest as CasaOS's `latest`, so `catalog outdated` has a series to follow.
- The project is homebridge/homebridge, the app's own repository (the image is built in homebridge/docker-homebridge).
- The app gets TZ, as the image's README suggests.
- The file's log options are dropped; the Node's journal keeps the logs.
- The image starts as root (its s6 init runs Homebridge as root unless told otherwise), so the volume needs no `U`.
- Avahi stays on, as the image ships it (`ENABLE_AVAHI=1`); it announces Homebridge beside the Node's own mDNS responder.
- `own_login: true`: Homebridge's page makes its administrator on the first visit.
- Health is `/`. The category is home.
