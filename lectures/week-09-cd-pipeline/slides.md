---
marp: true
theme: default
paginate: true
header: "03659331-66: Continuous Deployment (CD) Pipeline"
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
# 03659331-66: Continuous Deployment (CD) Pipeline
### การส่งมอบซอฟต์แวร์สู่ Cloud อัตโนมัติด้วย Workload Identity Federation
**สัปดาห์ที่ 09**

ผู้สอน: **อ.บุญชู จิตนุพงศ์**
ภาควิชาวิทยาการคอมพิวเตอร์และสารสนเทศ คณะวิทยาศาสตร์ ศรีราชา มหาวิทยาลัยเกษตรศาสตร์

---

## Agenda วันนี้
1. Continuous Delivery vs Continuous Deployment
2. Deployment Strategies (Rolling, Blue-Green, Canary)
3. ปัญหาความปลอดภัยของ Long-lived Service Account Keys
4. ก้าวสู่ Keyless Security: Workload Identity Federation (WIF)
5. สร้าง End-to-End Pipeline: Merge โค้ด -> Deploy ขึ้น Cloud ทันที
---

## Delivery vs Deployment ต่างกันอย่างไร?
* **Continuous Delivery:**
  - โค้ดผ่านการทดสอบและถูกแพ็กเป็น Artifact พร้อมปล่อยสู่ Production ตลอดเวลา
  - **มีจุดตรวจด้วยมนุษย์ (Manual Gate / Approval):** ต้องมีคนกดปุ่ม Deploy
* **Continuous Deployment:**
  - **อัตโนมัติ 100%:** เมื่อ Developer ทำการ Merge โค้ดเข้า `main` และ CI ผ่าน ระบบจะ Deploy ขึ้น Production ทันทีโดยไม่ต้องมีคนกด!
---

## วิกฤตรหัสผ่านหลุด: ทำไมห้ามใช้ Service Account Key JSON?
* ในอดีต: โหลดไฟล์กุญแจ `key.json` จาก Cloud มาใส่ใน GitHub Secrets
* **ความเสี่ยง:**
  - กุญแจไม่มีวันหมดอายุ (Long-lived credential)
  - ถ้า Developer เผลอทำหลุด หรือสิทธิ์ใน Secret ถูกขโมย ผู้โจมตีจะยึดทั้ง Cloud Project!
* **โซลูชันสมัยใหม่:** **Workload Identity Federation (WIF / OIDC)**
  - GitHub กับ Google Cloud ทำสัญญาแลกเปลี่ยน Token ชั่วคราว (สิทธิ์อยู่แค่ 1 ชั่วโมง)
  - ไม่มีการถือครองไฟล์กุญแจอีกต่อไป (Keyless Authentication)
---

## แผนผัง End-to-End GitOps Pipeline
```text
[Developer]
    │ git push origin main
    ▼
[GitHub Actions Triggered]
    │
    ├── 1. Run Tests (Pytest) ──────────────> FAIL [ไม่ผ่าน] -> หยุด Pipeline
    │                                          │
    │                                          ▼ PASS [ผ่าน]
    ├── 2. Authenticate to GCP (via WIF / OIDC)
    │
    ├── 3. Build & Push Image to Google Artifact Registry
    │
    └── 4. Deploy to Google Cloud Run (Rolling Update)
            │
            ▼
[Live Production Web Service Updated Automatically!]
```