# วิธีเอาขึ้น GitHub

1. สร้าง repo ใหม่ที่ https://github.com/new
   - ชื่อแนะนำ: `ant-elearning-production`
   - เลือก **Private**
   - **ไม่ต้อง**ติ๊ก Add README / .gitignore / license (repo ต้องว่าง)
2. แตกไฟล์ zip นี้ จะได้โฟลเดอร์ `repo` (มีประวัติ git ครบในโฟลเดอร์ซ่อน `.git`)

## วิธี A — GitHub Desktop (ง่ายสุด)
File → Add local repository → เลือกโฟลเดอร์ `repo` → Publish repository → ติ๊ก Keep this code private → Publish

## วิธี B — คำสั่ง git
```
cd repo
git remote add origin https://github.com/<บัญชี>/ant-elearning-production.git
git push -u origin main
```

## วิธี C — อัปผ่านหน้าเว็บ
ลากไฟล์ทั้งหมดในโฟลเดอร์ `repo` (ไม่รวม `.git`) ไปที่หน้า repo → Add file → Upload files
หน้าเว็บรับครั้งละไม่เกิน 100 ไฟล์ — ให้อัป `src/img` แยกเป็นอีกรอบ

## ห้ามอัปขึ้นเด็ดขาด
ไฟล์กุญแจ `ระบบล็อกอินพนักงาน_กุญแจ_ห้ามแชร์.json`, ไฟล์ PIN และรายชื่อพนักงาน — ไม่ได้อยู่ใน zip นี้ และ `.gitignore` กันไว้แล้ว
