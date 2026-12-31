# Conversion of Docuseal

From `docker-compose.yml`, by `maitre catalog add`.

## Needs a person

The entry is unfinished until these are decided and its `unfinished:` list is removed.

- postgres: POSTGRES_PASSWORD is written into the file; make it a setting (default: generate) unless the app relies on this value
- The web page is taken to be caddy's port 80, of 3 published ports; confirm web.component and web.port
- Write the entry's summary and description

## Changed for you

Done differently from the Compose file; check they suit the app.

- app: the folder ./docuseal is the Service volume "docuseal", kept in a Storage Space
- caddy: the folder ./caddy is the Service volume "caddy", kept in a Storage Space
- postgres: the folder ./pg_data is the Service volume "pg_data", kept in a Storage Space
- app waits for postgres's health check through Notify=healthy, instead of compose2quadlet's polling loop, which would run on the Node

## Notes

- Compose: The "HOST" variable is not set. Defaulting to a blank string.
- No project: for the entry's popularity; add the app's repository on GitHub, Codeberg or GitLab
- Podman's Quadlet is not installed here, so it has not read the units; `maitre catalog-check` does, on a Node or in CI

## Edited by hand

After the conversion, for the Catalog:

- The Compose file is the one in DocuSeal's repository at its 3.4.5 tag, the release the entry pins; its `latest` is pinned to 3.4.5.
- The summary and description are in the Catalog's words. name: DocuSeal; project: https://github.com/docusealco/docuseal.
- The entry is one container on SQLite: the Postgres and Caddy containers are left out. With no DATABASE_URL, DocuSeal keeps its database in /data/docuseal/db.sqlite3. Caddy only put HTTPS in front of the app, which Maître's exposure does; FORCE_SSL is not set, so the app answers plain HTTP on 3000.
- SECRET_KEY_BASE is not a setting: with none given, DocuSeal makes one at first start and keeps it in /data/docuseal/docuseal.env, inside the Service volume.
- SMTP is not a setting: DocuSeal sets it up in its own Settings, Email, and the description says so. The app's address is asked by DocuSeal's own first-run page.
- The volume is "data", at /data/docuseal. The image runs as root (and chowns that folder itself), so it needs no `U`.
- Health is /up, Rails' health check.
