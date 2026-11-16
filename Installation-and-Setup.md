# Installation & Setup / การติดตั้งและตั้งค่าเริ่มต้น

## 1. ความต้องการของระบบ (System Requirements)

- **ระบบปฏิบัติการ:** Windows 10 หรือ Windows 11 (x64)
- **WebView2 Runtime:** Microsoft Edge WebView2 (ตัวติดตั้งจะดาวน์โหลดและติดตั้งให้อัตโนมัติผ่านโหมด `downloadBootstrapper` หากในเครื่องยังไม่มี)
- **ตัวเกม:** **R.E.P.O.** บน PC (รองรับการตรวจจับ Steam App ID `3241660` อัตโนมัติ หรือเลือกโฟลเดอร์ที่มี `REPO.exe` เอง)

---

## 2. วิธีติดตั้งโปรแกรม (Installing the App)

ดาวน์โหลดตัวติดตั้งได้จากหน้า [Releases](https://github.com/PondThiti/R.E.P.O.-Mod-Manager/releases) (หรือคอมไพล์เองตามหน้า [Development & Architecture](Development-and-Architecture)):

| ไฟล์ติดตั้ง / Installer | ประเภท / Type | คำแนะนำ / Notes |
| :--- | :--- | :--- |
| `*-setup.exe` | **NSIS Installer** (`currentUser`) | **แนะนำสำหรับผู้ใช้ทั่วไป** — ติดตั้งเฉพาะผู้ใช้ปัจจุบัน ไม่ต้องขอสิทธิ์ Administrator หากไม่จำเป็น |
| `*_en-US.msi` | **Windows Installer (`.msi`)** | เหมาะสำหรับผู้ที่ต้องการติดตั้งแบบแพ็กเกจ MSI มาตรฐาน |

> **หมายเหตุเรื่อง Windows SmartScreen:** เนื่องจากตัวติดตั้งยังไม่ได้แนบ Code Signing Certificate หาก Windows แสดงหน้าต่างเตือน SmartScreen ให้กด **More info** แล้วเลือก **Run anyway** (ซอร์สโค้ดทั้งหมดเปิดเผยอยู่ใน Repository นี้)

---

## 3. การตั้งค่าโฟลเดอร์เกม R.E.P.O. (Game Folder Detection)

เมื่อเปิดโปรแกรมครั้งแรก ระบบจะค้นหาโฟลเดอร์เกม R.E.P.O. ให้อัตโนมัติด้วยขั้นตอนต่อไปนี้:
1. อ่าน Registry ของ Steam (`HKCU\Software\Valve\Steam`, `HKLM\SOFTWARE\WOW6432Node\Valve\Steam`, `HKLM\SOFTWARE\Valve\Steam`) และอ่านไฟล์ `libraryfolders.vdf`
2. สแกนตำแหน่งมาตรฐานและไดรฟ์ทั้งหมด (`C:` ถึง `Z:`) เพื่อหา `steamapps\common\REPO` หรือ App ID `3241660`
3. ตรวจสอบว่ามี **`REPO.exe`** และ **`REPO_Data\boot.config`** อยู่จริง

หากระบบหาไม่พบ (เช่น ย้ายโฟลเดอร์เกมไปไว้ที่อื่น):
- กดปุ่ม **เลือกโฟลเดอร์เกม (Select Game Folder)** หรือ **ค้นหาอัตโนมัติ (Auto Detect)** ที่แถบด้านบน
- สามารถพิมพ์พาธโฟลเดอร์เกมหรือเลือกไฟล์ `REPO.exe` โดยตรงได้เช่นกัน (ระบบรองรับทั้งสองแบบ)

---

## 4. การติดตั้ง BepInEx สำหรับ R.E.P.O.

ม็อดและสกินส่วนใหญ่ของ R.E.P.O. ต้องใช้ **BepInEx** เป็นตัวโหลดปลั๊กอิน:
1. ดูแถบสถานะมุมซ้ายล่างของโปรแกรม — ถ้าขึ้น **`ยังไม่พบ BepInEx` (`BepInEx not found`)** แปลว่ายังไม่ได้ลง BepInEx ในโฟลเดอร์เกม
2. ไปที่แท็บ **Thunderstore** → ค้นหา **`BepInExPack`** (ผู้สร้าง `BepInEx`)
3. กด **เช็ค & ดาวน์โหลด (Check & Download)** และติ๊ก **ปรับใช้โปรไฟล์ทันที (Deploy immediately)**
4. หลังปรับใช้เรียบร้อย สถานะด้านล่างซ้ายจะเปลี่ยนเป็น **`BepInEx พร้อมใช้งาน` (`BepInEx ready`)**

> ระบบจะตรวจความพร้อมของ `BepInEx` จากการมีอยู่ของโฟลเดอร์ `BepInEx/core` หรือชุด `BepInEx/` + `winhttp.dll` ในโฟลเดอร์เกม

---

## 5. การสลับภาษา (Language Switching)

ที่มุมขวาบนของแถบ Header มีปุ่ม **`TH` / `EN`** สำหรับสลับภาษาไทยและภาษาอังกฤษได้ทันทีตลอดเวลา โดยค่าที่เลือกจะถูกบันทึกไว้ในสถานะของโปรแกรม

---

## 6. ตำแหน่งเก็บข้อมูลของโปรแกรม (Data Directory)

โปรแกรมเก็บไฟล์ข้อมูลแยกจากโฟลเดอร์เกมใน Data Directory ของระบบ (`app_data_dir()/repo-mod-manager/`) ดังนี้:
- `state.json` — ข้อมูลโปรไฟล์ รายการม็อด ประวัติการ Deploy และรายการ Backup
- `deploy_sig.txt` — ลายเซ็นสถานะการ Deploy ล่าสุด เพื่อใช้ตรวจจับการเปลี่ยนแปลง (`pendingSync`)
- `staging/` — ไฟล์ม็อดที่นำเข้าและแตกเก็บไว้ก่อนนำไป Deploy ลงเกม
- `backups/` — ไฟล์ต้นฉบับของเกม (Vanilla) ที่สำรองไว้ก่อนถูกแก้ไข
- `logs/` — ประวัติการทำงานของแอป (`Operation Logs`)
- แคชรายการแพ็กเกจจาก Thunderstore (อายุแคช 6 ชั่วโมง)
