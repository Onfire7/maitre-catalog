# Conversion of Ombi

From `docker-compose.yml`, by `maitre catalog add`.

## Changed for you

Done differently from the Compose file; check they suit the app.

- ombi: deploy.resources reservations (MemoryLow=) are dropped; Maître sets no reservations
- ombi: container_name "ombi" is dropped; Maître names the container, and other containers reach it as "ombi"
- ombi: TZ=Europe/London is replaced by the TZ setting, the Node's time zone unless changed
- ombi: CasaOS's /DATA/AppData/ombi/config is the Service volume "config", kept in a Storage Space
- restart: policies are replaced by Maître's: each container restarts when it fails

## Notes

- No project: for the entry's popularity; add the app's repository on GitHub, Codeberg or GitLab
- Podman's Quadlet is not installed here, so it has not read the units; `maitre catalog-check` does, on a Node or in CI

## Edited by hand

After the conversion, for the Catalog:

- The summary and description are shorter, in the Catalog's words.
- project: https://github.com/Ombi-app/Ombi, Ombi's own repository.
- BASE_URL=/ombi is gone, so Ombi answers at the root of http://<name>.local, the page the Console opens.
- Health is `/`.
