**Hybrid Data Ingestion Pipeline Using Azure Data Factory**
**Overview**

This project demonstrates an end-to-end data ingestion solution using Azure Data Factory to extract data from MongoDB, on-prem SQL Server, and REST APIs. The design supports secure, scalable, and automated data movement into Azure Data Lake Storage (ADLS) for analytics and downstream processing.

**Key Features**

Hybrid data ingestion (cloud + on-prem)

Data extraction from MongoDB Atlas, SQL Server, and APIs

Parameterized and metadata-driven pipelines

**Incremental load using watermark logic**

Secure integration using Azure Key Vault and Self-Hosted IR

Data stored in ADLS in Parquet or CSV format

Supports CI/CD and version control

Architecture Components

Azure Data Factory

Self-Hosted Integration Runtime (for on-prem SQL)

Azure Data Lake Storage Gen2

Azure Key Vault

REST API linked service

Optional: Azure Synapse or SQL Database
