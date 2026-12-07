---
title: Download
toc: true
sidebar:
  exclude: true
---

Download a prebuilt desktop binary for **Stemma Flow v0.3.0** from [GitHub Releases](https://github.com/opentaikai/stemma-flow/releases), or build directly from source.

## Prebuilt Binaries

| Platform | Architecture | Binary |
|---|---|---|
| Linux | x86_64 | [stemma-flow_linux-x86_64](https://github.com/opentaikai/stemma-flow/releases/latest/download/stemma-flow_linux-x86_64) |
| macOS | Apple Silicon (ARM64) | [stemma-flow_macos-arm64](https://github.com/opentaikai/stemma-flow/releases/latest/download/stemma-flow_macos-arm64) |
| macOS | Intel (x86_64) | [stemma-flow_macos-x86_64](https://github.com/opentaikai/stemma-flow/releases/latest/download/stemma-flow_macos-x86_64) |
| Windows | x86_64 | [stemma-flow_win-x86_64.exe](https://github.com/opentaikai/stemma-flow/releases/latest/download/stemma-flow_win-x86_64.exe) |

Additional release files:

- [All releases and release notes](https://github.com/opentaikai/stemma-flow/releases)
- [SHA256SUMS](https://github.com/opentaikai/stemma-flow/releases/latest/download/SHA256SUMS)
- [SHA256SUMS.sigstore.json](https://github.com/opentaikai/stemma-flow/releases/latest/download/SHA256SUMS.sigstore.json)

## How to Install

{{< tabs >}}

{{< tab name="Linux (x86_64)" selected=true >}}
**Requirements:** x86_64 Linux with glibc 2.39 or later (Ubuntu 24.04 or newer) and an X11 or Wayland session with OpenGL. The prebuilt binary is dynamically linked against glibc and is not compatible with musl-based distributions such as Alpine Linux.

1. Install the desktop runtime libraries (loaded dynamically at runtime for XKB, X11/Wayland, and OpenGL). On Debian/Ubuntu:

   ```bash
   sudo apt install libxkbcommon0 libxkbcommon-x11-0 \
       libwayland-client0 libwayland-egl1 \
       libegl1 libgl1 libx11-6 libx11-xcb1 libxcb1 \
       libxcursor1 libxrender1 libxi6 libdbus-1-3
   ```

   Use the equivalent packages on other distributions.

2. Native file dialogs use the XDG desktop portal and fall back to Zenity. On minimal X11 installations, install one of them:

   ```bash
   sudo apt install zenity
   # or
   sudo apt install xdg-desktop-portal xdg-desktop-portal-gtk
   ```

3. Make the downloaded binary executable and run it:

   ```bash
   chmod +x stemma-flow_linux-x86_64
   ./stemma-flow_linux-x86_64
   ```

{{< callout type="info" >}}
To override automatic X11/Wayland detection, set `STEMMA_FLOW_BACKEND=x11` or `STEMMA_FLOW_BACKEND=wayland`. On NixOS, enable `programs.nix-ld.enable = true` or build from source.
{{< /callout >}}
{{< /tab >}}

{{< tab name="macOS" >}}
1. Download the binary for your Mac:
   - Apple Silicon (M-series): `stemma-flow_macos-arm64`
   - Intel: `stemma-flow_macos-x86_64`

2. Make the binary executable and launch it from Terminal:

   ```bash
   chmod +x stemma-flow_macos-arm64
   ./stemma-flow_macos-arm64
   ```

   *(Replace with `stemma-flow_macos-x86_64` on Intel Macs.)*

3. If macOS Gatekeeper blocks the unsigned binary on first launch, allow it under **System Settings → Privacy & Security**.
{{< /tab >}}

{{< tab name="Windows (x86_64)" >}}
1. Download `stemma-flow_win-x86_64.exe`.
2. Double-click the executable or launch it from PowerShell:

   ```powershell
   .\stemma-flow_win-x86_64.exe
   ```

3. If Windows SmartScreen displays a warning, click **More info → Run anyway**.
{{< /tab >}}

{{< /tabs >}}

## Verify Checksums

Every release ships with a `SHA256SUMS` manifest and a `SHA256SUMS.sigstore.json` Sigstore bundle. Download `SHA256SUMS` and your platform binary into the same directory, then verify:

{{< tabs >}}

{{< tab name="Linux" selected=true >}}
```bash
sha256sum -c --ignore-missing SHA256SUMS
```
{{< /tab >}}

{{< tab name="macOS" >}}
```bash
shasum -a 256 -c --ignore-missing SHA256SUMS
```
{{< /tab >}}

{{< tab name="Windows (PowerShell)" >}}
```powershell
Get-FileHash .\stemma-flow_win-x86_64.exe -Algorithm SHA256
```
Compare the printed hash with the matching line in `SHA256SUMS`.
{{< /tab >}}

{{< /tabs >}}

## First Run

On first launch, Stemma Flow opens a welcome dashboard where you can:

- **Create a new tree** stored in a single `.db` SQLite file
- **Open an existing `.db` tree**
- **Import a GEDCOM 5.5.1 file**

Your data stays local on disk. Optional online place geocoding and OpenStreetMap raster tiles remain disabled until you explicitly turn them on in **Settings**.

## Build from Source

Stemma Flow uses Rust 2024 and requires **Rust 1.85 or later** with Cargo.

On Debian/Ubuntu, install the native build dependencies:

```bash
sudo apt update
sudo apt install -y build-essential pkg-config libegl1-mesa-dev libpipewire-0.3-dev libgbm-dev
```

Clone the repository and compile a release build:

```bash
git clone https://github.com/opentaikai/stemma-flow.git
cd stemma-flow
cargo build --release
```

The compiled executable will be written to `target/release/stemma-flow`.
