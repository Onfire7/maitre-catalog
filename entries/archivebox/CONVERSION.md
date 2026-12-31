# Conversion of Archivebox

From `docker-compose.yml`, by `maitre catalog add`.

## Needs a person

The entry is unfinished until these are decided and its `unfinished:` list is removed.

- archivebox: [Service] TasksMax= (from x-systemd) is not carried over; it would run on the Node itself
- Write the entry's summary and description

## Changed for you

Done differently from the Compose file; check they suit the app.

- archivebox: environment BASE_URL takes its value from the host running Compose; dropped
- archivebox: environment PGID takes its value from the host running Compose; dropped
- archivebox: environment PUID takes its value from the host running Compose; dropped
- archivebox: environment SERVER_SECURITY_MODE takes its value from the host running Compose; dropped
- archivebox: the folder ./data is the Service volume "data", kept in a Storage Space
- archivebox: the volume tmp is the Service volume "tmp", kept in a Storage Space
- restart: policies are replaced by Maître's: each container restarts when it fails

## Notes

- project: https://github.com/ArchiveBox/ArchiveBox, from the image's source label; its stars are the entry's popularity
- Podman's Quadlet is not installed here, so it has not read the units; `maitre catalog-check` does, on a Node or in CI

## Edited by hand

After the conversion, for the Catalog:

- The source is ArchiveBox's own Compose file at its v0.9.77 tag, not CasaOS's. CasaOS's app pins 0.7.4 with separate scheduler, Sonic search and noVNC containers; `catalog outdated` moves 0.7.4 to 0.9.77, the newest of its series, and from 0.9 ArchiveBox schedules its crawls and searches inside its one container, as the project's file says ("No separate containers are needed for sonic or scheduled archiving"). The entry is one container; noVNC, which has no login, is left out.
- The image is pinned to 0.9.77, the file's `latest` at the same digest.
- The summary and description are in the Catalog's words; name: ArchiveBox.
- The administrator is made at first start from the settings ADMIN_USERNAME (default admin) and ADMIN_PASSWORD (made up at install), the keys the file has commented out.
- BASE_URL is `http://{{ .Name }}.local`. Left empty, ArchiveBox listening on 0.0.0.0 routes by `*.localhost` subdomains, which the Service's address is not; with BASE_URL on an ordinary host, its default SERVER_SECURITY_MODE=auto serves everything from that one host and replays archived pages without their scripts.
- PERMISSIONS=private: snapshots and the index are seen only by those signed in, where ArchiveBox's default (PUBLIC_INDEX=True) lists them to anyone. PUID and PGID are dropped: the image starts as root and its entrypoint makes the data folder its archivebox user's (uid 911), so the volumes need no `U`.
- The volume tmp, where the server and one-off commands share their runners, is `scratch: temporary`. data is `size: large`.
- The [Service] TasksMax= the converter flagged is not carried over: PidsLimit=2048, from the file's pids_limit, already limits the container.
- Health is /health/, the image's own health check's path.
