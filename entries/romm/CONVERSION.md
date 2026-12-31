# Conversion of RomM

From `docker-compose.yml`, by `maitre catalog add`.

## Changed for you

Done differently from the Compose file; check they suit the app.

- The password written into romm's DB_PASSWD and romm-db's MARIADB_PASSWORD and romm-db's MARIADB_ROOT_PASSWORD is the setting DB_PASSWD, made up at install
- romm: deploy.resources reservations (MemoryLow=) are dropped; Maître sets no reservations
- romm: container_name "romm" is dropped; Maître names the container, and other containers reach it as "romm"
- romm: CasaOS's /DATA/AppData/romm/resources is the Service volume "resources", kept in a Storage Space
- romm: CasaOS's /DATA/AppData/romm/redis-data is the Service volume "redis_data", kept in a Storage Space
- romm: CasaOS's /DATA/AppData/romm/library is the Service volume "library", kept in a Storage Space
- romm: CasaOS's /DATA/AppData/romm/assets is the Service volume "assets", kept in a Storage Space
- romm: CasaOS's /DATA/AppData/romm/config is the Service volume "config", kept in a Storage Space
- romm-db: container_name "romm-db" is dropped; Maître names the container, and other containers reach it as "romm-db"
- romm-db: CasaOS's /DATA/AppData/romm/mysql is the Service volume "mysql", kept in a Storage Space
- romm waits for romm-db's health check through Notify=healthy, instead of compose2quadlet's polling loop, which would run on the Node
- restart: policies are replaced by Maître's: each container restarts when it fails

## Notes

- project: https://github.com/rommapp/romm, from the image's source label; its stars are the entry's popularity
- Podman's Quadlet is not installed here, so it has not read the units; `maitre catalog-check` does, on a Node or in CI

## Edited by hand

After the conversion, for the Catalog:

- The summary and description are shorter, in the Catalog's words.
- The components are named app and db, not after CasaOS's containers; the app reaches the database at db, and waits for its health check.
- ROMM_AUTH_SECRET_KEY is made up at install as 32 bytes in hex, as RomM's docs ask (`openssl rand -hex 32`); the file left it empty.
- The IGDB, ScreenScraper, SteamGridDB and RetroAchievements keys are optional settings with no default; the file wrote them as `""`, which is two quote characters, not empty. HASHEOUS_API_ENABLED is true, as in RomM's own example, so metadata works with no key.
- The database's root password is random (MARIADB_RANDOM_ROOT_PASSWORD) rather than the app's password; RomM uses only romm-user.
- The library is the shared volume "library", a folder the person picks (`:z`), so ROMs can be added from Files.
- The image runs as root, so its volumes need no `U`.
- Health is /api/heartbeat.
