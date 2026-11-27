# Zulu Lavalink Stack Pterodactyl Egg

This Egg runs Lavalink, `youtube-source`, `yt-cipher`, and the Zulu Media plugin in one Pterodactyl server. It supports Linux AMD64 nodes only.

## Runtime layout

Portable runtime dependencies persist in the server volume instead of relying on packages installed in the temporary Pterodactyl installer container:

```text
/home/container/
├── bin/
│   ├── deno
│   ├── ffmpeg
│   ├── ffprobe
│   └── yt-dlp
├── data/zulu-media/
├── plugins/zulu-media-plugin.jar
├── yt-cipher/
├── application.yml
├── Lavalink.jar
└── start-zulu-stack.sh
```

The installer extracts only the `ffmpeg` and `ffprobe` executables from the static FFmpeg distribution. The bundled VMAF models and documentation are intentionally omitted to keep installation disk usage low.

## Import and install

1. Import `egg-zulu-lavalink-stack.json` into the desired Pterodactyl nest.
2. Create a server using the `Java 21` image supplied by the Egg.
3. Set a strong, unique `LAVALINK_PASSWORD`.
4. Set a strong, unique `ZULU_MEDIA_API_TOKEN`; do not reuse the Lavalink password.
5. Optionally set `YT_CIPHER_API_TOKEN`.
6. Run the Pterodactyl install or reinstall operation.
7. Upload the plugin JAR through the file manager or SFTP using this exact path and name:

   ```text
   /home/container/plugins/zulu-media-plugin.jar
   ```

8. Ensure the main allocation port is reachable by the Zulu application. Port `8001` is loopback-only and does not need another allocation.
9. Start the server.

The Egg never downloads or builds the Zulu Media plugin. Its startup validation stops with a clear error when `plugins/zulu-media-plugin.jar` is absent. Upload the JAR again after any Pterodactyl reinstall that clears the server volume.

The hidden `GITHUB_USER` and `GITHUB_OAUTH_TOKEN` variables remain optional and are used only to avoid GitHub API rate limits while downloading public dependencies. They are not used to obtain the Zulu Media plugin.

## yt-cipher and yt-dlp/ejs

`yt-cipher` solves YouTube signature and `n` challenges with a patched copy of [yt-dlp/ejs](https://github.com/yt-dlp/ejs). Each `yt-cipher` revision expects the `ejs` commit pinned as `ARG EJS_COMMIT=` in its own `Dockerfile`; an older `ejs` cannot solve newer YouTube player scripts and fails with errors such as `TypeError: a.addOnDisposeCallback is not a function`, after which Lavalink reports `Remote cipher service request to resolve URL failed with status code: 500` and `All clients failed to load the item`.

The hidden `EJS_COMMIT` variable defaults to `auto`: the installer reads the commit from the installed `yt-cipher/Dockerfile`, so `yt-cipher` and `ejs` always stay in sync. A 40-character commit hash is still accepted as an explicit override (the installer validates the format, because a Laravel `regex` rule containing `|` breaks Pterodactyl's rule parser and returns HTTP 500); the installer prints a warning when it differs from the commit pinned by `yt-cipher`.

When YouTube playback starts failing with cipher errors:

1. Re-import `egg-zulu-lavalink-stack.json` so the Egg uses the current defaults.
2. Servers created before `auto` existed keep their stored value. In the admin panel, open the server, go to **Startup**, and set `EJS_COMMIT` to `auto`.
3. Run **Reinstall**. The installer marks the volume as a Git `safe.directory`, because the root installer container would otherwise reject the existing `yt-cipher` checkout owned by the server user (`fatal: detected dubious ownership`) and stop before updating it.
   The installer always recreates `yt-cipher/ejs` from scratch, so a damaged `ejs/.git` cannot make Git operate on the parent `yt-cipher` repository.
   The install log shows `Using yt-dlp/ejs commit <hash>.`; it should match the latest `ARG EJS_COMMIT=` in `yt-cipher`. Back up `plugins/zulu-media-plugin.jar` first if the reinstall clears it.

## Validation

Pterodactyl considers startup complete when Lavalink logs `Started Launcher in`. Once running, verify the complete media stack:

```bash
curl \
  -H 'Authorization: your-lavalink-password' \
  -H 'X-Zulu-Media-Token: your-zulu-media-token' \
  'http://your-server:2333/plugins/zulu-media/v1/health'
```

The health response should report `yt-dlp`, FFmpeg, storage, and queue status. The installation also checks the versions of Deno, yt-dlp, FFmpeg, and FFprobe before it finishes; the Java 21 runtime is supplied by the server image.

## Maintaining the generated Egg

Edit `install.sh` or `generate_egg.py`, then regenerate the importable JSON:

```bash
python3 pterodactyl/generate_egg.py
```

Do not edit the generated JSON by hand.
