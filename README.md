# Azure Cost Anomaly Detection Dashboard

This project implements a practical workflow for tracking Azure cloud spending and identifying abnormal cost spikes using Databricks, Delta Lake, and Power BI.  
The goal is to build a simple, transparent process that finance and engineering teams can review without relying on complex ML models.

---

## 1. Project Summary

Cost data is ingested into Databricks, cleaned, standardized, and enriched with rolling metrics such as 7-day averages and standard deviations.  
A basic Z-score calculation is used to highlight days where cost behaviour deviates significantly from recent trends.

The curated output is consumed by Power BI to display daily and month-to-date trends, rolling averages, and anomaly points.

The focus is on clarity and reproducibility rather than automation or black-box modelling.

---

## 2. Architecture Overview

```
Azure Cost Export (CSV / API)
          |
          v
Bronze (Databricks)
- Raw ingestion

          |
          v
Silver (Databricks)
- Cleaning and standardisation
- Type corrections

          |
          v
Gold (Databricks)
- Rolling metrics
- Z-score anomaly logic

          |
          v
Power BI
- Daily and MTD trends
- Rolling averages
- Anomaly indicators
```

---

## 3. Data Engineering Logic

### a) Ingestion (Bronze)
- Load raw exports without modification.  
- Keep original structure for traceability.

### b) Standardisation (Silver)
- Normalize column names.  
- Convert date formats.  
- Clean up numeric fields.  
- Fix or remove inconsistent entries.

### c) Rolling Metrics (Gold)
Computed using PySpark window functions:
- 7-day rolling average  
- 7-day rolling standard deviation  
- Week-over-week comparison  
- Month-to-date running total  

### d) Anomaly Detection
Basic Z-score calculation:

```
z = (cost - rolling_avg) / rolling_stddev
```

Values outside an expected range are marked for review.

### e) Final Output (Gold Table)
Contains:
- date  
- service  
- region  
- total_cost  
- rolling metrics  
- z_score  
- anomaly_flag  

This table is the source for Power BI visuals.

---

## 4. Power BI Dashboard

The report includes:
- Daily total cost trend  
- Month-to-date trend  
- 7-day rolling average  
- Z-score trend  
- KPI cards  
- Slicers for service, region, and date  

Both `.pbix` and exported `.pdf` versions are included in this repository.

---

## 5. Repository Contents

| File | Description |
|------|-------------|
| `Azure_Cost_Optimization_Dashboard.pdf` | Exported Power BI dashboard |
| `Azure_Cost_Anomaly_Dashboard.pbix` | Power BI report |
| (Optional) Databricks notebooks | ETL logic |

---

## 6. How to Reproduce

1. Import raw cost data into Databricks.  
2. Create Bronze table through ingestion.  
3. Apply cleaning logic to produce Silver table.  
4. Compute rolling metrics and Z-scores for Gold table.  
5. Connect Power BI to Gold table via Databricks SQL endpoint.  
6. Refresh visuals.

---

## Author  
Vijay


