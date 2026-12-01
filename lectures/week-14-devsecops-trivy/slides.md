---
marp: true
theme: default
paginate: true
header: "03659331-66: DevSecOps: Security in Pipeline"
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
# 03659331-66: DevSecOps: Security in Pipeline
### การรักษาความปลอดภัยใน CI/CD การตรวจจับรหัสผ่าน และสแกนช่องโหว่
**สัปดาห์ที่ 14**

ผู้สอน: **อ.บุญชู จิตนุพงศ์**
ภาควิชาวิทยาการคอมพิวเตอร์และสารสนเทศ คณะวิทยาศาสตร์ ศรีราชา มหาวิทยาลัยเกษตรศาสตร์

---

## Agenda วันนี้
1. จาก DevOps สู่ **DevSecOps**
2. แนวคิด **Shift-Left Security**
3. ภัยคุกคามที่พบบ่อยในห่วงโซ่การพัฒนาซอฟต์แวร์
4. การตรวจจับความลับรั่วไหลด้วย **Gitleaks**
5. การสแกนหาช่องโหว่ของ Container Image ด้วย **Trivy**
6. การตั้งค่า Security Gate ใน GitHub Actions Pipeline
---

## แนวคิด Shift-Left Security
```text
อดีต:   [Plan] ──> [Code] ──> [Build] ──> [Test] ──> [Deploy] ──> [SECURITY AUDIT] ──> [Production]
                                                                  (เจอช่องโหว่ = รื้อใหม่หมด)

ปัจจุบัน: [Plan] ──> [Code] ──> [Build] ──> [Test] ──> [Deploy] ──> [Production]
           ▲           ▲           ▲           ▲
           └───────────┴─ SECURITY ┴───────────┘
               (ตรวจสอบความปลอดภัยในทุกๆ ขั้นตอนแบบอัตโนมัติ)
```
* ยิ่งตรวจพบช่องโหว่เร็วเท่าไหร่ ค่าใช้จ่ายและเวลาในการแก้ไขยิ่งต่ำลงเท่านั้น!
---

## 3 ระดับการตรวจจับใน DevSecOps
1. **Secret Scanning (ตรวจจับรหัสผ่าน):**
   - เช่น **Gitleaks** ตรวจจับ API Keys, Database Password, Private Keys ก่อนถูก Push เข้าสู่ Git
2. **Software Composition Analysis - SCA (ตรวจจับ Library ที่มีช่องโหว่):**
   - เช่น GitHub Dependabot สแกน `requirements.txt` / `package.json`
3. **Container Image Scanning (ตรวจจับช่องโหว่ OS & Packages):**
   - เช่น **Trivy** ตรวจสอบไฟล์ระบบภายใน Docker Image หาหมายเลข CVE (Common Vulnerabilities and Exposures)
---

## การบล็อก Pipeline ด้วย Trivy
```yaml
- name: Run Trivy Scanner
  uses: aquasecurity/trivy-action@master
  with:
    image-ref: 'my-app:latest'
    format: 'table'
    exit-code: '1' # ถ้าเจอช่องโหว่ร้ายแรง ให้ Pipeline พังทันที!
    severity: 'CRITICAL,HIGH'
```
* **ผลลัพธ์:** หากนักพัฒนาเผลอใช้ Base Image เก่าที่มีช่องโหว่ระดับ Critical โค้ดจะไม่สามารถถูก Merge หรือ Deploy ขึ้น Cloud ได้โดยเด็ดขาด