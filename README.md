# Curated Sensus apps

A fork of [SPAppstore-SampleRepo](https://github.com/aaayd/SPAppstore-SampleRepo), with a narrowly curated catalogue of Volvo Sensus Homebrew applications. The sample packages are not listed or included in the current tree. Discovery is disabled intentionally.

| App | Version | Publisher | Review |
| --- | --- | --- | --- |
| CarPlay Full | 0.8.5 (45) | nis057489 | [Source and package provenance review](docs/reviews/carplay-full-0.8.5-provenance.md); not vehicle-tested |

The original package is retrieved directly from an immutable upstream commit. Its exact SHA-256 and length are in the catalogue. [App source](https://github.com/nis057489/Sensus_Fullscreen_Carplay/tree/de2f8576875f25869a7d3451c4e3d74cbdfdd083) and [pinned Core source](https://github.com/nis057489/Sensus-CarPlay-Core/tree/2aece26fdbdfb0b088acca18300fde9b63373eed) are public; their original licences and notices apply. This is not a safety certification. Native software modifies the factory infotainment process; 0.8.5 is explicitly described by its publisher as untested in a physical car. Experimental map and pinch should remain off. Do not enable unattended updates.

A future release must have its exact upstream version, source revision, package digest, size, licence, compatibility and review evidence recorded before it is added. No automatic upstream synchronization. This catalogue does not yet implement TUF.

The repository tooling and original documentation remain from the upstream sample; retain applicable licences. Future TUF publishing and client work will be developed separately.
