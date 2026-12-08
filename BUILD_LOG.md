# Build Log - GraphCraft

## v0.1.0 (2026-12-08)
- **Pipeline**: `scripts/release.ps1 -Publish` on Windows x64 (Rust stable, NSIS `makensis`).
- **Pre-release fixes**:
  - `885ec1c`: stripped leading UTF-8 BOM (`\u{feff}`) on stdio JSON-RPC lines in `graphcraft-mcp` after PowerShell 5.1 pipe smoke check hit `Parse error: expected value at line 1 column 1`.
- **Verification**: `cargo fmt --all --check` ok, `cargo clippy --workspace --all-targets --all-features -- -D warnings` ok, `cargo test --workspace` 53/53 passed, release smoke (`app`, `cli`, `MCP initialize`) ok, cross-platform GitHub Actions CI (`47959243526`) green.
- **Published Assets** (`https://github.com/sandraschi/graphcraft/releases/tag/v0.1.0`):
  - `graphcraft-0.1.0-setup.exe` (5.3 MB)
  - `graphcraft-app.exe` (16.8 MB)
  - `graphcraft-mcp.exe` (2.8 MB)
  - `graphcraft-0.1.0-windows-x64-portable.zip` (8.1 MB)
  - `SHA256SUMS.txt`
