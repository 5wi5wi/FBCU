# Project: RBU — Rust Bulk Uninstaller (`rbu`)

Senior Rust systems & Windows internals codebase targeting Windows 10/11 (x64 and ARM64).

## Architecture & Invariants
- **Workspace crates:**
  - `crates/rbu-win32`: All Win32/WinRT FFI (Registry, MSI, AppX, WinVerifyTrust, Icons, UAC, Restore Points, Job Objects, Recycle Bin, Shortcuts, Restart Manager, Scheduled Tasks). Document every `unsafe` block with a `SAFETY:` comment.
  - `crates/rbu-core`: Domain models, discovery providers, installer heuristics, uninstall queue, leftover/dead-registry cleanup, safety engine, startup manager. Platform calls go through `ports` traits.
  - `crates/rbu-cli`: `clap` headless CLI (`rbu`) with `--dry-run`, `--json`, and stable exit codes.
  - `crates/rbu-gui`: Native `eframe`/`egui` desktop frontend following `DESIGN.md`.
- **Memory safety:** Preserve `#![forbid(unsafe_code)]` in `rbu-core`, `rbu-cli`, and `rbu-gui`.
- **Testable by default:** Keep OS interactions behind `ports` traits. Never run destructive uninstall, registry, or delete operations against the live host OS—use mocks or `tempfile::TempDir`.
- **Safety first:** Never bypass `rbu-core::safety` guards (system denylist, shared-leftover protection, generic-name guard). Always export `.reg` backups before registry deletion and keep RBU starting unelevated by default.
- **Lean dependencies:** Prefer pure Rust and native Win32/WinRT APIs over shelling out to PowerShell; avoid adding crates unless strictly necessary.

## Session Efficiency
- **Skills:** Load at most 1–2 skills strictly required by the task. Follow `DESIGN.md` directly instead of stacking UI/style skill packs, and skip output-brevity skills on coding turns.
- **File reads:** Locate targets first via `graphify` or grep, then read related files in batches rather than one-by-one probes.
- **Edits:** Consolidate related changes per file into fewer, complete edits instead of many tiny sequential patches.
- **Cargo cadence:** Run targeted checks (`cargo check -p <crate>`) only at logical milestones—not after every edit—and run the full gate once at the end.
- **Lean tool output:** Prefer quiet commands (`cargo test -q`, `git status -s`) so logs do not inflate context across steps.

## Graphify
- When `graphify-out/graph.json` exists, run `graphify query "<question>"` (or `graphify path` / `graphify explain` / `graphify section`) before your first grep or source read, and pass this rule to exploring subagents. Use `graphify-out/wiki/index.md` for broad navigation and `GRAPH_REPORT.md` only when scoped queries fall short.
- Dirty `graphify-out/` files are normal and not a reason to skip graphify.
- Run `graphify update .` (AST-only) **once** after final verification, not mid-task.

## Final Verification Gate
Before finishing a task, verify the workspace passes cleanly:
- `cargo fmt --all -- --check`
- `cargo clippy --workspace --all-targets --locked -- -D warnings`
- `cargo test --workspace --locked`
- `cargo build --release -p rbu-gui` (when GUI/packaging code changes)

### Local Rust Tooling & Verification
- **Testing:** Prefer `cargo nextest run --workspace --locked` for fast parallel unit and integration test runs (fall back to `cargo test --workspace --locked` if `cargo-nextest` is unavailable). Run `cargo test --doc --workspace --locked` at the final gate if public doc-tests were added or modified.
- **Security & dependencies:** Whenever `Cargo.toml` or `Cargo.lock` changes (or before cutting a release), run `cargo audit` and `cargo deny check` (if `deny.toml` is present) to check RustSec advisories, licenses, and duplicate/banned crates.
- **Binary size:** When optimizing footprint or touching GUI/asset dependencies, measure impact with `cargo bloat --release -p rbu-gui --crates`.
- **Caching & linking:** Do not commit local `sccache` or `rust-lld` settings into the repo's `.cargo/config.toml`; keep them in `%USERPROFILE%\.cargo\config.toml` so CI stays portable.
