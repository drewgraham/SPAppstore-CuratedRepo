# CarPlay Full 0.8.5 — package provenance / independent rebuild

Checked 31 December 2026. This review concerns exact published bytes only. It is not a safety certification; no native application was executed, no vehicle was contacted and no repository was modified.

## Immutable identities

- Catalogue snapshot: aaayd/SPAppstore-Repo commit `60c26d1207817bed81688f358b31a66d6dcdf2f3`. [Pinned index](https://github.com/aaayd/SPAppstore-Repo/blob/60c26d1207817bed81688f358b31a66d6dcdf2f3/spappstore.json).
- Package path `packages/0x000000DB-0.8.5.zip`; 483,663 bytes. Actual SHA-256 `cd87cdbd5c837a7399b3253c8deb66a02a8a2432534badad7f292ad9132c8266` matches catalogue. [Pinned package](https://github.com/aaayd/SPAppstore-Repo/blob/60c26d1207817bed81688f358b31a66d6dcdf2f3/packages/0x000000DB-0.8.5.zip).
- [Catalogue addition commit](https://github.com/aaayd/SPAppstore-Repo/commit/b965cc7d70be237ea5cd7229ce0e345d4b60360f) explicitly names both source pins and says not run in a car yet. GitHub API marks unsigned.
- App: [de2f8576875f25869a7d3451c4e3d74cbdfdd083](https://github.com/nis057489/Sensus_Fullscreen_Carplay/commit/de2f8576875f25869a7d3451c4e3d74cbdfdd083), `map-look` development branch, `app.conf` version 45/0.8.5. Main/testing a12ed15 at 0.8.1, repository release and tag APIs empty. Git and API show unsigned app commit. Core submodule pin [2aece26fdbdfb0b088acca18300fde9b63373eed](https://github.com/nis057489/Sensus-CarPlay-Core/commit/2aece26fdbdfb0b088acca18300fde9b63373eed), unsigned. Source checkouts remained unchanged (apart from untracked build output).
- Embedded `store.json` names 0.8.5 a test version not tested on a car. Manifest version 45. Exact accepted package has 19 files; ZIP integrity passed; no duplicate case-insensitive paths, path traversal or symlink entries. 892,928-byte ARM Thumb Windows CE PE, no Authenticode security directory. No app publisher digital signature or attestation established.

## CI and independent rebuild

Both public workflow runs on the exact app revision completed successfully: [push 52949359678](https://github.com/nis057489/Sensus_Fullscreen_Carplay/actions/runs/52949359678), [PR 52949366647](https://github.com/nis057489/Sensus_Fullscreen_Carplay/actions/runs/52949366647). Tests workflow on pinned revision installs ziglang==0.17.1 and unpinned Pillow, builds actual and fake30 emulator packages, runs page and six unit shards. No separate release workflow. Public artifact metadata `build` id 18323112358 says digest `sha256:647c84efa36d3d5018511fb20108fcae7540883ee3aa533ef9d0fb63868f9a59`, expires 7 January. Download through GitHub connector gave that precise digest.

Used separately checked out exact app/Core commits; reviewed build scripts (`build.py`, `ihu/toolchain.py`, `ihu/manifest.py`, OpenIHU CE fixup) and downloaded public build-tool wheels whose SHA-256 matches PyPI's published digests. Ziglang 0.17.1 wheel SHA-256 `ea6cc5d87b033cf0aedfbc8f9549a908cae6c50ac31f1698188fa48a74524b54`; Pillow 13.0.0 cp312 manylinux wheel SHA-256 `42d63be3af4f9b951b199b0a9d23365d37ab14687e6d77b74940432c8515c4ca`. Built offline under restricted tool sandbox, with empty environment except explicit paths and temporary HOME/cache, one compiler worker to avoid memory pressure. The checked-in `build.py --app .` produced valid target executable and passed IHU compatibility static checks (ARM entry, permitted relocations, no forbidden compiler-helper imports, Cortex-A9 instruction scan).

| Executable | SHA-256 | PE timestamp | Bytes |
|--|--|--|--:|
| Catalog | `6b360d187bc12809a03c571d1c5c5f3efcc55984876bda1457177fd610755eab` | 2026-12-31 10:35:59 UTC | 892928 |
| Exact-head CI | `f6f9bbac04c69a2ff0d0912d00a2871fc72eeb7e041adfde48348951455810d2` | 2026-12-31 10:37:58 UTC | 892928 |
| Independent | `93542cb3cedb270dd5ed56bcda877af24efd2d61e2b39addaee8c2dc59f38c01` | 2026-12-31 15:55:01 UTC | 892928 |

Zeroing solely the four-byte COFF TimeDateStamp field (PE header + 8, offsets 128–131) makes all three byte-identical, digest `9cd7e2ab95d6e07677d7bceae97c80738a98d429410ae7f12c34c12b85cc6ee4`. Catalogue vs CI differed solely at offset 128, catalogue vs independent solely at offsets 128–129. Catalog timestamp is earlier than source commit (consistent with compile before commit, not by itself proof of provenance). Code equivalence corroborated independently.

All other files: Manifest, 6 QML/JS/phone image members and 6 license files byte-identical across all three. Four generated PNG icons differ in compression bytes but all RGBA pixels identical and chunks limited to IHDR/IDAT/IEND, with no trailing data. `store.json` added by catalogue packaging, not in CI or independent `build/pkg`; content inspected, version/description match test release. Thus original ZIP normalized equality not claimed; package's executable content, UI and manifest reproducibility is strongly demonstrated.

## Pinned embedded dependencies

- [FFmpeg 7.1.6](https://ffmpeg.org/releases/ffmpeg-7.1.6.tar.xz) official source tarball SHA-256 `d1406dea139dba8b99409d78222272fe25fe30cc5dad7e11c70874f45e4ed17f` matches vendored README. Verified detached signature via `gpgv` against [publisher's documented fingerprint](https://ffmpeg.org/download.html) FCF986EA15E6E293A5644F10B4322F04D67658D8, valid 1 Dec 2026. All 157 vendored FFmpeg source/license/credit files match official signed tarball byte-for-byte; local additional README only. FFmpeg integration stubs and wrapper code in project are not upstream FFmpeg and remain separately auditable.
- [OpenIHU SDK 86e343f82b2eb9caf185333b2bb8203b89286e3e](https://github.com/x119/OpenIHU/commit/86e343f82b2eb9caf185333b2bb8203b89286e3e): downloaded public commit archive and all 9 copied SDK source/license files match exactly; local explanatory README does not. GitHub verification status unknown_key, not a verified signature.
- Pinned repository includes source from multiple upstream projects per NOTICE; this review verifies those final pinned trees and compiled output, not every historical contributor identity. Build-time workflow actions use mutable major-version tags, Pillow is not pinned; metadata hash consistency and a clean rebuild compensate for this instance but not future updates. No source-to-binary proof for proprietary installed vehicle Qt/COREDLL/CarPlay layers and no hardware runtime proof, no inferred safety guarantee.

## Conclusion

Strong byte-level provenance for this exact app package, with absence of cryptographic release authenticity. Never approve an automatic update merely by name/version; use exact SHA-256 and source pins, retained independent evidence, and a proper signed repository in future. Runtime security and vehicle behavior require separate evaluation; especially this version is explicitly test-only, not run in a physical vehicle according to publisher.
