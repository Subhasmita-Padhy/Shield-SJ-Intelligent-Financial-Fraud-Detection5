# 🛡️ Shield-SJ | Intelligent Financial Fraud Detection

> An end-to-end fraud detection platform built on the Databricks Lakehouse Platform using PySpark, Delta Lake, XGBoost, MLflow, OCR, Mosaic AI, and AI/BI Dashboards.

---

## 📖 Overview

Shield-SJ is an intelligent financial fraud detection solution designed to identify suspicious financial transactions using Machine Learning while providing fraud analysts with AI-powered investigation capabilities.

The solution follows the **Medallion Architecture (Bronze → Silver → Gold)** to process transaction data, engineer fraud detection features, train and register an XGBoost model, generate fraud predictions, perform OCR-based receipt verification, and expose actionable insights through dashboards and conversational AI.

---

## ✨ Key Features

* End-to-end ETL pipeline using the Medallion Architecture
* Synthetic financial transaction generation (~500K records)
* Data validation and cleansing using PySpark
* Feature engineering for fraud detection
* XGBoost-based fraud prediction model
* MLflow experiment tracking and model registration
* Unity Catalog integration
* OCR-based receipt and cheque verification
* AI-powered fraud investigation assistant (Mosaic AI)
* Natural language analytics using Genie Space
* Interactive AI/BI dashboards
* Automated fraud alert generation

---

## 🏗️ Solution Architecture

```text
                   Financial Transactions
                            │
                            ▼
                    Bronze (Raw Data)
                            │
                            ▼
                  Silver (Cleaned Data)
                            │
                            ▼
               Gold (Feature Engineering)
                            │
                            ▼
              XGBoost Fraud Detection Model
                 (MLflow + Unity Catalog)
                            │
        ┌───────────────────┼────────────────────┐
        │                   │                    │
        ▼                   ▼                    ▼
 Fraud Predictions     Fraud Alerts      OCR Verification
                            │
                            ▼
         AI/BI Dashboard • Genie Space • Mosaic AI Agent
```

---

## ⚙️ Technology Stack

| Category         | Technologies                 |
| ---------------- | ---------------------------- |
| Platform         | Databricks Lakehouse         |
| Data Processing  | PySpark, Pandas, NumPy       |
| Storage          | Delta Lake                   |
| Machine Learning | XGBoost, Scikit-learn        |
| Model Management | MLflow, Unity Catalog        |
| OCR              | Tesseract OCR, Pillow        |
| AI               | Mosaic AI Agent, Genie Space |
| Visualization    | Databricks AI/BI Dashboard   |
| Compute          | Databricks Serverless        |

---

## 🔄 Data Pipeline

The solution follows the Medallion Architecture.

| Layer       | Description                              |
| ----------- | ---------------------------------------- |
| Bronze      | Raw transaction ingestion                |
| Silver      | Data cleansing and standardization       |
| Gold        | Feature engineering for machine learning |
| Predictions | Fraud scoring using the trained model    |
| Alerts      | High-risk transaction detection          |
| OCR Review  | Receipt and cheque verification          |

---

## 🤖 AI Components

### AI/BI Dashboard

Interactive dashboards for monitoring fraud trends, model performance, geographic analysis, and high-risk transactions.

### Genie Space

Natural language interface that allows users to explore fraud data without writing SQL.

Example questions:

* How many transactions were flagged as fraud?
* Show the highest-risk transactions.
* What is the fraud rate by merchant category?

### Mosaic AI Customer Service Agent

An AI-powered assistant that enables fraud analysts to:

* Investigate transactions
* Review customer history
* Verify fraud alerts
* Check OCR scan results
* View overall fraud statistics

---

## 📂 Repository Structure

```text
Shield-SJ-Intelligent-Financial-Fraud-Detection/
│
├── README.md
├── LICENSE
├── requirements.txt
├── .gitignore
│
├── notebooks/
│   ├── shield_sj_fraud_detection_pipeline.ipynb
│   └── agent_shield_sj_fraud_detection.ipynb
│
├── docs/
│   ├── databricks_setup.md
│   ├── architecture.md
│   ├── pipeline.md
│   ├── ai_components.md
│   └── troubleshooting.md
│
├── screenshots/
│
└── architecture/
```

---

## 🚀 Getting Started

1. Clone this repository.

```bash
git clone https://github.com/<your-github-username>/Shield-SJ-Intelligent-Financial-Fraud-Detection.git
```

2. Import the notebooks into your Databricks workspace.

3. Configure Unity Catalog, Serverless Compute, and the required dependencies.

4. Execute the fraud detection pipeline.

5. Explore the generated Delta tables, dashboards, Genie Space, and AI Agent.

For detailed workspace configuration, refer to:

📄 **docs/databricks_setup.md**

---

## 📚 Documentation

| Document                   | Description                                       |
| -------------------------- | ------------------------------------------------- |
| `docs/databricks_setup.md` | Databricks workspace configuration and deployment |
| `docs/architecture.md`     | End-to-end solution architecture                  |
| `docs/pipeline.md`         | Fraud detection pipeline workflow                 |
| `docs/ai_components.md`    | Dashboard, Genie Space, and AI components         |
| `docs/troubleshooting.md`  | Common issues and resolutions                     |

---

## 🔮 Future Enhancements

* Real-time fraud detection using Structured Streaming
* Kafka integration for event-driven processing
* Graph-based fraud detection
* Explainable AI using SHAP
* Ensemble machine learning models
* REST API integration for external applications

---

## 📄 License

This project was developed as part of a hackathon to demonstrate an end-to-end intelligent financial fraud detection solution using the Databricks Lakehouse Platform.

---

## 👥 Team

**Team:** Shield-SJ
