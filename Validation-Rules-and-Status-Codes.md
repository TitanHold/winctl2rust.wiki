# Validation Rules & Status Codes (`winctl2rust`)

## 1. Mutation Policy Gate Validation

`winctl2rust` enforces three distinct safety states:
1. **Default Read-Only / Dry-Run Preview (`--dry-run`)**: All mutating commands (`cmd`, `audio`, `display`, `desktop`) preview their planned Win32/COM/CoreAudio operations cleanly without altering OS state.
2. **Double-Flag Destructive CLI Confirmation**: Mutating execution requires **both** `--allow-mutating` and `--confirm-destructive`; supplying only one fails with a policy refusal error.
3. **MCP `-32003` Policy Precedence & `-32602` Schema Validation**: Policy gates (`-32003` `SAFETY REFUSAL`) execute **before** pre-execution JSON Schema parameter validation (`-32602` `Invalid params`) on both `tools/call` and `guap/rollback`. Parse errors return `-32700`, unknown methods/tools return `-32601`, and non-restorable `guap/rollback` snapshots (including `cmd_run`, `cmd_from_proc`, and truncated `> 64 KiB` snapshots) return `-32602` once policy permits execution. Schema parity covers flat `LaunchProfile` keys (`cmd_run`, `cmd_run_validate`), structured `run_at` objects (`cmd_atnow`), and mixed audio arguments (`audio_view_control`, `audio_ctl`).

## 2. Offline Parser Diagnostics

Truncated or malformed VESA EDID binaries (`display edid`), `.lnk` shortcuts (`desktop hotkeys`), or font files (`desktop fonts`) return structured validation errors cleanly without panicking.
