# Workspace Architecture (`winctl2rust`)

`winctl2rust` is structured as a modular **10-crate Cargo workspace** (`edition = "2024"`, resolver `2`) layered on **`guap-kit`**.

```mermaid
flowchart LR
    CORE["winctl2rust-core<br/>Policy Gates, Tool Catalog,<br/>Custody Helpers"]
    CMD["winctl2rust-cmd<br/>Script DSL, Launch Profiles,<br/>Parent-Process Spawn, Task Delay Scheduler"]
    AUDIO["winctl2rust-audio<br/>CoreAudio View, Audio Ctl,<br/>App Audio Config, Audio Wheel"]
    DISP["winctl2rust-display<br/>Multi-Monitor Topology, DDC/CI,<br/>Display Info, EDID Parser"]
    DESK["winctl2rust-desktop<br/>Window Props, Window Lister, HWND Tree, Control Export,<br/>Clipboard, Hotkeys, Keys, Fonts, Camera"]
    REP["winctl2rust-report<br/>guap-export Bundling & Custody Sidecars"]
    MCP["winctl2rust-mcp<br/>40 MCP Endpoints (24 ro + 16 mut)"]
    CLI["winctl2rust-cli<br/>CLI + Policy Dispatcher + GUI Launcher"]
    WIN32["winctl2rust-win32<br/>Native WinSafe Virtual List GUI"]
    ICED["winctl2rust-iced<br/>Cross-Platform Iced 0.14 GUI"]

    CMD --> CORE
    AUDIO --> CORE
    DISP --> CORE
    DESK --> CORE
    REP --> CORE
    MCP --> CORE
    CLI --> CORE
    CLI --> CMD
    CLI --> AUDIO
    CLI --> DISP
    CLI --> DESK
    CLI --> REP
    CLI --> MCP
    WIN32 --> CORE
    WIN32 --> REP
    ICED --> CORE
    ICED --> REP
```

---

## `unsafe_code` Enforcement Across Workspace Crates

- **`#![forbid(unsafe_code)]`**: `winctl2rust-core`, `winctl2rust-report`, `winctl2rust-mcp` (`lib.rs` & `main.rs`), `winctl2rust-cli` (`lib.rs` & `main.rs`), `winctl2rust-win32` (`main.rs`), and `winctl2rust-iced` (`main.rs`).
- **`#![deny(unsafe_code)]`**: `winctl2rust-cmd`, `winctl2rust-audio`, `winctl2rust-display`, and `winctl2rust-desktop` enforce `#![deny(unsafe_code)]` at crate root, permitting only audited Win32 / COM / Media Foundation FFI blocks where OS hardware APIs require them.
- **Pre-Execution Schema Validation, `guap/rollback` & Mid-Flight Recovery**: `winctl2rust-mcp` delegates JSON-RPC 2.0 (`2024-11-05`) dispatch to `guap-mcp`, evaluating `-32003` policy gates ahead of `-32602` `validate_against_schema` checks, advertising `capabilities.experimental.guapRollback = true`, persisting `RollbackSnapshot` receipts via `--rollback-dir <PATH>`, and wiring **14** compensating `ActionCommand::rollback()` handlers (**2** non-restorable) plus **4** mid-flight recovery paths (`cmd_script`, `audio_wheel`, `desktop_clip_hist_control` `capture_current`, `display_monitors_apply`).
