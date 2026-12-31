# Conversion of Searxng

From `docker-compose.yml`, by `maitre catalog add`.

## Needs a person

The entry is unfinished until these are decided and its `unfinished:` list is removed.

- Write the entry's summary and description

## Changed for you

Done differently from the Compose file; check they suit the app.

- core: container_name "searxng-core" is dropped; Maître names the container, and other containers reach it as "core"
- core: the folder ./core-config is the Service volume "core_config", kept in a Storage Space
- core: the volume core-data is the Service volume "core_data", kept in a Storage Space
- valkey: container_name "searxng-valkey" is dropped; Maître names the container, and other containers reach it as "valkey"
- valkey: the volume valkey-data is the Service volume "valkey_data", kept in a Storage Space
- restart: policies are replaced by Maître's: each container restarts when it fails

## Notes

- project: https://github.com/searxng/searxng, from the image's source label; its stars are the entry's popularity
- Podman's Quadlet is not installed here, so it has not read the units; `maitre catalog-check` does, on a Node or in CI

## Edited by hand

After the conversion, for the Catalog:

- From `container/docker-compose.yml` in searxng/searxng at commit `66aa12c`. The separate searxng-docker repository the issue names was archived in March 2026, and its Compose file moved here. SearXNG tags no releases, so the file is pinned at the commit of the image the entry pins: `2026.12.29-66aa12c6f` (the same digest as `latest`).
- The project's `.env` holds only comments, so the `env_file:` adds nothing. Its Caddy was never in this file.
- The summary and description are in the Catalog's words. The name is SearXNG.
- The components are app and valkey. The app reaches Valkey at `valkey://valkey:6379/0` (`SEARXNG_VALKEY_URL`) and waits for its health check (`valkey-cli ping`), which the file did not have.
- `secret_key` is the setting SEARXNG_SECRET, made up at install, which SearXNG reads over `settings.yml`. The image's entrypoint would also write a random one into `settings.yml`; the setting keeps it with the Service's other secrets.
- `base_url` is `http://{{ .Name }}.local/` (`SEARXNG_BASE_URL`), the Service's own address, so the browser's search-engine entry and its links point there.
- The limiter stays off, as the image ships it: the Service is private by default, and Maître's proxy would make every visitor look like the Node.
- The volumes are named config, cache and valkey. The cache (favicons) and Valkey's data (the limiter's counters) are `scratch: cache`: SearXNG and Valkey start from empty ones.
- Both images start as root: SearXNG runs as root and its entrypoint gives its folders to its searxng user; Valkey's entrypoint gives `/data` to `valkey` before dropping to it. No volume needs `U`.
- Health is `/healthz`, SearXNG's own.
