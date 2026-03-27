# 🔐 VulGuard is Release

Web Vulnerability Scanner Application  
พัฒนาเพื่อใช้ตรวจสอบช่องโหว่ของเว็บไซต์แบบเบื้องต้น

---

## 🔽 Download
👉 ดาวน์โหลดโปรแกรมได้ที่:
https://github.com/KChiinaphat/VulGuard-Release/releases/tag/v1.0.0

---

## 🚀 Features
- 🔎 Port Scan (ใช้ Nmap)
- 🛡️ Full Scan (ใช้ OWASP ZAP)
- 📊 Dashboard แสดงผลช่องโหว่
- ⚠️ แสดงระดับความรุนแรง (Critical / High / Medium / Low)
- 🕒 บันทึกประวัติการสแกน (Scan History)

---

## 💻 วิธีใช้งาน
1. ดาวน์โหลดไฟล์จากหน้า Releases
2. แตกไฟล์ (.zip)
3. เปิดไฟล์ติดตั้ง (Setup.exe)
4. เปิดโปรแกรม
5. กรอก URL เว็บไซต์เป้าหมาย
6. เลือกประเภทการสแกน:
   - Port Scan
   - Full Scan
7. กด Start Scan
8. ดูผลลัพธ์ใน Dashboard
9. สามารถ export ผลเเสกนได้ทีหน้า Report 

---

## ⚠️ หมายเหตุ
- Windows อาจแจ้งเตือนว่าไม่ปลอดภัย ให้กด **Run anyway**
- Antivirus อาจแจ้งเตือน (False Positive)
- ต้องเชื่อมต่ออินเทอร์เน็ตเพื่อใช้งาน

---

## 🛠️ Tech Stack
- Frontend: React (Vite + Tailwind CSS)
- Backend: FastAPI (Python)
- Scanner: Nmap + OWASP ZAP API
- Database: MongoDB
- Desktop App: Electron

---

## 👨‍💻 Developed by
Chinnaphat (Cs-student)
Phurin  (Cs-student)
