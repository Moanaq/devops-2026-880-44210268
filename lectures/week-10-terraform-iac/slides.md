---
marp: true
theme: default
paginate: true
header: "03659331-66: Infrastructure as Code with Terraform"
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
# 03659331-66: Infrastructure as Code with Terraform
### การบริหารจัดการโครงสร้างพื้นฐานด้วยโค้ดและการใช้งาน Terraform
**สัปดาห์ที่ 10**

ผู้สอน: **อ.บุญชู จิตนุพงศ์**
ภาควิชาวิทยาการคอมพิวเตอร์และสารสนเทศ คณะวิทยาศาสตร์ ศรีราชา มหาวิทยาลัยเกษตรศาสตร์

---

## Agenda วันนี้
<<<<<<< HEAD
1. ปัญหาของ ClickOps (การคลิกสร้างบน Web Console)
2. แนวคิด Infrastructure as Code (IaC)
3. ทำไมต้องเป็น Terraform? (Declarative vs Imperative)
4. วงจรชีวิตของ Terraform: `init`, `plan`, `apply`, `destroy`
5. ความสำคัญของ Terraform State File
6. Hands-on: สร้าง Cloud Run และ Artifact Registry ด้วยโค้ด
---

## ทำไมต้องเลิกใช้ ClickOps?
* **ClickOps:** การกดสร้าง VM, เครือข่าย, ฐานข้อมูล ผ่านหน้าเว็บ Cloud Console
* **ปัญหา:**
  - จำไม่ได้ว่าเมื่อ 3 เดือนก่อนกดตั้งค่าติ๊กช่องไหนไปบ้าง
  - การจำลอง Environment เดิม (Dev, Staging, Prod) ทำได้ช้าและเสี่ยงต่อ Human Error
  - ไม่มีประวัติการเปลี่ยนแปลง (Audit log)
* **Infrastructure as Code (IaC):**
  - เขียนโครงสร้างพื้นฐานเป็นโค้ดข้อความ
  - เก็บประวัติใน Git, มี Code Review, และสร้างซ้ำได้ในเสี้ยวนาที
---

## Declarative vs Imperative
* **Imperative (ระบุวิธีการ):** เช่น Bash Scripts, Python Boto3
  - *"จงสร้าง VM 1 ตัว, จากนั้นเปิดพอร์ต 80, ถ้ามีอยู่แล้วให้ข้าม..."*
* **Declarative (ระบุผลลัพธ์ปลายทางที่ต้องการ):** เช่น **Terraform**
  - *"ฉันต้องการให้มี Cloud Run 1 ตัว สเปก RAM 512MB รันอิมเมจตัวนี้"*
  - Terraform จะไปเปรียบเทียบกับสภาพแวดล้อมจริง แล้วจัดการส่วนต่างให้เองโดยอัตโนมัติ!
=======
1. พื้นฐานที่ควรรู้ก่อนเริ่ม: อุปมา ClickOps, พิมพ์เขียวบ้าน และสมุดบัญชีคุมทรัพย์สิน
2. แนวคิด Infrastructure as Code (IaC) และโครงสร้าง HCL เบื้องต้น
3. ทำไมต้องเป็น Terraform? (Declarative vs Imperative)
4. วงจรชีวิตของ Terraform: `init`, `plan`, `apply`, `destroy`
5. ความสำคัญของ Terraform State File (Remote Backend & State Locking — ระดับแนวคิด)
6. Hands-on: สร้าง Cloud Run และ Artifact Registry ด้วยโค้ด
---

## พื้นฐานที่ควรรู้ก่อนเริ่ม: อุปมาเปรียบเทียบ
* **ClickOps:** เปรียบเสมือน **"การเดินสั่งช่างด้วยปากเปล่าโดยไม่จดบันทึก"** ทำให้จำไม่ได้ว่าตั้งค่าอะไรไว้บ้างและทำซ้ำได้ยาก
* **Imperative (Bash/CLI):** เปรียบเสมือน **"สูตรอาหารที่ต้องบอกวิธีทำทีละขั้น"**
* **Declarative (Terraform):** เปรียบเสมือน **"พิมพ์เขียวบ้าน (Blueprint)"** ที่ระบุผลลัพธ์สุดท้ายที่ต้องการ แล้วให้ผู้รับเหมาไปเทียบกับหน้างานจริงเอง
* **Terraform State (`terraform.tfstate`):** เปรียบเสมือน **"สมุดบัญชีคุมทรัพย์สินของช่าง"** ที่จดไว้ว่าเคยสร้างทรัพยากรใดบนคลาวด์แล้ว
---

## โครงสร้าง HCL และสิทธิ์ ADC ที่ต้องใช้ใน Lab 10
* **โครงสร้างคำสั่ง HCL 1 บล็อก:**
  ```hcl
  resource "ประเภททรัพยากร" "ชื่ออ้างอิงในโค้ด" { ... }
  ```
* **การส่งค่าตัวแปรผ่าน `TF_VAR_`:** เช่น `$env:TF_VAR_project_id` จะถูกส่งเข้า `var.project_id` อัตโนมัติ
* **ความต่างของการล็อกอิน GCP:**
  - `gcloud auth login`: สำหรับ **มนุษย์** ใช้คำสั่ง `gcloud` ใน Terminal
  - `gcloud auth application-default login` (ADC): สำหรับ **โปรแกรมภายนอก (Terraform)** ยืมสิทธิ์ไปเรียก Cloud API
>>>>>>> upstream/main
---

## คำสั่งหลักของ Terraform
```bash
# 1. ติดตั้ง Provider Plugins (เช่น Google, AWS)
terraform init

# 2. พรีวิวการเปลี่ยนแปลงก่อนทำจริง (เหมือน git diff)
terraform plan

<<<<<<< HEAD
# 3. สั่งดำเนินการสร้างทรัพยากรบน Cloud จริง
=======
# 3. สั่งดำเนินการสร้างทรัพยากรบน Cloud จริง (ตรวจทานแผนแล้วพิมพ์ yes)
>>>>>>> upstream/main
terraform apply

# 4. สั่งทำลายและลบทรัพยากรทั้งหมดเมื่อเลิกใช้งาน
terraform destroy
```

<<<<<<< HEAD
> **ข้อควรระวังเรื่อง State File:** ไฟล์ `terraform.tfstate` เก็บความลับและข้อมูลสถานะระบบทั้งหมด ห้าม Commit ขึ้น Public Git เด็ดขาด!
=======
> **ข้อควรระวังเรื่อง State File:** ไฟล์ `terraform.tfstate` เก็บสถานะระบบและอาจมีข้อมูลสำคัญ ห้าม Commit ขึ้น Git เด็ดขาด ส่วน **Remote Backend และ State Locking** เป็นเนื้อหา **ระดับแนวคิด (Conceptual / Optional)** สำหรับการทำงานเป็นทีม
>>>>>>> upstream/main
