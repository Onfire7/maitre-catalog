# Conversion of BentoPDF

From `docker-compose.yml`, by `maitre catalog add`.

## Changed for you

Done differently from the Compose file; check they suit the app.

- bentopdf: deploy.resources reservations (MemoryLow=) are dropped; Maître sets no reservations
- bentopdf: container_name "bentopdf" is dropped; Maître names the container, and other containers reach it as "bentopdf"
- restart: policies are replaced by Maître's: each container restarts when it fails
- PGID, which CasaOS sets itself, defaults to "1000"
- PUID, which CasaOS sets itself, defaults to "1000"

## Notes

- project: https://github.com/alam00000/bentopdf, from the image's source label; its stars are the entry's popularity
- Podman's Quadlet is not installed here, so it has not read the units; `maitre catalog-check` does, on a Node or in CI

## Edited by hand

After the conversion, for the Catalog:

- The summary and description are shorter, in the Catalog's words.
- PUID and PGID are not settings: the image is nginx's unprivileged one, running as nginx whatever they say, and the entry has no volumes for them to own.
- The file's health check (wget of `/` every 30 s) is the entry's `health: http: /` instead, which the Node probes itself.
- The image keeps no data, so the entry has no volumes.
