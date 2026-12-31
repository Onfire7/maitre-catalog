# Conversion of SiYuan Note

From `docker-compose.yml`, by `maitre catalog add`.

## Changed for you

Done differently from the Compose file; check they suit the app.

- siyuan-note: deploy.resources reservations (MemoryLow=) are dropped; Maître sets no reservations
- siyuan-note: container_name "siyuan-note" is dropped; Maître names the container, and other containers reach it as "siyuan-note"
- siyuan-note: CasaOS's /DATA/AppData/siyuan/workspace is the Service volume "workspace", kept in a Storage Space
- restart: policies are replaced by Maître's: each container restarts when it fails

## Notes

- No project: for the entry's popularity; add the app's repository on GitHub, Codeberg or GitLab
- Podman's Quadlet is not installed here, so it has not read the units; `maitre catalog-check` does, on a Node or in CI

## Edited by hand

After the conversion, for the Catalog:

- The summary and description are in the Catalog's words; the id is siyuan and the name SiYuan.
- The access code SiYuan refuses to start without is the setting ACCESS_AUTH_CODE, made up at install, not the file's `casaos`. It reaches SiYuan as SIYUAN_ACCESS_AUTH_CODE, which its README gives as the alternative to `--accessAuthCode`, so the code is not on the process's command line.
- The command is dropped: `--workspace=/siyuan/workspace/` is the entrypoint's default.
- PUID and PGID are dropped; the entrypoint's defaults are the file's 1000. The image starts as root and its entrypoint chowns the workspace to that user before dropping to it, so the volume needs no `U`.
- TZ is a time zone setting; the image's default is Asia/Shanghai.
- project: https://github.com/siyuan-note/siyuan. Health is /api/system/version, which needs no access code.
