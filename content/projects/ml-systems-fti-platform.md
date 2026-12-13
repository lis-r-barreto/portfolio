---
title: "Financial ML Systems Platform (FTI Architecture & Google Cloud MLOps)"
description: "Production-oriented, containerized Feature, Training, and Inference (FTI) pipelines for banking credit risk, fraud detection, and churn using Feast, Airflow, LightGBM/ONNX, DVC, and MLflow."
date: 2026-12-12
tags: ["MLOps", "FTI Pipelines", "Feast", "Apache Airflow", "MLflow", "LightGBM", "ONNX", "DVC", "Docker", "Hexagonal Architecture"]
---

A containerized, multi-repository **Financial ML Systems Platform** built to prevent the four most common failure modes in banking ML: **training-serving skew**, **temporal data leakage**, **unverified model promotion**, and **tightly coupled monolithic pipelines**.

The architecture synthesizes two canonical blueprints:

1. **Hopsworks FTI Pipelines** (*[From MLOps to ML Systems with Feature/Training/Inference Pipelines](https://www.hopsworks.ai/post/mlops-to-ml-systems-with-fti-pipelines)*): Strict physical separation into independent **Feature (F)**, **Training (T)**, and **Inference (I)** repositories that communicate exclusively through stateful contracts — the **Feature Store** (Feast) and the **Model Registry** (MLflow 3).
2. **Google Cloud MLOps Level 1 & 2** (*[MLOps: Continuous Delivery and Automation Pipelines in Machine Learning](https://docs.cloud.google.com/architecture/mlops-continuous-delivery-and-automation-pipelines-in-machine-learning)*): Automated orchestration (`Airflow` + `DVC`), reproducible lineage (`GIT_SHA`, `DVC_LOCK_HASH`, `schema_hash`), automated quality/parity/fairness gates, and alias-driven promotion (`@challenger` → `@champion`).

> **Scope & Status:** `ml-system-feature-pipeline` and `ml-system-training-pipeline` are implemented, containerized, and verified under strict CI/quality gates. `ml-system-inference-pipeline` is the next phase to close the end-to-end FTI loop.

---

## 1. End-to-End System Architecture

In traditional monolithic ML codebases, feature engineering, model training, and serving become tightly coupled, causing **training-serving skew**, **temporal data leakage**, and fragile deployments. This platform enforces clean FTI boundaries across separate repositories:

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

  subgraph MR["Stateful Contract 2 — MLflow 3 Model Registry"]
    REG[("LoggedModels, @mlflow.trace &amp; Aliases<br/>@challenger → @champion / @previous")]
  end

  subgraph I["3. Inference Pipeline — ml-system-inference-pipeline (Next Phase)"]
    direction LR
    SERVE["Batch &amp; Real-Time Scoring<br/>(ONNX Runtime)"] --> MON["Prediction Logging &amp;<br/>Drift Retrain Trigger"]
  end

  VAL --> OFF
  VAL -->|"real_time"| ON
  OFF -->|"feast_data (:ro)"| READ
  GATES -->|"all gates pass"| REG
  REG -->|"@champion ONNX"| SERVE
  ON -->|"low-latency features"| SERVE
  MON -.->|"MLOps Level 2 trigger"| AF
```

### Architectural Principles Applied

| Principle | Hopsworks FTI / Google MLOps Reference | Concrete Implementation in This Platform |
| :--- | :--- | :--- |
| **FTI Repository Isolation** | Independent F, T, and I lifecycles | Separate Git repositories, Dockerfiles, and `pyproject.toml` dependency boundaries. |
| **Unencoded Feature Storage** | Store raw/reusable features; encode in T & I | Feast stores unencoded features; `TabularPreprocessor` is fit on the train split and bundled with the model. |
| **Zero-Duplication Contracts** | Shared feature schemas across pipelines | Training depends on `financial-feature-store` for `FeatureStore` ports, `DOMAIN_REGISTRY`, and contracts. |
| **Point-in-Time / Causal Safety** | Prevent temporal leakage | Rolling card-window aggregations (`1d`, `7d`, `30d`) are strictly causal (`t - 1`) and validated pre-ingestion. |
| **Automated MLOps Gates** | Google MLOps Level 1/2 CI/CT gates | Training promotes to `@challenger` / `@champion` only after passing quality, ONNX parity, skew, and fairness gates. |
| **Full Lineage & Observability** | Metadata & artifact tracking | Every MLflow run records `GIT_SHA`, `DVC_LOCK_HASH`, `feature_view_version`, `feature_schema_hash`, and `@mlflow.trace` spans. |

---

## 2. Domain & Store-Type Matrix

Both implemented repositories mirror the exact same four `(store_type, domain)` combinations, modeled after real-world financial ML workloads:

| Store Type | Domain | Airflow Schedule | Feast Materialization | Model Name | Target | Training Notebook |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `batch` | `credit` | `@daily` | Offline Parquet | `credit_risk_batch` | `default_label` | `01_batch_credit_training.ipynb` |
| `batch` | `fraud` | `@daily` | Offline Parquet | `fraud_batch` | `fraud_label` | `02_batch_fraud_training.ipynb` |
| `batch` | `churn` | `@daily` | Offline Parquet | `churn_batch` | `churn_label` | `03_batch_churn_training.ipynb` |
| `real_time` | `fraud` | `*/5 * * * *` | Offline Parquet + SQLite Online | `fraud_online` | `fraud_label` | `04_realtime_fraud_training.ipynb` |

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

- **Hexagonal Decoupling:** `InMemoryFeatureStore` enables fast, deterministic unit tests without Docker or Feast infrastructure, while `FeastFeatureStore` handles production-like Parquet offline storage and SQLite online materialization.
- **Feast Entities & Feature Views:** Defined around `customer`, `credit_card`, and `loan_application` entities, exposing `customer_profiles`, `card_window_aggs`, `card_window_aggs_by_customer`, `credit_applications`, and `credit_applications_by_customer`.
- **Pre-Ingestion Data Quality & Drift:** Every batch passes **Pandera** schema/invariant checks and deterministic **SHA-256 `schema_hash`** verification before reaching Feast, while emitting `standardized_mean_shift` and `total_variation_distance` drift metrics.
- **Airflow DAG Factory:** `dags/feature_ingest.py` dynamically generates one unpaused DAG per `(store_type, domain)` pair (`<store_type>_<domain>_feature_pipeline`) backed by PostgreSQL (`LocalExecutor`) and a shared `feast_data` Docker volume (`uid=50000, gid=0`).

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
  subgraph Train["1. Data &amp; Model Training"]
    direction LR
    FS_RO[("FeastFeatureStore (:ro)<br/>Point-in-Time Snapshot")] --> PREP["Temporal Split &amp;<br/>TabularPreprocessor"] --> LGBM["LGBMClassifier<br/>→ ONNX Export"]
  end

  subgraph Gates["2. Automated MLOps Validation Gates"]
    direction LR
    G1["Quality Gate<br/>AUC ≥ 0.75 | Recall ≥ 0.65<br/>Brier ≤ 0.25"]
    G2["ONNX Parity &amp; Skew<br/>Max Diff ≤ 1e-5"]
    G3["Cohort Fairness Gate<br/>Recall ≥ 0.50 | Gap ≤ 0.25"]
  end

  subgraph Registry["3. Promotion &amp; MLflow 3 Registry"]
    direction LR
    REJECT["Any Gate Fails<br/>Log Report &amp; Reject"]
    MLF["All Pass → Register<br/>LoggedModel + @mlflow.trace"] --> ALIAS["Promote Alias<br/>@challenger → @champion"]
  end

  LGBM --> G1
  LGBM --> G2
  LGBM --> G3
  G1 --> MLF
  G2 --> MLF
  G3 --> MLF
  G1 -.->|"fail"| REJECT
  G2 -.->|"fail"| REJECT
  G3 -.->|"fail"| REJECT
```

### Key Engineering Decisions (`ADR-001`)

- **Zero-Duplication Shared Package:** Depends directly on `financial-feature-store` (`../ml-system-feature-pipeline`) via `uv.sources` and Docker Compose `additional_contexts: feature_store`. Feature contracts and adapters are never copy-pasted.
- **Eliminating Training-Serving Skew:** `TabularPreprocessor` is fit strictly on the temporal training split and persisted alongside the **ONNX** model artifact so future inference applies identical transformations.
- **Automated Validation & Fairness Gates (`configs/credit_risk.yaml`):**
  - **Predictive Quality:** `min_roc_auc: 0.75`, `min_default_recall: 0.65`, `max_brier_score: 0.25`.
  - **Runtime Parity:** `max_onnx_diff: 1.0e-5` between native LightGBM and `onnxruntime`.
  - **Cohort Fairness:** Evaluates `income_tier` and `home_ownership` slices (`min_slice_samples: 5`, `min_cohort_recall: 0.50`, `max_cohort_recall_gap: 0.25`).
- **MLflow 3 Observability & JupyterLab:** Every run logs parameters, metrics, boolean gate flags, `validation_report.json`, native `LoggedModel`s, and `@mlflow.trace` step spans. A dedicated Dockerized **JupyterLab** service (`make notebook`) provides per-domain validation notebooks (`01`–`04`).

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

## 5. Upcoming Repository 3: `ml-system-inference-pipeline` (Next Phase)

To complete the FTI triad and reach **Google Cloud MLOps Level 2** continuous delivery and monitoring, the upcoming `ml-system-inference-pipeline` repository will:

1. **Consume `@champion` ONNX Artifacts** directly from MLflow Model Registry without coupling to training code.
2. **Fetch Low-Latency Online Features** from Feast's SQLite/Redis Online Store for real-time fraud scoring, and batch snapshots for scheduled credit/churn scoring.
3. **Close the Feedback Loop** by logging prediction distributions and triggering automated retraining workflows in Airflow/DVC when data or concept drift crosses configured thresholds.

---

## 6. Engineering Standards, Trade-offs & Production Evolution

Both repositories enforce production engineering standards:

- **Packaging & Runtime:** Python 3.12+, `uv`, `hatchling`, `Makefile`, and `Docker Compose`.
- **Static Analysis & Tiered Tests:** `ruff`, `mypy --strict`, `pre-commit`, and `pytest` split into `tier1_features`, `tier3_ml_apps`, and `governance` suites.
- **Reproducibility & Governance:** `DVC` (`dvc.yaml`, `params.yaml`), Architecture Decision Records (`docs/adr/ADR-001-*.md`), and automated **GitFlow** enforcement (`main`, `develop`, `feature/*`).

### Explicit Trade-offs (`ADR-001`)

- **Freshness vs. Operational Complexity:** `real_time/fraud` runs as a 5-minute Airflow micro-batch (`*/5 * * * *`) rather than a long-running streaming daemon. For sub-second freshness in production, the `real_time` ingestion path moves to Kafka + Flink/Spark Streaming writing directly to Feast's online store while `batch` DAGs stay on Airflow.
- **Swappable Storage Adapters:** The local PoC runs Feast with Parquet (offline) and SQLite (online). Because domain logic depends only on the `FeatureStore` port, migrating to BigQuery/Snowflake/Delta + Redis requires changing only the adapter layer.

## Repositories

- **Feature Pipeline:** [ml-system-feature-pipeline](https://github.com/lis-r-barreto/ml-system-feature-pipeline)
- **Training Pipeline:** [ml-system-training-pipeline](https://github.com/lis-r-barreto/ml-system-training-pipeline)
- **Inference Pipeline (Upcoming):** [ml-system-inference-pipeline](https://github.com/lis-r-barreto/ml-system-inference-pipeline)
