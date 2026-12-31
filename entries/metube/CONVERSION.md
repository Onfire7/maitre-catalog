# Conversion of Metube

From `docker-compose.yml`, by `maitre catalog add`.

## Needs a person

The entry is unfinished until these are decided and its `unfinished:` list is removed.

- metube mounts the Node's own folder /path/to/downloads; point it at a Service volume, or keep it and declare it under grants: with why
- Write the entry's summary and description

## Changed for you

Done differently from the Compose file; check they suit the app.

- metube: container_name "metube" is dropped; Maître names the container, and other containers reach it as "metube"
- restart: policies are replaced by Maître's: each container restarts when it fails

## Notes

- No project: for the entry's popularity; add the app's repository on GitHub, Codeberg or GitLab
- Podman's Quadlet is not installed here, so it has not read the units; `maitre catalog-check` does, on a Node or in CI

## Edited by hand

After the conversion, for the Catalog:

- The Compose file is the one in MeTube's README at its 2026.12.25 tag, the release the entry pins; its `latest` had the same digest.
- The summary and description are in the Catalog's words.
- name: MeTube; project: https://github.com/alexta69/metube; category: media.
- The file's /path/to/downloads is the shared volume "downloads", a folder the person picks (`:z`), so Files and Jellyfin see what MeTube fetches.
- The image runs as root, so its volume needs no `U`.
- Health is `/`, which the image's own health check also asks.
