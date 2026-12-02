# HARU MEMO & GALLERY — แยกไฟล์แล้ว

## วิธีใช้งาน
1. แตกไฟล์ ZIP ทั้งหมดไว้ในโฟลเดอร์เดียวกัน
2. เปิด `index.html` ผ่านเว็บเซิร์ฟเวอร์ (แนะนำ Firebase Hosting / Live Server)
3. อย่าย้าย `css/` หรือ `js/` ออกจากตำแหน่งเดิม เพราะ `index.html` อ้างอิงไฟล์เหล่านี้

## โครงสร้าง
- `index.html` — โครงสร้างหน้าเว็บและส่วนประกอบ HTML
- `css/style.css` — CSS ที่เดิมฝังอยู่ใน HTML
- `js/00-tailwind-config.js` — การตั้งค่า Tailwind CSS
- `js/01-core-config.js` — ค่าคงที่และตัวแปรหลักของแอป
- `js/02...17...js` — แยกตามหัวข้อเดิมในโค้ด เช่น Firebase, เข้าสู่ระบบ, โปรเจกต์กลุ่ม, โน้ต, แกลเลอรี, ปฏิทิน และตารางงาน

## หมายเหตุ
- คงลำดับการโหลด JavaScript ตามลำดับเดิมใน `index.html` เพื่อรักษาการทำงานและการอ้างอิงฟังก์ชันระหว่างส่วนต่าง ๆ
- ไม่ได้เปลี่ยนตรรกะการทำงานหรือโครงสร้างข้อมูลของแอปในขั้นตอนแยกไฟล์นี้
- Firebase SDK, Tailwind CDN, Google Fonts และ Lucide ยังคงโหลดจาก CDN ตามต้นฉบับ


ระบบสิทธิ์สมาชิกโปรเจกต์ (เพิ่มล่าสุด)
- เจ้าของโปรเจกต์: เชิญสมาชิก, แต่งตั้ง/ถอดถอนรองเจ้าของ, เตะสมาชิกและรองเจ้าของได้ และไม่สามารถถูกเตะออกได้
- รองเจ้าของ: เชิญสมาชิกและเตะสมาชิกทั่วไปได้ แต่จัดการเจ้าของหรือรองเจ้าของคนอื่นไม่ได้
- สมาชิกทั่วไป: ออกจากโปรเจกต์เองได้ ไม่มีสิทธิ์เชิญหรือเตะสมาชิก
- รายชื่อสมาชิกแสดงป้ายบทบาท และผู้ที่ถูกนำออกจะถูกสลับกลับพื้นที่ส่วนตัวเมื่อข้อมูล Cloud อัปเดต
- บทบาทรองเจ้าของเก็บในฟิลด์ coOwnerEmails ของเอกสาร shared_projects

ข้อควรทราบด้านความปลอดภัย
ระบบล็อกอินของโปรเจกต์เวอร์ชันนี้เป็นระบบอีเมล/รหัสผ่านที่ตรวจสอบผ่านโค้ดฝั่งเว็บ ไม่ใช่ Firebase Authentication ดังนั้นการตรวจสิทธิ์ใน JavaScript และ Transaction ช่วยป้องกันการกดใช้งานผิดสิทธิ์ในหน้าเว็บ แต่ยังไม่ใช่การป้องกันการแก้ข้อมูลโดยตรงจากผู้ใช้ที่เข้าถึง Firestore ได้ หากจะเปิดใช้กับผู้ใช้จริง ต้องย้ายการยืนยันตัวตนไป Firebase Authentication และตั้ง Firestore Security Rules หรือ Cloud Functions ให้ตรวจสิทธิ์บทบาทฝั่งเซิร์ฟเวอร์ก่อนใช้งานจริง

ระบบแจ้งเตือนทุกครั้งที่กดเข้าสู่ระบบไปยัง Discord (ปรับแก้)
- ส่งแจ้งเตือน 1 ครั้งต่อการกดเข้าสู่ระบบหนึ่งครั้ง ทั้งกรณีรหัสผ่านถูกต้องและไม่ถูกต้อง
- รวมการเข้าสู่ระบบจากหน้าหลัก, Quick Login และหน้าสลับบัญชี
- ข้อความ Discord แสดงอีเมลที่กรอก, ผลการเข้าสู่ระบบ, วิธีเข้าสู่ระบบ และจำนวนครั้งสะสม
- เก็บประวัติใน Firestore: login_attempts และสรุปจำนวนใน login_statistics/summary
- ไม่ส่งหรือบันทึกรหัสผ่าน / password hash ไป Discord
- อีเมลในกรณีล็อกอินไม่สำเร็จเป็นเพียงอีเมลที่ผู้ใช้กรอก ยังไม่ถือว่ายืนยันว่าเป็นเจ้าของอีเมลนั้น

ติดตั้ง / อัปเดต Backend (จำเป็นมาก — แค่แทนที่ ZIP หรือหน้าเว็บอย่างเดียวไม่พอ)
1. เปิด Terminal ในโฟลเดอร์ haru_memo_split
2. เลือก Firebase โปรเจกต์เดียวกับเว็บ: firebase use notebook-65c7c
3. ตั้งค่า Webhook ใหม่: firebase functions:secrets:set DISCORD_WEBHOOK_URL
   วาง URL Webhook ใหม่เมื่อ CLI ถาม (ไม่ใช้ URL ที่เคยโพสต์ในแชต)
4. ติดตั้ง dependencies: cd functions && npm install && cd ..
5. Deploy Function ตัวใหม่: firebase deploy --only functions:logLoginAttempt
6. ตรวจ Firebase Console > Functions ว่ามี logLoginAttempt ใน region asia-southeast1
7. เปิดเว็บใหม่แบบ hard refresh แล้วกดเข้าสู่ระบบทดสอบ

Endpoint ที่หน้าเว็บเรียก:
https://asia-southeast1-notebook-65c7c.cloudfunctions.net/logLoginAttempt

การตรวจสอบเมื่อ Discord ไม่แจ้งเตือน
- เปิด Developer Tools (F12) > Console และ Network แล้วกดเข้าสู่ระบบหนึ่งครั้ง
- คำขอ logLoginAttempt ต้องตอบ HTTP 200; 502 หมายถึง Discord ปฏิเสธ Webhook, 500 หมายถึง Function/Secret/Firestore มีปัญหา, Failed to fetch มักเป็น Function ยังไม่ Deploy หรือ CORS/URL/เครือข่าย
- ดู Firebase Console > Functions > Logs เพื่ออ่านข้อความผิดพลาดฝั่งเซิร์ฟเวอร์
- ตรวจว่า Secret DISCORD_WEBHOOK_URL ถูกตั้งในโปรเจกต์ notebook-65c7c และ Webhook ยังใช้งานได้

หมายเหตุ: การแจ้งเตือนทุกครั้งที่กดทำให้มีการบันทึกความพยายามล็อกอินที่ล้มเหลวด้วย เพื่อให้เห็นจำนวนครั้งที่มีคนลองเข้าระบบจริง

HARU ADMIN CENTER (เพิ่มล่าสุด)
- หน้าใหม่: admin-center.html เปิดแยกจากหน้า HARU MEMO & GALLERY
- ปุ่มเปิดหน้าจะปรากฏเฉพาะเมื่อบัญชีที่ล็อกอินในแอปตรงกับบัญชีผู้ดูแล Cloud เดิม
- หน้า Admin Center ใช้ trusted-device session ของบัญชีผู้ดูแลจาก HARU MEMO จึงไม่ต้องกรอกรหัสผ่านซ้ำ โดยตรวจ passwordHash และ deviceId กับ registered_accounts ผ่าน Cloud Function
- Cloud Function ออก Firebase custom token พร้อม claim adminCenter และ API ตรวจ ID token/claim ทุกครั้งก่อนส่งข้อมูล
- Dashboard แสดงจำนวนครั้งทั้งหมด/สำเร็จ/ไม่สำเร็จ, สถิติรายบัญชี, ประวัติเข้าใช้งานย้อนหลัง และรีเฟรชทุก 5 วินาที
- ประวัติที่แสดงต่อการโหลดจำกัด 500 เหตุการณ์ล่าสุด และสถิติรายบัญชีจำกัด 500 บัญชีล่าสุด
- เก็บสถิติรายบัญชีเพิ่มใน login_account_statistics โดยไม่บันทึกรหัสผ่านหรือ password hash

อัปเดต Cloud Functions สำหรับ HARU ADMIN CENTER
1. ตรวจว่า functions/index.js ใช้ defineSecret('DISCORD_WEBHOOK_URL') และตั้ง Secret ด้วย URL Webhook ใหม่ผ่าน Firebase CLI
2. รัน: cd functions && npm install && cd ..
3. เลือกโปรเจกต์: firebase use notebook-65c7c
4. Deploy Function ทั้งหมดที่เกี่ยวข้อง: firebase deploy --only functions:logLoginAttempt,functions:adminCenterLogin,functions:adminCenterSession,functions:adminCenterData
5. Deploy Hosting/อัปโหลดไฟล์เว็บชุดใหม่ โดยต้องมี admin-center.html และไฟล์ js/02-cloud-permissions.js เวอร์ชันใหม่
6. เปิด HARU MEMO ด้วยบัญชีผู้ดูแล Cloud เดิม แล้วกดปุ่ม “หน้า Admin” ในแถบเครื่องมือหรือเมนูทางลัด หน้า Admin Center จะเชื่อมต่อให้อัตโนมัติ

ข้อจำกัดของข้อมูล:
- ประวัติย้อนหลังเก่าก่อนเพิ่ม login_account_statistics ยังมีใน login_attempts แต่สถิติแยกรายบัญชีจะเริ่มนับตั้งแต่ Function เวอร์ชันนี้ทำงาน
- สถานะที่แสดงเป็นประวัติการเข้าสู่ระบบ ไม่ใช่ presence/online session แบบติดตามการเปิดหน้าเว็บค้างอยู่
- การล็อกอินหลักของ HARU MEMO ยังเป็นระบบบัญชีเดิมที่เก็บ passwordHash ใน Firestore; Admin Center เพิ่มการตรวจรหัสผ่านฝั่ง Cloud และออก Firebase custom token เฉพาะสิทธิ์ Admin Center โดยไม่เปลี่ยนระบบล็อกอินหลัก


อัปเดต: ปุ่มตั้งค่า Cloud สำหรับ Admin จะเปิด admin-center.html ในแท็บใหม่แทนหน้าต่างตั้งค่าเดิม หน้า Admin จะใช้บัญชีและ trusted-device session จาก HARU MEMO เพื่อเชื่อมต่อโดยไม่ต้องกรอกรหัสผ่านซ้ำ และตรวจสอบ hash/อุปกรณ์กับ Cloud Function ก่อนออก Firebase custom token หากไม่พบอุปกรณ์ที่ยืนยันแล้ว ต้องเข้าสู่ระบบ HARU MEMO ใหม่ก่อน
