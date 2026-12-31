# Conversion of Nzbget

From `docker-compose.yml`, by `maitre catalog add`.

## Needs a person

The entry is unfinished until these are decided and its `unfinished:` list is removed.

- nzbget: NZBGET_PASS is written into the file; make it a setting (default: generate) unless the app relies on this value

## Changed for you

Done differently from the Compose file; check they suit the app.

- nzbget: deploy.resources reservations (MemoryLow=) are dropped; Maître sets no reservations
- nzbget: container_name "nzbget" is dropped; Maître names the container, and other containers reach it as "nzbget"
- nzbget: TZ=Europe/London is replaced by the TZ setting, the Node's time zone unless changed
- nzbget: CasaOS's /DATA/AppData/nzbget/config is the Service volume "config", kept in a Storage Space
- nzbget: CasaOS's shared /DATA/Downloads is the shared volume "downloads"; the user picks the folder at install
- restart: policies are replaced by Maître's: each container restarts when it fails

## Notes

- No project: for the entry's popularity; add the app's repository on GitHub, Codeberg or GitLab
- Podman's Quadlet is not installed here, so it has not read the units; `maitre catalog-check` does, on a Node or in CI

## Edited by hand

After the conversion, for the Catalog:

- The summary and description are shorter, in the Catalog's words.
- project: https://github.com/nzbgetcom/nzbget, the maintained fork the LinuxServer image builds.
- NZBGET_USER and NZBGET_PASS are gone: they set the image's own default login, nzbget and tegbzn6789, which the description gives, and NZBGet asks you to change it in its settings, which an environment value would undo at each start.
- Health is `/`, which answers 401 until signed in; the Node counts any answer below 500.
