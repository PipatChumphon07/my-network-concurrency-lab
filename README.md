# แบบฝึกหัด: การประมวลผลพร้อมกันในโปรแกรมเครือข่าย (Concurrent Network Programming)

**รายวิชา:** [ใส่ชื่อรายวิชา เช่น การโปรแกรมเครือข่ายคอมพิวเตอร์]

**เสนอ:** [ใส่ชื่ออาจารย์ผู้สอน]

**จัดทำโดย:** [ชื่อ-นามสกุลของคุณ] รหัสนักศึกษา [รหัสของคุณ]

---

## 📌 สรุปแบบฝึกหัด

Repository นี้จัดทำขึ้นเพื่อส่งแบบฝึกหัดเรื่อง **Concurrency ในเครือข่ายคอมพิวเตอร์** ประกอบด้วย 2 ส่วนหลัก ได้แก่:

1. **Multithreading** — การดาวน์โหลดข้อมูลพร้อมกันด้วยการแบ่งการทำงานให้หลาย Thread
2. **Asynchronous Programming** — การใช้ `asyncio` และ `aiohttp` เพื่อดึงข้อมูลแบบไม่บล็อกการทำงาน (Non-blocking I/O)

## 📁 โครงสร้างโปรเจกต์

- [📂 Multithreading](./Multithreading) — ไฟล์ซอร์สโค้ดของแบบฝึกหัด
  - [Multithreading.py](./Multithreading/Multithreading.py) — ตัวอย่างการทำงานแบบ Multithreading
  - [Asynchronous.py](./Multithreading/Asynchronous.py) — ตัวอย่างการทำงานแบบ Asynchronous

## ⚙️ วิธีการติดตั้งและรันโปรแกรม

### 1. ติดตั้งไลบรารีที่จำเป็น

```bash
# ติดตั้งสำหรับการทดสอบ Multithreading
pip install requests

# ติดตั้งสำหรับการทดสอบ Asynchronous
pip install aiohttp
```

### 2. รันโปรแกรม

```bash
# รันตัวอย่าง Multithreading
python Multithreading/Multithreading.py

# รันตัวอย่าง Asynchronous
python Multithreading/Asynchronous.py
```
