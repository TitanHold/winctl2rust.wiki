# `winctl2rust` Project Wiki

> [!WARNING]
> **Status: Active Development — Not Ready for Public Use.** This project is under active pre-release development; APIs, CLI flags, schemas, and packaging may change without notice.

Welcome to the official documentation hub for **`winctl2rust` (`v0.1.0`)** — a **22-tool pure-Rust, strictly non-hooking Windows command automation (`cmd`), CoreAudio control (`audio`), multi-monitor & EDID/DDC (`display`), and desktop/HWND/clipboard/camera suite (`desktop`)**, exposing **40 policy-gated MCP endpoints (`24` read-only + `16` mutating)** alongside Dual Native GUIs (`winctl2rust-win32` & `winctl2rust-iced`).

- **Repository:** <https://github.com/TitanHold/winctl2rust>
- **Ecosystem Hub:** <https://guap.ca/winctl2rust/>
- **Current Version:** `0.1.0` (`Rust 2024 Edition`, 10 crates, integrated with `guap-kit`)
- **License:** Apache-2.0

> **Platform Support:** Windows (`x86_64`) and Linux (`x86_64`). macOS is currently not supported for the time being.

<!-- GUAP-ALPHA-START -->
## v1 Alpha Pre-Release & Screenshots

- **Initial v1 Alpha Release (`2026.12.15-778c`)**: [WinCtl2Rust v1 Alpha (2026.12.15-778c)](https://github.com/TitanHold/winctl2rust/releases/tag/2026.12.15-778c) *(Windows `x86_64` static CRT + Linux `x86_64`; macOS not currently supported; Windows Sandbox verified `20/20`)*.

| Native Win32 (`winctl2rust-win32.exe`) | Cross-Platform Iced 0.14 (`winctl2rust-iced`) |
| :---: | :---: |
| ![winctl2rust Win32 GUI](https://raw.githubusercontent.com/TitanHold/winctl2rust/main/docs/screenshots/winctl2rust-win32.png) | ![winctl2rust Iced GUI](https://raw.githubusercontent.com/TitanHold/winctl2rust/main/docs/screenshots/winctl2rust-iced.png) |
<!-- GUAP-ALPHA-END -->

---

## Core Design Goals

1. **Zero DLL Injection or External API Hooking:** Replaces legacy control utilities (`LVM_GETITEMW`/`TVM_GETITEMW` control export, `PROC_THREAD_ATTRIBUTE_PARENT_PROCESS` child spawn, and `WM_INPUT`/`WH_MOUSE_LL` audio wheel bindings) with zero `CreateRemoteThread`, Detours, or DLL injection.
2. **Defense-in-Depth Mutation Gates & Rollback:** Every mutating command requires `--dry-run` (for safe preview) or `--allow-mutating --confirm-destructive`; MCP defaults strictly to `PolicyMode::ReadOnlyOnly` (`-32003` refusal evaluated ahead of `-32602` JSON Schema validation), advertises `capabilities.experimental.guapRollback = true`, supports `--rollback-dir <PATH>`, implements **14** compensating `guap/rollback` handlers (**2** irreversible actions fail closed), and performs mid-flight recovery across `cmd_script`, `audio_wheel`, `desktop_clip_hist_control` (`capture_current`), and `display_monitors_apply`.
3. **Pure-Rust Offline Parsers Included:** Inspect offline VESA EDID 1.3/1.4 + CEA-861 `.bin`/`.hex`/`.reg` dumps, `.lnk` hotkeys, OpenType `.ttf`/`.otf`/`.ttc` fonts, and clipboard archives on Linux/Windows without live hardware.
4. **Tamper-Evident Audit Trails (`guap-export`):** All table outputs and action logs support 7 deterministic export formats (`csv`, `tsv`, `json`, `jsonl`, `html`, `html-vertical`, `markdown`) plus `--custody` SHA-256/SHA-512 sidecars.

---

## Wiki Directory

- **[Architecture](Architecture)** — 10-crate workspace layout (`core`, `cmd`, `audio`, `display`, `desktop`, `report`, `mcp`, `cli`, `win32`, `iced`) and `unsafe_code` policy boundaries.
- **[Non-Hooking Automation & 22-Tool Matrix](Non-Hooking-Automation-and-22-Tool-Matrix)** — Complete catalog of all 22 tools across `cmd`, `audio`, `display`, and `desktop`, with risk classifications (`ReadOnly`, `Mutating`, `PrivilegedMutating`).
- **[CLI Reference](CLI-Reference)** — Global policy flags (`--dry-run`, `--allow-mutating`, `--confirm-destructive`), `GuapQuery` filtering, pagination, and all commands.
- **[Dual-GUI Guide (Win32 & Iced)](Dual-GUI-Guide)** — `winctl2rust-win32` and `winctl2rust-iced` usage and controls.
- **[GUI Framework Decision & Comparison](GUI-Framework-Decision-and-Comparison)** — Tradeoffs between WinSafe Win32 and Iced `0.14`.
- **[MCP Server Guide](MCP-Server-Guide)** — JSON-RPC 2.0 `stdio` setup (`2024-11-05`) and all 40 MCP tools (`24` ro + `16` mut).
- **[Reports & Forensic Exports](Reports-and-Forensic-Exports)** — 7-format `guap-export` bundles, CSV formula safety, and SHA-256/512 custody sidecars.
- **[Validation Rules & Status Codes](Validation-Rules-and-Status-Codes)** — Dry-run validation diagnostics, mutation policy gates (`-32003`), and CLI exit status behavior.
- **[Building, Testing & CI/CD](Building-Testing-and-CI-CD)** — Rust toolchain setup, offline tests, and `guap-e2e` M6 checks.
- **[Security & Stability](Security-and-Stability)** — `#![forbid(unsafe_code)]` / `#![deny(unsafe_code)]` policy, non-hooking invariants, and Windows Admin/RDP safety.
