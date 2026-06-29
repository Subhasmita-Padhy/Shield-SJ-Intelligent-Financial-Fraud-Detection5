# Fraud Detection Pipeline

This document describes the end-to-end workflow implemented in the **Shield-SJ Fraud Detection Pipeline**.

The pipeline is responsible for ingesting financial transaction data, transforming it using the Medallion Architecture, training a machine learning model, generating fraud predictions, performing OCR-based document verification, and publishing analytical outputs for business users.

---

# Pipeline Overview

The workflow follows a sequential execution model where each stage builds upon the output of the previous stage.

```mermaid
flowchart TD

A[Environment Setup]

B[Transaction Ingestion]

C[Bronze Layer]

D[Silver Layer]

E[Gold Feature Engineering]

F[Train/Test Split]

G[XGBoost Training]

H[MLflow Model Registry]

I[Batch Prediction]

J[Fraud Alerts]

K[OCR Verification]

L[Validation]

A --> B
B --> C
C --> D
D --> E
E --> F
F --> G
G --> H
H --> I
I --> J
I --> K
J --> L
K --> L
```

---

# Pipeline Stages

| Stage                 | Purpose                                                      |
| --------------------- | ------------------------------------------------------------ |
| Environment Setup     | Install dependencies and configure the execution environment |
| Transaction Ingestion | Load or generate financial transaction data                  |
| Bronze Layer          | Store raw transaction records                                |
| Silver Layer          | Clean and standardize the data                               |
| Gold Layer            | Generate machine learning features                           |
| Train/Test Split      | Prepare datasets for model training                          |
| Model Training        | Train and evaluate the XGBoost model                         |
| Batch Prediction      | Generate fraud probability scores                            |
| Fraud Alerts          | Identify high-risk transactions                              |
| OCR Verification      | Detect suspicious receipts and cheques                       |
| Validation            | Perform data quality checks                                  |

---

# Stage 1 – Environment Setup

The pipeline begins by configuring the execution environment.

Typical tasks include:

* Installing required Python libraries
* Initializing configuration variables
* Configuring the Databricks runtime
* Preparing the workspace for execution

Key dependencies include:

* PySpark
* XGBoost
* MLflow
* Pillow
* Tesseract OCR

---

# Stage 2 – Transaction Ingestion

The pipeline loads financial transaction data into the Lakehouse.

Depending on the execution mode, data may be:

* Generated synthetically for demonstration purposes
* Loaded from an external data source

The ingestion process prepares the raw dataset for downstream processing.

---

# Stage 3 – Bronze Layer

The Bronze layer stores the raw transaction data without significant transformation.

Responsibilities include:

* Persisting raw records
* Maintaining historical accuracy
* Supporting reproducibility
* Acting as the system of record

Output:

* `bronze_transactions`

---

# Stage 4 – Silver Layer

The Silver layer improves data quality by applying cleaning and standardization rules.

Typical transformations include:

* Removing duplicate records
* Handling missing values
* Standardizing column names
* Normalizing timestamps
* Creating derived date fields

Output:

* `silver_transactions`

---

# Stage 5 – Gold Layer

The Gold layer prepares the data for machine learning.

Feature engineering includes:

* Transaction amount categories
* Cross-border transaction indicators
* Merchant risk encoding
* Time-based transaction features
* Customer activity statistics
* Rolling aggregations

Output:

* `gold_features`

---

# Stage 6 – Train/Test Split

The Gold dataset is divided into training and testing datasets.

This enables:

* Model training
* Performance evaluation
* Generalization testing

---

# Stage 7 – Model Training

The fraud detection model is trained using **XGBoost**.

The training workflow includes:

```mermaid
flowchart LR

A[Gold Features]

B[Train/Test Split]

C[XGBoost Training]

D[Model Evaluation]

E[MLflow Tracking]

F[Unity Catalog]

A --> B
B --> C
C --> D
D --> E
E --> F
```

Model evaluation typically includes:

* Precision
* Recall
* F1 Score
* ROC-AUC

The trained model is logged to MLflow and registered in Unity Catalog for reuse.

---

# Stage 8 – Batch Prediction

After training, the registered model is used to score every transaction.

The prediction stage generates:

* Fraud probability
* Predicted fraud label
* Model confidence

Output:

* `fraud_predictions`

---

# Stage 9 – Fraud Alert Generation

The prediction results are filtered to identify high-risk transactions.

Transactions exceeding a configured fraud probability threshold are written to the fraud alerts table.

Output:

* `fraud_alerts`

These records are used by:

* Dashboards
* Fraud analysts
* Customer Service Agent
* Email notifications

---

# Stage 10 – OCR Verification

The pipeline includes an OCR module that analyses uploaded receipts and cheque images.

The OCR workflow performs:

* Image loading
* Text extraction
* Merchant identification
* Amount extraction
* Date extraction
* OCR confidence scoring
* Fraud discrepancy analysis

Output:

* `scanned_fraud_review`

---

# Stage 11 – Validation

The final stage validates the generated datasets.

Validation checks include:

* Table existence
* Record counts
* Missing values
* Pipeline completion
* Data quality verification

The validation report confirms that all downstream datasets were successfully generated.

---

# Pipeline Outputs

| Output               | Description                      |
| -------------------- | -------------------------------- |
| bronze_transactions  | Raw financial transactions       |
| silver_transactions  | Cleaned transaction data         |
| gold_features        | Machine learning feature dataset |
| fraud_predictions    | Fraud prediction results         |
| fraud_alerts         | High-risk fraud cases            |
| scanned_fraud_review | OCR verification results         |

---

# End-to-End Pipeline Flow

```mermaid
flowchart TD

A[Financial Transactions]

B[Bronze]

C[Silver]

D[Gold Features]

E[XGBoost Training]

F[MLflow Model Registry]

G[Fraud Predictions]

H[Fraud Alerts]

I[OCR Verification]

J[Dashboard]

K[Genie Space]

L[Mosaic AI Agent]

A --> B
B --> C
C --> D
D --> E
E --> F
F --> G
G --> H
G --> I
H --> J
I --> J
J --> K
J --> L
```

---

# Performance Considerations

The pipeline is designed to leverage Apache Spark for distributed processing.

Performance is improved through:

* Distributed data processing
* Delta Lake storage
* Batch prediction
* Feature engineering in Spark
* MLflow model reuse
* Layered Medallion Architecture

---

# Pipeline Success Criteria

A successful pipeline execution should result in:

* Bronze layer populated
* Silver layer populated
* Gold features generated
* Model trained successfully
* Model registered in MLflow
* Fraud predictions created
* Fraud alerts generated
* OCR review completed
* Validation passed

---

# Related Documentation

* [Databricks Workspace Setup](databricks_setup.md)
* [Solution Architecture](architecture.md)
* [AI Components](ai_components.md)
* [Troubleshooting](troubleshooting.md)
