# Curated Sensus apps

A fork of [SPAppstore-SampleRepo](https://github.com/aaayd/SPAppstore-SampleRepo), with a narrowly curated catalogue of Volvo Sensus Homebrew applications. The sample packages are not listed or included in the current tree. Discovery is disabled intentionally.

| App | Version | Publisher | Review |
| --- | --- | --- | --- |
| CarPlay Full | 0.8.9 (49) | nis057489 | [Independent provenance](docs/reviews/carplay-full-0.8.9-provenance.md) and [security delta](docs/reviews/carplay-full-0.8.9-security-delta.md) |
| CarPlay Full (rollback) | 0.8.5 (45) | nis057489 | [Source and package provenance review](docs/reviews/carplay-full-0.8.5-provenance.md) |

Both packages are retrieved directly from immutable upstream commits. Their exact SHA-256 hashes and lengths are in the catalogue. [0.8.9 app source](https://github.com/nis057489/Sensus_Fullscreen_Carplay/tree/e85a067c340a30ad53d4189f4ceda6fc63fbe875) and [pinned Core source](https://github.com/nis057489/Sensus-CarPlay-Core/tree/b6219712a07787112c37f8bfb69cfa258b12ea16) are public; their original licences and notices apply. This is not a safety certification. Native software modifies the factory infotainment process. The publisher subsequently reported that 0.8.5 worked in an IHU 3.2 car, and [0.8.9 worked in two IHU 3.2 cars](https://github.com/aaayd/SPAppstore-Repo/pull/35); no independent physical-vehicle test has been performed for this catalogue. 0.8.9 is not reported tested on IHU 3.0 or 3.1. Experimental map and pinch should remain off. Do not enable unattended updates.

A future release must have its exact upstream version, source revision, package digest, size, licence, compatibility and review evidence recorded before it is added. No automatic upstream synchronization. This catalogue does not yet implement TUF.

The repository tooling and original documentation remain from the upstream sample; retain applicable licences. Future TUF publishing and client work will be developed separately.
