# Week 12: Observability: Metrics with Prometheus & Grafana

> **วิชา 03659331-66 การพัฒนา การผสาน และการส่งมอบซอฟต์แวร์แบบต่อเนื่อง (DevOps & CI/CD)**  
> **ภาควิชาวิทยาการคอมพิวเตอร์และสารสนเทศ คณะวิทยาศาสตร์ ศรีราชา มหาวิทยาลัยเกษตรศาสตร์**

---

## 1. Learning Objectives (วัตถุประสงค์การเรียนรู้)
เมื่อนิสิตศึกษาเนื้อหาประจำสัปดาห์นี้แล้ว จะสามารถ:
1. **แยกแยะความแตกต่างระหว่าง Monitoring (การเฝ้าระวัง) และ Observability (การสังเกตการณ์ระบบ)** ผ่าน 3 เสาหลัก (Metrics, Logs, Traces)
2. **เข้าใจกลไกการเก็บข้อมูลของ Prometheus (Pull-based Scraper):** การทำงานของ Target Scrape, Time-Series Database (TSDB) และ Exporters
3. **จำแนกประเภทของ Prometheus Metrics:** Counter, Gauge, Histogram, และ Summary
4. **ประยุกต์ใช้ระเบียบวิธีวัดผลระดับโลก:** **USE Method** (สำหรับทรัพยากรฮาร์ดแวร์) และ **RED Method** (สำหรับ Microservices/Web API)
5. **เขียนคำสั่ง PromQL พื้นฐาน** (`rate()`, `sum by()`, `histogram_quantile()`) เพื่อวิเคราะห์ปัญหาและสร้าง Dashboard ใน Grafana

---

## 2. Monitoring vs Observability

```text
  Monitoring (แบบดั้งเดิม - รู้ว่าเกิดอะไรขึ้น):
  • "ระบบกำลังบอกเราว่า: Server CPU พุ่ง 95% หรือ API พัง (HTTP 500)!"
  • เป็นเชิงรับ (Reactive) และตอบคำถามได้เฉพาะสิ่งที่เรารู้อยู่แล้ว (Known-Unknowns)

  Observability (ยุค DevOps - เข้าใจว่าทำไมถึงเกิด):
  • "ทำไมคำสั่งซื้อของผู้ใช้กลุ่ม A ในช่วงเวลานี้ถึงช้าผิดปกติ?"
  • เป็นการอนุมานสถานะภายในของระบบผ่านข้อมูล Output 3 ชนิด (The Three Pillars):
      1. Metrics: ตัวเลขเชิงสถิติตามเวลา (Numeric Time-Series Data)
      2. Logs: บันทึกเหตุการณ์ที่เกิดขึ้นทีละบรรทัด (Event-driven Text)
      3. Traces: การติดตามเส้นทางการวิ่งของ Request ข้าม Microservices
```

---

## 3. สถาปัตยกรรมของ Prometheus & Grafana

Prometheus ใช้โมเดลแบบ **Pull Model (Scraping)** ซึ่งเป็นเอกลักษณ์สำคัญ:

```text
  +─────────────────────────────────────────────────────────────────────────────+
  |                             PROMETHEUS SERVER                               |
  |                                                                             |
  |   Retrieval (Scraper) ──(ดึงข้อมูลทุก 15s)──> [ Target: /metrics endpoint ] |
  |           │                                                                 |
  |           ▼                                                                 |
  |   TSDB (Time-Series Database บน Disk)                                       |
  |           │                                                                 |
  |           ▼                                                                 |
  |      PromQL Engine ──(แจ้งเตือน)──> [ Alertmanager ] ──> Slack / PagerDuty  |
  +─────────────────────────────────────────────────────────────────────────────+
              ▲
              │ PromQL Queries
  +───────────────────────+
  |    GRAFANA DASHBOARD  | (หน้าจอแสดงผลกราฟสวยงาม, กรองตามเวลา)
  +───────────────────────+
```

---

## 4. ชนิดของ Metrics ใน Prometheus

```text
1. Counter (ตัวนับที่เพิ่มขึ้นเรื่อยๆ ห้ามลดลง เว้นแต่ระบบรีสตาร์ต):
   • เช่น: http_requests_total (นับจำนวนคำขอที่เข้ามา)
   • ต้องใช้ร่วมกับ rate() หรือ irate() เพื่อหาความเร็วต่อวินาทีเสมอ!

2. Gauge (ค่าที่ขึ้นๆ ลงๆ ได้ตลอดเวลา):
   • เช่น: node_memory_usage_bytes, active_db_connections

3. Histogram (การแจกแจงความถี่เป็นช่องๆ หรือ Buckets):
   • เช่น: http_request_duration_seconds_bucket (เวลาที่ใช้ตอบสนอง)
   • ใช้คำนวณ Percentile เช่น p95, p99 ได้อย่างแม่นยำ

4. Summary (คล้าย Histogram แต่คำนวณ Quantiles ฝั่ง Client)
```

---

## 5. ระเบียบวิธีวัดผล: USE Method vs RED Method

### 5.1 RED Method (สำหรับ Web APIs / Microservices)
คิดค้นโดย Tom Wilkie เพื่อติดตามประสบการณ์ของผู้ใช้งานโดยตรง:
* **R - Rate:** อัตราทราฟฟิกคำขอต่อวินาที (Requests per Second - RPS)
  ```promql
  sum(rate(http_requests_total[5m]))
  ```
* **E - Errors:** จำนวนคำขอที่เกิดข้อผิดพลาด (Failed Requests: HTTP 5xx)
  ```promql
  sum(rate(http_requests_total{status=~"5.."}[5m]))
  ```
* **D - Duration:** เวลาที่ใช้ในการประมวลผลคำขอ (Latency / Response Time)
  ```promql
  histogram_quantile(0.95, sum(rate(http_request_duration_seconds_bucket[5m])) by (le))
  ```

### 5.2 USE Method (สำหรับ Infrastructure / Hardware)
คิดค้นโดย Brendan Gregg เพื่อวิเคราะห์ปัญหาระบบคอขวด:
* **U - Utilization:** ทรัพยากรถูกใช้งานไปกี่เปอร์เซ็นต์ (เช่น CPU 80%)
* **S - Saturation:** มีงานรอคิวล้นหรือไม่ (Queue Length / Load Average)
* **E - Errors:** มีฮาร์ดแวร์หรือแพ็กเก็ต Network ตกหล่นหรือไม่ (Device Errors)

---

## 6. การสร้าง Expose Endpoint ใน FastAPI (`/metrics`)

```python
from fastapi import FastAPI
from prometheus_client import Counter, Histogram, make_asgi_app

app = FastAPI()

# 1. นิยาม Metric
REQUEST_COUNT = Counter("api_requests_total", "Total request count", ["method", "endpoint", "status"])
REQUEST_LATENCY = Histogram("api_request_duration_seconds", "Request latency")

# 2. ผูก Prometheus metrics route
metrics_app = make_asgi_app()
app.mount("/metrics", metrics_app)
```

---

## 7. Review Questions (คำถามทบทวนประจำสัปดาห์)
1. ทำไมเราจึงไม่ควรนำค่า Counter (เช่น `http_requests_total`) มาพลอตกราฟตรงๆ แต่ต้องครอบด้วยฟังก์ชัน `rate()` เสมอ?
2. ในการวิเคราะห์ Latency ของระบบ ทำไมการดูค่า **Percentile 95 (p95) หรือ Percentile 99 (p99)** ถึงสะท้อนปัญหาจริงของผู้ใช้ได้ดีกว่าค่าเฉลี่ย (Average)?
3. อธิบายข้อดีของโมเดล Pull (ที่ Prometheus เดินไปดึงข้อมูลเอง) เทียบกับโมเดล Push (ที่แอปยิงข้อมูลไปหาเซิร์ฟเวอร์)
