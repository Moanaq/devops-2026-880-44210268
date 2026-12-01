---
marp: true
theme: default
paginate: true
header: "03659331-66: Centralized Logging & Alerting"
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
# 03659331-66: Centralized Logging & Alerting
### การจัดเก็บ Log รวมศูนย์ Structured Logging และระบบแจ้งเตือน
**สัปดาห์ที่ 13**

ผู้สอน: **อ.บุญชู จิตนุพงศ์**
ภาควิชาวิทยาการคอมพิวเตอร์และสารสนเทศ คณะวิทยาศาสตร์ ศรีราชา มหาวิทยาลัยเกษตรศาสตร์

---

## Agenda วันนี้
1. ปัญหาของการดู Log แบบดั้งเดิมในยุค Cloud
2. กฎ 12-Factor App: Treat logs as event streams
3. การเขียน Structured Logging ในรูปแบบ JSON
4. การใช้งาน Google Cloud Logs Explorer
5. การตั้งค่า Alerting Policy แจ้งเตือนเมื่อเกิดวิกฤต
6. การป้องกันปัญหา Alert Fatigue
---

## ปัญหาของการเปิดดู Log ในยุค Container
* ยุคเก่า: SSH เข้าไปที่เซิร์ฟเวอร์ แล้วพิมพ์ `tail -f /var/log/nginx/access.log`
* **ทำไมยุคนี้ทำแบบเดิมไม่ได้?**
  - ใน Cloud Run หรือ Kubernetes เราอาจมีคอนเทนเนอร์ 20 ตัวที่สเกลขึ้นและดับไปตลอดเวลา
  - ถ้าคอนเทนเนอร์ดับ ข้อมูลในไฟล์ Log จะหายไปทันที!
* **แนวทางที่ถูกต้อง:** พิมพ์ Log ออก **Standard Output (`stdout` / `stderr`)** แล้วให้ Cloud Agent รวบรวมส่งไปที่ศูนย์กลางอัตโนมัติ
---

## Structured Logging (JSON Logs)
ทำไมต้องบันทึกเป็น JSON?
```json
{
  "severity": "ERROR",
  "timestamp": "2026-11-10T10:00:00Z",
  "message": "User checkout failed: payment gateway timeout",
  "userId": "usr_99823",
  "traceId": "c4b12398fa90",
  "latencyMs": 4500
}
```
* **ประโยชน์:** เครื่องมือค้นหา (เช่น Google Cloud Logging) สามารถกรอง `severity="ERROR"` และ `latencyMs > 3000` ได้ในเสี้ยววินาที แทนที่จะต้องมานั่งอ่าน Plain Text ทีละบรรทัด
---

## Alert Fatigue: ภัยเงียบของวิศวกร DevOps
* **Alert Fatigue:** อาการที่ระบบส่งเสียงแจ้งเตือนมากเกินไป จนวิศวกรเกิดความเคยชินและเพิกเฉย
* **หลักการตั้ง Alert ที่มีประสิทธิภาพ:**
  - แจ้งเตือนเฉพาะสิ่งที่ **"ต้องมีมนุษย์เข้าไปจัดการเดี๋ยวนี้"** (Actionable Alerts)
  - เตือนจากมุมมองของ User Experience (เช่น อัตรา 500 พุ่งสูงเกิน 2%) ดีกว่าเตือนจาก CPU 80% ชั่วคราว