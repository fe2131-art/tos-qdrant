# Qdrant for TOS 7 (TerraMaster App Center package)

A TOS 7 **Docker application package** for [Qdrant](https://qdrant.tech/) —
a high-performance, open-source vector database and vector search engine — for TerraMaster NAS devices running TOS 7.0+.

Qdrant is a high-performance, open-source vector database and vector search engine for AI applications. Store, search and manage high-dimensional vectors with payload filtering through a REST API and a built-in web dashboard — all data stays in the app's data folder on your NAS. Packaged from the official Qdrant Docker image (Apache-2.0 license). No authentication is set up by default: set an API key with the QDRANT__SERVICE__API_KEY environment variable, or keep the app on a trusted network.

## Package contents

The submitted package (`qdrant-fe2131art.tar.gz`, attached to this repository's
Releases) follows the TOS 7 Application Development Guide, Chapter 9
(Docker Development) and contains exactly four files:

| File | Description |
|---|---|
| `config.ini` | Application metadata (JSON) |
| `qdrant-fe2131art.lang` | Multilingual listing text (26 languages) |
| `qdrant-fe2131art.svg` | Application icon (original artwork, drawn for this package) |
| `docker-compose.yml` | Container orchestration (Compose Spec 3.8) |

The package runs the **official upstream Docker image**
`qdrant/qdrant:1.20.3` (multi-architecture: `linux/amd64` +
`linux/arm64`), pinned to a fixed version tag. It runs as root by design (the image's own mode; the entrypoint does no privilege drop), uses no privileged mode and no host networking, and stores all
data under the TOS application data root (`DockerAppData/qdrant-fe2131art/`):

- `data/` — collections, vectors and WAL (`/qdrant/storage`)
- `snapshots/` — collection snapshots (`/qdrant/snapshots`)

Web UI port: **18094** (host) → 6333 (container). The image ships no HTTP client, so the health check is a bash `/dev/tcp` probe of the upstream `/readyz` endpoint.

Separate packages are provided per architecture (the only difference is the
`platform` field in `config.ini`, as required by the TOS Developer Platform):

- `qdrant_x86_64.tar.gz` — for x86_64 TNAS models
- `qdrant_aarch64.tar.gz` — for ARM64 TNAS models (requires the TOS
  built-in Docker Manager / DockerEngine app)

Both packages pass the official `TOSAppSelfTestingTool` v1.0.3-beta
specification check (`-c`) with "check passed" (29/29 rules, 0 warnings).

## Security note

This package ships with no API key by default (the upstream default): set one with the `QDRANT__SERVICE__API_KEY` environment variable, or keep the app on a trusted network. The gRPC API (port 6334) is not mapped — only the REST API and dashboard are exposed.

## First run

1. Install **DockerEngine** from the TOS App Center (required dependency).
2. Install this app from the App Center and open it.
3. Open the built-in web dashboard or talk to the REST API on the app's port.

## Building the package

```bash
python3 build_packages.py --app qdrant --publisher "<your registered developer name>"
```

This regenerates `dist/qdrant/<platform>/qdrant-fe2131art.tar.gz`
(plus `.sha256`) from the sources in `src/`. The publisher string must
match the developer name registered on the
[TOS Developer Platform](https://developer.terra-master.com).

## Support

Questions and issues about **this package** (not the upstream project):
please open an issue in this repository.

Upstream project: https://qdrant.tech/documentation/

## License & attribution

Qdrant is developed by Qdrant Solutions GmbH and contributors and is licensed
under the **Apache License 2.0**. The full upstream license text is included in
this repository as `upstream-LICENSE.txt`; the upstream source code is
available at https://qdrant.tech/documentation/.

This repository contains only the TOS packaging files (metadata, listing
text, icon, compose configuration and the build script), provided under
the MIT License as well. "Qdrant" is the name of the upstream
open-source project; this package is a community packaging of it for
TerraMaster TOS and is not an official Qdrant project release.

## Privacy policy

Privacy policy: this package stores all application data only in its TOS data folder on this NAS. The packager collects no personal data. Retention period: data is retained only until the user deletes it in the application or uninstalls with data deletion; nothing is retained by the packager. User rights: users can access, correct and delete all of their data at any time through the application and the NAS file manager. Deletion channel: delete the data in the application, remove the app data folder in the NAS file manager, or uninstall with data deletion. Third-party sharing: no data is shared with third parties except as stated in the third-party API disclosure below, and the data actually sent at runtime is limited to what that disclosure states. Security measures: keep the NAS and this application updated, protect the NAS account with a strong password, and use the application on a trusted network. Privacy policy URL: https://github.com/fe2131-art/tos-qdrant#privacy-policy

## Third-party API disclosure

Third-party API disclosure: this packaging adds no third-party API calls, analytics or telemetry of its own. Any external connections are made by the upstream application itself as part of its own features (such as integrations, notifications or update checks that the user configures or enables), sending only the data needed for those features to the destinations involved; see the upstream documentation linked above for details.
