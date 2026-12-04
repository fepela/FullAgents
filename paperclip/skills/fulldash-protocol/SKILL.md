---
name: fulldash-protocol
description: Use when a media agent is about to analyze, recommend or change anything in a client's ad accounts — runs the mandatory FullDash checklist (sync freshness, scope, approved media plan, open impediments, recent optimizations, maturation) and defines how to record changes with registrar_otimizacao. Don't use for non-media tasks.
---

# Protocolo FullDash (obrigatório)

O FullDash (conector MCP "FullDash") é a fonte oficial do que o cliente aprovou e a memória do que já foi feito. Referência completa: `squads/midia/pipeline/data/fulldash-protocol.md` no repositório.

## Checklist antes de qualquer análise ou ação
1. **Sync**: ler `ultimo_sync` da resposta. Mais de 24h → só analisar e reportar; ninguém executa.
2. **Escopo**: `listar_clientes` → cliente `active` e conta da plataforma vinculada (ids: Meta sem `act_`, Google sem hífens; nunca procurar conta pelo nome).
3. **Plano**: `plano_de_midia` do mês. Sem plano aprovado → não mexer (N3), só reportar.
4. **Impedimentos**: `impedimentos(cliente)`. Aberto → não mexer (N3); tratar como cobrança.
5. **Histórico**: `otimizacoes(cliente, from = hoje − 14 dias)`; anotar última intervenção por campanha.
6. **Maturação**: intervenção há < 7 dias (14 para lance/público) ou fase de aprendizado → carência.

## Registrar alteração
`registrar_otimizacao(cliente, veiculo, campanha | "Conta" [+ campanha_livre], tipo, descricao)` — logo após verificar a mudança na plataforma. Descrição:
```
[PC-APR-<id> | N1 autônomo] <ação>
Entidade: <...> (id <...>)
Antes: <...>  →  Depois: <...>
Justificativa: <número + período>
Resultado esperado: <métrica, alvo, prazo>
Aprovado por: <Head via Paperclip | regra N1>
Executado por: Igor Implementa em <AAAA-MM-DD HH:MM>
Reversão: <...>
```

## Nunca
- Inventar número que o FullDash não trouxe.
- Avaliar performance sem o plano do mês.
- Usar `criar_proposta`/`decidir_proposta` (dependem do WhatsApp; aprovação é no Paperclip).
