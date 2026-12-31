# Conversion of Kanboard

From `docker-compose.yml`, by `maitre catalog add`.

## Needs a person

The entry is unfinished until these are decided and its `unfinished:` list is removed.

- The web page is taken to be app's port 80, of 2 published ports; confirm web.component and web.port
- Write the entry's summary and description

## Changed for you

Done differently from the Compose file; check they suit the app.

- app: container_name "kanboard" is dropped; Maître names the container, and other containers reach it as "app"
- app: the volume data is the Service volume "data", kept in a Storage Space
- app: the volume plugins is the Service volume "plugins", kept in a Storage Space
- app: the volume certs is the Service volume "certs", kept in a Storage Space
- restart: policies are replaced by Maître's: each container restarts when it fails

## Notes

- project: https://github.com/kanboard/kanboard, from the image's source label; its stars are the entry's popularity
- Podman's Quadlet is not installed here, so it has not read the units; `maitre catalog-check` does, on a Node or in CI

## Edited by hand

After the conversion, for the Catalog:

- The Compose file is Kanboard's docker-compose.sqlite.yml at its v1.2.60 tag, the release the entry pins; its `${KANBOARD_IMAGE:-kanboard/kanboard:latest}` is pinned to v1.2.60.
- The summary and description are in the Catalog's words. The description gives the default login, admin/admin, and says to change it.
- The page is port 80. Port 443 and the certs volume (/etc/nginx/ssl) are dropped: Maître's exposure gives HTTPS, so the app's own certificate is not used.
- The image starts as root and its entrypoint chowns both volumes to nginx itself, so they need no `U`. Without the certs volume it makes a new self-signed certificate at each start, for the unpublished 443.
- Health is /healthcheck.php, which the image's own health check also asks.
