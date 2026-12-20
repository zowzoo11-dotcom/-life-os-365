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


## RISE OF THE LEGEND — Cinematic update
- Boss Arena now includes a step-by-step combat cinematic (scan, lock-on, charge, strike, impact, raid report).
- Level-up screen has an expanded neon cinematic treatment.
- Music button now toggles a generated ambient synth bed; combat and quest actions have synthesized sound effects. Audio starts only after tapping the music button (browser autoplay policy).
- Includes custom 192px and 512px app icons, maskable icon metadata, and Android home-screen icon support.
- Service worker cache bumped to v3.

To update an existing GitHub Pages installation, upload/replace the project files while keeping the same repository URL. Open the app once online and refresh; if the old version remains, close the installed app fully and reopen it. The installed app icon is supplied by the web manifest; Chrome may need the app to be reinstalled to refresh an already-cached icon.


## Version 3.0 — Legendary Evolution + Fix Pack
- Install button stays visible. When the browser supports `beforeinstallprompt`, it opens the native install prompt; otherwise it shows the correct Chrome / iOS manual install steps.
- Fixed the audio engine state variables that prevented the MUSIC button from working. Audio starts only after a user tap, respecting mobile browser autoplay rules.
- Character evolution tiers now update from saved XP level: Awakened (1), Hunter (5), Elite (10), Sovereign (20), Legend (30). No database migration.
- Service worker cache bumped to v4 so updated files can replace the previous cached build.

Update by backing up JSON first, then overwrite the files in the same GitHub Pages repository and path. Keep the same site URL to retain access to the existing IndexedDB data.
