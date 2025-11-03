# USGS Earthquake Pipeline (N8N Automation)

## Overview
This project automates the retrieval, cleaning, and storage of live USGS earthquake data using **N8N**, an open-source workflow automation tool.

The workflow connects to the official USGS Earthquake API, processes the JSON response, converts it to CSV, and appends results into a growing dataset for visualization or analysis.

---

## Workflow Components

### 1️⃣ USGS HTTP Request
- **Method:** GET  
- **URL:** https://earthquake.usgs.gov/earthquakes/feed/v1.0/summary/all_hour.geojson  
- Fetches live earthquake feed data in GeoJSON format from USGS.

### 2️⃣ Flatten Features (JavaScript)
- Extracts nested JSON fields such as:
  - `magnitude`, `place`, `time`, `status`, and coordinates.
- Converts all fields into a flat table structure for easy CSV export.

### 3️⃣ To CSV (cleaned)
- Converts the flattened JSON into a clean CSV file (`cleaned.csv`).

### 4️⃣ To CSV (store)
- Converts and stores cumulative data in `data_store.csv` for historical tracking.

### 5️⃣ Write Nodes
- Writes both cleaned and accumulated CSVs to the output directory.

---

## Schedule / Automation
This workflow can be scheduled to run automatically:
- **Frequency:** Every 1 hour (recommended)
- **Cron Example:**
- *(Runs every hour on the hour using N8N’s Cron node)*

---

## Outputs
After successful execution, the following files are generated:
- ✅ `cleaned.csv` → latest run results  
- ✅ `data_store.csv` → accumulated dataset  
- ✅ `workflow.susgs_clean_snapshot.json` → exported workflow definition  

---

## Evidence of Execution
See `USGS_Workflow_Full_Report.docx` in this repository for screenshots of each node’s successful run and output proof.

---

## Author
**Kadir Hadi** 
