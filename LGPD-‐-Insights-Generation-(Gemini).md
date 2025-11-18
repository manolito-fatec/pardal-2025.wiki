# Technical Documentation: AI-Powered Insights Generation Pipeline

## 1\. Overview

This ETL (Extract, Transform, Load) pipeline is designed to generate qualitative and quantitative insights about support tickets. It extracts data from **PostgreSQL**, processes it using **Google Gemini (LLM)**, and stores the actionable results in **MongoDB** for frontend consumption.

**Key Technologies:**

  * **Source:** PostgreSQL
  * **Processing:** DuckDB (Extraction), Pandas (Manipulation), Google Gemini (AI Analysis)
  * **Destination:** MongoDB (`product_insights` collection)
  * **Orchestration:** Custom Python Scheduler

-----

## 2\. Architecture and File Structure

The module is located at `etl-python/src/etl/insights/` and follows a modular responsibility pattern.

### 2.1. Extraction Layer

**File:** `etl-python/src/etl/insights/extractor.py`
**Class:** `InsightsExtractor`

This component is responsible for querying the raw data. It uses **DuckDB** to execute analytical queries against the Postgres database efficiently.

  * **Key Method:** `_build_query()`
      * **Purpose:** Defines the logic for selecting the top tickets. It ranks subcategories by volume and enforces a quota per company (`max_tickets_per_company`).
      * **Maintenance:** Modify this SQL query if you need to change the criteria for which tickets are selected for analysis (e.g., changing the sorting order or filtering by different statuses).
  * **Key Method:** `execute()`
      * **Purpose:** Connects to the DB, runs the query, and saves the results into intermediate CSV files in the `output/insights_data` directory.

### 2.2. Generation Layer (AI Integration)

**File:** `etl-python/src/etl/insights/generator.py`
**Class:** `InsightsGenerator`

This is the core intelligence layer. It reads the CSVs produced by the extractor and interfaces with the Google Gemini API.

  * **Key Method:** `_create_prompt(...)`
      * **Purpose:** Constructs the specific instruction sent to the AI. It injects statistics and raw ticket texts into a "Product Manager" persona.
      * **Maintenance:** **This is the most frequently changed function.** Edit this method to adjust the tone of the AI, change the JSON output schema, or refine the instructions for generating action plans.
  * **Key Method:** `execute()`
      * **Purpose:** Iterates through CSV files, handles API rate limiting/errors, and parses the JSON response.

### 2.3. Loading Layer

**File:** `etl-python/src/etl/insights/loader.py`
**Class:** `InsightsLoader`

  * **Purpose:** Handles the insertion of the generated JSON documents into MongoDB.
  * **Key Logic:** Uses `insert_many` with `ordered=False` to ensure that one failed document does not stop the entire batch.

### 2.4. Orchestration

**File:** `etl-python/src/etl/insights/pipeline.py`
**Class:** `InsightsPipeline`

  * **Purpose:** Ties the Extractor, Generator, and Loader together.
  * **Key Method:** `run()`
      * Controls the flow: `Extractor -> Generator -> Loader`.
      * Handles global error catching and logging.
      * Logs the final summary to the `auditLogs` collection in MongoDB via `_log_final_summary`.

-----

## 3\. Scheduling and execution

**File:** `etl-python/src/etl/scheduler.py`

The pipeline is designed to run as a background daemon.

  * **Schedule:** Every **Monday at 04:00 AM**.
    ```python
    schedule.every().monday.at("04:00").do(run_insights_job)
    ```
  * **Dependency:** The scheduler waits for a specific file signal (`/app/restore_status/restore_complete.signal`) before starting. This ensures the ETL only runs after the database restore process (common in staging/dev environments) is complete.

-----

## 4\. Maintenance Guide

### Scenario A: How to change the AI Prompt?

If the business requires the AI to provide more technical suggestions or change the language of the output:

1.  Open `src/etl/insights/generator.py`.
2.  Locate the `_create_prompt` method.
3.  Modify the f-string template. **Important:** Ensure the instruction "Sua resposta DEVE ser um objeto JSON válido" remains clear to avoid parsing errors.

### Scenario B: How to increase the number of analyzed tickets?

1.  Open `src/config/settings.py`.
2.  Locate `INSIGHTS_ETL_CONFIG`.
3.  Adjust `max_tickets_per_company` or `top_n_subcategories`.

### Scenario C: How to debug API Failures?

1.  Check the application logs. The `InsightsPipeline` catches critical errors.
2.  If the error is `JsonDecodeError`, it usually means the AI returned text outside the JSON structure. Check `generator.py` logic where it strips the response:
    ```python
    json_str = response.text.strip()[response.text.find('{'): response.text.rfind('}') + 1]
    ```

-----

## 5\. Visual Documentation

### 5.1. Data Flow Diagram

```mermaid
flowchart TD
    PG[("PostgreSQL<br/>(Source Data)")]
    DuckDB[("DuckDB Connector")]
    CSV["Intermediate CSV Files"]
    Gemini[("Google Gemini API")]
    Mongo[("MongoDB<br/>(Insights Collection)")]
    
    subgraph Extraction
        PG --> DuckDB
        DuckDB --> CSV
    end
    
    subgraph Generation
        CSV -->|Read Ticket Data| Generator[InsightsGenerator]
        Generator -->|Context + Prompt| Gemini
        Gemini -->|JSON Response| Generator
    end
    
    subgraph Loading
        Generator -->|Parsed Documents| Loader[InsightsLoader]
        Loader --> Mongo
    end
```

### 5.2. Orchestration Sequence

```mermaid
sequenceDiagram
    participant S as Scheduler
    participant P as Pipeline
    participant E as Extractor
    participant G as Generator
    participant API as Gemini API
    participant L as Loader
    participant M as MongoDB

    Note over S: Monday 04:00 AM
    S->>P: run_insights_job()
    activate P
    
    P->>E: execute()
    E->>E: Query Postgres
    E->>E: Save CSVs
    E-->>P: Success
    
    P->>G: execute()
    loop For each CSV File
        G->>API: generate_content(Prompt)
        API-->>G: JSON Response
    end
    G-->>P: List of Insight Documents
    
    P->>L: execute(documents)
    L->>M: insert_many()
    L-->>P: Inserted Count
    
    P->>M: Log Execution Summary
    deactivate P
```

-----

## 6\. Environment Variables

The following variables in `src/config/settings.py` are critical for this pipeline:

  * `GOOGLE_API_KEY`: Required for `InsightsGenerator`.
  * `MONGO_INSIGHTS_DB_NAME`: Default `insights_db`.
  * `MONGO_INSIGHTS_COLLECTION`: Default `product_insights`.
  * `INSIGHTS_ETL_CONFIG`: Dictionary controlling model parameters (`gemini-2.5-flash`) and business rules.