---
title: "Financial ML Systems Platform: From Coupled Pipelines to FTI"
description: "A case study on removing three classic failure modes of financial ML systems (feature–training coupling, duplicated feature tables, and blind spots in monitoring) with a modular monolith and decoupled Feature, Training, and Inference pipelines."
date: 2026-12-20
tags: ["MLOps", "FTI Pipelines", "Modular Monolith", "Feast", "Apache Airflow", "MLflow", "LightGBM", "ONNX", "FastAPI", "Prometheus", "Grafana", "Hexagonal Architecture"]
---

Most production ML incidents in financial services do not start with a bad model. They start earlier and more quietly: a feature computed one way in a training notebook and another way in the serving API, a fraud table copied for the third time because no one trusted the previous two, or a model promoted on a single metric with nothing watching it afterwards.

This project is a reference implementation of a platform designed to make those failures structurally hard to reproduce. It covers credit risk, batch and real-time fraud detection, and customer churn, and it follows the **FTI (Feature, Training, Inference)** architecture described by [Hopsworks](https://www.hopsworks.ai/post/mlops-to-ml-systems-with-fti-pipelines) and the automation levels in [Google Cloud's MLOps guide](https://docs.cloud.google.com/architecture/mlops-continuous-delivery-and-automation-pipelines-in-machine-learning).

**Repository:** [ml-system-fti-pipelines](https://github.com/lis-r-barreto/ml-system-fti-pipelines)

---

## The Problem: Three Failure Modes

The platform was shaped by three recurring problems in ML teams that operate without clear pipeline boundaries:

1. **Feature engineering welded to training.** When feature logic lives inside training code, every change to a model risks changing its inputs, and the serving path has to re-implement the same transformations by hand. This is the usual origin of *training–serving skew*.
2. **The same data, many tables.** Without a feature store, each team materializes its own version of "customer profile" or "card activity in the last 7 days". The tables drift apart, nobody knows which one is canonical, and storage costs grow with every copy.
3. **Monitoring with gaps at every level.** Data quality is checked once, if ever. Models are promoted without automated gates. Services expose uptime but not latency per stage, score distributions, or which model version is actually serving traffic.

The design goal was not to add more tools. It was to make each of these failures visible, testable, and blocked by default.

---

## First Iteration: Three Repositories

The first version split Feature, Training, and Inference into three independent Git repositories. On paper this matched the FTI model: three pipelines, three lifecycles.

In practice it produced a *distributed monolith*. Training and Inference both depended on the feature package through relative editable paths (`../ml-system-feature-pipeline`), Docker builds needed `additional_contexts` reaching into sibling folders, and shared logic such as the tabular preprocessor ended up duplicated. A single schema change required three coordinated pull requests. The repositories were separate, but the code was not independent.

## The Decision: One Codebase, Three Runtimes

The second iteration separates two concerns that the first had conflated: **how code is organized** and **how it runs**.

- **One modular codebase.** All pipelines live in a single Python package (`fti_pipelines`) with four modules: `shared`, `feature`, `training`, and `inference`. Automated `import-linter` contracts enforce that the three pipelines may import only from `shared` and never from each other. A boundary violation fails CI.
- **Three isolated runtimes.** Each pipeline builds into its own slim, non-root container through disjoint dependency groups. The inference image carries no LightGBM or training libraries at all.
- **Two contracts between them.** Pipelines never call each other. They communicate only through the **Feast** feature store and the **MLflow 3** model registry.

![Hand-drawn Excalidraw diagram of the FTI architecture showing three decoupled pipelines — Feature Pipeline with Airflow, Training Pipeline with LightGBM to ONNX and promotion gates, and Inference Pipeline with FastAPI real-time API and batch scorer — communicating strictly through the Feast Feature Store and MLflow 3 Model Registry, supported by end-to-end observability and governance](/portfolio/img/ml-systems/fti-architecture.png)
*High-level FTI architecture: three independent pipelines communicating only through Feast (Feature Store) and MLflow 3 (Model Registry), with observability and governance spanning the full lifecycle.*

The trade-off is explicit: a modular monolith depends on enforced boundaries instead of repository walls. That cost is paid once, in CI, rather than on every change.

---

## End-to-End Walkthrough

{{< video
  src="/portfolio/img/ml-systems/demo.mp4"
  poster="/portfolio/img/ml-systems/fastapi-predict-online.png"
  aria="End-to-end walkthrough video showing Apache Airflow DAG runs, the Feast Feature Store UI, MLflow 3 training runs, registry aliases and traces, a live FastAPI fraud prediction, Prometheus targets, and Grafana dashboards"
  caption="A 69-second run through the full lifecycle: feature ingestion in Airflow, the Feast registry, training runs and promotion decisions in MLflow 3, a live real-time fraud prediction, and the monitoring dashboards."
>}}

---

## How Each Failure Mode Is Addressed

### 1. Decoupling features from training

Feature engineering runs as its own pipeline, scheduled by an Airflow DAG factory that generates one DAG per business domain: daily batch jobs for credit, fraud, and churn, and a 5-minute near real-time micro-batch that materializes fraud features into the online store. Rolling aggregations are strictly causal (`t - 1`), so no feature can see information from the future. Every batch is validated with Pandera and fingerprinted with a SHA-256 schema hash before it reaches the store.

Training never computes features. It reads a point-in-time snapshot from Feast in read-only mode. The one transformation shared by both sides, the tabular preprocessor, lives in a single module and is fit only on the training split, then shipped alongside the ONNX model so inference applies exactly the same operations.

![Apache Airflow UI displaying four active feature ingestion DAGs for batch churn, batch credit, batch fraud, and real-time fraud with zero failures](/portfolio/img/ml-systems/airflow-dags.png)
*One DAG per domain, generated from a central registry. Adding a domain is a registry entry, not a new pipeline.*

### 2. One definition per feature

The feature store replaces the pattern of per-team copies. Five Feature Views and 30 features are defined once and reused by all four models. Batch models read from the offline store, while the real-time fraud model reads the same definitions from the online store with roughly 10 ms of local latency.

![Feast Feature Store UI listing five registered Feature Views including customer_profiles, card_window_aggs, and credit_applications across 30 features and 4 entities](/portfolio/img/ml-systems/feast-ui.png)
*The Feast registry: one canonical definition of each feature, shared by training and by both serving paths.*

### 3. Promotion decided by gates, not by judgment calls

Every trained model is registered as `@challenger`. Promotion to `@champion` requires passing automated gates: minimum quality thresholds (ROC-AUC ≥ 0.75, recall ≥ 0.65, Brier score < 0.25), numerical parity between the original model and its ONNX export, value-skew checks between training and reference data, recall parity across customer cohorts, artifact scanning for unsafe serialization, and non-regression against the current champion.

In the run captured here, the gates did their job. Of four models, only `credit_risk_batch` was promoted (ROC-AUC 0.896, recall 0.834). Both fraud models were held back because their recall gap between income cohorts was 0.34, above the 0.25 limit. The churn model failed the value-skew check. None of these decisions required a human to notice the problem.

![MLflow 3 Registered Models showing credit_risk_batch with the @champion alias and churn_batch, fraud_batch, and fraud_online with @challenger aliases](/portfolio/img/ml-systems/mlflow-registry.png)
*One champion, three challengers. The registry reflects what the gates decided, including the models that were blocked.*

### 4. Monitoring at every level

Monitoring is layered rather than added at the end:

- **Data:** schema validation, schema hashes, and drift checks at ingestion.
- **Training:** each run is traced in MLflow 3 span by span, from the feature join to the validation gate, with lineage tags linking the model to its dataset hash and code version.
- **Service:** the inference API exports the Four Golden Signals (latency, traffic, errors, saturation) to Prometheus.
- **ML behavior:** Grafana separates feature-fetch latency from model latency and tracks score distributions, risk-band volume, and the model version currently serving each endpoint.

![Grafana Four Golden Signals dashboard showing HTTP p95 latency of 11.1 ms, request rate, 0 percent error rate, and CPU saturation](/portfolio/img/ml-systems/grafana-golden-signals.png)
*Service health: p95 latency of 11.1 ms and zero errors during the captured run.*

![Grafana ML Inference and Model Lifecycle dashboard showing feature fetch versus ONNX inference latency, prediction rate by risk band, score distribution, and four loaded model versions](/portfolio/img/ml-systems/grafana-ml-lifecycle.png)
*ML behavior: where the latency comes from, how scores are distributed, and which model versions are live.*

---

## What Broke When It Ran End to End

The unit and contract test suites were green before the full stack was executed. Running the complete lifecycle in containers still surfaced three defects that no test had caught:

- **MLflow rejected internal traffic.** MLflow 3 blocks unknown `Host` headers as DNS-rebinding protection, so containers calling `mlflow:5000` received HTTP 403. The server needed an explicit allowed-hosts list.
- **Artifacts were written to the wrong place.** The tracking server was configured with a local artifact root, which made the training container try to write to a path it could not access. Switching to server-proxied artifact storage fixed it.
- **Airflow could not import the pipelines.** The DAG file loaded fine in tests but failed inside the Airflow container because the package path was missing from its environment.

All three were configuration issues at the boundaries between services, exactly the layer that isolated tests do not exercise. They are now fixed in the Compose stack.

---

## Known Limits

- **Near real-time ingestion vs. real-time serving.** Online inference serves predictions in ~10 ms from the Feast online store, but feature freshness is bounded by the 5-minute Airflow micro-batch (`*/5 * * * *`) rather than sub-second streaming (e.g., Kafka + Flink or on-demand transformations).
- **Orchestration is partial.** Feature ingestion is scheduled in Airflow, but training and batch inference are still triggered through DVC and Compose rather than a single chained workflow.
- **Monitoring observes but does not act.** Dashboards are in place, but automated alerts and drift-triggered retraining are not yet wired.
- **Storage is local.** Parquet and SQLite stand in for a cloud warehouse and a production online store. Thanks to the feature store port, replacing them means swapping an adapter, not rewriting pipelines.

---

{{< details summary="Technical deep dive: domains, CI/CD security, and additional screenshots" >}}

### Domain matrix

| Store / Domain | Schedule & Store | Model (Target) | Serving Path | Entity Keys |
| :--- | :--- | :--- | :--- | :--- |
| `batch / credit` | `@daily` · Offline Parquet | `credit_risk_batch` (`default_label`) | Batch + API (`feast_offline`) | `application_id`, `customer_id` |
| `batch / fraud` | `@daily` · Offline Parquet | `fraud_batch` (`fraud_label`) | Batch + API (`feast_offline`) | `cc_num`, `customer_id` |
| `batch / churn` | `@daily` · Offline Parquet | `churn_batch` (`churn_label`) | Batch + API (`feast_offline`) | `customer_id` |
| `real_time / fraud` | `*/5 * * * *` · Parquet + SQLite Online | `fraud_online` (`fraud_label`) | Real-time API (`feast_online`) | `cc_num`, `customer_id` |

### CI/CD and supply-chain security

- **Selective execution:** path filters run only the test suites of the modules that changed, or all of them when `shared` changes.
- **Code and architecture:** Ruff (including security rules), strict Mypy, `import-linter` boundary contracts, and unit, contract, and end-to-end tests with real Feast and MLflow adapters.
- **ML-specific gates:** ModelScan and Fickling for unsafe model serialization, Pandera and Evidently AI for data drift.
- **Supply chain:** Gitleaks, OSV-Scanner, Opengrep SAST, Trivy, SBOM generation with Syft and Grype, Cosign signing, SLSA provenance, OWASP ZAP API scanning, CodeQL, and OpenSSF Scorecard.

### Additional screenshots

![Apache Airflow Grid view for the real_time_fraud_feature_pipeline DAG showing consecutive successful runs](/portfolio/img/ml-systems/airflow-dag-run.png)
*Consecutive successful runs of the real-time fraud feature pipeline.*

![MLflow 3 Training Runs table for experiment fti_pipelines showing four completed runs](/portfolio/img/ml-systems/mlflow-runs.png)
*Four training runs, one per domain, each linked to its registered model.*

![MLflow 3 trace inspector showing four spans: feast_point_in_time_join, value_skew_check, lightgbm_train_and_onnx_export, and validation_gate](/portfolio/img/ml-systems/mlflow-traces.png)
*A training run traced span by span, from the point-in-time join to the validation gate.*

![JupyterLab notebook importing the shared FeastFeatureStore, MlflowModelRegistry, and TabularPreprocessor adapters](/portfolio/img/ml-systems/jupyter-notebook.png)
*Validation notebooks reuse the same shared adapters as the pipelines, in read-only mode.*

![FastAPI Swagger documentation listing health, metrics, model reload, and inference endpoints](/portfolio/img/ml-systems/fastapi-swagger.png)
*The inference API: health and readiness probes, Prometheus metrics, hot model reload, and online and batch prediction.*

![Swagger UI execution of POST /predict/fraud_online on localhost returning HTTP 200 with feature_source feast_online, probability 0.32, and risk band medium](/portfolio/img/ml-systems/fastapi-predict-online.png)
*A live real-time fraud prediction served from the online store, with hardened HTTP security headers.*

![Prometheus target health page showing the inference API and Prometheus targets in UP state](/portfolio/img/ml-systems/prometheus-targets.png)
*Prometheus scraping the inference API every 5 seconds.*

{{< /details >}}

## Repository

- [ml-system-fti-pipelines](https://github.com/lis-r-barreto/ml-system-fti-pipelines): source code, Compose stack, and full technical README.
