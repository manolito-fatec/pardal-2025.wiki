# Technical Documentation: Data Anonymization Pipeline (ETL)

## 1\. Overview

This project consists of an ETL (Extract, Transform, Load) pipeline developed in Python, focused on **LGPD/GDPR** (General Data Protection Regulation) compliance. The system connects to a PostgreSQL database, identifies sensitive data (PII) using **NER (Named Entity Recognition)** and **Regex**, performs anonymization or physical deletion of columns, and records audit logs in MongoDB.

**Key Technologies:**

  * **Language:** Python
  * **Database (Source/Target):** PostgreSQL
  * **Database (Logs/Audit):** MongoDB
  * **NLP Engine:** Spacy (`pt_core_news_lg`)
  * **Scheduling:** Schedule Library

-----

## 2\. Configuration and Mapping Structure

The project's maintainability is centralized in the settings file. This is the primary contact point for adding new tables or modifying business rules.

### File: `etl-python/src/config/settings.py`

This file defines the anonymization rules via the `TABLES_TO_ANONYMIZE` constant.

**Configuration Object Structure:**
To include a new table in the process, add a dictionary to the `TABLES_TO_ANONYMIZE` list following this pattern:

```python
{
    "table_name": "table_name",
    "pk_column": "table_id_column",    # Mandatory: Primary Key for updates
    "columns_to_delete": ["col1"],     # Optional: Columns to be DROPPED (hard delete)
    "ner_columns": ["free_text"],      # Optional: Use AI (Spacy) to find names
    "regex_columns": ["email", "cpf"]  # Optional: Use Regex for fixed patterns
}
```

-----

## 3\. Core Processing Logic

### File: `etl-python/src/etl/anonymizer.py`

Responsible for the logic regarding data detection and substitution.

**Class: `Anonymizer`**

  * **Attribute `_REGEX_PATTERNS`:** Compiled list of regular expressions. To support new patterns (e.g., Tax IDs, License Plates), insert the new regex here.
  * **Method `anonymize_with_ner`:** Uses Spacy's `pt_core_news_lg` model.
      * *Feature:* Includes automatic fallback. It attempts to load on the **GPU**; if it fails, it loads on the **CPU**.
  * **Method `anonymize_with_regex`:** Iterates over defined patterns and replaces matches with the mask `[DADO PESSOAL ANONIMIZADO]` (ANONYMIZED PERSONAL DATA).

-----

## 4\. Pipeline Orchestration

### File: `etl-python/src/etl/pipeline.py`

Controls the execution flow. The main class is `AnonymizationPipeline`.

**Execution Flow (`run`):**

1.  **Connection:** Opens connection with Postgres (`PostgresConnector`).
2.  **Iteration:** Loops through each configuration in `settings.TABLES_TO_ANONYMIZE`.
3.  **Physical Deletion (`_handle_column_deletion`):**
      * Executes `ALTER TABLE ... DROP COLUMN`.
      * Generates a schema change log in MongoDB.
4.  **Extraction and Transformation (`_extract_and_transform`):**
      * Fetches data in *batches* (Size defined by `BATCH_SIZE` in settings, default 3000).
      * Applies `anonymizer` to configured columns.
      * Detects if data was altered (flag `needs_update`).
5.  **Load (`_load_updates`):**
      * Executes batch `UPDATE` in Postgres.
      * Generates an individual audit log in MongoDB for each modified record.

-----

## 5\. Scheduling and Execution

### File: `etl-python/src/etl/scheduler.py`

Manages when scripts run. Designed to run in the *background* (Daemon).

**Key Functions:**

  * **`wait_for_restore_signal()`:** Safety mechanism. The scheduler stays in a loop ("Blocked") until it finds the file `/app/restore_status/restore_complete.signal`.
      * *Usage:* Ensures the ETL only starts after the database restoration (common scenario in staging environments that are recreated daily).
  * **`run_anonymization_job()`:** Wrapper that instantiates and runs the `AnonymizationPipeline`.
      * *Trigger:* Scheduled for **03:00 AM** daily (`schedule.every().day.at("03:00")`).
      * *Dependency:* If the pipeline fails, the subsequent database backup (`DatabaseBackup`) is skipped.

-----

## 6\. Logs and Audit Infrastructure

### File: `etl-python/src/config/setup_mongo.py`

Idempotent initialization script for MongoDB. Should be executed at application deploy or startup.

**Function: `setup_audit_logs()`**

  * Creates the `auditLogs` collection.
  * **TTL (Time To Live):** Creates an `expireAfterSeconds` index for automatic log retention for **5 years** (`FIVE_YEARS_IN_SECONDS`).
  * **Indexes:** Creates compound indexes to optimize audit queries by `actor.userId`, `scriptName`, and `service`.

-----

## 7\. Quick Maintenance Guide

### How to add a new table to be anonymized?

1.  Open `src/config/settings.py`.
2.  Locate the `TABLES_TO_ANONYMIZE` list.
3.  Insert the dictionary with the table name and target columns.
4.  Restart the scheduler service.

### The AI model is not detecting names correctly. What to do?

1.  Check `src/etl/anonymizer.py`.
2.  The current model is `pt_core_news_lg`.
3.  You can switch to a *transformer* model (e.g., `pt_core_news_trf`) for higher accuracy by changing the loading string in `spacy.load()`. *Warning: This will drastically increase RAM and CPU usage.*

### The process is too slow. How to optimize?

1.  In `src/config/settings.py`, adjust `BATCH_SIZE`.
      * *Current:* 3000.
      * *Action:* Increasing it consumes more RAM but reduces DB I/O. Decreasing it saves RAM.
2.  Check if the GPU is being activated in the logs (`GPU activated`). If not, check the `spacy[cuda]` installation in the Dockerfile/environment.

### How to manually run it for testing?

Since the code is modular, you can create a temporary Python script in the root directory:

```python
from etl.pipeline import AnonymizationPipeline
pipeline = AnonymizationPipeline()
pipeline.run()
```