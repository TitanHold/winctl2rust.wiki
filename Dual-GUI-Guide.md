# Dual-GUI Guide (`winctl2rust-win32` & `winctl2rust-iced`)

`winctl2rust` ships native Win32 (`winctl2rust-win32`) and cross-platform Iced (`winctl2rust-iced`) GUIs powered by **`guap-gui-win32`** and **`guap-gui-iced`**:

| Surface | `winctl2rust-win32` | `winctl2rust-iced` |
| :--- | :--- | :--- |
| **Stack** | Native Win32 virtual `SysListView32` (`winsafe` + `LVS_OWNERDATA`) | Pure-Rust `iced 0.14` (`wgpu` + `tiny-skia` software fallback) |
| **Platforms** | Windows (`x86_64`) | Windows, Linux, macOS |
| **Tool Categories** | `cmd`, `audio`, `display`, `desktop` (all 22 utilities) | Category/tool switcher with offline EDID/font/hotkey support |
| **Filtering & Detail** | `GuapQuery` filter bar, sortable columns, detail JSON + raw hex pane | Paginated `IcedDataGrid`, filter bar, JSON/hex inspector |
| **Exports** | 7-format `guap-export` + SHA-256/512 `--custody` sidecar | Identical 7-format export bundle + custody digest |

```powershell
# Launch platform default GUI
winctl2rust gui

# Launch cross-platform Iced UI on Windows
winctl2rust gui --iced
```
