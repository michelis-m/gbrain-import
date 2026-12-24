---
type: note
title: 'Qalzy Ops, Billing & Engineering Alerts: GCP Vertex AI £79 Anomaly, Portless #3810 & #3795, Missing iOS 2.3.4 dSYM, MongoDB Slow Query & Meta Billing'
date: '2026-12-24'
---

# Qalzy Ops, Billing & Engineering Alerts: GCP Vertex AI £79 Anomaly, Portless #3810 & #3795, Missing iOS 2.3.4 dSYM, MongoDB Slow Query & Meta Billing

**Date:** 2026-12-24  
**Related:** [[companies/qalzy]], [[companies/portless]], [[companies/google]], [[companies/mongodb]], [[people/michael-michelis]], [[people/kostas-koukoravas]]

## Key Updates

### 1. Google Cloud Billing Anomaly Alert — Vertex AI (£78.99 Spike)
- **Alert:** Early signal anomaly detected Dec 24, 2026 on **Vertex AI** in project **`Generative Language Client`** (`My Billing Account`).
- **Cost Impact:** **£78.99** estimated vs. **£0.00** expected.
- **Top Contributing SKUs:**
  - `Gemini 4 Neon Global Text Output - Online Predictions`: **£46.62**
  - `Gemini 4 Neon Global Image Input - Online Predictions`: **£28.49**
  - `Gemini 4 Neon Global Text Input - Online Predictions`: **£3.88**
- **Action Required:** Verify whether this spike is expected from new agent/app traffic or indicates an unintended high-volume loop.

### 2. [[companies/portless]] Logistics Escalations
- **Order `#3810` (Christopher Angelidis, Simpsonville, SC):** Francine from Portless Support updated at 00:17 EET that the fulfillment team submitted a formal trace to the last-mile carrier and is awaiting their reply. If there is still no movement by **December 29, 2026**, the order will qualify for review under Portless's **Lost in Transit** policy.
- **Order `#3795` (Hodei Perez luengo, Errenteria, SS, Spain):** [[people/michael-michelis]] escalated (cc [[people/kostas-koukoravas]]) at 12:36 EET for items `QZ-CHG-EU x1`, `QZ-01-WHT x1`, and `QZ-PL-01 x1` shipped Dec 8 (first-mile `4930211`, last-mile `89980000000280`), showing **0 local carrier scans after 16 days** while 11 of 12 sibling orders from the same window were delivered Dec 16 to 19. Portless Support confirmed ticket creation at 12:37 EET.

### 3. Engineering Alerts (Firebase Crashlytics & MongoDB Atlas)
- **Firebase Crashlytics Missing dSYM:** Detected missing dSYM for **iOS `com.qalzy.app` version `2.3.4 (5)`**, UUID **`177A1D68-310F-3459-9FC4-869FFEE9FA08`** (`nutrioscale-d5150`). Needs dSYM upload to symbolicate crash stack traces.
- **MongoDB Atlas Query Performance Report (`QalzyDB - Project 0`, 3-day window ending Dec 24 17:22 UTC):**
  - **`nutrioscale_db.foods` (`22987F6A...`)**: **2,484 ms avg time**, 443 executions, **8,210 docs examined:returned ratio** (severe scan/index inefficiency).
  - **`nutrioscale_db.diary_entries` (`8C3290B1...`)**: 146 ms avg, 17,969 executions, 77 ratio.
  - **`nutrioscale_db.capture_events` (`9C04A3D8...`)**: 6 ms avg, 97,256 executions, 62 ratio.
  - **`nutrioscale_db.diary_entries` (`231A9882...`)**: 6 ms avg, 155,949 executions, 1 ratio; (`52AD0326...`): 13 ms avg, 5,382 executions, 11 ratio.

### 4. Financial & Billing Summaries
- **Meta Ads Billing (`1351291616909846` — Qalzy - Latest):** Four $900 threshold cycles totaling **$3,600.00 USD** charged to Mastercard ending `6731` (plus $0.06 ad credit):
  - Dec 23 21:40 EET: `$900.00` (ref `YEVG7NWUB4`; $855.40 SPG CBO / $44.60 Christmas 2026)
  - Dec 24 03:43 EET: `$899.94` (ref `CPSJ8NWUB4`; $840.97 SPG CBO / $58.97 Christmas 2026) + `$0.06` ad credit
  - Dec 24 15:27 EET: `$900.00` (ref `ERSJRLNUB4`; $838.71 SPG CBO / $61.29 Christmas 2026)
  - Dec 24 21:00 EET: `$900.00` (ref `MPA89MJUB4`; $813.51 SPG CBO / $86.49 Christmas 2026)
- **Revolut Business (`QALZY LTD`):** Daily outbound transfer summary (02:06 EET) recorded **1 completed outbound transfer of £274.49**, 0 failed transfers.
- **Semrush Position Tracking (`qalzy.com`):** Weekly report received Dec 23 21:44 EET (email body encountered a rendering error).
