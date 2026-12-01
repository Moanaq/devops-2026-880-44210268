---
marp: true
theme: default
paginate: true
header: "03659331-66: Monitoring & Observability"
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
# 03659331-66: Monitoring & Observability
### การตรวจวัดสถานะระบบ ตัวชี้วัด Time-Series และแดชบอร์ด Grafana
**สัปดาห์ที่ 12**

ผู้สอน: **อ.บุญชู จิตนุพงศ์**
ภาควิชาวิทยาการคอมพิวเตอร์และสารสนเทศ คณะวิทยาศาสตร์ ศรีราชา มหาวิทยาลัยเกษตรศาสตร์

---

## Agenda วันนี้
1. Monitoring vs Observability ต่างกันอย่างไร?
2. เสาหลัก 3 ต้นของ Observability (M.E.L.T)
3. Google SRE Four Golden Signals
4. สถาปัตยกรรม Prometheus (Time-Series Database & Scraping)
5. การเขียนคิวรีด้วยภาษา PromQL
6. การสร้าง Visualization Dashboard บน Grafana
---

## Monitoring vs Observability
* **Monitoring:**
  - บอกว่า **"เกิดอะไรขึ้น?"** (ระบบรันอยู่ไหม? พังหรือยัง?)
  - ตอบโจทย์ Unknowns ที่เราคาดเดาไว้ล่วงหน้า (Known-Unknowns)
* **Observability:**
  - บอกว่า **"ทำไมมันถึงเกิดสิ่งนั้นขึ้น?"** และพาเราไปหาสาเหตุที่แท้จริง
  - ทำความเข้าใจระบบที่ซับซ้อนจากข้อมูลขาออก (Outputs)
---

## The 4 Golden Signals (Google SRE)
ในการมอนิเตอร์ Web Service ต้องโฟกัส 4 ตัวชี้วัดหลักนี้เสมอ:
1. **Latency (ความหน่วง):** ระยะเวลาที่ใช้ตอบสนอง Request (ms)
2. **Traffic (ปริมาณการใช้งาน):** เช่น จำนวน Request ต่อวินาที (RPS)
3. **Errors (อัตราความผิดพลาด):** สัดส่วนของคำขอที่ส่งผลลัพธ์เป็น 5xx
4. **Saturation (ความอิ่มตัว):** ทรัพยากรระบบที่ถูกใช้ไป (CPU %, RAM %, Disk IO)
---

## สถาปัตยกรรม Prometheus & Grafana
```text
[Web Application]
    │ expose endpoint: /metrics
    ▼
[Prometheus Server]
    ├── Scrapes metrics ทุกๆ 5 วินาที (Pull Model)
    └── จัดเก็บลง Time-Series Database (TSDB)
          │
          ▼
[Grafana Dashboard]
    └── ยิงภาษา PromQL เพื่อวาดกราฟแบบ Real-time!
```