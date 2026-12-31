# Conversion of Glance

From `docker-compose.yml`, by `maitre catalog add`.

## Needs a person

The entry is unfinished until these are decided and its `unfinished:` list is removed.

- Write the entry's summary and description

## Changed for you

Done differently from the Compose file; check they suit the app.

- glance: container_name "glance" is dropped; Maître names the container, and other containers reach it as "glance"
- glance: the folder ./config is the Service volume "config", kept in a Storage Space
- restart: policies are replaced by Maître's: each container restarts when it fails

## Notes

- No project: for the entry's popularity; add the app's repository on GitHub, Codeberg or GitLab
- Podman's Quadlet is not installed here, so it has not read the units; `maitre catalog-check` does, on a Node or in CI

## Edited by hand

After the conversion, for the Catalog:

- The Compose file is the one in Glance's README at v0.8.9 ("Docker compose manual"), which is what `compose.yaml` holds. The repository has no Compose file of its own at the tag, and glanceapp/docker-compose-template carries no licence, so it is not used.
- The image is pinned at v0.8.9 (the same digest as `latest`), not `latest`.
- The summary and description are in the Catalog's words, and say where the page is changed.
- **A starter `glance.yml`.** Glance exits without its config file, and a bundle holds only units, so the template writes one at the first start: `Entrypoint=/bin/sh` (the image is Alpine) and an `Exec=` that writes the file when `/app/config/glance.yml` does not exist, then `exec`s Glance with the image's own arguments. A file the person has changed is never overwritten. The page is cut down from the README's starting file, `docs/glance.yml` at v0.8.9: its calendar, the selfh.st feed, Hacker News and Lobsters, and its releases widget (Glance's own), with a search bar added; its Twitch, YouTube, Reddit, weather and market widgets, which follow its author's choices, are left out. The lines hold no `$`, `%` or quote, which systemd or the shell would read.
- The image starts as root, so the volume needs no `U`.
- Health is `/api/healthz`, Glance's own.
