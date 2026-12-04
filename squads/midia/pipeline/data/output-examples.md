# Exemplos de Saída Final do Squad

> Números ilustrativos, apenas para mostrar formato e profundidade. Nunca copiar valores destes exemplos para relatórios reais.

## Exemplo 1 — Relatório executivo diário (Sérgio Supervisão → Head de Performance)

```
# Relatório Executivo de Mídia — 2026-12-08 (segunda · revisão estratégica)
Sync FullDash: 2026-12-08 09:12 (fresco) · Clientes ativos com plano: 6 de 8

## Decisões que preciso de você (3)
1. [PC-APR-118] Mundo Verde · Meta — subir orçamento da campanha "Conversão | Remarketing"
   de R$ 180/dia → R$ 240/dia (+33%, acima do limite N1). ROAS 7d 6,4 vs meta 4,0; pacing
   Meta em 22,0% com 26,7% do mês decorrido (−4,7 pp; projeção com o aumento: 97% do plano). Avaliar em 7 dias.
2. [PC-APR-121] ABF Expo · Google — trocar estratégia de lance da campanha "Search | Marca"
   de CPC manual → Maximizar conversões. 14 dias sem mudança; CPA 30d R$ 38,2 vs meta R$ 30.
3. [PC-APR-120] Mapho · Meta — pausar campanha "Leads | Implante Frio" (campanha inteira).
   CPL 14d R$ 92 vs meta R$ 45; 2 otimizações sem efeito (2026-11-20 criativo, 2026-11-27 público).

## Riscos (2)
- Canal Energia: pacing Google 18,0% com 26,7% do mês (−8,7 pp). Sem impedimento. Igor Implementa
  aplicou N1 (+15% diário, ordem do Supervisor) em 2026-12-06; em observação até 2026-12-10.
- Franquias Brasil: sem conta de anúncio vinculada e sem plano do mês — cobrança com Atendimento.

## Feito sozinho ontem (N1) — 2
- Itatiba Mall · Meta: pausado anúncio "Natal_v3" (gasto R$ 96 = 2,1× CPA meta, 0 conversões, 9 dias).
- Canal Energia · Google: orçamento diário "Search | Assinatura" R$ 120 → R$ 138 (+15%, pacing −11 pp).
Ambos registrados no FullDash.

## Pacing da agência (dezembro)
Planejado R$ 182.400 · Gasto R$ 47.950 (26,3%) · Esperado 26,7% · Projeção R$ 179.800 (98,6%)
No ritmo: 4 · Abaixo: 1 (Canal Energia) · Acima: 0 · Impedidos: 1 (Franquias Brasil)

## Aprendizado da semana (Lúcia Lições)
Remanejamento N1 entre campanhas de mesmo objetivo: 6 de 8 casos melhoraram CPA em 7d
(n=8, confiança Média). Proposta: manter limite de 20%.
```

## Exemplo 2 — Payload de Board Approval (Paperclip)

```json
{
  "type": "request_board_approval",
  "issueIds": ["<id da tarefa de execução atribuída a Igor Implementa>"],
  "payload": {
    "title": "Mundo Verde · Meta · Orçamento Remarketing R$ 180 → R$ 240/dia",
    "summary": "ROAS 7d 6,4 (meta 4,0) com verba Meta do mês 22,0% consumida para 26,7% decorrido; projeção de fechamento 97% do plano Meta mesmo com o aumento.",
    "recommendedAction": "Aprovar aumento de 33% no orçamento diário da campanha 'Conversão | Remarketing' (id 120210000000000) por 7 dias, com reavaliação em 2026-12-15.",
    "risks": [
      "Frequência 7d já em 2,8: risco de fadiga se o público não crescer",
      "Aumento acima de 20% pode reabrir fase de aprendizado do conjunto"
    ],
    "cliente": "Mundo Verde",
    "veiculo": "meta",
    "entidade": "campanha 120210000000000 'Conversão | Remarketing'",
    "valor_atual": "R$ 180/dia",
    "valor_proposto": "R$ 240/dia",
    "justificativa": "ROAS 7d 6,4 vs 4,0; 14d 5,9; CPA 7d R$ 41 vs meta R$ 60. Última otimização: 2026-11-24 (criativo).",
    "impacto_esperado": "+R$ 4.200 de receita atribuída em 7 dias mantendo ROAS ≥ 5,0",
    "confianca": "Alta (14 dias consistentes, 63 compras)",
    "prazo_avaliacao": "2026-12-15",
    "nivel": "N2 (acima do limite de 20% do N1)",
    "reversao": "Voltar orçamento para R$ 180/dia"
  }
}
```
