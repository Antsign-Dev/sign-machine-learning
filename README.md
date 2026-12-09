# มดงานการป้าย · E-Learning ฝ่ายผลิต (17 หลักสูตร + สถานีจำลอง 3D)

ระบบเรียนรู้ฝ่ายผลิตงานป้ายแบบหน้าเว็บไฟล์เดียว: บทเรียนละเอียด 17 หลักสูตร, แบบทดสอบท้ายบท, สถานีจำลอง 3D (สำรวจ + Close-up / การทำงานจริงทีละขั้น / PM Checklist), ภาพประกอบ 150+ ภาพ, ธีมสี 5 ชุด (สว่าง/มืด)
ล็อกอินด้วย **รหัสพนักงาน + PIN ชุดเดียวกับ Sign Material Lab 3D** และบันทึกทุกการเรียนลง **Google Sheet (ดาวน์โหลดเป็น Excel ได้)**

> ⚠️ ตั้ง repo นี้เป็น **Private** เท่านั้น — `src/data/auth_users.json` และ `index.html` มีข้อมูลเข้ารหัสของบัญชีพนักงาน (PIN 4 หลักเดาได้ถ้าข้อมูลหลุดสู่สาธารณะ)
> ไฟล์กุญแจ (`*กุญแจ*`), ไฟล์ PIN และรายชื่อพนักงาน **ห้าม commit** (กันไว้ใน `.gitignore` แล้ว)

## โครงสร้าง
```
index.html                     ไฟล์พร้อมใช้ (build แล้ว) — อัปโหลดขึ้นเว็บบริษัทได้เลย
src/app.html                   แม่แบบหน้าเว็บ (UI, ธีม, ล็อกอิน, แผงแอดมิน)
src/auth_block.js              ล็อกอิน PBKDF2+AES-GCM, คิว Log + ลายเซ็น HMAC, ซิงก์ความคืบหน้า
src/content/all.txt            เนื้อหา 17 หลักสูตร (รูปแบบ @หลักสูตร / ## หัวข้อ / ? ข้อสอบ)
src/3d/*.js                    สถานีจำลอง 3D (three.js 0.160): ผิววัสดุ, เครื่องจักร 12 รุ่น, แอนิเมชัน, PM
src/img/*.webp, photos.json    ภาพประกอบที่เรนเดอร์ + ภาพเครื่องจริง
src/data/auth_users.json       ตารางบัญชี (ดึงจาก Sign Material Lab 3D — ไม่มี PIN/กุญแจตัวจริง)
apps-script/ELearning_LearningLog.gs   หลังบ้าน Google Sheet (รวม SML เดิม + E-Learning)
data/LearningLog_template.xlsx แม่แบบชีต Log (ไม่มีรายชื่อพนักงาน)
docs/LOG_SCHEMA.md             เหตุการณ์และคอลัมน์ที่บันทึก
tools/                         สคริปต์ build / เรนเดอร์ภาพ / สร้างบัญชีทดสอบ
```

## Build
```bash
python tools/build.py            # → index.html (ใช้งานจริง) + dist/index_test.html (บัญชีทดสอบ TEST01/1234, ADMIN01/9999, ไม่ส่ง Log)
```
เรนเดอร์ภาพประกอบใหม่ (ต้องมี Chrome + playwright + three@0.160 ใน node_modules): `python tools/capture.py S00,FIB,...` แล้ว `python tools/genimg.py`

## ติดตั้งหลังบ้าน (ครั้งเดียว)
1. เปิด Google Sheet ของ Learning Log ที่ใช้กับ Sign Material Lab 3D → ส่วนขยาย → Apps Script → วางโค้ด `apps-script/ELearning_LearningLog.gs` แทนของเดิม → บันทึก
2. Deploy → Manage deployments → ✏️ → Version: New version → Deploy (URL เดิม)
3. Project Settings → Script properties: `SML_KEY` (ค่า key ในไฟล์กุญแจ) และ `EL_ADMINS` (รหัสแอดมินคั่นด้วย ,)
4. ดาวน์โหลดเป็น Excel: ไฟล์ → ดาวน์โหลด → Microsoft Excel (.xlsx)

## ความปลอดภัย / ข้อจำกัด
- ล็อกอินตรวจ PIN ในเบราว์เซอร์ (ไม่ส่ง PIN ไปไหน) — เนื้อหาบทเรียนในไฟล์นี้ **ไม่ได้เข้ารหัส** ใครเปิด source ได้ก็อ่านได้ ถ้าต้องล็อกเนื้อหาแบบ SML ให้เจ้าของกุญแจรันขั้นตอนเข้ารหัสบนเครื่องตัวเอง
- สถานี 3D โหลด three.js จาก jsDelivr (ต้องต่ออินเทอร์เน็ต)
- รายการ PM ที่ไม่ได้ระบุ "ตามเอกสารเครื่อง" เป็นแนวปฏิบัติทั่วไป ควรให้ผู้ดูแลเครื่องตรวจทานกับคู่มือ
