# Conversion of JDownloader2

From `docker-compose.yml`, by `maitre catalog add`.

## Needs a person

The entry is unfinished until these are decided and its `unfinished:` list is removed.

- The setting JDOWNLOADER_HEADLESS has no default; give one, or it is asked for empty at install
- The setting MYJDOWNLOADER_DEVICE_NAME has no default; give one, or it is asked for empty at install
- The setting MYJDOWNLOADER_EMAIL has no default; give one, or it is asked for empty at install

## Changed for you

Done differently from the Compose file; check they suit the app.

- jdownloader2: container_name "jdownloader2" is dropped; Maître names the container, and other containers reach it as "jdownloader2"
- jdownloader2: CasaOS's /DATA/AppData/jdownloader2/config is the Service volume "config", kept in a Storage Space
- jdownloader2: CasaOS's shared /DATA/Downloads is the shared volume "downloads"; the user picks the folder at install
- restart: policies are replaced by Maître's: each container restarts when it fails
- MYJDOWNLOADER_PASSWORD is made up at install
- PGID, which CasaOS sets itself, defaults to "1000"
- PUID, which CasaOS sets itself, defaults to "1000"

## Notes

- No project: for the entry's popularity; add the app's repository on GitHub, Codeberg or GitLab
- Podman's Quadlet is not installed here, so it has not read the units; `maitre catalog-check` does, on a Node or in CI

## Edited by hand

After the conversion, for the Catalog:

- The summary and description are shorter, in the Catalog's words, and say that JDownloader itself is freeware, not open source; the jlesage image is MIT.
- name: JDownloader 2; project: https://github.com/jlesage/docker-jdownloader-2, the image's repository, since JDownloader is not developed in public.
- The image is pinned to v26.12.2, the tag `latest` was at.
- The page is jlesage's web VNC on port 5800. Ports 5900 (plain VNC) and 3129 (MyJDownloader direct connection) are not published on the Node; the web page and MyJDownloader's relay need neither.
- JDOWNLOADER_HEADLESS and MYJDOWNLOADER_DEVICE_NAME are gone: headless would hide the window the page shows, and the device name is set in JDownloader. The MyJDownloader email and password are optional settings with no default, since they are an account you have, not a password to make up.
- USER_ID and GROUP_ID are 1000, not settings.
- The icon is dashboard-icons' PNG, scaled down from 497 pixels wide to 165 so it is 38 KiB; the pack's SVG is over the size limit.
- Health is `/`.
