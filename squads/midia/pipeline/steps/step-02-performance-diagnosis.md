---
execution: subagent
agent: analyst
inputFile: squads/midia/output/guardian-daily.md
outputFile: squads/midia/output/analyst-diagnosis.md
model_tier: powerful
---

# Step 02: Diagnóstico de Performance

## Context Loading

Load these files before executing:
- `squads/midia/output/guardian-daily.md` — consolidado de pacing e saúde do step 01
- `squads/midia/pipeline/data/fulldash-protocol.md` — checklist obrigatório do FullDash
- `squads/midia/pipeline/data/domain-framework.md` — KPIs por tipo de negócio, janelas e sinais (fadiga, saturação, gargalo, leilão, escala)
- `squads/midia/pipeline/data/quality-criteria.md` — critérios do Media Analyst
- `squads/midia/agents/analyst/tasks/daily-diagnosis.md` — tarefa executada neste step
- `squads/midia/_memory/learnings.md` — aprendizados anteriores (se existir)
- FullDash MCP: `plano_de_midia`, `metricas_plataforma`, `campanhas`, `top_criativos`, `otimizacoes`, `reunioes`, `analytics`

## Instructions

### Process
1. Ler o consolidado do Guardião e o checklist do FullDash; excluir da análise de performance clientes sem plano ou impedidos (citar no resumo).
2. Executar a tarefa `daily-diagnosis.md` para cada cliente com plano: KPI do plano por campanha, janelas 1d/3d/7d/14d/30d, rótulo "em maturação" para otimizações < 7 dias.
3. Aplicar os sinais do `domain-framework.md` e separar efeitos de mercado (leilão, sazonalidade) de problemas do cliente.
4. Escrever até 4 hipóteses por cliente com confiança e critério de confirmação/refutação, ordenadas por verba envolvida × distância da meta.
5. Listar oportunidades de escala e pedidos de dado/investigação.

## Output Format

The output MUST follow this exact structure:
```
# Diagnóstico de Performance — AAAA-MM-DD
Sync: ... · Fonte: FullDash
## Resumo (3 linhas)
## Por cliente
### <Cliente> (<tipo>) — KPI: <kpi> · meta <valor>
| Campanha | Objetivo | KPI 1d | 7d | 30d | vs meta | Freq 7d | CTR 7d vs 14d | Situação |
Hipóteses:
1. [confiança] o que aconteceu → por que importa → o que sugere · confirma se… · derruba se…
## Oportunidades de escala
## Pedidos de investigação/insumos
```

## Output Example

```
# Diagnóstico de Performance — 2026-12-09
Sync: 2026-12-09 07:31 · Fonte: FullDash

## Resumo
- Mundo Verde Meta: remarketing com ROAS 7d 6,4 (meta 4,0) e verba abaixo do ritmo — oportunidade de escala.
- Mapho Meta: "Leads – Implante Frio" com CPL 14d R$ 92 (meta R$ 45) após 2 otimizações sem efeito.
- CPM Meta subiu 18,3% em 7d em 5 de 6 contas: leilão de dezembro, não execução.

## Por cliente
### Mundo Verde (e-commerce) — KPI: ROAS · meta 4,0
| Campanha | Objetivo | ROAS 1d | 7d | 30d | vs meta | Freq 7d | CTR 7d vs 14d | Situação |
|---|---|---|---|---|---|---|---|---|
| Conversão – Remarketing | Vendas | 7,1 | 6,4 | 5,2 | +60,0% | 2,8 | 1,9% vs 2,0% | escala |
Hipóteses:
1. [Alta] ROAS 7d 60% acima da meta com 63 compras e pacing Meta −4,7 pp → verba disponível para escalar · confirma se ROAS 3d ≥ 5 · derruba se frequência > 3,5.

## Oportunidades de escala
- Mundo Verde · Remarketing (Alta).

## Pedidos de investigação
- Mapho: taxa de conversão da landing (sem GA4 vinculado no FullDash).
```

## Veto Conditions

Reject and redo if ANY of these are true:
1. Conclusão sobre campanha com otimização < 7 dias sem o rótulo "em maturação".
2. Recomendação de ação concreta (papel da Estratégia).
3. Número sem janela ou sem comparação com a meta do plano.

## Quality Criteria

- [ ] KPI do plano usado em cada campanha.
- [ ] Janelas 1d, 7d e 30d presentes para o KPI principal.
- [ ] Toda hipótese com confiança e critério de confirmação/refutação.
- [ ] Resumo de 3 linhas que se sustenta sozinho.
