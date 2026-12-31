# Conversion of Jackett

From `docker-compose.yml`, by `maitre catalog add`.

## Changed for you

Done differently from the Compose file; check they suit the app.

- jackett: deploy.resources reservations (MemoryLow=) are dropped; Maître sets no reservations
- jackett: container_name "jackett" is dropped; Maître names the container, and other containers reach it as "jackett"
- jackett: TZ=Europe/London is replaced by the TZ setting, the Node's time zone unless changed
- jackett: CasaOS's /DATA/AppData/jackett/config is the Service volume "config", kept in a Storage Space
- jackett: CasaOS's shared /DATA/Downloads is the shared volume "downloads"; the user picks the folder at install
- restart: policies are replaced by Maître's: each container restarts when it fails

## Notes

- No project: for the entry's popularity; add the app's repository on GitHub, Codeberg or GitLab
- Podman's Quadlet is not installed here, so it has not read the units; `maitre catalog-check` does, on a Node or in CI

## Edited by hand

After the conversion, for the Catalog:

- The summary and description are shorter, in the Catalog's words.
- project: https://github.com/Jackett/Jackett, Jackett's own repository.
- AUTO_UPDATE is gone: Jackett would replace itself inside the container, and Maître updates the pinned image instead.
- Jackett has no login until you set an admin password in its page, so own_login is false.
- Health is `/`, which redirects to its dashboard.
