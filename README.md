# Nova for Windows

Nova is a desktop game launcher with a searchable offline catalog, Steam artwork, a personal library and download management.

**Windows 10 or 11 · x64**

- [Download Nova Setup](https://github.com/Charger1258/nova-releases/releases/latest/download/Nova-Setup-x64.exe) — installs for the current user and adds a Start menu shortcut.
- [Download the portable ZIP](https://github.com/Charger1258/nova-releases/releases/latest/download/Nova-Windows-x64.zip) — extract the entire folder and open `Nova.exe`. Keep `_internal` beside it.
- [Release notes and SHA-256 checksums](https://github.com/Charger1258/nova-releases/releases/latest)

## Getting started

Search the included catalog offline. For live search, artwork, updates and downloads, set up your own SOCKS5 proxy or connected NordLynx adapter in Settings. No service account or games are included. SOCKS5 alone does not encrypt traffic. Only download and share files you have permission to use. Treat third-party installers as untrusted.

## Launcher updates

Nova checks for new stable versions on startup and every 12 hours while connected. It verifies a signed release manifest and the installer's SHA-256 digest. You approve installation before Nova closes. You can disable automatic checks and downloads in Settings.

Portable users can run Setup to switch to an installed copy, or extract the newest ZIP into a fresh folder to stay portable. Close the old version first. Both editions keep your existing profile under `%APPDATA%\repack-radar`.

The installer does not carry a Windows Authenticode certificate. Windows may show an unknown publisher warning. Download only from this repository and compare the file hash with `SHA256SUMS.txt`.

This repository distributes Windows builds and update metadata. The automatically generated GitHub source archives contain only this public repository's files.
