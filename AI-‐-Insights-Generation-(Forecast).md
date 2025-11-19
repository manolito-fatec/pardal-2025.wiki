# AI - Ticket Volume Forecasting Pipeline

## 1. Overview
This pipeline is responsible for predicting the volume of support tickets for the upcoming months. It utilizes a pre-trained **Prophet** machine learning model to analyze historical data from **PostgreSQL** and projects future trends. The results are stored in **MongoDB** to power the "Tickets Forecaster" dashboard.

**Key Technologies:**
* **Source:** PostgreSQL (via DuckDB Connector)
* **Model:** Facebook Prophet (loaded via `pickle`)
* **Processing:** Python (Pandas for time-series manipulation)
* **Destination:** MongoDB (`tickets_forecaster` collection)

---

## 2. Architecture and File Structure

The module is located at `etl-python/src/etl/forecast/` and follows the Extract-Load pattern with an embedded ML inference step.

### 2.1. Extraction & Inference Layer
**File:** `etl-python/src/etl/forecast/extractor.py`
**Class:** `TicketForecasterExtractor`

This component handles data retrieval and the application of the Machine Learning model.

* **Key Method:** `_get_historical_data(...)`
    * **Purpose:** Aggregates ticket counts by month (`DATE_TRUNC('month', ...)`) for a specific Product/Company pair.
    * **Logic:** It ensures the time series index (`ds`) is formatted correctly for the Prophet model.
* **Key Method:** `_load_model()`
    * **Purpose:** Loads the binary model file (`.pkl`) specified in the configuration.
    * **DevOps Note:** The model path is defined in `forecast_config['model_path']`. Ensure this file exists in the container/filesystem.
* **Key Method:** `_generate_forecast(...)`
    * **Purpose:** Performs the prediction and applies a **Mean Adjustment Factor**.
    * **Critical Business Logic:** The pipeline calculates a ratio (`p`) between the historical mean (`y_mean`) and the model's predicted mean (`yhat_mean`).
    * $$p = y_{mean} / \hat{y}_{mean}$$
    * $$\text{Adjusted Forecast} = \hat{y} * p$$
    * *Reasoning:* This scales the generic pre-trained model to fit the specific volume magnitude of the current company/product being analyzed.

### 2.2. Loading Layer
**File:** `etl-python/src/etl/forecast/loader.py`
**Class:** `TicketForecasterLoader`

* **Purpose:** Bulk inserts the forecast results into MongoDB.
* **Error Handling:** Uses `ordered=False` during insertion. If one document fails (e.g., duplicate key), the batch continues, and errors are logged without crashing the pipeline.

### 2.3. Orchestration
**File:** `etl-python/src/etl/forecast/pipeline.py`
**Class:** `TicketForecasterPipeline`

* **Purpose:** Manages the lifecycle of the job.
* **Flow:**
    1.  Initialize Extractor with model config.
    2.  Execute extraction and inference (`extractor.execute()`).
    3.  If data exists, execute load (`loader.execute()`).
    4.  Log final summary statistics (Time taken, Status, Count) to MongoDB `auditLogs`.

---

## 3. Configuration

The behavior of the forecaster is controlled via the `INSIGHTS_TICKETS_FORECASTER_ETL_CONFIG` dictionary in `src/config/settings.py`.

| Parameter | Description | Default |
| :--- | :--- | :--- |
| `model_path` | Path to the `.pkl` file containing the Prophet model. | `models/modelo_prophet.pkl` |
| `forecast_periods` | Number of future months to predict. | `12` |

---

## 4. Maintenance Guide

### Scenario A: Updating the ML Model
If the Data Science team releases a new version of the forecasting model:
1.  Receive the new `.pkl` file.
2.  Replace the existing file at `models/modelo_prophet.pkl` (or update the path in `settings.py`).
3.  **Restart the container** or the service to ensure the `_load_model()` method picks up the new binary.

### Scenario B: Adjusting the Forecast Horizon
To predict 24 months instead of 12:
1.  Open `src/config/settings.py`.
2.  Change `forecast_periods` from `12` to `24`.
3.  The `_generate_forecast` method uses `pd.date_range` which will automatically adapt to this new range.

### Scenario C: Troubleshooting "Flat" or "Zero" Forecasts
If the dashboard shows flat lines or zeros:
1.  Check the logs for "Mean adjustment applied".
2.  If `y_mean` (historical data) is 0, the factor `p` becomes 0, flattening the curve. This is expected behavior for products with no history.
3.  Verify if the `.pkl` model file is not corrupted.