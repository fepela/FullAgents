---
task: "Consolidado Diário de Pacing e Saúde"
order: 2
input: |
  - fulldash: pacing do mês, plano aprovado, impedimentos, otimizações das últimas 24h
  - health_reports: rodadas de pulso das últimas 24h (squads/midia/output/guardian-health.md)
output: |
  - daily_report: relatório diário de pacing, projeção e saúde operacional (7h)
---

# Consolidado Diário de Pacing e Saúde

Às 7h, consolida o mês até ontem para todos os clientes ativos: previsto × realizado por cliente e canal, projeção de fechamento, verba parada, saúde operacional e alertas das últimas 24h. É a primeira leitura do dia da Dora Dados e do Sérgio Supervisão.

## Process

1. Checklist do `fulldash-protocol.md` (sync, escopo, plano, impedimentos).
2. `pacing()` sem cliente: tabela por cliente × canal com planejado no mês, gasto, % realizado, % esperado, desvio em pp, projeção e verba parada.
3. Classificar cada linha: no ritmo (±5 pp), atenção (5–10 pp), fora (> 10 pp), impedido, sem plano.
4. Listar as otimizações das últimas 24h (`otimizacoes(from = ontem)`) e marcar quais clientes estão em maturação.
5. Juntar os alertas das rodadas de pulso das últimas 24h: abertos, resolvidos e ainda pendentes de ação.
6. Para clientes "fora": calcular o diário necessário para fechar no plano (`(planejado − gasto) ÷ dias restantes`) e comparar com o diário atual.
7. Escrever o relatório no formato abaixo.

## Output Format

```markdown
# Pacing e Saúde — AAAA-MM-DD (mês até ontem)
Sync: ... · Dias decorridos: N de M (X%)
## Agência
Planejado · Gasto · % realizado · % esperado · Projeção
## Por cliente e canal
| Cliente | Canal | Planejado | Gasto | % real. | % esp. | Desvio pp | Projeção | Situação | Diário necessário |
## Saúde operacional (24h)
## Em maturação (otimizações recentes)
## Pendências para o Supervisor
```

## Output Example

> Use como referência de qualidade, não como modelo rígido.

```markdown
# Pacing e Saúde — 2026-12-09 (mês até ontem)
Sync: 2026-12-09 06:31 · Dias decorridos: 8 de 31 (25,8%)

## Agência
Planejado R$ 182.400 · Gasto R$ 45.300 · 24,8% · esperado 25,8% · Projeção R$ 175.500 (96,2%)

## Por cliente e canal
| Cliente | Canal | Planejado | Gasto | % real. | % esp. | Desvio pp | Projeção | Situação | Diário necessário |
|---|---|---|---|---|---|---|---|---|---|
| Mundo Verde | meta | R$ 60.000 | R$ 15.900 | 26,5% | 25,8% | +0,7 | R$ 61.600 | no ritmo | — |
| Mundo Verde | google | R$ 50.000 | R$ 12.100 | 24,2% | 25,8% | −1,6 | R$ 46.900 | no ritmo | — |
| Canal Energia | google | R$ 12.000 | R$ 1.900 | 15,8% | 25,8% | −10,0 | R$ 7.360 | fora | R$ 439/dia (atual R$ 238) |
| ABF Expo | meta | R$ 20.000 | R$ 5.600 | 28,0% | 25,8% | +2,2 | R$ 21.700 | no ritmo | — |
| Franquias Brasil | — | — | — | — | — | — | — | sem plano | — |

## Saúde operacional (24h)
- 🔴 Mapho · meta: pagamento recusado 11:00–15:20, resolvido pelo financeiro (2 alertas, fechados).
- 🔵 Itatiba Mall · meta: 1 anúncio reprovado e reaprovado em 2h.

## Em maturação
- Canal Energia · google · 2026-12-06 Orçamento +15% (até 2026-12-13).

## Pendências para o Supervisor
1. Canal Energia: diário precisa subir ~84% para fechar no plano; acima do N1 → avaliar N2.
2. Franquias Brasil: sem plano e sem conta vinculada — cobrar Atendimento.
```

## Quality Criteria

- [ ] Todos os clientes ativos aparecem (inclusive sem plano e impedidos).
- [ ] Desvio em pp e projeção para cada linha com plano.
- [ ] Diário necessário calculado para toda linha "fora".
- [ ] Otimizações das últimas 24h listadas com prazo de maturação.

## Veto Conditions

Refazer se QUALQUER condição for verdadeira:
1. Algum cliente ativo com plano ausente da tabela.
2. Projeção ou desvio calculados sem usar o plano aprovado do FullDash.
3. Sync > 24h e o relatório sugere ação.
