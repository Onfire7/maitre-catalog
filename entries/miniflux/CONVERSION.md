# Conversion of Miniflux

From `basic.yml`, by `maitre catalog add`.

## Needs a person

The entry is unfinished until these are decided and its `unfinished:` list is removed.

- db: POSTGRES_PASSWORD is written into the file; make it a setting (default: generate) unless the app relies on this value
- miniflux: ADMIN_PASSWORD is written into the file; make it a setting (default: generate) unless the app relies on this value
- Write the entry's summary and description

## Changed for you

Done differently from the Compose file; check they suit the app.

- db: container_name "postgres" is dropped; Maître names the container, and other containers reach it as "db"
- db: the volume miniflux-db is the Service volume "miniflux_db", kept in a Storage Space
- miniflux: container_name "miniflux" is dropped; Maître names the container, and other containers reach it as "miniflux"
- miniflux waits for db's health check through Notify=healthy, instead of compose2quadlet's polling loop, which would run on the Node
- restart: policies are replaced by Maître's: each container restarts when it fails

## Notes

- project: https://github.com/miniflux/v2, from the image's source label; its stars are the entry's popularity
- Podman's Quadlet is not installed here, so it has not read the units; `maitre catalog-check` does, on a Node or in CI

## Edited by hand

After the conversion, for the Catalog:

- The summary and description are in the Catalog's words.
- From `contrib/docker-compose/basic.yml` at the 2.3.7 tag, the release the entry pins; the image is pinned at 2.3.7 (the same digest as `latest`), not `latest`.
- The components are app and db; the app reaches the database at db and waits for its health check (pg_isready), as the file says.
- The administrator comes from settings: `CREATE_ADMIN=1` with `ADMIN_USERNAME` (default admin) and `ADMIN_PASSWORD`, made up at install, not the file's test123. Miniflux makes the account at its first start and leaves it alone after.
- The database password is the setting DB_PASSWORD, made up at install, not the file's `secret`; the app's `DATABASE_URL` uses it.
- `BASE_URL` is `http://{{ .Name }}.local`, the Service's own address, so the links Miniflux writes (bookmarklet, API, feeds) point there.
- `LOG_LEVEL=debug` is dropped; the default is info.
- The volume is named postgres. Postgres 18 keeps its data under `/var/lib/postgresql`, as the file mounts it.
- Miniflux runs as 65534 and has no volume; Postgres's entrypoint starts as root and gives its folder to its own user, so no volume needs `U`.
- `own_login: true`. Health is `/healthcheck`, Miniflux's own.
- `catalog outdated` reports Postgres 19, a new major version; moving to it is left to a person, as for the Catalog's other databases.
