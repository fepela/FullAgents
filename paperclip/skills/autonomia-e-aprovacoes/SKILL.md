---
name: autonomia-e-aprovacoes
description: Use when deciding whether a media change can be done autonomously (N1), needs a Paperclip Board Approval from the Head de Performance (N2), or is forbidden (N3); also when opening, reading or reacting to a Board Approval. Don't use for analysis-only work.
---

# Autonomia e Aprovações (Paperclip)

Fonte das réguas: wiki do FullDash, seção `time-de-agentes` (ferramenta `wiki`). Se a wiki mudar, a wiki vale. Referência completa: `squads/midia/pipeline/data/autonomy-rules.md`.

## N1 — faz sozinho e informa (só por ordem do Media Supervisor)
- Pausar anúncio (não campanha) com gasto ≥ 2× CPA meta sem conversão após 7 dias no ar.
- Remanejar até 20% do diário entre campanhas do mesmo canal e objetivo, sem mudar o total do dia.
- Ajustar diário em até 15% quando o pacing do mês estiver > 10 pp fora, sem passar do plano.
- Reativar anúncio que o squad pausou, se o motivo acabou.

## N2 — Board Approval
Acima dos limites do N1; pausar/ativar campanha inteira; mover verba entre canais ou objetivos; público, segmentação, lance ou estratégia de lance; criar campanha/conjunto/anúncio; qualquer coisa que o cliente veria; qualquer mudança de premissa do plano.

## N3 — nunca
Gastar acima do plano do mês; mexer em cliente sem plano ou com impedimento; fora do escopo; executar sem aprovação; apagar (só pausar).

## Segurança
Primeira semana do squad/cliente: N1 também vai para aprovação. Nada por um dia ruim; carência de 7 dias. Sync > 24h: não age. Google Ads: passo a passo manual (conector sem escrita completa).

## Como pedir aprovação (Media Supervisor)
1. Criar a tarefa de execução (sem responsável) com a carga JSON.
2. `POST /api/companies/{companyId}/approvals`:
```json
{"type":"request_board_approval","issueIds":["<tarefa>"],
 "payload":{"title":"<Cliente · veículo · ação>","summary":"<números>",
  "recommendedAction":"<o que aprovar>","risks":["..."],
  "cliente":"","veiculo":"","entidade":"","valor_atual":"","valor_proposto":"",
  "justificativa":"","impacto_esperado":"","confianca":"","prazo_avaliacao":"","reversao":""}}
```
3. Ao ser acordado com `PAPERCLIP_APPROVAL_ID`/`PAPERCLIP_APPROVAL_STATUS` (ou na rodada diária via `GET /api/companies/{companyId}/approvals`):
   - `approved` → atribuir a tarefa a Igor Implementa citando o id do approval e o `decisionNote`.
   - `revision_requested` → tarefa para Estela Estratégia com o `decisionNote`.
   - `rejected` → encerrar e registrar no backlog; não reenviar sem fato novo.
4. Pendente > 72h → comentar e reavaliar com dados novos.

## Escalada crítica (Media Guardian, direto ao board)
Conta sem saldo/pagamento recusado com plano ativo; entrega zerada > 2h no horário comercial; gasto do dia > 150% do diário planejado ou projeção > 110% do plano; conta/página/pixel bloqueado. Abrir Board Approval com `recommendedAction` e comentar na tarefa do Supervisor.
