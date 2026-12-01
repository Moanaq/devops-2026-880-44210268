# Week 09: Automated Continuous Deployment (CD) with GitHub Actions & GCP

> **วิชา 03659331-66 การพัฒนา การผสาน และการส่งมอบซอฟต์แวร์แบบต่อเนื่อง (DevOps & CI/CD)**  
> **ภาควิชาวิทยาการคอมพิวเตอร์และสารสนเทศ คณะวิทยาศาสตร์ ศรีราชา มหาวิทยาลัยเกษตรศาสตร์**

---

## 1. Learning Objectives (วัตถุประสงค์การเรียนรู้)
เมื่อนิสิตศึกษาเนื้อหาประจำสัปดาห์นี้แล้ว จะสามารถ:
1. **แยกแยะความแตกต่างระหว่าง Continuous Delivery และ Continuous Deployment ได้อย่างถูกต้อง**
2. **เข้าใจวิวัฒนาการของการยืนยันตัวตนกับ Cloud Provider:** เปรียบเทียบความเสี่ยงของ Service Account Keys กับมาตรฐาน **Workload Identity Federation (OIDC - Keyless Authentication)**
3. **ออกแบบและเขียน End-to-End CI/CD Pipeline:** เชื่อมต่อตั้งแต่การ Commit โค้ด -> Test -> Build Container -> Deploy ขึ้น Google Cloud Run อัตโนมัติ
4. **ทำความเข้าใจกลยุทธ์การปล่อยซอฟต์แวร์:** Rolling Update, Blue-Green Deployment, และ Canary Releases
5. **สร้างระบบ Automated Smoke Test & Rollback** เพื่อป้องกันไม่ให้โค้ดที่มีบั๊กส่งผลกระทบต่อผู้ใช้งานจริง

---

## 2. Continuous Delivery vs Continuous Deployment

```text
  Continuous Integration (CI):
  [ Code ] ──> [ Build ] ──> [ Automated Test ]  [ผ่าน] ผ่านการตรวจสอบคุณภาพ

  Continuous Delivery (CD แบบที่ 1):
  [ Test ] ──> [ Release to Staging ] ──>  [ Manual Approval by Lead/PO ] ──> [ Deploy to Prod ]
  • มีจุดตรวจและอนุมัติโดยมนุษย์ก่อนขึ้น Production จริง

  Continuous Deployment (CD แบบที่ 2 - DevOps ขั้นสูงสุด):
  [ Test ] ──> [ Automated Release ] ──>  [ Deploy Directly to Production ]
  • ไม่มีมนุษย์เข้ามากดปุ่ม เมื่อเทสผ่านทุกด่าน โค้ดจะขึ้น Production อัตโนมัติในไม่กี่นาที
```

---

## 3. ความปลอดภัยในการเชื่อมต่อ: ทำไมต้องเลิกใช้ Service Account Key?

ในอดีต Developer มักสร้าง **Service Account JSON Key** แล้วนำเนื้อหาไปวางใน GitHub Secrets:

```text
  [ไม่ผ่าน] วิธีเก่า (Long-Lived Key Risk):
  [ Google Cloud ] ──(สร้าง JSON Key)──> ดาวน์โหลดลงเครื่อง ──> แปะใน GitHub Secrets
  • เสี่ยงมาก! หาก Key หลุด จะไม่มีวันหมดอายุจนกว่าจะมีคนไปลบ, หมุนเวียนคีย์ (Rotation) ยาก

  [ผ่าน] วิธีใหม่ตามมาตรฐานสากล (Workload Identity Federation / Keyless OIDC):
  [ GitHub Actions ] ══════( ขอ OIDC Token ชั่วคราว )══════> [ Google Cloud STS ]
           │                                                        │
           └──────── ตรวจสอบสิทธิ์ Repo & Branch เฉพาะตัว ────────────┘
  • ไม่ต้องมีไฟล์ Key ค้างในระบบ! Token มีอายุเพียง 1 ชั่วโมงและสร้างใหม่ตามคำขอเสมอ
```

---

## 4. ตัวอย่างไฟล์ Full-Pipeline: CI/CD สู่ Google Cloud Run

```yaml
name: Deploy to Google Cloud Run

on:
  push:
    branches: [ "main" ]

env:
  PROJECT_ID: ${{ secrets.GCP_PROJECT_ID }}
  REGION: asia-southeast1
  SERVICE_NAME: devops-sample-api

jobs:
  test:
    name: 1. CI Testing
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with:
          python-version: "3.11"
          cache: "pip"
      - run: |
          pip install -r sample-app/requirements.txt pytest
          pytest sample-app/tests/

  deploy:
    name: 2. CD to Production
    needs: test  #  ต้องผ่าน Test ก่อนเท่านั้นจึงจะเริ่ม Deploy!
    runs-on: ubuntu-latest
    steps:
      - name: 1. Checkout Code
        uses: actions/checkout@v4

      - name: 2. Authenticate to Google Cloud
        uses: google-github-actions/auth@v2
        with:
          credentials_json: ${{ secrets.GCP_SA_KEY }} # หรือใช้ Workload Identity Provider

      - name: 3. Set up Cloud SDK
        uses: google-github-actions/setup-gcloud@v2

      - name: 4. Deploy to Cloud Run
        id: deploy
        uses: google-github-actions/deploy-cloudrun@v2
        with:
          service: ${{ env.SERVICE_NAME }}
          region: ${{ env.REGION }}
          source: ./sample-app
          flags: '--allow-unauthenticated --port=8080'

      - name: 5. Post-Deployment Smoke Test
        run: |
          URL="${{ steps.deploy.outputs.url }}"
          echo "Testing deployed endpoint: $URL/health"
          STATUS=$(curl -s -o /dev/null -w "%{http_code}" "$URL/health")
          if [ "$STATUS" -ne 200 ]; then
            echo "Smoke test failed with HTTP status $STATUS!"
            exit 1
          fi
          echo "Deployment verified successfully! (HTTP 200)"
```

---

## 5. Deployment Strategies (กลยุทธ์การปล่อยซอฟต์แวร์)

```text
1. Blue-Green Deployment:
   • มี 2 Environment พร้อมกัน: Blue (เก่า รันอยู่) และ Green (ใหม่ รอสลับ)
   • สลับ Load Balancer ให้ทราฟฟิก 100% วิ่งไป Green ทันทีเมื่อเทสเสร็จ
   • ข้อดี: สลับได้ทันที, ย้อนกลับได้ทันที (Zero-downtime)

2. Canary Releases:
   • ทยอยปล่อยให้ผู้ใช้กลุ่มเล็กๆ (เช่น 5% หรือ 10%) ก่อน เพื่อดู Error Rate บน Production
   • ถ้าไม่มีปัญหา จึงค่อยเพิ่มเป็น 25% -> 50% -> 100%

3. Rolling Updates:
   • ทยอยแทนที่ Container ทีละตัว (1 ใน 4 -> 2 ใน 4 -> ครบ 100%)
```

---

## 6. Review Questions (คำถามทบทวนประจำสัปดาห์)
1. เพราะเหตุใดขั้นตอน Smoke Test หลังการ Deploy จึงจำเป็น แม้ว่าโค้ดจะผ่าน Unit Test ในช่วง CI มาอย่างสมบูรณ์แล้วก็ตาม?
2. อธิบายหลักการทำงานของ Canary Release และยกตัวอย่างสถานการณ์ที่กลยุทธ์นี้ช่วยป้องกันหายนะของระบบได้อย่างชัดเจน
3. หากขั้นตอน Post-deployment Smoke Test พบข้อผิดพลาด ระบบ CI/CD ที่ดีควรมีกลไกตอบสนองอย่างไรโดยอัตโนมัติ?
