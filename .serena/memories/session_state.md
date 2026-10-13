# Project Session Context & Current State (Updated)

## Toolchain & Environment
- OS: Windows 11
- Shell: PowerShell 7 (`pwsh.exe`)
- Linker: MSVC `link.exe` configured in `rust/.cargo/config.toml`
- Task Runner: `just` with `set windows-shell := ["pwsh.exe", "-NoLogo", "-Command"]`
- Quality gate command: `just quality` (passes 100%), `just test-rust` (passes 29/29 tests)

## Architecture & Frameworks
- Engine: Godot 4.x + Rust (GDExtension)
- Core Logic: `rust/crates/blink-core`
- Proto / GDExtension: `rust/crates/blink-proto`, `rust/crates/blink-gdext`
- Editor: Zed / VS Code (Settings synced in `.zed/settings.json`, `.vscode/settings.json`, tasks in `.zed/tasks.json`)

## Codebase Status & Quality
1. `just quality`: ผ่านฉลุย (fmt + clippy 0 warning ทุก crate รวมทั้ง `blink-cli` และ `blink-gdext`)
2. `just test-rust`: 29/29 tests ผ่าน 100%
3. `clippy.toml`: ปรับ valid TOML format ไม่ให้ parse error
4. Docs: ย้ายเข้า `docs/` ครบถ้วน
5. Media: จัดเก็บใน `media/trailer/`
