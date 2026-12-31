# Conversion of Copyparty

From `docker-compose.yml`, by `maitre catalog add`.

## Needs a person

The entry is unfinished until these are decided and its `unfinished:` list is removed.

- copyparty mounts the Node's own folder /path/to/your/fileshare/top/folder; point it at a Service volume, or keep it and declare it under grants: with why
- Write the entry's summary and description

## Changed for you

Done differently from the Compose file; check they suit the app.

- copyparty: container_name "copyparty" is dropped; Maître names the container, and other containers reach it as "copyparty"
- copyparty: the folder ./. is the Service volume "v", kept in a Storage Space

## Notes

- project: https://github.com/9001/copyparty, from the image's source label; its stars are the entry's popularity
- Podman's Quadlet is not installed here, so it has not read the units; `maitre catalog-check` does, on a Node or in CI

## Edited by hand

After the conversion, for the Catalog:

- The Compose file is the project's basic example at its v1.20.29 tag, the release the entry pins; the image is copyparty's own `copyparty/ac` (thumbnails and transcoding with FFmpeg), at 1.20.29 rather than `latest`, which had the same digest.
- The summary and description are in the Catalog's words; name: copyparty, as the project writes it.
- The file's /path/to/your/fileshare/top/folder is the shared volume "files", a folder the person picks (`:z`), so Files and other Services see what is uploaded. The file's `./` is the volume "config", at /cfg.
- The account is made from settings, since copyparty keeps accounts in its config: ADMIN_USER (default admin) and ADMIN_PASSWORD, made up at install, are passed as `-a user:password`, and `-v /w::rwmda,user` shares the files with that user alone. With a volume given, copyparty's default of read and write for anyone is gone, so a visitor who has not signed in has no access. The image's own config still reads every .conf file in /cfg, for more accounts.
- `--hist /cfg/hists` keeps copyparty's index and thumbnails in the config volume instead of a .hist folder in the person's files; `-e2dsa -e2ts`, as in the project's example config, index the files and their media tags for search.
- `--xff-src lan` trusts the X-Forwarded-For of Maître's proxy, so copyparty sees each client's address and its ban after wrong passwords does not lock everyone out.
- `user: 1000:1000` is dropped: the image runs as root, which writes the Node's volume folders and a shared folder as they are, so the volumes need no `U`.
- LD_PRELOAD, which the file sets to a library name that does not exist (to leave mimalloc off), is dropped.
- Health is /.cpr/ico/health, an icon copyparty serves to anyone; the file's check asks `/`, which answers 403 when visitors have no access.
