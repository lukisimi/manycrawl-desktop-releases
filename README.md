# Manycrawl Desktop — releases

Published builds of **Manycrawl Desktop**, plus the `latest-mac.yml` manifest the in-app
auto-updater polls. No source code lives here.

## Download

Get the newest build from the [Releases](../../releases) page:

| Mac | File |
|---|---|
| Apple Silicon (M1–M4) | `Manycrawl-Desktop-<version>-arm64.dmg` |
| Intel | `Manycrawl-Desktop-<version>.dmg` |

Builds are signed with a Developer ID certificate and notarized by Apple, so they open
without a Gatekeeper warning.

## Note for maintainers

Asset filenames **must match the `url:` entries in `latest-mac.yml` exactly** — hyphens,
not spaces (`Manycrawl-Desktop-0.1.4-mac.zip`). `electron-builder` writes hyphenated names
into the manifest but only renames the files during its own `dist:publish` step; a manual
upload does not, and GitHub additionally turns spaces in asset names into dots. A mismatch
makes the updater request a URL that 404s, and auto-update then fails silently.

Upload the `.blockmap` files and `latest-mac.yml` alongside the artifacts — the updater
needs them.
