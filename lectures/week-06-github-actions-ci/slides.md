---
marp: true
theme: default
paginate: true
header: "03659331-66: Continuous Integration with GitHub Actions"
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
# 03659331-66: Continuous Integration with GitHub Actions
### ระบบการผสานโค้ดอัตโนมัติ การเขียน Workflow และ Automated Testing
**สัปดาห์ที่ 06**

ผู้สอน: **อ.บุญชู จิตนุพงศ์**
ภาควิชาวิทยาการคอมพิวเตอร์และสารสนเทศ คณะวิทยาศาสตร์ ศรีราชา มหาวิทยาลัยเกษตรศาสตร์

---

## Agenda วันนี้
1. ความหมายและคุณค่าของ Continuous Integration (CI)
2. กฎ 4 ข้อของ Martin Fowler สู่ CI ที่ประสบความสำเร็จ
3. สถาปัตยกรรมของ GitHub Actions
4. โครงสร้างไฟล์ Workflow (`.github/workflows/*.yml`)
5. Automated Linting & Unit Testing
6. Branch Protection Rules: ประตูตรวจคนเข้าเมืองของโค้ด
---

## Continuous Integration (CI) คืออะไร?
> *"การที่สมาชิกในทีมผสานโค้ดกลับเข้าสู่กิ่งหลัก (main) เป็นประจำอย่างน้อยวันละครั้ง โดยทุกการผสานจะถูกตรวจสอบด้วย Automated Build และ Automated Test แบบอัตโนมัติทันที"*

* **เป้าหมาย:** ค้นหาจุดผิดพลาด (Bugs) ให้เร็วที่สุดตั้งแต่ตอนรวมโค้ด ไม่ใช่ตอนขึ้น Production แล้ว!
---

## สถาปัตยกรรมของ GitHub Actions
```text
Event (Trigger: Push, PR, Schedule)
  │
  ▼
Workflow (.github/workflows/ci.yml)
  │
  ├── Job 1: Lint & Code Quality (Runner: ubuntu-latest)
  │     ├── Step 1: Checkout Code
  │     ├── Step 2: Set up Python
  │     └── Step 3: Run Flake8
  │
  └── Job 2: Unit Testing (needs: Job 1)
        ├── Step 1: Install Dependencies
        └── Step 2: Run Pytest
```
---

## ตัวอย่าง CI Workflow ใน GitHub Actions
```yaml
name: CI Pipeline

on:
  pull_request:
    branches: [ "main" ]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with:
          python-version: "3.11"
      - run: pip install -r requirements.txt pytest
      - name: Run Tests
        run: pytest tests/ -v
```
---

## Branch Protection Rules: ห้าม Merge ถ้า CI ไม่ผ่าน
* ป้องกันไม่ให้ใครก็ตาม (รวมถึงอาจารย์หรือหัวหน้าทีม) ลัดขั้นตอน
* **เงื่อนไขสำคัญที่ต้องเปิด:**
  - `Require a pull request before merging`
  - `Require status checks to pass before merging` (ติ๊กเลือกชื่อ Job `test`)
  - `Require branches to be up to date before merging`
* ผลลัพธ์: ปุ่ม **Merge pull request** บน GitHub จะเป็นสีเทากดไม่ได้ จนกว่า GitHub Actions จะขึ้นเครื่องหมายถูกสีเขียว [ผ่าน]