# Critérios de Qualidade do Squad

O Media Supervisor usa esta régua para aprovar ou devolver qualquer entregável. Critério **bloqueante** = devolve sem discutir.

## Para todo entregável

| # | Critério | Bloqueante |
|---|---|---|
| G1 | Cita o `ultimo_sync` do FullDash e respeita a regra de 24h | Sim |
| G2 | Cada cliente citado foi checado contra plano aprovado do mês e impedimentos | Sim |
| G3 | Cada campanha avaliada traz a última otimização registrada e a data (ou "nenhuma em 14 dias") | Sim |
| G4 | Nenhum número sem fonte (ferramenta FullDash ou conector) e período | Sim |
| G5 | Todo número tem comparação (plano, meta, período anterior ou benchmark) | Não |
| G6 | Sem qualificadores vagos ("bom", "ruim", "performando bem") — usar números | Não |
| G7 | Percentuais com 1 casa decimal; moeda em R$ com separador brasileiro | Não |
| G8 | Datas no formato AAAA-MM-DD | Não |

## Media Guardian
- Pacing de **todos** os clientes ativos com plano, com desvio em pp e projeção de fechamento.
- Cada alerta tem severidade (crítico / atenção / informativo), evidência, provável causa e se há otimização recente relacionada.
- Alerta crítico só quando bate um gatilho de `autonomy-rules.md` → "Escalada crítica".
- Rodada horária sem novidade termina em "sem alterações" — não repete alertas já abertos.

## Media Analyst
- Usa no mínimo as janelas 1d, 7d e 30d para o KPI principal de cada cliente.
- Cada hipótese traz evidência, confiança (Alta/Média/Baixa) e o que confirmaria/derrubaria a hipótese.
- Nenhuma conclusão sobre campanha em carência sem o rótulo "em maturação".

## Media Strategist
- Cada recomendação tem os 9 campos: ação, entidade, valor atual → proposto, justificativa com números, evidência, impacto esperado, confiança, risco, prazo de avaliação; mais nível de autonomia sugerido e reversão.
- Nenhuma recomendação viola maturação ou altera premissa do plano sem marcar N2.
- No máximo 5 recomendações por cliente por semana, ordenadas por prioridade.

## Media Supervisor
- Relatório executivo cabe em uma tela: até 5 decisões pedidas, até 5 riscos, resumo de pacing da agência.
- Toda pendência tem dono e próximo passo; nenhuma ocorrência sem encaminhamento.
- Verificação diária: toda execução das últimas 24h tem registro correspondente no FullDash.

## Media Executor
- Antes/depois conferidos na plataforma; registro no FullDash com todos os campos do padrão.
- Procedimento de reversão escrito para toda alteração.

## Media Learning
- Avalia apenas otimizações com prazo de avaliação vencido.
- Separa correlação de causalidade: marca "confundido" quando houve outra intervenção ou fator externo na mesma janela.
- Cada aprendizado tem n (quantas otimizações sustentam) e escopo (cliente/segmento/plataforma).
