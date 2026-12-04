---
execution: inline
agent: supervisor
inputFile: squads/midia/output/strategist-plan.md
outputFile: squads/midia/output/supervisor-routing.md
---

# Step 04: Revisão e Classificação do Supervisor

## Context Loading

Load these files before executing:
- `squads/midia/output/strategist-plan.md` — recomendações do step 03
- `squads/midia/output/guardian-daily.md` — pendências do Guardião
- `squads/midia/output/analyst-diagnosis.md` — diagnóstico que sustenta as recomendações
- `squads/midia/pipeline/data/autonomy-rules.md` — N1/N2/N3, primeira semana, maturação
- `squads/midia/pipeline/data/quality-criteria.md` — régua de aprovação/devolução
- `squads/midia/agents/supervisor/tasks/review-and-route.md` — tarefa executada neste step
- `squads/midia/_memory/memories.md` — data de início do squad (primeira semana)
- FullDash MCP: `plano_de_midia`, `impedimentos`, `otimizacoes` (14d)

## Instructions

### Process
1. Validar cada cartão contra `quality-criteria.md`, plano, impedimentos e `otimizacoes` 14d. Cartão com critério bloqueante violado → devolver.
2. Resolver conflitos (duas ações na mesma entidade): manter a de maior prioridade e adiar a outra.
3. Classificar cada item em N1/N2/N3 com `autonomy-rules.md`. Na primeira semana do squad ou do cliente, todo N1 vira N2.
4. Se houver qualquer devolução bloqueante, declarar **REJECT** com a lista de correções (o runner volta ao step 03). Caso contrário, **APPROVE**.
5. Na execução manual, os N2 vão para o checkpoint do step 05 (no Paperclip seriam Board Approvals); os N1 seguem direto para o Executor.

## Output Format

The output MUST follow this exact structure:
```
# Roteamento — AAAA-MM-DD HH:MM
Veredito: APPROVE | REJECT
## Itens revisados
| Item | Cliente | Resultado (N1/N2/N3/devolvido) | Motivo |
## Para decisão do Head (N2)
1. <título> — atual → proposto · justificativa · risco · prazo · reversão
## Ordens diretas ao Executor (N1)
## Bloqueados (N3 ou maturação)
## Devoluções (agente · critério · correção esperada)
```

## Output Example

```
# Roteamento — 2026-12-08 09:45
Veredito: APPROVE

## Itens revisados
| Item | Cliente | Resultado | Motivo |
|---|---|---|---|
| R1 Escalar remarketing (+33,3%) | Mundo Verde | N2 | Acima do limite de 20%/15% do N1 |
| R2 Remanejar prospecções (15%) | Mundo Verde | N2 (seria N1) | Primeira semana do squad |
| R1 Pausar "Leads – Implante Frio" | Mapho | N2 | Pausar campanha inteira |
| Sugestão +15% diário | Canal Energia | bloqueado (maturação) | Maturação do +15% até 2026-12-13 |

## Para decisão do Head (N2)
1. Mundo Verde · Meta · Remarketing R$ 180 → R$ 240/dia · ROAS 7d 6,4 vs 4,0 · risco de fadiga (freq 2,8) · avaliar 2026-12-15 · reverter para R$ 180.
2. Mundo Verde · Meta · Prospecções R$ 200/150 → R$ 170/180 · CPA 7d R$ 88 vs R$ 54 · avaliar 2026-12-15.
3. Mapho · Meta · pausar "Leads – Implante Frio" · CPL 14d R$ 92 vs R$ 45 · perda de ~18 leads/semana.

## Ordens diretas ao Executor (N1)
- Nenhuma (primeira semana).

## Bloqueados (N3 ou maturação)
- Canal Energia: nova mudança de orçamento antes de 2026-12-13.

## Devoluções
- Nenhuma.
```

## Veto Conditions

Reject and redo if ANY of these are true:
1. Item marcado N1 durante a primeira semana do squad/cliente.
2. Item em entidade em maturação liberado para execução.
3. Item N2 sem atual → proposto, risco, prazo de avaliação ou reversão.

## Quality Criteria

- [ ] Todo cartão do plano tem um resultado e um motivo.
- [ ] Todo bloqueio cita a regra de `autonomy-rules.md`.
- [ ] Conflitos resolvidos e explicados.
- [ ] Devoluções citam o critério violado e a correção esperada.
