# atlas-017-spectralsuite

**Bin lottery** · Scramble selected frequency bins.

![Atlas 017 Bin lottery CLAP editor with Scatter, Gate, Pull and Blend controls](docs/screenshot.png)

[More in Spectrum and repair](https://github.com/offlineartisan/gedk-atlas#spectrum-and-repair) · [Browse all 150 plugins](https://github.com/offlineartisan/gedk-atlas)

## Background

Built from [andrewreeman/SpectralSuite](https://github.com/andrewreeman/SpectralSuite) (Unlicense) as a real-time stereo CLAP plugin (Audio Effect) with an embedded software-rendered Arcade Phosphor UI, ported to pure Rust DSP using [GEDK](https://github.com/offlineartisan/gedk).

Upstream project description — FFT spectral manglers: Bin Scrambler, Gate, Freq Shifter, Freq Magnet

## Download (Linux & macOS CLAP)

Prebuilt CLAP binaries are published on the [Releases](https://github.com/offlineartisan/atlas-017-spectralsuite/releases) page:

- **Linux (`x86_64`)**: `atlas-017-spectralsuite-linux-x86_64.clap.tar.gz` — extract `atlas-017-spectralsuite.clap` to `~/.clap/`
- **macOS (`arm64`)**: `atlas-017-spectralsuite-macos-arm64.clap.tar.gz` — extract `atlas-017-spectralsuite.clap` bundle to `~/Library/Audio/Plug-Ins/CLAP/`

## Build from Source

Requires Rust (edition 2024) and [GEDK](https://github.com/offlineartisan/gedk):

```bash
ATLAS_DEVICE_ID=17 cargo build --release --no-default-features --features clap
```

On Linux, copy `target/release/libatlas_017_spectralsuite.so` to `atlas-017-spectralsuite.clap`.
On macOS, package `target/release/libatlas_017_spectralsuite.dylib` into `atlas-017-spectralsuite.clap/Contents/MacOS/atlas-017-spectralsuite`.

## Built With

- **[GEDK](https://github.com/offlineartisan/gedk)** — Rust audio DSP and UI toolkit
- Upstream attribution and third-party notices: [NOTICES.md](./NOTICES.md)
