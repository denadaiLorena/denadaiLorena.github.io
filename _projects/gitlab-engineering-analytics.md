---
layout: post
title: Plataforma de Analytics & Indicadores GitLab
description: Plataforma analítica integrada ao GitLab com Data Warehouse em PostgreSQL, pipeline ELT incremental, worker .NET/Hangfire e dashboards Vue 3.
date: 2026-12-09
image: /assets/images/project/GitLabAnalytics.svg
order: 4
mermaid: true
---


> **Estudo de Caso Técnico — Arquitetura Full-Stack, Engenharia de Dados (ELT + Data Warehouse) e Business Intelligence** aplicados ao acompanhamento gerencial de projetos de software integrados ao **GitLab**.

<p align="left" style="display: flex; gap: 10px; flex-wrap: wrap; margin: 15px 0;">
  <span style="background-color: #8842b0; color: #ffffff; padding: 8px 16px; border-radius: 6px; font-weight: 600; font-size: 0.88rem; display: inline-flex; align-items: center; gap: 8px;">
    <i class="fa-solid fa-briefcase"></i> Estudo de Caso · Projeto Interno (IEMA)
  </span>
  <span style="background-color: #24292e; color: #ffffff; padding: 8px 16px; border-radius: 6px; font-weight: 600; font-size: 0.88rem; display: inline-flex; align-items: center; gap: 8px;">
    <i class="fa-solid fa-flask"></i> Em Homologação
  </span>
</p>

<p align="center" style="margin: 25px 0;">
  <img src="{{ '/assets/images/project/GitLabAnalytics.svg' | relative_url }}" alt="Plataforma de Analytics e Indicadores GitLab (ilustração com dados sintéticos)" style="width: 100%; border-radius: 12px; box-shadow: 0 4px 16px rgba(0,0,0,0.12);">
</p>

---

## Visão Geral & Desafio de Engenharia

Equipes de engenharia de software frequentemente concentram seu fluxo diário de demandas em plataformas como o **GitLab**. Embora eficientes para o controle operacional de cada tarefa isoladamente, extrair visão gerencial consolidada — especialmente entre múltiplos repositórios simultâneos — esbarra em limitações arquiteturais concretas.

A aplicação original funcionava como um monólito voltado à validação de artefatos e geração pontual de relatórios sob demanda diretamente sobre a API do GitLab. Ao evoluí-la para uma plataforma analítica gerencial, quatro gargalos estruturais precisaram ser resolvidos:

1. **Alto custo de consulta direta à API em tempo real:** Relatórios PDF levavam de ~30 segundos a alguns minutos para serem gerados, enquanto o carregamento de dashboards em projetos maiores (~500 issues) ou comparações multi-projeto variava de dezenas de segundos até aproximadamente 3 minutos.
2. **Acoplamento a projetos com padrão rígido:** A base original dependia de uma lista estática de repositórios e convenções fixas de etiquetas Kanban; projetos fora desse padrão ficavam excluídos ou geravam gráficos incompletos.
3. **Ausência de visão interativa e comparativa:** Sem persistência histórica estruturada, acompanhar métricas como *Lead Time*, acúmulo de backlog, ociosidade e gargalos exigia gerar arquivos estáticos projeto a projeto.
4. **Manutenibilidade do backend monolítico:** A concentração de rotas, regras de negócio, integração externa e geração de documentos em poucos arquivos extensos dificultava evoluções seguras e cobertura de testes.

A solução desacoplou a camada analítica da API operacional do GitLab por meio de um **Data Warehouse dimensional em PostgreSQL** alimentado por um **pipeline ELT incremental**, mantendo leitura híbrida (*DW-first* com fallback controlado) e entregando dashboards interativos (individual e comparativo) e relatórios PDF otimizados.

---

## Minha Atuação

Sobre a base preexistente da equipe (focada em validação de artefatos e exportação inicial via API), atuei diretamente na concepção, implementação e evolução das frentes de dados, backend, orquestração e interface:

- **Arquitetura de Dados & Pipeline ELT:** Modelagem do Data Warehouse em PostgreSQL (camada *Staging*, modelo dimensional e 6 índices otimizados), desenvolvimento do pipeline ELT em Python com extração incremental via *watermark* e margem de segurança temporal, além de transformações SQL transacionais.
- **Orquestração Batch & Controle de Concorrência:** Desenvolvimento do worker agendador em **.NET/C# com Hangfire** persistido em PostgreSQL, executando o pipeline Python como subprocesso com *timeout*, retentativas, *health checks*, autenticação no painel e filtro customizado de instância única com *distributed lock*.
- **Refatoração do Backend & Leitura Híbrida:** Reestruturação do backend Flask no padrão *Application Factory* com 7 Blueprints modulares, camada *DW-first* com cache TTL (positivo e negativo) e fallback controlado para a API do GitLab, processamento paralelo com `ThreadPoolExecutor` e documentação OpenAPI/Swagger via Flasgger.
- **Dashboards Interativos & Experiência de Uso:** Desenvolvimento da SPA analítica em **Quasar / Vue 3 / TypeScript**, contemplando Dashboard Individual (10 indicadores), Dashboard Comparativo multi-projeto, estado modular com Pinia (13 stores), glossário interativo, insights automáticos, tema claro/escuro sincronizado nos gráficos, i18n (`pt-BR` / `en-US`) e filtros sincronizados na URL.
- **Relatórios PDF & Qualidade:** Migração e otimização do gerador de PDFs para consumir o Data Warehouse, criação ponta a ponta do módulo de **Relatório Detalhado de Demandas**, implementação do fluxo **OAuth 2.0 + PKCE** com JWT, containerização para OpenShift e suítes de testes automatizados nas três camadas (**Pytest**, **Vitest** e **.NET**).

---

## Arquitetura & Pipeline ELT

A plataforma combina **Engenharia de Software**, **Engenharia de Dados** e **Business Intelligence** em dois contêineres principais (Aplicação Web e Worker Batch) conectados a um PostgreSQL compartilhado e à API do GitLab.

### Arquitetura Geral

```mermaid
flowchart TB
    subgraph Ext["Origem Externa"]
        GL["GitLab API (REST / OAuth 2.0 + PKCE)"]
    end

    subgraph Batch["Orquestração Batch (Container Worker)"]
        HF["Worker .NET + Hangfire<br/>(Cron + Lock Distribuído)"]
        PY_ELT["Orquestrador ELT em Python<br/>(Extração Incremental + Transformação)"]
        HF -->|"Executa subprocesso<br/>com timeout e retry"| PY_ELT
    end

    subgraph Storage["Persistência Analítica (PostgreSQL)"]
        STG[("Camada Staging<br/>Dados Brutos + Watermarks")]
        DW[("Data Warehouse<br/>Modelo Dimensional")]
        APP_DB[("Persistência Operacional<br/>Sessões, Tokens e Jobs")]
        STG -->|"Transformações SQL<br/>Transacionais"| DW
    end

    subgraph App["Aplicação Web (Container Principal - Gunicorn)"]
        API["Backend Flask<br/>(Blueprints, Pandas, SQLAlchemy,<br/>Cache TTL, Swagger/Flasgger)"]
        FE["Frontend SPA Quasar / Vue 3<br/>(Pinia, ECharts, ApexCharts, i18n)"]
        FE -->|"HTTPS / JSON + JWT"| API
        API -->|"Serve estáticos SPA"| FE
    end

    User(("Usuário / Gestor")) -->|"Acessa painéis e relatórios"| FE
    User -->|"Autenticação OAuth"| GL

    PY_ELT -->|"Extração paginada<br/>(Issues, Eventos, Comentários)"| GL
    PY_ELT -->|"Carga incremental"| STG
    PY_ELT -->|"Consulta tokens válidos"| APP_DB
    HF -->|"Estado de jobs e lock"| APP_DB

    API -->|"Leitura prioritária (DW-first)"| DW
    API -.->|"Fallback controlado<br/>(projetos fora do DW)"| GL
    API -->|"Listagem de projetos e OAuth"| GL
    API -->|"Persistência de tokens"| APP_DB
```

### Ciclo de Vida dos Dados

```mermaid
flowchart LR
    S1["1. Origem<br/>Issues, Etiquetas<br/>e Eventos GitLab"]
    S2["2. Extração<br/>Coleta multi-token<br/>via Watermark"]
    S3["3. Staging<br/>Carga bruta e<br/>SQL transacional"]
    S4["4. Data Warehouse<br/>Modelo Dimensional<br/>em PostgreSQL"]
    S5["5. API Flask<br/>DW-first, Pandas,<br/>Cache TTL e Fallback"]
    S6["6. Visualização<br/>Dashboards +<br/>Relatórios PDF"]

    S1 --> S2 --> S3 --> S4 --> S5 --> S6
    S1 -.->|"Fallback se projeto<br/>ainda não está no DW"| S5
```

### 1. Estratégia ELT com Watermark Seguro
Em vez de transformar tudo em memória antes da persistência, o pipeline adota o padrão **ELT**: payloads brutos são ingeridos na camada *Staging* do PostgreSQL e transformados por scripts SQL transacionais para dimensões, fatos e histórico de eventos. Cada projeto armazena o instante da última extração bem-sucedida (*watermark*) e consulta apenas issues modificadas desde então com **margem de segurança de 2 minutos**. O *watermark* só avança quando issues e eventos são concluídos sem erros, evitando lacunas silenciosas.

### 2. Orquestração Batch (.NET/Hangfire + Subprocesso Python)
Para alinhar o agendador ao ecossistema .NET da organização sem reescrever a lógica de dados já validada em Python, o worker em **.NET/C# + Hangfire** encapsula o pipeline Python como subprocesso gerenciado (`EtlProcessRunner`), garantindo agendamento *cron*, *retries*, *health checks* e controle distribuído de execução única.

```mermaid
sequenceDiagram
    autonumber
    participant Cron as Hangfire (Cron)
    participant Lock as Single-Instance Filter
    participant Runner as Subprocess Runner (.NET)
    participant ELT as Pipeline ELT (Python)
    participant GL as GitLab API
    participant STG as PostgreSQL (Staging)
    participant DW as PostgreSQL (DW)

    Cron->>Lock: Solicita job de sincronização
    Lock->>STG: Verifica distributed lock + fingerprint SHA-256
    alt Execução já ativa
        Lock-->>Cron: Cancela enfileiramento duplicado
    else Livre para executar
        Lock->>Runner: Inicia job (timeout + retry)
        Runner->>ELT: Dispara subprocesso Python
        ELT->>GL: Descobre e deduplica projetos acessíveis
        loop Para cada projeto único
            ELT->>STG: Consulta último watermark
            ELT->>GL: Busca issues e eventos (watermark - 2 min)
            ELT->>STG: Persiste na Staging e atualiza watermark se sem falhas
        end
        ELT->>DW: Executa transformações SQL transacionais
        ELT-->>Runner: Finaliza (exit code 0)
        Runner->>Lock: Libera fingerprint
    end
```

---

## Dashboards Interativos & Relatórios

> **Nota sobre os mockups:** As visualizações abaixo são demonstrações ilustrativas independentes, construídas com **identidade visual própria, projetos fictícios e dados 100% sintéticos**, preservando integralmente a confidencialidade de ambientes e informações internas.

### 1. Visão Comparativa Multi-Projeto
Ao selecionar dois ou mais repositórios, a interface ativa o modo comparativo com **4 cartões de KPI** (Total de Demandas, Concluídas no Período, *Lead Time* Mediano e Demandas Ativas) com detalhamento proporcional por projeto, além de gráficos comparativos de volume, vazão semanal (*throughput*), risco de abandono e alertas automáticos.

<p align="center" style="margin: 20px 0;">
  <img src="{{ '/assets/images/project/gitlab-dashboard-comparativo.svg' | relative_url }}" alt="Mockup do Dashboard Comparativo Multi-Projeto com dados sintéticos" style="width: 100%; border-radius: 10px; box-shadow: 0 4px 14px rgba(0,0,0,0.12);">
</p>

### 2. Visão Analítica Individual (10 Indicadores)
Na análise de um único repositório, a aplicação disponibiliza **glossário interativo**, filtros locais independentes, **insights automáticos** e **10 indicadores** divididos em dois blocos:
- **Análise Temporal & Volume:** Taxa de Acúmulo, Demandas Ativas Simultaneamente, *Lead Time*, Risco de Abandono e Dispersão de Ociosidade.
- **Atuação & Produtividade:** Demandas Concluídas, Tempo por Contribuidor, Tempo Médio por Etapa Kanban, Volume de Interações e Distribuição por Etiquetas.

<p align="center" style="margin: 20px 0;">
  <img src="{{ '/assets/images/project/gitlab-dashboard-individual.svg' | relative_url }}" alt="Mockup do Dashboard Individual com dados sintéticos" style="width: 100%; border-radius: 10px; box-shadow: 0 4px 14px rgba(0,0,0,0.12);">
</p>

### 3. Relatório Detalhado de Demandas & Exportação PDF
Permite filtrar demandas por projeto, contribuidor, etapa/coluna e janela temporal (mensal, semanal ou customizada), exibindo a linha do tempo de movimentações e comentários de cada issue com exportação estruturada em PDF para reuniões de status e prestação de contas.

<p align="center" style="margin: 20px 0;">
  <img src="{{ '/assets/images/project/gitlab-relatorio-issues.svg' | relative_url }}" alt="Mockup do Relatório Detalhado de Issues com dados sintéticos" style="width: 100%; border-radius: 10px; box-shadow: 0 4px 14px rgba(0,0,0,0.12);">
</p>

---

## Decisões Técnicas & Desafios Superados

1. **Concorrência segura em Flask (`ThreadPoolExecutor`):** Ao paralelizar o cálculo de múltiplos projetos no resumo comparativo, threads trabalhadoras perdiam o contexto da aplicação (`Working outside of application context`). A solução capturou explicitamente a instância real via `current_app._get_current_object()` antes do despacho, encapsulando cada tarefa em `with app.app_context():`.
2. **Prevenção de execuções simultâneas do ETL em contêineres:** Para evitar sobreposição entre agendamentos *cron* e disparos manuais, combinou-se `[DisableConcurrentExecution]` no Hangfire com um filtro customizado (`EtlSingleInstanceFilter`) baseado em *distributed lock* e *fingerprint* SHA-256 persistido no PostgreSQL.
3. **Projeto vazio no período vs. projeto ausente no DW:** Um DataFrame vazio no Data Warehouse poderia acionar indevidamente o fallback para a API do GitLab. A checagem de existência do projeto foi desacoplada da consulta temporal de issues/eventos, complementada por cache em memória com TTL positivo/negativo e retorno HTTP semântico (`404`) com feedback claro no frontend.
4. **Otimização de latência em consultas e PDFs:** Além da migração arquitetural para o Data Warehouse com **6 índices dedicados** no PostgreSQL, o gerador de relatórios PDF foi instrumentado por etapa (`time.perf_counter`), teve os módulos gráficos otimizados e recebeu modal de progresso na interface.
5. **Generalização para projetos sem padrão rígido de etiquetas:** Tarefas sem histórico de etiquetas Kanban passaram a ser agrupadas automaticamente em *"Demandas sem Etiquetas"*, com cálculo de ociosidade baseado na última atualização (fallback para criação) e resolução tolerante a repositórios movidos ou renomeados.
6. **Segurança em URLs compartilháveis e reatividade granular:** Apenas filtros de projeto e data são sincronizados no Vue Router — nunca tokens de autenticação. No frontend, a decomposição em **13 stores Pinia independentes** isolou recálculos por indicador e garantiu remontagem limpa dos gráficos ApexCharts/ECharts ao alternar tema claro/escuro.

---

## Resultados, Qualidade & Status Atual

### Resultados Técnicos Comprovados
- **Camada analítica operacional:** Pipeline ELT incremental com *watermarking* seguro, camada *Staging*, Data Warehouse dimensional em PostgreSQL, **6 índices otimizados** e orquestração batch via Hangfire com prevenção de concorrência.
- **Arquitetura modular ponta a ponta:** Backend estruturado em *App Factory* com **7 Blueprints** especializados e documentação **OpenAPI/Swagger** (Flasgger); frontend com dois modos de dashboard, **13 stores Pinia** e **19+ componentes** visuais.
- **Qualidade verificável por testes automatizados:** **36 arquivos de testes** cobrindo as três camadas (**9 suítes Pytest** no backend, **25 suítes Vitest** no frontend e **2 suítes unitárias** no worker .NET), além de endpoints de observabilidade (`/health`, `/ready`, `/live`) e contêineres não-root para OpenShift.

### Status Operacional & Transparência de Medição
- **Estágio atual:** Em **homologação**, voltado ao uso interno por diretores e gestores no acompanhamento de projetos de software.
- **Limites de medição:** Embora o cenário anterior tenha evidenciado latências elevadas em consultas diretas à API (~30s a minutos em PDFs e até ~3 minutos em dashboards volumosos ou comparativos), métricas consolidadas de uso contínuo em produção ainda não foram mensuradas formalmente e, portanto, não são afirmadas neste estudo de caso.

---

## Tecnologias Utilizadas

- **Backend & API:** [Python 3](https://www.python.org/), [Flask](https://flask.palletsprojects.com/), [SQLAlchemy](https://www.sqlalchemy.org/), [Flasgger (Swagger/OpenAPI)](https://github.com/flasgger/flasgger), [Gunicorn](https://gunicorn.org/).
- **Engenharia & Análise de Dados:** [PostgreSQL](https://www.postgresql.org/), [Pandas](https://pandas.pydata.org/), [NumPy](https://numpy.org/), GitLab REST API (`python-gitlab` / `requests`).
- **Orquestração Batch:** [.NET / C#](https://dotnet.microsoft.com/), [Hangfire](https://www.hangfire.io/).
- **Frontend & Visualização:** [Vue 3](https://vuejs.org/), [Quasar Framework](https://quasar.dev/), [TypeScript](https://www.typescriptlang.org/), [Pinia](https://pinia.vuejs.org/), [Apache ECharts](https://echarts.apache.org/), [ApexCharts](https://apexcharts.com/).
- **Relatórios, Qualidade & Infraestrutura:** [Matplotlib](https://matplotlib.org/), [Seaborn](https://seaborn.pydata.org/), [Pytest](https://docs.pytest.org/), [Vitest](https://vitest.dev/), [Docker](https://www.docker.com/) / OpenShift.

---

## Contexto Institucional & Dados

Projeto desenvolvido no âmbito das atividades de tecnologia da informação no **Instituto Estadual de Meio Ambiente e Recursos Hídricos (IEMA)**. Este estudo de caso tem caráter estritamente pessoal e educacional para fins de portfólio técnico, sem caráter de publicação oficial ou endosso institucional. Todos os diagramas, exemplos e visualizações apresentados utilizam dados sintéticos e abstrações conceituais para preservar a confidencialidade de ambientes e informações internas.
