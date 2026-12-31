# Conversion of Gatus

From `compose.yaml`, by `maitre catalog add`.

## Needs a person

The entry is unfinished until these are decided and its `unfinished:` list is removed.

- Write the entry's summary and description

## Changed for you

Done differently from the Compose file; check they suit the app.

- gatus: the folder ./config is the Service volume "config", kept in a Storage Space
- gatus: the folder ./data is the Service volume "data", kept in a Storage Space

## Notes

- project: https://github.com/TwiN/gatus, from the image's source label; its stars are the entry's popularity
- Podman's Quadlet is not installed here, so it has not read the units; `maitre catalog-check` does, on a Node or in CI

## Edited by hand

After the conversion, for the Catalog:

- From Gatus's own example with SQLite storage, `.examples/docker-compose-sqlite-storage/compose.yaml` at v5.38.0, so the checks' history survives a restart. The image is pinned at v5.38.0, the release (also `stable`), not `latest`, which is a newer build of the main branch.
- The summary and description are in the Catalog's words, and say where checks are added.
- **A starter `config.yaml`.** Gatus exits without a config file, and a volume over `/config` hides the example the image carries. A bundle holds only units, and Gatus's image is `scratch`, with no shell to write one. So a second component, `config` (BusyBox 1.38.0, the release `catalog outdated` follows), writes it at the first start when `/config/config.yaml` does not exist, then sleeps; a file the person has changed is never overwritten. Its health check is that the file exists, `wait_healthy: true`, and the app is ordered after it. `RunInit=true` gives it an init, so `sleep` stops at once with the Service. The file is the example's `storage:` (SQLite at `/data/data.db`) and one check: the Service's own `/health` at `http://{{ .Name }}.local:8080`, by the name other Services use, which answers `{"status":"UP"}`. The example's checks of example.org and 8.8.8.8 are left out. Its conditions are written as folded scalars (`>-`) since the lines can hold no quote: systemd and the shell read them.
- The config volume mounts `:z` in both containers, not `:Z`: each container relabels a `:Z` folder for itself alone, so the second would lock the first out.
- The components are app and config. Both images run as root, so the volumes need no `U`.
- Health is `/health`, Gatus's own.
