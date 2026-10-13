# Core Architecture & Source Map

Blink Arcana เป็นเกมแนว Tactical RPG (Godot 4.x + Rust via GDExtension)

## โครงสร้างโมดูลหลัก
- `rust/crates/blink-core`: Game logic หลัก, deterministic systems, combat, pathfinding, AI
- `rust/crates/blink-gdext`: GDExtension bridge เชื่อมต่อระหว่าง Godot 4.x กับ blink-core
- `rust/crates/blink-proto`: Protobuf data definitions และ serialization
- `rust/crates/blink-cli`: Tooling CLI สำหรับพัฒนาและบิลด์
- `godot/`: โปรเจกต์ Godot Engine (Scenes, UI, Resources, GDScript controllers)
- `docs/`: ข้อกำหนดและเอกสารการออกแบบ (GDD, PDR, CLASS_TREE, WEAPON_SYSTEM, TASK_PLAN)

## แผนที่ความจำที่เกี่ยวข้อง
- เทคโนโลยีและเครื่องมือ: `mem:tech_stack`
- คำสั่งพัฒนาและทดสอบบน Windows: `mem:suggested_commands`
- มาตรฐานโค้ดและการตั้งชื่อ: `mem:conventions`
- เกณฑ์การส่งมอบงานและการตรวจรับ: `mem:task_completion`
- กฎเหล็กเมื่อพบปัญหา: `mem:stop_and_report_rule`
- การบันทึกบทเรียนและความซื่อสัตย์: `mem:proactive-persistence-and-honesty`
