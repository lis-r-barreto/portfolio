---
title: "Plataforma de Sistemas de ML Financeiro (Arquitetura FTI & Google Cloud MLOps)"
description: "Pipelines containerizados de Feature, Training e Inference (FTI) orientados a produção para risco de crédito, detecção de fraude e churn com Feast, Apache Airflow, LightGBM/ONNX, DVC, MLflow 3, FastAPI, Prometheus e Grafana."
date: 2026-12-13
tags: ["MLOps", "FTI Pipelines", "Feast", "Apache Airflow", "MLflow", "LightGBM", "ONNX", "FastAPI", "Prometheus", "Grafana", "DVC", "Docker", "Arquitetura Hexagonal"]
---

Uma **Plataforma de Sistemas de ML Financeiro** multi-repositório e containerizada, desenhada para eliminar quatro modos de falha recorrentes em ML bancário: **training-serving skew**, **vazamento temporal de dados (*data leakage*)**, **promoção não verificada de modelos** e **pipelines monolíticos acoplados**.

A arquitetura combina duas referências canônicas:

1. **Hopsworks FTI Pipelines** (*[From MLOps to ML Systems with Feature/Training/Inference Pipelines](https://www.hopsworks.ai/post/mlops-to-ml-systems-with-fti-pipelines)*): Separação física estrita em repositórios independentes de **Feature (F)**, **Training (T)** e **Inference (I)**, comunicando-se exclusivamente por contratos com estado — a **Feature Store** (Feast) e o **Model Registry** (MLflow 3).
2. **Google Cloud MLOps Nível 1 e 2** (*[MLOps: Continuous Delivery and Automation Pipelines in Machine Learning](https://docs.cloud.google.com/architecture/mlops-continuous-delivery-and-automation-pipelines-in-machine-learning)*): Pipelines modulares containerizados, artefatos reproduzíveis (`DVC` + `GIT_SHA` + `DVC_LOCK_HASH` + `feature_schema_hash`), gates automatizados de dados/qualidade/paridade/fairness, promoção por aliases (`@challenger` → `@champion` / `@previous`) e observabilidade em produção.

> **Escopo & Status:** Todos os três repositórios (`ml-system-feature-pipeline`, `ml-system-training-pipeline` e `ml-system-inference-pipeline`) estão implementados, containerizados em Docker Compose e verificados por CI automatizado no GitHub Actions (`ruff`, `mypy --strict`, `pytest` e regras de governança GitFlow). Por se tratar de uma implementação de referência local em Docker Compose, a Seção 6 audita explicitamente o que está totalmente coberto, parcialmente coberto ou fora do escopo desta PoC em relação aos dois artigos de referência.

---

## 1. Arquitetura Geral do Sistema

Em bases de código monolíticas de ML, engenharia de atributos, treinamento e *serving* acabam fortemente acoplados, gerando **training-serving skew**, **vazamento temporal de dados** e deploys frágeis. Esta plataforma impõe fronteiras FTI claras entre três repositórios independentes:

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

### Princípios Arquiteturais Aplicados

| Princípio | Referência Hopsworks FTI / Google MLOps | Implementação Concreta na Plataforma |
| :--- | :--- | :--- |
| **Isolamento FTI & Acoplamento Zero T↔I** | Ciclos de vida independentes para F, T e I | Repositórios Git, Dockerfiles e dependências `pyproject.toml` separados. `I` tem **zero** dependência de `financial-training-pipeline`, `lightgbm`, `onnxmltools` ou `skl2onnx`; `T` serializa um dicionário puro `preprocessor.joblib` (`format_version: 2`) carregado pelo `InferencePreprocessor` em `I`. |
| **Features Não Codificadas** | Armazenar features brutas/reutilizáveis; codificar em T e I | O Feast armazena features sem encoding; o `TabularPreprocessor` é ajustado estritamente no split de treino e empacotado junto ao `model.onnx` para reaplicação idêntica em `I`. |
| **Consumo Dual-Path no Feast** | Joins históricos offline & consultas online de baixa latência | O pacote compartilhado `financial-feature-store` (`read_only=True`) expõe `get_historical_features()` para `T` e `I` batch, e `get_online_features()` para `I` em `real_time/fraud`. |
| **Segurança Point-in-Time / Causal** | Prevenir vazamento temporal (*data leakage*) | Agregações em janelas móveis (`1d`, `7d`, `30d`) são estritamente causais (`t - 1`) e validadas antes da ingestão com Pandera e `schema_hash` SHA-256. |
| **Gates Automatizados de MLOps** | Gates de validação do Google MLOps Nível 1/2 | O Training registra toda execução como `@challenger` e promove para `@champion` apenas após aprovação em qualidade, convergência, `NaN/Inf`, value-skew, paridade ONNX, smoke check, fairness por coorte e Champion-vs-Challenger. |
| **Observabilidade & Sink de Predições** | Linhagem, Four Golden Signals & log de predições | O MLflow 3 registra `GIT_SHA`, `DVC_LOCK_HASH`, `feature_view_version`, `feature_schema_hash` e spans `@mlflow.trace`; o Inference expõe Prometheus + Grafana (Four Golden Signals + métricas de ML) e sink JSONL *append-only*. |

---

## 2. Matriz de Domínios e Tipos de Store

Todos os três repositórios espelham exatamente as mesmas quatro combinações de `(store_type, domain)`, modeladas a partir de casos reais do setor financeiro:

| Store Type | Domínio | Agendamento Airflow | Materialização Feast | Modelo (*Target*) | Modo de Serving na Inferência | Chaves de Entidade |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `batch` | `credit` | `@daily` | Offline Parquet | `credit_risk_batch` (`default_label`) | Batch + API Sob Demanda (`feast_offline`) | `application_id`, `customer_id` |
| `batch` | `fraud` | `@daily` | Offline Parquet | `fraud_batch` (`fraud_label`) | Batch + API Sob Demanda (`feast_offline`) | `cc_num`, `customer_id` |
| `batch` | `churn` | `@daily` | Offline Parquet | `churn_batch` (`churn_label`) | Batch + API Sob Demanda (`feast_offline`) | `customer_id` |
| `real_time` | `fraud` | `*/5 * * * *` | Offline Parquet + SQLite Online | `fraud_online` (`fraud_label`) | API Online em Tempo Real (`feast_online`) | `cc_num`, `customer_id` |

Cada domínio possui ainda um notebook dedicado de validação em `ml-system-training-pipeline` (`01_batch_credit_training.ipynb`, `02_batch_fraud_training.ipynb`, `03_batch_churn_training.ipynb` e `04_realtime_fraud_training.ipynb`).

---

## 3. Repositório 1: `ml-system-feature-pipeline` (Feature Pipeline)

O **Feature Pipeline** é responsável pela ingestão de dados, engenharia de atributos causal, validação de esquema/drift e materialização no **Feast**, sem qualquer dependência de treinamento ou serving.

### Arquitetura Interna (Portas e Adaptadores / Hexagonal)

```mermaid
flowchart TB
  subgraph Entry["Camada de Orquestração"]
    direction LR
    DAG["Airflow DAG Factory<br/>(dags/feature_ingest.py)"]
    DVC_F["Pipeline DVC<br/>(feast_apply → feature_ingest)"]
  end

  subgraph Core["Núcleo de Domínio &amp; Validação"]
    direction LR
    REG_F["Domain Registry<br/>(4 pares store × domínio)"] --> AGG["Agregações Causais<br/>(1d, 7d, 30d em t - 1)"] --> VAL_F["Pandera + SHA-256<br/>+ Métricas de Drift"]
  end

  PORT(["Porta Hexagonal: Protocolo FeatureStore"])

  subgraph Adapters["Adaptadores de Armazenamento"]
    direction LR
    FEAST[("FeastFeatureStore<br/>Parquet Offline + SQLite Online")]
    MEM[("InMemoryFeatureStore<br/>Testes Unitários Offline")]
  end

  DAG --> REG_F
  DVC_F --> REG_F
  VAL_F --> PORT
  PORT --> FEAST
  PORT --> MEM
```

### Principais Decisões de Engenharia (`ADR-001`)

- **Desacoplamento Hexagonal:** `InMemoryFeatureStore` permite testes unitários rápidos e determinísticos sem Docker ou infraestrutura Feast, enquanto `FeastFeatureStore` gerencia o armazenamento offline em Parquet e materialização online em SQLite.
- **Modo Consumidor `read_only=True` & `py.typed`:** Permite que containers downstream de `Training` e `Inference` montem `feast_data:ro` usando um `registry.db` efêmero para resolver caminhos de `FileSource` sem exigir permissão de escrita no volume compartilhado.
- **Consulta Online de Baixa Latência (`get_online_features()`):** Adicionada à porta `FeatureStore` e ao adaptador `FeastFeatureStore` para que a inferência `real_time/fraud` consulte diretamente a Online Store SQLite do Feast.
- **Entidades e Feature Views no Feast:** Estruturadas em torno das entidades `customer`, `credit_card` e `loan_application`, expondo `customer_profiles`, `card_window_aggs`, `card_window_aggs_by_customer`, `credit_applications` e `credit_applications_by_customer`.
- **Qualidade de Dados e Drift Pré-Ingestão:** Cada lote passa por validação de esquema/invariantes com **Pandera** e verificação determinística de **SHA-256 `schema_hash`** antes de gravar no Feast, emitindo métricas de drift (`standardized_mean_shift` e `total_variation_distance`).
- **Airflow DAG Factory:** `dags/feature_ingest.py` gera dinamicamente uma DAG ativa por par `(store_type, domain)` (`<store_type>_<domain>_feature_pipeline`), com PostgreSQL (`LocalExecutor`), outlets `Dataset` e volume Docker compartilhado `feast_data` (`uid=50000, gid=0`).

### Feature Pipeline em Execução

![Airflow Domain DAGs](/portfolio/img/ml-systems/airflow-dags.png)
*Interface do Airflow exibindo as quatro DAGs orientadas a domínio (`batch` diário e `real_time` em micro-lotes de 5 minutos).*

![Airflow Real-Time Fraud Micro-Batch Run](/portfolio/img/ml-systems/airflow-dag-run.png)
*Grafo de execução da DAG em micro-lote `real_time_fraud_feature_pipeline`.*

![Feast Feature Store UI](/portfolio/img/ml-systems/feast-ui.png)
*Interface do Feast exibindo as entidades registradas e as feature views sem encoding.*

---

## 4. Repositório 2: `ml-system-training-pipeline` (Training Pipeline)

O **Training Pipeline** consome snapshots *point-in-time* de features sem encoding do Feast (montando `ml-system-feature-pipeline_feast_data` em modo somente leitura `:ro`), treina modelos **LightGBM**, exporta artefatos **ONNX**, aplica gates automatizados de validação e gerencia o ciclo de vida no **MLflow 3**.

### Fluxo de Treinamento, Validação em Gates e Promoção

```mermaid
flowchart TB
  subgraph Train["1. Dados, Skew Check &amp; Treinamento"]
    direction LR
    FS_RO[("FeastFeatureStore (:ro)<br/>Snapshot Point-in-Time")] --> SPLIT["Split Temporal +<br/>check_value_skew()"] --> PREP["TabularPreprocessor<br/>(Apenas Split de Treino)"] --> LGBM["LGBMClassifier<br/>→ ONNX + Smoke Check"]
  end

  subgraph Gates["2. Gates Automatizados de Validação MLOps"]
    direction LR
    G1["Qualidade, Convergência &amp; Fin.<br/>AUC ≥ 0.75 | Recall ≥ 0.65 | Brier &lt; 0.25"]
    G2["Paridade ONNX &amp; Value-Skew<br/>Dif. Máx. &lt; 1e-5 | Smoke OK"]
    G3["Fairness por Coorte &amp; Champion<br/>Recall ≥ 0.50 | Gap ≤ 0.25 | Tie 0.005"]
  end

  subgraph Registry["3. Auditoria MLflow 3 &amp; Promoção por Alias"]
    direction LR
    CHAL["Registrar @challenger<br/>LoggedModel + @mlflow.trace + Relatório"]
    REJECT["Falha em Gate<br/>Manter Apenas @challenger (Sem Promoção)"]
    PROM["Todos Aprovados<br/>Promover @challenger → @champion / @previous"]
  end

  LGBM --> G1
  LGBM --> G2
  LGBM --> G3
  G1 --> CHAL
  G2 --> CHAL
  G3 --> CHAL
  CHAL -->|"gates aprovados"| PROM
  CHAL -.->|"gate reprovado"| REJECT
```

### Principais Decisões de Engenharia (`ADR-001`)

- **Pacote Compartilhado Sem Duplicação:** Depende diretamente de `financial-feature-store` (`../ml-system-feature-pipeline`) via `uv.sources` e `additional_contexts: feature_store` no Docker Compose, garantindo contrato único entre F e T.
- **Pré-processador Desacoplado em Dicionário Puro (`format_version: 2`):** O `TabularPreprocessor` é ajustado estritamente no split temporal de treino e serializado via `joblib` como um dicionário Python puro (`transformer`, `input_columns`, `feature_names`, `target_column`, `fitted_at`) junto ao `model.onnx`, permitindo que a `Inference` reaplique as mesmas transformações sem importar `financial-training-pipeline`.
- **Gates Automatizados de Validação e Equidade (`configs/credit_risk.yaml` & `gates.py`):**
  - **Value-Skew Pré-Treino (`check_value_skew`):** Valida tamanho dos splits (`min_rows_per_split: 10`), classes do alvo, `max_null_rate: 0.50`, `+/-Inf`, `max_numeric_z_shift: 3.5` e `max_categorical_tvd: 0.45`.
  - **Qualidade Preditiva e Convergência:** `min_roc_auc: 0.75`, `min_default_recall: 0.65`, `max_brier_score: 0.25`, queda de `binary_logloss` e predições finitas.
  - **Paridade de Runtime e Smoke Check:** `max_onnx_diff: 1.0e-5` entre LightGBM nativo e `onnxruntime`, além de smoke test de execução ONNX.
  - **Equidade (*Cohort Fairness*) e Não-Regressão:** Avalia fatias de `income_tier` e `home_ownership` (`min_slice_samples: 5`, `min_cohort_recall: 0.50`, `max_cohort_recall_gap: 0.25`) e compara com o `@champion` atual (`tie_tolerance: 0.005`). Toda execução ajustada é registrada como `@challenger` para auditoria; a promoção para `@champion` só ocorre quando todos os gates passam.
- **Observabilidade MLflow 3, JupyterLab & Segurança Localhost:** Cada execução registra parâmetros, métricas, flags booleanas de gates, `validation_report.json`, `LoggedModel`s nativos e spans `@mlflow.trace`. Um serviço dedicado **JupyterLab** (`make notebook`) fornece notebooks de validação por domínio (`01`–`04`), e tanto o MLflow (`127.0.0.1:5000`) quanto o JupyterLab (`127.0.0.1:8888`) fazem bind exclusivo em localhost.

### Training Pipeline em Execução

![MLflow Training Runs](/portfolio/img/ml-systems/mlflow-runs.png)
*Interface do MLflow rastreando execuções por domínio, métricas e resultados dos gates.*

![MLflow Model Registry](/portfolio/img/ml-systems/mlflow-registry.png)
*MLflow Model Registry com versões de modelos e aliases de promoção (`@champion` / `@challenger`).*

![MLflow Execution Traces](/portfolio/img/ml-systems/mlflow-traces.png)
*Spans `@mlflow.trace` do MLflow 3 capturando cada etapa do pipeline de treinamento.*

![JupyterLab Per-Training Notebook](/portfolio/img/ml-systems/jupyter-notebook.png)
*Ambiente JupyterLab containerizado validando modelos treinados e features do Feast.*

---

## 5. Repositório 3: `ml-system-inference-pipeline` (Inference Pipeline)

O **Inference Pipeline** fecha a tríade FTI como uma camada de serving isolada e **exclusivamente ONNX** (**FastAPI + ONNX Runtime + Batch Scorer orientado a domínio**) com observabilidade em **Prometheus** e **Grafana**. Ele possui zero dependência de build ou runtime de `ml-system-training-pipeline` ou de bibliotecas de treinamento (`lightgbm`, `onnxmltools`, `skl2onnx`).

### Arquitetura de Inferência, Feast Dual-Path & Observabilidade

```mermaid
flowchart TB
  subgraph Upstream["Contratos Upstream com Estado (Somente Leitura)"]
    direction LR
    FS_I[("FeastFeatureStore (:ro)<br/>SQLite Online + Parquet Offline")]
    MLF_I[("MLflow Model Registry<br/>http://mlflow:5000<br/>model.onnx + preprocessor.joblib")]
  end

  subgraph Serve["Camada de Serving (UID 50000, Apenas ONNX Runtime)"]
    direction LR
    CONS["FeatureConsumer<br/>(online / offline / backfill)"]
    LOAD["ModelLoader Thread-Safe<br/>(Hot-Reload + InferencePreprocessor)"]
    API_I["API FastAPI (:8000)<br/>POST /predict/{model_name}"]
    BATCH_I["Batch Scorer CLI (serve-batch)<br/>&amp; POST /predict/batch/credit-risk"]
  end

  subgraph Outputs["Sinks de Predição &amp; Observabilidade"]
    direction LR
    SINK_ON["OnlinePredictionSink<br/>JSONL Append-only"]
    SINK_B["Artefatos Batch<br/>Parquet + JSON + HTML"]
    PROM["Prometheus (:9090)<br/>scrape /metrics 5s"] --> GRAF["Grafana (:3000)<br/>Four Golden Signals + ML"]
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

### Principais Decisões de Engenharia (`ADR-001` & `docs/api-contract.md`)

- **Acoplamento Zero ao Código de Treinamento:** O `MlflowModelReader` consulta `http://mlflow:5000` pela rede externa Docker `ml-system-training-pipeline_default` (com fallback opcional `--profile mlflow` montando o volume compartilhado `mlflow_data` caso a stack de treino esteja parada) e baixa apenas `bundle/model.onnx` e `bundle/preprocessor.joblib`, carregados por `InferencePreprocessor` e `onnxruntime` (`CPUExecutionProvider`).
- **Consulta Dual-Path no Feast (`FeatureConsumer`):** Roteia `real_time` (`fraud_online`) para a Online Store SQLite via `get_online_features()` (~10 ms de latência ponta a ponta observada em Docker local) e domínios `batch` para `get_historical_features()`. Suporta backfill automático de chaves secundárias (`customer_id` a partir de `application_id` ou `cc_num`), `feature_overrides` por linha e `features` inline sem encoding.
- **Resolução de Modelos & Hot-Reload Sem Downtime:** Usa `MODEL_RESOLUTION_MODE=latest` por padrão (suportando também `champion` e `champion_or_latest` via variável de ambiente) com hot-reload thread-safe via `POST /models/reload` (`make reload-models`). Rotas expostas: `GET /health`, `GET /ready`, `GET /models`, `GET /models/{model_name}/sample-entities`, `POST /models/reload`, `POST /predict/{model_name}`, `POST /predict/batch/credit-risk` e `GET /metrics`.
- **Saídas Batch & Sink de Predições Online:** O `CreditRiskBatchScorer` valida entradas e saídas com esquemas Pandera e grava atomicamente Parquet versionado, `latest_predictions.parquet`, `portfolio_summary.json` e `portfolio_report.html`. `fraud_batch` e `churn_batch` gravam Parquet versionado e `summary.json`. Toda predição online é gravada em `/app/artifacts/predictions/online/<model_name>/predictions.jsonl`.
- **Endurecimento de Segurança (*Hardening*):** Tanto `docker/Dockerfile.api` quanto `docker/Dockerfile.serve` executam como usuário não-root `appuser` (`UID/GID 50000`, alinhado à posse do volume `feast_data`, shell `/usr/sbin/nologin`). Todas as portas expostas (`8000`, `9090`, `3000`) fazem bind exclusivo em `127.0.0.1`. `model_name` é validado contra a allowlist `^[a-zA-Z0-9][a-zA-Z0-9_.-]{0,127}$` para evitar injeção de filtro no MLflow, e erros HTTP 500 são sanitizados.
- **Observabilidade (Four Golden Signals + Ciclo de Vida de ML):** O Prometheus (`v3.2.1`) coleta `api:8000/metrics` a cada 5 segundos; o Grafana (`11.5.2`) provisiona automaticamente o datasource e o dashboard **Financial ML Inference API — Four Golden Signals & ML Overview**:
  - **Four Golden Signals:** **Latency** HTTP (`inference_http_request_duration_seconds` segmentada por `status_class`: `2xx`/`4xx`/`5xx`), **Traffic** (`inference_http_requests_total`), **Errors** (% `4xx`/`5xx` + `inference_errors_total`) e **Saturation** (CPU %, memória RSS, FDs abertos %, `inference_http_requests_in_progress`).
  - **Ciclo de Vida de ML:** `inference_stage_duration_seconds` (`feature_fetch` vs. `onnx_inference` vs. `total`), `inference_predictions_total` (por modelo, versão, classe predita e faixa de risco), `inference_prediction_probability`, `inference_model_loaded_version`, `inference_model_reloads_total`, `inference_batch_runs_total` / `inference_batch_rows_scored` e `inference_prediction_sink_records_total`.

### Inference Pipeline em Execução

![FastAPI Swagger UI](/portfolio/img/ml-systems/fastapi-swagger.png)
*Swagger UI da FastAPI expondo rotas de saúde, registro de modelos, predição online e scoring batch de risco de crédito.*

![Live Real-Time Fraud Prediction](/portfolio/img/ml-systems/fastapi-predict-online.png)
*Execução ao vivo de `POST /predict/fraud_online` consultando a Online Store SQLite do Feast e inferindo com ONNX Runtime.*

![Prometheus Targets](/portfolio/img/ml-systems/prometheus-targets.png)
*Prometheus coletando o endpoint `/metrics` da API de Inferência containerizada a cada 5 segundos.*

![Grafana Four Golden Signals](/portfolio/img/ml-systems/grafana-golden-signals.png)
*Dashboard do Grafana monitorando Latency, Traffic, Errors e Saturation (Four Golden Signals).*

![Grafana ML Inference and Model Lifecycle](/portfolio/img/ml-systems/grafana-ml-lifecycle.png)
*Painéis de Ciclo de Vida de ML no Grafana acompanhando latência de `feature_fetch` vs. `onnx_inference`, predições por faixa de risco, distribuição de scores e versões carregadas do MLflow.*

---

## 6. Cobertura Frente às Referências (Auditoria Honesta de Escopo)

Para manter o artigo estritamente fiel ao que existe nos três repositórios, abaixo está a auditoria explícita em relação aos dois artigos de referência que inspiraram a plataforma.

### Hopsworks FTI Pipelines

- **Coberto:**
  - Isolamento físico estrito entre **Feature**, **Training** e **Inference** em repositórios, Dockerfiles e grafos de dependência distintos (`I` sem dependência alguma de `T`).
  - Comunicação exclusiva por contratos com estado (**Feast** e **MLflow 3**).
  - Armazenamento de features sem encoding no Feast combinado ao pré-processamento ajustado no treino (`TabularPreprocessor` → dicionário puro `preprocessor.joblib`) e reaplicado de forma idêntica na inferência.
  - Agregações causais `t - 1`, validação pré-ingestão com Pandera + SHA-256, joins históricos *point-in-time*, consulta online SQLite de baixa latência, inferência batch + online e sink de predições *append-only*.
- **Parcialmente Coberto / Trade-offs Explícitos da PoC:**
  - `real_time/fraud` usa micro-lotes de 5 minutos no Airflow (`*/5 * * * *`) em vez de um motor contínuo sub-segundo (Kafka + Flink/Spark Streaming).
  - Os adaptadores usam Parquet (offline) e SQLite (online) locais em vez de data warehouse em nuvem + Redis.
  - O sink online grava predições localmente em JSONL; não há job automatizado de junção com *ground truth* realimentando o Feast.

### Google Cloud MLOps (Níveis 1 & 2)

| Capacidade no Artigo de Referência | Status | O Que Existe nos Repositórios |
| :--- | :--- | :--- |
| **Pipelines modulares e containerizados (Nível 1)** | **Coberto** | Pipelines independentes e containerizados para Feature, Training e Inference; notebooks restritos à exploração/validação (`make notebook`). |
| **Feature Store (Nível 1)** | **Coberto** | Feast Offline (Parquet) e Online (SQLite), montados `:ro` pelo Training e pelo Inference. |
| **Validação Automatizada de Dados (Nível 1)** | **Coberto** | Invariantes Pandera + `schema_hash` SHA-256 + métricas de drift em `F`; `check_value_skew()` pré-treino em `T`; validação Pandera de entrada/saída no `CreditRiskBatchScorer` (`I`). |
| **Validação Automatizada de Modelos & Champion Gate (Nível 1)** | **Coberto** | Gates de qualidade, convergência, `NaN/Inf`, paridade ONNX, smoke check, fairness por coorte e não-regressão Champion-vs-Challenger condicionando a promoção a `@champion`. |
| **Metadados de ML & Model Registry (Nível 1)** | **Coberto** | MLflow 3 registrando parâmetros, métricas, flags dos gates, `validation_report.json`, `LoggedModel`s, `@mlflow.trace`, tags de linhagem (`GIT_SHA`, `DVC_LOCK_HASH`, `dataset_sha256`, `feature_schema_hash`) e aliases. |
| **Orquestração Agendada de Pipelines (Nível 1)** | **Parcial** | A ingestão de features roda agendada no Airflow (emitindo outlets `Dataset`); Training e Batch Inference são reproduzíveis via `DVC` (`dvc.yaml`, `params.yaml`) + Docker Compose (`make train-all`, `make serve-batch-all`), sem DAGs do Airflow ou gatilhos encadeando F → T → I. |
| **Serving & Monitoramento Operacional/ML (Nível 1/2)** | **Parcial** | Serving ONNX em FastAPI com hot-reload (`POST /models/reload`), Prometheus + Grafana (Four Golden Signals + métricas de ML) e sink JSONL existem; regras de alerta automatizadas e loops de **Continuous Training (CT)** disparados por drift **não estão implementados**. |
| **CI para Código de Pipeline (Nível 2)** | **Coberto** | GitHub Actions `ci.yml` nos 3 repositórios (`ruff`, `mypy --strict`, `pytest`, validação de branch/PR convencional) e `pr-promotion.yml` (abertura automática de PRs e tags SemVer com merge manual). |
| **CD de Pipelines & Modelos (Nível 2)** | **Não Coberto (Escopo PoC Local)** | `pr-promotion.yml` é explicitamente *non-deploying*; os containers rodam localmente via Docker Compose, recargas de modelo são manuais (`make reload-models`) e não há push para registry em nuvem, deploy em Kubernetes/Cloud Run ou rollout canary/shadow. |

---

## 7. Padrões de Engenharia, Trade-offs & Repositórios

Todos os três repositórios aplicam padrões consistentes de engenharia de software:

- **Empacotamento e Runtime:** Python 3.12+, `uv`, `hatchling`, `Makefile` e `Docker Compose`.
- **Análise Estática e Testes Automatizados:** `ruff` (lint + formatação), `mypy --strict`, `pre-commit` e `pytest`. Feature e Training dividem a suíte em `tier1_features`, `tier3_ml_apps` e `governance`; Inference executa suítes de API, batch-scorer (com fixtures ONNX sintéticas) e `governance` — tudo exigido via `make check` e CI no GitHub Actions.
- **Reprodutibilidade e Governança:** `DVC` (`dvc.yaml`, `params.yaml`), Architecture Decision Records (`docs/adr/ADR-001-*.md`) e validação automatizada de **GitFlow** (`main`, `develop`, `release/v*`, `feature/*`).

### Trade-offs Explícitos (`ADR-001` em F, T e I)

- **Latência de Features vs. Complexidade Operacional:** `real_time/fraud` executa em micro-lotes de 5 minutos no Airflow (`*/5 * * * *`) em vez de um daemon contínuo. Caso o domínio exija atualização sub-segundo em produção, apenas a ingestão `real_time` migra para Kafka + Flink/Spark Streaming gravando direto na online store do Feast, mantendo as DAGs `batch` no Airflow.
- **Adaptadores de Armazenamento Intercambiáveis:** A PoC local usa Parquet (offline) e SQLite (online). Como a regra de domínio depende apenas da porta `FeatureStore`, evoluir para BigQuery/Snowflake/Delta + Redis altera exclusivamente a camada de adaptador.
- **Wiring Local Cross-Repo no Compose:** Os builds Docker de `T` e `I` referenciam `../ml-system-feature-pipeline` via `additional_contexts: feature_store`, e `I` consome o volume externo `ml-system-feature-pipeline_feast_data` e a rede `ml-system-training-pipeline_default` (com fallback `--profile mlflow` quando a stack de treinamento estiver parada).

## Repositórios

- **Feature Pipeline:** [ml-system-feature-pipeline](https://github.com/lis-r-barreto/ml-system-feature-pipeline)
- **Training Pipeline:** [ml-system-training-pipeline](https://github.com/lis-r-barreto/ml-system-training-pipeline)
- **Inference Pipeline:** [ml-system-inference-pipeline](https://github.com/lis-r-barreto/ml-system-inference-pipeline)
