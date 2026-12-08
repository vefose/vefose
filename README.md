# vefose

Open-source contributor focused on **C, audio software, codecs, DSP, and low-level media tooling** — memory safety (ASan/UBSan/Valgrind), parser edge cases, and playback/streaming reliability.

### Focus Areas
- **C & Systems Libraries:** bounds checking, integer overflow/underflow fixes, parsers, and embedded/protocol stacks
- **Audio & Media:** codecs, DSP pipelines, CUE/LRC/ID3/MP4/FLAC/WAV handling, and players

### Selected Merged Contributions
- **[lieff/minimp3](https://github.com/lieff/minimp3)** — `io->read` error handling and sample count preservation on lazy seek
- **[LCAV/pyroomacoustics](https://github.com/LCAV/pyroomacoustics)** — fixing unbounded desired-signal buffer growth in `BlockRLS`
- **[radareorg/sdb](https://github.com/radareorg/sdb)** — substring overlap and case-insensitive anchor matching in `sdb_match`
- **[bacnet-stack/bacnet-stack](https://github.com/bacnet-stack/bacnet-stack)** — day-of-week wrapping past Sunday
- **[shorepine/amy](https://github.com/shorepine/amy)** — synthesizer DSP / parameter fixes
- **[slhck/ffmpeg-quality-metrics](https://github.com/slhck/ffmpeg-quality-metrics)** — temp log filename sanitization and disambiguation
- **[Frieve-A/effetune](https://github.com/Frieve-A/effetune)** — multi-file CUE pregap handling across tracks
- **[tbeu/matio](https://github.com/tbeu/matio)** — rank handling in `Mat_VarGetStructsLinear`
- **[bjarneo/cliamp](https://github.com/bjarneo/cliamp)**, **[BrogueCE/BrogueCE](https://github.com/BrogueCE/BrogueCE)**, **[fishaudio/fish-audio-python](https://github.com/fishaudio/fish-audio-python)**

### Personal Projects
- **[vefose/flast](https://github.com/vefose/flast)** — Bit-perfect music player for Android (C)
