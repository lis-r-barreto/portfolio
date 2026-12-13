---
title: "Financial ML Systems Platform (FTI Architecture & Google Cloud MLOps)"
description: "Production-oriented, containerized Feature, Training, and Inference (FTI) pipelines for banking credit risk, fraud detection, and churn using Feast, Apache Airflow, LightGBM/ONNX, DVC, MLflow 3, FastAPI, Prometheus, and Grafana."
date: 2026-12-13
tags: ["MLOps", "FTI Pipelines", "Feast", "Apache Airflow", "MLflow", "LightGBM", "ONNX", "FastAPI", "Prometheus", "Grafana", "DVC", "Docker", "Hexagonal Architecture"]
---

A containerized, multi-repository **Financial ML Systems Platform** built to prevent four recurring failure modes in banking ML: **training-serving skew**, **temporal data leakage**, **unverified model promotion**, and **tightly coupled monolithic pipelines**.

The architecture synthesizes two canonical blueprints:

1. **Hopsworks FTI Pipelines** (*[From MLOps to ML Systems with Feature/Training/Inference Pipelines](https://www.hopsworks.ai/post/mlops-to-ml-systems-with-fti-pipelines)*): Strict physical separation into independent **Feature (F)**, **Training (T)**, and **Inference (I)** repositories that communicate exclusively through stateful contracts — the **Feature Store** (Feast) and the **Model Registry** (MLflow 3).
2. **Google Cloud MLOps Level 1 & 2** (*[MLOps: Continuous Delivery and Automation Pipelines in Machine Learning](https://docs.cloud.google.com/architecture/mlops-continuous-delivery-and-automation-pipelines-in-machine-learning)*): Modular containerized pipelines, reproducible artifacts (`DVC` + `GIT_SHA` + `DVC_LOCK_HASH` + `feature_schema_hash`), automated data/quality/parity/fairness gates, alias-driven promotion (`@challenger` → `@champion` / `@previous`), and production observability.

> **Scope & Status:** All three repositories (`ml-system-feature-pipeline`, `ml-system-training-pipeline`, and `ml-system-inference-pipeline`) are implemented, containerized in Docker Compose, and verified under automated GitHub Actions CI (`ruff`, `mypy --strict`, `pytest`, and GitFlow governance checks). Because this is a local Docker Compose reference implementation, Section 6 explicitly audits what is fully covered, partially covered, or outside local PoC scope relative to the two inspiring articles.

---

## 1. End-to-End System Architecture

In monolithic ML codebases, feature engineering, model training, and serving become tightly coupled, causing **training-serving skew**, **temporal data leakage**, and fragile deployments. This platform enforces clean FTI boundaries across three separate repositories:

```mermaid
flowchart TB
  subgraph F["1. Feature Pipeline — ml-system-feature-pipeline"]
    direction LR
    SIM["Data Sources<br/>(Simulator &amp; CSV)"] --> AF["Airflow DAG Factory<br/>(Batch &amp; 5m Micro-Batch)"] --> VAL["Causal Aggr. (t - 1)<br/>Pandera + SHA-256"]
  end

  subgraph FS["Stateful Contract 1 — Feast Feature Store"]
    direction LR
    OFF[("Offline Store<br/>Parquet")]
    ON[("Online Store<br/>SQLite Low-Latency")]
  end

  subgraph T["2. Training Pipeline — ml-system-training-pipeline"]
    direction LR
    READ["Feast Read-Only<br/>Point-in-Time Snapshot"] --> TRAIN["TabularPreprocessor<br/>+ LightGBM / ONNX"] --> GATES["Automated Gates<br/>Quality, Parity, Fairness"]
  end

  subgraph MR["Stateful Contract 2 — MLflow 3 Model Registry (v3.18.0)"]
    REG[("LoggedModels, @mlflow.trace &amp; Aliases<br/>@challenger → @champion / @previous<br/>model.onnx + plain-dict preprocessor.joblib")]
  end

  subgraph I["3. Inference Pipeline — ml-system-inference-pipeline"]
    direction LR
    API["FastAPI + ONNX Runtime (:8000)<br/>&amp; Batch Scorer CLI"] --> SINK["Online JSONL Sink &amp;<br/>Batch Parquet / JSON / HTML"]
    API --> OBS["Prometheus (:9090) →<br/>Grafana (:3000) Golden Signals + ML"]
  end

  VAL --> OFF
  VAL -->|"real_time"| ON
  OFF -->|"feast_data (:ro)"| READ
  GATES -->|"register &amp; promote"| REG
  REG -->|"latest / @champion ONNX"| API
  OFF -->|"feast_data (:ro) batch"| API
  ON -->|"feast_data (:ro) online"| API
```

### Architectural Principles Applied

| Principle | Hopsworks FTI / Google MLOps Reference | Concrete Implementation in This Platform |
| :--- | :--- | :--- |
| **FTI Repository Isolation & Zero T↔I Coupling** | Independent F, T, and I lifecycles | Separate Git repositories, Dockerfiles, and `pyproject.toml` dependencies. `I` has **zero** dependency on `financial-training-pipeline`, `lightgbm`, `onnxmltools`, or `skl2onnx`; `T` serializes a plain-dict `preprocessor.joblib` (`format_version: 2`) loaded by `InferencePreprocessor` in `I`. |
| **Unencoded Feature Storage** | Store raw/reusable features; encode in T & I | Feast stores unencoded features; `TabularPreprocessor` is fit strictly on the training split and bundled alongside `model.onnx` for identical replay in `I`. |
| **Dual-Path Feast Consumption** | Historical offline joins & low-latency online lookups | Shared `financial-feature-store` (`read_only=True`) exposes `get_historical_features()` for `T` and batch `I`, and `get_online_features()` for `real_time/fraud` `I`. |
| **Point-in-Time / Causal Safety** | Prevent temporal leakage | Rolling card-window aggregations (`1d`, `7d`, `30d`) are strictly causal (`t - 1`) and validated pre-ingestion with Pandera and SHA-256 `schema_hash`. |
| **Automated MLOps Gates** | Google MLOps Level 1/2 validation gates | Training registers every run as `@challenger` and promotes to `@champion` only after passing quality, convergence, `NaN/Inf`, value-skew, ONNX parity, smoke check, cohort fairness, and Champion-vs-Challenger gates. |
| **Observability & Prediction Sink** | Lineage, Four Golden Signals & score logging | MLflow 3 records `GIT_SHA`, `DVC_LOCK_HASH`, `feature_view_version`, `feature_schema_hash`, and `@mlflow.trace` spans; Inference exposes Prometheus + Grafana (Four Golden Signals + ML metrics) and an append-only JSONL prediction sink. |

---

## 2. Domain & Store-Type Matrix

All three repositories mirror the exact same four `(store_type, domain)` combinations, modeled after real-world financial ML workloads:

| Store Type | Domain | Airflow Schedule | Feast Materialization | Model Name (Target) | Inference Serving Mode | Entity Keys |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `batch` | `credit` | `@daily` | Offline Parquet | `credit_risk_batch` (`default_label`) | Batch + On-Demand API (`feast_offline`) | `application_id`, `customer_id` |
| `batch` | `fraud` | `@daily` | Offline Parquet | `fraud_batch` (`fraud_label`) | Batch + On-Demand API (`feast_offline`) | `cc_num`, `customer_id` |
| `batch` | `churn` | `@daily` | Offline Parquet | `churn_batch` (`churn_label`) | Batch + On-Demand API (`feast_offline`) | `customer_id` |
| `real_time` | `fraud` | `*/5 * * * *` | Offline Parquet + SQLite Online | `fraud_online` (`fraud_label`) | Real-Time Online API (`feast_online`) | `cc_num`, `customer_id` |

Each domain also has a dedicated validation notebook in `ml-system-training-pipeline` (`01_batch_credit_training.ipynb`, `02_batch_fraud_training.ipynb`, `03_batch_churn_training.ipynb`, and `04_realtime_fraud_training.ipynb`).

---

## 3. Repository 1: `ml-system-feature-pipeline` (Feature Pipeline)

The **Feature Pipeline** owns data ingestion, causal feature engineering, schema/drift validation, and materialization into **Feast**. It contains zero training or model-serving dependencies.

### Internal Architecture (Hexagonal Ports & Adapters)

```mermaid
flowchart TB
  subgraph Entry["Orchestration Layer"]
    direction LR
    DAG["Airflow DAG Factory<br/>(dags/feature_ingest.py)"]
    DVC_F["DVC Pipeline<br/>(feast_apply → feature_ingest)"]
  end

  subgraph Core["Domain &amp; Validation Core"]
    direction LR
    REG_F["Domain Registry<br/>(4 store × domain pairs)"] --> AGG["Causal Window Aggs<br/>(1d, 7d, 30d at t - 1)"] --> VAL_F["Pandera + SHA-256<br/>+ Drift Metrics"]
  end

  PORT(["Hexagonal Port: FeatureStore Protocol"])

  subgraph Adapters["Storage Adapters"]
    direction LR
    FEAST[("FeastFeatureStore<br/>Parquet Offline + SQLite Online")]
    MEM[("InMemoryFeatureStore<br/>Fast Offline Unit Tests")]
  end

  DAG --> REG_F
  DVC_F --> REG_F
  VAL_F --> PORT
  PORT --> FEAST
  PORT --> MEM
```

### Key Engineering Decisions (`ADR-001`)

- **Hexagonal Decoupling:** `InMemoryFeatureStore` enables fast, deterministic unit tests without Docker or Feast infrastructure, while `FeastFeatureStore` handles Parquet offline storage and SQLite online materialization.
- **`read_only=True` Consumer Mode & `py.typed`:** Allows downstream `Training` and `Inference` containers to mount `feast_data:ro` using an ephemeral consumer `registry.db` so `FileSource` paths resolve cleanly without write permissions on the shared volume.
- **Low-Latency Online Lookup (`get_online_features()`):** Added to the `FeatureStore` port and `FeastFeatureStore` adapter so `real_time/fraud` inference queries Feast's SQLite Online Store directly.
- **Feast Entities & Feature Views:** Defined around `customer`, `credit_card`, and `loan_application` entities, exposing `customer_profiles`, `card_window_aggs`, `card_window_aggs_by_customer`, `credit_applications`, and `credit_applications_by_customer`.
- **Pre-Ingestion Data Quality & Drift:** Every batch passes **Pandera** schema/invariant checks and deterministic **SHA-256 `schema_hash`** verification before reaching Feast, while emitting `standardized_mean_shift` and `total_variation_distance` drift metrics.
- **Airflow DAG Factory:** `dags/feature_ingest.py` dynamically generates one unpaused DAG per `(store_type, domain)` pair (`<store_type>_<domain>_feature_pipeline`) backed by PostgreSQL (`LocalExecutor`), Dataset outlets, and a shared `feast_data` Docker volume (`uid=50000, gid=0`).

### Feature Pipeline in Action

![Airflow Domain DAGs](/portfolio/img/ml-systems/airflow-dags.png)
*Airflow UI showing the four domain-oriented feature pipeline DAGs (`batch` daily and `real_time` 5-minute micro-batch).*

![Airflow Real-Time Fraud Micro-Batch Run](/portfolio/img/ml-systems/airflow-dag-run.png)
*Execution graph of the `real_time_fraud_feature_pipeline` micro-batch DAG.*

![Feast Feature Store UI](/portfolio/img/ml-systems/feast-ui.png)
*Feast UI inspecting registered entities and unencoded feature views.*

---

## 4. Repository 2: `ml-system-training-pipeline` (Training Pipeline)

The **Training Pipeline** consumes unencoded point-in-time feature snapshots from Feast (mounting `ml-system-feature-pipeline_feast_data` read-only via `:ro`), trains **LightGBM** models, exports **ONNX** artifacts, enforces automated validation gates, and manages model lifecycle states in **MLflow 3**.

### Training, Gate Verification & Promotion Flow

```mermaid
flowchart TB
  subgraph Train["1. Data, Skew Check &amp; Model Training"]
    direction LR
    FS_RO[("FeastFeatureStore (:ro)<br/>Point-in-Time Snapshot")] --> SPLIT["Temporal Split +<br/>check_value_skew()"] --> PREP["TabularPreprocessor<br/>(Train Split Only)"] --> LGBM["LGBMClassifier<br/>→ ONNX + Smoke Check"]
  end

  subgraph Gates["2. Automated MLOps Validation Gates"]
    direction LR
    G1["Quality, Convergence &amp; Fin.<br/>AUC ≥ 0.75 | Recall ≥ 0.65 | Brier &lt; 0.25"]
    G2["ONNX Parity &amp; Value-Skew<br/>Max Diff &lt; 1e-5 | Smoke OK"]
    G3["Cohort Fairness &amp; Champion<br/>Recall ≥ 0.50 | Gap ≤ 0.25 | Tie 0.005"]
  end

  subgraph Registry["3. MLflow 3 Audit &amp; Alias Promotion"]
    direction LR
    CHAL["Register @challenger<br/>LoggedModel + @mlflow.trace + Report"]
    REJECT["Any Gate Fails<br/>Keep @challenger Only (No Promotion)"]
    PROM["All Gates Pass<br/>Promote @challenger → @champion / @previous"]
  end

  LGBM --> G1
  LGBM --> G2
  LGBM --> G3
  G1 --> CHAL
  G2 --> CHAL
  G3 --> CHAL
  CHAL -->|"all gates pass"| PROM
  CHAL -.->|"gate failed"| REJECT
```

### Key Engineering Decisions (`ADR-001`)

- **Zero-Duplication Shared Package:** Depends directly on `financial-feature-store` (`../ml-system-feature-pipeline`) via `uv.sources` and Docker Compose `additional_contexts: feature_store`. Feature contracts and adapters are never copy-pasted.
- **Decoupled Plain-Dict Preprocessor (`format_version: 2`):** `TabularPreprocessor` is fit strictly on the temporal training split and serialized via `joblib` as a plain Python dictionary (`transformer`, `input_columns`, `feature_names`, `target_column`, `fitted_at`) alongside `model.onnx`, allowing `Inference` to replay identical transformations without importing `financial-training-pipeline`.
- **Automated Validation & Fairness Gates (`configs/credit_risk.yaml` & `gates.py`):**
  - **Pre-Training Value-Skew (`check_value_skew`):** Checks split size (`min_rows_per_split: 10`), target classes, `max_null_rate: 0.50`, `+/-Inf`, `max_numeric_z_shift: 3.5`, and `max_categorical_tvd: 0.45`.
  - **Predictive Quality & Convergence:** `min_roc_auc: 0.75`, `min_default_recall: 0.65`, `max_brier_score: 0.25`, decreasing `binary_logloss`, and finite predictions.
  - **Runtime Parity & Smoke Check:** `max_onnx_diff: 1.0e-5` between native LightGBM and `onnxruntime`, plus an ONNX serving smoke check.
  - **Cohort Fairness & Champion Non-Regression:** Evaluates `income_tier` and `home_ownership` slices (`min_slice_samples: 5`, `min_cohort_recall: 0.50`, `max_cohort_recall_gap: 0.25`) and verifies non-regression against the current `@champion` (`tie_tolerance: 0.005`). Every fitted run is logged as `@challenger` for auditability; `@champion` promotion happens only when all gates pass.
- **MLflow 3 Observability, JupyterLab & Localhost Security:** Every run logs parameters, metrics, boolean gate flags, `validation_report.json`, native `LoggedModel`s, and `@mlflow.trace` step spans. A dedicated Dockerized **JupyterLab** service (`make notebook`) provides per-domain validation notebooks (`01`–`04`), and both MLflow (`127.0.0.1:5000`) and JupyterLab (`127.0.0.1:8888`) bind exclusively to localhost.

### Training Pipeline in Action

![MLflow Training Runs](/portfolio/img/ml-systems/mlflow-runs.png)
*MLflow UI tracking domain training runs, metrics, and gate outcomes.*

![MLflow Model Registry](/portfolio/img/ml-systems/mlflow-registry.png)
*MLflow Model Registry with versioned models and `@champion` / `@challenger` promotion aliases.*

![MLflow Execution Traces](/portfolio/img/ml-systems/mlflow-traces.png)
*MLflow 3 `@mlflow.trace` spans capturing step-by-step pipeline execution.*

![JupyterLab Per-Training Notebook](/portfolio/img/ml-systems/jupyter-notebook.png)
*Dockerized JupyterLab environment validating trained models and Feast features.*

---

## 5. Repository 3: `ml-system-inference-pipeline` (Inference Pipeline)

The **Inference Pipeline** completes the FTI triad as a standalone, **ONNX-only** serving layer (**FastAPI + ONNX Runtime + Domain-Oriented Batch Scorer**) with **Prometheus** and **Grafana** observability. It has zero build or runtime dependency on `ml-system-training-pipeline` or training libraries (`lightgbm`, `onnxmltools`, `skl2onnx`).

### Inference, Dual-Path Feast & Observability Architecture

```mermaid
flowchart TB
  subgraph Upstream["Upstream Stateful Contracts (Read-Only)"]
    direction LR
    FS_I[("FeastFeatureStore (:ro)<br/>SQLite Online + Parquet Offline")]
    MLF_I[("MLflow Model Registry<br/>http://mlflow:5000<br/>model.onnx + preprocessor.joblib")]
  end

  subgraph Serve["Inference Serving Layer (UID 50000, ONNX Runtime Only)"]
    direction LR
    CONS["FeatureConsumer<br/>(online / offline / backfill)"]
    LOAD["Thread-Safe ModelLoader<br/>(Hot-Reload + InferencePreprocessor)"]
    API_I["FastAPI API (:8000)<br/>POST /predict/{model_name}"]
    BATCH_I["Batch Scorer CLI (serve-batch)<br/>&amp; POST /predict/batch/credit-risk"]
  end

  subgraph Outputs["Prediction Sinks &amp; Observability"]
    direction LR
    SINK_ON["OnlinePredictionSink<br/>Append-only JSONL"]
    SINK_B["Batch Artifacts<br/>Parquet + JSON + HTML"]
    PROM["Prometheus (:9090)<br/>5s scrape /metrics"] --> GRAF["Grafana (:3000)<br/>Four Golden Signals + ML"]
  end

  FS_I --> CONS
  MLF_I --> LOAD
  CONS --> API_I
  LOAD --> API_I
  FS_I --> BATCH_I
  LOAD --> BATCH_I
  API_I --> SINK_ON
  BATCH_I --> SINK_B
  API_I --> PROM
```

### Key Engineering Decisions (`ADR-001` & `docs/api-contract.md`)

- **Zero Code Coupling to Training:** `MlflowModelReader` queries `http://mlflow:5000` over the external Docker network `ml-system-training-pipeline_default` (with an optional `--profile mlflow` fallback mounting the shared `mlflow_data` volume if the training stack is stopped) and downloads only `bundle/model.onnx` and `bundle/preprocessor.joblib`, loaded via `InferencePreprocessor` and `onnxruntime` (`CPUExecutionProvider`).
- **Dual-Path Feature Retrieval (`FeatureConsumer`):** Routes `real_time` (`fraud_online`) to Feast's SQLite Online Store via `get_online_features()` (~10 ms observed end-to-end latency in local Docker) and `batch` domains to `get_historical_features()`. Supports automatic backfill of secondary entity keys (`customer_id` from `application_id` or `cc_num`), per-row `feature_overrides`, and inline unencoded `features`.
- **Model Resolution & Zero-Downtime Hot-Reload:** Defaults to `MODEL_RESOLUTION_MODE=latest` (also supporting `champion` and `champion_or_latest` via environment variable) with thread-safe hot-reload via `POST /models/reload` (`make reload-models`). Exposes `GET /health`, `GET /ready`, `GET /models`, `GET /models/{model_name}/sample-entities`, `POST /models/reload`, `POST /predict/{model_name}`, `POST /predict/batch/credit-risk`, and `GET /metrics`.
- **Batch Outputs & Online Prediction Sink:** `CreditRiskBatchScorer` validates inputs and outputs against Pandera schemas and atomically writes versioned Parquet, `latest_predictions.parquet`, `portfolio_summary.json`, and `portfolio_report.html`. `fraud_batch` and `churn_batch` write versioned Parquet and `summary.json`. Every online prediction is appended to `/app/artifacts/predictions/online/<model_name>/predictions.jsonl`.
- **Security Hardening:** Both `docker/Dockerfile.api` and `docker/Dockerfile.serve` run as non-root `appuser` (`UID/GID 50000`, matching `feast_data` ownership, `/usr/sbin/nologin`). All exposed ports (`8000`, `9090`, `3000`) bind strictly to `127.0.0.1`. `model_name` inputs are validated against `^[a-zA-Z0-9][a-zA-Z0-9_.-]{0,127}$` to prevent MLflow filter injection, and HTTP 500 errors are sanitized.
- **Observability (Four Golden Signals + ML Lifecycle):** Prometheus (`v3.2.1`) scrapes `api:8000/metrics` every 5 seconds; Grafana (`11.5.2`) auto-provisions the datasource and the **Financial ML Inference API — Four Golden Signals & ML Overview** dashboard:
  - **Four Golden Signals:** HTTP **Latency** (`inference_http_request_duration_seconds` segmented by `status_class`: `2xx`/`4xx`/`5xx`), **Traffic** (`inference_http_requests_total`), **Errors** (`4xx`/`5xx` % + `inference_errors_total`), and **Saturation** (CPU %, RSS memory, open FDs %, `inference_http_requests_in_progress`).
  - **ML Lifecycle:** `inference_stage_duration_seconds` (`feature_fetch` vs. `onnx_inference` vs. `total`), `inference_predictions_total` (by model, version, predicted class, and risk band), `inference_prediction_probability`, `inference_model_loaded_version`, `inference_model_reloads_total`, `inference_batch_runs_total` / `inference_batch_rows_scored`, and `inference_prediction_sink_records_total`.

### Inference Pipeline in Action

![FastAPI Swagger UI](/portfolio/img/ml-systems/fastapi-swagger.png)
*FastAPI OpenAPI/Swagger UI exposing system, model registry, online prediction, and batch credit-risk routes.*

![Live Real-Time Fraud Prediction](/portfolio/img/ml-systems/fastapi-predict-online.png)
*Live `POST /predict/fraud_online` execution retrieving features from Feast SQLite Online Store and scoring via ONNX Runtime.*

![Prometheus Targets](/portfolio/img/ml-systems/prometheus-targets.png)
*Prometheus scraping the containerized Inference API `/metrics` endpoint every 5 seconds.*

![Grafana Four Golden Signals](/portfolio/img/ml-systems/grafana-golden-signals.png)
*Grafana dashboard tracking HTTP Latency, Traffic, Errors, and Saturation (Four Golden Signals).*

![Grafana ML Inference and Model Lifecycle](/portfolio/img/ml-systems/grafana-ml-lifecycle.png)
*Grafana ML Lifecycle panels tracking `feature_fetch` vs. `onnx_inference` latency, risk-band predictions, score distribution, and loaded MLflow model versions.*

---

## 6. Coverage Against Reference Blueprints (Honest Scope Audit)

To keep documentation strictly grounded in what exists in the three repositories, below is an explicit audit against the two blueprints that inspired this platform.

### Hopsworks FTI Pipelines

- **Covered:**
  - Strict physical isolation of **Feature**, **Training**, and **Inference** into separate repositories, Dockerfiles, and dependency graphs (`I` has zero dependency on `T`).
  - Communication exclusively through stateful storage contracts (**Feast** and **MLflow 3**).
  - Unencoded feature storage in Feast paired with train-split-fitted preprocessing (`TabularPreprocessor` → plain-dict `preprocessor.joblib`) replayed identically during inference.
  - Causal `t - 1` aggregations, pre-ingestion Pandera + SHA-256 validation, offline point-in-time historical joins, low-latency SQLite online lookups, batch + online inference, and an append-only prediction sink.
- **Partially Covered / Explicit PoC Trade-offs:**
  - `real_time/fraud` uses 5-minute Airflow micro-batches (`*/5 * * * *`) rather than a continuous sub-second streaming engine (Kafka + Flink/Spark Streaming).
  - Storage adapters use local Parquet (offline) and SQLite (online) rather than distributed cloud warehouses + Redis.
  - The online prediction sink logs predictions locally to JSONL; an automated ground-truth label join feeding back into Feast is not implemented.

### Google Cloud MLOps (Levels 1 & 2)

| Capability in Reference Article | Status | What Exists in the Repositories |
| :--- | :--- | :--- |
| **Modular, containerized pipelines (Level 1)** | **Covered** | Independent Dockerized Feature, Training, and Inference pipelines; notebooks restricted to exploration/validation (`make notebook`). |
| **Feature Store (Level 1)** | **Covered** | Feast Offline (Parquet) and Online (SQLite) stores, mounted `:ro` by Training and Inference. |
| **Automated Data Validation (Level 1)** | **Covered** | Pandera invariants + SHA-256 `schema_hash` + batch drift metrics in `F`; pre-training `check_value_skew()` in `T`; Pandera input/output schemas in `CreditRiskBatchScorer` (`I`). |
| **Automated Model Validation & Champion Gate (Level 1)** | **Covered** | Quality, convergence, `NaN/Inf`, ONNX parity, smoke check, cohort fairness, and Champion-vs-Challenger non-regression gating `@champion` promotion. |
| **ML Metadata & Model Registry (Level 1)** | **Covered** | MLflow 3 tracking parameters, metrics, gate flags, `validation_report.json`, `LoggedModel`s, `@mlflow.trace`, lineage tags (`GIT_SHA`, `DVC_LOCK_HASH`, `dataset_sha256`, `feature_schema_hash`), and aliases. |
| **Scheduled Pipeline Orchestration (Level 1)** | **Partial** | Feature ingestion runs on Airflow schedules (with Dataset outlets); Training and Batch Inference are reproducible via `DVC` (`dvc.yaml`, `params.yaml`) + Docker Compose (`make train-all`, `make serve-batch-all`), without Airflow DAGs or event triggers chaining F → T → I. |
| **Serving & Operational/ML Monitoring (Level 1/2)** | **Partial** | FastAPI ONNX serving with hot-reload (`POST /models/reload`), Prometheus + Grafana (Four Golden Signals + ML metrics), and JSONL sink exist; automated alerting rules and drift-triggered **Continuous Training (CT)** retraining loops are **not implemented**. |
| **CI for Pipeline Code (Level 2)** | **Covered** | GitHub Actions `ci.yml` across all 3 repos (`ruff`, `mypy --strict`, `pytest`, Conventional Branch/PR checks) and `pr-promotion.yml` (automated PR creation and SemVer release tagging with manual merge). |
| **CD of Pipelines & Models (Level 2)** | **Not Covered (Local PoC Scope)** | `pr-promotion.yml` is explicitly non-deploying; containers run locally via Docker Compose, model reloads are triggered manually (`make reload-models`), and there is no cloud registry push, Kubernetes/Cloud Run deployment, or canary/shadow rollout. |

---

## 7. Engineering Standards, Trade-offs & Repositories

All three repositories enforce consistent software engineering standards:

- **Packaging & Runtime:** Python 3.12+, `uv`, `hatchling`, `Makefile`, and `Docker Compose`.
- **Static Analysis & Automated Tests:** `ruff` (lint + format), `mypy --strict`, `pre-commit`, and `pytest`. Feature and Training split tests into `tier1_features`, `tier3_ml_apps`, and `governance`; Inference runs API, batch-scorer (with synthetic ONNX fixtures), and `governance` test suites — all enforced in `make check` and GitHub Actions CI.
- **Reproducibility & Governance:** `DVC` (`dvc.yaml`, `params.yaml`), Architecture Decision Records (`docs/adr/ADR-001-*.md`), and automated **GitFlow** branch/PR validation (`main`, `develop`, `release/v*`, `feature/*`).

### Explicit Trade-offs (`ADR-001` Across F, T, I)

- **Freshness vs. Operational Complexity:** `real_time/fraud` runs as a 5-minute Airflow micro-batch (`*/5 * * * *`) rather than a long-running streaming daemon. For sub-second freshness in production, only `real_time` ingestion moves to Kafka + Flink/Spark Streaming writing to Feast's online store while `batch` DAGs stay on Airflow.
- **Swappable Storage Adapters:** The local PoC runs Feast with Parquet (offline) and SQLite (online). Because domain logic depends on the `FeatureStore` port, migrating to BigQuery/Snowflake/Delta + Redis changes only the adapter layer.
- **Local Cross-Repo Compose Wiring:** Docker builds for `T` and `I` reference `../ml-system-feature-pipeline` via `additional_contexts: feature_store`, and `I` reads the external `ml-system-feature-pipeline_feast_data` volume and `ml-system-training-pipeline_default` network (with a `--profile mlflow` fallback when the training stack is stopped).

## Repositories

- **Feature Pipeline:** [ml-system-feature-pipeline](https://github.com/lis-r-barreto/ml-system-feature-pipeline)
- **Training Pipeline:** [ml-system-training-pipeline](https://github.com/lis-r-barreto/ml-system-training-pipeline)
- **Inference Pipeline:** [ml-system-inference-pipeline](https://github.com/lis-r-barreto/ml-system-inference-pipeline)
