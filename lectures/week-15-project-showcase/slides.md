---
marp: true
theme: default
paginate: true
header: "03659331-66: DevOps Capstone Project Showcase"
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
# 03659331-66: DevOps Capstone Project Showcase
### การนำเสนอโครงงานปฏิบัติการกลุ่ม การสาธิตสด และสรุปภาพรวมรายวิชา
**สัปดาห์ที่ 15**

ผู้สอน: **อ.บุญชู จิตนุพงศ์**
ภาควิชาวิทยาการคอมพิวเตอร์และสารสนเทศ คณะวิทยาศาสตร์ ศรีราชา มหาวิทยาลัยเกษตรศาสตร์

---

## Agenda วันนี้
1. ยินดีต้อนรับสู่ Final Capstone Showcase!
2. ลำดับและกติกาการนำเสนอผลงาน (10 - 12 นาทีต่อกลุ่ม)
3. การสาธิตสด (Live Demonstration Protocol)
4. การประเมินและให้ข้อเสนอแนะระหว่างกลุ่ม (Peer Evaluation)
5. สรุปภาพรวมองค์ความรู้ตลอด 15 สัปดาห์
6. ก้าวต่อไป: เส้นทางสายอาชีพ DevOps & Cloud Platform Engineer
---

## กติกาการนำเสนอ Live Demo (12 นาที)
* **ช่วงที่ 1 (4 นาที): สถาปัตยกรรมระบบ**
  - นำเสนอ Architecture Diagram & CI/CD Pipeline Flow
  - ชี้แจง Tech Stack และการแบ่งหน้าที่ความรับผิดชอบ
* **ช่วงที่ 2 (5 นาที): LIVE DEMONSTRATION (ไฮไลต์สำคัญ!)**
  - แสดงการแก้ไขโค้ดสดๆ บน Feature Branch
  - เปิด Pull Request -> แสดงผล CI Test & Security Scan
  - Merge เข้า `main` -> โชว์ CD Pipeline ส่งโค้ดขึ้น **Google Cloud Run**
  - เปิดหน้าเว็บจริงเพื่อยืนยันว่าการเปลี่ยนแปลงทำงานได้แบบ Zero-Downtime!
* **ช่วงที่ 3 (3 นาที): ถาม-ตอบ (Q&A)**
---

## สิ่งที่อาจารย์และเพื่อนร่วมชั้นจะร่วมประเมิน
1. **Team Collaboration:** มีการแบ่งงานอย่างเป็นธรรม และสมาชิกทุกคนเข้าใจ Pipeline
2. **Quality of Code & Container:** Dockerfile สะอาด ปลอดภัย ไม่รันด้วย root
3. **Automation Maturity:** ทุกอย่างเป็นอัตโนมัติ ไม่มีการทำด้วยมือกึ่งกลาง
4. **Resilience & Security:** มีการสแกนความปลอดภัย และจัดการ Secrets ถูกต้อง
5. **Professional Communication:** อธิบายปัญหาและแนวทางการแก้ไขได้อย่างชัดเจน
---

## ขอแสดงความยินดีกับทุกคน! 
ตลอดทั้ง 15 สัปดาห์ นิสิตได้ก้าวผ่าน:
* จากการเขียนโค้ดเดี่ยวๆ -> สู่การทำงานร่วมกันเป็นทีมด้วย Git Flow
* จากการรันแอปบนเครื่อง -> สู่การแพ็ก Container มาตรฐานโลก
* จากการ Deploy ด้วยมือ -> สู่ Automated CI/CD Pipeline
* จากเซิร์ฟเวอร์ในห้องแล็บ -> สู่ Google Cloud Platform & IaC

> **DevOps ไม่ใช่แค่เรื่องของเครื่องมือ (Tools) แต่คือวัฒนธรรมแห่งการเรียนรู้ ปรับปรุง และส่งมอบคุณค่าอย่างต่อเนื่อง!**