---
execution: inline
agent: executor
inputFile: squads/midia/output/head-decisions.md
outputFile: squads/midia/output/executor-log.md
---

# Step 06: Executar e Registrar

## Context Loading

Load these files before executing:
- `squads/midia/output/head-decisions.md` — decisões do Head no checkpoint do step 05
- `squads/midia/output/supervisor-routing.md` — ordens N1 e cargas de execução
- `squads/midia/output/strategist-plan.md` — cartões originais com a carga JSON
- `squads/midia/pipeline/data/fulldash-protocol.md` — padrão da descrição do `registrar_otimizacao`
- `squads/midia/pipeline/data/autonomy-rules.md` — nível 3 e regras de segurança
- `squads/midia/agents/executor/tasks/execute-change.md` — tarefa executada neste step
- FullDash MCP: `listar_clientes`, `plano_de_midia`, `impedimentos`, `otimizacoes`, `registrar_otimizacao`
- Conector Meta Ads (escrita)

## Instructions

### Process
1. Montar a lista de execução: decisões `aprovada` e `aprovada_com_ajuste` (com o ajuste aplicado) + ordens N1 do roteamento. `revisao` e `rejeitada` não executam.
2. **Antes de qualquer escrita na plataforma**, mostrar ao Head a lista final (entidade, antes → depois) e confirmar com AskUserQuestion — execução em conta real é irreversível sem a reversão.
3. Para cada item, seguir a tarefa `execute-change.md`: pré-checagem FullDash e plataforma, executar (Meta) ou gerar passo a passo (Google), pós-checagem, `registrar_otimizacao` com o padrão do protocolo (origem: "aprovado pelo Head em execução manual AAAA-MM-DD").
4. Falha ou divergência do "antes": parar o item, registrar no log, não registrar sucesso no FullDash.
5. Escrever o log no formato abaixo.

## Output Format

The output MUST follow this exact structure:
```
# Log de Execução — AAAA-MM-DD HH:MM
| # | Cliente · veículo | Entidade (id) | Antes → depois | Status | Registro FullDash | Reversão |
## Passos manuais pendentes (Google)
## Falhas e devoluções
```

## Output Example

```
# Log de Execução — 2026-12-08 14:20
| # | Cliente · veículo | Entidade (id) | Antes → depois | Status | Registro FullDash | Reversão |
|---|---|---|---|---|---|---|
| 1 | Mundo Verde · meta | campanha Conversão – Remarketing (120210000000000) | R$ 180 → R$ 240/dia | executada 14:12 | 2026-12-08 · Orçamento | voltar para R$ 180/dia |
| 2 | Mundo Verde · meta | campanha Prospecção – Interesses (120210000000111) | R$ 200 → R$ 170/dia | executada 14:15 | 2026-12-08 · Orçamento | voltar para R$ 200/dia |
| 3 | Mundo Verde · meta | campanha Prospecção – Lookalike 1% (120210000000222) | R$ 150 → R$ 180/dia | executada 14:16 | 2026-12-08 · Orçamento | voltar para R$ 150/dia |

## Passos manuais pendentes (Google)
- Nenhum.

## Falhas e devoluções
- Nenhuma. Mapho "Leads – Implante Frio" não executado (Head pediu revisão).
```

## Veto Conditions

Reject and redo if ANY of these are true:
1. Item executado sem decisão `aprovada`/`aprovada_com_ajuste` ou ordem N1 válida.
2. Registro no FullDash de alteração não verificada na plataforma.
3. Alteração diferente da aprovada (exceto o ajuste do Head).

## Quality Criteria

- [ ] Confirmação final do Head antes da primeira escrita na plataforma.
- [ ] Antes/depois verificados na plataforma, com ids.
- [ ] Todo item executado tem registro no FullDash e reversão.
- [ ] Itens Google com passo a passo manual e sem registro até confirmação humana.
