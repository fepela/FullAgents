---
task: "Diagnóstico Diário de Performance"
order: 1
input: |
  - guardian_daily: squads/midia/output/guardian-daily.md
  - fulldash: plano aprovado, métricas por plataforma, otimizações 14d, reuniões recentes
  - learnings: squads/midia/_memory/learnings.md
  - focus: (opcional) cliente/tema de uma investigação extraordinária
output: |
  - diagnosis: diagnóstico por cliente com tendências, riscos, oportunidades e hipóteses
---

# Diagnóstico Diário de Performance

Avalia a performance de cada cliente ativo contra o plano aprovado, em múltiplas janelas, e entrega hipóteses priorizadas para o Supervisor e a Estratégia. Em acionamento extraordinário, faz o mesmo processo só para o foco pedido, com mais profundidade.

## Process

1. Checklist do `fulldash-protocol.md`; ler o consolidado das 7h do Guardião.
2. Para cada cliente com plano: identificar objetivo e KPI principal por campanha no `plano_de_midia` (e-commerce → ROAS/CPA; lead → CPL/conversão; evento → CPA de inscrição).
3. Coletar via `metricas_plataforma`/`campanhas` as janelas 1d, 3d, 7d, 14d e 30d do KPI e dos indicadores de apoio (CPM, CPC, CTR, frequência, alcance, taxa de conversão).
4. Ler `otimizacoes` 14d e marcar entidades em maturação.
5. Aplicar os sinais do `domain-framework.md` (fadiga, saturação, gargalo, leilão, escala) e cruzar com `learnings.md`.
6. Escrever hipóteses (máx. 4 por cliente) com evidência, confiança e confirmação/refutação; ordenar por verba envolvida × distância da meta.

## Output Format

```markdown
# Diagnóstico de Performance — AAAA-MM-DD
Sync: ... · Fonte: FullDash
## Resumo (3 linhas)
## Por cliente
### <Cliente> (<tipo de negócio>) — KPI: <kpi> · meta <valor>
| Campanha | Objetivo | KPI 1d | 7d | 30d | vs meta | Freq 7d | CTR 7d vs 14d | Situação |
Hipóteses:
1. [confiança] o que aconteceu → por que importa → o que sugere · confirma se… · derruba se…
## Oportunidades de escala
## Pedidos de investigação/insumos
```

## Output Example

> Use como referência de qualidade, não como modelo rígido.

```markdown
# Diagnóstico de Performance — 2026-12-09
Sync: 2026-12-09 07:31 · Fonte: FullDash

## Resumo
- Mundo Verde Meta: remarketing com ROAS 7d 6,4 (meta 4,0) e verba abaixo do ritmo — oportunidade de escala.
- Mapho Meta: "Leads | Implante Frio" com CPL 14d R$ 92 (meta R$ 45) após 2 otimizações sem efeito.
- CPM Meta subiu 18,3% em 7d em 5 de 6 contas: efeito de leilão de dezembro, não de execução.

## Por cliente
### Mundo Verde (e-commerce) — KPI: ROAS · meta 4,0
| Campanha | Objetivo | ROAS 1d | 7d | 30d | vs meta | Freq 7d | CTR 7d vs 14d | Situação |
|---|---|---|---|---|---|---|---|---|
| Conversão – Remarketing | Vendas | 7,1 | 6,4 | 5,2 | +60,0% | 2,8 | 1,9% vs 2,0% | escala |
| Conversão – Prospecção | Vendas | 2,9 | 3,6 | 3,8 | −10,0% | 1,7 | 1,1% vs 1,3% | atenção |
Hipóteses:
1. [Alta] Remarketing tem ROAS 7d 60% acima da meta com 63 compras e pacing Meta −4,7 pp → há verba disponível para escalar · confirma se ROAS 3d ≥ 5 · derruba se frequência > 3,5.
2. [Média] Prospecção com CTR −15,4% (7d vs 14d) e CPM +18% → leilão de dezembro + início de fadiga · confirma se CTR seguir caindo 3d · derruba se CTR estabilizar com CPM alto.

### Mapho (serviço) — KPI: CPL · meta R$ 45
| Campanha | Objetivo | CPL 1d | 7d | 30d | vs meta | Freq 7d | CTR 7d vs 14d | Situação |
|---|---|---|---|---|---|---|---|---|
| Leads – Implante Frio | Leads | R$ 110 | R$ 95 | R$ 81 | +111,1% | 2,1 | 0,6% vs 0,7% | crítico |
Hipóteses:
1. [Média] Duas otimizações (2026-11-20 criativo, 2026-11-27 público) sem efeito em 12 dias → problema de oferta/página, não de mídia · confirma se taxa de conversão da página < 3% · derruba se CTR subir com novo criativo.

## Oportunidades de escala
- Mundo Verde · Remarketing (Alta).

## Pedidos de investigação
- Mapho: taxa de conversão da landing no GA4 (sem GA4 vinculado no FullDash).
```

## Quality Criteria

- [ ] KPI do plano usado para cada campanha (não um KPI genérico).
- [ ] Toda hipótese com confiança e critério de confirmação/refutação.
- [ ] Fatores de mercado (leilão/sazonalidade) separados de problemas do cliente.

## Veto Conditions

Refazer se QUALQUER condição for verdadeira:
1. Conclusão sobre campanha com otimização < 7 dias sem o rótulo "em maturação".
2. Recomendação de ação concreta (é papel da Estratégia).
3. Número sem janela ou sem comparação com a meta.
