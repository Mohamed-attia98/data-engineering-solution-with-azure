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
## Project Life Cycle
![architecture](https://github.com/Mohamed-attia98/data-engineering-solution-with-azure/blob/main/life%20cycle.png)
 ## Technology Stack:
- __Azure Data Factory (ADF)__: For orchestrating data movement and transformation.
- __Azure Data Lake Storage (ADLS)__:For storing raw and processed data.
- __Azure Databricks__: For data transformation and processing.
- __Azure Synapse Analytics__: For data warehousing and SQL-based analytics.
- __Azure Key Vault__: For securely managing credentials and secrets.
- __SQL Server (On-Premises)__: Source of customer and sales data.
## Setup Instructions
## Prerequisites
- An Azure account with sufficient credits.
- Access to an on-premises SQL Server database.
## Step 1: Azure Environment Setup
1. **Create Resource Group**: Set up a new resource group in Azure.
2. **Provision Services**:
   - Create an Azure Data Factory instance.
   - Set up Azure Data Lake Storage containers for raw and processed data.
   - Set up an Azure Databricks workspace and Synapse Analytics workspace.
   - Configure Azure Key Vault for secret management.
### Step 2: Data Ingestion
1. **Set up SQL Server**: Install SQL Server and SQL Server Management Studio (SSMS). Restore the AdventureWorks database.
2. **Ingest Data with ADF**: Create pipelines in ADF to copy data from SQL Server to ADLS.

### Step 3: Data Transformation

1. **Mount Data Lake in Databricks**: Configure Databricks to access ADLS.
2. **Transform Data**: Use Databricks notebooks to clean and aggregate the data
### Step 4: Data Loading and Reporting
1. **Load Data into Synapse**: Set up a Synapse SQL pool and load the data for analysis.
### Step 5: Automation and Monitoring
1. **Schedule Pipelines**: Use ADF to schedule the data pipelines to run daily.
2. **Monitor Pipeline Runs**: Use the monitoring tools in ADF and Synapse to ensure successful pipeline execution.
### Step 6: Security and Governance
1. **Manage Access**: Set up role-based access control (RBAC) using Azure Active Directory.
### Step 7: End-to-End Testing
1. **Trigger and Test Pipelines**: Insert new records into the SQL database and verify that the entire pipeline runs successfully.




