# ✈️ VoeBem Analytics AI

Projeto de Engenharia de Dados e Inteligência Artificial para análise de dados da aviação brasileira utilizando **Databricks**, **Apache Spark**, **Delta Lake**, **Unity Catalog** e **Databricks Genie Agents**.

O projeto transforma dados públicos da **ANAC (Agência Nacional de Aviação Civil)** em uma arquitetura analítica baseada no padrão **Medallion Architecture — Bronze, Silver e Gold**, culminando em uma camada de KPIs e em um agente de IA capaz de responder perguntas de negócio em linguagem natural.


## English Overview

An aviation analytics project using Brazilian ANAC open data, Databricks, Apache Spark, Delta Lake and Unity Catalog. A Bronze–Silver–Gold medallion pipeline prepares operational KPIs for airlines, routes, airports and monthly trends. Databricks Genie provides a natural-language interface to the analytical tables.


[Business Case Study — English](BUSINESS_CASE.md)

---

## 🎯 Objetivo

Construir um pipeline de dados capaz de transformar dados brutos da aviação brasileira em informações analíticas acessíveis para tomada de decisão.

O projeto permite explorar questões como:

- Quais companhias aéreas possuem maior número de voos?
- Quais são as rotas mais movimentadas?
- Quais aeroportos de origem concentram mais operações?
- Qual o atraso médio de partida por aeroporto?
- Como o número de voos evolui ao longo dos meses?
- Quais padrões operacionais podem ser identificados nos dados?

Além da análise tradicional, o projeto utiliza um **Genie Agent** para permitir consultas aos dados utilizando linguagem natural.

---

## 🏗️ Arquitetura

O projeto utiliza uma arquitetura **Medallion**, dividindo o processamento em três camadas.

```text
ANAC — Dados Abertos
        │
        ▼
┌─────────────────────┐
│       BRONZE        │
│ Ingestão dos dados  │
│ brutos              │
└──────────┬──────────┘
           │
           ▼
┌─────────────────────┐
│       SILVER        │
│ Limpeza             │
│ Padronização        │
│ Transformações      │
└──────────┬──────────┘
           │
           ▼
┌─────────────────────┐
│        GOLD         │
│ KPIs analíticos     │
│ Dados de negócio    │
└──────────┬──────────┘
           │
           ▼
┌─────────────────────┐
│  GENIE AGENT / AI   │
│ Linguagem Natural   │
│         ↓           │
│ Insights de Negócio │
└─────────────────────┘
```

---

## 🥉 Camada Bronze

Responsável pela ingestão e armazenamento inicial dos dados.

Principais características:

- leitura dos arquivos disponibilizados pela ANAC;
- preservação dos dados de origem;
- organização inicial das fontes;
- preparação dos dados para processamento posterior.

Notebooks:

- `01_Bronze_VRA.ipynb`
- `02_Bronze_Referencias.ipynb`

---

## 🥈 Camada Silver

Responsável pela preparação dos dados para análise.

Nesta etapa são realizadas operações de:

- limpeza;
- padronização;
- tratamento de dados;
- transformação;
- preparação das informações operacionais.

Notebook:

- `03_Silver_VRA.ipynb`

---

## 🥇 Camada Gold

Responsável pela criação da camada analítica orientada ao negócio.

Notebook:

- `04_Gold_Analytics.ipynb`

A camada Gold disponibiliza quatro conjuntos principais de indicadores:

| Tabela | Finalidade |
| --- | --- |
| `kpi_companhias` | Indicadores de desempenho e volume de voos por companhia aérea |
| `kpi_rotas` | Indicadores operacionais por rota |
| `kpi_aeroportos_origem` | Indicadores operacionais por aeroporto de origem |
| `kpi_mensal` | Indicadores mensais e análise da evolução temporal dos voos |

**Leitura de `total_voos`:** o indicador conta registros VRA do grupo sem filtro por `situacao_voo`, podendo incluir cancelamentos. Na tabela mensal, entram apenas registros com data de partida prevista válida. O percentual de atrasos usa como denominador os registros com dados de partida suficientes para calcular o atraso.

---

## 🤖 VoeBem Flight Analytics

Como camada de Inteligência Artificial do projeto foi desenvolvido o **VoeBem Flight Analytics**, utilizando **Databricks Genie Agents**.

O agente utiliza as tabelas analíticas da camada Gold como fonte de informação e permite que usuários façam perguntas diretamente em linguagem natural.

Exemplos de perguntas:

> Quais são as companhias aéreas com maior número de voos?

> Quais são as 10 rotas com maior número de voos?

> Quais são os 10 aeroportos de origem com maior número de voos? Mostre também o atraso médio de partida.

> Como evoluiu mensalmente o número total de voos?

O agente interpreta a pergunta, consulta os dados analíticos e apresenta os resultados por meio de tabelas, gráficos e explicações orientadas ao negócio.

---

## 📊 Validação do agente

Durante a validação do projeto, o agente foi testado nos quatro principais domínios analíticos:

- **Companhias aéreas** — ranking por volume de voos;
- **Rotas** — identificação das rotas com maior volume operacional;
- **Aeroportos de origem** — volume de operações e atraso médio de partida;
- **Evolução mensal** — série temporal do número de voos e identificação de máximos e mínimos.

Os testes demonstraram a integração entre **Engenharia de Dados, Analytics e Inteligência Artificial Generativa**.

---

## 📸 Resultados do VoeBem Flight Analytics

A camada de IA foi validada com consultas em linguagem natural sobre os principais indicadores da camada Gold. Abaixo estão alguns exemplos das respostas geradas pelo **VoeBem Flight Analytics** no Databricks.

### ✈️ Companhias aéreas com maior volume de voos

![Ranking de companhias aéreas gerado pelo VoeBem Flight Analytics](images/genie_companhias.png)

O agente consulta os indicadores consolidados por companhia aérea e apresenta o ranking de volume de voos em formato visual, acompanhado de uma interpretação dos resultados.

### 📈 Evolução mensal do número de voos

![Evolução mensal do número de voos gerada pelo VoeBem Flight Analytics](images/genie_evolucao_mensal.png)

A consulta temporal permite acompanhar a evolução mensal das operações e identificar períodos de maior e menor movimentação ao longo da série analisada.

### 🛫 Rotas com maior número de voos

![Ranking das rotas com maior número de voos gerado pelo VoeBem Flight Analytics](images/genie_rotas.png)

O agente também identifica as rotas de maior volume operacional, transformando as tabelas analíticas da camada Gold em respostas acessíveis por meio de linguagem natural.

Esses exemplos demonstram o fluxo completo do projeto: **dados públicos → Engenharia de Dados → arquitetura Medallion → camada Gold → IA Generativa → insight de negócio**.

---

## 📊 Dashboard executivo e governança — 07/12/2026

O dashboard **VoeBem Analytics AI — Aviation Intelligence** foi publicado no Databricks como demonstração exploratória baseada nas tabelas Silver e Gold existentes.

[Dashboard publicado (acesso restrito a usuários autorizados)](https://dbc-58b7bdce-fb62.cloud.databricks.com/dashboardsv3/01f1f2812f841f46b9ce4f51a4d1fbf5/published?o=7474652908054977)

### Resultados observados no workspace

| Indicador | Resultado |
| --- | ---: |
| Registros VRA | 1.014.705 |
| Registros com status REALIZADO | 985.560 |
| Registros com status CANCELADO | 29.145 |
| Taxa de cancelamento | 2,87% |
| Testes de consolidação aprovados | 76 de 76 |
| Cobertura cadastral de origem após enriquecimento exploratório | 99,88% |
| Cobertura cadastral de destino após enriquecimento exploratório | 99,88% |

Os resultados foram observados nas execuções dos notebooks no Databricks. A aprovação dos testes refere-se à reconciliação analítica executada, não a uma certificação integral dos dados.

### Notebooks complementares executados no workspace

| Notebook | Finalidade |
| --- | --- |
| 05_Data_Quality_Profile | Perfil de qualidade |
| 06_Data_Quality_Investigation | Investigação de inconsistências |
| 07_Data_Quality_Rules | Avaliação de regras de qualidade |
| 08_Reference_Data_Enrichment | Enriquecimento exploratório de referências |
| 09_Aviation_Intelligence | Diagnóstico operacional inicial |
| 10_Operational_Performance_KPIs | Indicadores operacionais e reconciliação |
| 11_Analytical_Consolidation | Consolidação e testes analíticos |

Essas etapas foram executadas sem escrita persistente; os sete notebooks complementares estão disponíveis na pasta `notebooks/`. O enriquecimento exploratório não implica alteração das tabelas usadas pelo dashboard.

### Limitações e interpretação

- Fuso horário original e completude temporal ainda não validados.
- A série mensal considera registros com partida prevista válida; agosto de 2026 é parcial e não permite concluir queda de demanda.
- Foram sinalizados timestamps de chegada futuros, que exigem investigação antes de conclusões temporais.
- Cobertura cadastral não comprova validade histórica dos códigos.
- Registros VRA não equivalem necessariamente a voos únicos; ausência de referência não implica registro inválido.
- O dashboard não constitui monitoramento em tempo real nem previsão operacional.

**English summary:** The restricted-access executive dashboard was published on December 7, 2026. Workspace results show 1,014,705 VRA records, 29,145 cancellations and 76/76 analytical reconciliation checks passed. Reference enrichment was exploratory and non-persistent. Time-zone semantics, temporal completeness and future-dated timestamps remain unresolved.

---

## 🛠️ Tecnologias utilizadas

- Databricks
- Apache Spark
- PySpark
- Spark SQL
- Delta Lake
- Unity Catalog
- Databricks SQL
- Databricks Genie Agents
- Python
- SQL
- Git
- GitHub

---

## 📂 Estrutura do repositório

```text
VoeBem-Analytics-AI/
│
├── notebooks/
│   ├── 01_Bronze_VRA.ipynb
│   ├── 02_Bronze_Referencias.ipynb
│   ├── 03_Silver_VRA.ipynb
│   ├── 04_Gold_Analytics.ipynb
│   ├── 05_Data_Quality_Profile.ipynb
│   ├── 06_Data_Quality_Investigation.ipynb
│   ├── 07_Data_Quality_Rules.ipynb
│   ├── 08_Reference_Data_Enrichment.ipynb
│   ├── 09_Aviation_Intelligence.ipynb
│   ├── 10_Operational_Performance_KPIs.ipynb
│   └── 11_Analytical_Consolidation.ipynb
│
└── README.md
```

---

## ▶️ Como executar no Databricks

Use um workspace com Spark, Delta Lake e Unity Catalog. O ambiente precisa oferecer suporte à leitura de volumes, ao metadado de arquivo `_metadata.file_path` e à opção CSV `skipRows`. Importe os quatro notebooks e associe-os a um recurso de computação compatível.

1. Prepare o catálogo `voebem`, o schema `bronze` e os volumes `arquivos` e `referências`. Garanta acesso de leitura aos volumes e permissão para criar os schemas `silver` e `gold` e gravar as tabelas de saída.
2. Baixe os [CSVs mensais do Voo Regular Ativo (VRA)](https://www.anac.gov.br/acesso-a-informacao/dados-abertos/areas-de-atuacao/voos-e-operacoes-aereas/voo-regular-ativo-vra) e coloque-os em `/Volumes/voebem/bronze/arquivos`. O recorte indicado no notebook é agosto de 2025 a julho de 2026. A ingestão lê todos os CSVs do volume, e a célula de inspeção espera `VRA_20258.csv`. Para usar outro recorte, ajuste também o arquivo de inspeção.
3. Coloque os arquivos de referência em `/Volumes/voebem/bronze/referências` com os nomes esperados pelo notebook: `AerodromosPublicos.csv`, `pda_empresas_aereas_nacionais.csv` e `pda_empresas_aereas_estrangeiros.csv`.
4. Execute `01_Bronze_VRA`, `02_Bronze_Referencias`, `03_Silver_VRA` e `04_Gold_Analytics` nessa ordem. As tabelas de saída usam o modo `overwrite`. Execute em um catálogo dedicado ao projeto ou ajuste `CATALOG` e os caminhos dos volumes nos notebooks antes de gravar em outro ambiente.
5. Para reproduzir a demonstração no Genie, configure o agente no workspace e selecione as quatro tabelas Gold listadas acima.

## 🔄 Pipeline

```text
Dados ANAC
   ↓
Ingestão
   ↓
Bronze
   ↓
Limpeza e Transformação
   ↓
Silver
   ↓
Agregações e KPIs
   ↓
Gold
   ↓
VoeBem Flight Analytics
   ↓
Perguntas em Linguagem Natural
   ↓
Insights de Negócio
```

---

## 💡 Competências demonstradas

### Data Engineering

- ingestão de dados;
- processamento distribuído;
- arquitetura Medallion;
- transformação com PySpark;
- organização de dados analíticos.

### Data Analytics

- criação de KPIs;
- análise de companhias aéreas;
- análise de rotas;
- análise de aeroportos;
- análise de séries temporais.

### Artificial Intelligence

- agente analítico baseado em IA;
- consultas em linguagem natural;
- geração assistida de análises;
- transformação de dados em insights de negócio.

---

## 🚀 Possíveis evoluções

Entre as possíveis extensões do projeto estão:

- evolução do dashboard executivo publicado;
- ampliação dos indicadores operacionais;
- análises comparativas de atrasos;
- identificação de padrões sazonais;
- inclusão de novos períodos de dados;
- automação da atualização do pipeline;
- criação de métricas adicionais para aeroportos e companhias;
- evolução da camada de IA para novos casos de uso.

---
## 🙏 Agradecimento

A **Alura**, por mais essa excelente imersão e aos professores **Guilherme Lima**, **Agnes Ruescas**, **Lucas Ribeiro Mata (Host da Imersão)** e **Oscar Guillermo Richieri Meyer**, aos especialistas e equipes da Alura pela iniciativa, pelo conteúdo compartilhado e pela oportunidade de explorar, na prática, a aplicação de agentes de Inteligência Artificial em problemas reais de negócio. Este projeto foi desenvolvido a partir dos conhecimentos e desafio proposto na Imersão — Engenharia de Dados com IA, promovida pela Alura.
Mais do que concluir um exercício, o objetivo foi transformar o aprendizado em uma solução funcional, documentada e replicável.

---

## 👤 Autor

**Marcus Guedes**

Profissional com experiência em gestão, marketing, operações e projetos, desenvolvendo soluções que integram **negócios, dados, analytics e Inteligência Artificial**.

- 💻 GitHub: [MCLG1661](https://github.com/MCLG1661)
- 💼 LinkedIn: [Marcus Corrêa Lopes Guedes](https://www.linkedin.com/in/marcusguedes/)

---

## 📌 Fonte dos dados

Dados públicos disponibilizados pela **Agência Nacional de Aviação Civil — ANAC**.

---

## 📄 Contexto

Projeto desenvolvido a partir da aplicação prática de conceitos na imersão **Engenharia de Dados com IA** da Alura, explorando uma arquitetura moderna de dados no Databricks e sua integração com recursos de Inteligência Artificial Generativa.
