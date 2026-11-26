# Workspace Architecture (`winctl2rust`)

`winctl2rust` is structured as a modular **10-crate Cargo workspace** (`edition = "2024"`, resolver `2`) layered on **`guap-kit`**.

```mermaid
flowchart LR
    CORE["winctl2rust-core<br/>Policy Gates, Tool Catalog,<br/>Custody Helpers"]
    CMD["winctl2rust-cmd<br/>NirCmd DSL, AdvancedRun,<br/>RunFromProcess, AtNow"]
    AUDIO["winctl2rust-audio<br/>CoreAudio View, svcl,<br/>AppAudioConfig, Volumouse"]
    DISP["winctl2rust-display<br/>MultiMonitor, DDC/CI,<br/>MonitorInfo, DumpEDID"]
    DESK["winctl2rust-desktop<br/>GUIProp, WinLister, WinExplorer, SysExporter,<br/>Clipboard, HotKeys, Keys, Fonts, WebCam"]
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
