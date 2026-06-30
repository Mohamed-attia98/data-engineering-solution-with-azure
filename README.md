# data-engineering-solution-with-azure
## Overview
Designed an end-to-end Azure data pipeline that ingested data from SQL Server using Azure Data Factory, stored it in Azure Data Lake Storage, transformed and cleansed the data using Azure Databricks, and enabled analytics and reporting through Azure Synapse Analytics. 
## Solution Overview
- __Data Ingestion__:
  - Extract customer and sales data from an on-premises AdventureWorks Database.
  - Load the data into Azure Data Lake Storage (ADLS) using Azure Data Factory (ADF).
- __Data Transformation__:
  - Use Azure Databricks to clean and transform the data
- __Data Loading and Reporting__:
  - Load the transformed data into Azure Synapse Analytics. 
- __Automation__:
  - Schedule the pipeline to run daily, ensuring that the data and reports are always up-to-date.
## Project life cycle
![architecture](https://github.com/Mohamed-attia98/data-engineering-solution-with-azure/blob/main/life%20cycle.png)




