---
layout: post
title: Ecommerce AI Dashboard
description: Plataforma executiva com IA preditiva (Holt-Winters), anomalias (Z-Score), simulador What-If e copiloto LLM no IBM Carbon.
date: 2026-11-09
image: /assets/images/project/EcommerceAIDashboard.png
order: 1
---

<style>
/* Seletor de Modo de Leitura */
.reading-mode-container {
  background: var(--card-bg, rgba(0, 71, 171, 0.04));
  border: 1px solid rgba(0, 71, 171, 0.2);
  border-radius: 12px;
  padding: 16px 20px;
  margin: 20px 0 30px 0;
  display: flex;
  flex-direction: column;
  gap: 12px;
}
.reading-mode-header {
  font-size: 0.95rem;
  font-weight: 600;
  color: #0047AB;
  display: flex;
  align-items: center;
  gap: 8px;
}
.reading-mode-buttons {
  display: flex;
  flex-wrap: wrap;
  gap: 10px;
}
.mode-btn {
  background: #ffffff;
  color: #333333;
  border: 1px solid #d0d7de;
  border-radius: 20px;
  padding: 8px 16px;
  font-size: 0.88rem;
  font-weight: 600;
  cursor: pointer;
  transition: all 0.2s ease;
  display: inline-flex;
  align-items: center;
  gap: 6px;
}
.mode-btn:hover {
  background: #f3f4f6;
  border-color: #0047AB;
}
.mode-btn.active {
  background: #0047AB;
  color: #ffffff;
  border-color: #0047AB;
  box-shadow: 0 2px 6px rgba(0, 71, 171, 0.25);
}

/* Cards de Perspectiva Dupla */
.perspective-card {
  border-radius: 10px;
  padding: 18px 22px;
  margin: 18px 0;
  line-height: 1.6;
  font-size: 0.95rem;
}
.card-rh {
  background: rgba(16, 185, 129, 0.08);
  border-left: 5px solid #10b981;
}
.card-tech {
  background: rgba(0, 71, 171, 0.07);
  border-left: 5px solid #0047AB;
}
.card-title {
  font-weight: 700;
  font-size: 1rem;
  margin-bottom: 8px;
  display: flex;
  align-items: center;
  gap: 8px;
}
.card-rh .card-title { color: #047857; }
.card-tech .card-title { color: #0047AB; }

/* Tabela de Decisões */
.tradeoff-table {
  width: 100%;
  border-collapse: collapse;
  margin: 20px 0;
  font-size: 0.92rem;
}
.tradeoff-table th, .tradeoff-table td {
  padding: 12px 14px;
  border: 1px solid #e1e4e8;
  text-align: left;
}
.tradeoff-table th {
  background: #0047AB;
  color: #ffffff;
}
.tradeoff-table tr:nth-child(even) {
  background: rgba(0, 71, 171, 0.02);
}
</style>

<div class="reading-mode-container">
  <div class="reading-mode-header">
    <i class="fas fa-sliders-h"></i> <strong>Escolha o modo de leitura:</strong>
  </div>
  <div class="reading-mode-buttons">
    <button class="mode-btn active" id="btn-all" onclick="setReadingMode('all')">
      Visão Completa
    </button>
    <button class="mode-btn" id="btn-rh" onclick="setReadingMode('rh')">
      Visão Executiva & RH (Problema, Negócio e Decisões)
    </button>
    <button class="mode-btn" id="btn-tech" onclick="setReadingMode('tech')">
      Visão Técnica & Engenharia (Arquitetura, ML e Código)
    </button>
  </div>
</div>

<p align="left" style="display: flex; gap: 10px; flex-wrap: wrap; margin: 15px 0 25px 0;">
  <a href="https://ecommerce-ai-dashboard-1.onrender.com/#/" target="_blank" style="background-color: #0047AB; color: #ffffff; padding: 10px 18px; border-radius: 6px; text-decoration: none; font-weight: bold; display: inline-flex; align-items: center; gap: 8px;">
     <i class="fas fa-external-link-alt"></i> Aplicação Online
  </a>
  <a href="https://github.com/denadaiLorena/Ecommerce-AI-Dashboard.git" target="_blank" style="background-color: #24292e; color: #ffffff; padding: 10px 18px; border-radius: 6px; text-decoration: none; font-weight: bold; display: inline-flex; align-items: center; gap: 8px;">
    <i class="fab fa-github"></i> Ver Código no GitHub
  </a>
</p>

<p align="center" style="margin: 25px 0;">
  <img src="{{ '/assets/images/project/EcommerceAIDashboard.png' | relative_url }}" alt="Ecommerce AI Dashboard" style="width: 100%; border-radius: 12px; box-shadow: 0 4px 16px rgba(0,0,0,0.12);">
</p>

---

## O Que é o Projeto & Pitch Executivo

> **Plataforma analítica executiva de e-commerce (AI Metric Pulse)** projetada sob as diretrizes do **IBM Carbon Design System**. Combina telemetria de negócios de alta precisão sobre ~100.000 pedidos reais do marketplace **Olist**, previsão preditiva de demanda com séries temporais, detecção estatística de anomalias, simulador de cenários *What-If* e copiloto conversacional orientado por LLM via **Groq Cloud**.

<div class="perspective-card card-rh view-rh">
  <div class="card-title">Visão de Negócio & RH (Em Termos Simples)</div>
  <p><strong>A dor clássica da liderança:</strong> A maioria dos dashboards no mercado sofre do mesmo problema: são apenas telas com gráficos que mostram o passado (<em>"as vendas caíram 10% semana passada"</em>), mas não explicam <strong>por que caiu</strong>, <strong>o que vai acontecer nos próximos dias</strong> nem <strong>o que a diretoria deve fazer a respeito</strong>.</p>
  <p>O <strong>Ecommerce AI Dashboard</strong> foi concebido para romper essa limitação. Construído com a identidade visual sóbria do padrão corporativo da IBM, transforma dados brutos em uma central de comando onde o executivo tem: (1) explicação das causas de insatisfação do cliente, (2) previsão antecipada de faturamento, (3) simulação de decisões antes de gastar verba e (4) uma inteligência artificial que responde perguntas de negócios com segurança.</p>
</div>

<div class="perspective-card card-tech view-tech">
  <div class="card-title">Visão Técnica de Engenharia (Arquitetura & IA Explicável)</div>
  <p>O projeto adota uma arquitetura desacoplada de produção: um frontend reativo como <strong>Single Page Application (SPA)</strong> em <strong>Vue 3, TypeScript e Quasar Framework</strong> consumindo uma <strong>API REST em Flask (Python 3.11)</strong> conteinerizada com <strong>Docker</strong> no Render. Em vez de redes neurais opacas de caixa-preta, o motor analítico priorizou <strong>IA Explicável (XAI)</strong> através de modelos estatísticos fechados: <strong>Holt-Winters</strong> para modelagem de tendência e sazonalidade de 7 dias, e <strong>Z-Score móvel</strong> (&plusmn;3&sigma;) para isolamento rigoroso de anomalias.</p>
</div>

---

## A Evolução da Inteligência Analítica: Além do Óbvio

O dashboard foi desenhado cobrindo os quatro níveis da maturidade analítica moderna:

```
[1. Descritiva]    ──► O que aconteceu?     (KPIs de faturamento, pedidos e ticket médio)
[2. Diagnóstica]   ──► Por que aconteceu?   (Decomposição de Lead Time: seller vs transportadora)
[3. Preditiva]     ──► O que vai acontecer? (Projeção Holt-Winters 7D com intervalo a 95%)
[4. Prescritiva]    ──► O que devemos fazer? (Simulador What-If e Copiloto Executivo)
```

---

## Modelos Analíticos: Por que Métodos Estatísticos e não "Caixa-Preta"?

No ambiente corporativo e executivo, a **interpretabilidade é pré-requisito fundamental para a tomada de decisão**.

<div class="perspective-card card-rh view-rh">
  <div class="card-title">Visão Executiva: Por que a diretoria precisa confiar no número?</div>
  <p>Se um algoritmo diz para o diretor que a empresa vai vender 30% a mais na próxima semana, a primeira pergunta dele é: <em>"Por que o computador acha isso?"</em>. Se a resposta for vaga ou impenetrável, ninguém arrisca o orçamento da empresa. Ao utilizar fórmulas transparentes, sabemos exatamente que a projeção se baseia no padrão histórico dos dias da semana e no ritmo de crescimento recente.</p>
</div>

<div class="perspective-card card-tech view-tech">
  <div class="card-title">Visão Técnica: Holt-Winters (Séries Temporais) & Z-Score Móvel</div>
  <ul>
    <li><strong>Suavização Exponencial Tripla (Holt-Winters):</strong> Modela a série temporal decompondo nível, tendência linear e <strong>sazonalidade semanal (ciclo de 7 dias)</strong>, inerente ao comportamento do e-commerce brasileiro (onde picos ocorrem no meio da semana e quedas aos domingos). O modelo calcula dinamicamente bandas de confiança a 95%, suavizando ruídos de curto prazo sem mascarar a tendência real.</li>
    <li><strong>Detecção de Anomalias via Z-Score em Janela de 28 Dias:</strong> Para evitar que flutuações normais de faturamento disparassem alertas falsos, o algoritmo calcula o desvio em uma janela deslizante:
    $$Z = \frac{x_t - \mu_{28}}{\sigma_{28}}$$
    Apenas variações que superam o limiar estatístico de &plusmn;3&sigma; são classificadas como anomalias reais na interface, permitindo investigação pontual de causas externas (quedas de gateway de pagamento ou picos de campanhas).</li>
  </ul>
</div>

---

## Copiloto Executivo (Groq Cloud): IA Segura e Sem Alucinações

O dashboard inclui um copiloto conversacional analítico que responde dúvidas da diretoria sobre o desempenho das vendas e clientes.

<div class="perspective-card card-rh view-rh">
  <div class="card-title">Visão Executiva: Segurança e Confiabilidade dos Dados</div>
  <p>Modelos de inteligência artificial generativa podem inventar dados quando não sabem a resposta. Para evitar qualquer distorção em reuniões de liderança, a IA do projeto é rigorosamente calibrada: ela não tem permissão para inventar números. O sistema entrega para a IA apenas as informações reais consolidadas da loja e exige que qualquer recomendação seja fundamentada com dados comprovados.</p>
</div>

<div class="perspective-card card-tech view-tech">
  <div class="card-title">Visão Técnica: Injeção de Contexto (Context-Grounded Generation) & Groq LPU</div>
  <p>A arquitetura de orquestração da LLM implementa:</p>
  <ul>
    <li><strong>Context Injection Estruturado:</strong> Antes de disparar o prompt para a LLM, a API em Flask coleta a telemetria agregada ativa (taxa de conversão, lead times, ticket médio e anomalias detectadas) e injeta esse JSON resumido no prompt de sistema (<em>Grounding</em>).</li>
    <li><strong>Diretrizes Estritas Anti-Alucinação:</strong> O metaprompt orienta o modelo a agir como consultor sênior de negócios, instruindo-o a declarar explicitamente indisponibilidade caso o usuário faça perguntas fora do escopo dos dados fornecidos.</li>
    <li><strong>Inferência de Baixa Latência via Groq Cloud:</strong> A escolha da plataforma Groq (usando unidades LPU - <em>Language Processing Units</em>) viabiliza respostas analíticas em streaming com latência mínima, garantindo fluidez instantânea na interface executiva.</li>
  </ul>
</div>

---

## Diagnóstico Logístico & Atribuição de Causa-Raiz de Detratores

Em marketplaces como o Olist, a logística de entrega é a principal fonte de reclamações e perda de clientes (reviews de 1 e 2 estrelas).

<div class="perspective-card card-rh view-rh">
  <div class="card-title">Visão Executiva: Causa-Raiz de Gargalos e Atrasos</div>
  <p>Quando um cliente recebe um produto atrasado e avalia a loja com 1 estrela, o marketplace precisa saber: <em>o lojista demorou dias para empacotar o produto, ou a transportadora ficou presa na estrada?</em> O dashboard separa com clareza o tempo de cada um. Isso dá ao gestor o poder de tomar a atitude certa: cobrar agilidade do vendedor parceiro ou renegociar o contrato com a transportadora ineficiente.</p>
</div>

<div class="perspective-card card-tech view-tech">
  <div class="card-title">Visão Técnica: Decomposição Granular de SLAs</div>
  <p>O pipeline decompõe os carimbos de data/hora (timestamps) do pedido em duas métricas isoladas de Service Level Agreement (SLA):</p>
  <ul>
    <li><strong>Tempo de Expedição (Seller SLA):</strong> $\Delta t = \text{Data de Despacho} - \text{Data de Aprovação do Pedido}$. Mede a eficiência operacional do comerciante parceiro.</li>
    <li><strong>Tempo de Trânsito (Carrier SLA):</strong> $\Delta t = \text{Data de Entrega} - \text{Data de Despacho}$. Mede o cumprimento de prazo da malha de transporte.</li>
    <li><strong>Mineração de Reviews Negativos:</strong> Categorização semântica dos motivos das avaliações de 1 e 2 estrelas, cruzando os comentários com atrasos reais de entrega para isolar gargalos de produto versus problemas puramente logísticos.</li>
  </ul>
</div>

---

## O Simulador Estratégico (*What-If*)

O simulador permite ao gestor testar o impacto de decisões táticas antes de executá-las no mundo real:

* **Alavancas Disponíveis:** Redução de prazos de entrega, ampliação do parcelamento sem juros no cartão de crédito e subsídio promocional de frete para as regiões Norte e Nordeste.
* **Cálculo de Sensibilidade e Elasticidade:** Em vez de projeções estáticas, o algoritmo aplica coeficientes históricos de sensibilidade da base do Olist, estimando o impacto proporcional no faturamento bruto, na margem líquida e na nota de satisfação (**CSAT**).

---

## Decisões de Arquitetura & Matriz de Trade-offs

<table class="tradeoff-table">
  <thead>
    <tr>
      <th>Decisão Tomada</th>
      <th>Alternativa Descartada</th>
      <th>Por que foi tomada? (Motivação & Trade-off)</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><strong>Vue 3 + Quasar (SPA) + Flask</strong></td>
      <td>Script único em Streamlit / Dash</td>
      <td><strong>Desacoplamento e Customização Corporativa:</strong> Aplicações puramente em Python geram recargas constantes de página e têm limitações de personalização. A separação SPA + REST API oferece navegação instantânea, tipagem forte com TypeScript e aderência estrita aos tokens visuais do IBM Carbon.</td>
    </tr>
    <tr>
      <td><strong>Modelos Estatísticos (Holt-Winters / Z-Score)</strong></td>
      <td>Redes Neurais Profundas (LSTM / DeepAR)</td>
      <td><strong>IA Explicável (XAI) & Baixo Custo Computacional:</strong> Métodos estatísticos não exigem servidores caros com GPUs, têm inferência em milissegundos e suas conclusões podem ser facilmente auditadas e explicadas para diretores e auditores.</td>
    </tr>
    <tr>
      <td><strong>Groq Cloud (LPU)</strong></td>
      <td>APIs Tradicionais de Nuvem (OpenAI / AWS)</td>
      <td><strong>Velocidade de Resposta em Interface Executiva:</strong> A arquitetura de processamento em LPU da Groq entrega taxas de geração de tokens elevadas, tornando a conversa com o copiloto ágil e fluida.</td>
    </tr>
    <tr>
      <td><strong>Conteinerização com Docker</strong></td>
      <td>Deploy Direto em VM / Bare Metal</td>
      <td><strong>Reprodutibilidade e Portabilidade:</strong> Garante que o ambiente de execução (dependências de sistema, Python 3.11 e servidores Gunicorn) seja idêntico no desenvolvimento local e na infraestrutura de nuvem do Render.</td>
    </tr>
  </tbody>
</table>

---

## Estrutura da Arquitetura do Software

```text
ecommerce-ai-dashboard/
├── frontend/                   # Single Page Application (SPA)
│   ├── src/
│   │   ├── components/         # Componentes modulares (ApexCharts, IBM Carbon Tokens)
│   │   ├── pages/              # Visões analíticas (Visão Geral, Logística, What-If, Copiloto)
│   │   └── services/           # Cliente HTTP Axios com TypeScript
│   ├── package.json
│   └── vite.config.ts
├── backend/                    # API RESTful em Python
│   ├── app.py                  # Endpoints Flask e orquestração de rotas
│   ├── services/
│   │   ├── ml_service.py       # Algoritmos Holt-Winters e Z-Score
│   │   ├── data_service.py     # Processamento e agregações com Pandas/NumPy
│   │   └── groq_service.py     # Integração com API Groq Cloud e injeção de contexto
│   ├── requirements.txt
│   └── Dockerfile              # Imagem de produção conteinerizada
└── render.yaml                 # Configuração de infraestrutura como código (IaC)
```

---

## Visão de Maturidade: "O Que Eu Faria Diferente Hoje?"

Refletindo sobre a evolução da arquitetura e as demandas de uma aplicação para centenas de usuários simultâneos em grandes marketplaces:

* **Controle de Acesso Baseado em Perfis (RBAC):** Implementação de camada de autenticação (JWT / OAuth2) com permissões granulares. Por exemplo: gerentes operacionais visualizariam métricas logísticas e de despacho, enquanto margem de lucro e faturamento consolidado ficariam restritos à diretoria executiva.
* **Cache Semântico e Rate-Limiting para a IA:** Em um cenário corporativo com centenas de consultas diárias, a implementação de um cache semântico com **Redis** evitaria chamadas redundantes à API da LLM para perguntas frequentes, reduzindo custos de tokens.
* **Banco de Dados Analítico em Nuvem:** Embora o dataset do Olist (~100k pedidos) seja processado com agilidade em memória com Pandas, para escalar para milhões de pedidos em tempo real a migração para um banco colunar como **ClickHouse** ou **DuckDB** traria maior performance de agregação.
* **Suíte de Testes Automatizados:** Implementação de testes unitários e de integração no backend com **Pytest** e testes de ponta a ponta (E2E) no frontend com **Cypress ou Playwright**, garantindo estabilidade a cada nova funcionalidade.

---

## Tecnologias & Ferramentas

* **Frontend:** Vue 3, Quasar Framework v2, Vite, TypeScript, ApexCharts, Axios
* **Design System & UX:** IBM Carbon Design System, tipografia IBM Plex
* **Backend:** Python 3.11, Flask, Gunicorn, Pandas, NumPy, Statsmodels
* **Inteligência Artificial:** Groq Cloud (`openai/gpt-oss-120b`)
* **DevOps & Deploy:** Docker, Render Cloud

<script>
function setReadingMode(mode) {
  const btnAll = document.getElementById('btn-all');
  const btnRh = document.getElementById('btn-rh');
  const btnTech = document.getElementById('btn-tech');
  const rhCards = document.querySelectorAll('.view-rh');
  const techCards = document.querySelectorAll('.view-tech');

  btnAll.classList.remove('active');
  btnRh.classList.remove('active');
  btnTech.classList.remove('active');

  if (mode === 'rh') {
    btnRh.classList.add('active');
    rhCards.forEach(c => c.style.display = 'block');
    techCards.forEach(c => c.style.display = 'none');
  } else if (mode === 'tech') {
    btnTech.classList.add('active');
    rhCards.forEach(c => c.style.display = 'none');
    techCards.forEach(c => c.style.display = 'block');
  } else {
    btnAll.classList.add('active');
    rhCards.forEach(c => c.style.display = 'block');
    techCards.forEach(c => c.style.display = 'block');
  }
}
</script>
