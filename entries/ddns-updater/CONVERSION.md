# Conversion of ddns-updater

From `DDNS-Updater`, by `maitre catalog add`.

## Needs a person

The entry is unfinished until these are decided and its `unfinished:` list is removed.

- ddns-updater: [Service] MemoryMax= (from x-systemd) is not carried over; it would run on the Node itself

## Changed for you

Done differently from the Compose file; check they suit the app.

- ddns-updater: container_name "ddns-updater" is dropped; Maître names the container, and other containers reach it as "ddns-updater"
- ddns-updater: CasaOS's /DATA/AppData/ddns-updater/data is the Service volume "data", kept in a Storage Space
- restart: policies are replaced by Maître's: each container restarts when it fails

## Notes

- project: https://github.com/qdm12/ddns-updater, from the image's source label; its stars are the entry's popularity
- Podman's Quadlet is not installed here, so it has not read the units; `maitre catalog-check` does, on a Node or in CI

## Edited by hand

After the conversion, for the Catalog:

- The summary and description are in the Catalog's words. They say who it is for: Maître has no dynamic DNS of its own, and the Remote tab asks for an A record for the Fleet's domain and one for `*.domain`, pointed at the home's address when they are made (docs/v1-build-order.md, decisions 113 and 218). This keeps those records, and any others, right when the address changes.
- The records are set in `config.json` in the data volume, which the description says how to reach. The image writes an empty one (`{}`) at its first start, so CasaOS's `touch /data/config.json` is dropped: the image's entrypoint is ddns-updater itself, which would have taken it as arguments.
- The file's environment is dropped: every value is the image's own default, except `PUBLICIP_*`, which are the same. The app gets TZ instead, so its page shows local times.
- CasaOS's memory limit (32M, MemoryMax=) and the fixed host name are dropped.
- The name is DDNS Updater.
- The image runs as 1000:1000, so the data volume mounts `:Z,U`.
- Health is `/`.
