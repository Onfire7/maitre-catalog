# Conversion of PyLoad

From `docker-compose.yml`, by `maitre catalog add`.

## Changed for you

Done differently from the Compose file; check they suit the app.

- pyload: deploy.resources reservations (MemoryLow=) are dropped; Maître sets no reservations
- pyload: container_name "pyload" is dropped; Maître names the container, and other containers reach it as "pyload"
- pyload: CasaOS's /DATA/AppData/pyload/config is the Service volume "config", kept in a Storage Space
- pyload: CasaOS's shared /DATA/Downloads is the shared volume "downloads"; the user picks the folder at install
- restart: policies are replaced by Maître's: each container restarts when it fails
- PGID, which CasaOS sets itself, defaults to "1000"
- PUID, which CasaOS sets itself, defaults to "1000"

## Notes

- No project: for the entry's popularity; add the app's repository on GitHub, Codeberg or GitLab
- Podman's Quadlet is not installed here, so it has not read the units; `maitre catalog-check` does, on a Node or in CI

## Edited by hand

After the conversion, for the Catalog:

- The summary and description are shorter, in the Catalog's words, and give the default login, pyload and pyload.
- name: pyLoad, as the project writes it; project: https://github.com/pyload/pyload.
- PUID and PGID are 1000, as in the Catalog's other LinuxServer entries, not settings.
- Port 9666, Click'n'Load, is not published on the Node: browser extensions send it to the computer they run on, not to a server.
- Health is `/`.
