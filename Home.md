<p align="center">
  <img src="https://raw.githubusercontent.com/PondThiti/R.E.P.O.-Mod-Manager/main/repo-mod-manager-logo.svg" alt="R.E.P.O. Mod Manager" width="380" />
</p>

<h1 align="center">R.E.P.O. Mod Manager Wiki</h1>

ยินดีต้อนรับสู่ Wiki อย่างเป็นทางการของ **R.E.P.O. Mod Manager** — โปรแกรมจัดการม็อดและสกินบน Windows สำหรับเกม **R.E.P.O.** (Steam App ID `3241660`) พัฒนาด้วย Tauri v2, TypeScript และ Rust

Welcome to the official **R.E.P.O. Mod Manager** Wiki — a Windows desktop mod & skin manager for **R.E.P.O.** built with Tauri v2, TypeScript, and Rust.

---

## สารบัญ Wiki / Wiki Navigation

| หน้า / Page | เนื้อหาหลัก / Topics Covered |
| :--- | :--- |
| **[Installation & Setup](Installation-and-Setup)** | การติดตั้งแอปบน Windows, การตรวจจับโฟลเดอร์เกมอัตโนมัติ, การติดตั้ง `BepInExPack` และตำแหน่งเก็บข้อมูล |
| **[Thunderstore & Local Mods](Thunderstore-and-Local-Mods)** | การค้นหา/โหลดม็อดจาก Thunderstore, เช็ก Dependency, นำเข้า `.zip` / `.dll` / `.hhh` / `.repobundle` / โฟลเดอร์ และแก้รายละเอียด/รูป |
| **[Profiles, Deployment & Conflicts](Profiles-Deployment-and-Conflicts)** | โปรไฟล์, ลำดับการโหลด, วิธี Deploy ทั้ง 6 แบบ, การตรวจจับ Conflict และการเปิดเกม |
| **[Backups, Tools & Logs](Backups-Tools-and-Logs)** | ระบบสำรอง/กู้คืนไฟล์ต้นฉบับ (SHA-256), เครื่องมือ Binary/Config/Archive และตัวอ่าน `BepInEx/LogOutput.log` |
| **[Troubleshooting & FAQ](Troubleshooting-and-FAQ)** | วิธีแก้ปัญหาที่พบบ่อย (หาเกมไม่เจอ, สกินไม่ขึ้น, SmartScreen, ไฟล์ `.rar`/`.7z`, Symlink) |
| **[Development & Architecture](Development-and-Architecture)** | โครงสร้างซอร์สโค้ด, Tech Stack, Prerequisites, คำสั่งพัฒนา/บิลด์/ทดสอบ |

---

## เริ่มต้นใช้งานอย่างรวดเร็ว (Quick Start)

1. **ติดตั้งโปรแกรม** (ดูรายละเอียดที่ [Installation & Setup](Installation-and-Setup)) หรือรันจากซอร์สโค้ดด้วย `npm run tauri dev`
2. **เชื่อมโฟลเดอร์เกม R.E.P.O.** — เปิดโปรแกรมแล้วระบบจะสแกนหา `REPO.exe` จาก Steam ให้อัตโนมัติ หรือกด **เลือกโฟลเดอร์เกม (Select Game Folder)** เพื่อชี้โฟลเดอร์เอง
3. **ลง `BepInExPack` และม็อดที่ต้องการ** — เปิดแท็บ **Thunderstore** เพื่อโหลด `BepInExPack` และม็อดต่าง ๆ พร้อมตรวจ Dependency อัตโนมัติ หรือกด **เพิ่ม Mod (Add Mod)** เพื่อนำเข้าไฟล์จากเครื่อง
4. **กดปรับใช้และเข้าเกม** — กด **ปรับใช้โปรไฟล์ (Deploy Profile)** จากแถบด้านบน แล้วกด **เข้าเกม R.E.P.O. (Launch R.E.P.O.)** ผ่าน Steam หรือเปิด `REPO.exe` โดยตรง

> **ลิงก์ที่เกี่ยวข้อง / Useful Links:**
> [GitHub Repository](https://github.com/PondThiti/R.E.P.O.-Mod-Manager) · [Releases](https://github.com/PondThiti/R.E.P.O.-Mod-Manager/releases) · [Thunderstore R.E.P.O.](https://thunderstore.io/c/repo/)
