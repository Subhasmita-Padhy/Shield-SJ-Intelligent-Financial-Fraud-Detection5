<p align="center">
  <img src="assets/banner.png" alt="Shield-SJ Banner" width="100%">
</p>

<h1 align="center">🛡️ Shield-SJ | Intelligent Financial Fraud Detection</h1>

<p align="center">
An end-to-end Intelligent Financial Fraud Detection platform built on the Databricks Lakehouse Platform using PySpark, Delta Lake, XGBoost, MLflow, OCR, Mosaic AI, Genie Space, and AI/BI Dashboards.
</p>

<p align="center">

![Platform](https://img.shields.io/badge/Platform-Databricks-red)
![Language](https://img.shields.io/badge/Python-3.11-blue)
![Framework](https://img.shields.io/badge/PySpark-Data%20Engineering-orange)
![Storage](https://img.shields.io/badge/Delta%20Lake-Lakehouse-green)
![Machine Learning](https://img.shields.io/badge/XGBoost-Fraud%20Detection-success)
![MLflow](https://img.shields.io/badge/MLflow-Model%20Registry-blueviolet)
![License](https://img.shields.io/badge/License-MIT-lightgrey)

</p>

---

# 📖 Overview

Financial fraud continues to be one of the biggest challenges for banks and financial institutions. Traditional rule-based systems often fail to detect sophisticated fraud patterns while generating a large number of false positives.

**Shield-SJ** is an end-to-end Intelligent Financial Fraud Detection platform developed during the **Infosys Hackathon**, where our team successfully advanced to the **Top 8 finalist teams**.

The solution leverages the **Databricks Lakehouse Platform** to build a scalable fraud detection pipeline that combines Data Engineering, Machine Learning, OCR-based document verification, Business Intelligence, and Generative AI into a single unified platform.

The project follows the **Medallion Architecture (Bronze → Silver → Gold)** for reliable data processing, trains an **XGBoost** fraud detection model using **MLflow**, performs OCR verification on receipts and cheques using **Tesseract OCR**, and enables fraud analysts to investigate fraud using **Genie Space**, **Mosaic AI Agent**, and **AI/BI Dashboards**.

---

# 🎯 Business Objectives

The primary goals of the solution are to:

- Detect suspicious financial transactions using Machine Learning
- Reduce fraud investigation time through AI-powered assistance
- Improve fraud visibility using interactive dashboards
- Automate fraud alert generation
- Enable business users to analyze fraud using natural language
- Verify supporting financial documents using OCR
- Build a scalable and production-ready Lakehouse solution

---

# ✨ Key Features

### Data Engineering

- Medallion Architecture (Bronze → Silver → Gold)
- End-to-end ETL pipeline using PySpark
- Delta Lake storage
- Data quality validation
- Feature engineering
- Batch fraud prediction

### Machine Learning

- XGBoost Classification Model
- MLflow Experiment Tracking
- Model Registry
- Fraud Probability Scoring
- Precision, Recall, F1 Score & Accuracy Evaluation

### OCR Processing

- Receipt Verification
- Cheque Verification
- Merchant Extraction
- Amount Extraction
- Date Extraction
- OCR Confidence Scoring
- Fraud Discrepancy Detection

### Artificial Intelligence

- Mosaic AI Customer Service Agent
- Genie Space
- Natural Language Analytics
- AI-assisted Fraud Investigation

### Business Intelligence

- AI/BI Dashboard
- Fraud KPIs
- Geographic Analysis
- Merchant Risk Analysis
- Model Performance Dashboard

---

# 🏆 Highlights

- ✅ Top 8 Finalist – Infosys Hackathon
- ✅ End-to-End Lakehouse Architecture
- ✅ Built completely on Databricks
- ✅ Production-style Medallion Pipeline
- ✅ Machine Learning using XGBoost
- ✅ MLflow Model Management
- ✅ OCR-based Fraud Verification
- ✅ AI-powered Customer Service Agent
- ✅ Natural Language Analytics using Genie Space
- ✅ Interactive AI/BI Dashboard

---

# 🏗️ Solution Architecture

The solution follows a layered Medallion Architecture where financial transactions move through Bronze, Silver, and Gold layers before being scored by the fraud detection model.

<p align="center">
<img src="architecture/solution_architecture.png" width="95%">
</p>

---

# 🧱 Medallion Architecture

The project implements the Medallion Architecture to improve data quality and maintain clear separation between raw, cleaned, and analytical datasets.

<p align="center">
<img src="architecture/medallion_architecture.png" width="90%">
</p>

---

# 🔄 End-to-End Pipeline

The fraud detection pipeline performs the following sequence of operations:

1. Transaction Ingestion
2. Bronze Layer Creation
3. Silver Layer Transformation
4. Gold Feature Engineering
5. Model Training
6. MLflow Registration
7. Fraud Prediction
8. Fraud Alert Generation
9. OCR Receipt Verification
10. Dashboard & AI Integration

<p align="center">
<img src="architecture/pipeline_flow.png" width="90%">
</p>

---

# 🤖 AI Architecture

The AI ecosystem integrates business intelligence, conversational analytics, and AI-assisted fraud investigation.

<p align="center">
<img src="architecture/ai_architecture.png" width="90%">
</p>

---

# ⚙️ Technology Stack

| Category | Technologies |
|-----------|--------------|
| Platform | Databricks Lakehouse |
| Language | Python |
| Data Processing | PySpark, Spark SQL |
| Storage | Delta Lake |
| Machine Learning | XGBoost, Scikit-learn |
| Experiment Tracking | MLflow |
| Data Governance | Unity Catalog |
| OCR | Tesseract OCR, Pillow |
| AI | Mosaic AI Agent, Genie Space |
| Visualization | Databricks AI/BI Dashboard |
| Compute | Databricks Serverless |
| Notebook Environment | Databricks Notebooks |

---

# 📊 Project Workflow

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
Gold Feature Engineering
        │
        ▼
XGBoost Model (MLflow)
        │
 ┌──────┼───────────┐
 ▼      ▼           ▼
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
