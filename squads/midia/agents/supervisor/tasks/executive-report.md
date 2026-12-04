---
task: "Relatório Executivo"
order: 2
input: |
  - routing: squads/midia/output/supervisor-routing.md
  - guardian_daily: squads/midia/output/guardian-daily.md
  - diagnosis: squads/midia/output/analyst-diagnosis.md
  - executions: squads/midia/output/executor-log.md (últimas 24h) + FullDash otimizacoes(from = ontem)
  - learning: squads/midia/output/learning-report.md (sexta)
  - day_mode: diario | revisao_estrategica (seg) | acompanhamento (qua) | fechamento (sex)
output: |
  - executive_report: relatório de uma tela para o Head de Performance
---

# Relatório Executivo

Consolida o dia em um relatório de uma tela para o Head de Performance: decisões pedidas (approvals abertos), riscos, o que o squad fez sozinho (N1), pacing da agência e, conforme o dia, a revisão estratégica (seg), o acompanhamento (qua) ou o fechamento semanal com aprendizados (sex). É publicado como comentário/documento na tarefa diária do Supervisor no Paperclip.

## Process

1. Conferir execuções × registros: para cada execução do Igor nas últimas 24h, achar o `registrar_otimizacao` correspondente em `otimizacoes(from = ontem)`; faltou → cobrança imediata ao Executor e item de risco.
2. Selecionar até 5 decisões pedidas (approvals abertos, por prioridade) e até 5 riscos (Guardião + Analista).
3. Listar N1 executados nas últimas 24h e os bloqueios relevantes.
4. Resumir o pacing da agência do consolidado das 7h (planejado, gasto, % realizado, % esperado, projeção, contagem no ritmo/abaixo/acima/impedidos).
5. Conforme o dia: seg → plano da semana validado e ranking de prioridades; qua → status do plano (aprovado/executado/rejeitado/pendente); sex → fechamento da semana + aprendizados da Lúcia Lições.
6. Validar com `quality-criteria.md` (uma tela, sem vagos, tudo com número) e publicar.

## Output Format

```markdown
# Relatório Executivo de Mídia — AAAA-MM-DD (<modo do dia>)
Sync FullDash: ... · Clientes ativos com plano: X de Y
## Decisões que preciso de você (≤ 5)
## Riscos (≤ 5)
## Feito sozinho (N1)
## Pacing da agência
## <Plano da semana | Acompanhamento | Fechamento + aprendizados>
## Pendências do squad (dono · próximo passo · data)
```

## Output Example

> Use como referência de qualidade, não como modelo rígido.

Ver exemplo completo em `pipeline/data/output-examples.md` → Exemplo 1. Variação de sexta (fechamento):

```markdown
# Relatório Executivo de Mídia — 2026-12-12 (sexta · fechamento semanal)
Sync FullDash: 2026-12-12 09:02 · Clientes ativos com plano: 6 de 8

## Decisões que preciso de você (1)
1. [PC-APR-124] Canal Energia · Google — orçamento "Search | Assinatura" R$ 138 → R$ 200/dia
   (+44,9%). Pacing −9,8 pp após maturação do +15%; projeção 71,0% do plano. Avaliar em 2026-12-19.

## Riscos (1)
- Mapho: CPL segue R$ 88 (meta R$ 45) após pausa da "Implante Frio"; pedido de GA4 em aberto há 4 dias.

## Feito sozinho (N1): nenhum (primeira semana — tudo foi para aprovação)

## Pacing da agência
Planejado R$ 182.400 · Gasto R$ 69.900 (38,3%) · Esperado 38,7% · Projeção R$ 180.600 (99,0%)

## Fechamento da semana
- Approvals: 9 abertos · 7 aprovados · 1 revisado · 1 rejeitado · 7 executados e registrados.
- Aprendizado (Lúcia Lições): aumentos de orçamento ≤ 20% em campanhas com ROAS ≥ 1,5× meta
  mantiveram ROAS em 5 de 6 casos (n=6, confiança Média). Sugestão: subir limite N1 de 15% para 20%
  nesses casos — decisão sua.

## Pendências do squad
- Atendimento · cobrar plano de Franquias Brasil · até 2026-12-15.
```

## Quality Criteria

- [ ] Cabe em uma tela; ≤ 5 decisões e ≤ 5 riscos.
- [ ] Toda decisão traz id do approval, números e prazo de avaliação.
- [ ] Conferência execuções × registros feita e reportada.

## Veto Conditions

Refazer se QUALQUER condição for verdadeira:
1. Decisão pedida sem approval correspondente no Paperclip.
2. Execução sem registro no FullDash omitida do relatório.
3. Pacing da agência ausente ou sem projeção.
