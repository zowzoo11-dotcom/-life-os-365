# LIFE OS 365 — RISE OF THE LEGEND

Cyberpunk RPG life planner. Includes Daily/Weekly Quests, EXP & Levels, Coins, Character Attributes, 12 campaign bosses, Achievements, Real-life Rewards, Fitness, Finance, Trading Journal, IndexedDB, JSON backup/restore and offline PWA support.

## Deploy บน GitHub Pages
1. ดาวน์โหลด ZIP และแตกไฟล์
2. สร้าง repository ใหม่ชื่อ `life-os-365`
3. เปิดโฟลเดอร์ `life-os-365-pwa` แล้วอัปโหลด **ไฟล์และโฟลเดอร์ข้างในทั้งหมด** ไปไว้ที่ root ของ repository (ให้ `index.html` อยู่ระดับ root)
4. ไป Settings → Pages → Build and deployment
5. เลือก Deploy from a branch, branch `main`, folder `/ (root)` แล้ว Save
6. เปิด `https://ชื่อผู้ใช้.github.io/life-os-365/`

## ติดตั้ง Android
เปิด URL ด้วย Chrome (ไม่ใช่ Incognito) → เมนู ⋮ → Install app หรือ Add to Home screen

## ข้อมูลและความปลอดภัย
- ใช้ IndexedDB ฐานข้อมูลเดิมชื่อ `life-os-365-local` และ object store `records` เพื่อให้ข้อมูลจาก starter รุ่นก่อนยังอ่านต่อได้
- ข้อมูลอยู่ใน Browser/Origin ของอุปกรณ์ ไม่ได้อยู่ใน GitHub และไม่ sync ข้ามอุปกรณ์
- อย่าล้างข้อมูลเว็บไซต์หรือ Chrome ก่อน Backup
- URL/โดเมน/ชื่อ repository ที่เปลี่ยนไปอาจกลายเป็น Origin หรือ path ใหม่
- ใช้หน้า DATA → DOWNLOAD BACKUP JSON เป็นประจำ และ RESTORE BACKUP เมื่อต้องการกู้คืน
- Persistent Storage ช่วยลดโอกาสถูกลบอัตโนมัติ แต่ไม่ป้องกันการล้างข้อมูลโดยผู้ใช้หรือเครื่องเสีย
- Service Worker cache ช่วยเปิด Offline แต่ไม่ใช่การสำรอง IndexedDB

## อัปเดต
หลังแก้โค้ดให้ push ขึ้น GitHub หากเปลี่ยนไฟล์หลักให้เพิ่มเวอร์ชัน `CACHE` ใน `sw.js` ด้วย หลีกเลี่ยงการเปลี่ยนชื่อฐานข้อมูลหรือเวอร์ชัน IndexedDB โดยไม่ทำ migration
