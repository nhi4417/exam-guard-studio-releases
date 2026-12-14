# Exam Guard Studio Releases

Public release channel for **Exam Guard Studio**, the Windows desktop app for educators.

This repository contains only installers and auto-update manifests. Application source code lives
in a separate private repository.

## Channels

| Channel     | Manifest endpoint                                                                    | Build tag                     | Pointer tag         |
| :---------- | :----------------------------------------------------------------------------------- | :---------------------------- | :------------------ |
| development | `https://github.com/nhi4417/exam-guard-studio-releases/releases/download/channel-development/latest.json` | `v<version>`, e.g. `v0.0.1-dev.208` | `channel-development` |
| staging     | `https://github.com/nhi4417/exam-guard-studio-releases/releases/download/channel-staging/latest.json`     | `v<version>`, e.g. `v1.2.3-rc`      | `channel-staging`     |
| production  | `https://github.com/nhi4417/exam-guard-studio-releases/releases/download/channel-production/latest.json`  | `v<version>`, e.g. `v1.2.3`         | `channel-production`  |

The endpoint never changes: `latest.json` is uploaded again to the channel pointer release on every
build and points to the installer attached to the versioned release.

## Rules

- Development and staging are published as **prereleases** and never become the repository's latest
  release.
- `production` is the only channel that becomes `latest`.
- Installers are built from the private repository with
  `npx nx run studio-desktop:publish --configuration=<channel>`.
- Every installer has a matching `.sig` (Tauri updater signature). Never commit binaries to this
  repository.
- Do not edit `latest.json` by hand; the release script regenerates it.

## Release assets

```
Exam Guard Studio - Development_<version>_x64-setup.exe
Exam Guard Studio_<version>_x64-setup.exe
```

GitHub rewrites spaces in asset names, so always read the download URL from the release asset
instead of constructing it from the local file name.
