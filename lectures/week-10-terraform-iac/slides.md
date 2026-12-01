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
---

## คำสั่งหลักของ Terraform
```bash
# 1. ติดตั้ง Provider Plugins (เช่น Google, AWS)
terraform init

# 2. พรีวิวการเปลี่ยนแปลงก่อนทำจริง (เหมือน git diff)
terraform plan

# 3. สั่งดำเนินการสร้างทรัพยากรบน Cloud จริง
terraform apply

# 4. สั่งทำลายและลบทรัพยากรทั้งหมดเมื่อเลิกใช้งาน
terraform destroy
```

> **ข้อควรระวังเรื่อง State File:** ไฟล์ `terraform.tfstate` เก็บความลับและข้อมูลสถานะระบบทั้งหมด ห้าม Commit ขึ้น Public Git เด็ดขาด!