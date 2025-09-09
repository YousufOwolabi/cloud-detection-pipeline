# cloud-detection-pipeline
Cloud Security Detection Pipeline (AWS->ELK->Alerts)
# 🛡️ Cloud Detection Pipeline (Elastic Stack)

## 📌 Project Timeline

This repo is a continuous build log of my **Cloud Security Detection Pipeline project**.  
Each week I add new features, document progress, and push updates.

---

### ✅ Week 1 — Ingestion & Infrastructure
- Setup Elasticsearch + Kibana using Docker Compose.
- Created first index `cloudtrail`.
- Ingested sample CloudTrail event (`ConsoleLogin`).
- Verified logs appear in Kibana.

📂 Code: [week1-ingestion](./week1-ingestion)

---

### ✅ Week 2 — Detection Rules
- Added 4 detection rules in Kibana:
  - IAM Privilege Escalation
  - Root Login
  - Public S3 Bucket Creation
  - Suspicious Geo Login
- Ingested test events and triggered alerts.
- Documented with screenshots.

📂 Code: [week2-detections](./week2-detections)

---

### 🔜 Week 3 — Automation (Planned)
- Automate ingestion of CloudTrail logs via Python script.
- Automate rule creation using Kibana Detection Engine API.
- Push alerts to Slack via webhook.

📂 Code: [week3-automation](./week3-automation)

---

## 📸 Progress Screenshots
- [Week 1 Screenshot](./week1-ingestion/screenshots/setup.png)
- [Week 2 Screenshot](./week2-detections/screenshots/alerts.png)

---

## 🧑‍💻 Why This Repo?
This project shows my ability to:
- Architect security pipelines in Elastic.
- Write & test detection rules.
- Work iteratively (weekly updates).
- Document clearly for reproducibility.
