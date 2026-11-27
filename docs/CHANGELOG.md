# Changelog

## Unreleased (2026-11-26)

### Fixed

- Pterodactyl Egg: `EJS_COMMIT` now defaults to `auto` and installs the `yt-dlp/ejs` commit pinned by the installed `yt-cipher` revision (`ARG EJS_COMMIT=` in its `Dockerfile`). The previous fixed commit `cd4e87f` was older than the one current `yt-cipher` expects, so the cipher solver failed with `TypeError: a.addOnDisposeCallback is not a function` on new YouTube players and every YouTube client failed to load tracks. Existing servers must set `EJS_COMMIT` to `auto` in **Startup** and reinstall (see `pterodactyl/README.md`).
