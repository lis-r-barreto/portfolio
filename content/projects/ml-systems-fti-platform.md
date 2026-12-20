---
title: "Financial ML Systems Platform (FTI Modular Monolith & MLOps)"
description: "Modular monolith codebase with decoupled Feature, Training, and Inference (FTI) runtimes for banking credit risk, fraud, and churn — built with Feast, Apache Airflow, LightGBM/ONNX, MLflow 3, FastAPI, Prometheus, Grafana, and supply-chain CI/CD security."
date: 2026-12-20
tags: ["MLOps", "FTI Pipelines", "Modular Monolith", "Feast", "Apache Airflow", "MLflow", "LightGBM", "ONNX", "FastAPI", "Prometheus", "Grafana", "DVC", "Docker", "Hexagonal Architecture", "DevSecOps"]
---

A production-oriented **Financial ML Systems Platform** built as a **Modular Monolith codebase with decoupled FTI runtimes** to eliminate **training–serving skew**, **temporal data leakage**, **unverified model promotion**, and **cross-repo distributed-monolith friction**. It synthesizes **[Hopsworks FTI Pipelines](https://www.hopsworks.ai/post/mlops-to-ml-systems-with-fti-pipelines)** and **[Google Cloud MLOps Level 1 & 2](https://docs.cloud.google.com/architecture/mlops-continuous-delivery-and-automation-pipelines-in-machine-learning)**.

**Repository:** [ml-system-fti-pipelines](https://github.com/lis-r-barreto/ml-system-fti-pipelines)

**Key Architectural Highlights:**
- **Modular Monolith + Decoupled FTI Runtimes:** All three pipelines live in a single Python package (`src/fti_pipelines/{shared,feature,training,inference}`) with automated `import-linter` boundary contracts (`feature`, `training`, and `inference` can import only from `shared`, never from each other), while executing as slim, isolated Docker images via disjoint `uv` extras (`[feature]`, `[train]`, `[serve]`).
- **Dual-Path Feast Feature Store:** Offline Parquet for batch domains and SQLite Online Store for `fraud_online`, serving live FastAPI + ONNX Runtime predictions in **~10 ms** locally.
- **Governed MLflow 3 Promotion Gates:** Value-skew, quality (`ROC-AUC`, `Recall`, `Brier`), convergence, ONNX parity (`< 1e-5`), cohort fairness, artifact security (`ModelScan` + `Fickling`), and Champion-vs-Challenger non-regression control `@champion` promotion.
- **Supply-Chain & ML Security CI/CD:** Path-filtered GitHub Actions (`dorny/paths-filter`) running `ruff` (incl. `S`), `mypy --strict`, `import-linter`, `pytest`, OSV-Scanner, Opengrep SAST, Gitleaks, Evidently AI drift gates, Trivy/Syft/Grype SBOM + Cosign signing + SLSA provenance, OWASP ZAP DAST, CodeQL, and OpenSSF Scorecard.

> **Scope:** Local Docker Compose reference implementation orchestrated via profiles (`feature`, `training`, `inference`, `monitoring`, `jupyter`). Section 4 audits exact coverage against both MLOps blueprints.

---

## End-to-End Demo Walkthrough

{{< video
  src="/portfolio/img/ml-systems/demo.mp4"
  poster="/portfolio/img/ml-systems/fastapi-predict-online.png"
  aria="End-to-end walkthrough video of the Financial ML Systems Platform showing Apache Airflow DAG runs, Feast Feature Store UI, MLflow 3 training runs, Model Registry aliases, execution traces, a live FastAPI ONNX fraud prediction on localhost, Prometheus targets, and Grafana dashboards"
  caption="Full 69-second end-to-end walkthrough across the unified FTI stack: Airflow DAGs → Feast Feature Store UI (5 Feature Views, 30 Features, SHA-256 `schema_hash` tags) → MLflow 3 Runs, Registry (`@champion` / `@challenger`) & `@mlflow.trace` spans → Live `POST http://localhost:8000/predict/fraud_online` (~10 ms via Feast Online + ONNX Runtime) → Prometheus & Grafana."
>}}

---

## 1. Architecture & Domain Matrix

Why a **Modular Monolith** instead of three separate repositories? Splitting F, T, and I into separate Git repos while sharing feature contracts, validation schemas, and preprocessing logic creates a *distributed monolith* (relative path hacks, duplicated preprocessors, and fragile multi-repo Docker contexts). Consolidating the codebase under strict `import-linter` boundaries gives atomic contract PRs and zero training–serving skew while preserving **full runtime isolation** — Feature, Training, and Inference communicate exclusively through two stateful contracts: **Feast** and **MLflow 3**.

```mermaid
flowchart TB
  subgraph SHARED["Shared Kernel — fti_pipelines.shared (Hexagonal Ports, Pandera, TabularPreprocessor, Governance)"]
    direction LR
    PORTS["FeatureStore &amp; ModelRegistry Ports<br/>Contracts + SHA-256 + AISystemClass"]
  end

  subgraph F["1. Feature Runtime — fti_pipelines.feature (--extra feature)"]
    direction LR
    SIM["Data Sources<br/>(Simulator &amp; CSV)"] --> AF["Airflow DAG Factory (:8080)<br/>(Batch &amp; 5m Micro-Batch)"] --> VAL["Causal Aggr. (t - 1)<br/>Pandera + SHA-256 + Drift"]
  end

  subgraph FS["Stateful Contract 1 — Feast Feature Store (UI :8889)"]
    direction LR
    OFF[("Offline Store<br/>Parquet")]
    ON[("Online Store<br/>SQLite Low-Latency")]
  end

  subgraph T["2. Training Runtime — fti_pipelines.training (--extra train)"]
    direction LR
    READ["Feast Read-Only<br/>Point-in-Time Snapshot"] --> TRAIN["TabularPreprocessor<br/>+ LightGBM / ONNX"] --> GATES["Automated Gates<br/>Quality, Parity, Fairness, Security"]
  end

  subgraph MR["Stateful Contract 2 — MLflow 3 Model Registry (v3.18.2, :5000)"]
    REG[("LoggedModels, @mlflow.trace &amp; Aliases<br/>@challenger → @champion / @previous<br/>model.onnx + plain-dict preprocessor.joblib")]
  end

  subgraph I["3. Inference Runtime — fti_pipelines.inference (--extra serve)"]
    direction LR
    API["FastAPI + ONNX Runtime (:8000)<br/>&amp; Batch Scorer CLI"] --> SINK["Online JSONL Sink &amp;<br/>Batch Parquet / JSON / HTML"]
    API --> OBS["Prometheus (:9090) →<br/>Grafana (:3000) Golden Signals + ML"]
  end

  SHARED -. "enforced by import-linter" .-> F
  SHARED -. "enforced by import-linter" .-> T
  SHARED -. "enforced by import-linter" .-> I
  VAL --> OFF
  VAL -->|"real_time"| ON
  OFF -->|"feast-data (:ro)"| READ
  GATES -->|"register &amp; promote"| REG
  REG -->|"champion_or_latest ONNX"| API
  OFF -->|"feast-data (:ro) batch"| API
  ON -->|"feast-data (:ro) online"| API
```

All four `(store_type, domain)` pairs are registered centrally in `fti_pipelines.shared.domains.registry` and mirrored across Airflow DAGs, Training configs (`configs/*.yaml`), JupyterLab validation notebooks (`01`–`04`), DVC stages (`dvc.yaml`), and Inference endpoints:

| Store / Domain | Schedule & Feast Store | Model (`Target`) | Serving Path | Entity Keys |
| :--- | :--- | :--- | :--- | :--- |
| `batch / credit` | `@daily` · Offline Parquet | `credit_risk_batch` (`default_label`) | Batch + API (`feast_offline`) | `application_id`, `customer_id` |
| `batch / fraud` | `@daily` · Offline Parquet | `fraud_batch` (`fraud_label`) | Batch + API (`feast_offline`) | `cc_num`, `customer_id` |
| `batch / churn` | `@daily` · Offline Parquet | `churn_batch` (`churn_label`) | Batch + API (`feast_offline`) | `customer_id` |
| `real_time / fraud` | `*/5 * * * *` · Parquet + SQLite Online | `fraud_online` (`fraud_label`) | Real-Time API (`feast_online`) | `cc_num`, `customer_id` |

---

## 2. Inside the Unified FTI Platform

### Feature Pipeline (`fti_pipelines.feature` · Airflow + Feast)

- **Hexagonal `FeatureStore` Port:** Decouples business logic from storage (`FeastFeatureStore` backed by Parquet/SQLite; `InMemoryFeatureStore` for deterministic unit tests).
- **Strictly Causal & Validated Ingestion:** Computes `t - 1` rolling card windows (`1d`, `7d`, `30d`), enforcing **Pandera** contracts, **SHA-256 `schema_hash`** digests, and **Evidently AI** drift gates before persisting unencoded features.
- **Airflow DAG Factory:** `dags/feature_ingest.py` dynamically builds one active DAG per registered `(store_type, domain)` pair using `ExternalPythonOperator` against the isolated `.venv`, writing to the shared `feast-data` volume (`uid=50000`).

![Apache Airflow UI displaying four active FTI feature ingestion DAGs for batch churn, batch credit, batch fraud, and real-time fraud with zero failures and daily or 5-minute schedules](/portfolio/img/ml-systems/airflow-dags.png)
*Airflow UI (`:8080`) showing all four dynamically generated domain DAGs (`@daily` batch pipelines and `*/5 * * * *` micro-batch `real_time/fraud`) with zero failures.*

![Apache Airflow Grid view for the real_time_fraud_feature_pipeline DAG showing six consecutive green successful runs via ExternalPythonOperator](/portfolio/img/ml-systems/airflow-dag-run.png)
*Grid view of `real_time_fraud_feature_pipeline` confirming consecutive green runs materializing causal features into Feast Offline Parquet and Online SQLite.*

![Feast Feature Store UI displaying five registered Feature Views including customer_profiles, card_window_aggs, and credit_applications across 30 features, 4 entities, and 3 data sources](/portfolio/img/ml-systems/feast-ui.png)
*Feast Feature Store UI (`localhost:8889`) showing the 5 registered Feature Views, 30 unencoded features, 4 entities, and 3 data sources backing both offline point-in-time joins and low-latency online lookups.*

---

### Training Pipeline (`fti_pipelines.training` · LightGBM → ONNX + MLflow 3)

- **Zero Training–Serving Skew:** Uses the unified `fti_pipelines.shared.core.preprocessor.TabularPreprocessor`, fit strictly on the temporal train split and serialized as a plain-dict bundle (`joblib`) alongside `model.onnx`.
- **Automated Promotion Gates & Artifact Security:** Runs `check_value_skew`, trains `LGBMClassifier` → ONNX, scans artifacts with `ModelScan` + `Fickling`, and validates quality (`ROC-AUC ≥ 0.75`, `Recall ≥ 0.65`, `Brier < 0.25`), convergence, `NaN/Inf`, ONNX parity (`< 1e-5`), serving smoke test, cohort fairness (`income_tier`, `home_ownership`), and Champion non-regression (`tie_tolerance: 0.005`).
- **MLflow 3 Observability:** Records `LoggedModel`s, `@mlflow.trace` spans, and lineage tags (`GIT_SHA`, `DVC_LOCK_HASH`, `dataset_sha256`, `feature_schema_hash`) served over HTTP (`--serve-artifacts`, `localhost:5000`).

![MLflow 3 Training Runs table for experiment fti_pipelines showing four completed runs for fraud_online, churn_batch, fraud_batch, and credit_risk_batch with registered LoggedModels](/portfolio/img/ml-systems/mlflow-runs.png)
*MLflow 3 (`v3.18.2`) experiment `fti_pipelines` tracking all four domain runs (`credit_risk_batch`, `fraud_batch`, `churn_batch`, `fraud_online`) and their associated `LoggedModel`s.*

![MLflow 3 Registered Models table showing churn_batch, credit_risk_batch, fraud_batch, and fraud_online at Version 1 with @champion alias on credit_risk_batch and @challenger aliases on the other three models](/portfolio/img/ml-systems/mlflow-registry.png)
*Governed promotion in practice: `credit_risk_batch` cleared every quality, parity (`8.27e-8`), skew, security, and cohort-fairness gate (ROC-AUC `0.896`, Recall `0.834`, Brier `0.127`) and earned `@champion`; models that tripped a fairness or skew gate remain safely staged as `@challenger`.*

![MLflow 3 Traces inspector displaying four execution spans for feast_point_in_time_join, value_skew_check, lightgbm_train_and_onnx_export, and validation_gate with 6534 rows and 15 columns output](/portfolio/img/ml-systems/mlflow-traces.png)
*MLflow 3 `@mlflow.trace` span tree inspecting every training stage (`feast_point_in_time_join` → `value_skew_check` → `lightgbm_train_and_onnx_export` → `validation_gate`) with structured inputs and row/column counts.*

![JupyterLab workspace open to notebook 01_batch_credit_training.ipynb importing FeastFeatureStore, MlflowModelRegistry, TabularPreprocessor, and onnxruntime from fti_pipelines.shared](/portfolio/img/ml-systems/jupyter-notebook.png)
*JupyterLab (`:8888`) validation notebook (`01_batch_credit_training.ipynb`) importing the shared hexagonal adapters (`FeastFeatureStore`, `MlflowModelRegistry`, `TabularPreprocessor`) in read-only mode.*

---

### Inference Pipeline & Observability (`fti_pipelines.inference` · FastAPI + ONNX + Prometheus/Grafana)

- **Slim ONNX-Only Runtime:** `Dockerfile.api` installs only `--extra serve` (zero LightGBM or training dependencies), downloads `model.onnx` and `preprocessor.joblib` via `MlflowModelRegistry`, and runs exclusively on `onnxruntime` (`CPUExecutionProvider`).
- **Dual-Path Serving & Prediction Contracts:** Routes `real_time` (`fraud_online`) to Feast SQLite (`feast_online`, ~10 ms latency) and `batch` domains to `feast_offline`, tagging every response with `AISystemClass` (`real-time`, `batch`, `stream`, `agentic`) and persisting structured `PredictionLog` records to JSONL / Parquet / JSON / HTML.
- **Hot-Reload & Hardening:** Supports `MODEL_RESOLUTION_MODE` (`champion_or_latest`, `champion`, `latest`), zero-downtime `POST /models/reload`, non-root `appuser` (`UID/GID 50000`), loopback-only (`localhost`) port bindings, model-name allowlist validation, and hardened HTTP security headers (`nosniff`, `DENY`, `same-origin`).
- **Observability:** Prometheus (`v3.2.1`, 5s scrape) and auto-provisioned Grafana (`11.5.2`) track the **Four Golden Signals** (Latency `p50`/`p95`/`p99`, Traffic, `4xx`/`5xx` Errors, CPU/RSS/FD/in-flight Saturation) alongside **ML Lifecycle** panels (`feature_fetch` vs. `onnx_inference` latency, risk-band volume, score quantiles, and loaded model versions).

![FastAPI Swagger OpenAPI 3.1 documentation for Financial ML Inference API listing system health, Prometheus metrics, model reload, and batch and online inference endpoints](/portfolio/img/ml-systems/fastapi-swagger.png)
*FastAPI Swagger UI (`:8000/docs`, OAS 3.1) exposing `/health`, `/ready`, `/metrics`, `/models`, `/models/reload`, `/predict/{model_name}`, and `/predict/batch/credit-risk`.*

![Live Swagger UI execution of POST /predict/fraud_online on localhost returning HTTP 200 with feature_source feast_online, ai_system_class real-time, probability 0.3205, risk_band medium, and hardened security headers](/portfolio/img/ml-systems/fastapi-predict-online.png)
*Live `POST http://localhost:8000/predict/fraud_online` call retrieving online features from Feast SQLite (`feast_online`) and scoring via ONNX Runtime in ~10–18 ms, with hardened security headers.*

![Prometheus Target health page showing financial-inference-api at http://api:8000/metrics and prometheus both in green UP state](/portfolio/img/ml-systems/prometheus-targets.png)
*Prometheus (`:9090/targets`) confirming healthy 5-second scraping of `financial-inference-api` (`http://api:8000/metrics`).*

![Grafana Four Golden Signals dashboard displaying HTTP p95 latency at 11.1 ms, request rate, 0 percent HTTP error rate, 0.418 percent CPU saturation, and latency percentiles over time](/portfolio/img/ml-systems/grafana-golden-signals.png)
*Grafana (`:3000`) **Four Golden Signals** dashboard tracking HTTP Latency (`p95 11.1 ms`), Traffic by endpoint, Errors (`0%`), and CPU/Memory/FD Saturation.*

![Grafana ML Inference and Model Lifecycle dashboard showing feature_fetch versus onnx_inference p95 latency, prediction rate by model and risk band, predicted probability p50 and p95 distribution, and four loaded MLflow model versions](/portfolio/img/ml-systems/grafana-ml-lifecycle.png)
*Grafana **ML Inference & Model Lifecycle** panels comparing `feature_fetch` vs. `onnx_inference` latency, prediction rate by risk band (`low`/`medium`/`high`), probability quantiles (`p50`/`p95`), and loaded MLflow model versions.*

---

## 3. Security & Supply-Chain CI/CD

Beyond unit and E2E tests, `.github/workflows/ci.yml` implements a multi-layered DevSecOps pipeline tailored to ML systems:

- **Selective Module Execution:** `dorny/paths-filter` triggers reusable `workflow_call` suites (`feature`, `training`, `inference`, `ml-security`, `containers`, `api-dast`) only for modified modules (or all modules when `shared` changes).
- **Code & Architecture Quality:** `ruff` (including Bandit security rules `S`), `mypy --strict`, `import-linter` boundary contracts, `pytest` (unit + operational stack + real Feast/MLflow E2E), and `fti-gitflow` Conventional Branch/Commit validation.
- **ML & Supply-Chain Gates:** `ModelScan` + `Fickling` (malicious model/pickle detection), `Pandera` + `Evidently AI` drift gates, `OSV-Scanner` (`uv.lock`), `Opengrep` SAST, `Gitleaks`, `Trivy` IaC/container scanning, `Syft`/`Grype` SBOM + `Cosign` signing + SLSA Level 3 provenance, ephemeral `OWASP ZAP` API DAST, `CodeQL`, and `OpenSSF Scorecard`.

---

## 4. Honest Coverage Audit vs. Reference Blueprints

| Capability | Status | Concrete Implementation |
| :--- | :--- | :--- |
| **Modular containerized FTI pipelines (L1)** | **Covered** | Modular monolith with `import-linter` contracts and slim, isolated Docker images per runtime (`--extra feature`, `train`, `serve`). |
| **Feature Store (L1)** | **Covered** | Feast Offline (Parquet) and Online (SQLite) mounted `:ro` by Training and Inference. |
| **Automated data & drift validation (L1)** | **Covered** | Pandera + SHA-256 + Evidently AI drift gates in `shared`/`feature`; `check_value_skew()` in Training; Pandera checks in batch inference. |
| **Automated model & artifact validation (L1)** | **Covered** | Quality, convergence, `NaN/Inf`, ONNX parity, smoke test, cohort fairness, Champion gate, and `ModelScan`/`Fickling` scans. |
| **ML metadata & registry (L1)** | **Covered** | MLflow 3 params, metrics, gate flags, `LoggedModel`s, `@mlflow.trace`, lineage tags, and `@challenger`/`@champion`/`@previous` aliases. |
| **Pipeline orchestration (L1)** | **Partial** | Feature ingestion scheduled on Airflow; Training and Batch Inference run via `DVC` + Compose profiles (no single DAG chaining F → T → I yet). |
| **Serving & monitoring (L1/L2)** | **Partial** | FastAPI ONNX + hot-reload, Prometheus/Grafana (Golden Signals + ML), and JSONL sink exist; automated alerts and drift-triggered **CT** loops are not wired locally. |
| **CI & Supply-Chain Security (L2)** | **Covered** | Path-filtered GitHub Actions with SAST, DAST, SBOM, Cosign, ML artifact scanning, CodeQL, and OpenSSF Scorecard. |
| **CD of pipelines & models (L2)** | **Not Covered (Local PoC)** | `pr-promotion.yml` is non-deploying; containers run locally via Compose and model reloads are triggered via `/models/reload`. |

## Repository

- **Monorepo (Modular Monolith FTI Platform):** [ml-system-fti-pipelines](https://github.com/lis-r-barreto/ml-system-fti-pipelines)
