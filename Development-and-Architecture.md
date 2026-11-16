# Development & Architecture / การพัฒนาและโครงสร้างระบบ

## 1. Tech Stack

- **Desktop App Shell:** [Tauri v2](https://v2.tauri.app/) (`tauri` v2, `tauri-plugin-dialog` v2)
- **Frontend:** TypeScript, Vite, Vanilla DOM & CSS (`src/`)
- **Backend:** Rust (Edition 2021) — `serde`, `serde_json`, `zip` (deflate), `sha2`, `ureq` (`native-tls`, `gzip`), `flate2`
- **Packaging:** Windows MSI (`en-US`) และ NSIS (`currentUser`) ตั้งค่าใน `src-tauri/tauri.conf.json`

---

## 2. Prerequisites (สิ่งที่ต้องติดตั้งเพื่อรันและคอมไพล์)

- **Windows 10 / 11** พร้อม **Microsoft Edge WebView2** runtime
- **Node.js** และ `npm`
- **Rust toolchain** (`rustup` / `cargo`)
  - หมายเหตุ: ไฟล์ `src-tauri/.cargo/config.toml` ตั้งค่า `rustflags = ["-C", "link-self-contained=yes"]` สำหรับ target `x86_64-pc-windows-gnu` (MinGW-w64) ไว้ให้แล้ว และสามารถคอมไพล์ด้วย target มาตรฐาน `x86_64-pc-windows-msvc` (Visual Studio C++ Build Tools) ได้เช่นกัน

---

## 3. คำสั่งพัฒนา บิลด์ และทดสอบ (Commands)

```powershell
# 1. ติดตั้ง Dependencies ฝั่ง Frontend
npm install

# 2. รันโหมดพัฒนา (เปิดทั้ง Vite dev server พอร์ต 1420 และหน้าต่าง Tauri)
npm run tauri dev

# 3. คอมไพล์ตัวติดตั้ง Windows (.msi และ .exe)
# ผลลัพธ์จะอยู่ที่ src-tauri/target/release/bundle/
npm run tauri build
```

### คำสั่งตรวจสอบและรันชุดทดสอบ (Tests & Typecheck)

```powershell
# ตรวจสอบ TypeScript
npm run typecheck

# รัน Unit tests ฝั่ง Frontend (node --test)
npm test

# รัน Unit tests ฝั่ง Rust
cargo test --manifest-path src-tauri/Cargo.toml
```

> หมายเหตุ: ใน `src-tauri/src/logic/thunderstore.rs` มีการทดสอบแบบต่อเน็ตจริง (`live_thunderstore_fetch_plan_and_download_repolib`) ที่ติด `#[ignore]` ไว้เป็นค่าเริ่มต้นเพื่อไม่ให้พึ่งอินเทอร์เน็ตระหว่างรันทดสอบปกติ

---

## 4. โครงสร้างโปรเจกต์ (Project Structure)

```text
.
├── index.html                     # หน้า HTML หลักของ Frontend
├── package.json                   # สคริปต์ Vite / TypeScript / Tauri CLI
├── repo-mod-manager-logo.svg      # โลโก้แอปพลิเคชัน
├── tsconfig.json                  # การตั้งค่า TypeScript
├── vite.config.ts                 # การตั้งค่า Vite bundler
├── src/
│   ├── main.ts                    # จุดเริ่มต้น Frontend (Mount ModManagerApp)
│   ├── i18n/dictionary.ts         # พจนานุกรมภาษาไทย (th) และอังกฤษ (en)
│   ├── ipc/tauriClient.ts         # Wrapper เรียก Tauri IPC commands
│   ├── logic/                     # ฟังก์ชันช่วยฝั่ง Client และ Unit test
│   ├── styles/app.css             # สไตล์ชีตหลักของแอป
│   ├── types/models.ts            # โครงสร้างข้อมูล TypeScript (ตรงกับ Rust models)
│   └── ui/                        # มุมมองแต่ละแท็บ (Mods, Thunderstore, Conflicts, Backups, Profiles, Tools, Logs)
└── src-tauri/
    ├── Cargo.toml                 # Dependencies ฝั่ง Rust
    ├── tauri.conf.json            # การตั้งค่าหน้าต่างแอปและตัวติดตั้ง MSI / NSIS
    ├── capabilities/default.json  # สิทธิ์ความสามารถของ Tauri v2
    ├── icons/                     # ไอคอนแอป (.ico / .png)
    └── src/
        ├── main.rs                # สร้าง Tauri Builder, จัดการ State และลงทะเบียน Commands
        ├── commands.rs            # Tauri IPC commands ทั้งหมดที่เปิดให้ Frontend เรียก
        ├── models.rs              # Structs & Enums สำหรับ Serialize/Deserialize ผ่าน IPC และ JSON
        ├── error.rs               # ชนิดข้อผิดพลาดมาตรฐานของแอป (AppError)
        ├── file_ops/              # archive.rs, backup.rs, binary_patch.rs, config_parser.rs, deploy.rs
        └── logic/                 # detector.rs, conflicts.rs, state_store.rs, thunderstore.rs
```

---

## 5. สถาปัตยกรรมการสื่อสาร (IPC Architecture)

- **State Management:** ฝั่ง Rust ใช้ `Mutex<AppManager>` และ `Mutex<ThunderstoreCatalogCache>` จัดการผ่าน Tauri `State` (`src-tauri/src/main.rs`)
- **Snapshot Pattern:** คำสั่งส่วนใหญ่ใน `commands.rs` จะอัปเดตสถานะบนดิสก์แบบ Atomic (`atomic_write_bytes`) แล้วคืนค่า `AppSnapshot` (ประกอบด้วย `state`, `detection`, `conflicts`, `logs`, `dataDir`, `pendingSync`) กลับไปให้ Frontend (`ModManagerApp`) re-render ทันที
- **External Network Access:** การเชื่อมต่ออินเทอร์เน็ตทั้งหมด (ดึงแคตตาล็อก Thunderstore, อ่าน README ของแพ็กเกจ, ดาวน์โหลดไฟล์ม็อด `.zip`) ทำงานฝั่ง Rust ผ่าน `ureq` + `native-tls`
