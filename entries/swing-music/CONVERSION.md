# Conversion of Swing Music

From `docker-compose.yml`, by `maitre catalog add`.

## Changed for you

Done differently from the Compose file; check they suit the app.

- swingmusic: container_name "swingmusic" is dropped; Maître names the container, and other containers reach it as "swingmusic"
- swingmusic: CasaOS's /DATA/AppData/swing-music/config is the Service volume "config", kept in a Storage Space
- swingmusic: CasaOS's shared /DATA/Media/Music is the shared volume "music"; the user picks the folder at install
- restart: policies are replaced by Maître's: each container restarts when it fails

## Notes

- No project: for the entry's popularity; add the app's repository on GitHub, Codeberg or GitLab
- Podman's Quadlet is not installed here, so it has not read the units; `maitre catalog-check` does, on a Node or in CI

## Edited by hand

After the conversion, for the Catalog:

- The summary and description are shorter, in the Catalog's words.
- project: https://github.com/swingmx/swingmusic.
- The shared music folder is mounted read-only (`:z,ro`): Swing Music only reads it.
- Health is `/`.
