# Lab 03: Git Collaboration, Branching & Pull Requests (Windows Edition)
**วิชา 03659331-66 การพัฒนา การผสาน และการส่งมอบซอฟต์แวร์แบบต่อเนื่อง**

---

## วัตถุประสงค์
1. เข้าใจและประยุกต์ใช้การแตกกิ่ง (Branching Strategy: Feature Branch)
2. ทำงานร่วมกันเป็นทีมผ่าน GitHub Pull Request (PR) และการ Review โค้ด
3. จัดการและแก้ไขปัญหาการชนกันของโค้ด (Merge Conflict) โดยใช้เครื่องมือ Merge Editor ใน VS Code บน Windows

---

## ข้อกำหนดการจัดเตรียม Repository สำหรับแล็บนี้
* **รูปแบบการใช้งาน: นิสิตจับคู่สร้าง Repository ร่วมกัน (Pair Collaboration Repository)**
* **คำชี้แจง:** แล็บนี้จัดทำเป็นคู่ (นิสิต A และ นิสิต B) โดย**นิสิต A จะเป็นผู้สร้าง Repository ใหม่บน GitHub** (ตั้งชื่อ `devops-collab-lab`) แล้วไปที่แท็บ Settings -> Collaborators เพื่อเชิญนิสิต B เข้ามาร่วมโปรเจกต์ จากนั้นทั้งสองคนจึงทำการ Clone ลงเครื่อง Windows ของตนเอง เพื่อจำลองการทำงานเป็นทีมผ่าน Git Flow อย่างสมจริง

---

## กิจกรรมการเรียนรู้ (จับคู่ 2 คน: นิสิต A และ นิสิต B)

### ขั้นตอนที่ 1: การแตก Feature Branch บน Windows Terminal
1. นิสิต A สร้าง Repository บน GitHub แล้วไปที่ **Settings -> Collaborators** เพิ่มนิสิต B เข้ามาร่วมโปรเจกต์
2. ทั้งสองคนเปิด Windows Terminal (PowerShell) แล้ว Clone โปรเจกต์ลงเครื่อง:
   ```powershell
   git clone git@github.com:<OWNER>/devops-collab-lab.git
   cd devops-collab-lab
   ```
3. สลับสร้าง Feature Branch ประจำตัว:
   ```powershell
   # นิสิต A พัฒนาฟังก์ชันหน้า Profile
   git checkout -b feature/user-profile

   # นิสิต B พัฒนาฟังก์ชันระบบล็อกอิน
   git checkout -b feature/auth-system
   ```

---

### ขั้นตอนที่ 2: พัฒนาโค้ดและ Push ขึ้น GitHub
1. เปิดโปรเจกต์ใน VS Code:
   ```powershell
   code .
   ```
2. แต่ละคนเพิ่มไฟล์หรือแก้ไขโค้ดตามที่ได้รับมอบหมาย
3. บันทึกและ Push ขึ้น GitHub จาก PowerShell:
   ```powershell
   git add .
   git commit -m "feat: implement initial user profile logic"
   git push -u origin feature/user-profile
   ```
   *(นิสิต B ดำเนินการในทำนองเดียวกันกับ branch ของตน)*

---

### ขั้นตอนที่ 3: เปิด Pull Request และทำ Code Review
1. ไปที่ GitHub ของโปรเจกต์ จะเห็นแถบสีเหลืองเตือนขึ้นมา ให้คลิก **Compare & pull request**
2. เขียนหัวข้อและคำอธิบายสิ่งที่พัฒนา (PR Description) อย่างชัดเจน
3. ในแถบขวามือ หัวข้อ **Reviewers** ให้เลือกใส่ Username ของเพื่อนร่วมคู่
4. เพื่อนร่วมคู่เปิดเข้ามาดู PR -> คลิกแท็บ **Files changed** -> เลื่อนเมาส์ไปที่บรรทัดโค้ดแล้วคลิกเครื่องหมาย `+` เพื่อพิมพ์คอมเมนต์รีวิว
5. เมื่อเห็นว่าโค้ดถูกต้องสมบูรณ์ ให้คลิก **Review changes** -> เลือก **Approve**
6. นิสิต A ทำการกดปุ่มสีเขียว **Merge pull request** -> **Confirm merge**

---

### ขั้นตอนที่ 4: การจำลองและแก้ไข Merge Conflict ด้วย VS Code บน Windows
ในชีวิตจริง เมื่อคนสองคนแก้ไขไฟล์เดียวกันในบรรทัดเดียวกัน Git จะไม่สามารถตัดสินใจเองได้ และเกิด Merge Conflict ขึ้น

#### 1. จำลองการชนกันของโค้ด:
* ให้นิสิต A และ B เข้าไปแก้ไขไฟล์เดียวกัน (เช่น บรรทัดที่ 5 ใน `app.py`) ให้เป็นข้อความที่ต่างกัน
* นิสิต A ทำการ Commit และ Merge เข้าสู่ `main` ก่อน
* นิสิต B พยายามจะ Merge สาขาของตนเองตามเข้ามา จะพบการปฏิเสธ หรือมีข้อความเตือน:  
  `CONFLICT (content): Merge conflict in app.py`

#### 2. วิธีการแก้ไข Merge Conflict:
ในเครื่องของนิสิต B ให้เปิด PowerShell แล้วรัน:
```powershell
# 1. อัปเดต main ในเครื่องตนเองให้เท่ากับบน GitHub
git checkout main
git pull origin main

# 2. สลับกลับมาที่ feature branch ของตน
git checkout feature/auth-system

# 3. สั่ง merge โค้ดล่าสุดจาก main เข้ามา
git merge main
```
* Git จะแจ้งเตือนข้อผิดพลาด `Automatic merge failed; fix conflicts and then commit the result.`

#### 3. ใช้ Visual Studio Code 3-Way Merge Editor:
1. เปิดไฟล์ที่มีข้อขัดแย้งใน VS Code จะสังเกตเห็นตัวเลือก:
   * **Accept Current Change:** เลือกโค้ดใน Branch ปัจจุบันของเรา
   * **Accept Incoming Change:** เลือกโค้ดที่มาจาก Branch `main`
   * **Accept Both Changes:** เก็บไว้ทั้งสองแบบ
   * หรือคลิกปุ่ม **"Resolve in Merge Editor"** ที่มุมขวาล่างเพื่อเปรียบเทียบหน้าต่างซ้าย-ขวาอย่างชัดเจน
2. ทำการเลือกหรือแก้ไขข้อความให้ถูกต้องตามตกลงกัน แล้วกด Save (`Ctrl + S`)
3. ปิดจ็อบการผสานโค้ดใน PowerShell:
   ```powershell
   git add .
   git commit -m "fix: resolve merge conflict between main and auth-system branch"
   git push origin feature/auth-system
   ```
4. กลับไปที่หน้า Pull Request บน GitHub จะพบว่าสถานะเปลี่ยนเป็นสีเขียว สามารถกด Merge ได้อย่างราบรื่น!

---

## งานที่ต้องส่ง (Submission)
ส่งลิงก์ Pull Request บน GitHub ที่มี:
1. ประวัติการ Review และ Approve จากเพื่อนร่วมคู่
2. ประวัติการแก้ไข Merge Conflict และ Merge สำเร็จเข้าสู่ Branch `main`
