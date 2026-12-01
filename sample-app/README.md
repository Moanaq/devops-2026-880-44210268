# DevOps Multi-Tier Sample Application (PHP + Python FastAPI)

โปรเจกต์ตัวอย่างสำหรับใช้ประกอบการเรียนวิชา **03659331-66 การพัฒนา การผสาน และการส่งมอบซอฟต์แวร์แบบต่อเนื่อง (DevOps & CI/CD)**  
ออกแบบตามสถาปัตยกรรม 2-Tier Distributed Application:
* **Frontend (หน้าบ้าน):** PHP 8.2 + Apache ให้บริการหน้าเว็บ Dashboard แบบ Responsive
* **Backend (หลังบ้าน):** Python 3.11 + FastAPI ให้บริการ RESTful API

---

## โครงสร้างโฟลเดอร์

```text
sample-app/
├── backend/                  # REST API Service (Python FastAPI)
│   ├── Dockerfile            # Container specification สำหรับ Backend
│   ├── requirements.txt      # Python dependencies
│   ├── src/                  # Source code (main.py)
│   └── tests/                # Automated Unit Tests (pytest)
├── frontend/                 # Web Interface (PHP 8.2)
│   ├── Dockerfile            # Container specification สำหรับ Frontend
│   ├── src/                  # PHP source code (index.php)
│   └── tests/                # Automated PHP Syntax Tests (test_syntax.php)
├── docker-compose.yml        # Multi-container orchestration
├── README.md
└── .github/workflows/
    ├── ci.yml                # Multi-service Continuous Integration pipeline
    └── cd.yml                # Continuous Deployment pipeline
```

---

## วิธีการทดสอบรันในเครื่อง (Local Development บน Windows)

### 1. วิธีที่สะดวกที่สุด: รันด้วย Docker Compose (แนะนำ)
เปิด Windows Terminal (PowerShell) ในโฟลเดอร์ `sample-app/`:
```powershell
# สั่ง build และ start คอนเทนเนอร์ทั้งหมด
docker compose up -d --build

# ตรวจสอบสถานะการทำงาน
docker compose ps
```

* **เปิดเข้าใช้งานผ่านเบราว์เซอร์:**
  * **Frontend Web UI (PHP):** [http://localhost:8000](http://localhost:8000) (หน้าบ้านทดสอบยิง Request ข้ามคอนเทนเนอร์)
  * **Backend REST API (FastAPI):** [http://localhost:8080](http://localhost:8080)
  * **API Interactive Swagger Docs:** [http://localhost:8080/docs](http://localhost:8080/docs)

* **ดู Log และการหยุดทำงาน:**
  ```powershell
  # ดู Log รวม
  docker compose logs -f

  # ดูเฉพาะ Frontend หรือ Backend
  docker compose logs -f frontend
  docker compose logs -f backend

  # สั่งหยุดคอนเทนเนอร์
  docker compose down
  ```

---

### 2. การรัน Unit Test แยกส่วนในเครื่อง
* **ทดสอบ Backend (Python):**
  ```powershell
  cd backend
  python -m venv .venv
  .venv\Scripts\Activate.ps1
  pip install -r requirements.txt
  pytest tests/ -v
  ```
* **ทดสอบ Frontend (PHP) ผ่าน Docker:**
  ```powershell
  docker run --rm -v ${PWD}/frontend:/app -w /app php:8.2-cli php tests/test_syntax.php
  ```

---

## CI/CD Pipeline
* **Continuous Integration (`.github/workflows/ci.yml`):**
  1. `test-backend`: รัน Flake8 Lint และ Pytest สำหรับ Python Backend
  2. `test-frontend`: รัน PHP Syntax Check และ Lint สำหรับ PHP Frontend
  3. `build-containers`: รัน Docker Build แบบ Matrix ขนานกันทั้ง 2 Image
