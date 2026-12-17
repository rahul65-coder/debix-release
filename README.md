# Debix

A ~3.3 MB Android terminal that runs a non-root Debian 13 (`trixie`) arm64 environment via PRoot. No root required.

## Requirements
- Android 11 to Android 17 (API 30–37)
- `arm64-v8a` device (16 KB ELF page-size compliant)

## What works
- Full `apt` package manager with Debian 13 (`trixie`) repositories
- Python 3, Node.js, GCC, OpenJDK, Go, Git, and modern TUI CLIs
- Hardware-accelerated Canvas terminal with 256-color ANSI, synchronized output (`CSI ? 2026`), smooth scrollback, and text selection handles
- 2-row Extra Keys bar, multiple sessions, and automatic DNS / timezone sync
- POSIX `sudo` wrapper, optional SSH & PulseAudio daemons, Termux:X11 bridge, and optional Shizuku Phantom Process Killer helper

## Install
Download `debix-v1.4.0-arm64.apk` from [Releases](../../releases) and install. On first launch, Debix downloads and verifies the official Debian 13 arm64 rootfs (~35 MB).

Works with [Obtainium](https://github.com/ImranR98/Obtainium) for automatic updates.

## Known limitations
- Runs in non-root PRoot, so `systemd`, Docker, and direct `/dev` enumeration (`ls /dev`) are not supported due to Android SELinux restrictions.
- `arm64-v8a` only (no 32-bit ARM or x86_64 builds).

## Third-party notices
Bundles [PRoot](https://github.com/termux/proot) (GPL-2.0+) and [talloc](https://www.samba.org/ftp/talloc/) (LGPL-3.0+). Downloads the official Debian 13 arm64 rootfs from [proot-distro](https://github.com/termux/proot-distro).
