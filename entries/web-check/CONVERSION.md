# Conversion of Web Check

From `docker-compose.yml`, by `maitre catalog add`.

## Needs a person

The entry is unfinished until these are decided and its `unfinished:` list is removed.

- Write the entry's summary and description

## Changed for you

Done differently from the Compose file; check they suit the app.

- web-check: container_name "Web-Check" is dropped; Maître names the container, and other containers reach it as "web-check"
- restart: policies are replaced by Maître's: each container restarts when it fails

## Notes

- Compose: /home/dev/tmp-batch11/src/web-check/docker-compose.yml: the attribute `version` is obsolete, it will be ignored, please remove it to avoid potential confusion
- project: https://github.com/lissy93/web-check, from the image's source label; its stars are the entry's popularity
- Podman's Quadlet is not installed here, so it has not read the units; `maitre catalog-check` does, on a Node or in CI

## Edited by hand

After the conversion, for the Catalog:

- The summary and description are in the Catalog's words, and say which checks need keys for outside services.
- The image is pinned at 2.4.12, the release the Compose file is taken from (the same digest as `latest`), not `latest`.
- `TRUST_PROXY=1`, as the project's `.env.sample` says for a server behind a proxy: every request reaches it through the Node's web server, so its rate limit would otherwise count every visitor as the Node.
- The optional API keys are left out; the checks that need them are skipped.
- The image starts as root, so it needs no `U`. It has no volumes.
- Health is `/healthz`, which the image's own health check asks.
- The category is network.
