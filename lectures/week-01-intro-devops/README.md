# Week 01: Introduction to DevOps Culture & Developer Environment Setup

> **วิชา 03659331-66 การพัฒนา การผสาน และการส่งมอบซอฟต์แวร์แบบต่อเนื่อง (DevOps & CI/CD)**  
> **ภาควิชาวิทยาการคอมพิวเตอร์และสารสนเทศ คณะวิทยาศาสตร์ ศรีราชา มหาวิทยาลัยเกษตรศาสตร์**

---

## 1. Learning Objectives (วัตถุประสงค์การเรียนรู้)
เมื่อนิสิตศึกษาเนื้อหาประจำสัปดาห์นี้แล้ว จะสามารถ:
1. **อธิบายวิวัฒนาการ** ของกระบวนการส่งมอบซอฟต์แวร์ตั้งแต่ Waterfall, Agile จนถึง DevOps ได้อย่างถูกต้อง
2. **วิเคราะห์ปัญหา "Wall of Confusion"** ที่เกิดขึ้นระหว่างทีม Development และ Operations พร้อมระบุผลกระทบต่อธุรกิจ
3. **อธิบายเสาหลักสำคัญของ DevOps** ได้แก่ *The Three Ways*, *CAMS Model* และ *DORA Metrics*
4. **ทำความเข้าใจวงจร DevOps Toolchain (Infinite Loop)** ตั้งแต่การวางแผนไปจนถึงการมอนิเตอร์บน Production
5. **จัดเตรียมสภาพแวดล้อมการพัฒนา (Developer Environment)** บนเครื่องของตนเองได้อย่างถูกต้องและพร้อมสำหรับการทำงานตลอดภาคการศึกษา

---

## 2. The Evolution of Software Delivery (วิวัฒนาการของการส่งมอบซอฟต์แวร์)

ในอดีต กระบวนการสร้างและส่งมอบซอฟต์แวร์ดำเนินไปด้วยความเชื่องช้าและมีช่องว่างขนาดใหญ่ระหว่างผู้สร้างและผู้ดูแลระบบ:

```text
+-----------------------------------------------------------------------------------+
| 1. Waterfall Era (อดีต): วงจรยาวนาน 6 เดือน - 1 ปี                                  |
|   [ Requirements ] -> [ Architecture ] -> [ Coding ] -> [ Testing ] -> [ Deploy ] |
|   * ปัญหา: ปรับเปลี่ยนความต้องการของธุรกิจยาก, พบข้อผิดพลาดช้าตอนส่งงาน             |
+-----------------------------------------------------------------------------------+
                                          ⬇
+-----------------------------------------------------------------------------------+
| 2. Agile Era (ยุคเปลี่ยนผ่าน): รอบสั้น 1 - 2 สัปดาห์ (Sprint)                        |
|   [ Plan & Code ]  [ Test Feature ] ->  [ รอส่งมอบขึ้น Production ]            |
|   * ปัญหา: พัฒนาฟีเจอร์ได้เร็ว แต่ "คอขวดตอนนำขึ้น Server จริงยังเหมือนเดิม"        |
+-----------------------------------------------------------------------------------+
                                          ⬇
+-----------------------------------------------------------------------------------+
| 3. DevOps Era (ปัจจุบัน): การส่งมอบแบบต่อเนื่องและอัตโนมัติ (Continuous Delivery)     |
|    [ Plan -> Code -> Build -> Test -> Release -> Deploy -> Operate -> Monitor ]  |
|   * หัวใจ: ทลายกำแพงระหว่าง Dev และ Ops ด้วยวัฒนธรรม, ระบบอัตโนมัติ และเครื่องมือวัดผล |
+-----------------------------------------------------------------------------------+
```

---

## 3. ปัญหาคลาสสิก: The Wall of Confusion (กำแพงแห่งความสับสน)

สาเหตุหลักที่ทำให้องค์กรไอทียุคเก่าล้มเหลว เกิดจาก **"แรงจูงใจที่ขัดแย้งกัน (Conflicting Goals)"**:

```text
                +-----------------------+                    +-----------------------+
                |      Development      |                    |      Operations       |
                |-----------------------|                    |-----------------------|
                | • เป้าหมาย: CHANGE     |    WALL OF         | • เป้าหมาย: STABILITY |
                | • ปล่อยฟีเจอร์ใหม่ไวๆ |   CONFUSION        | • ห้ามระบบล่ม (Uptime)|
                | • วัดผลที่: Delivery  |  ===========>      | • วัดผลที่: 99.99% SLA|
                | • "On my machine OK!" |   โยนงานข้าม       | • กลัวการเปลี่ยนแปลง  |
                +-----------------------+     กำแพง          +-----------------------+
```

### ผลกระทบที่ตามมา:
1. **"It works on my machine!"**: โค้ดรันผ่านบนเครื่องนักพัฒนา แต่พอนำไปรันบน Server จริงกลับพังเพราะ Environment ไม่ตรงกัน (OS, Version, Dependency)
2. **การโยนความผิด (Blame Game)**: Dev โทษว่า Server คอนฟิกไม่ดี ส่วน Ops โทษว่าโค้ดไม่มีคุณภาพ
3. **Big-Bang Deployment**: สะสมการเปลี่ยนแปลงไว้มากๆ แล้ว Deploy ทีเดียวตอนเที่ยงคืนวันเสาร์ ทำให้ความเสี่ยงสูง ระบบมีโอกาสล่ม และแก้ปัญหายาก

---

## 4. DevOps Core Principles (หลักการสำคัญของ DevOps)

### 4.1 The Three Ways (หลัก 3 ประการ จาก The Phoenix Project)
เขียนโดย Gene Kim, Kevin Behr และ George Spafford ซึ่งถือเป็นคัมภีร์หลักของ DevOps:

1. **The First Way: Flow (การไหลของงานจากซ้ายไปขวา)**
   * เร่งความเร็วในการส่งมอบคุณค่าจาก Development -> Operations -> ลูกค้า
   * ลดขนาดของงานที่ส่ง (Small Batch Sizes) แทนที่จะทำก้อนใหญ่
   * ขจัดคอขวด (Remove Bottlenecks) และลดการรอคอยในทุกขั้นตอนด้วยระบบอัตโนมัติ
2. **The Second Way: Feedback Loops (วงจรการป้อนกลับที่รวดเร็วและต่อเนื่อง)**
   * ตรวจจับข้อผิดพลาดให้เร็วที่สุดตามหลัก **Fail Fast, Fix Fast**
   * ระบบแจ้งเตือนจาก Production ต้องวิ่งกลับมายัง Developer แบบ Real-time ผ่าน Alerting และ Observability
3. **The Third Way: Continual Learning & Experimentation (การทดลองและเรียนรู้อย่างต่อเนื่อง)**
   * สร้างวัฒนธรรมที่กล้าทดลองสิ่งใหม่ โดยไม่ต้องกลัวความผิดพลาด
   * ส่งเสริม **Blameless Post-Mortem**: เมื่อระบบล่ม ไม่หาคนผิดมาลงโทษ แต่มุ่งเน้นวิเคราะห์ช่องโหว่ของกระบวนการเพื่อป้องกันไม่ให้เกิดซ้ำ

---

### 4.2 CAMS Model (กรอบความคิด 4 เสาหลัก)
* **C - Culture (วัฒนธรรม):** ความร่วมมือ ความโปร่งใส และความรับผิดชอบร่วมกัน (Shared Ownership)
* **A - Automation (ระบบอัตโนมัติ):** เปลี่ยนงาน Manual ที่ซ้ำซากให้เป็น Pipeline (CI/CD, IaC, Automated Testing)
* **M - Measurement (การวัดผลด้วยข้อมูล):** ตัดสินใจทุกอย่างด้วย Metrics ไม่ใช้ความรู้สึก
* **S - Sharing (การแบ่งปัน):** การแชร์เครื่องมือ ความรู้ และ Post-mortem ร่วมกันทั้งองค์กร

---

### 4.3 DORA Metrics: 4 ตัวชี้วัดระดับโลกของการประเมิน DevOps
DevOps Research and Assessment (DORA ซึ่งปัจจุบันเป็นส่วนหนึ่งของ Google Cloud) ได้กำหนดตัวชี้วัดประสิทธิภาพของทีมพัฒนาซอฟต์แวร์ไว้ 4 ตัว:

| ตัวชี้วัด (Metric) | ความหมาย | ทีมระดับ Elite / High Performer |
| :--- | :--- | :--- |
| **1. Deployment Frequency** | ความถี่ในการ Deploy โค้ดขึ้น Production | วันละหลายครั้ง (On-demand) |
| **2. Lead Time for Changes** | เวลาตั้งแต่เริ่มเขียนโค้ดจนขึ้น Production ได้จริง | น้อยกว่า 1 วัน |
| **3. Change Failure Rate** | อัตราส่วนของการ Deploy ที่ทำให้ระบบมีปัญหา/ล่ม | ต่ำกว่า 5% - 15% |
| **4. Time to Restore Service (MTTR)** | เวลาเฉลี่ยในการกู้ระบบกลับมาเมื่อเกิดเหตุขัดข้อง | น้อยกว่า 1 ชั่วโมง |

---

## 5. ภาพรวม DevOps Toolchain ตลอด 15 สัปดาห์

```text
    [ 1. Plan & Code ] ──────> [ 2. Build & Test ] ──────> [ 3. Release & Package ]
     • Git & GitHub             • GitHub Actions CI         • Docker Container
     • Git Flow & PRs           • Pytest & Flake8           • GHCR / Artifact Registry
             │                                                          │
             ▼                                                          ▼
    [ 6. Monitor & Logs ] <─── [ 5. Operate & Secure ] <─── [ 4. Deploy & Cloud ]
     • Prometheus & Grafana     • DevSecOps (Trivy)         • Google Cloud Run
     • Cloud Logging            • Terraform (IaC)           • Kubernetes (GKE)
```

---

## 6. สิ่งที่ต้องติดตั้งสำหรับการเรียน (Prerequisites Checklist)
เพื่อเตรียมพร้อมสำหรับการทำ Lab ในสัปดาห์นี้และสัปดาห์ถัดไป นิสิตต้องตรวจสอบเครื่องมือดังนี้:
1. **Git CLI (>= 2.40):** ตรวจสอบด้วย `git --version`
2. **Docker Desktop หรือ OrbStack:** ตรวจสอบด้วย `docker --version` และ `docker compose version`
3. **VS Code + Extensions แนะนำ:**
   * Python, Docker, HashiCorp Terraform, GitLens, YAML
4. **Google Cloud SDK (`gcloud` CLI):** ตรวจสอบด้วย `gcloud --version`
5. **GitHub Account:** ผูกสิทธิ์ GitHub Student Developer Pack ด้วยอีเมลสถาบัน `@ku.th`

---

## 7. Review Questions (คำถามทบทวนประจำสัปดาห์)
1. เพราะเหตุใดคำกล่าวที่ว่า *"DevOps คือตำแหน่งงานหรือทีมใหม่ที่ตั้งขึ้นมาเพื่อ Deploy โค้ด"* จึงไม่ถูกต้องตามหลักการของ DevOps?
2. การลด Batch Size (เช่น Deploy วันละ 3 ครั้ง แทนที่จะ Deploy เดือนละครั้ง) ช่วยลดความเสี่ยงของระบบในการขึ้น Production ได้อย่างไร?
3. ใน DORA Metrics หากองค์กรหนึ่งมี Deployment Frequency สูงมาก แต่องค์ประกอบ MTTR (Mean Time to Restore) นานเป็นสัปดาห์ ปัญหาน่าจะเกิดจากกระบวนการใด?
