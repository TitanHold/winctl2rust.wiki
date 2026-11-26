# Validation Rules & Status Codes (`winctl2rust`)

## 1. Mutation Policy Gate Validation

`winctl2rust` enforces three distinct safety states:
1. **Default Read-Only / Dry-Run Preview (`--dry-run`)**: All mutating commands (`cmd`, `audio`, `display`, `desktop`) preview their planned Win32/COM/CoreAudio operations cleanly without altering OS state.
2. **Double-Flag Destructive CLI Confirmation**: Mutating execution requires **both** `--allow-mutating` and `--confirm-destructive`; supplying only one fails with a policy refusal error.
3. **MCP `-32003` Safety Refusal**: In `PolicyMode::ReadOnlyOnly`, any `[MUT]` MCP tool call fails closed with JSON-RPC `-32003`, alongside `-32700` (parse error), `-32601` (unknown tool/method), and `-32602` (invalid params).

## 2. Offline Parser Diagnostics

Truncated or malformed VESA EDID binaries (`display edid`), `.lnk` shortcuts (`desktop hotkeys`), or font files (`desktop fonts`) return structured validation errors cleanly without panicking.
