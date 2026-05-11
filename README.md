# AI Senior Associate — Releases

This repository hosts the Windows installer binaries and the auto-update manifest for the AI Senior Associate pilot tool.

The product source code lives in a private repository. This public repository exists only because the deployed application needs unauthenticated read access to `manifest.json` and to release assets in order to perform self-updates.

## What's here

- `manifest.json` — current version pointer. The installed application polls this on launch to determine whether an update is available. Schema: `latest_version`, `download_url`, `checksum_sha256`, `release_notes_url`, `force_update`.
- Releases (under the **Releases** tab) — versioned Windows installers, each as a single `.exe`.

## For end users

You don't need to interact with this repository. The application checks for updates automatically and prompts you when one is available.

If you need to download a release manually, use the **Releases** tab and download the `.exe` file directly.

## Pilot status

Versions:
- `v0.1.0` — first Doris pilot ship.
- `v0.1.1` — internal updater-test build.

This is a closed pilot. Distribution and use are scoped to the named pilot user under the terms of the deployment agreement.

## Contact

For support or questions, contact Modular Solutions Group via your deployment channel.
