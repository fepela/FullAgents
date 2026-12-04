---
task: "Avaliar Otimizações e Consolidar Aprendizados"
order: 1
input: |
  - fulldash: otimizações dos últimos 60 dias + métricas das entidades afetadas
  - approvals_log: squads/midia/_memory/approvals-log.md (impacto esperado e prazo de avaliação)
  - learnings: squads/midia/_memory/learnings.md
  - benchmarks: squads/midia/_memory/benchmarks.md
  - mode: semanal | mensal | trimestral
output: |
  - learning_report: vereditos, padrões, recorrências negativas, propostas de melhoria
  - learnings/benchmarks: arquivos de memória atualizados
---

# Avaliar Otimizações e Consolidar Aprendizados

Avalia as otimizações maduras, consolida padrões e devolve ao squad conhecimento acionável. Semanal: vereditos e padrões da semana. Mensal: benchmarks internos. Trimestral: revisão da metodologia e das réguas.

## Process

1. Listar otimizações (`otimizacoes` 60d) cujo prazo de avaliação venceu e que ainda não têm veredito em `learnings.md`.
2. Para cada uma: janela pré e pós de mesma duração; KPI do plano da entidade; comparar com o esperado no registro/approval.
3. Checar confundidores: outras otimizações na entidade/conta na janela, mudança de oferta (reuniões), feriado, variação de CPM do canal na carteira (leilão).
4. Veredito: funcionou (atingiu ≥ 80% do impacto esperado) / neutro / piorou / inconclusivo (confundido ou volume baixo).
5. Agregar por tipo de otimização × segmento × plataforma: taxa de sucesso, n; marcar recorrências negativas (3+ falhas no mesmo escopo).
6. Mensal: recalcular benchmarks internos (CPM, CPC, CTR, CPL, CPA, ROAS) por segmento e plataforma. Trimestral: propor ajustes de régua e de metodologia.
7. Atualizar `learnings.md`/`benchmarks.md` e escrever o relatório.

## Output Format

```markdown
# Aprendizado — semana AAAA-Www (modo: ...)
## Vereditos
| Otimização | Cliente · veículo | Tipo | Esperado | Pré → Pós | Veredito | Confiança | Confundidores |
## Padrões (tipo × segmento × plataforma)
| Padrão | n | Taxa de sucesso | Escopo | Confiança |
## Recorrências negativas (para a Estratégia)
## Propostas de melhoria (para o Supervisor → Head)
```

## Output Example

> Use como referência de qualidade, não como modelo rígido.

```markdown
# Aprendizado — semana 2026-W51 (modo: semanal)

## Vereditos
| Otimização | Cliente · veículo | Tipo | Esperado | Pré → Pós (7d) | Veredito | Confiança | Confundidores |
|---|---|---|---|---|---|---|---|
| PC-APR-118 (2026-12-08) | Mundo Verde · meta | Orçamento +33% | ROAS ≥ 5,0 | 6,4 → 5,6 | funcionou | Média | CPM Meta +12% na carteira |
| PC-APR-120 (2026-12-08) | Mapho · meta | Pausar campanha | CPL conta ≤ R$ 60 | R$ 79 → R$ 71 | neutro | Baixa | volume 23 leads |
| N1 2026-12-06 | Canal Energia · google | Orçamento +15% | pacing −5 pp | −11,0 → −9,8 pp | neutro | Média | nenhum |
| PC-APR-119 (2026-12-08) | Mundo Verde · meta | Remanejamento 15% | CPA −10% | R$ 71 → R$ 62 | funcionou | Média | nenhum |

## Padrões
| Padrão | n | Taxa de sucesso | Escopo | Confiança |
|---|---|---|---|---|
| Aumento ≤ 20% em campanha com ROAS ≥ 1,5× meta mantém ROAS ≥ meta | 6 | 83,3% | e-commerce · meta | Média |
| +15% de orçamento não corrige pacing com desvio > 10 pp | 4 | 25,0% | serviços · google | Média |

## Recorrências negativas
- Ajuste de público em campanhas de lead frio (Mapho): 0 de 3 com efeito. Antes de nova troca de público, testar oferta/página.

## Propostas de melhoria
1. Desvio de pacing > 10 pp: permitir N1 até +25% (hoje 15%) quando a projeção ficar ≤ 100% do plano. Decisão do Head.
```

## Quality Criteria

- [ ] Somente otimizações com prazo de avaliação vencido.
- [ ] Toda avaliação com janela pré/pós comparável e confundidores checados.
- [ ] Todo padrão com n, taxa, escopo e confiança.

## Veto Conditions

Refazer se QUALQUER condição for verdadeira:
1. Veredito "funcionou/piorou" com outra intervenção na mesma entidade e janela não marcada como confundidor.
2. Aprendizado generalizado para a carteira com n < 3 ou de um único cliente.
3. Otimização ainda em maturação avaliada.
