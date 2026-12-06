# Project: Bulk Crap Uninstaller — Rust Rewrite (`bcu-rs`)

## Role & Objective
You are a senior Rust systems engineer specializing in Windows internals. Build `bcu-rs`, a modern, memory-safe, single-binary Rust rewrite of Bulk Crap Uninstaller (BCU) targeting Windows 10/11 (x64 and ARM64).

The application must detect installed software across all major Windows sources, execute bulk interactive and silent uninstallations with minimal user input, scan and safely remove leftover files/registry keys using a confidence-scored engine, manage startup entries, and expose both a native GUI and a scriptable CLI.

## Core Design Principles
1. **Strict Separation of Engine and UI:** All discovery, uninstallation, leftover scanning, and safety logic lives in library crates. Both `bcu-cli` and `bcu-gui` are thin frontends over `bcu-core`.
2. **Testable by Default:** Abstract OS interactions (Registry, Filesystem, Process spawning, AppX/Package Managers) behind traits so unit and integration tests run deterministically without mutating the host machine.
3. **Safety First:** Never delete files or registry keys without passing through the safety filter (hardcoded OS/system path protection + shared-file protection). Always support `--dry-run`, System Restore point creation, and `.reg` backup export before destructive operations.
4. **Zero-Runtime Portable Binary:** Prefer pure Rust and native Win32/WinRT APIs over shelling out to PowerShell where feasible. Minimize external dependencies.

## Cargo Workspace Architecture
Initialize a Cargo workspace with the following crates:

```text
bcu-rs/
├── Cargo.toml                  # Workspace manifest
├── crates/
│   ├── bcu-win32/              # Safe Rust wrappers around `windows` crate (Registry, WinVerifyTrust, Icons, UAC, Restore Points, Job Objects)
│   ├── bcu-core/               # Core domain models, app discovery providers, installer heuristics, uninstall queue, leftover scanner, startup manager
│   ├── bcu-cli/                # Headless CLI (`bcu-cli list`, `uninstall`, `scan-junk`, `export`) with `--dry-run` and `--json`
│   └── bcu-gui/                # Native desktop GUI (`eframe`/`egui`) with virtualized app table, filters, bulk wizard, junk reviewer, startup manager
├── .opencode/skills/           # Agent skill modules (load via the `skill` tool before working on their respective domains)
└── tests/                      # Mock-driven integration tests & fixture data
```

## Phased Implementation Plan
Work through these phases sequentially. After each phase, run `cargo check --workspace`, `cargo test --workspace`, and `cargo clippy --workspace -- -D warnings`. Do not advance to the next phase until the current phase compiles cleanly and passes all tests.

### Phase 1: Workspace Setup, Win32 Layer & Discovery Engine
1. Set up the Cargo workspace and define core data structures in `bcu-core::model`:
   - `AppEntry`: `id`, `display_name`, `publisher`, `version`, `install_date`, `install_location`, `uninstall_string`, `quiet_uninstall_string`, `installer_type` (Msi, InnoSetup, Nsis, InstallShield, Squirrel, Burn, AppX, Steam, Scoop, Chocolatey, Winget, Portable, Unknown), `architecture` (X64, X86, Arm64, Neutral), `estimated_size_bytes`, `is_system_component`, `is_orphaned`, `certificate_status` (Valid, Invalid, Unsigned, Unchecked), `source`, `custom_note`.
2. Implement `bcu-win32` safe abstractions:
   - Registry reader supporting `HKLM` and `HKCU` across both 64-bit (`KEY_WOW64_64KEY`) and 32-bit (`KEY_WOW64_32KEY`) views.
   - Authenticode signature verification via `WinVerifyTrust` with an on-disk/in-memory cache.
   - UAC privilege check and self-elevation helper (`ShellExecuteW` with `"runas"`).
   - Windows System Restore point creation (`SRSetRestorePointW`).
3. Implement `AppProvider` trait and build discovery providers in `bcu-core::providers` (executed in parallel via `rayon`):
   - **Registry Provider:** `Software\Microsoft\Windows\CurrentVersion\Uninstall` (HKLM/HKCU, 64/32-bit).
   - **MSI Provider:** Query Windows Installer APIs (`MsiEnumProductsExW`, `MsiGetProductInfoExW`) to resolve hidden MSI install locations and product codes.
   - **Windows Store / AppX Provider:** Enumerate MSIX/AppX packages via WinRT `Windows::Management::Deployment::PackageManager`.
   - **Package Managers:** Detect Winget, Scoop (including custom `SCOOP` paths), and Chocolatey installations.
   - **Game Launchers:** Parse Steam `libraryfolders.vdf` and `appmanifest_*.acf` files.
   - **Orphaned App Detector:** Scan `Program Files`, `Program Files (x86)`, and `%LOCALAPPDATA%\Programs` for directories containing executables not claimed by any registered provider.
4. Implement deduplication and merging logic (e.g., matching MSI product codes and install locations with Registry entries so apps are not listed twice).

### Phase 2: Installer Heuristics & Bulk Uninstallation Queue
1. Implement `bcu-core::heuristics` to inspect `uninstall_string` and binary metadata/PE strings to classify the installer type and synthesize silent/quiet uninstall arguments when `quiet_uninstall_string` is missing.
2. Build `bcu-core::runner`:
   - Safe command-line tokenizer (handles unquoted paths with spaces, escaped quotes, and dotted arguments).
   - Process launcher wrapped in a Windows **Job Object** so child processes spawned by an uninstaller can be tracked to completion (preventing premature "finished" detection when a bootstrapper spawns a child).
   - Bulk `UninstallQueue` state machine supporting:
     - Sequential execution (mandatory for MSI due to Windows Installer mutex) vs. optional parallel execution for non-MSI uninstallers.
     - Pre-uninstall System Restore point creation.
     - Automatic termination of running processes locking the target install directory (with user consent).
     - Configurable per-app timeout, retry, skip, and abort controls.
     - Structured event stream (`tokio::sync::broadcast` or `mpsc`) for real-time progress reporting to CLI/GUI.

### Phase 3: Leftover (Junk) Scanner & Safety Engine
1. Implement `bcu-core::junk`:
   - Given one or more uninstalled `AppEntry` records, scan:
     - Leftover install directory and empty parent publisher folders.
     - `%APPDATA%`, `%LOCALAPPDATA%`, `%PROGRAMDATA%`, Start Menu shortcuts, and Desktop shortcuts.
     - Registry keys under `HKCU\Software`, `HKLM\Software`, `WOW6432Node`, and orphaned uninstall keys.
     - Scheduled tasks and Windows services pointing to deleted executables.
   - Assign every candidate a `ConfidenceLevel`: `VeryGood`, `Good`, `Questionable`, `Bad` (with human-readable `reason` strings).
2. Implement mandatory **Safety Guards** (`bcu-core::safety`):
   - Hardcoded denylist blocking deletion of Windows system directories (`C:\Windows`, `System32`, `Program Files` root, `Users` root, etc.) and critical registry hives.
   - **Shared Leftover Protection:** Cross-check every candidate path/key against all *remaining* installed apps so shared publisher folders, runtimes, or another installed version of the same app are never flagged as safe to delete.
   - **Generic Name Guard:** Never match leftovers by generic names (`Updater`, `Setup`, `Common`, `Bin`, `App`, `Microsoft`, etc.).
   - **Backup Before Delete:** Export registry keys to timestamped `.reg` files and optionally move files to the Windows Recycle Bin (`IFileOperation` / `SHFileOperationW`) instead of permanent deletion.

### Phase 4: Headless CLI (`bcu-cli`)
Build a full-featured CLI using `clap`:
- `bcu-cli list [--source <type>] [--filter <query>] [--json]`
- `bcu-cli uninstall <app-ids-or-list-file> [--quiet] [--remove-junk <confidence>] [--restore-point] [--dry-run] [--json]`
- `bcu-cli scan-junk <app-id> [--min-confidence <level>] [--json]`
- `bcu-cli startup list|disable|enable|delete`
- `bcu-cli export <path.json|path.csv>`
Ensure proper exit codes and zero interactive hangs when stdout is piped.

### Phase 5: Native Desktop GUI (`bcu-gui`)
Build a high-density, responsive desktop interface with `eframe`/`egui`:
- **Main View:** Virtualized, sortable, resizable multi-column table (Checkbox, Icon, Name, Publisher, Version, Size, Install Date, Source, Certificate Status, Quiet Support, Custom Note).
- **Filtering & Presets:** Instant search bar + toggleable filter chips (Hide System Components, Show Store Apps, Show Orphaned, Invalid Uninstallers, Unsigned Apps).
- **Bulk Uninstall Wizard:** Review selected apps -> Choose options (Quiet mode, Restore point, Kill running apps, Backup registry) -> Live progress log -> Post-uninstall Leftover Review screen grouped by confidence level.
- **Startup Manager Tab:** View/toggle/delete Run/RunOnce keys, Startup folder items, and Scheduled Tasks.
- **UX Polish:** System/Light/Dark theme switcher, background async scanning with a non-blocking progress bar, right-click context menu (Open install dir, Open in Regedit, Copy uninstall command, Add custom note, Uninstall).

### Phase 6: Hardening, Packaging & CI
1. Embed a Windows application manifest (`build.rs` + `winres`) requesting `highestAvailable` or `requireAdministrator` (with CLI flag support) and enabling Per-Monitor V2 DPI awareness.
2. Configure release profile (`lto = true`, `codegen-units = 1`, `strip = true`, `panic = "abort"`) for minimal binary size.
3. Add a GitHub Actions workflow (`.github/workflows/ci.yml`) running `cargo fmt --check`, `cargo clippy`, `cargo test` on `windows-latest`, and building release artifacts for `x86_64-pc-windows-msvc` and `aarch64-pc-windows-msvc`.

## Execution Rules
- Before writing code for any phase, briefly outline the files and traits you will create.
- Never run destructive uninstall or delete commands against the live host OS during development or testing. Always use mocked traits or temporary sandbox directories (`tempfile::TempDir`).
- Load and follow the corresponding skill via the `skill` tool (from `.opencode/skills/`) whenever working on Win32 FFI, installer heuristics, leftover scanning, or the GUI table.

## graphify

This project has a knowledge graph at graphify-out/ with god nodes, community structure, and cross-file relationships.

When the user types `/graphify`, use the installed graphify skill or instructions before doing anything else.

Rules:
- When graphify-out/graph.json exists, run `graphify query "<question>"` before your first grep, search or source-file read for a codebase question, and put this rule in every subagent prompt that explores code. Read raw files only for lines the graph or an earlier read already located. Use `graphify path "<A>" "<B>"` for relationships and `graphify explain "<concept>"` for focused concepts. When the answer is under a Markdown heading, `graphify section "<heading>"` prints that section's text, so the .md need not be opened. These return a scoped subgraph, usually much smaller than GRAPH_REPORT.md or raw grep output.
- Dirty graphify-out/ files are expected after hooks or incremental updates; dirty graph files are not a reason to skip graphify. Only skip graphify if the task is about stale or incorrect graph output, or the user explicitly says not to use it.
- If graphify-out/wiki/index.md exists, use it for broad navigation instead of raw source browsing.
- Read graphify-out/GRAPH_REPORT.md only for broad architecture review or when query/path/explain do not surface enough context.
- After modifying code, run `graphify update .` to keep the graph current (AST-only, no API cost).
- A committed graphify-out/graph.json is rewritten whole on every build, so a large diff to it in a pull request is expected. Do not flag it as churn or suggest skipping the graph rebuild or its hooks.
