---
task: "Verificação de Saúde (pulso)"
order: 1
input: |
  - fulldash: dados ao vivo do FullDash (pacing, impedimentos, otimizações, gasto diário)
  - open_alerts: squads/midia/_memory/guardian-open-alerts.md (alertas já abertos)
output: |
  - health_report: rodada com alertas novos, atualizados e resolvidos
  - open_alerts: lista de alertas abertos atualizada
---

# Verificação de Saúde (pulso)

Rodada enxuta de monitoramento (1h no horário comercial, 3h fora). Lê só pacing e saúde operacional, compara com a rodada anterior e alerta apenas o que mudou. Sem análise de performance profunda — isso é da Dora Dados.

## Process

1. `pacing()` sem cliente: anotar `ultimo_sync`. Se > 24h → um único alerta 🟡 "sync velho" ao Supervisor e encerrar.
2. `impedimentos()`: marcar clientes impedidos (saem da checagem de ritmo; viram linha de cobrança).
3. Para cada cliente ativo com plano: calcular desvio em pp (`% realizado − % esperado`) por canal e a projeção de fechamento; `gasto_diario` de hoje vs diário planejado.
4. Saúde: no conector Meta Ads, status da conta (saldo/pagamento/bloqueio) e anúncios reprovados; entrega zerada (impressões de hoje = 0 com campanha ativa e plano no período); tracking (conversões de hoje = 0 com cliques ≥ média e histórico de conversões).
5. Para cada anomalia: `otimizacoes(cliente, from = hoje − 3 dias)`; se houver intervenção que explique, rebaixar para 🔵 com a referência.
6. Classificar: 🔴 se bater gatilho de "Escalada crítica" (`autonomy-rules.md`); 🟡 se desvio > 5 pp (acima de 10 pp marcar "fora do ritmo") ou projeção entre 100% e 110% do plano; 🔵 o resto.
7. Comparar com `guardian-open-alerts.md`: novo → reportar; igual → não repetir; piorou → atualizar; sumiu → "resolvido".
8. 🔴 novo: criar alerta no Paperclip para o Head (Board Approval tipo alerta) e comentar na tarefa do Supervisor. Desvio > 10 pp sem impedimento: anexar sugestão de N1 (±15% do diário, sem passar do plano) para o Supervisor.

## Output Format

```yaml
rodada: "AAAA-MM-DD HH:MM"
ultimo_sync: "AAAA-MM-DD HH:MM"
status: "sem_alteracoes | com_alertas"
alertas:
  - severidade: "critico | atencao | informativo"
    estado: "novo | atualizado | resolvido"
    cliente: ""
    canal: ""
    tipo: "pacing | saldo | pagamento | entrega | reprovacao | tracking | pico | sync"
    evidencia: ""
    causa_provavel: ""
    otimizacao_relacionada: "AAAA-MM-DD tipo — ou nenhuma"
    quem_age: "Supervisor | Head | Atendimento"
    sugestao_n1: ""   # opcional
```

## Output Example

> Use como referência de qualidade, não como modelo rígido.

```yaml
rodada: "2026-12-09 14:00"
ultimo_sync: "2026-12-09 13:31"
status: "com_alertas"
alertas:
  - severidade: "critico"
    estado: "novo"
    cliente: "Mapho"
    canal: "meta"
    tipo: "pagamento"
    evidencia: "Conta 241045735215630 com pagamento recusado; impressões de hoje = 0 desde 11:00; plano Meta ativo (R$ 6.000 no mês)."
    causa_provavel: "Cartão da conta recusado"
    otimizacao_relacionada: "nenhuma"
    quem_age: "Head"
  - severidade: "atencao"
    estado: "atualizado"
    cliente: "Canal Energia"
    canal: "google"
    tipo: "pacing"
    evidencia: "18,0% realizado vs 29,0% esperado (−11,0 pp); projeção R$ 7.450 de R$ 12.000 (62,1%)."
    causa_provavel: "Orçamento diário abaixo do necessário para o restante do mês"
    otimizacao_relacionada: "2026-12-06 Orçamento (+15%)"
    quem_age: "Supervisor"
    sugestao_n1: "Já houve +15% em 2026-12-06 (maturação até 2026-12-13); recomendo N2: +30% no diário da 'Search | Assinatura'."
  - severidade: "informativo"
    estado: "resolvido"
    cliente: "Itatiba Mall"
    canal: "meta"
    tipo: "reprovacao"
    evidencia: "Anúncio 'Natal_v2' reaprovado às 12:40."
```

## Quality Criteria

- [ ] `ultimo_sync` presente e regra de 24h aplicada.
- [ ] Nenhum alerta repetido sem mudança em relação a `guardian-open-alerts.md`.
- [ ] Todo alerta de ritmo traz pp e projeção; todo alerta operacional traz id da conta/entidade.
- [ ] Sugestão de N1 respeita maturação (sem nova mudança do mesmo tipo em < 7 dias).

## Veto Conditions

Refazer se QUALQUER condição for verdadeira:
1. Alerta crítico sem gatilho de "Escalada crítica".
2. Cliente com impedimento aberto alertado como problema de ritmo.
3. Anomalia classificada sem consultar `otimizacoes` dos últimos 3 dias.
