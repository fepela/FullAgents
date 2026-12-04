# Regras de Autonomia e Aprovação

Fonte: wiki do FullDash, seção `time-de-agentes` — regras aprovadas pelo Felipe em 29/11/2026. Os números são ponto de partida e serão recalibrados após a primeira semana. **Se a wiki mudar, a wiki vale**: o Supervisor confere a seção a cada segunda-feira e atualiza este arquivo.

Aprovação: **somente no Paperclip** (board = Head de Performance). Não há WhatsApp neste squad.

## Nível 1 — faz sozinho e informa no relatório do dia

Executado pelo Media Executor por ordem do Media Supervisor, sem approval, desde que todas as condições de segurança (abaixo) sejam verdadeiras:

1. Pausar **anúncio** (não campanha) que gastou ≥ 2× o CPA meta sem conversão, depois de 7 dias no ar.
2. Remanejar verba entre campanhas do **mesmo canal e mesmo objetivo**, até 20% do orçamento diário de cada uma, sem mudar o total do dia.
3. Corrigir ritmo de gasto: subir ou baixar o orçamento diário até 15% quando o pacing do mês estiver mais de 10 pontos fora do esperado, **sem passar do planejado no mês**.
4. Reativar anúncio que o próprio squad pausou, se o motivo deixou de existir.
5. Registrar tudo no FullDash com `registrar_otimizacao` (prefixo `[N1 autônomo]`).

## Nível 2 — pede aprovação ao Head de Performance (Board Approval no Paperclip)

1. Qualquer mudança acima dos limites do nível 1.
2. Pausar ou ativar uma campanha inteira.
3. Mover verba entre canais (Meta ↔ Google) ou entre objetivos.
4. Mudar público, segmentação, lance ou estratégia de lance.
5. Criar campanha, conjunto ou anúncio novo.
6. Qualquer coisa que o cliente veria (copy, criativo novo).
7. Qualquer recomendação que altere premissas comerciais ou estratégicas do plano aprovado.

## Nível 3 — nunca faz

1. Gastar acima do plano de mídia aprovado no mês.
2. Mexer em cliente sem plano aprovado no mês ou com impedimento aberto no FullDash.
3. Mexer em conta, campanha ou cliente fora do escopo (cliente não `active` no FullDash).
4. Executar pedido que chegou sem approval correspondente (nível 2) ou sem ordem do Supervisor (nível 1).
5. Apagar campanha, conjunto ou anúncio — só pausa.

## Regras de segurança (sempre)

- **Primeira semana de operação do squad e primeira semana de cada cliente novo:** o nível 1 também vai para aprovação, para calibrar. A data de início do squad está em `squads/midia/_memory/memories.md` → "Técnico".
- **Dado de menos não decide:** nada por um dia ruim. Mínimo de 3 dias de sinal consistente para propor; campanha em aprendizado tem 7 dias de carência.
- **Maturação:** não propor nova alteração do mesmo tipo na mesma entidade antes de 7 dias da anterior (14 dias para mudança de estratégia de lance ou de público).
- **Sync velho:** se o último sync do FullDash tiver mais de 24 horas, só analisa e não age.
- **Google Ads:** os conectores atuais não têm escrita completa (lances, palavras-chave, anúncios). Para Google, o Executor entrega **passo a passo manual** para um humano executar, e registra no FullDash só depois da confirmação humana.

## Fluxo de aprovação no Paperclip (nível 2)

```
Estela Estratégia (proposta)
   → Sérgio Supervisão valida contra plano + histórico + regras
      → N1: cria tarefa para Igor Implementa (sem approval)
      → N2: POST /api/companies/{companyId}/approvals
            type: request_board_approval
            issueIds: [tarefa de execução]
            payload: { title, summary, recommendedAction, risks[], cliente, veiculo,
                       entidade, valor_atual, valor_proposto, justificativa,
                       impacto_esperado, confianca, prazo_avaliacao, reversao }
         → Head de Performance decide no Paperclip: approve | reject | request-revision
         → Paperclip acorda o Supervisor com PAPERCLIP_APPROVAL_ID e PAPERCLIP_APPROVAL_STATUS
            → approved: Supervisor atribui a tarefa a Igor Implementa (com o id do approval)
            → revision_requested: devolve a Estela com o decisionNote; reenviar depois
            → rejected: encerra; registra o motivo no backlog; não reenviar sem fato novo
      → N3: bloqueado; vira item do relatório executivo
Igor Implementa executa → registrar_otimizacao com [PC-APR-<id>] → comenta na tarefa e conclui
```

Validade: approval pendente há mais de 72 horas é cancelado pelo Supervisor e reavaliado com dados novos (o cenário mudou).

## Escalada crítica (direto ao Head)

O Media Guardian pode abrir Board Approval/alerta direto ao Head, sem passar pelo Supervisor, somente quando houver **risco financeiro ou interrupção relevante**:
- Conta sem saldo ou com pagamento recusado com plano ativo.
- Entrega zerada em cliente com plano ativo por mais de 2 horas no horário comercial.
- Gasto do dia acima de 150% do diário planejado, ou projeção do mês acima de 110% do plano.
- Conta, página ou pixel bloqueado/desativado pela plataforma.
Nesses casos o Supervisor é sempre copiado (comentário na tarefa do alerta).
