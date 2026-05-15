# Output Templates — Executive Planning Orchestrator v2.0.0

Reference file: lido em qualquer modo para formatar o entregável final.

---

## Mode A — Express Brief

**Audiência:** Self / decisão individual
**RIDs contribuintes:** 000, 050, 100, 101, 102, 301, 310, 411, 999
**Tamanho alvo:** 1 página / ~300 palavras

### Seção 1 — Cartão do Problema
| Campo | Conteúdo |
|---|---|
| Ator | [quem enfrenta o problema] |
| Situação | [contexto em 1 frase] |
| Restrição | [limitação principal] |
| Resultado Desejado | [o que sucesso parece] |
| Horizonte | [prazo] |
| Domínio Cynefin | [Óbvio / Complicado / Complexo / Caótico] |

### Seção 2 — Top 3 Prioridades (GUT)
| # | Problema/Ação | G | U | T | Score | Pareto |
|---|---|---|---|---|---|---|
| 1 | | | | | | |
| 2 | | | | | | |
| 3 | | | | | | |

### Seção 3 — Capacidade Real (RID-310)
| Workstream | Horas Brutas/sem | Buffer % | Horas Líquidas | Carga Planejada | Saldo | Status |
|---|---|---|---|---|---|---|
| | | 20% | | | | |

### Seção 4 — Sprint Imediato (RID-411)
**Próximas 24–48h:**
| Ação | Bloco de Tempo | Duração | Resultado Esperado |
|---|---|---|---|
| | | | |

**Esta semana:**
| Sprint # | Objetivo | Ações | Critério de Done |
|---|---|---|---|
| | | | |

### Seção 5 — Próxima Ação Imediata
> **[1 ação concreta, owner, deadline]**

---

## Mode B — Standard Strategic Brief

**Audiência:** Self + pequena equipe (2–5)
**RIDs contribuintes:** todos até RID-403
**Tamanho alvo:** 2–4 páginas

### Seção 1 — Cartão do Problema (igual Mode A)
### Seção 2 — SCQA Narrative
| Elemento | Conteúdo |
|---|---|
| Situação | |
| Complicação | |
| Questão | |
| Resposta (hipótese) | |

### Seção 3 — PESTEL Snapshot
| Fator | Tendência | Impacto | Horizonte | Certeza |
|---|---|---|---|---|
| Político | | | | |
| Econômico | | | | |
| Social | | | | |
| Tecnológico | | | | |
| Ambiental | | | | |
| Legal | | | | |

### Seção 4 — SWOT + Estratégias Cruzadas
| | Forças | Fraquezas |
|---|---|---|
| **Oportunidades** | SO: | WO: |
| **Ameaças** | ST: | WT: |

### Seção 5 — Restrição Vinculante (TOC)
| Restrição | Localização | Tipo | Impacto no Throughput |
|---|---|---|---|
| | | | |

### Seção 6 — Prioridades GUT + Pareto
(igual Mode A, expandido para top 5–7)

### Seção 7 — Capacity Planning (RID-310)
(igual Mode A, expandido por workstream)

### Seção 8 — 5W2H por Ação Prioritária
| O quê | Por quê | Quem | Quando | Onde | Como | Quanto |
|---|---|---|---|---|---|---|
| | | | | | | |

### Seção 9 — Sprint + Horizonte Mensal (RID-411)
**Diário (próx 48h):** tabela de ações
**Semanal (sprint):** objetivo + ações + critério de done
**Mensal:** meta + milestones + gate de revisão
| Mês | Meta | Milestones | Capacidade Alocada | Gate |
|---|---|---|---|---|
| | | | | |

### Seção 10 — OKR Draft
| Objetivo | Key Result 1 | Key Result 2 | Key Result 3 |
|---|---|---|---|
| | | | |

---

## Mode C — Deep Analysis Report

**Audiência:** Equipe / stakeholders (6–20)
**RIDs contribuintes:** todos até RID-502
**Tamanho alvo:** 6–12 páginas

Inclui todas as seções do Mode B, mais:

### Seção adicional — Porter 5 Forces
| Força | Intensidade (1–5) | Drivers Principais | Implicação Estratégica |
|---|---|---|---|
| Rivalidade | | | |
| Novos Entrantes | | | |
| Substitutos | | | |
| Poder Fornecedores | | | |
| Poder Compradores | | | |

### Seção adicional — McKinsey 7S
| Elemento | Estado Atual | Estado Alvo | Gap | Prioridade |
|---|---|---|---|---|
| Strategy | | | | |
| Structure | | | | |
| Systems | | | | |
| Staff | | | | |
| Skills | | | | |
| Style | | | | |
| Shared Values | | | | |

### Seção adicional — Mapa de Feedback Loops Ativos
| Loop | Source | Gatilho | Target | Tipo | Resolvido? |
|---|---|---|---|---|---|
| | | | | | |

---

## Mode D — Full Audit Package

**Audiência:** Executivos / 20+ stakeholders / externos
**RIDs contribuintes:** todos os 19 RIDs
**Tamanho alvo:** 15–30 páginas + reference files

Inclui todas as seções de Mode C, mais:
- BSC completo (4 perspectivas)
- Mapa completo de 9 feedback loops (de interdependency-map.md)
- Decision log (de decision-log.md)
- Auditoria de evidências por framework (de frameworks-extended.md)
- Plano de revisão e replanning triggers

### BSC — Balanced Scorecard
| Perspectiva | Objetivo | KPI | Meta | Atual | Status |
|---|---|---|---|---|---|
| Financeiro | | | | | |
| Cliente | | | | | |
| Processo Interno | | | | | |
| Aprendizado | | | | | |

---

## Schemas Rápidos por RID

| RID | Output Schema (colunas) |
|---|---|
| RID-050 | Domínio \| Evidência \| Implicação de Método |
| RID-100 | Ator \| Situação \| Restrição \| Resultado Desejado \| Horizonte |
| RID-101 | Componente \| Sub-componente \| Relacionado com \| Lacuna? |
| RID-102 | Situação \| Complicação \| Questão \| Resposta |
| RID-103 | Premissa \| Origem \| Válida? \| Base por Primeiros Princípios |
| RID-104 | Ator \| Situação \| Job \| Métrica de Sucesso \| Modo de Falha |
| RID-202 | Fator \| Tendência \| Impacto \| Horizonte \| Certeza |
| RID-203 | Força \| Intensidade \| Drivers \| Implicação |
| RID-201 | Quadrante \| Item \| Estratégias Cruzadas |
| RID-204 | Elemento 7S \| Atual \| Alvo \| Gap \| Prioridade |
| RID-252 | Restrição \| Localização \| Tipo \| Throughput Impact |
| RID-301 | Problema \| G \| U \| T \| Score \| Banda Pareto |
| RID-310 | Workstream \| Horas Brutas \| Buffer% \| Líquidas \| Carga \| Saldo \| Status |
| RID-401 | O quê \| Por quê \| Quem \| Quando \| Onde \| Como \| Quanto |
| RID-411 | Horizonte \| Ação \| Owner \| Deadline \| Critério Done \| Capacidade |
| RID-402 | Plan \| Do \| Check \| Act \| Ciclo \| KR Âncora |
| RID-403 | Observe \| Orient \| Decide \| Act \| Velocidade \| Contexto |
| RID-501 | Objetivo \| KR1 \| KR2 \| KR3 \| Responsável \| Prazo |
| RID-502 | Perspectiva \| Objetivo \| KPI \| Meta \| Atual \| Status |

---

## Regras de Consistência Cross-Mode

1. RID-310 (Capacity) sempre aparece antes de qualquer tabela de ações
2. RID-411 (Sprint) sempre presente — mínimo horizonte diário
3. Status de capacidade usa marcadores padrão: ✓ Viável / ⚠ Risco / ✗ Inviável
4. Toda ação sem owner explícito recebe tag [OWNER INDEFINIDO — bloquear]
5. Todo milestone sem data recebe tag [DATA INDEFINIDA — verificar]
6. Early-exit declarado explicitamente no output quando ativado
