# LIFE OS 365 PWA

## Deploy บน GitHub Pages
1. สร้าง repository ใหม่ชื่อ `life-os-365`
2. อัปโหลดไฟล์และโฟลเดอร์ทั้งหมดในชุดนี้ โดยให้ `index.html` อยู่ระดับ root
3. ไป Settings → Pages → Build and deployment
4. เลือก Deploy from a branch, branch `main`, folder `/ (root)` แล้ว Save
5. เปิด `https://ชื่อผู้ใช้.github.io/life-os-365/`

## ติดตั้ง Android
เปิด URL ด้วย Chrome (ไม่ใช่ Incognito) → เมนู ⋮ → Install app หรือ Add to Home screen

## ข้อมูลและความปลอดภัย
- IndexedDB อยู่ใน Browser/Origin ของอุปกรณ์ ไม่ได้อยู่ใน GitHub
- อย่าล้างข้อมูลเว็บไซต์หรือ Chrome ก่อน Backup
- URL/โดเมน/ชื่อ repository ที่เปลี่ยนไปอาจกลายเป็น Origin หรือ path ใหม่
- ใช้เมนู Backup ดาวน์โหลด JSON เป็นประจำ
- Persistent Storage ช่วยลดโอกาสถูกลบอัตโนมัติ แต่ไม่ป้องกันการล้างข้อมูลโดยผู้ใช้หรือเครื่องเสีย
- Service Worker cache ช่วยเปิด Offline แต่ไม่ใช่การสำรอง IndexedDB

## อัปเดต
หลังแก้โค้ดให้ push ขึ้น GitHub หากต้องการบังคับเปลี่ยน cache ให้เปลี่ยนค่า `CACHE` ใน `sw.js` เช่น `life-os-365-v2` อย่าเปลี่ยนชื่อฐานข้อมูลหรือเวอร์ชันโดยไม่ทำ migration
