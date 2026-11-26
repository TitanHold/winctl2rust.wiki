# Building, Testing & CI/CD (`winctl2rust`)

Requires **Rust `1.88+`** (`edition = "2024"`) and sibling `../guap-kit` checkout:

```powershell
cargo fmt --all -- --check
cargo clippy --workspace --all-targets --offline -- -D warnings
cargo check --workspace --offline
cargo test --workspace --offline

# Inspect 22-tool catalog & 40-tool MCP schema
cargo run --offline -p winctl2rust-cli -- catalog
cargo run --offline -p winctl2rust-cli -- mcp --tools
```

Cross-workspace E2E & R4 gate via `guap-e2e`:

```powershell
cargo run --offline --bin guap-e2e -- --all --r4-check --target winctl2rust --json
```
