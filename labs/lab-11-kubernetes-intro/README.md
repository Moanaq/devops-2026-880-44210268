# Lab 11: Introduction to Kubernetes (K8s) (Windows Edition)
**วิชา 03659331-66 การพัฒนา การผสาน และการส่งมอบซอฟต์แวร์แบบต่อเนื่อง**

---

## วัตถุประสงค์
1. เข้าใจโครงสร้างและองค์ประกอบหลักของ Kubernetes (Node, Pod, Deployment, Service)
2. เปิดใช้งานและรัน Single-node Kubernetes Cluster บน Windows ผ่าน Docker Desktop (หรือ Minikube)
3. เขียนไฟล์ Kubernetes Manifests (`deployment.yaml` และ `service.yaml`)
4. สั่ง Deploy, ทำ Port Forwarding, และ Scale Pods ผ่านคำสั่ง `kubectl` ใน PowerShell

---

## ข้อกำหนดการจัดเตรียม Repository สำหรับแล็บนี้
* **รูปแบบการใช้งาน: สร้างโฟลเดอร์ Kubernetes Manifests (`k8s/`) ในเครื่อง**
* **คำชี้แจง:** แล็บนี้มุ่งเน้นการทำความเข้าใจสถาปัตยกรรมของ Container Orchestration นิสิตสร้างโฟลเดอร์ `k8s/` ในเครื่องเพื่อฝึกเขียนไฟล์ YAML Manifests (`deployment.yaml` และ `service.yaml`) ด้วยตนเอง และสั่ง Deploy ตรวจสอบสถานะ Pods ผ่านคำสั่ง `kubectl` บน Cluster ของ Docker Desktop

---

## ขั้นตอนการปฏิบัติการ

### 1. เปิดใช้งาน Kubernetes บน Windows

นิสิตสามารถเลือกได้ 2 วิธี โดยแนะนำวิธีที่ 1 สำหรับผู้ที่ติดตั้ง Docker Desktop อยู่แล้ว:

#### วิธีที่ 1: เปิดใช้งานผ่าน Docker Desktop (แนะนำ สะดวกที่สุด ไม่เปลืองพื้นที่เพิ่ม)
1. เปิดโปรแกรม **Docker Desktop** บน Windows
2. คลิกไอคอน **Settings (รูปฟันเฟือง)** ที่มุมขวาบน
3. เลือกแท็บเมนู **Kubernetes** ทางแถบซ้าย
4. ติ๊กเครื่องหมายถูกที่ช่อง **"Enable Kubernetes"**
5. คลิกปุ่ม **"Apply & restart"** แล้วรอระบบดาวน์โหลดประมาณ 2-3 นาที จนกระทั่งไอคอน Kubernetes ที่มุมล่างซ้ายเปลี่ยนเป็นสีเขียว (`Kubernetes running`)

#### วิธีที่ 2: ใช้ Minikube ร่วมกับ Docker Driver
หากต้องการใช้ Minikube ให้เปิด PowerShell แล้วรัน:
```powershell
winget install Kubernetes.minikube
winget install Kubernetes.kubectl
minikube start --driver=docker
```

#### ตรวจสอบการเชื่อมต่อ Cluster ใน PowerShell:
```powershell
kubectl cluster-info
kubectl get nodes
```
* **ผลลัพธ์ที่ถูกต้อง:** สถานะของ Node (เช่น `docker-desktop` หรือ `minikube`) ต้องแสดงสถานะ `Ready`

---

### 2. เขียน Kubernetes Manifests
สร้างโฟลเดอร์ `k8s/` และเปิดใน VS Code:
```powershell
mkdir k8s
cd k8s
code .
```

#### ไฟล์ `deployment.yaml`:
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: devops-app-deployment
  labels:
    app: devops-app
spec:
  replicas: 2
  selector:
    matchLabels:
      app: devops-app
  template:
    metadata:
      labels:
        app: devops-app
    spec:
      containers:
      - name: devops-app
        image: python:3.11-slim
        command: ["python", "-m", "http.server", "8080"]
        ports:
        - containerPort: 8080
        resources:
          limits:
            cpu: "200m"
            memory: "128Mi"
```

#### ไฟล์ `service.yaml`:
```yaml
apiVersion: v1
kind: Service
metadata:
  name: devops-app-service
spec:
  type: NodePort
  selector:
    app: devops-app
  ports:
    - protocol: TCP
      port: 80
      targetPort: 8080
      nodePort: 30080
```

---

### 3. Deploy และตรวจสอบสถานะบน Windows PowerShell

```powershell
# 1. สั่ง Apply ทั้งโฟลเดอร์ k8s
kubectl apply -f deployment.yaml
kubectl apply -f service.yaml

# 2. ตรวจสอบสถานะ Pods (รอจนกระทั่ง STATUS เป็น Running)
kubectl get pods

# 3. ตรวจสอบสถานะ Deployment และ Service
kubectl get deployments
kubectl get svc
```

---

### 4. ทดสอบเข้าถึงแอปพลิเคชันผ่าน Port Forwarding
เพื่อความสะดวกในการเข้าถึง Service ภายใน Cluster บน Windows ให้ใช้คำสั่ง `port-forward`:
```powershell
# แมปพอร์ต 8080 บน Windows เข้าพอร์ต 80 ของ Service
kubectl port-forward svc/devops-app-service 8080:80
```
*(คำสั่งนี้จะค้างสถานะ Forwarding ไว้ ให้เปิดแท็บ PowerShell ใหม่อีกแท็บเพื่อทดสอบ)*

ในแท็บ PowerShell ใหม่ ให้ทดสอบเรียกใช้งาน:
```powershell
Invoke-RestMethod http://localhost:8080

# หรือเปิดบนเว็บเบราว์เซอร์
Start-Process http://localhost:8080
```

---

### 5. ทดสอบการขยายระบบอัตโนมัติ (Horizontal Scaling)
ทดสอบสั่ง Scale เพิ่มจำนวน Replicas จาก 2 Pods เป็น 4 Pods:
```powershell
kubectl scale deployment devops-app-deployment --replicas=4

# สังเกตการณ์ Pods ใหม่ที่ถูกสร้างขึ้นในทันที
kubectl get pods -w
```
* สังเกตเห็น Pods จำนวน 4 ตัวขึ้นสถานะ `Running` พร้อมกระจายโหลดทำงานร่วมกัน

---

## งานที่ต้องส่ง (Submission)
ถ่ายภาพหน้าจอ Windows Terminal (PowerShell) แสดงผลลัพธ์:
1. `kubectl get pods` ที่แสดง Pods ทั้งหมด 4 ตัวมีสถานะ `Running`
2. `kubectl get svc` ที่แสดง `devops-app-service`
3. การเรียกทดสอบหน้าเว็บผ่าน `http://localhost:8080` บนเบราว์เซอร์หรือ PowerShell
