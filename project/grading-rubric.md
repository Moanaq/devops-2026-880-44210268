# เกณฑ์การประเมินโครงงานกลุ่ม (DevOps Project Grading Rubric)
**คะแนนเต็ม: 30 คะแนน (30% ของคะแนนรวม)**

---

| มิติการประเมิน (Evaluation Criteria) | สอดคล้อง CLO | ดีเยี่ยม (เต็ม 5 คะแนน) | ปานกลาง (3 - 4 คะแนน) | ต้องปรับปรุง (0 - 2 คะแนน) |
| :--- | :---: | :--- | :--- | :--- |
| **1. Git Collaboration & Teamwork** | CLO1, PLO4 | สมาชิกทุกคนมี Commit สม่ำเสมอ มีการใช้ Feature Branch, Pull Request พร้อมการ Code Review อย่างละเอียดและสุภาพ | สมาชิกส่วนใหญ่มีส่วนร่วม มีการใช้ Branch และ PR แต่อาจขาดการ Review หรือ Commit กระจุกตัวที่คนคนเดียว | ไม่มีการใช้ Branch, ทุกคน Commit ตรงใส่ main โดยไม่มีการ Review หรือมีคนทำเพียงคนเดียว |
| **2. Containerization Quality** | CLO2 | Dockerfile เขียนตาม Best Practices (Multi-stage, Non-root, ขนาดเล็ก, มี Healthcheck) และ docker-compose รันขึ้นได้จริงใน 1 คำสั่ง | Dockerfile ใช้งานได้จริง แต่อาจมี Image ขนาดใหญ่ หรือยังใช้ Root user, docker-compose รันได้แต่มี error เล็กน้อย | Build ไม่ผ่าน หรือไม่มีไฟล์ Dockerfile/docker-compose ที่ใช้งานได้ |
| **3. Automated CI Pipeline** | CLO2 | GitHub Actions ทำงานสมบูรณ์แบบ: รัน Linter, Unit Tests ผ่าน, Build Image และ Push ไปยัง Container Registry พร้อม Tag Version ชัดเจน | CI ทำงานได้ แต่อาจขาดขั้นตอนบางอย่าง เช่น ไม่มี Unit test หรือทดสอบเฉพาะ build แต่ไม่ push registry | Workflow พังบ่อย, ไม่มี Automated Test หรือเขียน workflow หลอกๆ ไม่ได้รันจริง |
| **4. Cloud Deployment (CD) & Stability** | CLO3 | Deploy อัตโนมัติสู่ Google Cloud Run เมื่อ Merge โค้ด, ระบบรันเสถียร มี Zero-Downtime, จัดการ Secrets ปลอดภัย 100% | Deploy ขึ้น Cloud ได้ แต่ต้องกด Manual trigger บางขั้นตอน หรือมีการเปิดเผย Secret บางส่วน | ไม่สามารถ Deploy ขึ้น Cloud ได้ หรือระบบล่มขณะ Live Demo |
| **5. DevSecOps & Observability** | CLO3 | มี Security Scan (Trivy/Gitleaks) ใน Pipeline และมี Dashboard Monitoring/Logging ที่แสดงผล Metrics ได้ชัดเจน | มีขั้นตอน Security หรือ Monitoring อย่างใดอย่างหนึ่ง แต่ยังไม่เชื่อมโยงกับ Pipeline แบบอัตโนมัติ | ไม่มีทั้ง Security Scanning และระบบ Monitoring |
| **6. Presentation & Live Demonstration** | CLO1, PLO2 | นำเสนออย่างเป็นมืออาชีพ อธิบาย Pipeline ได้เข้าใจง่าย, Live Demo โชว์การแก้โค้ดแล้วระบบ Auto-deploy ได้สำเร็จไร้รอยต่อ | นำเสนอได้ดี แต่อาจติดขัดขณะตอบคำถามเชิงลึก หรือ Live Demo มีข้อผิดพลาดเล็กน้อย | นำเสนอเกินเวลา ไม่มีความพร้อม หรือไม่สามารถ Live Demo ได้ |

---

### สรุปการแปลงคะแนน:
* รวมคะแนนจาก 6 ด้าน = **30 คะแนนเต็ม**
* มีการประเมินการมีส่วนร่วมของสมาชิกในกลุ่ม (Peer Evaluation) ร่วมด้วย เพื่อป้องกันปัญหา Free-rider
