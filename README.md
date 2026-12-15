# Store Manager: releases

Golden Technologies' Store Manager for Windows: the till, stock, staff check-in, camera recording and camera checks
for small shops and kiosks, on the shop computer, with the app for the owner's phone.

This repository holds only the installers and the update files. Installed copies check here for updates.

* **Download:** the [latest release](https://github.com/Kim-G7/Store-Manager-releases/releases/latest), file
  `Store-Manager-Setup-<version>.exe` (Windows 10 or 11, 64-bit). It installs for the current Windows user (no
  administrator needed) and brings everything the shop computer needs: the shop server, the camera checks (Python and
  OpenCV) and ffmpeg for recording.
* **First start:** choose what the computer is: the shop computer, a till or laptop that connects to it, or the demo
  (a made-up shop to try everything).
* **Updates:** each release has `update.json` (version, file, size, SHA-512). An installed copy only runs an
  installer whose size and SHA-512 match it. Once Store Manager's update key is in use, `update.json` is also signed
  (Ed25519) and installed copies take only signed updates.

ffmpeg is FFmpeg 6.1.1 (GPL v3); its licence and where its source is are in the installed app's `resources\ffmpeg`
folder.

**Publishing:** push a new installer with its `update.json` and the
[Publish a release](.github/workflows/publish.yml) workflow checks the installer against `update.json` (size and
SHA-512) and makes the `v<version>` release with both files. A version is only released once. The older releases
are then removed (their tags stay), so only the newest installer is offered here.
