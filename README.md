# Taxi – Medallion Architecture

##  Overview
This project demonstrates an end-to-end **ELT (Extract, Load, Transform) data pipeline** built on **Azure Databricks**, following the **Medallion Architecture (Bronze, Silver, Gold)**.  
The pipeline ingests raw data, performs structured transformations using Apache Spark, and produces analytics-ready datasets optimized for downstream reporting and AI/ML use cases.

---

## Architecture
**Medallion Architecture Layers:**

- **Bronze Layer:** ReaL time Raw ingested data (as-is, immutable)
- **Silver Layer:** Cleaned, validated, and enriched data
- **Gold Layer:** Aggregated, business-ready datasets

**Cloud Stack:**
- Azure Databricks  
- Azure Data Factory  
- Azure Blob Storage  
- Delta Lake  
- Apache Spark  

---

##  Data Flow
1. Extract raw data from **Azure Blob Storage**
2. Load raw data into **Bronze layer** using Spark
3. Transform data in **Silver layer**:
   - Schema enforcement
   - Null handling and deduplication
   - Data type validation
4. Aggregate curated data in **Gold layer**
5. Store outputs as **Delta tables** for analytics and ML

---

##  Tech Stack
- **Big Data Processing:** Apache Spark, PySpark  
- **Cloud Platform:** Microsoft Azure  
- **Data Engineering:** Azure Databricks, Azure Data Factory  
- **Storage:** Azure Blob Storage  
- **Data Format:** Delta Lake  
- **Language:** Python (PySpark)  

---
## Key Features
- End-to-end **ELT pipeline** on Azure  
- Implementation of **Medallion Architecture**  
- **Delta Lake** for ACID transactions and schema evolution  
- Optimized Spark transformations for performance  
- Data quality checks in Silver layer  
- Analytics-ready datasets in Gold layer  

---

## Use Cases
- Business intelligence and reporting  
- Data analytics dashboards  
- Feature engineering for ML pipelines  
- Large-scale data processing  

---

## How to Run
1. Upload raw data to **Azure Blob Storage**
2. Configure **Azure Data Factory** to trigger Databricks notebooks
3. Execute notebooks in sequence:
   - Bronze → Silver → Gold
4. Query Gold layer Delta tables for analytics

---

## Learning Outcomes
- Hands-on experience with **ELT pipelines**
- Practical understanding of **Medallion Architecture**
- Working with **Azure Databricks and Delta Lake**
- Optimizing Spark jobs for large datasets
- Cloud data engineering best practices

---

## Data Quality & Reliability
- Schema validation
- Null and duplicate handling
- Partitioned Delta tables
- Fault-tolerant Spark execution

---
