---
marp: true
theme: default
paginate: true
header: "03659331-66: Container CI Pipeline & GHCR"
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
# 03659331-66: Container CI Pipeline & GHCR
### การจัดเก็บ Container Artifacts และการทำ Automated Build & Push
**สัปดาห์ที่ 07**

ผู้สอน: **อ.บุญชู จิตนุพงศ์**
ภาควิชาวิทยาการคอมพิวเตอร์และสารสนเทศ คณะวิทยาศาสตร์ ศรีราชา มหาวิทยาลัยเกษตรศาสตร์

---

## Agenda วันนี้
1. บทบาทของ Artifact Registry ในวงจรส่งมอบซอฟต์แวร์
2. Docker Hub vs GitHub Container Registry (GHCR)
3. การตั้งค่าสิทธิ์และการพิสูจน์ตัวตนด้วย `GITHUB_TOKEN`
4. Semantic Versioning (SemVer) กับการติดแท็ก Container
5. การเร่งความเร็ว Build ด้วย GitHub Actions Cache (Buildx)
---

## วงจรของ Artifact ใน DevOps Pipeline
```text
Source Code (Git)
  │
  ▼
[CI Pipeline] ──> Run Tests ──> PASS!
  │
  ▼
Build Docker Image
  │
  ▼
Tagging (v1.2.0, sha-abcdef)
  │
  ▼
Push to Container Registry (GHCR / Google Artifact Registry)
  │
  ▼
[Ready for Deployment to Cloud]
```
---

## ทำความรู้จัก Semantic Versioning (SemVer)
รูปแบบ: `v<MAJOR>.<MINOR>.<PATCH>`
* **MAJOR (1.0.0 -> 2.0.0):** มีการเปลี่ยนแปลงครั้งใหญ่ มี Breaking Changes ที่เข้ากันไม่ได้กับของเดิม
* **MINOR (1.1.0 -> 1.2.0):** มีการเพิ่มฟีเจอร์ใหม่ แต่ยังเข้ากันได้กับของเดิม (Backward Compatible)
* **PATCH (1.0.1 -> 1.0.2):** การแก้บั๊กเล็กน้อย ปรับปรุงความปลอดภัย

> ใน CI/CD เราจะติดแท็ก Image ทั้งแบบ **Commit SHA** (เพื่อย้อนรอยได้ 100%) และแบบ **SemVer** (สำหรับ Release)
---

## การใช้ GitHub Container Registry (GHCR)
ข้อดีของ GHCR:
- ผูกกับ GitHub Repository ทันที
- ไม่จำกัด Rate Limit เหมือน Docker Hub Free Tier
- จัดการสิทธิ์ด้วย `GITHUB_TOKEN` ในตัว Workflow ได้เลยโดยไม่ต้องสร้าง Password แยก
- URL ของ Image: `ghcr.io/<github-username>/<repo-name>:<tag>`