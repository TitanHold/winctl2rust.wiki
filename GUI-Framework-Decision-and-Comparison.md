# GUI Framework Decision & Comparison

Combining `winctl2rust-win32` and `winctl2rust-iced` delivers both instant native HWND inspection on Windows desktops and portable offline EDID/hotkey/font inspection on Linux (macOS currently unsupported):

- **`winctl2rust-win32` (`guap-gui-win32`)**: Runs directly on Win32 Common Controls v6 (`ComCtl v6` `app.manifest` embedded in binaries and tests) with zero WebView2 or GPU dependency — ideal for inspecting live window trees (`desktop windows`/`tree`), hotkeys, and CoreAudio sessions over Remote Desktop.
- **`winctl2rust-iced` (`guap-gui-iced`)**: Compiles everywhere (`iced 0.14` + `tiny-skia` CPU fallback) while reusing the exact same `guap-table` providers and `guap-export` exporters.
