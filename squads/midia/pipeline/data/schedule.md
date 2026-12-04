# Agenda do Squad (routines do Paperclip)

Fuso: **America/Sao_Paulo**. Horário comercial = segunda a sexta, 8h às 19h.
Cada linha vira uma routine no Paperclip (gatilho `schedule` com `cronExpression` + `timezone`), atribuída ao agente indicado. `concurrencyPolicy: coalesce_if_active`, `catchUpPolicy: skip_missed`.

| Routine | Agente | Cron | Tarefa | Entregável |
|---|---|---|---|---|
| `guardian-pulso-comercial` | Gustavo Guardião | `0 8-19 * * 1-5` | `health-check` | Alerta só se houver mudança/anomalia |
| `guardian-pulso-fora` | Gustavo Guardião | `0 0,3,6,21 * * 1-5` | `health-check` | Idem |
| `guardian-pulso-fds` | Gustavo Guardião | `0 */3 * * 0,6` | `health-check` | Idem |
| `guardian-consolidado` | Gustavo Guardião | `0 7 * * *` | `daily-consolidation` | Relatório diário de pacing e saúde |
| `analyst-diagnostico` | Dora Dados | `0 8 * * *` | `daily-diagnosis` | Diagnóstico diário de performance |
| `learning-semanal` | Lúcia Lições | `30 7 * * 5` | `evaluate-optimizations` | Relatório semanal de aprendizado |
| `strategist-semanal` | Estela Estratégia | `0 9 * * 1` | `weekly-optimization-plan` (modo plano) | Plano semanal de otimização |
| `strategist-revisao` | Estela Estratégia | `0 9 * * 3` | `weekly-optimization-plan` (modo revisão) | Revisão intermediária |
| `supervisor-diario` | Sérgio Supervisão | `30 9 * * *` | `review-and-route` + `executive-report` | Relatório executivo diário (seg = revisão estratégica, qua = acompanhamento, sex = fechamento semanal) |
| `learning-mensal` | Lúcia Lições | `0 8 1 * *` | `evaluate-optimizations` (modo mensal) | Consolidação mensal |
| — | Igor Implementa | sem cron (`wakeOnDemand`) | `execute-change` | Acorda por atribuição de tarefa aprovada |

Notas:
- A cadência do Guardian (1h no comercial, 3h fora) foi decidida em 2026-12-04 no lugar dos 30 minutos do documento original, por custo. O sync do FullDash roda a cada 30 min, então o Guardian sempre lê dado com no máximo 30 min.
- Acionamento extraordinário: o Guardian e o Supervisor podem criar tarefa para Dora Dados ("investigar X"); o Supervisor pode criar tarefa para Estela ("intervenção extraordinária") quando houver evidência suficiente.
- Revisão trimestral de metodologia (Lúcia Lições): primeiro dia útil de jan/abr/jul/out, criada pelo Supervisor como tarefa.
