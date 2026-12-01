# โครงงานปฏิบัติการกลุ่ม (DevOps Capstone Project Guidelines)
**วิชา 03659331-66 การพัฒนา การผสาน และการส่งมอบซอฟต์แวร์แบบต่อเนื่อง**
**น้ำหนักคะแนน: 30% ของคะแนนรวมทั้งรายวิชา**

---

### 1. วัตถุประสงค์ของโครงงาน
เพื่อให้นิสิตได้ประยุกต์ใช้องค์ความรู้ทั้งหมดที่ได้เรียนรู้ตลอดภาคการศึกษา ในการออกแบบและสร้าง **ระบบการผสานและส่งมอบซอฟต์แวร์แบบต่อเนื่อง (End-to-End DevOps CI/CD Pipeline)** สำหรับแอปพลิเคชันที่ใช้งานได้จริงบนระบบคลาวด์ พร้อมทั้งมีระบบตรวจสอบความปลอดภัย (DevSecOps) และระบบสังเกตการณ์สถานะ (Monitoring & Observability)

---

### 2. รูปแบบการทำงาน
* ทำงานเป็นกลุ่ม กลุ่มละ **3 - 4 คน**
* สมาชิกทุกคนต้องมีส่วนร่วมในการ Commit โค้ด, Review Pull Request และนำเสนอผลงาน

---

### 3. ขอบเขตและข้อกำหนดของโครงงาน (Requirements)

โครงงานต้องประกอบด้วย 6 องค์ประกอบหลักดังต่อไปนี้:

#### 1) Application & Source Code Management (Git Flow)
* มี Web Application (Frontend + Backend หรือ REST API + Database) ภาษาใดก็ได้ที่กลุ่มถนัด
* มีการบริหารจัดการ Git Repository บน GitHub ตามหลัก GitFlow หรือ Trunk-based Development
* มีประวัติการทำงานร่วมกันผ่าน **Feature Branches, Pull Requests (PRs), และ Code Reviews** อย่างชัดเจน

#### 2) Containerization
* มี `Dockerfile` ที่เขียนอย่างถูกต้องตาม Best Practices (Multi-stage build, Non-root user, เล็กและปลอดภัย)
* มี `docker-compose.yml` สำหรับรันระบบทั้งหมดบนเครื่องนักพัฒนา (Local Development) พร้อมทำงานได้ทันที

#### 3) Automated Continuous Integration (CI)
* สร้าง Workflow ด้วย **GitHub Actions** ทำงานอัตโนมัติเมื่อมีการ Push หรือสร้าง PR
* รัน Code Linter / Formatter และ **Automated Unit Tests** (ต้องมี Test Cases อย่างน้อย 5-10 tests)
* Build Docker Image และ Push ไปยัง **GitHub Container Registry (GHCR)** หรือ **Google Artifact Registry**

#### 4) Continuous Deployment (CD) & Cloud Infrastructure
* Deploy แอปพลิเคชันอัตโนมัติขึ้นสู่ **Google Cloud Run** เมื่อโค้ดถูก Merge เข้าสู่ Branch `main`
* มีการจัดการ Secrets อย่างปลอดภัย (ห้าม Hardcode API Keys หรือ Credentials ลง Git เด็ดขาด)
* (โบนัสเสริม) ใช้ **Terraform** ในการ Provision ทรัพยากร Cloud

#### 5) Observability & Monitoring
* มีระบบ Health Check Endpoint (`/healthz` หรือ `/status`)
* มีการมอนิเตอร์ Metrics หรือแสดง Dashboard (เช่น ผ่าน Google Cloud Monitoring หรือ Grafana)
* มี Centralized Logging ที่สามารถสืบค้น Error Log ได้

#### 6) DevSecOps (Security Scanning)
* เพิ่มขั้นตอน Security Scan ใน Pipeline อย่างน้อย 1 รูปแบบ เช่น:
  - **Trivy:** สแกนหา Vulnerabilities ใน Docker Image
  - **Gitleaks:** ตรวจจับ Secret / Token รั่วไหลก่อน Merge

---

### 4. สิ่งที่ต้องส่งมอบ (Deliverables)
1. **GitHub Repository URL** ที่ตั้งค่าเป็น Public หรือเชิญอาจารย์ผู้สอนเป็น Collaborator
2. **Live Production URL** ลิงก์ระบบจริงที่รันอยู่บน Google Cloud Run
3. **Repository Documentation (`README.md`):**
   - คำอธิบายสถาปัตยกรรมระบบ (Architecture Diagram)
   - แผนภาพ CI/CD Pipeline Flow
   - คำแนะนำขั้นตอนการรัน Local และการตั้งค่า Secrets
   - รายชื่อสมาชิกและหน้าที่ความรับผิดชอบ
4. **Slide Presentation & Live Demonstration (สัปดาห์ที่ 15)**
   - เวลาการนำเสนอ: 10 - 12 นาทีต่อกลุ่ม (ถาม-ตอบ 3 นาที)
