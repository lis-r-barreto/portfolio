---
title: "Plataforma de Sistemas de ML Financeiro: de Pipelines Acoplados ao FTI"
description: "Estudo de caso sobre como eliminar três falhas clássicas de sistemas de ML financeiro (acoplamento entre features e treino, tabelas de features duplicadas e lacunas de monitoramento) com um monólito modular e pipelines de Feature, Training e Inference desacoplados."
date: 2026-12-20
tags: ["MLOps", "FTI Pipelines", "Monólito Modular", "Feast", "Apache Airflow", "MLflow", "LightGBM", "ONNX", "FastAPI", "Prometheus", "Grafana", "Arquitetura Hexagonal"]
---

A maioria dos incidentes de ML em produção no setor financeiro não começa com um modelo ruim. Começa antes, e de forma silenciosa: uma feature calculada de um jeito no notebook de treino e de outro na API de serving, uma tabela de fraude copiada pela terceira vez porque ninguém confiava nas duas anteriores, ou um modelo promovido com base em uma única métrica, sem nada observando o que acontece depois.

Este projeto é uma implementação de referência de uma plataforma desenhada para tornar essas falhas estruturalmente difíceis de se repetir. Ela cobre risco de crédito, detecção de fraude em batch e em tempo real e churn de clientes, e segue a arquitetura **FTI (Feature, Training, Inference)** proposta pela [Hopsworks](https://www.hopsworks.ai/post/mlops-to-ml-systems-with-fti-pipelines), junto com os níveis de automação do [guia de MLOps do Google Cloud](https://docs.cloud.google.com/architecture/mlops-continuous-delivery-and-automation-pipelines-in-machine-learning).

**Repositório:** [ml-system-fti-pipelines](https://github.com/lis-r-barreto/ml-system-fti-pipelines)

---

## O Problema: Três Modos de Falha

A plataforma nasceu de três problemas recorrentes em times de ML que operam sem fronteiras claras entre pipelines:

1. **Engenharia de features presa ao treino.** Quando a lógica de features mora dentro do código de treino, qualquer mudança no modelo pode alterar suas entradas, e o caminho de serving precisa reimplementar as mesmas transformações à mão. É a origem mais comum do *training–serving skew*.
2. **Os mesmos dados em várias tabelas.** Sem feature store, cada time materializa sua própria versão de "perfil do cliente" ou "movimentação do cartão nos últimos 7 dias". As tabelas divergem, ninguém sabe qual é a oficial, e o custo de armazenamento cresce a cada cópia.
3. **Monitoramento com lacunas em todos os níveis.** A qualidade dos dados é verificada uma vez, quando é. Modelos são promovidos sem gates automatizados. Os serviços expõem disponibilidade, mas não latência por etapa, distribuição de scores ou qual versão de modelo está de fato atendendo o tráfego.

O objetivo do desenho não era adicionar mais ferramentas. Era tornar cada uma dessas falhas visível, testável e bloqueada por padrão.

---

## Primeira Versão: Três Repositórios

A primeira versão separou Feature, Training e Inference em três repositórios Git independentes. No papel, isso batia com o modelo FTI: três pipelines, três ciclos de vida.

Na prática, o resultado foi um *monólito distribuído*. Training e Inference dependiam do pacote de features por caminhos relativos (`../ml-system-feature-pipeline`), os builds Docker precisavam de `additional_contexts` apontando para pastas vizinhas, e lógica compartilhada, como o pré-processador tabular, acabou duplicada. Uma única mudança de schema exigia três pull requests coordenados. Os repositórios eram separados, mas o código não era independente.

## A Decisão: Um Código, Três Runtimes

A segunda versão separa duas coisas que a primeira tinha misturado: **como o código é organizado** e **como ele é executado**.

- **Um único código modular.** Todos os pipelines vivem em um só pacote Python (`fti_pipelines`), com quatro módulos: `shared`, `feature`, `training` e `inference`. Contratos automáticos de `import-linter` garantem que os três pipelines só importem de `shared`, nunca uns dos outros. Uma violação de fronteira quebra o CI.
- **Três runtimes isolados.** Cada pipeline gera seu próprio container enxuto e sem root, a partir de grupos de dependências disjuntos. A imagem de inferência não carrega LightGBM nem nenhuma biblioteca de treino.
- **Dois contratos entre eles.** Os pipelines nunca se chamam diretamente. Eles se comunicam apenas pelo feature store **Feast** e pelo model registry do **MLflow 3**.

![Diagrama em estilo Excalidraw da arquitetura FTI mostrando três pipelines independentes — Feature Pipeline com Airflow, Training Pipeline com LightGBM para ONNX e gates de promoção, e Inference Pipeline com API em tempo real FastAPI e scorer batch — comunicando-se exclusivamente pelo Feast Feature Store e pelo MLflow 3 Model Registry, sobre uma camada transversal de observabilidade e governança](/portfolio/img/ml-systems/fti-architecture-pt-br.png)
*Arquitetura FTI em alto nível: três pipelines independentes que se comunicam apenas pelo Feast (Feature Store) e pelo MLflow 3 (Model Registry), com observabilidade e governança em todo o ciclo.*

O trade-off é explícito: um monólito modular depende de fronteiras garantidas por automação, e não de paredes entre repositórios. Esse custo é pago uma vez, no CI, e não a cada mudança.

---

## Demonstração Ponta a Ponta

{{< video
  src="/portfolio/img/ml-systems/demo.mp4"
  poster="/portfolio/img/ml-systems/fastapi-predict-online.png"
  aria="Vídeo de demonstração ponta a ponta mostrando execuções de DAGs no Apache Airflow, a interface do Feast Feature Store, runs de treino, aliases e traces no MLflow 3, uma predição de fraude ao vivo na API FastAPI, targets do Prometheus e dashboards do Grafana"
  caption="69 segundos percorrendo o ciclo completo: ingestão de features no Airflow, o registro do Feast, runs de treino e decisões de promoção no MLflow 3, uma predição de fraude em tempo real e os dashboards de monitoramento."
>}}

---

## Como Cada Falha é Tratada

### 1. Desacoplar features do treino

A engenharia de features roda como um pipeline próprio, agendado por uma fábrica de DAGs no Airflow que gera uma DAG por domínio de negócio: jobs diários para crédito, fraude e churn, e um micro-batch *near real-time* a cada 5 minutos que materializa as features de fraude na online store. As agregações móveis são estritamente causais (`t - 1`), então nenhuma feature enxerga informação do futuro. Cada lote é validado com Pandera e recebe uma impressão digital SHA-256 do schema antes de chegar ao store.

O treino nunca calcula features. Ele lê um snapshot *point-in-time* do Feast em modo somente leitura. A única transformação compartilhada pelos dois lados, o pré-processador tabular, existe em um único módulo, é ajustada apenas no split de treino e é empacotada junto com o modelo ONNX, para que a inferência aplique exatamente as mesmas operações.

![Interface do Apache Airflow exibindo quatro DAGs ativas de ingestão de features para batch churn, batch credit, batch fraud e real-time fraud, sem falhas](/portfolio/img/ml-systems/airflow-dags.png)
*Uma DAG por domínio, geradas a partir de um registro central. Adicionar um domínio é uma entrada no registro, não um pipeline novo.*

### 2. Uma definição por feature

O feature store substitui o padrão de cópias por time. Cinco Feature Views e 30 features são definidas uma única vez e reutilizadas pelos quatro modelos. Os modelos batch leem do store offline, enquanto o modelo de fraude em tempo real lê as mesmas definições do store online, com cerca de 10 ms de latência local.

![Interface do Feast Feature Store listando cinco Feature Views registradas, incluindo customer_profiles, card_window_aggs e credit_applications, com 30 features e 4 entidades](/portfolio/img/ml-systems/feast-ui.png)
*O registro do Feast: uma definição oficial para cada feature, compartilhada pelo treino e pelos dois caminhos de serving.*

### 3. Promoção decidida por gates, não por julgamento

Todo modelo treinado é registrado como `@challenger`. A promoção a `@champion` exige passar por gates automatizados: limites mínimos de qualidade (ROC-AUC ≥ 0,75, recall ≥ 0,65, Brier score < 0,25), paridade numérica entre o modelo original e sua exportação ONNX, checagem de *value skew* entre dados de treino e de referência, paridade de recall entre coortes de clientes, varredura de artefatos contra serialização insegura e não regressão frente ao champion atual.

Na execução registrada aqui, os gates fizeram seu trabalho. Dos quatro modelos, apenas `credit_risk_batch` foi promovido (ROC-AUC 0,896, recall 0,834). Os dois modelos de fraude ficaram retidos porque a diferença de recall entre faixas de renda foi de 0,34, acima do limite de 0,25. O modelo de churn falhou na checagem de *value skew*. Nenhuma dessas decisões dependeu de alguém perceber o problema.

![MLflow 3 Registered Models mostrando credit_risk_batch com o alias @champion e churn_batch, fraud_batch e fraud_online com o alias @challenger](/portfolio/img/ml-systems/mlflow-registry.png)
*Um champion e três challengers. O registry reflete o que os gates decidiram, incluindo os modelos que foram barrados.*

### 4. Monitoramento em todos os níveis

O monitoramento é construído em camadas, e não acrescentado no fim:

- **Dados:** validação de schema, hashes de schema e checagens de drift na ingestão.
- **Treino:** cada execução é rastreada no MLflow 3 etapa por etapa, do join de features ao gate de validação, com tags de linhagem que ligam o modelo ao hash do dataset e à versão do código.
- **Serviço:** a API de inferência exporta os Four Golden Signals (latência, tráfego, erros e saturação) para o Prometheus.
- **Comportamento do modelo:** o Grafana separa a latência de busca de features da latência do modelo e acompanha a distribuição de scores, o volume por faixa de risco e a versão de modelo que atende cada endpoint.

![Dashboard Four Golden Signals no Grafana mostrando latência HTTP p95 de 11,1 ms, taxa de requisições, 0 por cento de erros e saturação de CPU](/portfolio/img/ml-systems/grafana-golden-signals.png)
*Saúde do serviço: latência p95 de 11,1 ms e nenhum erro durante a execução registrada.*

![Dashboard ML Inference and Model Lifecycle no Grafana mostrando latência de busca de features versus inferência ONNX, taxa de predições por faixa de risco, distribuição de scores e quatro versões de modelo carregadas](/portfolio/img/ml-systems/grafana-ml-lifecycle.png)
*Comportamento do modelo: de onde vem a latência, como os scores se distribuem e quais versões estão no ar.*

---

## O Que Quebrou na Execução Completa

As suítes de testes unitários e de contrato estavam verdes antes da stack completa ser executada. Mesmo assim, rodar o ciclo inteiro em containers revelou três defeitos que nenhum teste tinha pegado:

- **O MLflow recusava tráfego interno.** O MLflow 3 bloqueia headers `Host` desconhecidos como proteção contra *DNS rebinding*, então os containers que chamavam `mlflow:5000` recebiam HTTP 403. O servidor precisava de uma lista explícita de hosts permitidos.
- **Os artefatos iam para o lugar errado.** O servidor de tracking estava configurado com uma raiz de artefatos local, o que fazia o container de treino tentar gravar em um caminho sem permissão. A troca para armazenamento de artefatos intermediado pelo servidor resolveu.
- **O Airflow não conseguia importar os pipelines.** O arquivo de DAG carregava normalmente nos testes, mas falhava dentro do container do Airflow porque o caminho do pacote não estava no ambiente.

Os três eram problemas de configuração nas fronteiras entre serviços, justamente a camada que testes isolados não exercitam. Todos já estão corrigidos na stack do Compose.

---

## Limitações Conhecidas

- **Ingestão *near real-time* vs. serving em tempo real.** A API de inferência responde em ~10 ms lendo da online store do Feast, mas o *freshness* das features é limitado pelo micro-batch de 5 minutos no Airflow (`*/5 * * * *`), e não por streaming sub-segundo (como Kafka + Flink ou transformações *on-demand*).
- **A orquestração é parcial.** A ingestão de features é agendada no Airflow, mas treino e inferência batch ainda são disparados via DVC e Compose, e não por um único fluxo encadeado.
- **O monitoramento observa, mas não age.** Os dashboards existem, mas alertas automáticos e retreino disparado por drift ainda não estão conectados.
- **O armazenamento é local.** Parquet e SQLite fazem o papel de um data warehouse em nuvem e de um store online de produção. Graças à porta do feature store, substituí-los significa trocar um adaptador, não reescrever pipelines.

---

{{< details summary="Aprofundamento técnico: domínios, segurança de CI/CD e telas adicionais" >}}

### Matriz de domínios

| Store / Domínio | Agendamento & Store | Modelo (Target) | Caminho de Serving | Chaves de Entidade |
| :--- | :--- | :--- | :--- | :--- |
| `batch / credit` | `@daily` · Offline Parquet | `credit_risk_batch` (`default_label`) | Batch + API (`feast_offline`) | `application_id`, `customer_id` |
| `batch / fraud` | `@daily` · Offline Parquet | `fraud_batch` (`fraud_label`) | Batch + API (`feast_offline`) | `cc_num`, `customer_id` |
| `batch / churn` | `@daily` · Offline Parquet | `churn_batch` (`churn_label`) | Batch + API (`feast_offline`) | `customer_id` |
| `real_time / fraud` | `*/5 * * * *` · Parquet + SQLite Online | `fraud_online` (`fraud_label`) | API em tempo real (`feast_online`) | `cc_num`, `customer_id` |

### CI/CD e segurança da cadeia de suprimentos

- **Execução seletiva:** filtros por caminho rodam apenas as suítes dos módulos alterados, ou todas quando `shared` muda.
- **Código e arquitetura:** Ruff (incluindo regras de segurança), Mypy estrito, contratos de fronteira com `import-linter` e testes unitários, de contrato e ponta a ponta com adaptadores reais de Feast e MLflow.
- **Gates específicos de ML:** ModelScan e Fickling contra serialização insegura de modelos, Pandera e Evidently AI para drift de dados.
- **Cadeia de suprimentos:** Gitleaks, OSV-Scanner, SAST com Opengrep, Trivy, geração de SBOM com Syft e Grype, assinatura com Cosign, proveniência SLSA, varredura de API com OWASP ZAP, CodeQL e OpenSSF Scorecard.

### Telas adicionais

![Visão Grid do Apache Airflow para a DAG real_time_fraud_feature_pipeline mostrando execuções consecutivas bem-sucedidas](/portfolio/img/ml-systems/airflow-dag-run.png)
*Execuções consecutivas bem-sucedidas do pipeline de features de fraude em tempo real.*

![Tabela de Training Runs do MLflow 3 para o experimento fti_pipelines mostrando quatro execuções concluídas](/portfolio/img/ml-systems/mlflow-runs.png)
*Quatro execuções de treino, uma por domínio, cada uma ligada ao seu modelo registrado.*

![Inspetor de traces do MLflow 3 mostrando quatro etapas: feast_point_in_time_join, value_skew_check, lightgbm_train_and_onnx_export e validation_gate](/portfolio/img/ml-systems/mlflow-traces.png)
*Uma execução de treino rastreada etapa por etapa, do join point-in-time ao gate de validação.*

![Notebook JupyterLab importando os adaptadores compartilhados FeastFeatureStore, MlflowModelRegistry e TabularPreprocessor](/portfolio/img/ml-systems/jupyter-notebook.png)
*Os notebooks de validação reutilizam os mesmos adaptadores dos pipelines, em modo somente leitura.*

![Documentação Swagger da FastAPI listando endpoints de saúde, métricas, recarga de modelos e inferência](/portfolio/img/ml-systems/fastapi-swagger.png)
*A API de inferência: probes de saúde e prontidão, métricas para o Prometheus, recarga de modelos sem downtime e predição online e batch.*

![Execução no Swagger UI de POST /predict/fraud_online em localhost retornando HTTP 200 com feature_source feast_online, probabilidade 0,32 e faixa de risco medium](/portfolio/img/ml-systems/fastapi-predict-online.png)
*Uma predição de fraude em tempo real servida a partir do store online, com headers HTTP de segurança.*

![Página de saúde de targets do Prometheus mostrando a API de inferência e o próprio Prometheus no estado UP](/portfolio/img/ml-systems/prometheus-targets.png)
*O Prometheus coletando métricas da API de inferência a cada 5 segundos.*

{{< /details >}}

## Repositório

- [ml-system-fti-pipelines](https://github.com/lis-r-barreto/ml-system-fti-pipelines): código-fonte, stack Compose e README técnico completo.
