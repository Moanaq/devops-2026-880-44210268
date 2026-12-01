# Week 15: DevOps Capstone Project Showcase & Professional Portfolio

> **วิชา 03659331-66 การพัฒนา การผสาน และการส่งมอบซอฟต์แวร์แบบต่อเนื่อง (DevOps & CI/CD)**  
> **ภาควิชาวิทยาการคอมพิวเตอร์และสารสนเทศ คณะวิทยาศาสตร์ ศรีราชา มหาวิทยาลัยเกษตรศาสตร์**

---

## 1. Learning Objectives (วัตถุประสงค์การเรียนรู้)
เมื่อนิสิตศึกษาเนื้อหาประจำสัปดาห์นี้แล้ว จะสามารถ:
1. **สังเคราะห์องค์ความรู้ทั้งหมดตลอด 15 สัปดาห์:** นำเสนอระบบซอฟต์แวร์ที่มีวงจรส่งมอบแบบ DevOps เต็มรูปแบบ
2. **ปฏิบัติตามเกณฑ์ Live Demonstration Protocol:** สาธิตการแก้ไขโค้ดสดๆ -> การรัน CI อัตโนมัติ -> การ Deploy ขึ้น Google Cloud Run แบบ Zero-Downtime
3. **สื่อสารสถาปัตยกรรมระดับวิศวกร (Architecture Walkthrough):** อธิบายผังระบบ, CI/CD Pipeline, Security Gates, และ Observability Dashboards
4. **จัดทำ Repository Portfolio ระดับมาตรฐานวิชาชีพ:** ปรับปรุง README, สถาปัตยกรรม และ Badges เพื่อใช้แนบในการสมัครงานตำแหน่ง Software Engineer / DevOps Engineer

---

## 2. กติกาและเกณฑ์การนำเสนอโครงงานกลุ่ม (Capstone Presentation)

แต่ละกลุ่มจะมีเวลาในการนำเสนอรวมทั้งสิ้น **15 นาที** (แบ่งเป็น นำเสนอ 10 นาที + ถามตอบโดยอาจารย์และเพื่อนร่วมชั้น 5 นาที):

```text
  [ 0 - 3 นาที ] ──> สรุปแนวคิดของระบบ (System Overview) และผัง Architecture Diagram
  [ 3 - 8 นาที ] ──>  Live Demonstration (สาธิตระบบสดตามขั้นตอนในหัวข้อที่ 3)
  [ 8 - 10 นาที] ──> แสดง Observability Dashboard, Security Scan Report และปัญหาที่พบ
  [ 10 - 15 นาที]──> ถามตอบเชิงลึก (Q&A and Code Review)
```

---

## 3. ขั้นตอนการสาธิตระบบสด (Live Demonstration Protocol)

การสาธิตสดต้องครอบคลุม 4 สเต็ปสำคัญดังนี้:

```text
Step 1: Code Change & Pull Request
  • สมาชิกในกลุ่มเปิด Branch ใหม่ แก้ไขโค้ด (เช่น เพิ่มฟีเจอร์หรือข้อความในหน้าเว็บ)
  • ทำการ Commit และเปิด Pull Request เข้าสู่กิ่ง main
  • แสดงหน้าจอ GitHub Actions CI ที่กำลังรัน Unit Tests และ Security Scan ให้ดูแบบ Real-time

Step 2: Automated Merge & Continuous Deployment
  • เมื่อ CI ผ่านไฟเขียวทั้งหมด ทำการ Merge PR เข้าสู่ main
  • แสดงหน้าจอ CD Pipeline ที่ทำการ Build Container Image ส่งขึ้น Registry
  • อัปเดต Revision ใหม่ขึ้นบน Google Cloud Run

Step 3: Zero-Downtime & Live Verification
  • เปิด URL ของ Production บน Cloud Run ให้ทุกคนเห็นว่าฟีเจอร์ใหม่ปรากฏขึ้นทันที
  • ยืนยันว่าระบบไม่มี Downtime ในระหว่างการอัปเดตเวอร์ชัน

Step 4: Observability in Action
  • ยิงทราฟฟิกเข้าสู่ระบบ แล้วเปิดกราฟ Prometheus / Grafana หรือ Google Cloud Logging
  • แสดงค่า Request Rate (RPS), Latency (p95), และ Log บรรทัดล่าสุดให้เห็น
```

---

## 4. การปรับแต่ง Repository ให้เป็น "Portfolio ระดับเทพ"

หลังจบการนำเสนอ นิสิตทุกคนควรแปลง Repo โครงงานให้กลายเป็นชิ้นงานเด่นบน GitHub โปรไฟล์ของตนเอง:

### Checklist สำหรับ Portfolio ที่บริษัท Tech ต้องการเห็น:
* [ ] **Status Badges ใน README:** ติดตราแสดงผลการรัน CI/CD (เช่น `![CI Status](...)`, `![Code Coverage](...)`)
* [ ] **System Architecture Diagram:** มีแผนภาพแสดงการเชื่อมต่อของบริการต่างๆ (วาดด้วย Mermaid, draw.io หรือ Excalidraw)
* [ ] **Getting Started Guide:** มีคำสั่งบอกวิธีการรัน Local Environment ด้วย `docker compose up` แบบชัดเจน
* [ ] **Clean Commit History:** การเขียน Commit Message ตามมาตรฐาน Conventional Commits แสดงถึงการทำงานแบบมืออาชีพ
* [ ] **Infrastructure as Code:** มีโฟลเดอร์ `terraform/` ที่สามารถ Deploy ระบบซ้ำได้จริง

---

## 5. สรุปภาพรวมองค์ความรู้ตลอดภาคการศึกษา (Course Retrospective)

```text
    "DevOps ไม่ใช่เพียงแค่เครื่องมือ Docker, Kubernetes หรือ GitHub Actions
     แต่คือวัฒนธรรมแห่งการเรียนรู้ ความร่วมมือ และการส่งมอบซอฟต์แวร์ที่มีคุณภาพ
     สู่มือของผู้ใช้งานได้อย่างต่อเนื่อง รวดเร็ว และปลอดภัยสูงสุด"
```

ขอแสดงความยินดีกับนิสิตทุกคนที่ผ่านการลงมือปฏิบัติการจริงตลอด 15 สัปดาห์ และขอให้นำองค์ความรู้นี้ไปต่อยอดในเส้นทางวิศวกรซอฟต์แวร์ต่อไปครับ!
