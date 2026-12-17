# Debix — Debian 13 Linux Terminal for Android

Lightweight (~3.3 MB), pure-black Android terminal with **1-click non-root Debian 13 (`trixie` arm64)** via PRoot for **Android 11 to Android 17** (16 KB ELF page-size compliant).

## Features
- **1-Click Debian 13 (`trixie` arm64):** Resumable download with SHA-256 verification and safe reinstall guard.
- **120fps Pure-Black ANSI Canvas Terminal:** 256-color support, synchronized output (`CSI ? 2026`), smooth sub-pixel scrollback with fling inertia, and draggable text selection handles.
- **Full Developer Toolchains:** Runs `apt`, Python 3, Node.js, GCC, OpenJDK, Go, Git, and modern TUI CLIs cleanly using a high-address (`0x5400000000`) 16 KB-aligned PRoot loader.
- **Zero-Friction Environment:** 2-row Extra Keys bar, Sessions drawer, smart POSIX `sudo` wrapper, auto DNS & timezone sync, SSH & PulseAudio daemon controls, Termux:X11 bridge, and optional Shizuku Phantom Process Killer helper.

## Download
Download the latest `debix-v1.4.0-arm64.apk` from the **Releases** tab on the right (supports automatic updates via **Obtainium**).

## Open-Source Notices
Debix bundles **PRoot** (GPL-2.0+, https://github.com/termux/proot), **Samba talloc** (LGPL-3.0+, https://www.samba.org/ftp/talloc/), and downloads the official **Debian 13 arm64** rootfs from Termux `proot-distro`.
