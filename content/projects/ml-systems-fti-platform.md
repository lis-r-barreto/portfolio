---
title: "Financial ML Systems Platform (FTI Architecture & Google Cloud MLOps)"
description: "Containerized Feature, Training, and Inference (FTI) pipelines for banking credit risk, fraud, and churn using Feast, Airflow, LightGBM/ONNX, DVC, MLflow 3, FastAPI, Prometheus, and Grafana."
date: 2026-12-13
tags: ["MLOps", "FTI Pipelines", "Feast", "Apache Airflow", "MLflow", "LightGBM", "ONNX", "FastAPI", "Prometheus", "Grafana", "DVC", "Docker", "Hexagonal Architecture"]
---

A containerized, multi-repository **Financial ML Systems Platform** built to prevent **training-serving skew**, **temporal data leakage**, **unverified model promotion**, and **monolithic pipeline coupling**. It synthesizes **[Hopsworks FTI Pipelines](https://www.hopsworks.ai/post/mlops-to-ml-systems-with-fti-pipelines)** and **[Google Cloud MLOps Level 1 & 2](https://docs.cloud.google.com/architecture/mlops-continuous-delivery-and-automation-pipelines-in-machine-learning)**.

**Repositories:** [ml-system-feature-pipeline](https://github.com/lis-r-barreto/ml-system-feature-pipeline) · [ml-system-training-pipeline](https://github.com/lis-r-barreto/ml-system-training-pipeline) · [ml-system-inference-pipeline](https://github.com/lis-r-barreto/ml-system-inference-pipeline)

**Key Highlights:**
- **Strict F/T/I Isolation:** Three independent Dockerized repos; Inference has **zero** dependency on `financial-training-pipeline` or training libraries (`lightgbm`, `onnxmltools`, `skl2onnx`).
- **Dual-Path Feast Store:** Offline Parquet for batch domains and SQLite Online Store for `fraud_online` (~10 ms local FastAPI + ONNX Runtime latency).
- **Automated MLflow 3 Gates:** Value-skew, quality, convergence, ONNX parity (`< 1e-5`), cohort fairness, and Champion-vs-Challenger gate `@champion` promotion.
- **Observability & CI:** Prometheus + Grafana (Four Golden Signals + ML lifecycle), append-only JSONL prediction sink, and GitHub Actions CI (`ruff`, `mypy --strict`, `pytest`, GitFlow).

> **Scope:** Local Docker Compose reference implementation across all three repositories. Section 3 audits what is covered, partial, or outside local PoC scope relative to both blueprints.

---

## 1. End-to-End Architecture & Domain Matrix

Each pipeline owns an independent lifecycle and communicates strictly via two stateful contracts — **Feast** (Feature Store) and **MLflow 3** (Model Registry):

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

All three repos mirror the exact same four `(store_type, domain)` pairs (with matching JupyterLab validation notebooks `01`–`04` in Training):

| Store / Domain | Schedule & Feast Store | Model (`Target`) | Serving Path | Entity Keys |
| :--- | :--- | :--- | :--- | :--- |
| `batch / credit` | `@daily` · Offline Parquet | `credit_risk_batch` (`default_label`) | Batch + API (`feast_offline`) | `application_id`, `customer_id` |
| `batch / fraud` | `@daily` · Offline Parquet | `fraud_batch` (`fraud_label`) | Batch + API (`feast_offline`) | `cc_num`, `customer_id` |
| `batch / churn` | `@daily` · Offline Parquet | `churn_batch` (`churn_label`) | Batch + API (`feast_offline`) | `customer_id` |
| `real_time / fraud` | `*/5 * * * *` · Parquet + SQLite Online | `fraud_online` (`fraud_label`) | Real-Time API (`feast_online`) | `cc_num`, `customer_id` |

---

## 2. Inside the Three Repositories

### Feature Pipeline — `ml-system-feature-pipeline`

- **Hexagonal `FeatureStore` Port:** Decouples feature logic from storage (`FeastFeatureStore` for Parquet/SQLite; `InMemoryFeatureStore` for fast offline unit tests).
- **Causal & Validated Ingestion:** Computes strictly causal `t - 1` card windows (`1d`, `7d`, `30d`), enforcing **Pandera** invariants, **SHA-256 `schema_hash`** checks, and drift metrics (`standardized_mean_shift`, `total_variation_distance`) before storing unencoded features.
- **Consumer Contracts:** Provides `read_only=True` mode (ephemeral `registry.db` + `py.typed`) for `feast_data:ro` mounts and `get_online_features()` for online serving.
- **Airflow DAG Factory:** `dags/feature_ingest.py` generates one unpaused DAG per `(store_type, domain)` with PostgreSQL (`LocalExecutor`), `Dataset` outlets, and shared `feast_data` volume (`uid=50000`).

![Airflow Domain DAGs](/portfolio/img/ml-systems/airflow-dags.png)
*Airflow UI showing the four domain DAGs (`batch` daily and `real_time` 5-minute micro-batch). Feast UI captures, `ADR-001`, and `demo.mp4` live in the repo README.*

### Training Pipeline — `ml-system-training-pipeline`

- **Zero-Duplication Contracts:** Depends directly on `financial-feature-store` (`uv.sources` + Compose `additional_contexts: feature_store`, mounting `feast_data:ro`).
- **Plain-Dict Serialization:** Fits `TabularPreprocessor` on the temporal train split only and serializes a plain dict (`format_version: 2`) alongside `model.onnx`, avoiding pickle class coupling with Inference.
- **Automated Gating & Aliases:** Evaluates `check_value_skew`, trains `LGBMClassifier` → ONNX, and checks quality (`ROC-AUC ≥ 0.75`, `Recall ≥ 0.65`, `Brier < 0.25`), convergence, `NaN/Inf`, ONNX parity (`< 1e-5`), smoke test, cohort fairness (`income_tier`, `home_ownership`), and Champion non-regression (`tie_tolerance: 0.005`). Every fitted run registers `@challenger` with `validation_report.json`; `@champion` / `@previous` promotion occurs only if all gates pass.
- **MLflow 3 & Localhost Security:** Logs `LoggedModel`s, `@mlflow.trace` spans, and lineage tags (`GIT_SHA`, `DVC_LOCK_HASH`, `dataset_sha256`, `feature_schema_hash`); MLflow (`127.0.0.1:5000`) and JupyterLab (`127.0.0.1:8888`) bind to localhost only.

![MLflow Model Registry](/portfolio/img/ml-systems/mlflow-registry.png)
*MLflow Model Registry with versioned models and `@champion` / `@challenger` aliases.*

![MLflow Execution Traces](/portfolio/img/ml-systems/mlflow-traces.png)
*MLflow 3 `@mlflow.trace` spans across join, skew check, training, and gating. Run logs, JupyterLab notebooks, `ADR-001`, and `demo.mp4` live in the repo README.*

### Inference Pipeline — `ml-system-inference-pipeline`

- **Storage-Only MLflow Integration:** `MlflowModelReader` downloads only `model.onnx` and `preprocessor.joblib` from `http://mlflow:5000` (with `--profile mlflow` fallback) and runs exclusively on `onnxruntime` (`CPUExecutionProvider`).
- **Dual-Path `FeatureConsumer`:** Routes `real_time` (`fraud_online`) to Feast SQLite via `get_online_features()` (~10 ms local latency) and `batch` domains to `get_historical_features()`, supporting entity backfill, `feature_overrides`, or inline features.
- **Lifecycle & Sinks:** Defaults to `MODEL_RESOLUTION_MODE=latest` (also supporting `champion` and `champion_or_latest`) with `POST /models/reload` hot-reload; `serve-batch` / `CreditRiskBatchScorer` validates Pandera schemas and writes Parquet/JSON/HTML, while online calls append to a JSONL `OnlinePredictionSink`.
- **Hardening:** Non-root `appuser` (`UID/GID 50000`), `127.0.0.1`-only ports (`8000`, `9090`, `3000`), regex allowlist on `model_name` blocking MLflow filter injection, and sanitized HTTP 500s.
- **Observability:** Prometheus (`v3.2.1`, 5s scrape) and auto-provisioned Grafana (`11.5.2`) dashboards track the **Four Golden Signals** (Latency by `2xx`/`4xx`/`5xx`, Traffic, Errors, CPU/RSS/FDs/in-flight Saturation) and ML lifecycle (`feature_fetch` vs. `onnx_inference` latency, score distribution, risk bands, loaded versions).

![Live Real-Time Fraud Prediction](/portfolio/img/ml-systems/fastapi-predict-online.png)
*Live `POST /predict/fraud_online` call fetching Feast SQLite online features and scoring via ONNX Runtime.*

![Grafana Four Golden Signals](/portfolio/img/ml-systems/grafana-golden-signals.png)
*Grafana dashboard tracking HTTP Latency, Traffic, Errors, and Saturation.*

![Grafana ML Inference and Model Lifecycle](/portfolio/img/ml-systems/grafana-ml-lifecycle.png)
*Grafana ML panels tracking `feature_fetch` vs. `onnx_inference` latency, risk bands, score distribution, and loaded model versions. Swagger UI, Prometheus targets, `docs/api-contract.md`, `ADR-001`, and `demo.mp4` live in the repo README.*

---

## 3. Honest Coverage Audit vs. Reference Blueprints

### Hopsworks FTI Pipelines

- **Covered:** Physical/dependency isolation of F, T, and I (`I` decoupled from `T`); stateful Feast + MLflow 3 contracts; unencoded features with train-fit plain-dict preprocessing replayed in `I`; causal `t - 1` aggregations and Pandera + SHA-256 checks; offline joins + SQLite online lookups; batch + online serving and JSONL sink.
- **Local PoC Trade-offs:** `real_time/fraud` uses 5-minute Airflow micro-batches (`*/5 * * * *`) rather than Kafka/Flink/Spark streaming; storage uses local Parquet + SQLite rather than cloud warehouses + Redis; the JSONL sink has no automated ground-truth join back to Feast.

### Google Cloud MLOps (Levels 1 & 2)

| Capability | Status | Concrete Implementation |
| :--- | :--- | :--- |
| **Modular containerized pipelines (L1)** | **Covered** | Independent Dockerized F, T, I pipelines; notebooks limited to exploration/validation (`make notebook`). |
| **Feature Store (L1)** | **Covered** | Feast Offline (Parquet) and Online (SQLite) mounted `:ro` by T and I. |
| **Automated data validation (L1)** | **Covered** | Pandera + SHA-256 + drift metrics in F; `check_value_skew()` in T; Pandera checks in `CreditRiskBatchScorer` (I). |
| **Automated model validation (L1)** | **Covered** | Quality, convergence, `NaN/Inf`, ONNX parity, smoke test, cohort fairness, and Champion gate. |
| **ML metadata & registry (L1)** | **Covered** | MLflow 3 params, metrics, gate flags, `validation_report.json`, `LoggedModel`s, `@mlflow.trace`, lineage tags, aliases. |
| **Pipeline orchestration (L1)** | **Partial** | Feature ingestion scheduled on Airflow (`Dataset` outlets); T and Batch I run via `DVC` + Compose, with no Airflow DAG chaining F → T → I. |
| **Serving & monitoring (L1/L2)** | **Partial** | FastAPI ONNX + hot-reload, Prometheus/Grafana (Golden Signals + ML), and JSONL sink exist; automated alerts and drift-triggered **CT** loops are **not implemented**. |
| **CI for pipeline code (L2)** | **Covered** | GitHub Actions `ci.yml` (`ruff`, `mypy --strict`, `pytest`, branch/PR checks) and `pr-promotion.yml` across all 3 repos. |
| **CD of pipelines & models (L2)** | **Not Covered (Local PoC)** | `pr-promotion.yml` is non-deploying; containers run locally via Compose, reloads are manual (`make reload-models`), and there is no cloud/K8s deploy or canary rollout. |

---

## 4. Engineering Standards & Production Evolution

- **Baseline:** Python 3.12+, `uv`, `hatchling`, `DVC`, `ruff`, `mypy --strict`, `pytest`, `ADR-001`, and GitFlow enforcement (`main`, `develop`, `release/v*`, `feature/*`) across all three repos.
- **Production Seams:** Moving to BigQuery/Snowflake/Delta + Redis swaps only the `FeatureStore` adapter; sub-second `real_time/fraud` swaps only real-time ingestion to Kafka + Flink/Spark Streaming while keeping `batch` DAGs and downstream contracts intact.
- **Compose Wiring:** `T` and `I` build with `additional_contexts: feature_store` (`../ml-system-feature-pipeline`) and share external `feast_data` and `mlflow_net` (`--profile mlflow` fallback if Training's MLflow is stopped).

## Repositories

- **Feature Pipeline:** [ml-system-feature-pipeline](https://github.com/lis-r-barreto/ml-system-feature-pipeline)
- **Training Pipeline:** [ml-system-training-pipeline](https://github.com/lis-r-barreto/ml-system-training-pipeline)
- **Inference Pipeline:** [ml-system-inference-pipeline](https://github.com/lis-r-barreto/ml-system-inference-pipeline)
