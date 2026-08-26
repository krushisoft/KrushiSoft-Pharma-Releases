# KrushiSoft-Pharma — Releases

Installers and update feeds for **Pharma by KrushiSoft**.

This repository holds no source. It exists so that installed copies can read
their update feed without a token: release assets on a private repository
answer 404 to an unauthenticated request, and the application in a shop has no
credentials to offer. The source stays private in `KrushiSoft-Pharma`; only the
built artefacts and their `latest*.yml` land here.

Published by `electron-builder` — see `publish:` in the source repository's
`electron-builder.yml`. Nothing here is edited by hand.

## Files in a release

| File | What reads it |
| --- | --- |
| `*-Setup-*.exe` | Windows installer, and what an update downloads |
| `*-Setup-*.dmg` | macOS installer — download and install by hand |
| `latest.yml` | `electron-updater` on Windows |
| `latest-mac.yml` | `electron-updater` on macOS |
| `*.blockmap` | differential download, so a point release is a few MB |

**Old releases are kept deliberately.** A shop's database migrates forward and
refuses to open on an older build, so rolling one back needs the previous
installer still to be here. Do not tidy them away.
