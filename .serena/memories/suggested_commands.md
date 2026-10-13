# Suggested Commands (Windows & PowerShell)

## งานพัฒนาและ Quality Gates
- รันตรวจสอบคุณภาพทั้งหมด: `just quality`
- รัน Unit Tests ฝั่ง Rust: `cargo test --workspace` (หรือ `just test`)
- ฟอร์แมตโค้ด: `just fmt`
- รัน Linter ทั้งหมด: `just lint`
- รัน Clippy เฉพาะทาง: `cargo clippy --workspace --all-targets --all-features -- -D warnings`

## ข้อกำหนดบน Windows
- Shell หลักใน justfile ถูกตั้งค่าเป็น `["pwsh.exe", "-NoLogo", "-Command"]`
- คำสั่ง linters ภายนอกที่เป็น optional (gdformat, gdlint, taplo, typos) จะมี `-` นำหน้าเพื่อไม่ให้ build ล้มเหลวหากยังไม่ได้ติดตั้ง
