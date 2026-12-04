---
execution: inline
agent: supervisor
inputFile: squads/midia/output/executor-log.md
outputFile: squads/midia/output/executive-report.md
---

# Step 07: Relatório Executivo

## Context Loading

Load these files before executing:
- `squads/midia/output/executor-log.md` — execuções do step 06
- `squads/midia/output/head-decisions.md` — decisões do Head
- `squads/midia/output/supervisor-routing.md` — bloqueios e devoluções
- `squads/midia/output/guardian-daily.md` — pacing da agência e riscos
- `squads/midia/output/analyst-diagnosis.md` — riscos e oportunidades
- `squads/midia/pipeline/data/output-examples.md` — Exemplo 1 (formato do relatório)
- `squads/midia/pipeline/data/quality-criteria.md` — critérios do Media Supervisor
- `squads/midia/agents/supervisor/tasks/executive-report.md` — tarefa executada neste step
- FullDash MCP: `otimizacoes` (from = hoje) para conferir os registros

## Instructions

### Process
1. Conferir execuções × registros: cada linha "executada" do log tem um registro em `otimizacoes(from = hoje)`. Faltou → item de risco e correção imediata.
2. Executar a tarefa `executive-report.md` com o modo do dia (seg revisão estratégica, qua acompanhamento, sex fechamento, outros dias diário).
3. Listar como "Decisões pendentes" os itens com revisão pedida e as próximas avaliações agendadas.
4. Atualizar `squads/midia/_memory/approvals-log.md` (decisões e execuções) e `squads/midia/_memory/backlog.md` (rejeitados/adiados com motivo).
5. Validar com `quality-criteria.md` (uma tela, sem vagos, tudo com número).

## Output Format

The output MUST follow this exact structure:
```
# Relatório Executivo de Mídia — AAAA-MM-DD (<modo do dia>)
Sync FullDash: ... · Clientes ativos com plano: X de Y
## Decisões pendentes (≤ 5)
## Riscos (≤ 5)
## Executado hoje (com registro no FullDash)
## Pacing da agência
## <Plano da semana | Acompanhamento | Fechamento + aprendizados>
## Pendências do squad (dono · próximo passo · data)
```

## Output Example

```
# Relatório Executivo de Mídia — 2026-12-08 (segunda · revisão estratégica)
Sync FullDash: 2026-12-08 09:12 · Clientes ativos com plano: 6 de 8

## Decisões pendentes (1)
1. Mapho · Meta — "Leads – Implante Frio": você pediu teste de nova oferta antes de pausar.
   Estela traz o desenho do teste na revisão de quarta (2026-12-10).

## Riscos (2)
- Canal Energia: pacing Google −10,0 pp; +15% em maturação até 2026-12-13.
- Franquias Brasil: sem plano e sem conta vinculada — cobrança com Atendimento.

## Executado hoje (2 ações, 3 campanhas) — todos registrados no FullDash
- Mundo Verde · Meta · Remarketing R$ 180 → R$ 240/dia (avaliar 2026-12-13, ajuste seu).
- Mundo Verde · Meta · Prospecções R$ 200/150 → R$ 170/180 (avaliar 2026-12-15).

## Pacing da agência
Planejado R$ 182.400 · Gasto R$ 45.300 (24,8%) · Esperado 25,8% · Projeção R$ 175.500 (96,2%)

## Plano da semana
Ranking: 1) Mundo Verde escala · 2) Mapho oferta · 3) Canal Energia ritmo (após 2026-12-13).

## Pendências do squad
- Estela Estratégia · teste de oferta Mapho · 2026-12-10.
- Atendimento · plano Franquias Brasil · 2026-12-15.
```

## Veto Conditions

Reject and redo if ANY of these are true:
1. Execução sem registro no FullDash omitida do relatório.
2. Pacing da agência ausente ou sem projeção.
3. Mais de 5 decisões ou 5 riscos (falta de filtro).

## Quality Criteria

- [ ] Cabe em uma tela.
- [ ] Toda decisão pendente tem dono e data.
- [ ] Conferência execuções × registros reportada.
- [ ] `approvals-log.md` e `backlog.md` atualizados.
