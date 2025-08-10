# 🖥 Automated Database and Server Health Monitoring System

## 📌 Overview
This project implements an **automated health monitoring system** for database servers, specifically tailored for banking environments where uptime and reliability are critical.  
The system automatically checks **server and database health** every 8 hours, generates visual reports, and sends alerts for anomalies, helping the DBA team proactively address issues before they impact operations.

---

## 🔍 Features
- **Automated Scheduling** (every 8 hours via `cron` or APScheduler).
- **Server Monitoring**:
  - CPU and RAM usage.
  - Filesystem usage.
  - System overload detection.
- **Database Monitoring**:
  - Oracle tablespace and FRA usage.
  - Backup success verification (via RMAN logs).
  - ORA-xxxx error detection in logs.
- **Reporting**:
  - Auto-generated HTML/PDF reports.
  - Visual bars, error highlights, and timestamps.
- **Alert System**:
  - Real-time alerts for critical thresholds (e.g., CPU > 90%).
  - Follow-up alerts if issues persist for 2 minutes.

---

## 🧠 Learning Objectives
- Understand the importance of **proactive system health checks** in critical environments.
- Learn how to monitor **server-side and database-side** metrics.
- Implement **automated scheduling** and reporting.
- Integrate **real-time alerts** with visual data representation.
- Reduce manual workload and improve reliability.

---

## ⚙️ Technology Stack
- **Python** (for monitoring scripts).
- **psutil** (server resource tracking).
- **Oracle RMAN** logs (backup verification).
- **Email Service** (SMTP for alerts and reports).
- **HTML/PDF Generation** (for visual reports).
- **cron / APScheduler** (task scheduling).

---

## ▶️ Run Instructions

### Prerequisites
1. **Python 3.x** installed.
2. Required Python packages:
   ```bash
   pip install psutil apscheduler pdfkit
   
3. Oracle DB connection and RMAN log access.
4. Email server credentials for SMTP.