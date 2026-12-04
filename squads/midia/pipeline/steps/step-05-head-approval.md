---
type: checkpoint
outputFile: squads/midia/output/head-decisions.md
---

# Step 05: Aprovação do Head de Performance

Checkpoint da execução manual. Em produção, cada item abaixo é um **Board Approval** (`request_board_approval`) no Paperclip e o Head decide lá; aqui, o Head decide na tela.

## O que mostrar

1. Caminho do roteamento para revisão: `squads/midia/output/<run_id>/supervisor-routing.md`.
2. Para cada item da seção "Para decisão do Head (N2)", em uma pergunta (até 4 por chamada do AskUserQuestion; mais itens → chamadas seguintes):
   - Título com cliente · veículo · entidade
   - Atual → proposto, justificativa com números, risco, prazo de avaliação e reversão
   - Opções:
     1. **Aprovar** — o Executor executa no step 06
     2. **Aprovar com ajuste** — o Head escreve o ajuste em "Other" (equivale a aprovar com `decisionNote`)
     3. **Pedir revisão** — volta para a Estela na próxima rodada (não executa agora)
     4. **Rejeitar** — encerra; vai para o backlog com o motivo
3. Lembrar que os itens N1 (se houver) seguem direto para o Executor e que os bloqueados não serão executados.

## Arquivo gravado (outputFile)

```
# Decisões do Head — AAAA-MM-DD
| # | Item | Decisão | Ajuste/nota |
|---|---|---|---|
| 1 | Mundo Verde · Meta · Remarketing R$ 180 → R$ 240/dia | aprovada_com_ajuste | reavaliar em 5 dias |
| 2 | Mundo Verde · Meta · Prospecções R$ 200/150 → R$ 170/180 | aprovada | — |
| 3 | Mapho · Meta · pausar "Leads – Implante Frio" | revisao | testar nova oferta antes de pausar |
Ordens N1: nenhuma
Origem: checkpoint manual do opensquad (sem id de approval do Paperclip — registrar como "aprovado pelo Head em execução manual AAAA-MM-DD")
```
