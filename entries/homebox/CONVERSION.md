# Conversion of Homebox

From `compose.yml`, by `maitre catalog add`.

## Needs a person

The entry is unfinished until these are decided and its `unfinished:` list is removed.

- homebox: HBOX_AUTH_API_KEY_PEPPER is written into the file; make it a setting (default: generate) unless the app relies on this value
- Write the entry's summary and description

## Changed for you

Done differently from the Compose file; check they suit the app.

- homebox: the volume homebox-data is the Service volume "homebox_data", kept in a Storage Space
- restart: policies are replaced by Maître's: each container restarts when it fails

## Notes

- project: https://github.com/sysadminsmedia/homebox, from the image's source label; its stars are the entry's popularity
- Podman's Quadlet is not installed here, so it has not read the units; `maitre catalog-check` does, on a Node or in CI

## Edited by hand

After the conversion, for the Catalog:

- The repository's own docker-compose.yml builds the image from source, so the Compose file is the "Regular" one in Homebox's install guide at its v0.27.1 tag, the release the entry pins; its `latest` is pinned to 0.27.1. It is sysadminsmedia's Homebox, the maintained fork with the stars; hay-kot's original is archived.
- The summary and description are in the Catalog's words. category: home.
- HBOX_AUTH_API_KEY_PEPPER is made up at install (the setting of that name), not the file's some_random_string.
- The volume is "data", not "homebox_data". The regular image runs as root, so it needs no `U`.
- Health is /api/v1/status, which the image's own health check also asks.
