# ZZZ IB Hash Catalog

This catalog lists model Hashes used by ZZMI and 3DMigoto for Zenless Zone Zero characters and outfits. The December 4, 2026 snapshot covers 69 characters, 103 outfits and 803 distinct index-buffer (IB) Hashes. The JSON also retains supporting vertex-buffer and texture Hashes from the upstream catalogs.

Open [catalog.json](catalog.json) and search for a character ID and outfit ID. The `default` outfit identifies the base appearance. The `ib` signature kind identifies the index buffer. `high` and `low` preserve the upstream resolution labels. A signature without a resolution has no confirmed quality assignment.

## Coverage and provenance

- Entries marked `upstream-catalog` come from the published high- and low-resolution catalogs, whose snapshot reports game version 3.3. The file records the exact source commits.
- Entries marked `provisional` add Eldreda, Lindverne, Dracaene, Robin and Kafka from installed game version 3.4.0. This set includes 5 base appearances and 4 alternate outfits. Some of the Eldreda and Robin Hashes match existing MOD definitions. The full 3.4.0 set still needs in-game verification.
- Some components share the same IB across characters or outfits. A shared Hash alone may identify the character without distinguishing an outfit.

## Sources and license notices

- [High-resolution Model Hash](https://github.com/hefengchang/ZZZ-Model-Hash/tree/fdb19f2b694678e3699967c3ad7ad80cb50ca593) and [low-resolution Model Hash](https://github.com/hefengchang/ZZZ-Model-Hash_LowVarm/tree/3c09903e06dba3b608f46980e24486bf91d8d3f6), with the [GreenLzz MIT license](LICENSES/GreenLzz-MIT.txt).
- [PeakyModManager v3](https://github.com/Tian-W001/PeakyModManager_v3/tree/40f67ebea5870570f38d064eee0459ff128c939d) supplies character names and aliases, with the [Peaky MIT license](LICENSES/Peaky-MIT.txt).
