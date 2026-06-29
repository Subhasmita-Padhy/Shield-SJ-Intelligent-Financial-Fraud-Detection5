# Troubleshooting

This document provides guidance for resolving common issues encountered while deploying or running the **Shield-SJ – Intelligent Financial Fraud Detection** project.

---

# Common Issues

## Pipeline Execution Fails

### Symptoms

* Workflow stops before completion.
* One or more pipeline stages fail.
* No output tables are created.

### Possible Causes

* Serverless Compute is unavailable.
* Required dependencies are missing.
* Insufficient workspace permissions.

### Resolution

* Verify that the compute environment is running.
* Confirm that all required libraries are installed.
* Ensure you have permission to create schemas, tables, and models.
* Re-run the workflow after resolving the issue.

---

## Bronze Layer Not Created

### Symptoms

* The `bronze_transactions` table is missing.
* Downstream stages fail immediately.

### Possible Causes

* Data ingestion failed.
* Input dataset could not be generated or loaded.

### Resolution

* Verify the ingestion stage completed successfully.
* Check that the notebook executed from the beginning.
* Review workflow logs for ingestion errors.

---

## Silver or Gold Tables Missing

### Symptoms

* Bronze data exists, but transformed tables are missing.
* Feature engineering stage fails.

### Possible Causes

* Data transformation error.
* Schema mismatch.
* Interrupted pipeline execution.

### Resolution

* Verify that the Bronze table contains records.
* Re-run the complete workflow.
* Confirm that schema definitions remain consistent across stages.

---

## Model Training Fails

### Symptoms

* XGBoost training does not complete.
* No model appears in MLflow.

### Possible Causes

* Training data is unavailable.
* Invalid feature set.
* Dependency issue.

### Resolution

* Confirm that the Gold dataset has been generated.
* Verify the required Python libraries are installed.
* Review the MLflow logs for detailed error information.

---

## Model Not Registered

### Symptoms

* Training completes successfully.
* The model is not available in Unity Catalog.

### Possible Causes

* MLflow registration failed.
* Insufficient permissions.
* Registry configuration issue.

### Resolution

* Verify MLflow completed successfully.
* Check Unity Catalog permissions.
* Register the model manually if required.

---

## Fraud Predictions Not Generated

### Symptoms

* The `fraud_predictions` table is empty.
* Dashboard metrics remain unchanged.

### Possible Causes

* Prediction stage failed.
* Registered model is unavailable.
* Pipeline execution stopped before prediction.

### Resolution

* Verify the model has been registered.
* Execute the prediction stage again.
* Confirm the Gold dataset contains records.

---

## Fraud Alerts Not Generated

### Symptoms

* No rows appear in the `fraud_alerts` table.

### Possible Causes

* Fraud threshold not reached.
* Prediction stage failed.
* No high-risk transactions detected.

### Resolution

* Verify that predictions were generated.
* Review the configured fraud probability threshold.
* Confirm that fraud probabilities are being calculated correctly.

---

## OCR Verification Issues

### Symptoms

* OCR stage fails.
* No records appear in the `scanned_fraud_review` table.

### Possible Causes

* OCR libraries are unavailable.
* Unsupported image format.
* Image quality is too poor.

### Resolution

* Verify Tesseract OCR is installed.
* Confirm supported image formats are used.
* Test with higher-quality images.

---

## Dashboard Displays No Data

### Symptoms

* Dashboard loads successfully.
* Visualizations remain empty.

### Possible Causes

* Pipeline has not completed.
* Prediction tables are empty.
* Dashboard refresh is pending.

### Resolution

* Execute the full pipeline.
* Verify the prediction tables contain records.
* Refresh the dashboard.

---

## Genie Space Returns No Results

### Symptoms

* Natural language queries return empty responses.

### Possible Causes

* Connected tables contain no data.
* Pipeline has not completed.
* Genie Space is connected to the wrong dataset.

### Resolution

* Verify the fraud prediction tables exist.
* Ensure the workflow completed successfully.
* Refresh the Genie Space connection if necessary.

---

## Customer Service Agent Cannot Retrieve Data

### Symptoms

* Agent responds with incomplete or missing information.

### Possible Causes

* Prediction tables are unavailable.
* Agent configuration issue.
* Model endpoint unavailable.

### Resolution

* Verify the fraud prediction tables contain data.
* Confirm the agent has access to the required datasets.
* Validate the serving endpoint configuration.

---

## Email Alerts Not Received

### Symptoms

* Pipeline completes successfully.
* No notification email is delivered.

### Possible Causes

* Notification settings not configured.
* Email address is incorrect.
* No high-risk fraud events were detected.

### Resolution

* Verify workflow notification settings.
* Confirm recipient email addresses.
* Check whether fraud alerts were generated.

---

# Validation Checklist

After a successful execution, verify the following:

* Pipeline completed without errors.
* Bronze table contains transaction data.
* Silver table contains cleaned data.
* Gold feature table has been generated.
* XGBoost model is registered.
* Fraud predictions were created.
* Fraud alerts were generated.
* OCR review completed.
* Dashboard displays current metrics.
* Genie Space returns valid responses.
* Customer Service Agent retrieves fraud information.

---

# Frequently Asked Questions

## How long does the pipeline take to execute?

Execution time depends on the compute resources and dataset size. In the reference implementation, the pipeline typically completes within several minutes using Databricks Serverless Compute.

---

## Can the project use real transaction data?

Yes. The ingestion stage can be modified to read data from external storage instead of generating synthetic transactions.

---

## Is the model reusable?

Yes. The trained model is registered in MLflow and can be reused for future prediction workflows.

---

## Can the pipeline be scheduled?

Yes. The Databricks Workflow can be configured to execute on a recurring schedule.

---

## Can the solution support real-time fraud detection?

The current implementation focuses on batch processing. However, the architecture can be extended to support real-time fraud detection using technologies such as Apache Spark Structured Streaming and event-driven data ingestion.

---

# Support

If you encounter issues that are not covered in this guide:

1. Review the Databricks Workflow logs.
2. Check MLflow experiment logs.
3. Validate the generated Delta tables.
4. Confirm that all dependencies have been installed.
5. Verify access to Unity Catalog and compute resources.

---

# Related Documentation

* [README](../README.md)
* [Databricks Workspace Setup](databricks_setup.md)
* [Solution Architecture](architecture.md)
* [Fraud Detection Pipeline](pipeline.md)
* [AI Components](ai_components.md)
