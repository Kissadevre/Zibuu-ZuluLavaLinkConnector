# Changelog

## Unreleased (2026-11-26)

### Fixed

- Pterodactyl Egg: `EJS_COMMIT` now defaults to `auto` and installs the `yt-dlp/ejs` commit pinned by the installed `yt-cipher` revision (`ARG EJS_COMMIT=` in its `Dockerfile`). The previous fixed commit `cd4e87f` was older than the one current `yt-cipher` expects, so the cipher solver failed with `TypeError: a.addOnDisposeCallback is not a function` on new YouTube players and every YouTube client failed to load tracks. Existing servers must set `EJS_COMMIT` to `auto` in **Startup** and reinstall (see `pterodactyl/README.md`).
- Pterodactyl Egg: the `EJS_COMMIT` rule no longer uses a regex with `|`, which Laravel split into broken rules and made the panel return HTTP 500 when saving server startup variables; the installer now validates the value instead.
- Pterodactyl Egg: reinstalls no longer stop at `Installing yt-cipher...` with `fatal: detected dubious ownership`; the root installer now trusts the existing checkouts with `git config --global --add safe.directory '*'`, so `yt-cipher` and `ejs` are actually updated.
- Pterodactyl Egg: the installer always recreates the shallow `yt-cipher/ejs` checkout and verifies it is its own repository; a damaged `ejs/.git` without `refs/` previously made Git check `ejs` out over the parent `yt-cipher` repository, leaving `scripts/patch-ejs.ts` missing.
