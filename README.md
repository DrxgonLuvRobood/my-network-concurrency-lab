
# แบบฝึกหัด: การประมวลผลพร้อมกันในโปรแกรมเครือข่าย

รายวิชา : Network Programming

เสนอ : อาจารย์ ศิวกุล คุณสุข

จัดทำโดย : นาย พงศกร เพชรชูช่วย รหัสนักศึกษา : 6714951019

## แบบฝึกหัดที่ 1: Multithreading
ใช้ `threading` แยก Thread ให้แต่ละ URL ทำให้เริ่มดาวน์โหลดได้โดยไม่ต้องรอกัน

![Multithreading](./Multithreading/images/result_mt.png)

## แบบฝึกหัดที่ 2: Asyncio
ใช้ `asyncio` และ `aiohttp` จัดการหลายคำขอบน Event Loop เดียว

![Asyncio](./Asynchronous/images/result_async.png)

หมายเหตุ: รหัส 403 คือเว็บปลายทางปฏิเสธคำขอ และ 429 คือส่งคำขอถี่เกินที่เว็บกำหนด

## ตัวอย่างที่ 3: Flask บน Docker
รัน Flask server ใน Docker และจำลองผู้ใช้ 10 คน กดปุ่มคนละ 5 ครั้ง

![Docker](./project/images/result_docker.png)

![Web](./project/images/httplocalhost5000.png)