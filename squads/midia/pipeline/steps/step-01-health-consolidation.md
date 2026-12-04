---
execution: subagent
agent: guardian
outputFile: squads/midia/output/guardian-daily.md
model_tier: powerful
---

# Step 01: Consolidado de Pacing e Saúde

## Context Loading

Load these files before executing:
- `squads/midia/pipeline/data/fulldash-protocol.md` — checklist obrigatório do FullDash
- `squads/midia/pipeline/data/autonomy-rules.md` — gatilhos de escalada crítica e limites de N1
- `squads/midia/pipeline/data/quality-criteria.md` — critérios do Media Guardian
- `squads/midia/agents/guardian/tasks/daily-consolidation.md` — tarefa executada neste step
- `squads/midia/_memory/guardian-open-alerts.md` — alertas abertos (se existir)
- FullDash MCP: `listar_clientes`, `pacing`, `plano_de_midia`, `impedimentos`, `otimizacoes`, `gasto_diario`

## Instructions

### Process
1. Rodar o checklist do `fulldash-protocol.md` e registrar `ultimo_sync` no topo do arquivo. Sync > 24h: produzir o relatório com o aviso "somente análise" e sem pendências de ação.
2. Executar a tarefa `daily-consolidation.md` para todos os clientes ativos (com plano, sem plano e impedidos).
3. Para cada linha "fora do ritmo" calcular o diário necessário e marcar se há otimização em maturação.
4. Listar em "Pendências para o Supervisor" cada caso que precisa de decisão, com dono sugerido.
5. Atualizar `squads/midia/_memory/guardian-open-alerts.md` com os alertas ainda abertos.

## Output Format

The output MUST follow this exact structure:
```
# Pacing e Saúde — AAAA-MM-DD (mês até ontem)
Sync: AAAA-MM-DD HH:MM · Dias decorridos: N de M (X%)
## Agência
## Por cliente e canal
| Cliente | Canal | Planejado | Gasto | % real. | % esp. | Desvio pp | Projeção | Situação | Diário necessário |
## Saúde operacional (24h)
## Em maturação (otimizações recentes)
## Pendências para o Supervisor
```

## Output Example

```
# Pacing e Saúde — 2026-12-09 (mês até ontem)
Sync: 2026-12-09 06:31 · Dias decorridos: 8 de 31 (25,8%)

## Agência
Planejado R$ 182.400 · Gasto R$ 45.300 · 24,8% · esperado 25,8% · Projeção R$ 175.500 (96,2%)

## Por cliente e canal
| Cliente | Canal | Planejado | Gasto | % real. | % esp. | Desvio pp | Projeção | Situação | Diário necessário |
|---|---|---|---|---|---|---|---|---|---|
| Mundo Verde | meta | R$ 60.000 | R$ 15.900 | 26,5% | 25,8% | +0,7 | R$ 61.600 | no ritmo | — |
| Canal Energia | google | R$ 12.000 | R$ 1.900 | 15,8% | 25,8% | −10,0 | R$ 7.360 | fora | R$ 439/dia (atual R$ 238) |
| Franquias Brasil | — | — | — | — | — | — | — | sem plano | — |

## Saúde operacional (24h)
- 🔴 Mapho · meta: pagamento recusado 11:00–15:20, resolvido (alertas fechados).

## Em maturação
- Canal Energia · google · 2026-12-06 Orçamento +15% (até 2026-12-13).

## Pendências para o Supervisor
1. Canal Energia: diário precisa subir ~84% para fechar no plano → acima do N1, avaliar N2.
2. Franquias Brasil: sem plano e sem conta vinculada → cobrar Atendimento.
```

## Veto Conditions

Reject and redo if ANY of these are true:
1. Algum cliente ativo com plano ausente da tabela.
2. Desvio/projeção calculados sem o plano aprovado do FullDash.
3. Sync > 24h e o relatório sugere ação.

## Quality Criteria

- [ ] `ultimo_sync` citado no topo.
- [ ] Desvio em pp, projeção e situação em toda linha com plano.
- [ ] Clientes impedidos tratados como cobrança, não como erro de mídia.
- [ ] Otimizações das últimas 24h listadas com prazo de maturação.
