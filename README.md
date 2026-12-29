# atlas-090-spectrum

**Frequency probe** · Inspect stereo or mid-side frequency bands.

![Atlas 090 Frequency probe CLAP editor with Low, High, Smooth and Focus controls](docs/screenshot.png)

[More in Spectrum and repair](https://github.com/offlineartisan/gedk-atlas#spectrum-and-repair) · [Browse all 150 plugins](https://github.com/offlineartisan/gedk-atlas)

## Background

Built from [tadmn/spectrum](https://github.com/tadmn/spectrum) (MIT) as a real-time stereo CLAP plugin (Sampler / MIDI / Utility) with an embedded software-rendered Arcade Phosphor UI, ported to pure Rust DSP using [GEDK](https://github.com/offlineartisan/gedk).

Upstream project description — GPU-accelerated cross-platform spectrum analyzer

## Download (Linux & macOS CLAP)

Prebuilt CLAP binaries are published on the [Releases](https://github.com/offlineartisan/atlas-090-spectrum/releases) page:

- **Linux (`x86_64`)**: `atlas-090-spectrum-linux-x86_64.clap.tar.gz` — extract `atlas-090-spectrum.clap` to `~/.clap/`
- **macOS (`arm64`)**: `atlas-090-spectrum-macos-arm64.clap.tar.gz` — extract `atlas-090-spectrum.clap` bundle to `~/Library/Audio/Plug-Ins/CLAP/`

## Build from Source

Requires Rust (edition 2024) and [GEDK](https://github.com/offlineartisan/gedk):

```bash
ATLAS_DEVICE_ID=90 cargo build --release --no-default-features --features clap
```

On Linux, copy `target/release/libatlas_090_spectrum.so` to `atlas-090-spectrum.clap`.
On macOS, package `target/release/libatlas_090_spectrum.dylib` into `atlas-090-spectrum.clap/Contents/MacOS/atlas-090-spectrum`.

## Built With

- **[GEDK](https://github.com/offlineartisan/gedk)** — Rust audio DSP and UI toolkit
- Upstream attribution and third-party notices: [NOTICES.md](./NOTICES.md)
