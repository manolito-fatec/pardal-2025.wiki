# AI - SLA Breach Prediction Pipeline

## 1. Overview
This pipeline uses a Machine Learning classification model to analyze **open tickets** in real-time and predict the probability of an SLA (Service Level Agreement) breach. It utilizes **ONNX Runtime** for high-performance inference and stores the results in **MongoDB** to assist support agents in prioritizing critical tickets.

**Key Technologies:**
* **Source:** PostgreSQL (via DuckDB Connector)
* **Model:** Scikit-Learn/XGBoost exported to **ONNX** format.
* **Inference Engine:** `onnxruntime`
* **Destination:** MongoDB (`sla_predictions` collection)

---

## 2. Architecture and File Structure

The module is located at `etl-python/src/etl/sla_prediction/` and focuses on feature extraction and probability calculation.

### 2.1. Extraction & Inference Layer
**File:** `etl-python/src/etl/sla_prediction/extractor.py`
**Class:** `SlaPredictionExtractor`

This is the most complex component, bridging the gap between SQL relational data and tensor-based ML inputs.

* **Key Constants:** `FEATURE_COLS`, `NUMERICAL_FEATURES_ONNX`, `CATEGORICAL_FEATURES_ONNX`.
    * **Importance:** These lists **MUST** match exactly what the Data Science team used to train the model. If the model changes features, these lists must be updated.
* **Key Method:** `_get_prediction_data(con)`
    * **Purpose:** Executes a complex SQL query to fetch only **Open** tickets (`st_curr.name = 'Aberto'`).
    * **Feature Engineering:** Calculates derived features on the fly within SQL, such as `status_change_count` (via CTE) and `is_weekend`.
* **Key Method:** `_load_model()`
    * **Purpose:** Loads the `.onnx` model file.
    * **Validation:** It checks if the model's expected input names match the pipeline's feature columns, logging warnings if mismatches occur.
* **Key Method:** `_prepare_onnx_input_dict(...)`
    * **Purpose:** Converts the Pandas DataFrame into the specific dictionary format required by ONNX Runtime (e.g., casting numerics to `float32` and reshaping arrays).
* **Key Method:** `_run_predictions(...)`
    * **Purpose:** Runs the inference session. It extracts the **probability** of the positive class (breach) and attaches it to the record as `sla_breach_probability`.

### 2.2. Loading Layer
**File:** `etl-python/src/etl/sla_prediction/loader.py`
**Class:** `SlaPredictionLoader`

* **Purpose:** Bulk inserts the prediction documents into MongoDB.
* **Behavior:** Replaces or inserts new predictions. Since this runs daily/hourly, it provides a snapshot of the current risk for open tickets.

### 2.3. Orchestration
**File:** `etl-python/src/etl/sla_prediction/pipeline.py`
**Class:** `SlaPredictionPipeline`

* **Purpose:** Orchestrator that manages the `Extractor -> Loader` flow.
* **Logging:** Records the execution summary (success/failure, count) in the `auditLogs` collection via `SlaPredictionLogger`.

---

## 3. Configuration

The pipeline configuration is managed via `src/config/settings.py` under `SLA_PREDICTIONS_ETL_CONFIG`.

| Parameter | Description | Default |
| :--- | :--- | :--- |
| `model_path` | Path to the `.onnx` file containing the trained classifier. | `models/sla_prediction.onnx` |

---

## 4. Maintenance Guide

### Scenario A: The Model has been retrained with *new* features
If the Data Scientists add a new feature (e.g., `ticket_complexity_score`):
1.  **Update SQL:** Modify `_get_prediction_data` in `extractor.py` to select/calculate this new column.
2.  **Update Constants:** Add the column name to `FEATURE_COLS` and either `NUMERICAL_FEATURES_ONNX` or `CATEGORICAL_FEATURES_ONNX`.
3.  **Deploy Model:** Replace the `.onnx` file.

### Scenario B: "Input name mismatch" Warning in Logs
If logs show: `WARNING: Input names in ONNX do not exactly match FEATURE_COLS!`:
1.  This means the `.onnx` file expects inputs named differently than what is defined in the code.
2.  Check `extractor.py` and ensure the Python variable names match the ONNX internal graph names.
3.  Use a tool like **Netron** to inspect the `.onnx` file inputs visually.

### Scenario C: Troubleshooting Logic Errors
* **Issue:** Predictions are all 0 or all 1.
* **Check:** Verify the `_prepare_onnx_input_dict` method. Data types (float vs int) or shape mismatch (needing `reshape(-1, 1)`) are common causes for silent failures in ONNX Runtime.