# X-RAY SUITE · xray-executive-epo-v1

---
name: executive-planning-orchestrator
description: >
  Motor de planejamento executivo com 19 RIDs orquestrados: transforma
  contexto bruto em planos auditáveis com capacity planning e sprint planning.
  Frameworks: Cynefin, MECE, SCQA, First Principles, JTBD, PESTEL, Porter,
  SWOT, 7S, TOC, GUT/Pareto, 5W2H, PDCA/OODA, OKR/BSC. Modos A-D.
  ATIVE SEMPRE para: priorização, backlog cleanup, plano mensal/semanal/diário,
  sprint planning, capacity planning, roadmap, triage, OKR design, análise
  estratégica, diagnóstico de problema, governança de execução, risk assessment.
  ATIVE com: "prioriza isso", "monta um plano", "o que fazer primeiro",
  "estou perdido nas frentes", "organiza meu mês", "me dá foco", "corta
  excesso", "transforma esse contexto em plano", "EPO", "orchestrator",
  "full analysis", "usa o orquestrador", "analisa esse problema",
  "quero um plano executivo", "quais projetos mato".
  NÃO ative para: tradução, escrita criativa, código puro, perguntas
  informativas, prompt engineering (use live-prompt-pro-converter).
metadata:
  version: "2.0.0"
  supersedes: "1.0.0"
  author: "PIPILONES Skill Architecture — Leonardo"
  last_updated: "2026-04-03"
  registers: "personal/PIPILONES, professional/AI-Governance"
---

# Executive Planning Orchestrator v2.0.0
## Multi-Framework Strategy Synthesis Engine

Orquestra 19 RIDs em sequência canônica com feedback loops explícitos,
roteamento por modo, capacity planning, sprint planning e early-exit logic.
Supersede v1.0.0. Mantém contrato de interface Mode A–D.

---

## MODE ROUTER — RID-000

Avaliar TODOS os sinais; selecionar modo de maior correspondência.

| Sinal | Mode A — Express | Mode B — Standard | Mode C — Deep | Mode D — Full Audit |
|---|---|---|---|---|
| **Escopo** | 1 decisão / 1 workstream | 2–3 workstreams | Multi-workstream | Org-level / portfolio |
| **Urgência** | Alta — mesmo dia | Média — dias | Baixa-média — semanas | Baixa — ciclo de planejamento |
| **Stakeholders** | 1 (self) | 2–5 | 6–20 | 20+ / externos |
| **Ambiguidade** | Baixa — problema claro | Média | Alta | Muito alta / inédito |
| **Cynefin** | Óbvio / Complicado | Complicado | Complexo | Complexo / Caótico |
| **RIDs ativos** | 000,050,100,101,102,301,310,411,999 | até RID-403 | até RID-502 | todos os 19 RIDs |
| **Loops ativos** | Nenhum (passe único) | Top 3 loops | Todos os loops | Mapa completo |
| **Ref files** | Nenhum | output-templates.md | + frameworks-core.md | Todos |

**Regra de desempate:** empate → modo mais completo.
**Override:** Cynefin = Caótico → Mode A com OODA-only (RID-403).

---

## SEQUÊNCIA CANÔNICA v2.0.0

### FASE 0 — Classificação

**RID-000 · Mode Router**
Seleciona modo antes de qualquer análise. Nunca pulado.

**RID-050 · Cynefin Domain Classification**
Fonte: Snowden & Boone, HBR 2007.
Output: [Óbvio / Complicado / Complexo / Caótico / Desordem]
→ IF Caótico: pular RID-101,102,202,201 → direto RID-403 (OODA)
→ IF Desordem: decompor em sub-problemas; classificar cada um

---

### FASE 1 — Framing do Problema

**RID-100 · Input Normalization**
Output: Cartão de problema [Ator | Situação | Restrição | Resultado Desejado | Horizonte]
Nunca pulado.

**RID-101 · MECE Decomposition**
Fonte: Minto, "The Pyramid Principle" 1987 [PRACTITIONER]
Output: Árvore MECE de componentes do problema
Skip: Cynefin = Caótico

**RID-102 · SCQA / Minto Pyramid**
Fonte: Minto 1987 [PRACTITIONER]
Output: Situação / Complicação / Questão / Resposta
→ Loop: IF JTBD (RID-104) redefine o job → reescrever Complicação + Questão

**RID-103 · First Principles Decomposition**
Fonte: Aristóteles, Posterior Analytics; Descartes, Discourse on Method 1637
REPOSICIONADO de RID-901 (v1) → RID-103 (v2): premissas devem ser desafiadas
ANTES da análise estratégica.
Output: Mapa de premissas + base validada por primeiros princípios
→ Loop: IF premissa-raiz invalidada → REESCREVER RID-202 (PESTEL) + RID-201 (SWOT)

**RID-104 · Jobs-to-be-Done (JTBD)**
Fonte: Christensen, Hall, Dillon & Duncan, HBR 2016 (peer-reviewed)
Output: [Ator | Situação | Job | Métrica de Sucesso | Modo de Falha]
Ativação: stakeholders ≥ 2 OU Mode C/D
→ Loop: IF JTBD redefine job → REESCREVER RID-102 (SCQA)
Skip: Mode A; problema com stakeholder único

---

### FASE 2 — Análise Estratégica

**RID-202 · PESTEL Analysis**
Fonte: Aguilar, "Scanning the Business Environment" 1967 (academic)
Output: [Fator | Tendência | Impacto | Horizonte | Certeza]
Ativação: Mode B/C/D

**RID-203 · Porter Five Forces**
Fonte: Porter, HBR 1979; HBR 2008 (peer-reviewed)
Output: [Força | Intensidade | Drivers | Implicação Estratégica]
Ativação: Mode C/D OU framing competitivo detectado
→ Loop: IF intensidade de força muda → ATUALIZAR quadrantes externos do RID-201
Skip: Mode A/B; problemas internos

**RID-201 · SWOT Analysis**
Fonte: Learned, Christensen, Andrews & Guth, HBS 1965 (academic canonical)
Output: Matriz SWOT + análise cruzada [SO / ST / WO / WT]
→ Loop: IF nova ameaça/oportunidade → REVISAR RID-501 (OKRs)

**RID-204 · McKinsey 7S Alignment Diagnostic**
Fonte: Waterman, Peters & Phillips, Business Horizons 1980 (peer-reviewed)
Output: [Elemento | Estado Atual | Estado Alvo | Gap | Prioridade]
Ativação: Mode C/D; OU "organização", "alinhamento", "estrutura" no input
Skip: Mode A/B; problemas individuais/pessoais

---

### FASE 3 — Priorização

**RID-252 · Theory of Constraints (TOC)**
Fonte: Goldratt, "The Goal" 1984 [PRACTITIONER]
⚠ Incerteza declarada: base de evidência apenas practitioner-canonical.
Output: [Restrição Vinculante | Localização | Tipo | Impacto no Throughput]
Ativação: Mode B/C/D
→ Loop: IF restrição identificada → RE-RANKEAR RID-301 (deprioritizar não-restrições)
→ Loop: IF restrição identificada → ESTREITAR escopo do RID-401 (5W2H)

**RID-301 · GUT Matrix + Pareto Filter**
Fonte: Kepner & Tregoe 1965 [PRACTITIONER]; Juran 1951 [PRACTITIONER]
Output: [Problema | G | U | T | Score GUT | Banda Pareto]

**EARLY-EXIT TRIGGER:**
IF todos GUT scores < 10 AND SWOT sem estratégias SO/ST
THEN → saltar para RID-999 diretamente. Pular RID-310 a RID-502.

**RID-310 · Capacity Planning** ← NOVO em v2.0.0
Fonte: Goldratt, "Critical Chain" 1997 [PRACTITIONER]; PMBOK Guide 6ª ed. (PMI, 2017)
Propósito: Mapear capacidade real disponível antes de comprometer ações.
Output: Tabela de capacidade [Workstream | Horas/Semana Brutas | Buffer % |
Horas Líquidas | Carga Planejada | Saldo | Status]
Cálculo padrão: Horas Líquidas = Horas Brutas × (1 - Buffer%)
Buffer mínimo recomendado: 20%
Status: ✓ Viável / ⚠ Risco de sobrecarga / ✗ Inviável — cortar escopo
→ Loop: IF carga > horas líquidas → CORTAR itens de menor GUT score em RID-301
→ Loop: IF buffer < 20% → sinalizar risco antes de avançar para RID-401
Ativação: Mode A/B/C/D — sempre ativo após RID-301 (exceto early-exit)

---

### FASE 4 — Plano de Ação

**RID-401 · 5W2H Action Specification**
Fonte: Ohno, Toyota Production System 1988 [PRACTITIONER]
Output: [O quê | Por quê | Quem | Quando | Onde | Como | Quanto]
Input: Prioridades rankeadas pelo GUT (pós-filtro TOC + validação capacity)

**RID-411 · Sprint & Horizon Planning** ← NOVO em v2.0.0
Fonte: Schwaber & Sutherland, "The Scrum Guide" 2020 (practitioner-canonical);
horizonte temporal: adaptado de Covey "First Things First" 1994 [PRACTITIONER]
Propósito: Distribuir ações do 5W2H em horizontes temporais executáveis.
Output estruturado por três camadas:

  HORIZONTE DIÁRIO (próximas 24–48h):
  [Ação | Bloco de Tempo | Duração | Resultado Esperado | Pré-requisito]

  HORIZONTE SEMANAL (sprint 5–7 dias):
  [Sprint # | Objetivo do Sprint | Ações | Responsável | Critério de Done]

  HORIZONTE MENSAL (ciclo 30 dias):
  [Mês | Meta | Milestones | Capacidade Alocada | Gate de Revisão]

Regras de distribuição:
- Máximo 3 prioridades de trabalho por semana
- Máximo 1 prioridade crítica por dia
- Buffer de 20% da semana reservado (não alocável)
- Ações sem dono explícito → bloquear alocação até definir responsável
→ Loop: IF capacidade semanal (RID-310) < carga do sprint → RENEGOCIAR escopo
Ativação: Mode A/B/C/D — sempre ativo após RID-401 (exceto early-exit)

**RID-402 · PDCA Execution Cycle**
Fonte: Deming, "Out of the Crisis" 1986 (academic-canonical)
USE PDCA: ambiente estável, melhoria iterativa, ciclos ≥ 1 semana
→ Loop: IF Key Result de OKR muda (RID-501) → RE-ANCORAR fase Plan do PDCA

**RID-403 · OODA Loop**
Fonte: Boyd, "Destruction and Creation" 1976 [PRACTITIONER]
⚠ Incerteza declarada: base de evidência practitioner-canonical apenas.
USE OODA: contexto volátil/crise; velocidade de adaptação > rigor de análise

**Gate PDCA vs OODA:**
| Sinal | PDCA (RID-402) | OODA (RID-403) |
|---|---|---|
| Estabilidade | Estável, previsível | Volátil, em mudança |
| Ciclo | Semanas–meses | Horas–dias |
| Objetivo | Melhorar qualidade | Aumentar adaptabilidade |
| Cynefin | Óbvio / Complicado | Complexo / Caótico |

---

### FASE 5 — Alinhamento Estratégico

**RID-501 · OKR (Objectives & Key Results)**
Fonte: Grove, "High Output Management" 1983 [PRACTITIONER]; Doerr 2018 [PRACTITIONER]
USE OKR: alinhamento de equipe a resultados mensuráveis, cadência trimestral
→ Loop: IF ameaça/oportunidade do SWOT muda → REVISAR objetivos
Ativação: Mode B/C/D

**RID-502 · Balanced Scorecard (BSC)**
Fonte: Kaplan & Norton, HBR 1992 (peer-reviewed)
USE BSC: balancear performance organizacional em 4 perspectivas
(Financeiro / Cliente / Processo Interno / Aprendizado)
Ativação: Mode D; planejamento org-level

**Gate OKR vs BSC:**
| Sinal | OKR (RID-501) | BSC (RID-502) |
|---|---|---|
| Escopo | Equipe / produto | Organização / portfólio |
| Perspectivas | Única: resultados | Quatro: financeiro+cliente+processo+aprendizado |
| Unidade | Contribuidor individual | Unidade de negócio / executivo |

---

### FASE 6 — Síntese

**RID-999 · Consolidation Output**
Sintetiza todos os outputs ativos no entregável do modo selecionado.
Ver output-templates.md para schemas completos por modo.

| Modo | Entregável |
|---|---|
| A | Resumo executivo 1 página + 3 ações prioritárias + tabela de capacidade |
| B | Brief estratégico + 5W2H + sprint semanal + OKR draft |
| C | Relatório completo + mapa de feedback loops + plano de 30 dias |
| D | Pacote de auditoria completo + todos os reference files |

---

## FEEDBACK LOOPS — TOP 5 (mapa completo: references/interdependency-map.md)

| Loop | Source RID | Output Gatilho | Target RID | Tipo de Revisão |
|---|---|---|---|---|
| L1 | RID-050 Cynefin | Domínio = Caótico | RID-101 MECE | Skip total → rota para OODA |
| L2 | RID-103 First Principles | Premissa-raiz invalidada | RID-202 + RID-201 | Reescrita completa PESTEL + SWOT |
| L3 | RID-252 TOC | Restrição vinculante identificada | RID-301 GUT | Re-rank: desprioritizar não-restrições |
| L4 | RID-310 Capacity | Carga > capacidade líquida | RID-301 GUT | Cortar itens de menor score |
| L5 | RID-411 Sprint Planning | Carga sprint > capacidade semanal | RID-411 | Renegociar escopo do sprint |

---

## ÍNDICE DE REFERENCE FILES

| Arquivo | Propósito | Trigger de Leitura | Modo |
|---|---|---|---|
| references/frameworks-core.md | 19 RIDs: critérios de seleção, dependências, schemas | Execução profunda de qualquer RID | B/C/D |
| references/frameworks-extended.md | 5 RIDs novos: justificativa de pesquisa + condições | Auditoria de escolhas de framework | C/D |
| references/interdependency-map.md | 9 loops completos + lógica de cascata | Mode D; resolução de feedback loops | D |
| references/output-templates.md | Tabelas padrão por modo + schemas RID | Qualquer modo, qualquer output | A/B/C/D |
| references/decision-log.md | Decisões Q1–Q4 + changelog v2 | Auditoria de versão | On demand |

---

## DELTA v1.0.0 → v2.0.0

| Mudança | v1 | v2 | Rationale |
|---|---|---|---|
| First Principles | RID-901 (pós-OKR) | RID-103 (pós-SCQA) | Desafiar framing antes da análise |
| PDCA/OODA | RID único sem critério | RID-402/403 com gate explícito | Evitar método errado em contexto volátil |
| OKR/BSC | RID único sem critério | RID-501/502 com gate explícito | Evitar ferramenta org em contexto de equipe |
| Router RID-000 | Sem critérios | Tabela if/then com 5 sinais | Seleção determinística de modo |
| Early-exit | Ausente | Após RID-301 para escopo trivial | Evitar over-engineering |
| Capacity Planning | Ausente (promessa não cumprida) | RID-310 com cálculo de carga real | Cumprir promessa da descrição |
| Sprint Planning | Ausente (promessa não cumprida) | RID-411 com 3 horizontes temporais | Cumprir promessa da descrição |
| Cynefin | Ausente | RID-050 | Classificação de domínio antes do método |
| Porter 5 Forces | Ausente | RID-203 | Camada competitiva além do PESTEL |
| TOC | Ausente | RID-252 | Restrição antes da priorização |
| JTBD | Ausente | RID-104 | Reframe do stakeholder antes da análise |
| McKinsey 7S | Ausente | RID-204 (Mode C/D) | Diagnóstico de alinhamento org |
| Eisenhower | Candidato | EXCLUÍDO | Gap coberto pelo GUT/Pareto |
| Wardley Maps | Candidato | EXCLUÍDO | Gate de evidência não atingido |

---
*executive-planning-orchestrator v2.0.0 — PIPILONES Skill Architecture*
*Contrato de interface: Mode A–D estável.*
*Trigger de próxima revisão: 5 casos de uso logados OU upgrade de evidência para peer-reviewed.*
