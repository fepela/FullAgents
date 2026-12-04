---
task: "Plano Semanal de Otimização"
order: 1
input: |
  - diagnoses: squads/midia/output/analyst-diagnosis.md (últimos 7 dias)
  - fulldash: plano aprovado, otimizações 30d, campanhas, criativos, reuniões
  - learnings: squads/midia/_memory/learnings.md
  - backlog: squads/midia/_memory/backlog.md
  - mode: plano (segunda) | revisao (quarta) | extraordinario | revisao_head (com decisionNote)
output: |
  - plan: recomendações por cliente com carga de execução
  - backlog: oportunidades adiadas atualizadas
---

# Plano Semanal de Otimização

Transforma os diagnósticos da semana em recomendações priorizadas por cliente. Na segunda (modo plano) monta o plano da semana; na quarta (modo revisão) revisa o andamento e só adiciona o que tiver evidência nova; em revisão pedida pelo Head, reescreve apenas a recomendação devolvida, incorporando o `decisionNote`.

## Process

1. Checklist do `fulldash-protocol.md` para cada cliente; descartar clientes sem plano ou com impedimento (viram nota para o Supervisor).
2. Ler os diagnósticos da semana e escolher hipóteses com confiança Alta/Média; hipóteses Baixas viram pedido de dado.
3. Para cada hipótese escolhida: checar `otimizacoes` 30d da entidade (maturação), `learnings.md` (histórico do tipo de ação) e o plano (a ação respeita a verba e o objetivo?).
4. Escrever o cartão: ação, entidade + id, atual → proposto, justificativa, evidência, impacto esperado, confiança, risco, prazo de avaliação, nível sugerido, reversão e carga de execução (Meta: ids e campos; Google: passo a passo manual).
5. Priorizar (impacto × confiança ÷ esforço), cortar em 5 por cliente; o excedente vai para o backlog com motivo.
6. Modo revisão: reler o plano de segunda, marcar o que foi aprovado/executado/rejeitado e propor somente ajustes com evidência nova.

## Output Format

```markdown
# Plano de Otimização — semana AAAA-Www (modo: ...)
## <Cliente>
### R1 · [N1|N2] <título> (prioridade Alta/Média/Baixa)
- Ação: ...
- Entidade: <veículo> · <tipo> <nome> (id ...)
- Atual → proposto: ...
- Justificativa / evidência: ...
- Impacto esperado: ...
- Confiança: ... · Risco: ...
- Prazo de avaliação: AAAA-MM-DD
- Reversão: ...
- Carga: ```json {...}```
## Backlog (adiados)
## Notas para o Supervisor
```

## Output Example

> Use como referência de qualidade, não como modelo rígido.

```markdown
# Plano de Otimização — semana 2026-W50 (modo: plano)

## Mundo Verde
### R1 · [N2] Escalar remarketing Meta (prioridade Alta)
- Ação: aumentar orçamento diário da campanha de remarketing.
- Entidade: meta · campanha "Conversão – Remarketing" (id 120210000000000)
- Atual → proposto: R$ 180/dia → R$ 240/dia (+33,3%)
- Justificativa / evidência: ROAS 7d 6,4 e 14d 5,9 vs meta 4,0; 63 compras em 14d; pacing Meta −4,7 pp. Última otimização: 2026-11-24 (criativo) — fora da maturação.
- Impacto esperado: +R$ 4.200 de receita atribuída em 7d com ROAS ≥ 5,0.
- Confiança: Alta · Risco: frequência 7d em 2,8 pode subir e gerar fadiga.
- Prazo de avaliação: 2026-12-15
- Reversão: voltar para R$ 180/dia.
- Carga: {"plataforma":"meta","account_id":"3303632366565678","entity":"campaign","id":"120210000000000","field":"daily_budget","from":18000,"to":24000,"currency":"BRL_cents"}

### R2 · [N1] Remanejar verba entre prospecções (prioridade Média)
- Ação: mover 15% do diário da "Prospecção – Interesses" para "Prospecção – Lookalike 1%".
- Atual → proposto: R$ 200 / R$ 150 → R$ 170 / R$ 180 (total do dia mantido em R$ 350)
- Justificativa / evidência: CPA 7d R$ 88 vs R$ 54; mesmo objetivo (vendas), mesmo canal.
- Confiança: Média · Prazo de avaliação: 2026-12-15 · Reversão: valores originais.

## Mapho
### R1 · [N2] ⚠️ Pausar campanha "Leads – Implante Frio" e testar nova oferta (prioridade Alta)
- Justificativa: CPL 14d R$ 92 vs meta R$ 45 após 2 otimizações sem efeito (criativo 2026-11-20, público 2026-11-27).
- Risco: perda de volume de leads (~18/semana); compensar com aumento N1 na "Leads – Remarketing".

## Backlog
- Canal Energia: teste de público ampliado no Google — adiado, orçamento +15% em maturação até 2026-12-13.

## Notas para o Supervisor
- Franquias Brasil fora do plano: sem plano do mês.
```

## Quality Criteria

- [ ] Todo cartão tem prazo de avaliação, reversão e nível sugerido.
- [ ] Carga de execução suficiente para o Executor agir sem interpretar.
- [ ] Recomendações de Google que exigem escrita indisponível vêm com passo a passo manual.

## Veto Conditions

Refazer se QUALQUER condição for verdadeira:
1. Recomendação em entidade com otimização do mesmo tipo há menos de 7 dias (14 para lance/público).
2. Recomendação que gasta acima do plano do mês.
3. Recomendação sem evidência numérica do FullDash.
