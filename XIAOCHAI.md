# 小柴远程 (Xiaochai Remote)

Based on [RustDesk](https://github.com/rustdesk/rustdesk) 1.5.3, licensed under AGPL-3.0 (see LICENCE).
This repository contains the complete modified source code.

Changes from upstream:
- App name `XiaochaiRemote` (displayed as 小柴远程), macOS bundle id `com.rainbowchaii.remote`, URL scheme `xiaochairemote://`, new icons.
- Built-in rendezvous server and public key; server/websocket settings hidden; upstream update checks disabled.
- Presets: LAN discovery, direct IP access, UDP/IPv6 hole punching, hardware codec, 60 fps (`load_xiaochai_presets` in `src/common.rs`).
- `libs/hbb_common` submodule vendored in-tree.
- CI trimmed to Windows x64 and macOS (`.github/workflows/xiaochai-build.yml`).
