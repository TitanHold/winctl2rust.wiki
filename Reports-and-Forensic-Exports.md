# Reports & Forensic Exports (`winctl2rust-report`)

`winctl2rust-report` exports any of the 22 tabular utilities and action audit records via **`guap-export`**:

- **7 Output Formats (`--format`)**: `table`, `csv` (RFC-4180 + formula neutralization), `tsv`, `json`, `jsonl`, `html` (strict offline CSP), `html-vertical`, and `markdown`.
- **Custody & Action Audit Sidecars (`--custody <PATH>`)**: Writes SHA-256 / SHA-512 custody sidecars alongside exported tables and JSONL audit records for mutating operations.
- **Bundle Exports (`winctl2rust export`)**: Exports single tools or category/suite bundles cleanly to disk.
