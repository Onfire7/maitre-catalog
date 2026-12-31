# Conversion of Autobrr

From `docker-compose.yml`, by `maitre catalog add`.

## Changed for you

Done differently from the Compose file; check they suit the app.

- autobrr: container_name "autobrr" is dropped; Maître names the container, and other containers reach it as "autobrr"
- autobrr: CasaOS's /DATA/AppData/autobrr/config is the Service volume "config", kept in a Storage Space
- restart: policies are replaced by Maître's: each container restarts when it fails

## Notes

- project: https://github.com/autobrr/autobrr, from the image's source label; its stars are the entry's popularity
- Podman's Quadlet is not installed here, so it has not read the units; `maitre catalog-check` does, on a Node or in CI

## Edited by hand

After the conversion, for the Catalog:

- The summary and description are shorter, in the Catalog's words.
- Health is /api/healthz/liveness, which answers without a login.
