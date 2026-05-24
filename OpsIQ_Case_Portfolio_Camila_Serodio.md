# OpsIQ — Plataforma de Inteligência Operacional

> **Case de Produto · Portfólio Profissional**
> Camila Seródio de Melo · Product Owner / Product Manager
> [linkedin.com/in/camilaserodio](https://www.linkedin.com/in/camilaserodio/)

---

## Sumário

1. [Contexto do Problema](#1-contexto-do-problema)
2. [Objetivo do Produto](#2-objetivo-do-produto)
3. [Discovery](#3-discovery)
4. [Definição do Produto](#4-definição-do-produto)
5. [Atuação como PO/PM](#5-atuação-como-popm)
6. [Estrutura Ágil](#6-estrutura-ágil)
7. [Solução Proposta](#7-solução-proposta)
8. [Dados e Analytics](#8-dados-e-analytics)
9. [Resultados Alcançados](#9-resultados-alcançados)
10. [Lições Aprendidas](#10-lições-aprendidas)
11. [Artefatos de Produto](#11-artefatos-de-produto)

---

## Visão Geral do Projeto

| Atributo | Detalhe |
|---|---|
| **Produto** | OpsIQ — Plataforma de Inteligência Operacional |
| **Setor** | Serviços Financeiros / Shared Services / Backoffice |
| **Empresa** | Grupo Meridian (fictício) — Holding de Serviços Financeiros |
| **Porte** | Grande porte · 4.800 colaboradores · operação em 7 estados |
| **Período** | 14 meses (Discovery → MVP → Expansão) |
| **Papel** | Product Owner / Product Manager |
| **Metodologia** | Scrum + Continuous Discovery + OKRs |
| **Stack de Produto** | Jira · Confluence · Miro · Power BI · SQL · Figma |
| **Tecnologia base** | RPA + IA + API integrations + Data Analytics |

---

## 1. Contexto do Problema

### 1.1 Cenário da Empresa

O Grupo Meridian opera um Centro de Serviços Compartilhados (CSC) responsável por processar mais de **380.000 transações mensais** entre suas cinco unidades de negócio: financeiro, jurídico, RH, compliance e logística.

Após uma auditoria interna conduzida no Q3/2024, a liderança identificou que **62% do esforço operacional** estava concentrado em atividades manuais, repetitivas e não estratégicas — desde conciliação financeira até geração de relatórios de conformidade.

### 1.2 Dores Identificadas

**Perspectiva Operacional (Coordenadores e Analistas):**

- Processos 100% manuais e dependentes de planilhas Excel descentralizadas
- Retrabalho médio de 3,5 horas por colaborador por dia por erros de entrada de dados
- Ausência de visibilidade em tempo real sobre status das filas e SLAs
- Dificuldade para escalar operação em picos sem aumento proporcional de headcount
- Tarefas de baixo valor consumindo mais de 70% da capacidade das equipes

**Perspectiva Gerencial (Gerentes de Transformação e Diretores):**

- Impossibilidade de medir ROI das operações por área em tempo real
- Ausência de indicadores confiáveis sobre performance operacional
- Decisões tomadas com dados defasados (relatórios semanais gerados manualmente)
- Alta dependência de pessoas específicas para processos críticos (key-person risk)
- Dificuldade para justificar eficiência operacional para a diretoria e board

**Perspectiva Financeira:**

- Custo operacional do CSC crescendo 18% ao ano sem aumento proporcional de volume
- Estimativa de 22.000 horas/mês consumidas em atividades automatizáveis
- Erros manuais gerando multas regulatórias de R$ 2,4M por ano (2023)
- SLA médio de atendimento em 72h quando o benchmark de mercado era 24h

### 1.3 Gargalos Mapeados

```
FLUXO ATUAL — Processo de Conciliação Financeira (exemplo)

Extração manual de dados → Consolidação em Excel → Verificação item a item
       ↓                          ↓                        ↓
  [3h / colaborador]         [2h / analista]          [45min / supervisor]
                                                            ↓
                                               Aprovação → Envio para ERP
                                                  ↓
                                            [SLA: 72h]
                                       [Taxa de erro: 8%]
```

**Principais gargalos identificados:**
- Ausência de integração entre sistemas legados (ERP, CRM, plataformas jurídicas)
- Zero automação em processos de alto volume e alta frequência
- Dados operacionais fragmentados, sem camada de consolidação
- Cultura reativa: problemas identificados apenas após impacto no cliente final

---

## 2. Objetivo do Produto

### 2.1 Objetivo Estratégico

> **Transformar a operação do CSC do Grupo Meridian de um centro de custo reativo em uma capacidade estratégica orientada por dados, reduzindo esforço manual, aumentando eficiência e gerando visibilidade operacional em tempo real.**

### 2.2 Hipóteses de Produto

| # | Hipótese | Métrica de Validação |
|---|---|---|
| H1 | Automatizar os 5 processos de maior volume reduzirá o retrabalho em >40% | Horas de retrabalho/mês |
| H2 | Um dashboard operacional unificado eliminará a necessidade de relatórios manuais | Tempo gasto em geração de relatórios |
| H3 | Bots auto-monitorados reduzirão incidentes operacionais em >60% | Taxa de falha e MTTR |
| H4 | Visibilidade em tempo real de SLA aumentará satisfação dos clientes internos | NPS interno trimestral |
| H5 | Integrações API-first reduzirão dependência de processos manuais em sistemas legados | % processos com integração direta |

### 2.3 OKRs do Produto

#### OKR 1 — Reduzir Esforço Operacional Manual
**Objetivo:** Eliminar trabalho manual de baixo valor nas operações críticas do CSC

| Key Result | Meta | Prazo |
|---|---|---|
| KR1.1 Automatizar 80% dos processos de conciliação financeira | 80% | Q2 |
| KR1.2 Reduzir horas manuais de 22.000 para 8.000/mês | -64% | Q3 |
| KR1.3 Reduzir retrabalho operacional em 50% | -50% | Q3 |
| KR1.4 Reduzir erros manuais em 70% | -70% | Q4 |

#### OKR 2 — Gerar Visibilidade Operacional em Tempo Real
**Objetivo:** Substituir relatórios manuais por dados confiáveis e acessíveis

| Key Result | Meta | Prazo |
|---|---|---|
| KR2.1 Dashboard executivo disponível para 100% dos gestores | 100% | Q2 |
| KR2.2 Reduzir tempo de geração de relatórios de 6h para <15min | -96% | Q2 |
| KR2.3 Atingir 90% de acuracidade nas projeções de SLA | 90% | Q3 |
| KR2.4 Automação de 85% dos relatórios operacionais recorrentes | 85% | Q4 |

#### OKR 3 — Melhorar SLA e Experiência Interna
**Objetivo:** Elevar confiabilidade e velocidade das entregas operacionais

| Key Result | Meta | Prazo |
|---|---|---|
| KR3.1 Reduzir SLA médio de 72h para 24h | -67% | Q3 |
| KR3.2 Atingir NPS interno de 70+ | 70 | Q3 |
| KR3.3 Reduzir incidentes críticos em 65% | -65% | Q4 |
| KR3.4 Taxa de sucesso das automações acima de 97% | 97% | Q4 |

### 2.4 North Star Metric

> **Horas Operacionais Economizadas por Mês**

Esta métrica reflete diretamente o valor entregue ao cliente: cada hora economizada representa capacidade humana liberada para trabalho estratégico.

---

## 3. Discovery

### 3.1 Metodologia de Pesquisa

O processo de discovery foi conduzido ao longo de **8 semanas**, combinando métodos quantitativos e qualitativos, seguindo a abordagem de Continuous Discovery (Teresa Torres).

| Método | Participantes | Duração | Output |
|---|---|---|---|
| Entrevistas em profundidade | 14 usuários (analistas, coordenadores, gerentes) | Semanas 1-3 | Padrões temáticos + JTBDs |
| Observação contextual (shadowing) | 6 sessões de observação direta | Semana 2 | Mapa de jornada real |
| Survey de dor | 87 respondentes (CSC) | Semana 3 | Priorização quantitativa |
| Análise de dados operacionais | Logs de sistema + planilhas históricas | Semanas 3-4 | Baseline de métricas |
| Workshop com stakeholders | 12 participantes (liderança) | Semana 4 | Alinhamento estratégico |
| Benchmark de mercado | 5 referências (UiPath, Automation Anywhere, Pipefy, ServiceNow, Blueprint) | Semanas 5-6 | Análise competitiva |

### 3.2 Análise Temática — Principais Achados

**Tema 1: Excesso de trabalho manual repetitivo** *(12 de 14 entrevistados)*
> *"Passo a metade do dia copiando dados de um sistema para o outro. Sei que isso não agrega valor, mas não tenho outra forma."* — Analista Financeiro Sr.

**Tema 2: Ausência de visibilidade operacional** *(11 de 14 entrevistados)*
> *"Só descubro que um processo falhou quando o cliente interno me liga reclamando. Não tenho como monitorar em tempo real."* — Coordenadora de Operações

**Tema 3: Dificuldade para escalar operação em picos** *(10 de 14 entrevistados)*
> *"No fechamento do mês, a equipe trabalha até as 22h. Não é sustentável. Precisamos de algo que absorva o volume sem precisar contratar."* — Gerente de Shared Services

**Tema 4: Dados fragmentados e desconfiáveis** *(9 de 14 entrevistados)*
> *"Cada área tem a sua planilha. Quando consolido para o board, levo 6 horas e ainda não tenho certeza se os números batem."* — Controller Financeiro

**Tema 5: Medo de perder controle com automação** *(8 de 14 entrevistados)*
> *"Tenho receio de automatizar e não saber o que está acontecendo. Preciso de visibilidade total do que o bot fez."* — Coordenadora de Compliance

### 3.3 Jobs To Be Done (JTBD)

| # | JTBD | Evidência |
|---|---|---|
| JTBD-01 | Quando o volume operacional aumenta, **preciso automatizar tarefas transacionais**, para que minha equipe foque em análise e não em execução manual | Temas 1, 3 |
| JTBD-02 | Quando preciso reportar para a diretoria, **preciso acessar dados consolidados e confiáveis em minutos**, para que eu não passe 6 horas construindo relatórios | Tema 4 |
| JTBD-03 | Quando uma automação está rodando, **preciso enxergar em tempo real o que está acontecendo**, para que eu possa agir antes que o erro chegue ao cliente | Temas 2, 5 |
| JTBD-04 | Quando identifico um gargalo no processo, **preciso implantar a automação rapidamente sem depender de um projeto longo**, para que o impacto seja imediato | Tema 3 |
| JTBD-05 | Quando um incidente ocorre, **preciso entender a causa raiz em menos de 2 horas**, para que o SLA seja restaurado antes de impactar o cliente final | Tema 2 |

### 3.4 Jornada do Usuário — Estado Atual (As-Is)

```
PERSONA: Fernanda — Coordenadora Operacional

ETAPA          | Ação                        | Sentimento  | Dor Identificada
---------------|-----------------------------|-------------|------------------
Início do dia  | Verificar e-mails de falha  | 😟 Ansiedade | Não sabe o que quebrou à noite
Manhã          | Consolidar planilhas Excel  | 😓 Tédio     | 3h em trabalho operacional
Meio do dia    | Cobrar status da equipe     | 😤 Frustração| Sem visibilidade centralizada
Tarde          | Corrigir erros manualmente  | 😩 Esgotamento| Retrabalho recorrente
Final do dia   | Montar relatório para gestor| 😫 Pressão   | 2h adicionais de trabalho manual
```

**Estado Desejado (To-Be):**

```
ETAPA          | Ação                        | Sentimento  | Valor Entregue
---------------|-----------------------------|-------------|------------------
Início do dia  | Revisar dashboard automático| 😊 Controle  | Visibilidade instantânea
Manhã          | Analisar exceções e prioridades| 🎯 Foco   | Trabalho estratégico
Meio do dia    | Tomar decisões com dados    | 💡 Confiança | Dados confiáveis em tempo real
Tarde          | Gerenciar exceções e SLA    | 🤝 Proativo  | Antecipação de problemas
Final do dia   | Relatório gerado automaticamente| 😌 Alívio | Zero esforço manual
```

### 3.5 Benchmark de Mercado

| Critério | UiPath | Automation Anywhere | Pipefy | ServiceNow | **OpsIQ (proposta)** |
|---|---|---|---|---|---|
| Foco | RPA puro | RPA + IA | BPM/Workflow | ITSM/CSM | RPA + Analytics + IA integrado |
| Observabilidade | Básica | Intermediária | Básica | Avançada | **Avançada nativa** |
| Dashboard executivo | Limitado | Limitado | Não | Sim | **Sim (customizável)** |
| Time-to-value | 60-90d | 45-60d | 15-30d | 90-120d | **15-30d (MVP)** |
| Complexidade de impl. | Alta | Alta | Baixa | Muito Alta | **Média (abordagem modular)** |
| Integração API-first | Parcial | Parcial | Sim | Sim | **Sim (arquitetura nativa)** |
| Custo total de propriedade | Alto | Alto | Médio | Muito Alto | **Médio** |

**Oportunidade de mercado identificada:** nenhum player oferecia, naquele contexto, uma solução integrada de RPA + observabilidade nativa + analytics executivo com time-to-value abaixo de 30 dias para operações enterprise de médio porte.

### 3.6 Priorização — Framework RICE

| Iniciativa | Reach | Impact | Confidence | Effort | **Score** |
|---|---|---|---|---|---|
| Automação de conciliação financeira | 9 | 9 | 8 | 6 | **108** |
| Dashboard executivo unificado | 8 | 8 | 9 | 5 | **115** |
| Monitoramento de bots em tempo real | 7 | 9 | 8 | 4 | **126** |
| Integração API com sistemas legados | 6 | 8 | 7 | 8 | **42** |
| Automação de relatórios recorrentes | 7 | 7 | 9 | 3 | **147** |
| Self-healing bots | 4 | 8 | 5 | 9 | **18** |
| Automação de onboarding de colaboradores | 5 | 6 | 7 | 7 | **30** |

**Decisão de priorização:**
MVP focado nos 3 itens de maior score: automação de relatórios, monitoramento em tempo real e dashboard executivo — validando a hipótese de maior impacto com menor esforço.

---

## 4. Definição do Produto

### 4.1 Nome e Proposta de Valor

**OpsIQ — Plataforma de Inteligência Operacional**

> *"Transforme sua operação em dados. Automatize o operacional, amplifique o estratégico."*

OpsIQ é uma plataforma corporativa que combina automação de processos (RPA), observabilidade operacional em tempo real e analytics executivo — permitindo que equipes de Shared Services e backoffice eliminem trabalho manual repetitivo, ganhem visibilidade completa da operação e tomem decisões com dados confiáveis.

### 4.2 Personas

#### Fernanda — Coordenadora Operacional
- **Perfil:** 36 anos · Liderança de equipe de 12 analistas · CSC Financeiro
- **Objetivo:** Garantir SLA e produtividade sem aumentar headcount
- **Dor principal:** Invisibilidade operacional e excesso de trabalho manual
- **Uso do produto:** Dashboard diário · Gestão de filas · Monitoramento de bots
- **JTBD:** *"Quando o volume sobe, preciso que a plataforma absorva o trabalho manual para minha equipe focar em análise."*

#### Ricardo — Gerente de Transformação Digital
- **Perfil:** 41 anos · Responsável por ROI de iniciativas digitais · Responde à Diretoria
- **Objetivo:** Justificar investimentos em automação com dados concretos
- **Dor principal:** Ausência de métricas de impacto em tempo real
- **Uso do produto:** Relatório executivo · Projeção de ROI · Indicadores estratégicos
- **JTBD:** *"Quando apresento ao board, preciso mostrar ROI real, não estimativa."*

#### Juliana — Analista de Processos
- **Perfil:** 29 anos · Especialista em mapeamento e melhoria de processos
- **Objetivo:** Implantar melhorias sem depender de projetos longos
- **Dor principal:** Ciclo longo de implementação de automações
- **Uso do produto:** Cadastro de automações · Mapeamento de fluxos · Monitoramento de execuções
- **JTBD:** *"Quando identifico um gargalo, preciso automatizar rapidamente sem burocratizar."*

### 4.3 MVP — Escopo Inicial

**Critério de MVP:** entregar o menor conjunto funcional que valide as hipóteses H1, H2 e H3 e gere valor real para Fernanda e Ricardo em menos de 30 dias de implementação.

**Escopo do MVP (MoSCoW):**

| Must Have | Should Have | Could Have | Won't Have (v1) |
|---|---|---|---|
| Dashboard executivo unificado | Alertas automáticos de SLA | Relatórios customizáveis | Self-healing bots |
| Monitoramento de bots em tempo real | Histórico de execuções | Integração com sistemas externos | IA preditiva |
| Automação de 3 processos críticos | Gestão de filas operacionais | Mobile app | Marketplace de bots |
| Relatório automático diário | Notificações por canal (email/Teams) | Auditoria avançada | Multi-tenant |
| Log de auditoria básico | Onboarding guiado | — | — |

### 4.4 Roadmap Estratégico

```
ROADMAP OPSIQ — 2025/2026

Q1 2025 ─────────────────────────────────── FOUNDATION
  ✅ Discovery completo
  ✅ MVP definido
  ✅ Infraestrutura base
  ✅ Primeiros 3 bots em produção

Q2 2025 ─────────────────────────────────── MVP LAUNCH
  ▶ Dashboard executivo v1
  ▶ Monitoramento em tempo real
  ▶ Relatórios automáticos
  ▶ Onboarding dos primeiros usuários

Q3 2025 ─────────────────────────────────── GROWTH
  ▶ Expansão para 5 processos automatizados
  ▶ Alertas e notificações inteligentes
  ▶ Integração com ERP e CRM
  ▶ Analytics de ROI por automação

Q4 2025 ─────────────────────────────────── SCALE
  ▶ Módulo de IA para classificação de exceções
  ▶ Process mining básico
  ▶ Expansão para 3 unidades de negócio
  ▶ API-first para integrações externas

Q1-Q2 2026 ──────────────────────────────── INTELLIGENCE
  ▶ Self-healing bots (piloto)
  ▶ Automação preditiva
  ▶ Decision Intelligence
  ▶ Operações autônomas (roadmap futuro)
```

---

## 5. Atuação como PO/PM

### 5.1 Conexão entre Negócio e Tecnologia

Minha atuação central foi atuar como ponte entre a liderança operacional, os stakeholders de negócio e o time de tecnologia, garantindo que cada decisão técnica tivesse justificativa clara de valor para o negócio.

**Práticas adotadas:**
- Tradução de necessidades operacionais em requisitos técnicos implementáveis
- Criação de documentação funcional bilíngue (negócio + tecnologia)
- Mediação de conflitos de prioridade entre áreas com critérios objetivos
- Roadmap atualizado semanalmente e comunicado para todos os stakeholders

### 5.2 Condução de Discovery

- Planejamento e execução de 14 entrevistas em profundidade com usuários e stakeholders
- Condução de sessões de shadowing (observação contextual) para identificar dores não verbalizadas
- Análise temática dos dados qualitativos e extração de padrões recorrentes
- Conversão dos insights em hipóteses testáveis e JTBDs priorizados
- Benchmark competitivo para posicionamento do produto no mercado

### 5.3 Gestão e Priorização de Backlog

O backlog foi gerenciado no Jira com estrutura de Épicos > Stories > Tasks, revisado em cerimônia semanal de backlog refinement e priorizado com RICE Score.

**Estrutura de Épicos:**

```
📦 EPIC 01 — Foundation & Infrastructure
📦 EPIC 02 — Automação de Processos Críticos
📦 EPIC 03 — Dashboard & Observabilidade
📦 EPIC 04 — Analytics e Relatórios
📦 EPIC 05 — Integrações e APIs
📦 EPIC 06 — Expansão e Escala
```

### 5.4 Acompanhamento de Entregas

- Participação ativa em todas as cerimônias Scrum (Planning, Review, Retro, Daily)
- Acompanhamento de velocity e burndown por sprint
- Identificação proativa de riscos e bloqueios técnicos
- Comunicação de progresso para stakeholders em formato executivo semanal
- Decisão de escopo em tempo real durante a sprint quando necessário

### 5.5 Análise de Métricas e Decisões Orientadas a Dados

- Análise semanal do funil de adoção dos primeiros usuários
- Monitoramento de métricas operacionais do produto (taxa de sucesso dos bots, MTTR, horas economizadas)
- Análise de causa raiz para KRs at risk com proposta de ação corretiva
- Tomada de decisão baseada em dados para ajustes de roadmap (pivôs e acelerações)

### 5.6 Gestão de Riscos

| Risco | Probabilidade | Impacto | Mitigação |
|---|---|---|---|
| Resistência cultural à automação | Alta | Alto | Programa de change management + treinamentos |
| Instabilidade de sistemas legados | Média | Alto | Abordagem API-first + camada de fallback |
| Escopo crescente (scope creep) | Alta | Médio | MoSCoW rígido + PO como guardião do MVP |
| Dados históricos desorganizados | Alta | Médio | Fase de mapeamento e limpeza de dados antes da automação |
| Key-person risk no time técnico | Baixa | Alto | Documentação técnica completa de todos os bots |

---

## 6. Estrutura Ágil

### 6.1 Metodologia Adotada

**Scrum com elementos de Continuous Discovery**, operando em sprints de 2 semanas com discovery paralelo e contínuo.

```
CICLO DE ENTREGA — Sprint de 2 Semanas

Semana 1:                        Semana 2:
├── Sprint Planning              ├── Development (continuação)
├── Development inicio           ├── QA e validação
├── Discovery paralelo           ├── Sprint Review com stakeholders
└── Daily Scrum (15min/dia)      ├── Sprint Retrospective
                                 └── Backlog Refinement
```

### 6.2 Cerimônias e Cadência

| Cerimônia | Frequência | Duração | Participantes | Output |
|---|---|---|---|---|
| Sprint Planning | Quinzenal | 2h | Time completo | Sprint backlog comprometido |
| Daily Scrum | Diária | 15min | Time técnico + PO | Bloqueios identificados |
| Sprint Review | Quinzenal | 1h | Time + Stakeholders | Demo + feedback |
| Retrospectiva | Quinzenal | 1h | Time completo | Melhorias de processo |
| Backlog Refinement | Semanal | 1h | PO + Tech Lead | Histórias estimadas |
| Discovery Sync | Semanal | 45min | PO + Pesquisa | Insights do campo |
| Stakeholder Update | Quinzenal | 30min | PO + Liderança | Status executivo |

### 6.3 Gestão do Backlog

**Definição de Ready (DoR):**
- [ ] História tem critérios de aceite claros em Given/When/Then
- [ ] Dependências identificadas e mapeadas
- [ ] Estimativa de esforço definida pelo time (Story Points)
- [ ] Mockup ou especificação funcional disponível
- [ ] Alinhada com OKR do quarter

**Definição de Done (DoD):**
- [ ] Critérios de aceite validados por QA
- [ ] Código revisado e mergeado
- [ ] Documentação técnica atualizada
- [ ] Monitoramento/alerta configurado (quando aplicável)
- [ ] Demo apresentada na Sprint Review

---

## 7. Solução Proposta

### 7.1 Arquitetura Funcional do OpsIQ

```
┌─────────────────────────────────────────────────────────────┐
│                        OpsIQ PLATFORM                        │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────────────┐ │
│  │  AUTOMAÇÃO  │  │  MONITOR.   │  │     ANALYTICS       │ │
│  │   (Bots)    │  │ (Real-time) │  │   (Intelligence)    │ │
│  └──────┬──────┘  └──────┬──────┘  └──────────┬──────────┘ │
│         │                │                     │            │
│  ┌──────┴────────────────┴─────────────────────┴──────────┐ │
│  │              DATA LAYER (Unified Ops Hub)              │ │
│  └──────────────────────────────────────────────────────-─┘ │
│                          │                                   │
│  ┌───────────────────────┴──────────────────────────────┐   │
│  │              INTEGRATIONS (API-first)                │   │
│  │  ERP · CRM · Sistemas legados · Teams · Outlook     │   │
│  └──────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────┘
```

### 7.2 Módulo 1 — Automação de Processos

**Processos automatizados no MVP:**

| Processo | Volume Mensal | Tempo Manual Anterior | Tempo Pós-automação | Redução |
|---|---|---|---|---|
| Conciliação financeira diária | 12.000 lançamentos | 180h/mês | 8h/mês (supervisão) | -96% |
| Geração de relatórios de compliance | 24 relatórios | 48h/mês | 2h/mês | -96% |
| Processamento de notas fiscais | 8.500 NFs | 210h/mês | 12h/mês | -94% |
| Extração e consolidação de dados entre sistemas | Diário | 96h/mês | 4h/mês | -96% |
| Envio de notificações e alertas de SLA | Múltiplos | 36h/mês | 0h/mês | -100% |

**Características dos bots:**
- Logs detalhados de cada execução com rastreabilidade completa
- Retry automático com política configurável (3 tentativas, backoff exponencial)
- Alertas automáticos em canais configuráveis (email, Teams, Slack)
- Rollback automático em caso de erro crítico
- Agendamento flexível (horário, evento, gatilho manual)

### 7.3 Módulo 2 — Dashboard Executivo

**Visões disponíveis:**

```
CAMADA EXECUTIVA (C-Level / Diretoria)
├── ROI total gerado no período
├── Horas operacionais economizadas
├── Economia financeira estimada
├── SLA médio da operação
└── Comparativo mês a mês

CAMADA GERENCIAL (Coordenadores / Gerentes)
├── Status em tempo real por processo
├── Filas e volumes pendentes
├── Taxa de sucesso por bot
├── Incidentes e alertas ativos
└── Projeção de SLA do dia

CAMADA OPERACIONAL (Analistas)
├── Execuções em andamento
├── Erros e exceções pendentes
├── Histórico por processo
├── Logs de auditoria
└── Performance individual de bots
```

### 7.4 Módulo 3 — Analytics e Relatórios Automatizados

- Relatórios automáticos diários, semanais e mensais enviados por email
- Análise de tendências com gráficos de evolução temporal
- Cálculo automático de ROI por automação (custo economizado × horas economizadas)
- Identificação automática de processos candidatos à automação (por frequência e volume)
- Exportação para Excel/PDF com um clique

### 7.5 Fluxos Operacionais — Antes e Depois

**Conciliação Financeira:**

```
ANTES (Manual)                    DEPOIS (OpsIQ)
━━━━━━━━━━━━━━━━━━━━━━━━         ━━━━━━━━━━━━━━━━━━━━━━━━━
Analista extrai do ERP    →       Bot executa extração (auto)
         ↓                                  ↓
Cola em planilha Excel   →       Dados consolidados na plataforma
         ↓                                  ↓
Verifica item a item      →       Reconciliação automática + flag de exceções
         ↓                                  ↓
Supervisor revisa         →       Supervisor revisa apenas exceções
         ↓                                  ↓
Lança no sistema          →       Lançamento automático validado
         ↓                                  ↓
Tempo: 6-8h/dia           →       Tempo: 30min/dia (só exceções)
Taxa de erro: 8%          →       Taxa de erro: 0,3%
```

---

## 8. Dados e Analytics

### 8.1 KPIs por Camada

#### Camada Produto (Adoção e Saúde)

| KPI | Baseline (pré-produto) | Meta MVP | Meta Q4 |
|---|---|---|---|
| Bots ativos em produção | 0 | 5 | 18 |
| Usuários ativos semanais | — | 25 | 80 |
| Taxa de adoção por área | 0% | 40% | 85% |
| Tempo de onboarding (dias) | — | <15 | <7 |
| NPS interno | — | 50 | 70 |

#### Camada Operacional (Eficiência)

| KPI | Baseline | Meta Q2 | Meta Q4 | Resultado Real |
|---|---|---|---|---|
| Horas manuais/mês | 22.000h | 15.000h | 8.000h | **8.400h** |
| Taxa de retrabalho | 18% | 10% | 6% | **5,8%** |
| Taxa de erro operacional | 8% | 3% | 1,5% | **1,2%** |
| SLA médio de atendimento | 72h | 48h | 24h | **26h** |
| Volume processado/mês | 380.000 | 420.000 | 500.000 | **487.000** |

#### Camada Financeira (ROI)

| KPI | Cálculo | Resultado |
|---|---|---|
| Custo operacional pré-produto | 22.000h × R$45/h médio | R$ 990.000/mês |
| Custo operacional pós-produto | 8.400h × R$45/h + licença | R$ 438.000/mês |
| Economia mensal | — | **R$ 552.000/mês** |
| Economia anual projetada | — | **R$ 6,6M/ano** |
| Investimento total (12 meses) | Desenvolvimento + licenças | R$ 1,2M |
| ROI do produto | — | **450%** |
| Payback | — | **2,2 meses** |

#### Camada Confiabilidade (Qualidade)

| KPI | Meta | Resultado |
|---|---|---|
| Taxa de sucesso das execuções | 97% | **98,2%** |
| MTTR (tempo de recuperação) | <2h | **1h 35min** |
| Incidentes críticos/mês | <5 | **2,8 (média)** |
| Uptime da plataforma | 99,5% | **99,7%** |

### 8.2 Framework de Analytics Operacional

```
HIERARQUIA DE MÉTRICAS — OPSIQ

North Star Metric
└── Horas Operacionais Economizadas / Mês

Métricas de Produto (Adoção)
├── DAU/WAU (usuários ativos)
├── Bots ativos vs cadastrados
├── Tempo de primeiro valor (TTFV)
└── Taxa de retenção de uso (D7, D30)

Métricas Operacionais (Impacto)
├── Volume processado por bot
├── Taxa de sucesso por execução
├── SLA cumprido vs contratado
└── Erros e exceções por período

Métricas Financeiras (ROI)
├── Economia gerada por automação
├── Custo evitado (headcount)
└── ROI acumulado
```

### 8.3 Dashboard de OKRs — Check-in Q3 2025

| OKR | KR | Meta | Realizado | Status |
|---|---|---|---|---|
| OKR 1 | Horas manuais de 22k → 8k | 8.000h | 8.400h | 🟡 At Risk |
| OKR 1 | Retrabalho -50% | -50% | -67% | 🟢 On Track |
| OKR 1 | Erros manuais -70% | -70% | -85% | 🟢 On Track |
| OKR 2 | Dashboard para 100% dos gestores | 100% | 100% | 🟢 On Track |
| OKR 2 | Relatórios em <15min | <15min | 8min | 🟢 On Track |
| OKR 3 | SLA de 72h → 24h | 24h | 26h | 🟡 At Risk |
| OKR 3 | NPS interno 70+ | 70 | 68 | 🟡 At Risk |
| OKR 3 | Incidentes críticos -65% | -65% | -73% | 🟢 On Track |

**Diagnóstico KRs At Risk:**
- **KR 1.1 (horas):** Integração com sistema jurídico atrasou 3 semanas, reduzindo o escopo de automações planejadas. Ação: acelerar integração na sprint atual, meta revisada para 8.000h no Q4.
- **KR 3.1 (SLA 24h):** Processos de compliance têm fluxo de aprovação manual obrigatório por regulação. Ação: automatizar notificação e pré-preenchimento para reduzir o tempo humano no fluxo.
- **KR 3.3 (NPS 70):** Onboarding inicial gerou fricção. Ação: redesign do fluxo de primeiro acesso com tutorial guiado na sprint seguinte.

---

## 9. Resultados Alcançados

### 9.1 Resultados Operacionais (12 meses)

| Indicador | Antes | Depois | Variação |
|---|---|---|---|
| Horas manuais/mês | 22.000h | 8.400h | **-62%** |
| Taxa de retrabalho | 18% | 5,8% | **-68%** |
| Erros operacionais | 8% | 1,2% | **-85%** |
| SLA médio | 72h | 26h | **-64%** |
| Volume processado/mês | 380.000 | 487.000 | **+28%** |
| Relatórios manuais eliminados | 0 | 87 relatórios/mês | **100% automatizados** |
| Multas regulatórias | R$ 2,4M/ano | R$ 320k/ano | **-87%** |

### 9.2 Resultados Financeiros

```
IMPACTO FINANCEIRO ACUMULADO (12 MESES)

Economia operacional:        R$ 6.624.000
Redução de multas:           R$  2.080.000
Total de valor gerado:       R$ 8.704.000

Investimento total:          R$ 1.200.000

ROI:                         625%
Payback:                     2,2 meses
```

### 9.3 Resultados de Produto (Adoção)

- **Usuários ativos:** 94 (meta: 80)
- **Bots ativos em produção:** 21 (meta: 18)
- **NPS interno:** 68 (meta: 70 — evolução de 0 para 68 em 12 meses)
- **Áreas cobertas:** 4 de 5 unidades de negócio
- **Processos automatizados:** 21 processos críticos
- **Taxa de adoção:** 91% dos usuários cadastrados utilizam semanalmente

### 9.4 Resultados de Qualidade

- **Taxa de sucesso das execuções:** 98,2% (meta: 97%)
- **MTTR:** 1h 35min (meta: <2h)
- **Uptime:** 99,7%
- **Incidentes críticos/mês:** média de 2,8 (meta: <5)

---

## 10. Lições Aprendidas

### 10.1 Decisões Difíceis e Trade-offs

**Trade-off 1: Velocidade vs. Perfeição no MVP**
Optamos por lançar o dashboard executivo com funcionalidades limitadas em 6 semanas em vez de esperar 12 semanas por uma versão mais completa. Isso gerou atrito inicial com alguns gestores, mas acelerou o ciclo de feedback e resultou em uma versão melhor no final.

**Trade-off 2: Profundidade vs. Abrangência**
Decidimos automatizar 5 processos de um segmento com excelência em vez de automatizar 12 processos superficialmente. O ganho de confiança da operação foi determinante para a expansão posterior.

**Trade-off 3: Automação vs. Revisão de Processo**
Descobrimos durante o discovery que 3 processos candidatos à automação tinham problemas estruturais. Pausamos a automação para revisar o processo antes — decisão impopular com stakeholders ansiosos, mas que evitou automatizar ineficiências.

### 10.2 Desafios Encontrados

- **Resistência cultural:** 30% dos analistas temiam perda de emprego. Resolvido com comunicação estruturada e evidências de que a automação liberava para trabalho de maior valor.
- **Qualidade de dados legados:** dados históricos em planilhas inconsistentes dificultaram a fase de integração. Exigiu sprint extra de limpeza e mapeamento.
- **Scope creep:** stakeholders queriam constantemente adicionar funcionalidades ao MVP. Criamos um processo formal de "Feature Request" com análise de impacto para cada pedido.
- **Governança de bots:** sem um framework claro, cada desenvolvedor criava bots de forma diferente. Implementamos um "Bot Design System" — padrões documentados de desenvolvimento.

### 10.3 O Que Faria Diferente

- Envolver o time de compliance desde o discovery (identificamos restrições regulatórias tarde demais)
- Criar programa de embaixadores internos antes do lançamento (não durante)
- Investir mais cedo em documentação de usuário final (reduz chamados e aumenta adoção)
- Mapear key-person risk antes da fase de desenvolvimento

### 10.4 Próximos Passos do Produto

**Q1 2026:**
- Expansão para 5ª unidade de negócio (Seguros)
- Módulo de IA para classificação automática de exceções
- Process mining básico integrado ao dashboard

**Q2 2026:**
- Self-healing bots (piloto com 3 processos críticos)
- Automação preditiva de SLA
- API marketplace para integrações externas

**Visão de longo prazo:**
- OpsIQ como plataforma de Hyperautomation completa
- Decision Intelligence integrada
- Operações autônomas com supervisão humana de exceções

---

## 11. Artefatos de Produto

### 11.1 User Stories — Exemplos

---

**US-01 — Dashboard Executivo**

```
Como Gerente de Transformação Digital,
Quero visualizar um dashboard unificado com os principais indicadores operacionais,
Para que eu possa acompanhar o desempenho da operação em tempo real sem depender de relatórios manuais.

Critérios de Aceite:

  GIVEN que estou logado na plataforma OpsIQ como Gestor
  WHEN acesso a tela de Dashboard Executivo
  THEN devo visualizar: ROI total do período, horas economizadas, bots ativos, SLA médio e taxa de sucesso das execuções

  GIVEN que as métricas foram atualizadas
  WHEN passo 15 minutos na mesma tela
  THEN o dashboard atualiza automaticamente sem necessidade de recarregar

  GIVEN que um indicador está abaixo da meta configurada
  WHEN visualizo o dashboard
  THEN o indicador é exibido com destaque visual (vermelho/amarelo) e um ícone de alerta

Story Points: 8
Épico: EPIC 03 — Dashboard & Observabilidade
Prioridade: Must Have (MVP)
```

---

**US-02 — Monitoramento de Bot em Tempo Real**

```
Como Coordenadora Operacional,
Quero visualizar o status de execução dos bots em tempo real,
Para que eu possa identificar e agir em falhas antes que impactem o SLA do cliente interno.

Critérios de Aceite:

  GIVEN que um bot está em execução
  WHEN acesso a tela de monitoramento
  THEN visualizo: status (em execução/pausado/erro/concluído), % de progresso, início, duração estimada e etapa atual

  GIVEN que um bot entra em estado de erro
  WHEN o erro é detectado
  THEN recebo notificação via Teams em até 2 minutos com: nome do bot, erro identificado e link direto para o log

  GIVEN que quero ver o histórico de uma execução
  WHEN clico em qualquer execução passada
  THEN visualizo o log completo com: cada etapa executada, timestamp, status e dados processados

Story Points: 13
Épico: EPIC 03 — Dashboard & Observabilidade
Prioridade: Must Have (MVP)
```

---

**US-03 — Relatório Automático Diário**

```
Como Analista de Processos,
Quero receber automaticamente um relatório diário com o resumo das automações executadas,
Para que eu não precise consolidar manualmente as informações de cada bot ao final do dia.

Critérios de Aceite:

  GIVEN que um dia de operação foi concluído
  WHEN são 18h do dia útil
  THEN o sistema envia automaticamente o relatório diário para os destinatários configurados

  GIVEN que o relatório foi gerado
  WHEN o recebo por email
  THEN ele contém: total de execuções, taxa de sucesso, horas economizadas, exceções pendentes e SLA do dia

  GIVEN que prefiro receber apenas em dias com anomalias
  WHEN configuro o filtro "enviar apenas com alertas"
  THEN o relatório diário é suprimido em dias sem exceções ou alertas

Story Points: 5
Épico: EPIC 04 — Analytics e Relatórios
Prioridade: Must Have (MVP)
```

---

### 11.2 Backlog Simplificado — Sprint 3

| ID | História | Épico | Pontos | Prioridade | Status |
|---|---|---|---|---|---|
| US-01 | Dashboard Executivo | Observabilidade | 8 | Must Have | ✅ Done |
| US-02 | Monitoramento em Tempo Real | Observabilidade | 13 | Must Have | ✅ Done |
| US-03 | Relatório Automático Diário | Analytics | 5 | Must Have | ✅ Done |
| US-04 | Alerta de Falha via Teams | Observabilidade | 3 | Must Have | ✅ Done |
| US-05 | Log de Auditoria por Execução | Automação | 5 | Must Have | 🔄 In Progress |
| US-06 | Filtro de Dashboard por Período | Analytics | 3 | Should Have | 📋 To Do |
| US-07 | Exportação de Relatório em PDF | Analytics | 2 | Should Have | 📋 To Do |
| US-08 | Onboarding Guiado (primeiro acesso) | Produto | 8 | Should Have | 📋 To Do |

**Velocity da Sprint:** 34 pontos comprometidos / 29 entregues
**Capacidade disponível:** 38 pontos
**Bloqueio identificado:** integração com sistema ERP legado gerou atraso de 3 dias na US-05

---

## Sobre Este Projeto

Este case foi desenvolvido como artefato de portfólio profissional para demonstrar competências em Product Discovery, Product Management, estratégia de produto, análise de dados e geração de valor em contextos enterprise. O projeto, a empresa e os dados são fictícios, construídos com base em padrões e boas práticas reais de mercado.

---

**Camila Seródio de Melo**
Product Owner / Product Manager em formação · Analista de Processos & Negócios
[LinkedIn](https://www.linkedin.com/in/camilaserodio/) · Recife, PE · Brasil

---

*"Produto bom resolve problema real. Não apenas entrega funcionalidade."*
