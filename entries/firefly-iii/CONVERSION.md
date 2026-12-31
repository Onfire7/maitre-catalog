# Conversion of Firefly Iii

From `firefly`, by `maitre catalog add`.

## Needs a person

The entry is unfinished until these are decided and its `unfinished:` list is removed.

- app: MAIL_FROM=changeme@example.com holds a placeholder to fill in
- cron: MAIL_FROM=changeme@example.com holds a placeholder to fill in
- Write the entry's summary and description

## Changed for you

Done differently from the Compose file; check they suit the app.

- The password written into app's APP_KEY and cron's APP_KEY is the setting APP_KEY, made up at install
- The password written into app's DB_PASSWORD and cron's DB_PASSWORD and db's MYSQL_PASSWORD is the setting DB_PASSWORD, made up at install
- The password written into app's MAIL_PASSWORD and app's PGSQL_SSL_KEY and cron's MAIL_PASSWORD and cron's PGSQL_SSL_KEY is the setting MAIL_PASSWORD, made up at install
- app: container_name "firefly_iii_core" is dropped; Maître names the container, and other containers reach it as "app"
- app: TZ=Europe/Amsterdam is replaced by the TZ setting, the Node's time zone unless changed
- app: the volume firefly_iii_upload is the Service volume "firefly_iii_upload", kept in a Storage Space
- cron: container_name "firefly_iii_cron" is dropped; Maître names the container, and other containers reach it as "cron"
- cron: TZ=Europe/Amsterdam is replaced by the TZ setting, the Node's time zone unless changed
- db: container_name "firefly_iii_db" is dropped; Maître names the container, and other containers reach it as "db"
- db: the volume firefly_iii_db is the Service volume "firefly_iii_db", kept in a Storage Space
- restart: policies are replaced by Maître's: each container restarts when it fails

## Notes

- No project: for the entry's popularity; add the app's repository on GitHub, Codeberg or GitLab
- Podman's Quadlet is not installed here, so it has not read the units; `maitre catalog-check` does, on a Node or in CI

## Edited by hand

After the conversion, for the Catalog:

- The Compose file is firefly-iii/docker's at commit 30265ce, the newest, as that repo has no tags. The `.env` it reads is Firefly III's `.env.example` at v6.7.25, the release the entry pins, and `.db.env` is the repo's `database.env`. The images are pinned to tags of their own: core `version-6.7.25`, mariadb 12.3.4 and alpine 3.25.1, which had the same digests as the file's `latest` and `lts`.
- The summary and description are in the Catalog's words; name: Firefly III; project: https://github.com/firefly-iii/firefly-iii.
- The app's environment is cut to what this Service sets: the example's other keys are Firefly III's own defaults, or are for Redis, Postgres, mail services and trackers it does not use. The cron container gets only TZ and the token, not the whole `.env`.
- APP_KEY is made up at install as 32 letters and digits, the exactly 32 characters Firefly III needs. STATIC_CRON_TOKEN is made up the same way and given to both the app and the cron container, which calls `http://app:8080/api/v1/cron/<token>` at 3 every night; the file left it empty.
- MAIL_PASSWORD is not a setting: the converter took the example's `null`, written under MAIL_PASSWORD and PGSQL_SSL_KEY, for one shared password. Mail stays off (MAIL_MAILER=log).
- MAIL_FROM's placeholder is dropped with the rest of the mail keys.
- APP_URL is `http://{{ .Name }}.local`, and TRUSTED_PROXIES is `**`, so Firefly III trusts Maître's proxy for the address and scheme it is reached at.
- The database waits for MariaDB's own `healthcheck.sh --connect --innodb_initialized`, and the app starts after it is healthy. Its root password is random, as in the file.
- The volumes are named upload and db. The app image runs as www-data, so its upload volume mounts `:Z,U`; MariaDB starts as root and changes to its own user, so its volume needs no `U`.
- `hostname:` is dropped: the agent names each component's host after it.
- Health is Firefly III's /health.
- The app has `wait_healthy` and its own health check (`curl` of `/health`, the image's check), since cron is ordered after it.
