# Framework Operacional — Gestão de Mídia Paga orientada ao Plano

O squad trabalha num ciclo fechado: **Plano → Monitorar → Diagnosticar → Decidir → Executar → Registrar → Aprender**. Cada etapa tem dono e cada passagem deixa rastro no FullDash ou no Paperclip.

## 1. Plano (fonte: FullDash)
O plano de mídia aprovado do mês define objetivo, KPI principal, verba por canal/campanha e período. O squad não "otimiza para o que acha melhor": otimiza para cumprir o plano com a melhor eficiência possível. Mudança de premissa do plano é sempre nível 2.

## 2. Monitorar — Gustavo Guardião
- **Pacing**: `% realizado` vs `% esperado pelo calendário`. Faixas: dentro (±5 pp), atenção (5–10 pp), fora (>10 pp). Projeção de fechamento = gasto até agora ÷ dias decorridos × dias do mês (ou a projeção do FullDash).
- **Saúde operacional**: saldo/pagamento, entrega (impressões zeradas), anúncios reprovados, picos de gasto (dia > 150% do diário planejado), tracking (conversões zeradas com cliques normais, queda > 50% de conversões vs média 7d com gasto estável).
- **Contexto**: toda anomalia é cruzada com `otimizacoes` dos últimos 3 dias — muitas "anomalias" são efeito de uma intervenção.

## 3. Diagnosticar — Dora Dados
- KPI principal por tipo de negócio: e-commerce → ROAS/CPA de compra; serviço/lead → CPL e taxa de conversão; evento → CPA de inscrição/credenciamento e custo por visitante qualificado.
- Janelas: 1d (alerta), 3d (sinal), 7d (decisão), 14d (tendência), 30d (contexto/sazonalidade).
- Sinais clássicos:
  - **Fadiga criativa**: frequência 7d > 3 (prospecção) com CTR caindo > 20% vs 14d e CPM estável.
  - **Saturação de público**: alcance estagnado + frequência subindo + CPM subindo.
  - **Gargalo de conversão**: CTR estável/subindo e taxa de conversão caindo → problema pós-clique (página, oferta, tracking).
  - **Leilão**: CPM/CPC subindo em todo o canal ao mesmo tempo → fator externo (sazonalidade, concorrência).
  - **Oportunidade de escala**: CPA/CPL ≥ 20% melhor que a meta por 7d com pacing abaixo do esperado.
- Confiança: Alta (≥ 7 dias consistentes + volume ≥ 30 conversões), Média (3–6 dias ou 10–29 conversões), Baixa (< 3 dias ou < 10 conversões).

## 4. Decidir — Estela Estratégia + Sérgio Supervisão
- Cada recomendação: hipótese → ação → evidência → impacto esperado → confiança → risco → prazo de avaliação → nível de autonomia → reversão.
- Priorização: impacto (verba envolvida × distância da meta) × confiança ÷ esforço.
- Respeitar maturação (7 dias; 14 para lance/público) e fases de aprendizado (Meta: ~50 eventos/semana por conjunto; Google: 1–2 semanas após mudança de estratégia de lance).
- Testes A/B: uma variável por vez, critério de sucesso e duração definidos antes.
- Supervisor classifica N1/N2/N3 (ver `autonomy-rules.md`) e elimina conflitos (duas mudanças na mesma entidade na mesma semana).

## 5. Executar — Igor Implementa
- Só executa tarefa com ordem do Supervisor (N1) ou approval aprovado (N2).
- Pré-checagem: reconsulta FullDash (plano, impedimento, otimizações das últimas 24h) e lê o estado atual na plataforma; se o "antes" divergir do previsto, para e devolve.
- Pós-checagem: relê a entidade na plataforma para confirmar o "depois".

## 6. Registrar
- `registrar_otimizacao` imediatamente após cada intervenção, no padrão de `fulldash-protocol.md`.
- Comentário na tarefa do Paperclip com o mesmo conteúdo.

## 7. Aprender — Lúcia Lições
- Para cada otimização com prazo de avaliação vencido: comparar KPI na janela pós (mesmo nº de dias) vs pré, descontando sazonalidade e intervenções simultâneas.
- Veredito: funcionou / neutro / piorou / inconclusivo (confundido).
- Padrões por cliente, segmento (varejo, imobiliário, eventos/feiras, serviços, e-commerce), plataforma, objetivo e tipo de otimização.
- Benchmarks internos (CPM, CPC, CTR, CPL, CPA, ROAS por segmento e plataforma) atualizados mensalmente.
