# Azure Cost Anomaly Detection Dashboard  
### End-to-End Azure Cost Optimization & Anomaly Detection using Databricks, Delta Lake, and Power BI

---

## 🚀 Project Overview

This project provides a full Azure FinOps solution to monitor, analyze, and detect anomalies in cloud costs using:

- **Azure Databricks** → ETL, aggregations, rolling metrics  
- **Delta Lake** → ACID-compliant bronze/silver/gold cost tables  
- **PySpark** → 7-day rolling averages, std dev, Z-score anomaly detection  
- **Power BI** → Interactive dashboard for cost insights  

The dashboard enables engineering and finance teams to track daily cost, MTD cost, anomalies, regional/service trends, and rolling statistics.

---

## 🧱 Architecture Overview

```
Azure Cost Export / Log Analytics
                |
                v
        Azure Databricks (PySpark ETL)
   - Bronze: Raw cost data
   - Silver: Cleaned & normalized
   - Gold: Aggregated daily + rolling metrics
                |
                v
        Delta Lake (Gold Tables)
                |
                v
             Power BI
   - Daily Trends
   - MTD Trends
   - Rolling Avg
   - Anomalies (Z-Score)
```

---

## 📊 Power BI Dashboard Features

### 🎛 **Slicers**
- Service  
- Region  
- Date  

### 📈 **Visuals Included**
- **Daily Total Cost Trend**
- **Month-to-Date Cost Trend**
- **7-Day Rolling Average Trend**
- **Z-Score Anomaly Trend**
- **Anomaly summary card**
- **Table (date, service, region, z_score, is_anomaly)**

### 🧮 **KPIs**
- Total Cost  
- WoW Cost Change  
- 7-Day Rolling Avg  
- Rolling Standard Deviation  
- Total Anomalies  

Dashboard PDF included:  
📄 `Azure_Cost_Optimization_Dashboard.pdf`

---

## 🔢 Data Engineering Logic (Databricks + PySpark)

### ✔ Rolling Metrics
```python
from pyspark.sql.window import Window
import pyspark.sql.functions as F

w = Window.partitionBy("service","region").orderBy("date").rowsBetween(-6, 0)

df = df.withColumn("rolling_7_day_avg", F.avg("total_cost").over(w))
df = df.withColumn("rolling_7_day_stddev", F.stddev("total_cost").over(w))
```

### ✔ Z-Score Anomaly Detection
```python
df = df.withColumn(
    "z_score",
    (F.col("total_cost") - F.col("rolling_7_day_avg")) / F.col("rolling_7_day_stddev")
)

df = df.withColumn(
    "is_anomaly",
    F.when(F.col("z_score") > 3, 1).otherwise(0)
)
```

---

## 🗂 Repository Structure

```
├── Azure_Cost_Optimization_Dashboard.pdf      # Final Power BI dashboard
├── project still peding.pbix                  # Power BI source file
├── databricks_notebooks/                      # (optional) ETL + metric code
├── sql_queries/                               # (optional) SQL transformations
└── README.md
```

---

## 🧠 Key Concepts Demonstrated

- FinOps cost monitoring  
- Rolling window analytics  
- Anomaly detection with statistical Z-scores  
- Delta Lake Gold Layer design  
- Power BI KPI & trend visualization  
- End-to-end Azure Data Engineering workflow  

---

## ▶ How To Use This Project

### **1️⃣ Clone the Repository**
```bash
git clone https://github.com/<your-username>/azure-cost-anomaly-detection-dashboard.git
```

### **2️⃣ Open Databricks Notebooks**
Run ETL + create Gold tables.

### **3️⃣ Open Power BI (.pbix)**
Connect to your Databricks tables.

### **4️⃣ Refresh dashboard**

---

## 👨‍💻 Author
**Vijay**  
Azure / Data Engineering | FinOps Enthusiast  

---

## ⭐ If this project helped you, please give it a star!  
Your support motivates more learning projects.

