# 🚗 Car Sales Data Engineering Pipeline (Azure End-to-End)

## 📌 Project Overview
This project demonstrates an end-to-end data engineering solution built using Azure services.  
The pipeline ingests raw data from external sources, processes it through multiple layers, and transforms it into a structured format for analytics using a star schema.

![Architecture Diagram](car_project_1.drawio.png)

The architecture follows the **Medallion Architecture (Bronze, Silver, Gold)** pattern.

![datalake](image.png)

## 🏗️ Architecture

- **Source**: GitHub CSV files  
- **Ingestion**: Azure Data Factory → Azure SQL Database  
- **Storage**: Azure Data Lake Gen2  
- **Processing**: SQL (Stored Procedures)  
- **Output**: Star Schema (Fact + Dimension tables)

---


## 🧱 Data Architecture (Medallion)

### 🔹 Bronze Layer (Raw Data)
- Raw data ingested from GitHub CSV files
- Stored in ADLS Gen2 without transformation

### 🔹 Silver Layer (Cleaned Data)
- Data cleaned and transformed
- Derived columns:
  - Model Category (from Model_ID)
  - Revenue per Unit (Revenue / Units_Sold)

### 🔹 Gold Layer (Star Schema)
- Fact and Dimension tables created:
  - `fact_sales`
  - `dim_model`
  - `dim_branch`
  - `dim_dealer`
  - `dim_date`

## 🔄 Data Pipeline

### 📌 Pipeline Overview
- Built using Azure Data Factory
- Orchestrates full ETL workflow

### Main Pipeline Flow:
1. Load dimension tables
2. Clear fact table
3. Load fact table

## ⚙️ Key Features

- ✅ End-to-end Azure data pipeline
- ✅ Medallion Architecture implementation
- ✅ Incremental data loading using watermark table
- ✅ Star schema design for analytics
- ✅ Stored procedures for transformations
- ✅ Data quality handling (duplicate prevention)
- ✅ Automated orchestration using ADF pipelines

### Dimension Tables:
- `dim_model`
- `dim_branch`
- `dim_dealer`
- `dim_date`

### Fact Table:
- `fact_sales`

## 🛠️ Technologies Used

- Azure Data Factory (ADF)
- Azure SQL Database
- Azure Data Lake Gen2 (ADLS)
- SQL (Stored Procedures)
- GitHub (Data Source)