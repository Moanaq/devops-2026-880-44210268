# Week 14: DevSecOps: Shift-Left Security & Automated Scanning

> **วิชา 03659331-66 การพัฒนา การผสาน และการส่งมอบซอฟต์แวร์แบบต่อเนื่อง (DevOps & CI/CD)**  
> **ภาควิชาวิทยาการคอมพิวเตอร์และสารสนเทศ คณะวิทยาศาสตร์ ศรีราชา มหาวิทยาลัยเกษตรศาสตร์**

---

## 1. Learning Objectives (วัตถุประสงค์การเรียนรู้)
เมื่อนิสิตศึกษาเนื้อหาประจำสัปดาห์นี้แล้ว จะสามารถ:
1. **เข้าใจปรัชญา Shift-Left Security:** การย้ายการตรวจสอบความปลอดภัยมาไว้ตั้งแต่ช่วงต้นของกระบวนการพัฒนา (Coding & CI)
2. **จำแนกประเภทของการทดสอบความปลอดภัยใน CI/CD Pipeline:** Secret Scanning, SAST, SCA, Container Scanning, และ DAST
3. **เข้าใจเกณฑ์วัดระดับความรุนแรงของช่องโหว่ (CVSS Base Score):** Critical, High, Medium, และ Low
4. **ใช้เครื่องมือสแกนช่องโหว่ระดับสากล:** **Gitleaks** (ตรวจจับ Secrets) และ **Trivy** (ตรวจจับช่องโหว่ใน Container Image และ OS Packages)
5. **สร้าง Security Gate บน GitHub Actions:** การสั่งให้ Pipeline Fail อัตโนมัติเมื่อตรวจพบช่องโหว่ระดับ Critical/High

---

## 2. The Shift-Left Security Philosophy

ในอดีต ความปลอดภัย (Security) มักเป็นขั้นตอนสุดท้ายก่อนปล่อยระบบ ซึ่งทำให้ค่าใช้จ่ายในการแก้ไขสูงมาก:

```text
  Traditional Security:
  [ Plan -> Code -> Build -> Test -> Deploy ] ──>  [ Security Audit (สัปดาห์สุดท้าย!) ]
  • ปัญหา: พบช่องโหว่ใหญ่ตอนใกล้เปิดตัว ต้องรื้อแก้โค้ดใหม่ทั้งหมด หรือปล่อยระบบทั้งที่มีช่องโหว่

  DevSecOps (Shift-Left):
  [ Plan ->  Code ->  Build ->  Test ->  Deploy ->  Monitor ]
             │           │           │
       Secret Scan    SAST/SCA    Container Scan (Trivy)
  • ตรวจสอบความปลอดภัยตั้งแต่ก้าวแรก พบเร็ว แก้ง่าย ปลอดภัยตลอดวงจรชีวิต
```

---

## 3. The 4 Pillars of Automated Security Testing

```text
  1. Secret Scanning (Gitleaks, Trufflehog):
     • ค้นหา API Keys, รหัสผ่าน, Private Keys ที่อาจเผลอ Commit เข้า Git

  2. Static Application Security Testing (SAST - Bandit, Semgrep):
     • สแกนหาช่องโหว่ใน Source Code (เช่น SQL Injection, Hardcoded Passwords, Insecure Eval)

  3. Software Composition Analysis (SCA - Dependabot, pip-audit):
     • สแกน Open-source Dependencies และ Libraries ใน requirements.txt เทียบกับฐานข้อมูล CVE

  4. Container Image Scanning (Aqua Trivy, Grype):
     • สแกน Base Image และ OS Packages (Debian/Alpine) ใน Container ว่ามีช่องโหว่หรือไม่
```

---

## 4. ตัวอย่างการเพิ่ม Security Gate ใน GitHub Actions (`security.yml`)

```yaml
name: DevSecOps Automated Scanning

on:
  push:
    branches: [ "main" ]
  pull_request:
    branches: [ "main" ]

jobs:
  security-audit:
    name: Security Auditing
    runs-on: ubuntu-latest
    steps:
      - name: 1. Checkout Code
        uses: actions/checkout@v4
        with:
          fetch-depth: 0 # ดึง History ทั้งหมดเพื่อตรวจย้อนหลัง

      # ---------------------------------------------------------
      # ด่านที่ 1: ตรวจจับ Secrets ตกค้างด้วย Gitleaks
      # ---------------------------------------------------------
      - name: 2. Run Gitleaks (Secret Detection)
        uses: gitleaks/gitleaks-action@v2
        env:
          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}

      # ---------------------------------------------------------
      # ด่านที่ 2: ตรวจสอบ Dependencies ด้วย pip-audit
      # ---------------------------------------------------------
      - name: 3. Audit Python Dependencies (SCA)
        run: |
          pip install pip-audit
          pip-audit -r sample-app/requirements.txt

      # ---------------------------------------------------------
      # ด่านที่ 3: Build & สแกน Container Image ด้วย Trivy
      # ---------------------------------------------------------
      - name: 4. Build Local Image
        run: docker build -t local/sample-app:scan sample-app/

      - name: 5. Run Trivy Vulnerability Scanner
        uses: aquasecurity/trivy-action@master
        with:
          image-ref: 'local/sample-app:scan'
          format: 'table'
          exit-code: '1' #  บังคับ Pipeline ล้มเหลวทันทีถ้าเจอช่องโหว่!
          ignore-unfixed: true
          severity: 'CRITICAL,HIGH'
```

---

## 5. Review Questions (คำถามทบทวนประจำสัปดาห์)
1. ทำไมการใช้ Base Image ชนิด `python:3.11-alpine` หรือ `python:3.11-slim` จึงมีจำนวนช่องโหว่ความปลอดภัยน้อยกว่า `python:3.11` (Full Image)?
2. หาก Gitleaks ตรวจพบรหัสผ่านใน Git History ย้อนหลังเมื่อ 3 วันที่แล้ว แม้ว่าในโค้ดปัจจุบันจะลบออกไปแล้ว ทำไมเราจึงต้องทำการ Revoke/Rotate รหัสผ่านนั้นใหม่ทันที?
3. อธิบายความแตกต่างระหว่าง CVE (Common Vulnerabilities and Exposures) และ CVSS (Common Vulnerability Scoring System)
