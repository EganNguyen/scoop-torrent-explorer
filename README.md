# Scoop bucket for Torrent Explorer

```powershell
scoop bucket add torrent-explorer https://github.com/EganNguyen/scoop-torrent-explorer
scoop install torrent-explorer
```

Requirements: Windows 10/11, 64-bit or ARM64.

Downloads come from the public
[torrent-explorer-release](https://github.com/EganNguyen/torrent-explorer-release)
repository; source stays private.

The archive ships the app and its `player\` folder together, so Scoop extracts
both in place and the builtin mpv player works. Scoop installs per user under
`%USERPROFILE%\scoop` — no admin prompt.

Upgrade and uninstall:

```powershell
scoop update
scoop update torrent-explorer
scoop uninstall torrent-explorer
```

The manifest is bumped automatically by the release workflow on every release.
Windows builds are unsigned, so SmartScreen may warn the first time the app is
launched.
