---
title: "1.2 System Requirements & Installation"
linkTitle: "1.2 System Requirements & Installation"
weight: 2
toc: true
---

Stemma Flow is distributed as prebuilt desktop binaries for Linux, macOS, and Windows. You can also build it from source with Rust.

## Supported platforms

| Platform | Architecture | Requirements |
|---|---|---|
| Linux | x86_64 | glibc 2.39 or later (Ubuntu 24.04 or newer), an X11 or Wayland session, and OpenGL |
| macOS | Apple Silicon (ARM64) | Standard desktop environment |
| macOS | Intel (x86_64) | Standard desktop environment |
| Windows | x86_64 | Standard desktop environment |

The prebuilt Linux binary is dynamically linked against glibc and is not compatible with musl-based distributions such as Alpine Linux.

Download the binary for your platform from the [Download page](/download/) or from [GitHub Releases](https://github.com/opentaikai/stemma-flow/releases). Each release also publishes `SHA256SUMS` and a `SHA256SUMS.sigstore.json` manifest; verification commands are on the Download page.

## Linux

The desktop stack (XKB, X11/Wayland, and OpenGL) is loaded at runtime, so it does not appear in `ldd`. On Debian or Ubuntu, install the runtime libraries:

```bash
sudo apt install libxkbcommon0 libxkbcommon-x11-0 \
    libwayland-client0 libwayland-egl1 \
    libegl1 libgl1 libx11-6 libx11-xcb1 libxcb1 \
    libxcursor1 libxrender1 libxi6 libdbus-1-3
```

Use the equivalent packages on other distributions.

Native file dialogs use the XDG desktop portal and fall back to Zenity. On minimal X11 installations, install one of them:

```bash
sudo apt install zenity
# or
sudo apt install xdg-desktop-portal xdg-desktop-portal-gtk
```

New Tree, Open Tree, Import GEDCOM, and Export GEDCOM also provide in-app path fields, so those actions work without a native dialog backend. Backup, restore, and media file pickers still need the portal or Zenity.

Make the downloaded binary executable and run it:

```bash
chmod +x stemma-flow_linux-x86_64
./stemma-flow_linux-x86_64
```

To override automatic X11/Wayland detection, set `STEMMA_FLOW_BACKEND=x11` or `STEMMA_FLOW_BACKEND=wayland`. On NixOS, enable `programs.nix-ld.enable = true` or build from source.

## macOS

Download the binary matching your Mac:

- Apple Silicon: `stemma-flow_macos-arm64`
- Intel: `stemma-flow_macos-x86_64`

Make it executable and launch it from Terminal:

```bash
chmod +x stemma-flow_macos-arm64
./stemma-flow_macos-arm64
```

If macOS blocks the unsigned binary on first launch, allow it under **System Settings → Privacy & Security**.

## Windows

Download `stemma-flow_win-x86_64.exe` and run it directly or from PowerShell:

```powershell
.\stemma-flow_win-x86_64.exe
```

If Windows SmartScreen displays a warning, choose **More info → Run anyway**.

## Build from source

Building from source requires a working Rust toolchain with Cargo. Stemma Flow uses Rust 2024, so Rust 1.85 or later is required.

On Debian or Ubuntu, install the native build dependencies:

```bash
sudo apt update
sudo apt install -y build-essential pkg-config libegl1-mesa-dev libpipewire-0.3-dev libgbm-dev
```

Then clone the repository and compile a release build:

```bash
git clone https://github.com/opentaikai/stemma-flow.git
cd stemma-flow
cargo build --release
```

The compiled executable is written to `target/release/stemma-flow`.

## First launch

Stemma Flow opens a desktop window and has no command-line flags. On first launch, it shows the welcome dashboard. On later launches, it reopens the most recently used tree if that database still loads. See [1.3 Welcome Dashboard & Creating Your First Tree](/docs/getting-started/first-tree/) for what to do next.
