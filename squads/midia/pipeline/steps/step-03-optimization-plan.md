---
execution: subagent
agent: strategist
inputFile: squads/midia/output/analyst-diagnosis.md
outputFile: squads/midia/output/strategist-plan.md
model_tier: powerful
---

# Step 03: Plano de Otimização

## Context Loading

Load these files before executing:
- `squads/midia/output/analyst-diagnosis.md` — diagnóstico do step 02
- `squads/midia/output/guardian-daily.md` — pacing e pendências do Guardião
- `squads/midia/pipeline/data/fulldash-protocol.md` — checklist obrigatório do FullDash
- `squads/midia/pipeline/data/autonomy-rules.md` — níveis N1/N2/N3, maturação, Google manual
- `squads/midia/pipeline/data/domain-framework.md` — decisão, priorização, testes A/B
- `squads/midia/pipeline/data/quality-criteria.md` — critérios do Media Strategist
- `squads/midia/agents/strategist/tasks/weekly-optimization-plan.md` — tarefa executada neste step
- `squads/midia/_memory/learnings.md`, `squads/midia/_memory/backlog.md` — histórico e oportunidades adiadas (se existirem)
- FullDash MCP: `plano_de_midia`, `otimizacoes` (30d), `campanhas`, `top_criativos`, `reunioes`

## Instructions

### Process
1. Se este step foi reaberto por `on_reject`, ler a devolução do Supervisor e corrigir só os cartões devolvidos.
2. Executar a tarefa `weekly-optimization-plan.md` (modo plano): escolher hipóteses Alta/Média, checar maturação e plano, escrever os cartões com carga de execução.
3. Para Google com escrita indisponível, incluir passo a passo manual na carga.
4. Priorizar e cortar em 5 por cliente; o excedente vai para `_memory/backlog.md` com motivo.
5. Listar notas para o Supervisor (clientes sem plano, impedidos, pedidos de dado).

## Output Format

The output MUST follow this exact structure:
```
# Plano de Otimização — semana AAAA-Www (modo: ...)
## <Cliente>
### R<n> · [N1|N2] <título> (prioridade Alta/Média/Baixa)
- Ação / Entidade / Atual → proposto / Justificativa e evidência / Impacto esperado
- Confiança · Risco / Prazo de avaliação / Reversão / Carga
## Backlog (adiados)
## Notas para o Supervisor
```

## Output Example

```
# Plano de Otimização — semana 2026-W50 (modo: plano)

## Mundo Verde
### R1 · [N2] Escalar remarketing Meta (prioridade Alta)
- Ação: aumentar orçamento diário da campanha de remarketing.
- Entidade: meta · campanha "Conversão – Remarketing" (id 120210000000000)
- Atual → proposto: R$ 180/dia → R$ 240/dia (+33,3%)
- Justificativa / evidência: ROAS 7d 6,4 e 14d 5,9 vs meta 4,0; 63 compras em 14d; pacing Meta −4,7 pp. Última otimização 2026-11-24 (criativo).
- Impacto esperado: +R$ 4.200 de receita atribuída em 7d com ROAS ≥ 5,0.
- Confiança: Alta · Risco: frequência 7d em 2,8 pode gerar fadiga.
- Prazo de avaliação: 2026-12-15 · Reversão: voltar para R$ 180/dia.
- Carga: {"plataforma":"meta","account_id":"3303632366565678","entity":"campaign","id":"120210000000000","field":"daily_budget","from":18000,"to":24000}

## Backlog
- Canal Energia: teste de público ampliado no Google — adiado, orçamento +15% em maturação até 2026-12-13.

## Notas para o Supervisor
- Franquias Brasil: sem plano do mês.
```

## Veto Conditions

Reject and redo if ANY of these are true:
1. Recomendação em entidade com otimização do mesmo tipo há menos de 7 dias (14 para lance/público).
2. Recomendação que gasta acima do plano do mês.
3. Cartão sem prazo de avaliação, reversão ou evidência numérica.

## Quality Criteria

- [ ] No máximo 5 recomendações por cliente, ordenadas por prioridade.
- [ ] Nível sugerido (N1/N2) em todo cartão; premissa do plano alterada sinalizada com ⚠️.
- [ ] Carga de execução suficiente para o Executor agir sem interpretar.
- [ ] Testes A/B com hipótese, métrica, duração e critério de sucesso.
