# Tech Stack & Toolchain

- **Game Engine**: Godot Engine 4.x (GDScript + GDExtension)
- **Core Systems**: Rust (Edition 2024), MSVC Toolchain บน Windows 11
- **Interoperability**: godot-rust (gdext), Prost (Protobuf)
- **Task Runner**: Just (`justfile` รันผ่าน PowerShell 7 `pwsh.exe`)
- **Editor & IDE**: Zed Editor (เชื่อมต่อ `rust-analyzer` และ Godot LSP port 6005, Debug port 6007)
- **Linker Config**: ชี้ตรงไปยัง MSVC `link.exe` ใน `rust/.cargo/config.toml` ป้องกันปัญหา missing `lld-link`
