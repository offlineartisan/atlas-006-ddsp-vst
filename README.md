# atlas-006-ddsp-vst

**Harmonic breath** · Blend pitched harmonics with breath noise.

![Atlas 006 Harmonic breath CLAP editor with Tilt, Hiss, Motion and Color controls](docs/screenshot.png)

[More in Voices and winds](https://github.com/offlineartisan/gedk-atlas#voices-and-winds) · [Browse all 150 plugins](https://github.com/offlineartisan/gedk-atlas)

## Background

Built from [magenta/ddsp-vst](https://github.com/magenta/ddsp-vst) (Apache-2.0) as a real-time stereo CLAP plugin (Instrument / Synth) with an embedded software-rendered Arcade Phosphor UI, ported to pure Rust DSP using [GEDK](https://github.com/offlineartisan/gedk).

Upstream project description — Google Magenta realtime DDSP neural synthesizer & effect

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
