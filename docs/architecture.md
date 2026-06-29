# Solution Architecture

This document describes the overall architecture of the **Shield-SJ – Intelligent Financial Fraud Detection** platform.

The solution combines Data Engineering, Machine Learning, OCR, and Generative AI capabilities on the Databricks Lakehouse Platform to detect suspicious financial transactions and assist fraud analysts in investigating fraud cases.

---

# Business Problem

Financial institutions process millions of transactions every day. Traditional rule-based fraud detection systems often struggle to identify sophisticated fraud patterns while generating a high number of false positives.

The objective of this project is to build an intelligent fraud detection platform that:

* Detects potentially fraudulent transactions using Machine Learning.
* Identifies suspicious financial documents using OCR.
* Provides fraud analysts with AI-powered investigation tools.
* Enables business users to explore fraud data using natural language.
* Delivers actionable insights through interactive dashboards.

---

# Solution Overview

Shield-SJ implements an end-to-end fraud detection pipeline following the **Medallion Architecture (Bronze → Silver → Gold)**.

The platform processes financial transactions through multiple stages:

1. Data ingestion
2. Data cleansing
3. Feature engineering
4. Machine learning model training
5. Fraud prediction
6. OCR-based document verification
7. Fraud alert generation
8. Business intelligence and AI-powered analytics

The architecture is designed to separate raw data, cleaned data, machine learning features, and analytical outputs while maintaining scalability and governance.

---

# High-Level Architecture

```mermaid
flowchart TD

A[Financial Transactions]

B[Bronze Layer]

C[Silver Layer]

D[Gold Feature Engineering]

E[XGBoost Fraud Detection Model]

F[Fraud Predictions]

G[Fraud Alerts]

H[OCR Verification]

I[AI/BI Dashboard]

J[Genie Space]

K[Mosaic AI Customer Service Agent]

A --> B
B --> C
C --> D
D --> E

E --> F
E --> G
E --> H

F --> I
G --> I
H --> I

I --> J
I --> K
```

---

# Medallion Architecture

The project follows the Medallion Architecture to improve data quality and support reliable downstream analytics.

## Bronze Layer

The Bronze layer stores raw financial transactions exactly as they are ingested.

Responsibilities:

* Raw data ingestion
* Immutable storage
* Historical tracking
* Minimal transformations

---

## Silver Layer

The Silver layer prepares the data for analytics.

Responsibilities:

* Remove duplicate records
* Handle missing values
* Standardize columns
* Normalize timestamps
* Improve data quality

---

## Gold Layer

The Gold layer contains machine learning features engineered from the cleaned transaction data.

Examples include:

* Transaction amount categories
* Cross-border indicators
* Merchant risk features
* Time-based transaction patterns
* Customer transaction statistics

This layer serves as the primary input for model training and prediction.

---

# Machine Learning Architecture

The fraud detection model is built using **XGBoost**.

The training workflow includes:

```mermaid
flowchart LR

A[Gold Features]

B[Train/Test Split]

C[XGBoost Training]

D[Model Evaluation]

E[MLflow Tracking]

F[Unity Catalog Model Registry]

A --> B
B --> C
C --> D
D --> E
E --> F
```

The trained model is registered in Unity Catalog and reused for batch fraud prediction.

---

# OCR Architecture

The project includes an OCR pipeline for analysing uploaded receipts and cheque images.

The OCR workflow performs:

* Image preprocessing
* Text extraction
* Merchant identification
* Amount extraction
* Date extraction
* OCR confidence scoring
* Fraud discrepancy analysis
* Manual review recommendation

This capability complements transaction-level fraud detection by identifying suspicious supporting documents.

---

# AI Components

The solution includes multiple AI-powered services built on top of the fraud detection pipeline.

## AI/BI Dashboard

Provides business users with:

* Fraud overview
* Fraud trends
* Geographic analysis
* High-risk transactions
* Model performance metrics

---

## Genie Space

Genie enables users to interact with fraud data using natural language instead of SQL.

Example questions include:

* How many transactions were flagged as fraud?
* Show high-risk transactions.
* What is the fraud rate by merchant category?
* List cross-border fraud transactions.

---

## Mosaic AI Customer Service Agent

The Customer Service Agent helps fraud analysts investigate cases in real time.

Capabilities include:

* Transaction lookup
* Customer history
* Fraud alert verification
* OCR review
* System overview

---

# Data Flow

The complete data flow is illustrated below.

```mermaid
flowchart TD

A[Financial Transactions]

B[Bronze]

C[Silver]

D[Gold Features]

E[XGBoost Model]

F[Fraud Predictions]

G[Fraud Alerts]

H[OCR Review]

I[Dashboard]

J[Genie Space]

K[AI Agent]

A --> B
B --> C
C --> D
D --> E

E --> F
E --> G
E --> H

F --> I
G --> I
H --> I

I --> J
I --> K
```

---

# Unity Catalog Structure

The project stores all datasets and machine learning artifacts within Unity Catalog.

```text
<catalog_name>

└── shield_sj_fraud_detection

    ├── bronze_transactions

    ├── silver_transactions

    ├── gold_features

    ├── fraud_predictions

    ├── fraud_alerts

    ├── scanned_fraud_review

    └── shield_sj_fraud_detection_xgboost
```

---

# Technology Stack

| Category         | Technology                 |
| ---------------- | -------------------------- |
| Platform         | Databricks Lakehouse       |
| Data Processing  | Apache Spark, PySpark      |
| Storage          | Delta Lake                 |
| Machine Learning | XGBoost, Scikit-learn      |
| Model Management | MLflow                     |
| Governance       | Unity Catalog              |
| OCR              | Tesseract OCR, Pillow      |
| AI               | Mosaic AI, Genie Space     |
| Visualization    | Databricks AI/BI Dashboard |
| Compute          | Databricks Serverless      |

---

# Design Principles

The architecture was designed around the following principles:

* Modular data processing
* Layered Medallion Architecture
* Reusable machine learning pipeline
* Centralized governance with Unity Catalog
* Scalable batch processing
* AI-assisted fraud investigation
* Interactive business intelligence

---

# Scalability Considerations

The solution is designed to scale by:

* Leveraging distributed processing with Apache Spark.
* Storing data in Delta Lake tables.
* Registering models using MLflow.
* Separating data into Bronze, Silver, and Gold layers.
* Decoupling machine learning from visualization.
* Supporting future real-time streaming integration.

---

# Future Enhancements

Potential improvements include:

* Real-time fraud detection using Structured Streaming.
* Kafka-based event ingestion.
* Graph-based fraud detection.
* Explainable AI using SHAP values.
* Ensemble learning models.
* REST API integration for external systems.
* Automated model retraining pipelines.

---

# Related Documentation

* [Databricks Workspace Setup](databricks_setup.md)
* [Fraud Detection Pipeline](pipeline.md)
* [AI Components](ai_components.md)
* [Troubleshooting](troubleshooting.md)
