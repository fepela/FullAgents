# Pacote Paperclip — Squad de Mídia da Full Connect Key

Este pacote leva para o Paperclip o squad definido em `squads/midia/` (opensquad). A fonte das instruções detalhadas continua sendo `squads/midia/`; os `AGENTS.md` daqui são o resumo operacional que o Paperclip injeta em cada agente.

```
paperclip/
├── COMPANY.md                         empresa, board, organograma, regras gerais
├── agents/<slug>/AGENTS.md            supervisor (reportsTo: null), guardian, analyst,
│                                      strategist, executor, learning (reportsTo: supervisor)
├── skills/fulldash-protocol/SKILL.md  checklist FullDash + registro de otimização
├── skills/autonomia-e-aprovacoes/SKILL.md  N1/N2/N3 + Board Approval
└── setup/routines.json                9 routines (cron + fuso America/Sao_Paulo)
```

## Implantação (ordem sugerida)

1. **Pré-visualizar a importação**
   `paperclipai company import <owner>/FullAgents/paperclip --dry-run`
   (ou caminho local). Conferir se os 6 agentes, o `reportsTo` e as 2 skills foram reconhecidos.
2. **Importar** sem `--dry-run`, com `--target new`. Agentes importados começam com heartbeat desligado ("start paused").
3. **Projeto/workspace**: criar um projeto apontando para o repositório FullAgents (os agentes leem `squads/midia/` e escrevem em `squads/midia/output/` e `squads/midia/_memory/`).
4. **Adapter** de cada agente: `claude_local` (Claude Code). Sugestão:
   | Agente | model | effort | Observação |
   |---|---|---|---|
   | supervisor | claude-opus-5-5 | high | decide e redige para o Head |
   | strategist | claude-opus-5-5 | high | |
   | analyst | claude-sonnet-5-5 | medium | |
   | learning | claude-sonnet-5-5 | medium | |
   | executor | claude-sonnet-5-5 | medium | único com escrita em plataforma |
   | guardian | claude-haiku-5-5 | low | rodada enxuta, ~100 execuções/semana |
   O Paperclip agora cria agentes Claude Code no **Paperclip Runner** por padrão; use `runner: legacy` se precisar do adapter clássico.
5. **Conectores (MCP)** por agente — princípio do menor privilégio:
   | Conector | guardian | analyst | strategist | supervisor | executor | learning |
   |---|---|---|---|---|---|---|
   | FullDash (leitura) | ✔ | ✔ | ✔ | ✔ | ✔ | ✔ |
   | FullDash `registrar_otimizacao` | — | — | — | — | ✔ | — |
   | Meta Ads leitura | ✔ | ✔ | ✔ | — | ✔ | ✔ |
   | **Meta Ads escrita** | — | — | — | — | ✔ | — |
   | API do Paperclip (approvals) | ✔ (alerta) | — | — | ✔ | ✔ (consulta) | — |
6. **Routines**: criar as 9 de `setup/routines.json` (API de Routines ou `paperclipai routine`), trocando `assigneeAgent` pelo id real, com `status: paused`.
7. **Executor**: sem routine; `runtimeConfig.heartbeat` com `enabled: false` e `wakeOnDemand: true` (acorda por atribuição).
8. **Orçamentos** (`budgetMonthlyCents`) por agente — recomendado, pelo risco de loop de heartbeat consumir tokens.
9. **Go-live**: preencher a data em `squads/midia/_memory/memories.md` → "Técnico", ativar routines e agentes. A primeira semana roda toda em aprovação.

## ⚠️ Segurança

- O adapter `claude_local` vem com `dangerouslySkipPermissions: true` por padrão: o agente usa as ferramentas dos conectores **sem pedir confirmação**. Por isso, a escrita no Meta Ads deve estar habilitada **somente** para o Igor Implementa, e a barreira real passa a ser: (a) só ele tem a ferramenta de escrita; (b) ele confere o approval `approved` pela API antes de agir; (c) orçamentos por agente.
- O Paperclip não guarda segredos no pacote; configure tokens (FullDash, Meta Ads, API do Paperclip) como secret refs.

## O que NÃO foi possível confirmar na documentação (verificar no `--dry-run`)

1. **`.paperclip.yaml`**: o schema do sidecar não está documentado publicamente (o spec do repositório retornou 404). Por isso este pacote não inclui o arquivo: adapter, ambiente e orçamentos são configurados na UI/API após a importação (passos 4, 5 e 8). Sugestão: depois de configurar, rodar `paperclipai company export` e versionar o `.paperclip.yaml` gerado aqui.
2. **Routines dentro do pacote**: o Paperclip exporta routines como `tasks/<slug>/TASK.md` recorrentes, mas o formato (cron × `startsAt`) não está confirmado; por isso elas estão em `setup/routines.json` para criação via API.
3. **Como conectar MCP a um agente**: página `/how-to/add-mcp-server-to-agent/` não foi lida; conferir na instância.
4. **Autenticação do agente na API de approvals** (token do agente): conferir na instância.
5. **Campo `role`** no `AGENTS.md`: não incluído por falta de confirmação; usar `title`.

## Onde cada coisa do documento original foi parar

| Documento original | Onde está |
|---|---|
| 00 FullDash — cérebro central | skill `fulldash-protocol` + `squads/midia/pipeline/data/fulldash-protocol.md` |
| 01–06 agentes | `agents/*/AGENTS.md` + `squads/midia/agents/*.agent.md` + tarefas |
| 07 Head de Performance | board do Paperclip (humano) |
| Frequências | `setup/routines.json` + `squads/midia/pipeline/data/schedule.md` |
| Aprovações | Board Approval (`request_board_approval`) — skill `autonomia-e-aprovacoes` |
| Registro de alterações | `registrar_otimizacao` no FullDash, com id do approval |
