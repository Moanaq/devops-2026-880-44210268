# Lab 13: Centralized Logging & Error Tracking (Windows Edition)
**วิชา 03659331-66 การพัฒนา การผสาน และการส่งมอบซอฟต์แวร์แบบต่อเนื่อง**

---

## วัตถุประสงค์
1. เข้าใจหลักการเขียน Structured Logging (JSON Logs) สำหรับ Containerized Apps แทนการพิมพ์ข้อความธรรมดา
2. ทดสอบรันและสังเกตการณ์ Log Streams ภายในเครื่อง Windows และบน Google Cloud Logging
3. สืบค้นและกรองข้อมูล Log ด้วย Google Cloud Logs Explorer (LogQL / Cloud Logging Query Language)
4. ตั้งค่า Alert Notification เพื่อแจ้งเตือนอัตโนมัติเมื่อเกิด HTTP 500 หรือ System Crash

---

## ข้อกำหนดการจัดเตรียม Repository สำหรับแล็บนี้
* **รูปแบบการใช้งาน: ทดสอบสคริปต์ในเครื่องร่วมกับ Cloud Run จาก Lab 08/09**
* **คำชี้แจง:** แล็บนี้มุ่งเน้นการทำความเข้าใจมาตรฐาน Structured JSON Logging นิสิตสร้างโฟลเดอร์ `logging-lab/` ในเครื่องเพื่อทดสอบการจัดรูปแบบ Log Record และนำ Cloud Run Service ประจำตัวที่สร้างไว้ใน Lab 08/09 มาใช้จำลอง Error Requests เพื่อฝึกสืบค้นและตั้ง Alert บน Google Cloud Logs Explorer

---

## ขั้นตอนการปฏิบัติการ

### 1. การเขียน Structured Logging ใน Python บน Windows
สร้างโฟลเดอร์สำหรับทำแล็บและทดสอบบน PowerShell:
```powershell
mkdir logging-lab
cd logging-lab
python -m venv .venv
.venv\Scripts\Activate.ps1
code .
```

สร้างไฟล์ `logger_demo.py`:
```python
import logging
import json
import sys
from datetime import datetime

class JsonFormatter(logging.Formatter):
    """แปลง Log Record ของ Python ให้อยู่ในรูป JSON ที่ Cloud Logging เข้าใจได้ทันที"""
    def format(self, record):
        log_payload = {
            "severity": record.levelname,
            "message": record.getMessage(),
            "logger": record.name,
            "timestamp": datetime.utcnow().isoformat() + "Z",
            "component": "order-service",
            "environment": "production"
        }
        # หากมีข้อมูล exception ให้แนบ stack trace ไปด้วย
        if record.exc_info:
            log_payload["stack_trace"] = self.formatException(record.exc_info)
        return json.dumps(log_payload, ensure_ascii=False)

# กำหนดให้พ่น Log ออก stdout เพื่อให้ Docker/Cloud Run ดักจับได้โดยอัตโนมัติ
handler = logging.StreamHandler(sys.stdout)
handler.setFormatter(JsonFormatter())

logger = logging.getLogger("devops-app")
logger.setLevel(logging.INFO)

if __name__ == "__main__":
    logger.info("Application starting on Windows workstation...")
    logger.info("Database connection established successfully")
    
    try:
        # จำลองการเกิด Exception
        result = 10 / 0
    except ZeroDivisionError:
        logger.error("Calculation failed: attempted division by zero", exc_info=True)
```

ทดสอบรันใน PowerShell:
```powershell
python logger_demo.py
```
* สังเกตผลลัพธ์จะเป็น JSON 1 บรรทัดต่อ 1 เหตุการณ์ ซึ่งมีโครงสร้างชัดเจน พร้อมสำหรับการจัดทำดัชนี (Indexing) และการค้นหา

---

### 2. สืบค้น Log บน Google Cloud Logs Explorer
เมื่อเรา Deploy Service ขึ้นสู่ Google Cloud Run (จาก Lab 08 หรือ Lab 09):

1. เปิดเว็บเบราว์เซอร์ไปที่ **Google Cloud Console -> Navigation menu -> Logging -> Logs Explorer**
2. เลือก Resource Scope: ให้เลือกโปรเจกต์ของตนเอง
3. ในช่อง **Query Box** ทดลองเขียนเงื่อนไขสืบค้น:
   ```text
   resource.type="cloud_run_revision"
   severity >= ERROR
   ```
4. คลิกปุ่ม **Run query**
5. **ทดสอบยิง Request ผิดพลาดเข้าสู่ Cloud Run จาก PowerShell:**
   ```powershell
   $SERVICE_URL = (gcloud run services describe sample-api --platform managed --region asia-southeast1 --format 'value(status.url)')

   # จำลองการยิง path ที่ไม่มีอยู่จริงหรือทำให้เกิด Error 500
   Invoke-RestMethod "$SERVICE_URL/non-existent-endpoint" -SkipHttpErrorCheck
   ```
6. กลับมาที่หน้า Logs Explorer คลิกปุ่ม **Stream logs (มุมขวาบน)** จะเห็น Log วิ่งขึ้นมาแบบ Real-time ทันที

---

### 3. การสร้าง Alerting Policy จากเงื่อนไข Log
1. ในหน้า Logs Explorer หลังจาก Query ข้อผิดพลาดที่ต้องการเจอแล้ว ให้คลิกปุ่ม **Create alert** (ที่แถบด้านบน)
2. **Alert Policy Name:** ตั้งชื่อ เช่น `High Severity Error Alert`
3. **Log filter criteria:** กำหนดเงื่อนไข เช่น:
   ```text
   resource.type="cloud_run_revision"
   severity="ERROR"
   ```
4. **Time between notifications:** กำหนดเป็น `5 min` (แจ้งเตือนไม่เกิน 1 ครั้งทุก 5 นาที)
5. **Who should be notified:** เลือก Notification Channel เป็น Email ของตนเอง
6. คลิก **Save**

---

## งานที่ต้องส่ง (Submission)
ถ่ายภาพหน้าจอแสดง:
1. ผลลัพธ์การรัน `python logger_demo.py` ใน Windows Terminal ที่แสดง Log เป็นรูปแบบ JSON พร้อมฟิลด์ `severity`, `message`, และ `stack_trace`
2. หน้าจอ Google Cloud Logs Explorer ที่แสดง Error Log ที่เกิดจากการยิง Request จากเครื่อง Windows
