# CarPlay Full 0.8.9 — package provenance / incremental independent rebuild

Checked 1 January 2027. This review concerns exact published bytes. It is not a hardware safety certification; no native application was executed, no vehicle was contacted and no upstream or curated repository was modified.

## Immutable identities

- [Merged PR #35](https://github.com/aaayd/SPAppstore-Repo/pull/35) explicitly links both source pins. The catalogue merge commit is [b948339fe494d1c1f9ae4480361994ba0d9c14f5](https://github.com/aaayd/SPAppstore-Repo/commit/b948339fe494d1c1f9ae4480361994ba0d9c14f5). GitHub API marks the merge's signature valid; this is distinct from an app-author signature, and is not independent release signing.
- [Pinned catalogue index](https://github.com/aaayd/SPAppstore-Repo/blob/b948339fe494d1c1f9ae4480361994ba0d9c14f5/spappstore.json) identifies app ID 0x000000DB, version 0.8.9, version code 49. [Pinned package](https://github.com/aaayd/SPAppstore-Repo/blob/b948339fe494d1c1f9ae4480361994ba0d9c14f5/packages/0x000000DB-0.8.9.zip) is 489,796 bytes. Actual SHA-256 `488addb039a9a3a0da3a0ee222c0f75907fd036da4c51cd714c169f672c009ab` matches.
- App: [e85a067c340a30ad53d4189f4ceda6fc63fbe875](https://github.com/nis057489/Sensus_Fullscreen_Carplay/commit/e85a067c340a30ad53d4189f4ceda6fc63fbe875), own-rules branch; app.conf declares 49/0.8.9. Git link matches [Core b6219712a07787112c37f8bfb69cfa258b12ea16](https://github.com/nis057489/Sensus-CarPlay-Core/commit/b6219712a07787112c37f8bfb69cfa258b12ea16). Both commits unsigned by Git signature inspection.
- Package has 19 files; all ZIP member CRCs passed, case-insensitive path names unique, no absolute or traversing paths, no symlink entries. 901,120-byte Windows CE ARM Thumb executable (machine 0x01c2) has no PE security-directory signature. The package contains no new app-author release signature.
- Embedded store.json and catalogue summary say 0.8.9 has not yet been tried on an IHU 3.2; newer merged PR #35 reports it worked in an XC40 and XC60 with IHU 3.2. No evidence of physical testing of 0.8.9 on IHU 3.0/3.1 or the intended vehicle. Neither source-code provenance nor publisher test claims establish general recovery/camera safety.

## Exact CI and independent build

[Exact-head push workflow 53103657955](https://github.com/nis057489/Sensus_Fullscreen_Carplay/actions/runs/53103657955) succeeded, including build, page, six unit shards, and aggregate tests. Build job uses Python 3.12 with ziglang==0.17.1 and unpinned Pillow; it builds actual and fake30 packages. Notable CI workflow change since 0.8.5: page test now uses Qt 5.1 via a cached separate test-only download instead of PySide6. Build job recipe remains unchanged.

Public CI build artifact `build` ID 18386114393. GitHub metadata and the raw downloaded archive both give 963,624 bytes and SHA-256 `69132add40754660e5b98e73aef079c9935e877c218627bd8797b11c00c37853`. Artifact expires 2027-01-08 06:57:23 UTC.

Independently cloned/check-out source pins in a new temporary directory; no change to source or deployment. Reused the separately verified 0.8.5 source-build toolchain wheels whose published PyPI SHA-256 values were checked on 31 December and whose stored bytes were re-hashed now: Ziglang 0.17.1 `ea6cc5d87b033cf0aedfbc8f9549a908cae6c50ac31f1698188fa48a74524b54`; Pillow 13.0.0 `42d63be3af4f9b951b199b0a9d23365d37ab14687e6d77b74940432c8515c4ca`. Ran checked-in build.py --app . in a restricted/offline shell with minimal environment, temporary HOME and caches, setting the Python worker count to one to avoid memory pressure. Source files unchanged. Build succeeded with compatibility static checks (ARM entry, relocation checks, Cortex-A9 instruction scan, allowed imports: COREDLL 39, Qt5Core 26, Qt5Gui 11, Qt5Quick 7).

| Executable | SHA-256 | PE COFF timestamp (UTC) | Bytes |
|--|--|--|--:|
| Catalogue | `4f4496bdd468f03ee2b023fec42b33ef5054f3ac31c88351117943ae1b9bf360` | 2027-01-01 06:56:38 | 901120 |
| Exact-head CI | `77d6ce7fea56cfdd974cb9f7bcd35d6a3b6bfe3ae9533e8564ce8780c0d98247` | 2027-01-01 06:57:16 | 901120 |
| Independent | `2092f2eb9cdd44ed124dda3661bb5633d8e3daf2a6abefd465382f501e0d03f7` | 2027-01-01 18:09:58 | 901120 |

After setting only the PE COFF TimeDateStamp to zero (PE header starts at offset 120, timestamp bytes 128–131), all three are byte-identical, normalized SHA-256 `86dbd78bed4133d02b211d99154b59dd0b8bfe32c637b79e29580153c6f52884`. Catalogue vs CI differs at byte 128 only, catalogue vs independent at bytes 128–129 only. Thus binary equivalence to both independently compiled source and public CI artifact is demonstrated.

Manifest, all six QML/JS/phone assets and all six licence files matched byte-for-byte across all three packages. Four generated icons (app_pane.png, icon.png, mini.png, tile_icon.png) have compression-byte differences but identical dimensions and RGBA pixels and only standard PNG IHDR/IDAT/IEND chunks with no trailing bytes. Catalogue store.json is the only extra member. It names 0.8.9, gives source description (including the older test-status wording), contains no executable content. CI actual and independent member sets equal the catalogue except this store.json. Full original ZIP equality is not claimed. No native executable was run.

## Dependency delta since 0.8.5

The old audited prior Core was 2aece26fdbdfb0b088acca18300fde9b63373eed. Git diff across both exact Core commits shows no source modifications under build.py, ihu, third_party, h264/libavutil or h264/libc. Git tree/blob identity proof:

| Path | Both prior and new identical Git object IDs |
|--|--|
| third_party/ffmpeg | `c9bcbdd917524ab3f93c7c73c03274850325e403` |
| ihu/openihu | `b9ab248be0a8129981a909e93d751baae9a9566e` |
| h264/libavutil | `6d8e2fc702448225cc7d1cbb0c3082ca46ca903c` |
| h264/libc | `4cc42b97bf4542403eacbdca52866a55e6363ee9` |
| build.py | `faf4ac835791bfbc94db8564e11f22feacc4d01a` |
| ihu/toolchain.py | `891e5627e0de532df11c60ec8a2a0c7bb6b6e3fa` |

Prior 0.8.5 independent provenance verified the FFmpeg 7.1.6 official source archive against publisher signature (157 vendored source/licence/credit files matched), and nine copied OpenIHU SDK files against pinned upstream 86e343f82b2eb9caf185333b2bb8203b89286e3e. The tree identity checks carry that exact dependency evidence forward. Local H.264 integration wrapper h264/decoder.c did change: it is app/Core code, not unchanged vendored FFmpeg. Core runtime changes require their own security review; source equivalence never confers trust in unreviewed native behavior.

## Conclusion

Strong independent byte-level provenance for exactly this catalogue ZIP and source revision; no evidence of injected executable content between reviewed source and published package. Absence of app-author signature remains; the CI workflow's actions still use major-version tags and Pillow remains unpinned. This is a package integrity result, not a functional, security, or vehicle compatibility certification. Do not automatically promote any later version without new pinned evidence; no catalogue change made in this review.
