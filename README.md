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
# 🤖 AI Components

The solution extends beyond traditional machine learning by integrating Databricks AI services to make fraud analysis more interactive and accessible.

## 📊 AI/BI Dashboard

The AI/BI Dashboard provides an executive view of fraud activity across the organization.

### Features

- Executive KPI Dashboard
- Fraud Rate Analysis
- Merchant Risk Analysis
- Geographic Fraud Analysis
- Model Performance Metrics
- OCR Verification Results
- Fraud Trend Monitoring

---

## 💬 Genie Space

Genie Space enables users to query fraud datasets using natural language instead of SQL.

### Example Questions

- How many transactions were flagged as fraud?
- Which merchant category has the highest fraud rate?
- Show the top 10 highest-risk transactions.
- What is the biggest financial loss due to fraud?
- Which country has the highest fraud amount?

---

## 🤖 Mosaic AI Customer Service Agent

The AI-powered Customer Service Agent assists fraud analysts by retrieving live fraud information.

### Supported Capabilities

- Transaction Lookup
- Customer History
- Fraud Alert Verification
- OCR Receipt Review
- System Overview
- Fraud Investigation Assistance

---

# 📸 Project Screenshots

## 📊 Dashboard Overview

High-level fraud monitoring dashboard displaying total transactions, fraud cases, fraud rate, fraud amount, monthly trends, and quick access to the AI Assistant.

<p align="center">
<img src="screenshots/dashboard_overview.png" width="95%">
</p>

---

## 📈 Fraud Intelligence Dashboard

Interactive fraud analytics covering merchant categories, transaction types, cross-border fraud, hourly fraud trends, weekend analysis, and OCR review results.

<p align="center">
<img src="screenshots/fraud_intelligence.png" width="95%">
</p>

---

## 🚨 High-Risk Transactions

Displays fraud probability distributions and the highest-risk transactions identified by the machine learning model.

<p align="center">
<img src="screenshots/high_risk_transactions.png" width="95%">
</p>

---

## 📉 Model Performance

Displays Precision, Recall, F1 Score, Accuracy, Confusion Matrix, Feature Importance, and Pipeline Lineage.

<p align="center">
<img src="screenshots/model_performance.png" width="95%">
</p>

---

## 💬 Genie Space

Business users can explore fraud data using natural language without writing SQL.

<p align="center">
<img src="screenshots/genie_space.png" width="95%">
</p>

---

## 🤖 Customer Service Agent

AI-powered fraud investigation assistant capable of reviewing transactions, OCR results, customer history, and fraud alerts.

<p align="center">
<img src="screenshots/customer_service_agent.png" width="95%">
</p>

---

# 📂 Repository Structure

```text
Shield-SJ-Intelligent-Financial-Fraud-Detection/
│
├── README.md
├── LICENSE
├── requirements.txt
├── .gitignore
│
├── assets/
│   ├── banner.png
│   ├── logo.png
│   └── architecture_banner.png
│
├── architecture/
│   ├── solution_architecture.png
│   ├── medallion_architecture.png
│   ├── pipeline_flow.png
│   └── ai_architecture.png
│
├── screenshots/
│   ├── dashboard_overview.png
│   ├── fraud_intelligence.png
│   ├── high_risk_transactions.png
│   ├── model_performance.png
│   ├── genie_space.png
│   └── customer_service_agent.png
│
├── notebooks/
│   ├── shield_sj_fraud_detection_pipeline.ipynb
│   └── agent_shield_sj_fraud_detection.ipynb
│
└── docs/
    ├── databricks_setup.md
    ├── architecture.md
    ├── pipeline.md
    ├── ai_components.md
    └── troubleshooting.md
```

---

# 📒 Notebooks

## shield_sj_fraud_detection_pipeline.ipynb

Main Databricks notebook implementing the complete fraud detection workflow.

### Pipeline Stages

- Environment Setup
- Bronze Layer
- Silver Layer
- Gold Feature Engineering
- Model Training
- MLflow Registration
- Batch Prediction
- Fraud Alert Generation
- OCR Receipt Verification
- Validation

---

## agent_shield_sj_fraud_detection.ipynb

Implements the AI-powered Customer Service Agent.

### Features

- Transaction Lookup
- Customer History
- Fraud Alert Verification
- OCR Receipt Review
- System Overview
- MLflow Agent Logging
- Model Serving Endpoint

---

# 📚 Documentation

Detailed documentation is available under the **docs/** directory.

| Document | Description |
|----------|-------------|
| databricks_setup.md | Databricks Workspace Setup |
| architecture.md | Overall Solution Architecture |
| pipeline.md | End-to-End Pipeline Documentation |
| ai_components.md | AI Components Documentation |
| troubleshooting.md | Common Issues and Solutions |

---

# 📁 Assets

The **assets/** folder contains reusable branding and documentation resources.

| Asset | Purpose |
|--------|----------|
| banner.png | GitHub Repository Banner |
| logo.png | Shield-SJ Project Logo |
| architecture_banner.png | Architecture Documentation Banner |

---
# 🚀 Getting Started

Follow these steps to run the project in your Databricks workspace.

## Prerequisites

Before getting started, ensure you have access to:

- Databricks Workspace
- Unity Catalog
- Databricks Serverless Compute
- SQL Warehouse
- MLflow
- Required Python libraries

---

## Clone the Repository

```bash
git clone https://github.com/<your-github-username>/Shield-SJ-Intelligent-Financial-Fraud-Detection.git

cd Shield-SJ-Intelligent-Financial-Fraud-Detection
```

---

## Import the Notebooks

Import the notebooks from the **notebooks/** directory into your Databricks workspace.

- `shield_sj_fraud_detection_pipeline.ipynb`
- `agent_shield_sj_fraud_detection.ipynb`

---

## Configure Databricks

Configure:

- Unity Catalog
- SQL Warehouse
- Serverless Compute
- MLflow
- Required permissions

Detailed instructions are available in:

📄 **docs/databricks_setup.md**

---

## Execute the Pipeline

Run the **Shield-SJ Fraud Detection Pipeline** notebook.

The pipeline automatically performs:

- Data Ingestion
- Bronze Layer Creation
- Silver Layer Transformation
- Gold Feature Engineering
- XGBoost Model Training
- MLflow Model Registration
- Fraud Prediction
- Fraud Alert Generation
- OCR Receipt Verification
- Data Validation

---

## Explore the Results

After the pipeline completes successfully, you can explore:

- AI/BI Dashboard
- Genie Space
- Mosaic AI Customer Service Agent
- Fraud Prediction Tables
- Fraud Alerts
- OCR Review Results

---

# 📦 Generated Artifacts

The pipeline produces the following outputs.

| Artifact | Description |
|-----------|-------------|
| bronze_transactions | Raw financial transactions |
| silver_transactions | Cleaned and standardized transactions |
| gold_features | Machine learning feature dataset |
| fraud_predictions | Fraud prediction results |
| fraud_alerts | High-risk fraud transactions |
| scanned_fraud_review | OCR verification results |
| XGBoost Model | Registered MLflow model |

---

# 🔐 Data Governance

The project uses Unity Catalog for centralized governance.

Features include:

- Centralized Metadata
- Table Access Control
- Model Governance
- Version Control
- Secure Data Access

---

# 📈 Scalability

The solution is designed with scalability in mind.

Key capabilities include:

- Distributed processing with Apache Spark
- Delta Lake storage
- Medallion Architecture
- MLflow Model Registry
- Serverless Compute
- Modular pipeline design

---

# 🔮 Future Enhancements

Potential improvements include:

- Real-time fraud detection using Structured Streaming
- Kafka-based event ingestion
- Graph-based fraud detection
- Explainable AI using SHAP
- Ensemble Machine Learning Models
- Automated Model Retraining
- CI/CD Integration
- REST API Integration
- External Banking System Integration
- Multi-Agent AI Workflows

---

# 🏆 Hackathon Achievement

This project was developed during the **Infosys Hackathon**.

### Achievement

- 🏅 Selected among the **Top 8 Finalist Teams**
- 🏦 Developed an end-to-end Intelligent Financial Fraud Detection Platform
- 🤖 Combined Data Engineering, Machine Learning, OCR, Business Intelligence, and Generative AI into a unified Lakehouse solution

---

# 👥 Team

**Team Name**

Shield-SJ

---

# 🙏 Acknowledgements

Special thanks to:

- Databricks Lakehouse Platform
- Apache Spark Community
- MLflow
- XGBoost
- Tesseract OCR
- Infosys Hackathon Organizers

for providing the tools and platform that made this project possible.

---

# 📄 License

This repository is intended for educational and portfolio purposes.

If you plan to reuse or extend this work, please provide appropriate attribution.

---

# ⭐ Support

If you found this project interesting or useful:

- ⭐ Star this repository
- 🍴 Fork the repository
- 💡 Share feedback or suggestions
- 🤝 Connect with me on LinkedIn

---

<p align="center">

**Thank you for visiting the Shield-SJ repository!**

Built with ❤️ using Databricks Lakehouse, PySpark, XGBoost, MLflow, OCR, and AI.

</p>
