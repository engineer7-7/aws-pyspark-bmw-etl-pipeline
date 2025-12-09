# AWS PySpark BMW ETL Pipeline

This project implements a fully orchestrated **end-to-end ETL pipeline** using **AWS Glue (PySpark), Amazon S3, and the AWS Glue Data Catalog**.  
It processes raw BMW sales data, performs cleaning and feature transformations, computes aggregations, and produces optimized **Parquet datasets** for analytics and BI workloads.

---

##  Project Overview

This pipeline simulates a real-world cloud ETL workflow where:

- Raw data arrives in **Amazon S3 (raw zone)**
- A Glue Notebook (PySpark) reads and transforms the dataset
- Cleaned data is written to the **clean zone**
- Aggregated datasets (sales by model, sales by region, sales per year) are written to the **analytics zone**
- All files are stored in **columnar Parquet format**, optimized for analytical queries

This project demonstrates practical experience in:

- Cloud ETL engineering  
- Distributed data processing with PySpark  
- Data Lake architecture (raw → clean → analytics)  
- AWS Glue Data Catalog integration  
- Writing production-grade PySpark code  

---
