# Protocolo FullDash — Cérebro Central de Mídia

> Regra zero do squad: **nenhum agente analisa, recomenda ou executa nada sem antes consultar o FullDash.**
> O FullDash é a fonte oficial do que o cliente aprovou e a memória de tudo o que já foi feito nas contas.

## 1. O que o FullDash guarda

| Informação | Ferramenta MCP | Uso no squad |
|---|---|---|
| Clientes ativos, contas de anúncio e ids que o conector espera | `listar_clientes` | Ponto de partida de toda rodada. Meta sem `act_`, Google sem hífens. Nunca procurar conta pelo nome. |
| Plano de mídia aprovado do mês (versão mais recente), contexto do plano, campanhas, objetivos, orçamento líquido e período | `plano_de_midia` | Define o que é "certo". Toda análise é feita contra o plano, nunca contra a opinião do agente. |
| Pacing: planejado × gasto, % realizado × % esperado, desvio em pontos, projeção de fechamento, verba parada | `pacing` | Saúde financeira. Sem cliente = agência inteira. |
| Impedimentos abertos (PI não liberada, plano não aprovado, conta sem crédito, pausa pedida pelo cliente…) | `impedimentos` | Cliente com impedimento é **cobrança pendente**, não erro de mídia. Nível 3: não mexer. |
| Histórico de otimizações (o que mudou, quando, por quê, origem) | `otimizacoes` | Evita decisão conflitante, alteração repetida e avaliação prematura. |
| Métricas por plataforma (Meta, Google, GA4) | `metricas_plataforma`, `campanhas`, `top_campanhas`, `top_criativos`, `gasto_diario`, `analytics`, `visao_geral` | Performance com janelas de 1, 3, 7, 14 e 30 dias. |
| Reuniões e combinados com o cliente | `reunioes`, `reuniao` | Contexto qualitativo: pedidos do cliente, sazonalidade, mudanças de oferta. |
| Regras do sistema (pacing, resultado por objetivo, tipos de cliente) | `wiki` | Dúvida sobre como um número é calculado. A seção `time-de-agentes` guarda as réguas de autonomia. |
| Registro de alteração | `registrar_otimizacao` | **Toda** alteração feita numa campanha, por agente ou humano, termina aqui. |

## 2. Checklist obrigatório antes de qualquer análise ou ação

Todo agente executa, na ordem, e cita no seu entregável o que encontrou:

1. **Frescor do dado** — ler `ultimo_sync` da resposta. Se tiver mais de 24 horas: a rodada **só analisa e reporta**; ninguém executa nada.
2. **Escopo** — `listar_clientes`: o cliente está `active`? Tem a conta da plataforma em questão?
3. **Plano aprovado** — `plano_de_midia` do mês corrente. Sem plano aprovado no mês: nível 3 (não mexer), apenas reportar.
4. **Impedimentos** — `impedimentos(cliente)`. Impedimento aberto: nível 3 (não mexer); tratar como cobrança.
5. **Histórico recente** — `otimizacoes(cliente, from = hoje − 14 dias)`. Para cada campanha que você vai avaliar, anote a última intervenção e a data.
6. **Maturação** — se a campanha recebeu intervenção há menos de 7 dias, ou está em fase de aprendizado, ela está em **carência**: não avaliar resultado da intervenção como definitivo e não propor nova alteração do mesmo tipo.

## 3. Como registrar uma alteração (`registrar_otimizacao`)

Campos: `cliente`, `veiculo` (meta | google | linkedin | tiktok), `campanha` (id/nome do sync ou `"Conta"`; `campanha_livre: true` para conjunto/grupo/anúncio), `tipo`, `descricao`, `data`.

Tipos válidos: Orçamento · Lance / Bidding · Público / Segmentação · Criativo · Palavra-chave · Copy / Texto do anúncio · Página de destino · Estrutura / Nova campanha · Pausar · Ativar · Outro.

A `descricao` segue sempre este padrão (uma linha por item):

```
[PC-APR-<id do approval no Paperclip> | N1 autônomo] <ação em uma frase>
Entidade: <campanha/conjunto/anúncio> (id <id>)
Antes: <configuração anterior>  →  Depois: <nova configuração>
Justificativa: <motivo com número e período>
Resultado esperado: <métrica, alvo e prazo de avaliação>
Aprovado por: <Head de Performance via Paperclip | regra de nível 1 (wiki time-de-agentes)>
Executado por: Igor Implementa (Media Executor) em <AAAA-MM-DD HH:MM>
Reversão: <como desfazer>
```

## 4. O que o FullDash **não** faz

- O FullDash é **somente leitura nas plataformas**. Quem altera campanha é o Media Executor, pelo conector da plataforma (Meta Ads). O FullDash só recebe o registro.
- A fila de propostas do FullDash (`criar_proposta`, `decidir_proposta`) **não é usada** por este squad: as aprovações acontecem no Paperclip (decisão de 2026-12-04). Se o FullDash passar a aceitar o id do approval do Paperclip, a fila pode voltar a ser espelhada.
- Aprendizados: o FullDash ainda não tem ferramenta de escrita para aprendizados. Até ter, o Media Learning grava em `squads/midia/_memory/learnings.md` (repositório) e o Supervisor resume no relatório executivo.

## 5. Nunca

- Inventar número que o FullDash não trouxe ("se o sync não trouxe, a tela fica vazia" — e o relatório também).
- Avaliar performance sem olhar o plano aprovado do mês.
- Propor ou executar mudança sem ler as otimizações dos últimos 14 dias.
- Deixar uma alteração sem registro.
