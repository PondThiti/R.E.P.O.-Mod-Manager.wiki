# Backups, Tools & Logs / สำรองกู้คืน เครื่องมือเฉพาะทาง และบันทึกการทำงาน

## 1. ระบบสำรองและกู้คืนไฟล์เกม (Backups & Vanilla Restore)

แท็บ **สำรองและกู้คืน (Backups)** ใช้รักษาความปลอดภัยให้ไฟล์ต้นฉบับของเกม R.E.P.O.:

- **สำรองอัตโนมัติก่อนแก้ไฟล์ (`auto_before_mod`):** ทุกครั้งที่ม็อดจะเขียนทับไฟล์ที่มีอยู่เดิมในโฟลเดอร์เกม (เช่น `boot.config`, `.cfg`, `.dll` ที่มีอยู่แล้ว) โปรแกรมจะเก็บสำเนาต้นฉบับพร้อมค่าแฮช **SHA-256** ไว้ก่อนเสมอ
- **สำรองด้วยตนเอง (`Snapshot File`):** ระบุพาธสัมพัทธ์ภายในโฟลเดอร์เกม (เช่น `REPO_Data/boot.config`) เพื่อถ่าย Snapshot เก็บไว้ก่อนทดลองปรับแต่ง
- **ตรวจความสมบูรณ์ (`Verify Integrity`):** เทียบไฟล์จริงในโฟลเดอร์เกมกับค่า SHA-256 ที่บันทึกไว้:
  - **ตรงกับต้นฉบับ (`Matches vanilla`)**
  - **ถูกแก้ไขโดย Mod (`Modified by mod`)**
  - **ไม่พบไฟล์ในเกม (`Missing in game`)**
  - **ไม่พบไฟล์สำรอง (`Backup blob missing`)**
- **กู้คืน (`Restore` / `Restore All Vanilla`):**
  - กู้คืนรายไฟล์กลับไปเป็นไฟล์ที่สำรองไว้
  - หรือกด **กู้คืนทั้งหมดเป็นต้นฉบับ (`Restore All Vanilla`)** เพื่อถอดไฟล์ที่ Deploy จาก Mod Manager ออกทั้งหมดและคืนไฟล์ต้นฉบับทั้งหมดกลับสู่สภาพเดิม (Vanilla)

---

## 2. เครื่องมือแก้ไข Mod เฉพาะทาง (Specialized Mod Tools)

แท็บ **เครื่องมือ Mod (Tools)** รวบรวมเครื่องมือ 3 ส่วนไว้สำหรับผู้พัฒนาและผู้ปรับแต่งม็อดขั้นสูง:

1. **ตัวแก้ไข Config ด้วย Parser (Config Parser Editor)**
   - โหลดและ Parse ไฟล์ Config ในโฟลเดอร์เกม (รองรับ `Auto`, `INI / .cfg`, `Key-Value`, `JSON`)
   - ดูรายการ Section / Key / Value / Comment ที่ Parse ออกมาได้
   - เลือก **บันทึกทับไฟล์เกม (Apply to Game File)** ซึ่งจะสร้าง Backup อัตโนมัติก่อนแก้ไข หรือ **บันทึกเป็น Config Patch Mod** เพื่อเก็บเข้าโปรไฟล์
2. **ค้นหาและสร้าง Binary Patch (Binary Pattern Inspector & Patcher)**
   - ค้นหา Pattern ไบต์ (เลขฐาน 16 คั่นด้วยช่องว่าง รองรับ wildcard `??`) ในไฟล์ไบนารีของเกม แสดงตำแหน่ง Offset, แฮช SHA-256 และบริบทไบต์รอบข้าง
   - สร้างเป็น **Binary Patch Mod** (รองรับทั้งโหมด Exact Offset และ Pattern Search)
3. **Archive Extract / Repack (`.zip`)**
   - **Inspect `.zip`:** ตรวจสอบรายชื่อไฟล์ ขนาด และโครงสร้าง รวมถึงอ่าน `manifest.json` ของ Thunderstore
   - **Extract to Folder:** แตกไฟล์ `.zip` ออกไปยังโฟลเดอร์ปลายทาง (รองรับการตัด prefix โฟลเดอร์ชั้นนอก)
   - **Repack Folder to `.zip`:** แพ็กโฟลเดอร์กลับมาเป็นไฟล์ `.zip`
   - **Inject/Replace Entry & Repack `.zip`:** แทรกหรือแทนที่ไฟล์ภายใน `.zip` แล้วบันทึกเป็น `.zip` ใหม่โดยไม่ต้องแตกไฟล์ทั้งชุดเอง

---

## 3. บันทึกการทำงานและ BepInEx Log (Operation Logs & `LogOutput.log`)

แท็บ **บันทึกการทำงาน (Logs)** แบ่งออกเป็น 2 โหมด:

### A. บันทึกการทำงานแอป (`App Logs`)
- เก็บ Audit Trail ของทุกคำสั่ง (ติดตั้งม็อด, เปิด-ปิด, Deploy, สำรอง/กู้คืน, เปิดเกม, แก้ไขไฟล์)
- ค้นหาและกรองตามระดับ (`INFO`, `WARN`, `ERROR`)
- กด **ส่งออก JSON (`Export JSON`)** หรือ **ล้างประวัติ (`Clear Logs`)**

### B. `BepInEx LogOutput.log`
- อ่านไฟล์ `<โฟลเดอร์เกม>/BepInEx/LogOutput.log` จากในโปรแกรมได้โดยตรง (ต้องตั้งค่าโฟลเดอร์เกมและเคยเปิดเกมอย่างน้อย 1 ครั้ง)
- สรุปจำนวนบรรทัดทั้งหมด, จำนวน `Error`/`Fatal` และจำนวน `Warning`
- **คัดแยกบรรทัดโหลดสกิน/ปลั๊กอิน (`Detected Skin / Plugin Load Lines`):** ดึงบรรทัดที่เกี่ยวข้องกับ `MoreHead`, `.hhh`, `.repobundle`, `REPOLib`, `MenuLib` และ `Loaded ` มาแสดงด้านบนเพื่อไล่เช็กได้ทันทีว่าสกินหรือม็อดโหลดเข้าเกมหรือไม่
- แสดง **400 บรรทัดล่าสุด** ของ `LogOutput.log` พร้อมปุ่ม **โหลด Log เกมใหม่ (`Reload Game Log`)**
