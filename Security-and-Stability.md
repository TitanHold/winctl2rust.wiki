# Security & Stability Considerations (`winctl2rust`)

1. **Zero DLL Injection or API Hooking**: All 22 utilities are implemented in pure Rust / standard non-injecting Win32 APIs (`LVM_GETITEMW`, `PROC_THREAD_ATTRIBUTE_PARENT_PROCESS`, `WM_INPUT`, CCD/DDC/CI, Media Foundation). Zero `CreateRemoteThread`, `QueueUserAPC`, Detours, or MinHook usage (`0` R4 violations).
2. **Fail-Closed Mutating Policy**: Both CLI and MCP default to non-destructive/read-only operation unless explicit confirmation gates are provided.
3. **Code Safety Boundaries**: Core, CLI, MCP (`lib` & `bin`), Report, `win32` `main.rs`, and `iced` `main.rs` enforce `#![forbid(unsafe_code)]`; OS-control domain crates enforce `#![deny(unsafe_code)]`.
4. **Export Hardening (`guap-export`)**: CSV/TSV formula neutralization (`=`, `+`, `-`, `@`, `\t`, `\r`), offline CSP HTML reports, and SHA-256/512 custody sidecars.
5. **RDP & Session Stability**: `winctl2rust-win32` runs on native Win32 Common Controls (`ComCtl v6` `6.0.0.0` `app.manifest` embedded via `build.rs`) without GPU/WebView2 dependencies.
