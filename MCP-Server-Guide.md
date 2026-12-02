# MCP Server Guide (`winctl2rust-mcp`)

`winctl2rust-mcp` implements JSON-RPC 2.0 `stdio` (`2024-11-05`) on top of `guap-mcp`, exposing **40 tools total**: **`24` read-only tools** and **`16` policy-gated mutating tools (`[MUT]`)**, and advertises `capabilities.experimental.guapRollback = true` during `initialize`.

---

## 1. Client Setup, CLI Flags & Schema Dump

```json
{
  "mcpServers": {
    "winctl2rust": {
      "command": "winctl2rust-mcp",
      "args": ["--rollback-dir", "./rollbacks"]
    }
  }
}
```

```powershell
winctl2rust mcp --tools
winctl2rust mcp --allow-mutating --rollback-dir ./rollbacks
winctl2rust-mcp --dry-run-only --rollback-dir ./rollbacks
```

| Flag (`winctl2rust-mcp` / `winctl2rust mcp`) | Purpose |
|---|---|
| `--tools` | Dump JSON Schemas for all 40 MCP endpoints and exit |
| `--allow-mutating` | Enable `PolicyMode::AllowMutating` (still requires `confirm_destructive: true` per live mutation or `guap/rollback`) |
| `--dry-run-only` | Enable `PolicyMode::DryRunOnly` (overrides `--allow-mutating`; permits `dry_run: true` previews only) |
| `--rollback-dir <PATH>` | Persist `RollbackSnapshot` JSON receipts across server restarts |

---

## 2. Read-Only Tools (`24` Total, Always Permitted)

- **Audio (`4`)**: `audio_app_config`, `audio_ctl_status`, `audio_view`, `audio_wheel_rules`
- **Command Preview/Inspect (`6`)**: `cmd_atnow_tasks`, `cmd_from_proc_candidates`, `cmd_run_profiles`, `cmd_run_validate`, `cmd_script_parse`, `cmd_script_preview`
- **Display (`4`)**: `display_ddc_vcp`, `display_edid`, `display_info`, `display_monitors`
- **Desktop (`10`)**: `desktop_clip_hist`, `desktop_clipboard`, `desktop_ctrl_export`, `desktop_fonts`, `desktop_hotkeys`, `desktop_keys`, `desktop_props`, `desktop_tree`, `desktop_webcam`, `desktop_windows`

## 3. Policy-Gated Mutating Tools (`16` Total, `[MUT]`)

Invoking any `[MUT]` endpoint in default `PolicyMode::ReadOnlyOnly` returns JSON-RPC `-32003` (`SAFETY REFUSAL`) **before** `-32602` JSON Schema parameter validation unless explicitly allowed and paired with `confirm_destructive: true`:

- **Audio (`4`)**: `audio_app_config_update`, `audio_ctl`, `audio_view_control`, `audio_wheel`
- **Command (`4`)**: `cmd_atnow`, `cmd_from_proc`, `cmd_run`, `cmd_script`
- **Display (`2`)**: `display_ddc_set`, `display_monitors_apply`
- **Desktop (`6`)**: `desktop_clip_hist_control`, `desktop_clipboard_control`, `desktop_props_control`, `desktop_tree_control`, `desktop_webcam_capture`, `desktop_windows_control`

Schema parity aligns flat `LaunchProfile` keys on `cmd_run`/`cmd_run_validate`, structured `run_at` objects without `when` on `cmd_atnow`, and mixed argument forms on `audio_view_control` / `audio_ctl`.

## 4. `guap/rollback` (`14` Restorable / `2` Non-Restorable) & Mid-Flight Recovery

- **Restorable (`14`)**: `audio_app_config_update`, `audio_ctl`, `audio_view_control`, `audio_wheel`, `cmd_atnow`, `cmd_script`, `display_ddc_set`, `display_monitors_apply`, `desktop_clip_hist_control`, `desktop_clipboard_control`, `desktop_props_control`, `desktop_tree_control`, `desktop_webcam_capture`, `desktop_windows_control` (snapshots exceeding the 64 KiB payload cap or overwriting pre-existing scheduled tasks/export files mark `restorable: false` and reject rollback with `-32602`).
- **Non-Restorable (`2`, `restorable: false`)**: `cmd_run`, `cmd_from_proc` (live process spawns cannot be undone via `guap/rollback`; `-32003` policy gates still take precedence over `-32602`).
- **Mid-Flight Batch Recovery (`4` Loops)**:
  - `cmd_script`: reverts completed DSL steps in reverse order if a later step fails.
  - `audio_wheel`: reverts earlier applied audio mutations in reverse order if a subsequent step fails.
  - `desktop_clip_hist_control` (`capture_current`): inserts multi-format clipboard captures atomically inside a SQLite transaction (`insert_entries_atomic`).
  - `display_monitors_apply`: `apply_staged_display_sequence` restores the prior monitor profile if staging item *k* or the final commit fails after staging at least one monitor.
