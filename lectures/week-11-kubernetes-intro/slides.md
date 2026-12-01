---
marp: true
theme: default
paginate: true
header: "03659331-66: Introduction to Kubernetes"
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
# 03659331-66: Introduction to Kubernetes
### สถาปัตยกรรม Container Orchestration และการควบคุมผ่าน kubectl
**สัปดาห์ที่ 11**

ผู้สอน: **อ.บุญชู จิตนุพงศ์**
ภาควิชาวิทยาการคอมพิวเตอร์และสารสนเทศ คณะวิทยาศาสตร์ ศรีราชา มหาวิทยาลัยเกษตรศาสตร์

---

## Agenda วันนี้
1. ทำไมองค์กรขนาดใหญ่ถึงต้องการ Kubernetes (K8s)?
2. สถาปัตยกรรมระบบ: Control Plane vs Worker Nodes
3. วัตถุพื้นฐานใน K8s: Pods, Deployments, Services
4. การเขียน Manifests ด้วยภาษา YAML
5. การใช้งานเครื่องมือ `kubectl` และ Local K8s (Minikube / K3d)
6. เปรียบเทียบ: Google Cloud Run vs Google Kubernetes Engine (GKE)
---

## ปัญหาเมื่อระบบมี Container นับร้อยตัว
* ถ้า Container พัง ใครเป็นคนสั่ง Restart ให้ใหม่?
* ถ้าคนเข้าใช้งานเพิ่มขึ้น ใครเป็นคนขยาย (Scale) จำนวน Container?
* การกระจาย Traffic (Load Balancing) ข้ามเซิร์ฟเวอร์หลายเครื่องทำอย่างไร?
* **Kubernetes (K8s):** คือระบบอัตโนมัติสำหรับจัดการ ดูแล สเกล และซ่อมแซม Containerized Applications ระดับ Production
---

## สถาปัตยกรรมของ Kubernetes
```text
[Control Plane (Master)]
  ├── API Server (จุดรับคำสั่ง kubectl)
  ├── Etcd (ฐานข้อมูลเก็บสถานะคลัสเตอร์)
  ├── Scheduler (เลือกโหนดให้ Pod ลงไปรัน)
  └── Controller Manager (รักษาสถานะให้ตรงกับที่ต้องการ)
        │
        ▼ (สื่อสารไปยังเครื่องแม่ข่าย)
[Worker Nodes]
  ├── Kubelet (เอเจนต์คอยคุมคอนเทนเนอร์บนโหนด)
  ├── Kube-proxy (จัดการระบบเครือข่าย)
  └── Container Runtime (เช่น containerd)
        └── [ Pod: Container A + Container B ]
```
---

## วัตถุพื้นฐานที่ต้องรู้จัก
* **Pod:** หน่วยย่อยที่สุดใน K8s (เป็นที่อยู่ของ 1 หรือมากกว่า 1 คอนเทนเนอร์ที่ใช้เน็ตเวิร์กร่วมกัน)
* **Deployment:** ตัวควบคุมการอัปเดตและจำนวนสำเนา (Replicas) ของ Pods (เช่น สั่งให้รัน 3 สำเนาเสมอ ถ้า Pod ไหนตาย ให้สร้างใหม่ทันที)
* **Service:** ตัวแทนทางเครือข่ายและ Load Balancer ที่มี IP และ DNS ถาวร เพื่อให้ผู้ใช้ภายนอกเข้าถึงกลุ่ม Pods ได้