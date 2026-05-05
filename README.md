# Synap Reader Releases

Distribution-only repository for [Synap Reader](https://github.com/NextSpark-js/synap) — a lightweight Markdown reader.

Each release contains:

- **macOS DMG** installers (Apple Silicon + Intel)
- **Windows MSI** installer (coming soon)
- `latest.json` — auto-update manifest consumed by installed clients
- `*.app.tar.gz` + `.sig` — updater payloads (signed with our minisign key)

The application source lives in the [main monorepo](https://github.com/NextSpark-js/synap/tree/main/synap-reader). This repo only ships compiled artifacts and the auto-update manifest.

## Auto-update

Installed clients poll `https://github.com/NextSpark-js/synap-reader-releases/releases/latest/download/latest.json` on startup. When a newer version is published, the in-app banner offers a one-click download + install.

Updates are verified via minisign — only artifacts signed with the matching public key (embedded in the app at compile time) are accepted.
