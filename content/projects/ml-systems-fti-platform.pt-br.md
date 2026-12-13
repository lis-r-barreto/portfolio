---
title: "Plataforma de Sistemas de ML Financeiro (Arquitetura FTI & Google Cloud MLOps)"
description: "Pipelines containerizados de Feature, Training e Inference (FTI) para risco de crédito, fraude e churn com Feast, Airflow, LightGBM/ONNX, DVC, MLflow 3, FastAPI, Prometheus e Grafana."
date: 2026-12-13
tags: ["MLOps", "FTI Pipelines", "Feast", "Apache Airflow", "MLflow", "LightGBM", "ONNX", "FastAPI", "Prometheus", "Grafana", "DVC", "Docker", "Arquitetura Hexagonal"]
---

Uma **Plataforma de Sistemas de ML Financeiro** multi-repositório e containerizada, construída para evitar **training-serving skew**, **vazamento temporal (*data leakage*)**, **promoção não verificada de modelos** e **acoplamento monolítico**. Ela sintetiza **[Hopsworks FTI Pipelines](https://www.hopsworks.ai/post/mlops-to-ml-systems-with-fti-pipelines)** e **[Google Cloud MLOps Nível 1 e 2](https://docs.cloud.google.com/architecture/mlops-continuous-delivery-and-automation-pipelines-in-machine-learning)**.

**Repositórios:** [ml-system-feature-pipeline](https://github.com/lis-r-barreto/ml-system-feature-pipeline) · [ml-system-training-pipeline](https://github.com/lis-r-barreto/ml-system-training-pipeline) · [ml-system-inference-pipeline](https://github.com/lis-r-barreto/ml-system-inference-pipeline)

**Destaques:**
- **Isolamento Estrito F/T/I:** Três repositórios independentes em Docker; o Inference tem **zero** dependência de `financial-training-pipeline` ou libs de treino (`lightgbm`, `onnxmltools`, `skl2onnx`).
- **Feast Dual-Path:** Offline Parquet para domínios batch e Online Store SQLite para `fraud_online` (~10 ms de latência local em FastAPI + ONNX Runtime).
- **Gates no MLflow 3:** Value-skew, qualidade, convergência, paridade ONNX (`< 1e-5`), fairness por coorte e Champion-vs-Challenger condicionam a promoção a `@champion`.
- **Observabilidade & CI:** Prometheus + Grafana (Four Golden Signals + ciclo de vida ML), sink JSONL *append-only* e GitHub Actions CI (`ruff`, `mypy --strict`, `pytest`, GitFlow).

> **Escopo:** Implementação de referência local em Docker Compose nos três repositórios. A Seção 3 audita o que está coberto, parcial ou fora do escopo local frente às referências.

---

## 1. Arquitetura End-to-End & Matriz de Domínios

Cada pipeline tem ciclo de vida próprio e se comunica exclusivamente por dois contratos com estado — **Feast** (Feature Store) e **MLflow 3** (Model Registry):

```mermaid
flowchart TB
  subgraph F["1. Feature Pipeline — ml-system-feature-pipeline"]
    direction LR
    SIM["Fontes de Dados<br/>(Simulador &amp; CSV)"] --> AF["Airflow DAG Factory<br/>(Batch &amp; Micro-Batch 5m)"] --> VAL["Agreg. Causais (t - 1)<br/>Pandera + SHA-256"]
  end

  subgraph FS["Contrato com Estado 1 — Feast Feature Store"]
    direction LR
    OFF[("Offline Store<br/>Parquet")]
    ON[("Online Store<br/>SQLite Baixa Latência")]
  end

  subgraph T["2. Training Pipeline — ml-system-training-pipeline"]
    direction LR
    READ["Feast Read-Only<br/>Snapshot Point-in-Time"] --> TRAIN["TabularPreprocessor<br/>+ LightGBM / ONNX"] --> GATES["Gates Automatizados<br/>Qualidade, Paridade, Fairness"]
  end

  subgraph MR["Contrato com Estado 2 — MLflow 3 Model Registry (v3.18.0)"]
    REG[("LoggedModels, @mlflow.trace &amp; Aliases<br/>@challenger → @champion / @previous<br/>model.onnx + plain-dict preprocessor.joblib")]
  end

  subgraph I["3. Inference Pipeline — ml-system-inference-pipeline"]
    direction LR
    API["FastAPI + ONNX Runtime (:8000)<br/>&amp; Batch Scorer CLI"] --> SINK["Sink JSONL Online &amp;<br/>Batch Parquet / JSON / HTML"]
    API --> OBS["Prometheus (:9090) →<br/>Grafana (:3000) Golden Signals + ML"]
  end

  VAL --> OFF
  VAL -->|"real_time"| ON
  OFF -->|"feast_data (:ro)"| READ
  GATES -->|"registrar &amp; promover"| REG
  REG -->|"latest / @champion ONNX"| API
  OFF -->|"feast_data (:ro) batch"| API
  ON -->|"feast_data (:ro) online"| API
```

Todos os três repositórios espelham os mesmos quatro pares `(store_type, domain)` (com notebooks de validação `01`–`04` no Training):

| Store / Domínio | Agendamento & Feast | Modelo (*Target*) | Caminho de Serving | Chaves de Entidade |
| :--- | :--- | :--- | :--- | :--- |
| `batch / credit` | `@daily` · Offline Parquet | `credit_risk_batch` (`default_label`) | Batch + API (`feast_offline`) | `application_id`, `customer_id` |
| `batch / fraud` | `@daily` · Offline Parquet | `fraud_batch` (`fraud_label`) | Batch + API (`feast_offline`) | `cc_num`, `customer_id` |
| `batch / churn` | `@daily` · Offline Parquet | `churn_batch` (`churn_label`) | Batch + API (`feast_offline`) | `customer_id` |
| `real_time / fraud` | `*/5 * * * *` · Parquet + SQLite Online | `fraud_online` (`fraud_label`) | API Online (`feast_online`) | `cc_num`, `customer_id` |

---

## 2. Por Dentro dos Três Repositórios

### Feature Pipeline — `ml-system-feature-pipeline`

- **Porta Hexagonal `FeatureStore`:** Desacopla domínio do armazenamento (`FeastFeatureStore` em Parquet/SQLite; `InMemoryFeatureStore` para testes unitários offline).
- **Ingestão Causal & Validada:** Calcula janelas móveis causais `t - 1` (`1d`, `7d`, `30d`), aplicando **Pandera**, **SHA-256 `schema_hash`** e métricas de drift (`standardized_mean_shift`, `total_variation_distance`) antes de gravar features sem encoding.
- **Contratos de Consumo:** Expõe modo `read_only=True` (`registry.db` efêmero + `py.typed`) para montagens `feast_data:ro` e `get_online_features()` para serving online.
- **Airflow DAG Factory:** `dags/feature_ingest.py` gera uma DAG ativa por `(store_type, domain)` com PostgreSQL (`LocalExecutor`), outlets `Dataset` e volume `feast_data` (`uid=50000`).

![Airflow Domain DAGs](/portfolio/img/ml-systems/airflow-dags.png)
*Airflow UI exibindo as quatro DAGs (`batch` diário e `real_time` em micro-lotes de 5 minutos). Telas do Feast, `ADR-001` e `demo.mp4` estão no README do repositório.*

### Training Pipeline — `ml-system-training-pipeline`

- **Contratos Sem Duplicação:** Depende de `financial-feature-store` (`uv.sources` + Compose `additional_contexts: feature_store`, montando `feast_data:ro`).
- **Serialização Plain-Dict:** Ajusta `TabularPreprocessor` apenas no split temporal de treino e salva um dicionário puro (`format_version: 2`) com `model.onnx`, eliminando acoplamento de pickle na Inferência.
- **Gates Automatizados & Aliases:** Executa `check_value_skew`, treina `LGBMClassifier` → ONNX e valida qualidade (`ROC-AUC ≥ 0.75`, `Recall ≥ 0.65`, `Brier < 0.25`), convergência, `NaN/Inf`, paridade ONNX (`< 1e-5`), smoke check, fairness (`income_tier`, `home_ownership`) e não-regressão frente ao Champion (`tie_tolerance: 0.005`). Toda execução registra `@challenger` com `validation_report.json`; a promoção a `@champion` / `@previous` exige aprovação total.
- **MLflow 3 & Hardening Localhost:** Registra `LoggedModel`s, spans `@mlflow.trace` e tags de linhagem (`GIT_SHA`, `DVC_LOCK_HASH`, `dataset_sha256`, `feature_schema_hash`); MLflow (`127.0.0.1:5000`) e JupyterLab (`127.0.0.1:8888`) aceitam apenas localhost.

![MLflow Model Registry](/portfolio/img/ml-systems/mlflow-registry.png)
*MLflow Model Registry gerenciando versões e aliases `@champion` / `@challenger`.*

![MLflow Execution Traces](/portfolio/img/ml-systems/mlflow-traces.png)
*Spans `@mlflow.trace` cobrindo join, skew check, treino e gates. Runs detalhadas, notebooks JupyterLab, `ADR-001` e `demo.mp4` estão no README do repositório.*

### Inference Pipeline — `ml-system-inference-pipeline`

- **Integração Somente por Storage:** `MlflowModelReader` baixa apenas `model.onnx` e `preprocessor.joblib` de `http://mlflow:5000` (com fallback `--profile mlflow`) e infere somente via `onnxruntime` (`CPUExecutionProvider`).
- **`FeatureConsumer` Dual-Path:** Roteia `real_time` (`fraud_online`) para SQLite Online via `get_online_features()` (~10 ms local) e `batch` para `get_historical_features()`, com backfill de chaves, `feature_overrides` ou features inline.
- **Ciclo de Vida & Sinks:** Usa `MODEL_RESOLUTION_MODE=latest` por padrão (suportando `champion` e `champion_or_latest`) com hot-reload em `POST /models/reload`; `serve-batch` / `CreditRiskBatchScorer` valida esquemas Pandera e gera Parquet/JSON/HTML, e chamadas online gravam no `OnlinePredictionSink` (JSONL).
- **Hardening:** Usuário não-root `appuser` (`UID/GID 50000`), portas restritas a `127.0.0.1` (`8000`, `9090`, `3000`), regex allowlist em `model_name` contra injeção no MLflow e erros 500 sanitizados.
- **Observabilidade:** Prometheus (`v3.2.1`, scrape 5s) e Grafana (`11.5.2`) auto-provisionado monitoram os **Four Golden Signals** (Latency por `2xx`/`4xx`/`5xx`, Traffic, Errors, Saturation de CPU/RSS/FDs/in-flight) e ciclo de vida ML (latência `feature_fetch` vs. `onnx_inference`, scores, faixas de risco e versões carregadas).

![Live Real-Time Fraud Prediction](/portfolio/img/ml-systems/fastapi-predict-online.png)
*Chamada ao vivo `POST /predict/fraud_online` consultando a Online Store SQLite do Feast e inferindo com ONNX Runtime.*

![Grafana Four Golden Signals](/portfolio/img/ml-systems/grafana-golden-signals.png)
*Dashboard Grafana monitorando Latency, Traffic, Errors e Saturation.*

![Grafana ML Inference and Model Lifecycle](/portfolio/img/ml-systems/grafana-ml-lifecycle.png)
*Painéis ML no Grafana acompanhando `feature_fetch` vs. `onnx_inference`, faixas de risco, scores e versões carregadas. Swagger UI, Prometheus targets, `docs/api-contract.md`, `ADR-001` e `demo.mp4` estão no README do repositório.*

---

## 3. Auditoria Honesta Frente às Referências

### Hopsworks FTI Pipelines

- **Coberto:** Isolamento físico e de dependências entre F, T e I (`I` desacoplado de `T`); contratos via Feast + MLflow 3; features sem encoding com pré-processamento plain-dict reaplicado em `I`; agregações causais `t - 1` e checagens Pandera + SHA-256; joins offline + lookup online SQLite; serving batch + online e sink JSONL.
- **Trade-offs da PoC Local:** `real_time/fraud` usa micro-lotes de 5 minutos no Airflow (`*/5 * * * *`) em vez de streaming Kafka/Flink/Spark; storage usa Parquet + SQLite locais em vez de warehouse em nuvem + Redis; o sink JSONL não faz join automático de *ground truth* de volta para o Feast.

### Google Cloud MLOps (Níveis 1 & 2)

| Capacidade | Status | Implementação Concreta |
| :--- | :--- | :--- |
| **Pipelines modulares containerizados (N1)** | **Coberto** | Pipelines Docker independentes para F, T, I; notebooks restritos à exploração/validação (`make notebook`). |
| **Feature Store (N1)** | **Coberto** | Feast Offline (Parquet) e Online (SQLite) montados `:ro` por T e I. |
| **Validação automatizada de dados (N1)** | **Coberto** | Pandera + SHA-256 + métricas de drift em F; `check_value_skew()` em T; Pandera no `CreditRiskBatchScorer` (I). |
| **Validação automatizada de modelos (N1)** | **Coberto** | Qualidade, convergência, `NaN/Inf`, paridade ONNX, smoke check, fairness por coorte e gate Champion. |
| **Metadados de ML & Registry (N1)** | **Coberto** | MLflow 3 com params, métricas, flags de gates, `validation_report.json`, `LoggedModel`s, `@mlflow.trace`, linhagem e aliases. |
| **Orquestração de pipelines (N1)** | **Parcial** | Ingestão agendada no Airflow (outlets `Dataset`); T e Batch I rodam via `DVC` + Compose, sem DAG encadeando F → T → I. |
| **Serving & monitoramento (N1/N2)** | **Parcial** | FastAPI ONNX + hot-reload, Prometheus/Grafana (Golden Signals + ML) e sink JSONL existem; alertas automatizados e **CT** por drift **não implementados**. |
| **CI para código de pipeline (N2)** | **Coberto** | GitHub Actions `ci.yml` (`ruff`, `mypy --strict`, `pytest`, branch/PR) e `pr-promotion.yml` nos 3 repositórios. |
| **CD de pipelines & modelos (N2)** | **Não Coberto (PoC Local)** | `pr-promotion.yml` é *non-deploying*; execução local via Compose, reload manual (`make reload-models`) e sem deploy em nuvem/K8s ou canary. |

---

## 4. Padrões de Engenharia & Evolução para Produção

- **Baseline:** Python 3.12+, `uv`, `hatchling`, `DVC`, `ruff`, `mypy --strict`, `pytest`, `ADR-001` e governança GitFlow (`main`, `develop`, `release/v*`, `feature/*`) nos três repositórios.
- **Pontos de Evolução:** Migrar para BigQuery/Snowflake/Delta + Redis altera só o adaptador `FeatureStore`; latência sub-segundo em `real_time/fraud` troca só a ingestão *real-time* por Kafka + Flink/Spark Streaming mantendo DAGs `batch` e contratos intactos.
- **Wiring Compose:** `T` e `I` usam `additional_contexts: feature_store` (`../ml-system-feature-pipeline`) e compartilham `feast_data` e `mlflow_net` (com fallback `--profile mlflow` se o MLflow de treino estiver parado).

## Repositórios

- **Feature Pipeline:** [ml-system-feature-pipeline](https://github.com/lis-r-barreto/ml-system-feature-pipeline)
- **Training Pipeline:** [ml-system-training-pipeline](https://github.com/lis-r-barreto/ml-system-training-pipeline)
- **Inference Pipeline:** [ml-system-inference-pipeline](https://github.com/lis-r-barreto/ml-system-inference-pipeline)
