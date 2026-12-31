# Conversion of Silverbullet

From `compose.yml`, by `maitre catalog add`.

## Needs a person

The entry is unfinished until these are decided and its `unfinished:` list is removed.

- Write the entry's summary and description

## Changed for you

Done differently from the Compose file; check they suit the app.

- silverbullet: the folder ./data is the Service volume "data", kept in a Storage Space
- restart: policies are replaced by Maître's: each container restarts when it fails

## Notes

- project: https://github.com/silverbulletmd/silverbullet, from the image's source label; its stars are the entry's popularity
- Podman's Quadlet is not installed here, so it has not read the units; `maitre catalog-check` does, on a Node or in CI

## Edited by hand

After the conversion, for the Catalog:

- The Compose file is the one in SilverBullet's Docker page at its 3.0.1 tag, the release the entry pins; its `latest` is pinned to 3.0.1.
- The summary and description are in the Catalog's words. name: SilverBullet.
- There is no SB_USER setting. SilverBullet 3 dropped single-space mode: SB_USER is read only to migrate an old data folder, and a new one starts SilverBullet's setup wizard, which makes the administrator on the first visit. The description says so.
- The image runs as root, and its entrypoint runs SilverBullet as the owner of /data, which the Node makes as root, so the volume needs no `U`.
- Health is /.instance, which the image's own health check also asks.
- The icon is dashboard-icons' PNG; the pack has no SVG of it.
