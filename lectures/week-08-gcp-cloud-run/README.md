# Week 08: Serverless Containers on Google Cloud Run

> **วิชา 03659331-66 การพัฒนา การผสาน และการส่งมอบซอฟต์แวร์แบบต่อเนื่อง (DevOps & CI/CD)**  
> **ภาควิชาวิทยาการคอมพิวเตอร์และสารสนเทศ คณะวิทยาศาสตร์ ศรีราชา มหาวิทยาลัยเกษตรศาสตร์**

---

## 1. Learning Objectives (วัตถุประสงค์การเรียนรู้)
เมื่อนิสิตศึกษาเนื้อหาประจำสัปดาห์นี้แล้ว จะสามารถ:
1. **เข้าใจแนวคิด Serverless Containers:** เปรียบเทียบข้อดี-ข้อจำกัดระหว่าง Virtual Machines (Compute Engine), Kubernetes (GKE) และ Serverless (Cloud Run)
2. **เข้าใจสถาปัตยกรรมภายในของ Google Cloud Run:** Revisions, Traffic Splitting, Auto-scaling (Scale to Zero) และ Concurrency
3. **เข้าใจ Container Runtime Contract:** ข้อกำหนดของ Cloud Run (การรับฟัง `$PORT`, ความเป็น Stateless, และการจัดการ Graceful Shutdown ด้วย SIGTERM)
4. **จัดการปัญหา Cold Start:** การตั้งค่า Minimum Instances (`--min-instances`) และ CPU Allocation
5. **จัดการ Secret และความปลอดภัยอย่างเป็นระบบ:** การเชื่อมต่อ Secret Manager และการกำหนดสิทธิ์ผ่าน Cloud IAM

---

## 2. Serverless Containers Paradigm (ทำไมต้อง Cloud Run?)

ในการรัน Container บน Public Cloud (GCP) เรามี 3 ตัวเลือกหลัก:

```text
  [ Compute Engine (IaaS) ] ──> ต้องดูแล OS เอง, Patch เอง, สเกลช้า (นาที), จ่ายเงิน 24/7
            ⬇
  [ Google Kubernetes Engine ] ──> ยืดหยุ่นสูงสุด, ควบคุมได้ทุกอย่าง, แต่ต้องบริหาร Cluster ซับซ้อน
            ⬇
  [ Google Cloud Run (Serverless) ]  จุดสมดุลของ DevOps ยุคใหม่!
     • ดูแลแค่ Container Image อย่างเดียว (No Infrastructure to manage)
     • สเกลอัตโนมัติจาก 0 ไปถึง 1,000 instances ได้ในเสี้ยววินาที
     • คิดเงินเป็นมิลลิวินาทีตามการใช้งานจริง (ถ้าไม่มีคนเข้าเว็บ = ค่าบริการเป็น 0 บาท)
     • มี HTTPS URL และ SSL Certificate ฟรีให้ทันที
```

---

## 3. Container Runtime Contract (ข้อกำหนดของ Cloud Run)

เพื่อให้ Container ของเราสามารถรันบน Cloud Run ได้อย่างราบรื่น แอปพลิเคชันต้องปฏิบัติตามข้อตกลงพื้นฐานดังนี้:

```text
  1. ฟังที่ Port จาก Environment Variable $PORT (โดยปกติ Cloud Run จะส่ง PORT=8080 มาให้):
     CMD ["uvicorn", "src.main:app", "--host", "0.0.0.0", "--port", "8080"]

  2. Stateless (ไม่เก็บข้อมูลถาวรไว้ในเครื่อง):
     • ไฟล์ใน Container เป็น In-memory filesystem
     • หากต้องการเก็บไฟล์ ให้บันทึกไปที่ Google Cloud Storage (GCS) หรือ Cloud SQL

  3. Graceful Termination (การรองรับ SIGTERM):
     • เมื่อระบบจะปิด Container (เช่น ลดสเกล) Cloud Run จะส่งสัญญาณ SIGTERM ล่วงหน้า 10 วินาที
     • แอปพลิเคชันต้องดักรับสัญญาณ เพื่อปิด Connection Database หรือเคลียร์งานที่ค้างให้เรียบร้อย
```

---

## 4. Revisions & Traffic Splitting (พลังของการทดสอบบน Cloud)

ทุกครั้งที่เรา Deploy Container ใหม่ Cloud Run จะสร้าง **Revision** ตัวใหม่ให้อัตโนมัติ โดยไม่ทำลาย Revision เก่า:

```text
                         [ Incoming HTTPS Traffic ]
                                     │
                                     ▼
                        +──────────────────────────+
                        |  Cloud Run Load Balancer |
                        +──────────────────────────+
                               /            \
                       90%    /              \   10% (Canary Testing)
                             ▼                ▼
                 [ Revision: v1 (เก่า) ]   [ Revision: v2 (ใหม่) ]
                 • โค้ดเดิมที่นิ่งแล้ว       • โค้ดใหม่ที่กำลังลองปล่อย
```

* **Zero-Downtime Deployment:** ระบบจะไม่สลับทราฟฟิกไปหา Revision ใหม่ จนกว่า Container ใหม่จะผ่าน Healthcheck สตาร์ตเสร็จสมบูรณ์
* **Instant Rollback:** หาก Revision ใหม่พัง สามารถคลิกสลับทราฟฟิก 100% กลับมาที่ Revision เก่าได้ใน 1 วินาที โดยไม่ต้อง Deploy ใหม่

---

## 5. คำสั่งการ Deploy ด้วย `gcloud` CLI

```bash
# 1. ยืนยันตัวตนและตั้งค่าโปรเจกต์
gcloud auth login
gcloud config set project <PROJECT_ID>

# 2. สั่ง Deploy จาก Source Code โดยตรง (Cloud Build จะ Build เป็น Image ให้อัตโนมัติ)
gcloud run deploy devops-sample-api \
  --source=./sample-app \
  --region=asia-southeast1 \
  --allow-unauthenticated \
  --port=8080 \
  --memory=512Mi \
  --cpu=1 \
  --min-instances=0 \
  --max-instances=5 \
  --set-env-vars="ENVIRONMENT=production"
```

---

## 6. Review Questions (คำถามทบทวนประจำสัปดาห์)
1. Concurrency ใน Cloud Run (เช่น default คือ 80 requests ต่อ instance) แตกต่างจากการทำงานของ AWS Lambda ที่มี Concurrency เป็น 1 อย่างไร?
2. อาการ "Cold Start" บน Cloud Run คืออะไร มีสาเหตุมาจากอะไร และเราสามารถตั้งค่าเพื่อบรรเทาปัญหานี้ได้อย่างไร?
3. ทำไมเราจึงไม่ควรเขียนไฟล์ที่ผู้ใช้อัปโหลด (เช่น ไฟล์รูปภาพโปรไฟล์) ลงในโฟลเดอร์ของ Container บน Cloud Run โดยตรง?
