---
marp: true
theme: default
paginate: true
header: "03659331-66: Multi-Container with Docker Compose"
footer: "วท.บ. วิทยาการและเทคโนโลยีดิจิทัล | มหาวิทยาลัยเกษตรศาสตร์ ศรีราชา"
style: |
  section {
    font-family: 'Sarabun', 'Helvetica Neue', Arial, sans-serif;
    font-size: 24px;
    padding: 40px;
  }
  h1 {
    color: #1a73e8;
  }
  h2 {
    color: #202124;
    border-bottom: 2px solid #1a73e8;
    padding-bottom: 8px;
  }
  footer {
    font-size: 14px;
    color: #5f6368;
  }
  header {
    font-size: 14px;
    color: #5f6368;
  }
  code {
    background-color: #f1f3f4;
    color: #c5221f;
  }
---

<!-- _class: lead -->
# 03659331-66: Multi-Container with Docker Compose
### การประสานงานหลายคอนเทนเนอร์ Networking และ Volumes
**สัปดาห์ที่ 05**

ผู้สอน: **อ.บุญชู จิตนุพงศ์**
ภาควิชาวิทยาการคอมพิวเตอร์และสารสนเทศ คณะวิทยาศาสตร์ ศรีราชา มหาวิทยาลัยเกษตรศาสตร์

---

## Agenda วันนี้
1. ความท้าทายของระบบ Multi-Tier Applications
2. แนะนำ Docker Compose
3. โครงสร้างไฟล์ `docker-compose.yml`
4. Container Networking & DNS ภายใน
5. Data Persistence ด้วย Docker Volumes
6. การจัดการความปลอดภัยและ Environment Variables
---

## ทำไมต้องมี Docker Compose?
* ในชีวิตจริง ระบบเว็บไม่ได้มีแค่ไฟล์โค้ดชิ้นเดียว:
  - Frontend Web UI (React / Vue)
  - Backend API (FastAPI / Node.js)
  - Database (PostgreSQL / MySQL)
  - In-Memory Cache (Redis)
* ถ้ารันด้วย `docker run` ปกติต้องพิมพ์คำสั่งยาวหลายบรรทัด เชื่อมเน็ตเวิร์กเอง
* **Docker Compose:** ช่วยนิยามทั้งระบบไว้ในไฟล์เดียว และสั่งรันทุกอย่างด้วยคำสั่งเดียว:
  ```bash
  docker compose up -d
  ```
---

## โครงสร้าง `docker-compose.yml`
```yaml
version: '3.8'

services:
  database:
    image: postgres:15-alpine
    environment:
      POSTGRES_USER: devuser
      POSTGRES_PASSWORD: secretpassword
      POSTGRES_DB: appdb
    volumes:
      - pgdata:/var/lib/postgresql/data

  api:
    build: .
    ports:
      - "8080:8080"
    environment:
      DB_HOST: database # เรียกหาผ่านชื่อ service ได้ทันที!
    depends_on:
      - database

volumes:
  pgdata:
```
---

## Container Networking ใน Docker Compose
* Docker Compose จะสร้าง **Bridge Network** ให้อัตโนมัติสำหรับทั้งโปรเจกต์
* คอนเทนเนอร์แต่ละตัวจะมี **Built-in DNS Server**
  - ไม่ต้องอ้าง IP Address (เช่น `172.18.0.3`) เพราะ IP เปลี่ยนได้ตลอด
  - Service `api` สามารถเชื่อมต่อ Database ผ่าน Hostname `database:5432` ได้ทันที!
---

## Volumes: การเก็บรักษาข้อมูล (Data Persistence)
* **ปัญหาของ Container Storage:** Container ถูกออกแบบมาให้เป็น "Ephemeral" (หยุดหรือลบทิ้ง ข้อมูลข้างในจะหายไปหมด)
* **วิธีแก้:** การ Mount พื้นที่จัดเก็บข้อมูล
  1. **Named Volumes (แนะนำสำหรับ DB):** Docker เป็นผู้ดูแลไฟล์ในพื้นที่จัดการพิเศษ
     - `volumes: [ pgdata:/var/lib/postgresql/data ]`
  2. **Bind Mounts (เหมาะสำหรับ Development):** ผูกโฟลเดอร์บนเครื่องโฮสต์เข้ากับคอนเทนเนอร์
     - `volumes: [ ./src:/app/src ]` (แก้โค้ดบนเครื่องแล้วในคอนเทนเนอร์อัปเดตทันที)