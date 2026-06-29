# Databricks Workspace Setup

This guide explains how to configure and run the **Shield-SJ – Intelligent Financial Fraud Detection** solution on the Databricks Lakehouse Platform.

The project follows the **Medallion Architecture (Bronze → Silver → Gold)** and integrates Machine Learning, OCR, AI-powered analytics, and automated fraud alerting.

---

# Overview

The solution consists of the following components:

| Component                | Purpose                                                                         |
| ------------------------ | ------------------------------------------------------------------------------- |
| Fraud Detection Pipeline | End-to-end ETL, feature engineering, model training, prediction, and validation |
| AI/BI Dashboard          | Interactive fraud analytics and business insights                               |
| Genie Space              | Natural language querying over fraud datasets                                   |
| Mosaic AI Agent          | AI-powered fraud investigation assistant                                        |
| Model Serving Endpoint   | Optional REST endpoint for external integrations                                |
| Email Notifications      | Automated alerts for high-risk fraud events                                     |

---

# Prerequisites

Before running the project, ensure the following resources are available:

* Databricks Workspace
* Unity Catalog enabled
* Serverless Compute
* SQL Warehouse
* Permission to create schemas and tables
* MLflow Model Registry access

---

# Repository Structure

```text
Shield-SJ-Intelligent-Financial-Fraud-Detection/

README.md

docs/
    databricks_setup.md

notebooks/
    shield_sj_fraud_detection_pipeline.ipynb
    agent_shield_sj_fraud_detection.ipynb

screenshots/

architecture/
```

---

# Solution Components

## 1. Fraud Detection Pipeline

The pipeline is implemented as a Databricks Workflow and executes a complete fraud detection lifecycle.

### Pipeline Stages

| Stage             | Description                                       |
| ----------------- | ------------------------------------------------- |
| Environment Setup | Install dependencies and initialize configuration |
| Bronze Layer      | Ingest raw financial transactions                 |
| Silver Layer      | Clean, validate, and standardize the data         |
| Gold Layer        | Generate machine learning features                |
| Model Training    | Train and register an XGBoost model               |
| Batch Prediction  | Score transactions for fraud probability          |
| Fraud Alerts      | Identify high-risk transactions                   |
| OCR Verification  | Scan receipts and cheques for suspicious activity |
| Validation        | Perform data quality checks                       |

---

## Pipeline Workflow

```text
Raw Transactions
        │
        ▼
Bronze Layer
        │
        ▼
Silver Layer
        │
        ▼
Gold Feature Engineering
        │
        ▼
XGBoost Model
        │
 ┌──────┼─────────┐
 ▼      ▼         ▼
Predictions Alerts OCR Review
        │
        ▼
Dashboard • Genie • AI Agent
```

---

# Unity Catalog Structure

The project stores all datasets within a dedicated catalog and schema.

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

# Pipeline Outputs

| Table                | Description                           |
| -------------------- | ------------------------------------- |
| bronze_transactions  | Raw ingested transactions             |
| silver_transactions  | Cleaned and standardized transactions |
| gold_features        | Machine learning feature set          |
| fraud_predictions    | Fraud prediction scores               |
| fraud_alerts         | High-risk fraud cases                 |
| scanned_fraud_review | OCR verification results              |

---

# AI Components

## AI/BI Dashboard

Provides interactive dashboards for:

* Fraud overview
* Fraud trends
* Geographic analysis
* High-risk transactions
* Model performance

---

## Genie Space

Genie enables users to ask questions using natural language instead of SQL.

Example queries:

* How many transactions were detected as fraud?
* Show the highest-risk transactions.
* Which merchant category has the highest fraud rate?
* Show cross-border fraud transactions.

---

## Mosaic AI Customer Service Agent

The AI agent assists fraud analysts by providing:

* Transaction lookup
* Customer transaction history
* Fraud alert verification
* OCR review results
* System health summary

---

## Model Serving Endpoint

The trained MLflow model can optionally be deployed as a REST endpoint for external integrations.

Typical use cases include:

* Customer support applications
* External fraud detection APIs
* Real-time scoring services

---

# Running the Project

## Step 1

Import the notebooks into your Databricks workspace.

---

## Step 2

Configure the required:

* Unity Catalog
* Schema
* SQL Warehouse
* Serverless Compute

---

## Step 3

Execute the fraud detection pipeline.

The workflow performs:

* Data ingestion
* Data transformation
* Feature engineering
* Model training
* Batch prediction
* OCR verification
* Validation

---

## Step 4

Verify that the generated Delta tables contain data.

Expected outputs include:

* Bronze transactions
* Silver transactions
* Gold features
* Fraud predictions
* Fraud alerts
* OCR review results

---

## Step 5

Open the AI/BI Dashboard to explore fraud analytics.

---

## Step 6

Use Genie Space to query the fraud datasets using natural language.

---

## Step 7

Use the Mosaic AI Agent to investigate fraud cases interactively.

---

# Validation

After the pipeline completes successfully, verify:

* All Delta tables have been created.
* MLflow model registration completed successfully.
* Fraud predictions were generated.
* Fraud alerts were created.
* OCR verification completed.
* Dashboard visualizations display data.

---

# End-to-End Data Flow

```text
Financial Transactions
          │
          ▼
 Bronze Layer
          │
          ▼
 Silver Layer
          │
          ▼
 Gold Layer
          │
          ▼
 XGBoost Model
          │
 ┌────────┼─────────┐
 ▼        ▼         ▼
Predictions Alerts OCR Review
          │
          ▼
 AI/BI Dashboard
          │
 ├──────────────┐
 ▼              ▼
Genie Space   Mosaic AI Agent
```

---

# Troubleshooting

| Issue                    | Resolution                                                             |
| ------------------------ | ---------------------------------------------------------------------- |
| Pipeline execution fails | Verify Serverless Compute is available and dependencies are installed. |
| Dashboard shows no data  | Execute the pipeline successfully before opening the dashboard.        |
| Model not found          | Confirm the MLflow training step completed successfully.               |
| Genie returns no results | Ensure the prediction tables contain data.                             |
| OCR stage fails          | Verify Tesseract OCR dependencies are installed.                       |

---

# Additional Documentation

For more information, refer to:

* **README.md** – Project overview
* **architecture.md** – End-to-end solution architecture
* **pipeline.md** – Fraud detection pipeline workflow
* **ai_components.md** – AI features and capabilities
* **troubleshooting.md** – Common issues and resolutions
