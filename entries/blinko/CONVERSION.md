# Conversion of Blinko

From `docker-compose.yml`, by `maitre catalog add`.

## Needs a person

The entry is unfinished until these are decided and its `unfinished:` list is removed.

- blinko: NEXTAUTH_SECRET is written into the file; make it a setting (default: generate) unless the app relies on this value
- blinko-postgres: POSTGRES_PASSWORD is written into the file; make it a setting (default: generate) unless the app relies on this value

## Changed for you

Done differently from the Compose file; check they suit the app.

- blinko: deploy.resources reservations (MemoryLow=) are dropped; Maître sets no reservations
- blinko: container_name "blinko" is dropped; Maître names the container, and other containers reach it as "blinko"
- blinko: CasaOS's /DATA/AppData/blinko/blinko_data is the Service volume "blinko_data", kept in a Storage Space
- blinko-postgres: deploy.resources reservations (MemoryLow=) are dropped; Maître sets no reservations
- blinko-postgres: container_name "blinko-postgres" is dropped; Maître names the container, and other containers reach it as "blinko-postgres"
- blinko-postgres: CasaOS's /DATA/AppData/blinko/postgres_data is the Service volume "postgres_data", kept in a Storage Space
- blinko waits for blinko-postgres's health check through Notify=healthy, instead of compose2quadlet's polling loop, which would run on the Node
- restart: policies are replaced by Maître's: each container restarts when it fails

## Notes

- project: https://github.com/blinkospace/blinko, from the image's source label; its stars are the entry's popularity
- Podman's Quadlet is not installed here, so it has not read the units; `maitre catalog-check` does, on a Node or in CI

## Edited by hand

After the conversion, for the Catalog:

- The summary and description are shorter, in the Catalog's words.
- The components are named app and db, not after CasaOS's containers; the app reaches the database at db, and waits for its health check (pg_isready).
- The database password is the setting DB_PASSWORD and NEXTAUTH_SECRET the setting of that name, both made up at install, not the values written into the file. NextAuth takes any string as its secret.
- NEXTAUTH_URL and NEXT_PUBLIC_BASE_URL are `http://{{ .Name }}.local`, the Service's own address, not localhost:1111.
- The volumes are named data and postgres.
- The app also gets TZ.
- The file's log options are dropped; the Node's journal keeps the logs.
- Both images start as root (Postgres's entrypoint drops to its own user after setting up its folder), so their volumes need no `U`.
- Health is `/`.
