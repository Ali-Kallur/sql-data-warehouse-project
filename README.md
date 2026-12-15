# SQL Data Warehouse Project
I built a modern data warehouse using SQL Server, covering the full process from ETL to analytics. I designed data models to organize and transform data, developed ETL workflows to load it into the warehouse, and created a foundation for reliable reporting and analysis. This project highlights my practical experience with SQL Server, data engineering, and turning raw data into useful insights.

🏗️ Data Architecture
The data architecture for this project follows Medallion Architecture Bronze, Silver, and Gold layers: Data Architecture
<img width="1544" height="912" alt="data_architecture" src="https://github.com/user-attachments/assets/1122d8c5-f96b-4629-9edb-6ac058f82191" />
Bronze Layer: Stores raw data as-is from the source systems. Data is ingested from CSV Files into SQL Server Database.
Silver Layer: This layer includes data cleansing, standardization, and normalization processes to prepare data for analysis.
Gold Layer: Houses business-ready data modeled into a star schema required for reporting and analytics.



📖 Project Overview
In this project, you:
            1.Design the architecture: a modern data warehouse with three layers, bronze, silver and gold
            2.Build the ETL pipelines: load the source files and move the data through the layers.
            3.Model the data: facts and dimensions, ready for reports.
            4.Analyze it: answer business questions with SQL.
