# Task Completion & Definition of Done

## Definition of Done (Real-World Behavior Delivery)
- งานจบจริงเมื่อแสดงพฤติกรรมจริงในระดับผลลัพธ์ (ข้อมูลเข้า -> ระบบตอบสนองอะไรออกมา)
- ห้ามอ้างแค่เทสผ่าน (exit 0) หรืออ้างว่าทำตามขั้นตอน โดยไม่อธิบายผลลัพธ์จริงที่ใช้งานได้

## Quality Gate Checklist ก่อน Commit
1. รัน `just fmt` ผ่าน
2. รัน `just lint` (Clippy ไม่มี warning) ผ่าน
3. รัน `cargo test --workspace` ผ่านทุกตัว (ปัจจุบัน 29/29 passed)
4. อัปเดต `docs/CHANGELOG.md` ทุกครั้งที่มีการเปลี่ยนแปลงฟีเจอร์หรือการตัดสินใจสำคัญ
5. ตรวจสอบว่าไม่มีโค้ดหลุด scope หรือแก้ไขนอกเหนือจากที่ตกลงกับผู้ใช้
