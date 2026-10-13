# Conventions & Coding Standards

## กฎภาษาและความเห็น (Comment Rules)
- คอมเมนต์ทั้งหมดในโค้ดต้องใช้ **ภาษาไทย** อธิบายว่า **ทำไม (WHY)** ไม่ใช่บอกว่าทำอะไร (WHAT)
- คำศัพท์เทคนิค, ชื่อ API, ตัวแปร, และคำสั่ง ให้คงภาษาอังกฤษ
- TODO comment ต้องมี Task ID กำกับเสมอ เช่น `// TODO(TASK-123): ...`

## มาตรฐานภาษา Rust
- ห้ามใช้ `.unwrap()` ใน production code เด็ดขาด (ใช้ `?`, `unwrap_or`, `match`, `if let`)
- จัดการ error ด้วย `thiserror`
- Logic ฝั่ง core (Combat, AI, Pathfinding) เป็น synchronous ทำงานบน main thread ของ Godot

## มาตรฐาน GDScript & Godot
- Type Hints ต้องครบทุกตัวแปรและฟังก์ชัน
- ใช้ Early Return Pattern ลดความลึกของเงื่อนไข
- ห้ามใช้คำศัพท์ต้องห้าม: ห้ามใช้ "Card", "Deck", "Hand" (ใช้ Unit Display, Party, Party Slots แทน)
