---
title: "Plataforma de Sistemas de ML Financeiro (Arquitetura FTI & Google Cloud MLOps)"
description: "Pipelines containerizados de Feature, Training e Inference (FTI) orientados a produção para risco de crédito, detecção de fraude e churn com Feast, Airflow, LightGBM/ONNX, DVC e MLflow."
date: 2026-12-12
tags: ["MLOps", "FTI Pipelines", "Feast", "Apache Airflow", "MLflow", "LightGBM", "ONNX", "DVC", "Docker", "Arquitetura Hexagonal"]
---

Uma **Plataforma de Sistemas de ML Financeiro** multi-repositório e containerizada, desenhada para eliminar os quatro modos de falha mais comuns em ML bancário: **training-serving skew**, **vazamento temporal de dados (*data leakage*)**, **promoção não verificada de modelos** e **pipelines monolíticos acoplados**.

A arquitetura combina duas referências canônicas:

1. **Hopsworks FTI Pipelines** (*[From MLOps to ML Systems with Feature/Training/Inference Pipelines](https://www.hopsworks.ai/post/mlops-to-ml-systems-with-fti-pipelines)*): Separação física estrita em repositórios independentes de **Feature (F)**, **Training (T)** e **Inference (I)**, comunicando-se exclusivamente por contratos com estado — a **Feature Store** (Feast) e o **Model Registry** (MLflow 3).
2. **Google Cloud MLOps Nível 1 e 2** (*[MLOps: Continuous Delivery and Automation Pipelines in Machine Learning](https://docs.cloud.google.com/architecture/mlops-continuous-delivery-and-automation-pipelines-in-machine-learning)*): Orquestração automatizada (`Airflow` + `DVC`), linhagem reproduzível (`GIT_SHA`, `DVC_LOCK_HASH`, `schema_hash`), gates automatizados de qualidade/paridade/fairness e promoção por aliases (`@challenger` → `@champion`).

> **Escopo & Status:** `ml-system-feature-pipeline` e `ml-system-training-pipeline` estão implementados, containerizados e verificados sob gates estritos de qualidade. `ml-system-inference-pipeline` é a próxima fase para fechar o ciclo completo FTI.

---

## 1. Arquitetura Geral do Sistema

Em bases de código monolíticas de ML, engenharia de atributos, treinamento e *serving* acabam fortemente acoplados, gerando **training-serving skew**, **vazamento temporal de dados** e deploys frágeis. Esta plataforma impõe fronteiras FTI claras entre repositórios independentes:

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

  subgraph MR["Contrato com Estado 2 — MLflow 3 Model Registry"]
    REG[("LoggedModels, @mlflow.trace &amp; Aliases<br/>@challenger → @champion / @previous")]
  end

  subgraph I["3. Inference Pipeline — ml-system-inference-pipeline (Próxima Fase)"]
    direction LR
    SERVE["Scoring Batch &amp; Real-Time<br/>(ONNX Runtime)"] --> MON["Logging de Predições &amp;<br/>Gatilho de Retreino"]
  end

  VAL --> OFF
  VAL -->|"real_time"| ON
  OFF -->|"feast_data (:ro)"| READ
  GATES -->|"gates aprovados"| REG
  REG -->|"@champion ONNX"| SERVE
  ON -->|"features baixa latência"| SERVE
  MON -.->|"Gatilho MLOps Nível 2"| AF
```

### Princípios Arquiteturais Aplicados

| Princípio | Referência Hopsworks FTI / Google MLOps | Implementação Concreta na Plataforma |
| :--- | :--- | :--- |
| **Isolamento de Repositórios FTI** | Ciclos de vida independentes para F, T e I | Repositórios Git, Dockerfiles e dependências `pyproject.toml` separados. |
| **Features Não Codificadas** | Armazenar features brutas/reutilizáveis; codificar em T e I | O Feast armazena features sem encoding; o `TabularPreprocessor` é ajustado no treino e empacotado com o modelo. |
| **Contratos Sem Duplicação** | Esquemas compartilhados entre pipelines | O Training depende de `financial-feature-store` para portas `FeatureStore`, `DOMAIN_REGISTRY` e contratos. |
| **Segurança Point-in-Time / Causal** | Prevenir vazamento temporal (*data leakage*) | Agregações em janelas móveis (`1d`, `7d`, `30d`) são estritamente causais (`t - 1`) e validadas antes da ingestão. |
| **Gates Automatizados de MLOps** | Gates de CI/CT do Google MLOps Nível 1/2 | A promoção para `@challenger` / `@champion` só ocorre após aprovação em qualidade, paridade ONNX, skew e fairness. |
| **Linhagem e Observabilidade Total** | Rastreamento de metadados e artefatos | Cada execução no MLflow registra `GIT_SHA`, `DVC_LOCK_HASH`, `feature_view_version`, `feature_schema_hash` e spans `@mlflow.trace`. |

---

## 2. Matriz de Domínios e Tipos de Store

Ambos os repositórios implementados espelham exatamente as mesmas quatro combinações de `(store_type, domain)`, modeladas a partir de casos reais do setor financeiro:

| Store Type | Domínio | Agendamento Airflow | Materialização Feast | Nome do Modelo | Alvo (*Target*) | Notebook de Treino |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `batch` | `credit` | `@daily` | Offline Parquet | `credit_risk_batch` | `default_label` | `01_batch_credit_training.ipynb` |
| `batch` | `fraud` | `@daily` | Offline Parquet | `fraud_batch` | `fraud_label` | `02_batch_fraud_training.ipynb` |
| `batch` | `churn` | `@daily` | Offline Parquet | `churn_batch` | `churn_label` | `03_batch_churn_training.ipynb` |
| `real_time` | `fraud` | `*/5 * * * *` | Offline Parquet + SQLite Online | `fraud_online` | `fraud_label` | `04_realtime_fraud_training.ipynb` |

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
- **Entidades e Feature Views no Feast:** Estruturadas em torno das entidades `customer`, `credit_card` e `loan_application`, expondo `customer_profiles`, `card_window_aggs`, `card_window_aggs_by_customer`, `credit_applications` e `credit_applications_by_customer`.
- **Qualidade de Dados e Drift Pré-Ingestão:** Cada lote passa por validação de esquema/invariantes com **Pandera** e verificação determinística de **SHA-256 `schema_hash`** antes de gravar no Feast, emitindo métricas de drift (`standardized_mean_shift` e `total_variation_distance`).
- **Airflow DAG Factory:** `dags/feature_ingest.py` gera dinamicamente uma DAG ativa por par `(store_type, domain)` (`<store_type>_<domain>_feature_pipeline`), com PostgreSQL (`LocalExecutor`) e volume Docker compartilhado `feast_data` (`uid=50000, gid=0`).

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
  subgraph Train["1. Dados &amp; Treinamento"]
    direction LR
    FS_RO[("FeastFeatureStore (:ro)<br/>Snapshot Point-in-Time")] --> PREP["Split Temporal &amp;<br/>TabularPreprocessor"] --> LGBM["LGBMClassifier<br/>→ Exportação ONNX"]
  end

  subgraph Gates["2. Gates Automatizados de Validação MLOps"]
    direction LR
    G1["Gate de Qualidade<br/>AUC ≥ 0.75 | Recall ≥ 0.65<br/>Brier ≤ 0.25"]
    G2["Paridade ONNX &amp; Skew<br/>Dif. Máx. ≤ 1e-5"]
    G3["Gate de Fairness<br/>Recall ≥ 0.50 | Gap ≤ 0.25"]
  end

  subgraph Registry["3. Promoção &amp; MLflow 3 Registry"]
    direction LR
    REJECT["Falha em Gate<br/>Registrar Relatório &amp; Rejeitar"]
    MLF["Aprovado → Registrar<br/>LoggedModel + @mlflow.trace"] --> ALIAS["Promover Alias<br/>@challenger → @champion"]
  end

  LGBM --> G1
  LGBM --> G2
  LGBM --> G3
  G1 --> MLF
  G2 --> MLF
  G3 --> MLF
  G1 -.->|"falha"| REJECT
  G2 -.->|"falha"| REJECT
  G3 -.->|"falha"| REJECT
```

### Principais Decisões de Engenharia (`ADR-001`)

- **Pacote Compartilhado Sem Duplicação:** Depende diretamente de `financial-feature-store` (`../ml-system-feature-pipeline`) via `uv.sources` e `additional_contexts: feature_store` no Docker Compose, garantindo contrato único entre F e T.
- **Eliminação de Training-Serving Skew:** O `TabularPreprocessor` é ajustado estritamente no split temporal de treino e persistido junto ao artefato **ONNX** para que a inferência aplique exatamente as mesmas transformações.
- **Gates Automatizados de Validação e Equidade (`configs/credit_risk.yaml`):**
  - **Qualidade Preditiva:** `min_roc_auc: 0.75`, `min_default_recall: 0.65`, `max_brier_score: 0.25`.
  - **Paridade de Runtime:** `max_onnx_diff: 1.0e-5` entre LightGBM nativo e `onnxruntime`.
  - **Equidade (*Cohort Fairness*):** Avalia fatias de `income_tier` e `home_ownership` (`min_slice_samples: 5`, `min_cohort_recall: 0.50`, `max_cohort_recall_gap: 0.25`).
- **Observabilidade MLflow 3 & JupyterLab:** Cada execução registra parâmetros, métricas, flags booleanas de gates, `validation_report.json`, `LoggedModel`s nativos e spans `@mlflow.trace`. Um serviço dedicado **JupyterLab** (`make notebook`) fornece notebooks de validação por domínio (`01`–`04`).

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

## 5. Próximo Repositório 3: `ml-system-inference-pipeline` (Próxima Fase)

Para completar a tríade FTI e atingir o **Google Cloud MLOps Nível 2** (entrega contínua e monitoramento), o próximo repositório `ml-system-inference-pipeline` irá:

1. **Consumir Artefatos ONNX `@champion`** diretamente do MLflow Model Registry sem acoplamento ao código de treinamento.
2. **Consultar Features de Baixa Latência** na Online Store do Feast (SQLite/Redis) para scoring de fraude em tempo real, além de snapshots batch para crédito e churn.
3. **Fechar o Loop de Feedback** registrando distribuições de predições e disparando gatilhos automáticos de retreino no Airflow/DVC quando o drift ultrapassar os limiares configurados.

---

## 6. Padrões de Engenharia, Trade-offs & Evolução para Produção

Ambos os repositórios aplicam padrões rigorosos de engenharia:

- **Empacotamento e Runtime:** Python 3.12+, `uv`, `hatchling`, `Makefile` e `Docker Compose`.
- **Análise Estática e Testes em Camadas:** `ruff`, `mypy --strict`, `pre-commit` e `pytest` dividido em `tier1_features`, `tier3_ml_apps` e `governance`.
- **Reprodutibilidade e Governança:** `DVC` (`dvc.yaml`, `params.yaml`), Architecture Decision Records (`docs/adr/ADR-001-*.md`) e validação automatizada de **GitFlow** (`main`, `develop`, `feature/*`).

### Trade-offs Explícitos (`ADR-001`)

- **Latência de Features vs. Complexidade Operacional:** `real_time/fraud` executa em micro-lotes de 5 minutos no Airflow (`*/5 * * * *`) em vez de um daemon contínuo. Caso o domínio exija atualização sub-segundo em produção, apenas a ingestão `real_time` migra para Kafka + Flink/Spark Streaming gravando direto na online store do Feast, mantendo as DAGs `batch` no Airflow.
- **Adaptadores de Armazenamento Intercambiáveis:** A PoC local usa Parquet (offline) e SQLite (online). Como a regra de domínio depende apenas da porta `FeatureStore`, evoluir para BigQuery/Snowflake/Delta + Redis altera exclusivamente a camada de adaptador.

## Repositórios

- **Feature Pipeline:** [ml-system-feature-pipeline](https://github.com/lis-r-barreto/ml-system-feature-pipeline)
- **Training Pipeline:** [ml-system-training-pipeline](https://github.com/lis-r-barreto/ml-system-training-pipeline)
- **Inference Pipeline (Em Breve):** [ml-system-inference-pipeline](https://github.com/lis-r-barreto/ml-system-inference-pipeline)
