# Non-Hooking Automation & 22-Tool Matrix

Every utility in `winctl2rust` is verified non-hooking and classified explicitly as **`ReadOnly`**, **`Mutating`**, or **`PrivilegedMutating`** (`winctl2rust catalog`).

---

## 1. Command, Process & Task Automation (`winctl2rust cmd` — 4 Tools)

| Subcommand | Equivalent | Risk | Capability |
| :--- | :--- | :--- | :--- |
| `cmd nircmd` | `NirCmd` | `Mutating` | Parse, dry-run preview, or run non-hooking NirCmd DSL commands |
| `cmd run` | `AdvancedRun` | `Mutating` | Validate or launch executables with working dir, priority, affinity, window state, and elevation profiles |
| `cmd from-proc` | `RunFromProcess` | `PrivilegedMutating` | Launch a child process with parent attribution via `PROC_THREAD_ATTRIBUTE_PARENT_PROCESS` |
| `cmd atnow` | `AtNow` | `Mutating` | Schedule one-shot delayed tasks via Windows Task Scheduler v2 `ITaskService` |

---

## 2. CoreAudio & Volume Control (`winctl2rust audio` — 4 Tools)

| Subcommand | Equivalent | Risk | Capability |
| :--- | :--- | :--- | :--- |
| `audio view` | `SoundVolumeView` | `Mutating` | Inspect and control CoreAudio endpoints, sessions, and subunits |
| `audio svcl` | `SoundVolumeCommandLine` | `Mutating` | Command-line CoreAudio volume, mute, switch, and default-endpoint control |
| `audio app-config` | `AppAudioConfig` | `Mutating` | Inspect and update per-application PropertyStore audio routing configuration |
| `audio volumouse` | `Volumouse` | `Mutating` | Rule-based mouse wheel / modifier volume control via `WM_INPUT` / `WH_MOUSE_LL` |

---

## 3. Multi-Monitor, DDC/CI & VESA EDID (`winctl2rust display` — 4 Tools)

| Subcommand | Equivalent | Risk | Capability |
| :--- | :--- | :--- | :--- |
| `display monitors` | `MultiMonitorTool` | `Mutating` | Inspect and configure multi-monitor CCD topology, primary display, and enable/disable state |
| `display ddc` | `ControlMyMonitor` | `Mutating` | Read and write DDC/CI VCP monitor features with MCCS 2.2a dictionary |
| `display info` | `MonitorInfoView` | `ReadOnly` | Enumerate live display targets, EDID serials, and timing capabilities |
| `display edid` | `DumpEDID` | `ReadOnly` | Pure-Rust VESA EDID 1.3/1.4 and CEA-861 binary block parser (`.bin`/`.hex`/`.reg`) |

---

## 4. Desktop, Windows, Clipboard, Fonts & Camera (`winctl2rust desktop` — 10 Tools)

| Subcommand | Equivalent | Risk | Capability |
| :--- | :--- | :--- | :--- |
| `desktop props` | `GUIPropView` | `Mutating` | Inspect and manipulate top-level and child window properties |
| `desktop windows` | `WinLister` | `Mutating` | List open windows with placement bounds and minimize/maximize/close actions |
| `desktop tree` | `WinExplorer` | `Mutating` | Walk recursive HWND child window trees and inspect/update control text or bounds |
| `desktop sysexport` | `SysExporter` | `ReadOnly` | Read `SysListView32`/`SysTreeView32` item text via non-injecting `LVM_GETITEMW`/`TVM_GETITEMW` |
| `desktop clipboard` | `InsideClipboard` | `Mutating` | Inspect active clipboard formats and payloads, or clear/set text |
| `desktop clip-hist` | `Clipboardic` | `Mutating` | Browse, restore, or purge local clipboard history archive |
| `desktop hotkeys` | `HotKeysList` | `ReadOnly` | Probe registered global hotkeys and decode `[MS-SHLLINK]` `.lnk` `wHotKey` bindings |
| `desktop keys` | `KeyboardStateView` | `ReadOnly` | Inspect virtual key states, scan codes, and localized key names |
| `desktop fonts` | `WinFontsView` | `ReadOnly` | Enumerate installed fonts and parse OpenType `name`/`OS2` tables |
| `desktop webcam` | `WebCamImageSave` | `Mutating` | Enumerate Media Foundation video capture sources and capture still frames |
