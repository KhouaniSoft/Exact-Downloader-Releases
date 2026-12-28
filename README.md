# Exact Downloader

Download video and audio from YouTube and hundreds of other sites. A Windows app.

This repository only holds the installers. The app checks it to find out when a new version is out.

## Download

Get `Exact-Downloader-Setup-<version>.exe` from the [latest release](https://github.com/KhouaniSoft/Exact-Downloader-Releases/releases/latest).

- Needs 64-bit Windows 10 or later.
- By default it installs in Program Files for every user, so Windows asks for administrator rights.
  Choose "Install for me only" to install it without them.
- The first time it opens, the app downloads the programs it needs (yt-dlp, ffmpeg, deno and aria2c) from their
  official sites, about 107 MB, and checks each one with its SHA-256.
- Windows may warn that the publisher is unknown: choose More info > Run anyway.

Each release lists the SHA-256 of its installer, to check that the file was not changed.

## Updates

Once a day at most, the app looks here for a newer version and asks before installing it.
You can turn this off in Settings > General.

## License

MIT License. See [LICENSE](LICENSE).
