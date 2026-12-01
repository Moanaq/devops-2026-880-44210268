# Week 13: Centralized Logging & Distributed Tracing (Observability Deep-Dive)

> **วิชา 03659331-66 การพัฒนา การผสาน และการส่งมอบซอฟต์แวร์แบบต่อเนื่อง (DevOps & CI/CD)**  
> **ภาควิชาวิทยาการคอมพิวเตอร์และสารสนเทศ คณะวิทยาศาสตร์ ศรีราชา มหาวิทยาลัยเกษตรศาสตร์**

---

## 1. Learning Objectives (วัตถุประสงค์การเรียนรู้)
เมื่อนิสิตศึกษาเนื้อหาประจำสัปดาห์นี้แล้ว จะสามารถ:
1. **วิเคราะห์ข้อจำกัดของ Unstructured Text Logs** และเปลี่ยนผ่านสู่มาตรฐาน **Structured JSON Logging**
2. **เข้าใจสถาปัตยกรรมของ Centralized Logging Pipeline:** Log Generator -> Log Shipper/Agent -> Central Storage (Google Cloud Logging / Grafana Loki) -> Visualization
3. **เข้าใจหลักการของ Distributed Tracing:** Spans, Root Span, Trace Context Propagation (W3C `traceparent`) ข้ามขอบเขตของ Microservices
4. **นำมาตรฐาน OpenTelemetry (OTel)** มาใช้ในการ Instrument โค้ดเพื่อเก็บข้อมูล Telemetry
5. **สร้างระบบ Correlation ระหว่าง Logs และ Traces:** การแนบ `trace_id` ลงใน Log ทุกบรรทัดเพื่อคลิกข้ามไปดูจังหวะที่ระบบช้าได้ทันที

---

## 2. Unstructured vs Structured Logging

ในระบบดั้งเดิม นักพัฒนามักใช้คำสั่ง `print()` แบบข้อความธรรมดา:

```text
[ไม่ผ่าน] Unstructured Log (ยากต่อการค้นหาและวิเคราะห์):
2026-11-27 10:15:20 ERROR User 104 failed to checkout with payment gateway timeout

• ปัญหา: คอมพิวเตอร์ไม่เข้าใจความหมาย ถ้าจะกรองต้องเขียน Regex ซับซ้อนและกิน CPU สูง
-------------------------------------------------------------------------------------
[ผ่าน] Structured JSON Log (มาตรฐานสากลระดับ Production):
{
  "timestamp": "2026-11-27T10:15:20.123Z",
  "level": "ERROR",
  "service": "order-service",
  "environment": "production",
  "trace_id": "4bf92f3577b34da6a3ce929d0e0e4736",
  "span_id": "00f067aa0ba902b7",
  "user_id": 104,
  "action": "checkout",
  "error": "PaymentGatewayTimeout",
  "message": "Payment processing timed out after 5000ms"
}

• ข้อดี: ระบบค้นหา (Cloud Logging/Loki) สามารถ Index คีย์ `user_id` หรือ `trace_id` ได้ทันที
```

---

## 3. ทำไมต้องมี Distributed Tracing?

ในยุคของ Microservices คำขอ 1 ครั้งจากผู้ใช้อาจวิ่งผ่านบริการย่อยนับสิบตัว:

```text
  [ Client ] ──(1)──> [ API Gateway ] ──(2)──> [ Order Service ] ──(3)──> [ Payment Service ]
                                                      │                               │
                                                     (4)                             (5)
                                                      ▼                               ▼
                                               [ PostgreSQL ]                 [ 3rd Party Bank ]
```

* หากระบบตอบสนองช้าไป 8 วินาที: **บริการไหนเป็นตัวการ?**
* **Distributed Tracing** จะสร้าง **Trace ID** ตัวเดียวที่ส่งต่อข้ามทุก Services ผ่าน HTTP Header (`traceparent`) และบันทึกเวลาที่ใช้ในแต่ละช่วง (Span) ในรูปแบบ Waterfall Chart ทำให้เห็นคอขวดได้ในพริบตา!

---

## 4. ตัวอย่างการเขียน Structured Logger ใน Python (FastAPI)

```python
import logging
import json
import uuid
from fastapi import FastAPI, Request

class JSONFormatter(logging.Formatter):
    def format(self, record):
        log_record = {
            "timestamp": self.formatTime(record),
            "level": record.levelname,
            "message": record.getMessage(),
            "logger": record.name,
            "request_id": getattr(record, "request_id", None)
        }
        return json.dumps(log_record)

# ติดตั้ง Custom Formatter
logger = logging.getLogger("api_logger")
handler = logging.StreamHandler()
handler.setFormatter(JSONFormatter())
logger.addHandler(handler)
logger.setLevel(logging.INFO)

app = FastAPI()

@app.middleware("http")
async def add_correlation_id(request: Request, call_next):
    # ดึง Request ID จาก Header หรือสร้างใหม่
    request_id = request.headers.get("X-Request-ID", str(uuid.uuid4()))
    request.state.request_id = request_id
    
    logger.info("Incoming request", extra={"request_id": request_id})
    response = await call_next(request)
    response.headers["X-Request-ID"] = request_id
    return response
```

---

## 5. Review Questions (คำถามทบทวนประจำสัปดาห์)
1. เมื่อเกิดข้อผิดพลาดระดับ Production ทำไมการมี `trace_id` กำกับอยู่ในไฟล์ Log จึงช่วยลดเวลา MTTR (Mean Time to Restore) ของวิศวกรได้อย่างมหาศาล?
2. กฎบัตร W3C Trace Context มีความสำคัญอย่างไรในการส่งข้อมูลข้าม Microservices ที่พัฒนาด้วยภาษาโปรแกรมต่างกัน (เช่น Go คุยกับ Python)?
3. การตั้ง Log Level เช่น `DEBUG` ในสภาพแวดล้อม Production ก่อให้เกิดผลกระทบเชิงลบด้านใดบ้างต่อระบบและค่าใช้จ่ายคลาวด์?
