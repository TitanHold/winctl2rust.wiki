# Non-Hooking Automation & 22-Tool Matrix

Every utility in `winctl2rust` is verified non-hooking and classified explicitly as **`ReadOnly`**, **`Mutating`**, or **`PrivilegedMutating`** (`winctl2rust catalog`).

---

## 1. Command, Process & Task Automation (`winctl2rust cmd` — 4 Tools)

| Subcommand | Tool ID | Risk | Capability |
| :--- | :--- | :--- | :--- |
| `cmd script` | `cmd_script` | `Mutating` | Parse, dry-run preview, or run non-hooking automation script DSL commands |
| `cmd run` | `cmd_run` | `Mutating` | Validate or launch executables with working dir, priority, affinity, window state, and elevation profiles |
| `cmd from-proc` | `cmd_from_proc` | `PrivilegedMutating` | Launch a child process with parent attribution via `PROC_THREAD_ATTRIBUTE_PARENT_PROCESS` |
| `cmd atnow` | `cmd_atnow` | `Mutating` | Schedule one-shot delayed tasks via Windows Task Scheduler v2 `ITaskService` |

---

## 2. CoreAudio & Volume Control (`winctl2rust audio` — 4 Tools)

| Subcommand | Tool ID | Risk | Capability |
| :--- | :--- | :--- | :--- |
| `audio view` | `audio_view` | `Mutating` | Inspect and control CoreAudio endpoints, sessions, and subunits |
| `audio ctl` | `audio_ctl` | `Mutating` | Command-line CoreAudio volume, mute, switch, and default-endpoint control |
| `audio app-config` | `audio_app_config` | `Mutating` | Inspect and update per-application `PropertyStore` audio routing configuration |
| `audio wheel` | `audio_wheel` | `Mutating` | Rule-based mouse wheel / modifier volume control via `WM_INPUT` / `WH_MOUSE_LL` |

---

## 3. Multi-Monitor, DDC/CI & VESA EDID (`winctl2rust display` — 4 Tools)

| Subcommand | Tool ID | Risk | Capability |
| :--- | :--- | :--- | :--- |
| `display monitors` | `display_monitors` | `Mutating` | Inspect and configure multi-monitor CCD topology, primary display, and enable/disable state |
| `display ddc` | `display_ddc` | `Mutating` | Read and write DDC/CI VCP monitor features with MCCS 2.2a dictionary |
| `display info` | `display_info` | `ReadOnly` | Enumerate live display targets, EDID serials, and timing capabilities |
| `display edid` | `display_edid` | `ReadOnly` | Pure-Rust VESA EDID 1.3/1.4 and CEA-861 binary block parser (`.bin`/`.hex`/`.reg`) |

---

## 4. Desktop, Windows, Clipboard, Fonts & Camera (`winctl2rust desktop` — 10 Tools)

| Subcommand | Tool ID | Risk | Capability |
| :--- | :--- | :--- | :--- |
| `desktop props` | `desktop_props` | `Mutating` | Inspect and manipulate top-level and child window properties |
| `desktop windows` | `desktop_windows` | `Mutating` | List open windows with placement bounds and minimize/maximize/close actions |
| `desktop tree` | `desktop_tree` | `Mutating` | Walk recursive HWND child window trees and inspect/update control text or bounds |
| `desktop ctrl-export` | `desktop_ctrl_export` | `ReadOnly` | Read `SysListView32`/`SysTreeView32` item text via non-injecting `LVM_GETITEMW`/`TVM_GETITEMW` |
| `desktop clipboard` | `desktop_clipboard` | `Mutating` | Inspect active clipboard formats and payloads, or clear/set text |
| `desktop clip-hist` | `desktop_clip_hist` | `Mutating` | Browse, restore, or purge local clipboard history archive |
| `desktop hotkeys` | `desktop_hotkeys` | `ReadOnly` | Probe registered global hotkeys and decode `[MS-SHLLINK]` `.lnk` `wHotKey` bindings |
| `desktop keys` | `desktop_keys` | `ReadOnly` | Inspect virtual key states, scan codes, and localized key names |
| `desktop fonts` | `desktop_fonts` | `ReadOnly` | Enumerate installed fonts and parse OpenType `name`/`OS2` tables |
| `desktop webcam` | `desktop_webcam` | `Mutating` | Enumerate Media Foundation video capture sources and capture still frames |
