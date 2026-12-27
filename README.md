# atlas-006-ddsp-vst

Google Magenta realtime DDSP neural synthesizer & effect

## Background

Built from [magenta/ddsp-vst](https://github.com/magenta/ddsp-vst) (Apache-2.0) as a real-time stereo CLAP plugin (Instrument / Synth) with an embedded software-rendered Arcade Phosphor UI, ported to pure Rust DSP using [GEDK](https://github.com/offlineartisan/gedk).

## Download (Linux & macOS CLAP)

Prebuilt CLAP binaries are published on the [Releases](https://github.com/offlineartisan/atlas-006-ddsp-vst/releases) page:

- **Linux (`x86_64`)**: `atlas-006-ddsp-vst-linux-x86_64.clap.tar.gz` — extract `atlas-006-ddsp-vst.clap` to `~/.clap/`
- **macOS (`arm64`)**: `atlas-006-ddsp-vst-macos-arm64.clap.tar.gz` — extract `atlas-006-ddsp-vst.clap` bundle to `~/Library/Audio/Plug-Ins/CLAP/`

## Build from Source

Requires Rust (edition 2024) and [GEDK](https://github.com/offlineartisan/gedk):

```bash
ATLAS_DEVICE_ID=6 cargo build --release --no-default-features --features clap
```

On Linux, copy `target/release/libatlas_006_ddsp_vst.so` to `atlas-006-ddsp-vst.clap`.
On macOS, package `target/release/libatlas_006_ddsp_vst.dylib` into `atlas-006-ddsp-vst.clap/Contents/MacOS/atlas-006-ddsp-vst`.

## Built With

- **[GEDK](https://github.com/offlineartisan/gedk)** — Rust audio DSP and UI toolkit
- Upstream attribution and third-party notices: [NOTICES.md](./NOTICES.md)
