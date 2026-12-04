---
task: "Revisar e Encaminhar"
order: 1
input: |
  - plan: squads/midia/output/strategist-plan.md (quando houver)
  - guardian: squads/midia/output/guardian-daily.md + alertas abertos
  - diagnosis: squads/midia/output/analyst-diagnosis.md
  - approvals: approvals do Paperclip (pendentes e decididos desde a última rodada)
  - approvals_log: squads/midia/_memory/approvals-log.md
output: |
  - routing: decisão por item (N1 → tarefa, N2 → approval, N3 → bloqueio, devolução)
  - approvals_log: atualizado
---

# Revisar e Encaminhar

Revisa cada recomendação e sugestão recebida, decide o caminho (N1/N2/N3 ou devolução), abre os Board Approvals no Paperclip e cria as tarefas de execução. Também processa approvals decididos pelo Head desde a última rodada.

## Process

1. **Decisões do Head primeiro**: para cada approval decidido (ou o `PAPERCLIP_APPROVAL_ID` que o acordou): `approved` → atribuir a tarefa vinculada a Igor Implementa com o id do approval; `revision_requested` → criar tarefa para Estela com o `decisionNote`; `rejected` → registrar motivo no backlog e encerrar. Pendente > 72h → cancelar e reavaliar.
2. Checklist do `fulldash-protocol.md` (sync > 24h → nada é encaminhado para execução, só approvals marcados "aguardar sync").
3. Para cada recomendação/sugestão: validar contra `quality-criteria.md` (Strategist) e contra plano, impedimentos e `otimizacoes` 14d. Falhou critério → devolver com o critério.
4. Resolver conflitos: duas ações na mesma entidade → manter a de maior prioridade, adiar a outra.
5. Classificar com `autonomy-rules.md`: N1 (dentro dos limites e fora da primeira semana) → tarefa direta a Igor; N2 → approval; N3 → bloquear com a regra citada.
6. Para N2: criar a tarefa de execução (não atribuída) e abrir `POST /api/companies/{companyId}/approvals` com `type: request_board_approval`, `issueIds: [tarefa]` e payload no formato de `output-examples.md`.
7. Atualizar `approvals-log.md` e escrever o roteamento.

## Output Format

```markdown
# Roteamento — AAAA-MM-DD HH:MM
## Decisões do Head processadas
| Approval | Decisão | Ação tomada |
## Itens revisados
| Item | Cliente | Resultado (N1/N2/N3/devolvido) | Motivo | Paperclip (tarefa/approval) |
## Conflitos resolvidos
## Devoluções (agente · critério · correção esperada)
```

## Output Example

> Use como referência de qualidade, não como modelo rígido.

```markdown
# Roteamento — 2026-12-08 09:45

## Decisões do Head processadas
| Approval | Decisão | Ação tomada |
|---|---|---|
| PC-APR-112 (Loctok · Google · negativar 14 termos) | approved | Tarefa TSK-311 atribuída a Igor Implementa (passo a passo manual Google) |
| PC-APR-114 (ABF Expo · Meta · novo público) | revision_requested: "reduzir verba do teste para R$ 50/dia" | Tarefa TSK-312 para Estela Estratégia |

## Itens revisados
| Item | Cliente | Resultado | Motivo | Paperclip |
|---|---|---|---|---|
| R1 Escalar remarketing (+33,3%) | Mundo Verde | N2 | Acima do limite de 20%/15% do N1 | PC-APR-118 + TSK-313 |
| R2 Remanejar prospecções (15%) | Mundo Verde | N2 (seria N1) | Primeira semana do squad: N1 vai para aprovação | PC-APR-119 + TSK-314 |
| R1 Pausar "Leads – Implante Frio" | Mapho | N2 | Pausar campanha inteira | PC-APR-120 + TSK-315 |
| Sugestão Guardião +15% diário | Canal Energia | bloqueado | Orçamento +15% em 2026-12-06, maturação até 2026-12-13 | — |
| Teste de lance | Itatiba Mall | devolvido | Sem prazo de avaliação (critério Strategist #1) | TSK-316 para Estela |

## Conflitos resolvidos
- Nenhum.

## Devoluções
- Estela Estratégia · Itatiba Mall teste de lance · falta prazo de avaliação e reversão · reenviar até qua 9h.
```

## Quality Criteria

- [ ] Todo approval decidido desde a última rodada foi processado.
- [ ] Todo N2 tem tarefa de execução vinculada ao approval.
- [ ] Todo bloqueio cita a regra de `autonomy-rules.md`.

## Veto Conditions

Refazer se QUALQUER condição for verdadeira:
1. Tarefa atribuída a Igor Implementa para N2 sem approval `approved`.
2. Item classificado como N1 durante a primeira semana do squad ou do cliente.
3. Recomendação em entidade em maturação encaminhada para execução.
