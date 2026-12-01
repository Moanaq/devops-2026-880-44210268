# Lab 14: DevSecOps & Security Scanning in CI/CD Pipeline (Windows Edition)
**วิชา 03659331-66 การพัฒนา การผสาน และการส่งมอบซอฟต์แวร์แบบต่อเนื่อง**

---

## วัตถุประสงค์
1. เข้าใจแนวคิด **Shift-Left Security** เพื่อตรวจจับช่องโหว่ความปลอดภัยตั้งแต่ช่วงพัฒนาโค้ดบนเครื่อง Windows
2. ติดตั้งและใช้งานเครื่องมือตรวจจับรหัสผ่านหรือ Secrets รั่วไหล (**Gitleaks**)
3. ตรวจสอบช่องโหว่ความปลอดภัยของ Container Image ด้วย **Trivy** ทั้งบนเครื่อง Local Windows และบน GitHub Actions Pipeline
4. รู้วิธีแก้ไขและ Patch ช่องโหว่ระดับ HIGH และ CRITICAL ก่อนปล่อยซอฟต์แวร์สู่ Production

---

## ข้อกำหนดการจัดเตรียม Repository สำหรับแล็บนี้
* **รูปแบบการใช้งาน: ทำงานต่อใน Repository เดิมจาก Lab 06/07/09 (`devops-my-app`)**
* **คำชี้แจง:** แล็บนี้คือการยกระดับ CI/CD Pipeline สู่ DevSecOps นิสิตจะใช้ Repository `devops-my-app` เดิมที่ตั้งค่าไว้ แล้วเพิ่มไฟล์ Workflow `.github/workflows/security.yml` เพื่อผสานมาตรการความปลอดภัยด้วย Gitleaks และ Trivy เข้าสู่ท่อการส่งมอบซอฟต์แวร์โดยอัตโนมัติ

---

## ขั้นตอนการปฏิบัติการ

### 1. ทดสอบเครื่องมือความปลอดภัยบน Windows Local ก่อนส่งโค้ด

#### วิธีที่ 1.1: ตรวจสอบความลับรั่วไหลด้วย Gitleaks บน Windows
ติดตั้ง Gitleaks บน Windows ผ่าน winget:
```powershell
winget install Gitleaks.Gitleaks
```
* ทดสอบสแกนโค้ดในโปรเจกต์ปัจจุบัน:
  ```powershell
  gitleaks detect --source . --verbose
  ```
  *(หากไม่มี Secret หลุด จะขึ้นข้อความแจ้งว่า No leaks found)*

#### วิธีที่ 1.2: ตรวจจับช่องโหว่ Container Image ด้วย Trivy ผ่าน Docker Desktop
นิสิตสามารถรัน Trivy ผ่านคอนเทนเนอร์บน Docker Desktop ได้ทันทีโดยไม่ต้องติดตั้งโปรแกรมเพิ่ม:
```powershell
# 1. Build image ในเครื่อง Windows
docker build -t my-app-scan:latest .

# 2. รัน Trivy ตรวจสอบ Image ผ่าน Docker Socket
docker run --rm -v //var/run/docker.sock:/var/run/docker.sock aquasec/trivy:latest image my-app-scan:latest
```
> [!TIP]
> บน Windows การใส่เครื่องหมาย `//` นำหน้า `//var/run/docker.sock` จะช่วยป้องกันไม่ให้ระบบแปลง Path ผิดพลาด

---

### 2. ผนวก Security Scanning เข้าสู่ GitHub Actions Pipeline
สร้างไฟล์ `.github/workflows/security.yml` ใน VS Code:
```yaml
name: DevSecOps Automated Security Scan

on:
  push:
    branches: [ "main" ]
  pull_request:
    branches: [ "main" ]

jobs:
  secret-scan:
    name: 1. Secret Leak Detection (Gitleaks)
    runs-on: ubuntu-latest
    steps:
      - name: Checkout Code
        uses: actions/checkout@v4
        with:
          fetch-depth: 0 # ดึงประวัติ git ทั้งหมดเพื่อสแกนย้อนหลัง

      - name: Run Gitleaks
        uses: gitleaks/gitleaks-action@v2
        env:
          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}

  vulnerability-scan:
    name: 2. Container Vulnerability Scan (Trivy)
    runs-on: ubuntu-latest
    steps:
      - name: Checkout Code
        uses: actions/checkout@v4

      - name: Build Local Image for Security Audit
        run: |
          docker build -t app-to-scan:latest .

      - name: Run Trivy Vulnerability Scanner
        uses: aquasecurity/trivy-action@master
        with:
          image-ref: 'app-to-scan:latest'
          format: 'table'
          exit-code: '1' # บล็อก Pipeline ล้มเหลวทันทีหากพบช่องโหว่ระดับร้ายแรง
          ignore-unfixed: true
          vuln-type: 'os,library'
          severity: 'CRITICAL,HIGH'
```

---

### 3. Push ขึ้น GitHub และทดสอบการแก้ไขช่องโหว่
เปิด PowerShell แล้วรัน:
```powershell
git add .github/workflows/security.yml
git commit -m "ci: add devsecops gitleaks and trivy vulnerability scanning"
git push origin main
```

1. ไปที่แท็บ **Actions** บน GitHub เพื่อดูผลการสแกน
2. **หาก Trivy พบช่องโหว่ระดับ CRITICAL / HIGH และทำให้ Pipeline ตก:**
   * ตรวจสอบรายงานจาก Trivy Console จะระบุชื่อแพ็กเกจและรหัส CVE (เช่น `CVE-2023-xxxx`)
   * **วิธีแก้ไข:**
     1. อัปเกรด Base Image ใน `Dockerfile` (เช่น จาก `python:3.9` หรือ `python:3.10` เป็นเวอร์ชันล่าสุด `python:3.11-slim`)
     2. อัปเดต Library เวอร์ชันที่มีช่องโหว่ใน `requirements.txt` ให้เป็นเวอร์ชันใหม่ที่มีการ Patch แล้ว
3. Commit และ Push ขึ้นไปใหม่ จนกระทั่ง Pipeline ทั้งหมดผ่านเป็นสีเขียว (Green Build) อย่างปลอดภัย

---

## งานที่ต้องส่ง (Submission)
1. ส่งภาพหน้าจอรายงานผลลัพธ์ของ Trivy Scan จากหน้า GitHub Actions Console
2. เขียนสรุปสั้นๆ (2-3 บรรทัด) ในแบบฟอร์มส่งงานว่า ในโปรเจกต์ของนิสิตพบกี่ช่องโหว่ (CVEs) และได้ทำการอัปเกรดแก้ไขอย่างไรจนผ่าน
