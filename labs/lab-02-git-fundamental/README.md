# Lab 02: Git Fundamentals & Local Repository (Windows Edition)
**วิชา 03659331-66 การพัฒนา การผสาน และการส่งมอบซอฟต์แวร์แบบต่อเนื่อง**

---

## วัตถุประสงค์
1. เข้าใจโครงสร้างการทำงาน 3 สถานะของ Git (Working Directory, Staging Area, Repository)
2. ใช้คำสั่งพื้นฐานในการควบคุมเวอร์ชันของซอฟต์แวร์ผ่าน Windows Terminal (PowerShell หรือ Git Bash)
3. ป้องกันปัญหา Line Endings บน Windows ด้วยไฟล์ `.gitattributes`
4. สามารถเชื่อมโยง Local Repository บนเครื่อง Windows เข้ากับ Remote Repository บน GitHub ได้

---

## ข้อกำหนดการจัดเตรียม Repository สำหรับแล็บนี้
* **รูปแบบการใช้งาน: นิสิตต้องสร้าง Repository ใหม่จากศูนย์ (Scratch Repository)**
* **คำชี้แจง:** ในแล็บนี้ **ห้าม Clone โค้ดที่มีอยู่แล้วโดยเด็ดขาด** เพราะวัตถุประสงค์หลักคือการฝึกฝนให้นิสิตเข้าใจกระบวนการเริ่มต้นระบบควบคุมเวอร์ชันตั้งแต่โฟลเดอร์ว่างเปล่า การสั่ง `git init`, การจัดการ 3 สถานะ (Working Directory -> Staging Area -> Repository), การเขียน `.gitignore`, และการเชื่อมโยง Local เข้ากับ Remote Repository บน GitHub ด้วย `git remote add origin` ด้วยตนเองทั้งหมด

---

## ขั้นตอนการปฏิบัติการ

> [!TIP]
> นิสิตสามารถเปิดโปรแกรม **Windows Terminal** แล้วเลือกแท็บ **PowerShell** หรือ **Git Bash** ในการทำแล็บนี้ได้ตามความถนัด

### 1. สร้าง Local Git Repository
```powershell
# สร้างโฟลเดอร์สำหรับทำแล็บ
mkdir devops-lab02
cd devops-lab02

# สั่งเริ่มต้น Git repository
git init
```

---

### 2. กำหนดกฎ Line Endings ด้วย `.gitattributes` (แนะนำอย่างยิ่งสำหรับ Windows)
เพื่อป้องกันปัญหาความแตกต่างของตัวสิ้นสุดบรรทัดระหว่าง Windows (`CRLF`) และ Linux (`LF`) ให้สร้างไฟล์ `.gitattributes`:
1. เปิด VS Code ในโฟลเดอร์นี้:
   ```powershell
   code .
   ```
2. สร้างไฟล์ชื่อ `.gitattributes` และใส่ข้อความ:
   ```text
   * text=auto eol=lf
   *.sh text eol=lf
   ```
3. บันทึกไฟล์

---

### 3. วงจรการเปลี่ยนแปลงไฟล์ (Working Directory -> Staging -> Commit)
```powershell
# 1. สร้างไฟล์ README.md (ทำผ่าน VS Code หรือสั่งผ่าน PowerShell ด้วย UTF-8)
Set-Content -Path README.md -Value "# My First DevOps Project" -Encoding utf8

# 2. ตรวจสอบสถานะของไฟล์ในเครื่อง
git status

# 3. นำไฟล์เข้าสู่ Staging Area เพื่อเตรียมบันทึก
git add .gitattributes README.md

# 4. บันทึกประวัติเวอร์ชัน (Commit) พร้อมข้อความอธิบายการเปลี่ยนแปลง
git commit -m "feat: initial commit with README and gitattributes"

# 5. ตรวจดูประวัติการ Commit
git log --oneline
```

---

### 4. การจัดการไฟล์ที่ไม่ต้องการติดตามด้วย `.gitignore`
สร้างไฟล์ `.gitignore` เพื่อละเว้นไฟล์ขยะหรือไฟล์ Sensitive ของระบบ Windows และเครื่องมือต่างๆ:
1. สร้างไฟล์ `.gitignore` ผ่าน VS Code หรือคำสั่ง:
   ```powershell
   @"
   # OS generated files (Windows)
   Thumbs.db
   ehthumbs.db
   Desktop.ini
   $RECYCLE.BIN/

   # Dependency & Environment
   node_modules/
   __pycache__/
   .env
   *.log
   "@ | Out-File -FilePath .gitignore -Encoding utf8
   ```

2. นำเข้า Staging และ Commit:
   ```powershell
   git add .gitignore
   git commit -m "chore: add .gitignore rules for Windows and dev environment"
   ```

---

### 5. เชื่อมต่อและ Push ขึ้น Remote GitHub Repository
1. ไปที่เว็บไซต์ [GitHub](https://github.com) สร้าง New Repository ชื่อ `devops-lab02` (เลือกเป็น **Private** หรือ **Public** ตามที่กำหนด และ**ไม่ต้องติ๊ก**เลือก Add a README file)
2. เชื่อมต่อ Local บน Windows เข้ากับ Remote:
   * **กรณีใช้ SSH Key (ที่ตั้งค่าจาก Lab 01):**
     ```powershell
     git remote add origin git@github.com:<YOUR_USERNAME>/devops-lab02.git
     git branch -M main
     git push -u origin main
     ```
   * **กรณีใช้ HTTPS (Git Credential Manager บน Windows จะเปิดหน้าต่าง Browser ให้ล็อกอินอัตโนมัติ):**
     ```powershell
     git remote add origin https://github.com/<YOUR_USERNAME>/devops-lab02.git
     git branch -M main
     git push -u origin main
     ```

---

## งานที่ต้องส่ง (Submission)
ส่งลิงก์ GitHub Repository `devops-lab02` ของนิสิต ซึ่งต้องมีประวัติการ Commit อย่างน้อย 3 ครั้งที่มี Commit Message ชัดเจนตามรูปแบบ Conventional Commits (เช่น `feat:`, `chore:`, `fix:`)
