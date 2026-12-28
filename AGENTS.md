# AGENTS.md; uds-kit

<!-- gen-agents-md v1 managed: begin (regenerate with scripts/gen-agents-md.py) -->
Generated 2026-12-09 from engineering-standards/estate.yml.

**What this is**: UDS transport helpers.

| Registry | |
|---|---|
| area | net |
| status | support |
| crates.io | `uds-kit` |
| site | https://uds-kit.wyattau.com/ |
| docs tier | k |

**Canon**: validation ladder and invariants live in engineering-standards/
AGENTS.md; fleet rules in ~/.config/opencode/instructions/; key pattern
in the estate-keys skill. Dogfood before writing: `gh search code --owner WyattAu`.
<!-- gen-agents-md v1 managed: end -->

<!-- hand-authored: preserved on regeneration -->
## Hard rules

- (repo-specific rules; what would break if an agent ignored them?)

## Known traps

- (lessons that cost real debugging time)
<!-- end hand-authored -->

## Where the truth lives

| Concern | File |
|---|---|
| Crate overview and usage | `README.md` |
| Requirements | `REQUIREMENTS.md` |
| Threat model | `THREAT-MODEL.md` |
| Pattern adoption record | `PATTERN_ADOPTION.md` |
| Crate manifest | `Cargo.toml` |
| Public surface | `src/lib.rs` |
| Error taxonomy | `src/error.rs` |
| Integration tests | `tests/connect.rs`, `tests/stream.rs` |
