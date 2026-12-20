---
title: "Plataforma de Sistemas de ML Financeiro (Monólito Modular FTI & MLOps)"
description: "Monólito modular com runtimes FTI (Feature, Training, Inference) desacoplados para risco de crédito, fraude e churn — construído com Feast, Apache Airflow, LightGBM/ONNX, MLflow 3, FastAPI, Prometheus, Grafana e CI/CD com segurança de supply-chain."
date: 2026-12-20
tags: ["MLOps", "FTI Pipelines", "Monólito Modular", "Feast", "Apache Airflow", "MLflow", "LightGBM", "ONNX", "FastAPI", "Prometheus", "Grafana", "DVC", "Docker", "Arquitetura Hexagonal", "DevSecOps"]
---

Uma **Plataforma de Sistemas de ML Financeiro** orientada a produção, construída como um **Monólito Modular com runtimes FTI desacoplados** para evitar **training–serving skew**, **vazamento temporal (*data leakage*)**, **promoção não verificada de modelos** e **fricção de monólito distribuído**. O projeto sintetiza **[Hopsworks FTI Pipelines](https://www.hopsworks.ai/post/mlops-to-ml-systems-with-fti-pipelines)** e **[Google Cloud MLOps Nível 1 e 2](https://docs.cloud.google.com/architecture/mlops-continuous-delivery-and-automation-pipelines-in-machine-learning)**.

**Repositório:** [ml-system-fti-pipelines](https://github.com/lis-r-barreto/ml-system-fti-pipelines)

**Destaques Arquiteturais:**
- **Monólito Modular + Runtimes FTI Desacoplados:** As três pipelines vivem em um único pacote Python (`src/fti_pipelines/{shared,feature,training,inference}`) com fronteiras garantidas automaticamente via `import-linter` (`feature`, `training` e `inference` importam apenas de `shared`, nunca entre si), mas executam em imagens Docker enxutas e isoladas via extras disjuntos do `uv` (`[feature]`, `[train]`, `[serve]`).
- **Feast Feature Store Dual-Path:** Offline Parquet para domínios batch e Online Store SQLite para `fraud_online`, servindo inferência ao vivo em FastAPI + ONNX Runtime em **~10 ms** localmente.
- **Gates Governados no MLflow 3:** Value-skew, qualidade (`ROC-AUC`, `Recall`, `Brier`), convergência, paridade ONNX (`< 1e-5`), fairness por coorte, segurança de artefatos (`ModelScan` + `Fickling`) e não-regressão frente ao Champion controlam a promoção a `@champion`.
- **CI/CD com Segurança de Supply-Chain & ML:** GitHub Actions com filtro por caminho (`dorny/paths-filter`) executando `ruff` (incl. `S`), `mypy --strict`, `import-linter`, `pytest`, OSV-Scanner, Opengrep SAST, Gitleaks, drift gate com Evidently AI, Trivy/Syft/Grype SBOM + assinatura Cosign + proveniência SLSA, OWASP ZAP DAST, CodeQL e OpenSSF Scorecard.

> **Escopo:** Implementação de referência local em Docker Compose orquestrada por perfis (`feature`, `training`, `inference`, `monitoring`, `jupyter`). A Seção 4 audita o que está coberto, parcial ou fora do escopo local frente às referências.

---

## Demonstração End-to-End

{{< video
  src="/portfolio/img/ml-systems/demo.mp4"
  poster="/portfolio/img/ml-systems/fastapi-predict-online.png"
  aria="Vídeo de demonstração ponta a ponta da Plataforma de Sistemas de ML Financeiro mostrando execuções de DAGs no Apache Airflow, interface do Feast Feature Store, runs de treino, Model Registry e traces no MLflow 3, chamada ao vivo de detecção de fraude na API FastAPI em localhost com ONNX Runtime, targets do Prometheus e dashboards do Grafana"
  caption="Walkthrough completo de 69 segundos pela stack unificada FTI: DAGs do Airflow → Feast Feature Store UI (5 Feature Views, 30 Features, tags SHA-256 `schema_hash`) → MLflow 3 Runs, Registry (`@champion` / `@challenger`) e spans `@mlflow.trace` → `POST http://localhost:8000/predict/fraud_online` ao vivo (~10 ms via Feast Online + ONNX Runtime) → Prometheus e Grafana."
>}}

---

## 1. Arquitetura & Matriz de Domínios

Por que um **Monólito Modular** em vez de três repositórios separados? Dividir F, T e I em repositórios distintos enquanto eles compartilham contratos de features, esquemas de validação e pré-processamento gera um *monólito distribuído* (dependências por caminho relativo, código duplicado e contextos Docker frágeis). Consolidar o código sob contratos estritos de `import-linter` garante PRs atômicos e zero *training–serving skew*, mantendo **isolamento total em tempo de execução** — Feature, Training e Inference se comunicam exclusivamente por dois contratos com estado: **Feast** e **MLflow 3**.

```mermaid
flowchart TB
  subgraph SHARED["Núcleo Compartilhado — fti_pipelines.shared (Portas Hexagonais, Pandera, TabularPreprocessor, Governança)"]
    direction LR
    PORTS["Portas FeatureStore &amp; ModelRegistry<br/>Contratos + SHA-256 + AISystemClass"]
  end

  subgraph F["1. Runtime Feature — fti_pipelines.feature (--extra feature)"]
    direction LR
    SIM["Fontes de Dados<br/>(Simulador &amp; CSV)"] --> AF["Airflow DAG Factory (:8080)<br/>(Batch &amp; Micro-Batch 5m)"] --> VAL["Agreg. Causais (t - 1)<br/>Pandera + SHA-256 + Drift"]
  end

  subgraph FS["Contrato com Estado 1 — Feast Feature Store (UI :8889)"]
    direction LR
    OFF[("Offline Store<br/>Parquet")]
    ON[("Online Store<br/>SQLite Baixa Latência")]
  end

  subgraph T["2. Runtime Training — fti_pipelines.training (--extra train)"]
    direction LR
    READ["Feast Read-Only<br/>Snapshot Point-in-Time"] --> TRAIN["TabularPreprocessor<br/>+ LightGBM / ONNX"] --> GATES["Gates Automatizados<br/>Qualidade, Paridade, Fairness, Segurança"]
  end

  subgraph MR["Contrato com Estado 2 — MLflow 3 Model Registry (v3.18.2, :5000)"]
    REG[("LoggedModels, @mlflow.trace &amp; Aliases<br/>@challenger → @champion / @previous<br/>model.onnx + plain-dict preprocessor.joblib")]
  end

  subgraph I["3. Runtime Inference — fti_pipelines.inference (--extra serve)"]
    direction LR
    API["FastAPI + ONNX Runtime (:8000)<br/>&amp; Batch Scorer CLI"] --> SINK["Sink JSONL Online &amp;<br/>Batch Parquet / JSON / HTML"]
    API --> OBS["Prometheus (:9090) →<br/>Grafana (:3000) Golden Signals + ML"]
  end

  SHARED -. "garantido por import-linter" .-> F
  SHARED -. "garantido por import-linter" .-> T
  SHARED -. "garantido por import-linter" .-> I
  VAL --> OFF
  VAL -->|"real_time"| ON
  OFF -->|"feast-data (:ro)"| READ
  GATES -->|"registrar &amp; promover"| REG
  REG -->|"champion_or_latest ONNX"| API
  OFF -->|"feast-data (:ro) batch"| API
  ON -->|"feast-data (:ro) online"| API
```

Todos os quatro pares `(store_type, domain)` são registrados centralmente em `fti_pipelines.shared.domains.registry` e espelhados nas DAGs do Airflow, configs de treino (`configs/*.yaml`), notebooks JupyterLab (`01`–`04`), estágios DVC (`dvc.yaml`) e endpoints de inferência:

| Store / Domínio | Agendamento & Feast | Modelo (*Target*) | Caminho de Serving | Chaves de Entidade |
| :--- | :--- | :--- | :--- | :--- |
| `batch / credit` | `@daily` · Offline Parquet | `credit_risk_batch` (`default_label`) | Batch + API (`feast_offline`) | `application_id`, `customer_id` |
| `batch / fraud` | `@daily` · Offline Parquet | `fraud_batch` (`fraud_label`) | Batch + API (`feast_offline`) | `cc_num`, `customer_id` |
| `batch / churn` | `@daily` · Offline Parquet | `churn_batch` (`churn_label`) | Batch + API (`feast_offline`) | `customer_id` |
| `real_time / fraud` | `*/5 * * * *` · Parquet + SQLite Online | `fraud_online` (`fraud_label`) | API Online (`feast_online`) | `cc_num`, `customer_id` |

---

## 2. Por Dentro da Plataforma Unificada FTI

### Feature Pipeline (`fti_pipelines.feature` · Airflow + Feast)

- **Porta Hexagonal `FeatureStore`:** Desacopla a lógica de negócio do armazenamento (`FeastFeatureStore` em Parquet/SQLite; `InMemoryFeatureStore` para testes unitários determinísticos).
- **Ingestão Estritamente Causal e Validada:** Calcula janelas móveis `t - 1` (`1d`, `7d`, `30d`), aplicando contratos **Pandera**, digests **SHA-256 `schema_hash`** e gates de drift com **Evidently AI** antes de gravar features sem encoding.
- **Airflow DAG Factory:** `dags/feature_ingest.py` gera dinamicamente uma DAG ativa por par `(store_type, domain)` usando `ExternalPythonOperator` contra o `.venv` isolado, gravando no volume compartilhado `feast-data` (`uid=50000`).

![Interface do Apache Airflow exibindo quatro DAGs ativas de ingestão de features FTI para batch churn, batch credit, batch fraud e real-time fraud com zero falhas e agendamentos diário ou a cada 5 minutos](/portfolio/img/ml-systems/airflow-dags.png)
*Airflow UI (`:8080`) exibindo as quatro DAGs geradas dinamicamente (`@daily` em batch e `*/5 * * * *` em micro-lotes para `real_time/fraud`) com zero falhas.*

![Visão Grid do Apache Airflow para a DAG real_time_fraud_feature_pipeline mostrando seis execuções consecutivas bem-sucedidas em verde via ExternalPythonOperator](/portfolio/img/ml-systems/airflow-dag-run.png)
*Visão Grid de `real_time_fraud_feature_pipeline` confirmando execuções verdes consecutivas materializando features causais no Feast Offline Parquet e Online SQLite.*

![Interface do Feast Feature Store exibindo cinco Feature Views registradas incluindo customer_profiles, card_window_aggs e credit_applications distribuídas em 30 features, 4 entidades e 3 fontes de dados](/portfolio/img/ml-systems/feast-ui.png)
*Feast Feature Store UI (`localhost:8889`) exibindo as 5 Feature Views registradas, 30 features sem encoding, 4 entidades e 3 fontes de dados que alimentam joins point-in-time offline e consultas online de baixa latência.*

---

### Training Pipeline (`fti_pipelines.training` · LightGBM → ONNX + MLflow 3)

- **Zero Training–Serving Skew:** Usa o `fti_pipelines.shared.core.preprocessor.TabularPreprocessor` unificado, ajustado apenas no split temporal de treino e serializado como dicionário puro (`joblib`) junto com `model.onnx`.
- **Gates Automatizados & Segurança de Artefatos:** Executa `check_value_skew`, treina `LGBMClassifier` → ONNX, escaneia artefatos com `ModelScan` + `Fickling` e valida qualidade (`ROC-AUC ≥ 0.75`, `Recall ≥ 0.65`, `Brier < 0.25`), convergência, `NaN/Inf`, paridade ONNX (`< 1e-5`), smoke test, fairness por coorte (`income_tier`, `home_ownership`) e não-regressão frente ao Champion (`tie_tolerance: 0.005`).
- **Observabilidade no MLflow 3:** Registra `LoggedModel`s, spans `@mlflow.trace` e tags de linhagem (`GIT_SHA`, `DVC_LOCK_HASH`, `dataset_sha256`, `feature_schema_hash`) servidos via HTTP (`--serve-artifacts`, `localhost:5000`).

![Tabela de Training Runs do MLflow 3 para o experimento fti_pipelines mostrando quatro execuções concluídas para fraud_online, churn_batch, fraud_batch e credit_risk_batch com LoggedModels registrados](/portfolio/img/ml-systems/mlflow-runs.png)
*Experimento `fti_pipelines` no MLflow 3 (`v3.18.2`) rastreando os quatro treinos de domínio (`credit_risk_batch`, `fraud_batch`, `churn_batch`, `fraud_online`) e seus `LoggedModel`s.*

![Tabela de Registered Models no MLflow 3 mostrando churn_batch, credit_risk_batch, fraud_batch e fraud_online na Versão 1 com alias @champion em credit_risk_batch e @challenger nos demais modelos](/portfolio/img/ml-systems/mlflow-registry.png)
*Promoção governada na prática: `credit_risk_batch` passou em todos os gates de qualidade, paridade (`8.27e-8`), skew, segurança e fairness (ROC-AUC `0.896`, Recall `0.834`, Brier `0.127`) e recebeu `@champion`; modelos que não passaram em algum gate ficam retidos com segurança como `@challenger`.*

![Inspetor de Traces do MLflow 3 exibindo quatro spans de execução para feast_point_in_time_join, value_skew_check, lightgbm_train_and_onnx_export e validation_gate com saída de 6534 linhas e 15 colunas](/portfolio/img/ml-systems/mlflow-traces.png)
*Árvore de spans `@mlflow.trace` auditando cada etapa do treino (`feast_point_in_time_join` → `value_skew_check` → `lightgbm_train_and_onnx_export` → `validation_gate`) com entradas e saídas estruturadas.*

![Ambiente JupyterLab aberto no notebook 01_batch_credit_training.ipynb importando FeastFeatureStore, MlflowModelRegistry, TabularPreprocessor e onnxruntime de fti_pipelines.shared](/portfolio/img/ml-systems/jupyter-notebook.png)
*Notebook de validação no JupyterLab (`:8888`, `01_batch_credit_training.ipynb`) consumindo os adaptadores hexagonais compartilhados (`FeastFeatureStore`, `MlflowModelRegistry`, `TabularPreprocessor`) em modo somente leitura.*

---

### Inference Pipeline & Observabilidade (`fti_pipelines.inference` · FastAPI + ONNX + Prometheus/Grafana)

- **Runtime Enxuto Somente ONNX:** `Dockerfile.api` instala apenas `--extra serve` (zero dependências de LightGBM ou treino), baixa `model.onnx` e `preprocessor.joblib` via `MlflowModelRegistry` e infere exclusivamente com `onnxruntime` (`CPUExecutionProvider`).
- **Serving Dual-Path & Contratos de Predição:** Roteia `real_time` (`fraud_online`) para o Feast SQLite (`feast_online`, ~10 ms) e domínios `batch` para `feast_offline`, classificando cada resposta com `AISystemClass` (`real-time`, `batch`, `stream`, `agentic`) e persistindo registros estruturados `PredictionLog` em JSONL / Parquet / JSON / HTML.
- **Hot-Reload & Hardening:** Suporta `MODEL_RESOLUTION_MODE` (`champion_or_latest`, `champion`, `latest`), recarga sem indisponibilidade em `POST /models/reload`, usuário não-root `appuser` (`UID/GID 50000`), bind restrito à interface local (`localhost`), allowlist em nomes de modelo e headers de segurança (`nosniff`, `DENY`, `same-origin`).
- **Observabilidade:** Prometheus (`v3.2.1`, scrape a cada 5s) e Grafana (`11.5.2`) auto-provisionado monitoram os **Four Golden Signals** (Latência `p50`/`p95`/`p99`, Tráfego, Erros `4xx`/`5xx`, Saturação de CPU/RSS/FDs/in-flight) e painéis de **Ciclo de Vida ML** (latência `feature_fetch` vs. `onnx_inference`, volume por faixa de risco, quantis de score e versões carregadas).

![Documentação Swagger OpenAPI 3.1 da Financial ML Inference API no FastAPI listando endpoints de saúde, métricas Prometheus, recarga de modelos e inferência batch e online](/portfolio/img/ml-systems/fastapi-swagger.png)
*FastAPI Swagger UI (`:8000/docs`, OAS 3.1) expondo `/health`, `/ready`, `/metrics`, `/models`, `/models/reload`, `/predict/{model_name}` e `/predict/batch/credit-risk`.*

![Execução ao vivo no Swagger UI de POST /predict/fraud_online em localhost retornando HTTP 200 com feature_source feast_online, ai_system_class real-time, probability 0.3205, risk_band medium e headers de segurança](/portfolio/img/ml-systems/fastapi-predict-online.png)
*Chamada ao vivo `POST http://localhost:8000/predict/fraud_online` consultando features online no Feast SQLite (`feast_online`) e inferindo via ONNX Runtime em ~10–18 ms, com headers HTTP endurecidos.*

![Página Target health do Prometheus exibindo financial-inference-api em http://api:8000/metrics e prometheus ambos no estado verde UP](/portfolio/img/ml-systems/prometheus-targets.png)
*Prometheus (`:9090/targets`) confirmando coleta saudável a cada 5 segundos do alvo `financial-inference-api` (`http://api:8000/metrics`).*

![Dashboard Grafana Four Golden Signals exibindo latência HTTP p95 de 11.1 ms, taxa de requisições, 0 por cento de erro HTTP, 0.418 por cento de saturação de CPU e percentis de latência ao longo do tempo](/portfolio/img/ml-systems/grafana-golden-signals.png)
*Dashboard **Four Golden Signals** no Grafana (`:3000`) acompanhando Latência HTTP (`p95 11.1 ms`), Tráfego por endpoint, Erros (`0%`) e Saturação de CPU/Memória/FDs.*

![Dashboard Grafana ML Inference and Model Lifecycle mostrando latência p95 de feature_fetch versus onnx_inference, taxa de predição por modelo e faixa de risco, distribuição p50 e p95 de probabilidades e quatro versões de modelos MLflow carregadas](/portfolio/img/ml-systems/grafana-ml-lifecycle.png)
*Painéis **ML Inference & Model Lifecycle** no Grafana comparando latência de `feature_fetch` vs. `onnx_inference`, taxa de predições por faixa de risco (`low`/`medium`/`high`), quantis de probabilidade (`p50`/`p95`) e versões ativas no MLflow.*

---

## 3. Segurança & CI/CD de Supply-Chain

Além dos testes unitários e E2E, `.github/workflows/ci.yml` implementa uma esteira DevSecOps multicamadas pensada para sistemas de ML:

- **Execução Seletiva por Módulo:** `dorny/paths-filter` aciona workflows reutilizáveis (`workflow_call`) para `feature`, `training`, `inference`, `ml-security`, `containers` e `api-dast` apenas quando o módulo correspondente muda (ou todos quando `shared` é alterado).
- **Qualidade de Código e Arquitetura:** `ruff` (incluindo regras de segurança Bandit `S`), `mypy --strict`, contratos de fronteira `import-linter`, `pytest` (unitário + stack operacional + E2E real com Feast/MLflow) e governança GitFlow via `fti-gitflow`.
- **Gates de ML e Supply-Chain:** `ModelScan` + `Fickling` (detecção de artefatos/pickles maliciosos), gates de drift com `Pandera` + `Evidently AI`, `OSV-Scanner` (`uv.lock`), `Opengrep` SAST, `Gitleaks`, `Trivy` (IaC e containers), `Syft`/`Grype` SBOM + assinatura `Cosign` + proveniência SLSA Nível 3, `OWASP ZAP` DAST efêmero, `CodeQL` e `OpenSSF Scorecard`.

---

## 4. Auditoria Honesta Frente às Referências

| Capacidade | Status | Implementação Concreta |
| :--- | :--- | :--- |
| **Pipelines FTI modulares containerizados (N1)** | **Coberto** | Monólito modular com contratos `import-linter` e imagens Docker enxutas por runtime (`--extra feature`, `train`, `serve`). |
| **Feature Store (N1)** | **Coberto** | Feast Offline (Parquet) e Online (SQLite) montados `:ro` por Training e Inference. |
| **Validação automatizada de dados e drift (N1)** | **Coberto** | Pandera + SHA-256 + gates Evidently AI em `shared`/`feature`; `check_value_skew()` no Training; Pandera no batch scorer. |
| **Validação automatizada de modelos e artefatos (N1)** | **Coberto** | Qualidade, convergência, `NaN/Inf`, paridade ONNX, smoke test, fairness por coorte, gate Champion e scans `ModelScan`/`Fickling`. |
| **Metadados de ML & Registry (N1)** | **Coberto** | MLflow 3 com params, métricas, flags de gates, `LoggedModel`s, `@mlflow.trace`, linhagem e aliases `@challenger`/`@champion`/`@previous`. |
| **Orquestração de pipelines (N1)** | **Parcial** | Ingestão agendada no Airflow; Training e Batch Inference rodam via `DVC` + perfis Compose (ainda sem DAG única encadeando F → T → I). |
| **Serving & monitoramento (N1/N2)** | **Parcial** | FastAPI ONNX + hot-reload, Prometheus/Grafana (Golden Signals + ML) e sink JSONL existem; alertas automatizados e **CT** por drift ainda não estão conectados localmente. |
| **CI & Segurança de Supply-Chain (N2)** | **Coberto** | GitHub Actions com `paths-filter`, SAST, DAST, SBOM, Cosign, scan de artefatos ML, CodeQL e OpenSSF Scorecard. |
| **CD de pipelines & modelos (N2)** | **Não Coberto (PoC Local)** | `pr-promotion.yml` é *non-deploying*; execução local via Compose e recarga de modelos via `/models/reload`. |

## Repositório

- **Monorepo (Monólito Modular FTI):** [ml-system-fti-pipelines](https://github.com/lis-r-barreto/ml-system-fti-pipelines)
