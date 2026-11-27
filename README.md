# รายงานแบบฝึกหัด Socket API & Docker (Assignment 1 & 2)

**ข้อมูลผู้จัดทำ**
* ชื่อ-นามสกุล: ธนดล จิตหาญ
* รหัสนักศึกษา: 6814951009
* กลุ่ม/เซคชัน: sec3 cpe1

---

## 🛠️ แบบฝึกหัดที่ 1: ระบบ Chat ด้วย Docker (2 Clients & 1 Server)

### คำอธิบายการทำงาน
ระบบแชทนี้ประยุกต์ใช้ Socket API แบบ TCP ในการส่งข้อมูลระหว่าง Client 2 ตัว ผ่าน Server กลาง โดยรันอยู่ในรูปแบบของ Docker Multi-container และใช้ Docker Compose ในการจัดการ

### ขั้นตอนการเริ่มทำงาน (How to run)
1. เข้าโฟลเดอร์แบบฝึกหัดที่ 1:
   ```bash
   cd exercise-1
   ```
2. รันคอนเทนเนอร์ทั้งหมด:
   ```bash
   docker-compose up --build
   ```
3. เปิด Terminal ใหม่ 2 หน้าต่าง เพื่อเข้าใช้งาน Client:
   ```bash
   docker exec -it chat_client1 python client.py
   docker exec -it chat_client2 python client.py
   
<img width="1917" height="958" alt="Screenshot 2026-11-27 102318" src="https://github.com/user-attachments/assets/5f13fd7b-01b6-4605-95dd-72d1abf0100f" />

## 🧹 วิธีหยุดการทำงาน
ใช้คำสั่งนี้ในโฟลเดอร์ที่มี `docker-compose.yml`:
```bash
docker-compose down
```
   
