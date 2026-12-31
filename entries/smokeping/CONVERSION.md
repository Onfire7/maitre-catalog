# Conversion of Smokeping

From `Smokeping`, by `maitre catalog add`.

## Changed for you

Done differently from the Compose file; check they suit the app.

- smokeping: deploy.resources reservations (MemoryLow=) are dropped; Maître sets no reservations
- smokeping: container_name "smokeping" is dropped; Maître names the container, and other containers reach it as "smokeping"
- smokeping: TZ=Europe/London is replaced by the TZ setting, the Node's time zone unless changed
- smokeping: CasaOS's /DATA/AppData/smokeping/config is the Service volume "config", kept in a Storage Space
- smokeping: CasaOS's /DATA/AppData/smokeping/data is the Service volume "data", kept in a Storage Space
- restart: policies are replaced by Maître's: each container restarts when it fails

## Notes

- No project: for the entry's popularity; add the app's repository on GitHub, Codeberg or GitLab
- Podman's Quadlet is not installed here, so it has not read the units; `maitre catalog-check` does, on a Node or in CI

## Edited by hand

After the conversion, for the Catalog:

- In the batch in place of OpenSpeedTest. LibreSpeed is already in the Catalog and measures the same thing, a browser's speed to the Node; SmokePing adds what the Catalog had not got, latency and loss to chosen hosts, kept over time.
- The summary and description are in the Catalog's words, and say where the list of hosts is changed.
- `AddCapability=NET_RAW` is a required grant, declared with why. Alpine's fping, which the image's probes use, carries the file capability `cap_net_raw=+ep` (aports `main/fping/APKBUILD`), and Podman's default capabilities leave NET_RAW out, so without it fping cannot even start and nothing is measured. The compose file did not ask for it, since Docker's defaults include it.
- The project is oetiker/SmokePing, the app's own repository (the image is LinuxServer's).
- PUID and PGID stay at CasaOS's 1000: LinuxServer's init runs SmokePing as that user and gives it the volumes, so they need no `U`.
- CasaOS's memory reservation is dropped; Maître sets no reservations.
- The name is SmokePing, as the project writes it.
- Health is `/`, which LinuxServer's Apache serves without `/smokeping/` since 2018.
