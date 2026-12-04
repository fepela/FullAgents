# Research Brief — Squad de Mídia da Full Connect Key

## Fontes usadas na criação do squad (2026-12-04)
1. **Especificação do squad** enviada pelo Felipe (Sócio e CTO): papéis 00–07 (FullDash, Guardian, Analyst, Strategist, Supervisor, Executor, Learning, Head de Performance), frequências e entregáveis.
2. **Wiki do FullDash** (MCP `wiki`), seções `time-de-agentes`, `fila-de-aprovacoes`, `otimizacoes`, `sync`, `mcp`: regras de autonomia de 29/11/2026, segurança (carência 7 dias, sync > 24h), limitação do Google Ads, sync a cada 30 minutos via GitHub Actions.
3. **Documentação do Paperclip** (docs.paperclip.ing; agentcompanies.io): org chart com `reportsTo`, routines com `cronExpression` + `timezone`, Board Approval `request_board_approval`, despertar do solicitante com `PAPERCLIP_APPROVAL_ID`/`PAPERCLIP_APPROVAL_STATUS`, adapter `claude_local`, pacote `COMPANY.md`/`AGENTS.md`/`TASK.md`.
4. **Best-practice do opensquad** `data-analysis.md`: insight acima de dado cru, contexto obrigatório, confiança em todo achado, escalada de anomalias.
5. **Conhecimento de domínio de mídia paga** (Meta Ads e Google Ads): fase de aprendizado, fadiga criativa, saturação, maturação de estratégia de lance, pacing.
6. **Site da agência** (fullconnectkey.com.br): Método S&M, Ecossistema Full (FullMix, FullDash, FullLeads, FullMatch, FullHub), segmentos varejo, imobiliário e feiras/eventos.

## Decisões de arquitetura (2026-12-04)
- Runtime de produção: **Paperclip** (routines acordam os agentes; board aprova). Opensquad: autoria e execução manual.
- Aprovação **somente no Paperclip**; sem WhatsApp. Fila de propostas do FullDash não usada.
- Autonomia em 3 níveis (wiki), primeira semana tudo em aprovação.
- Guardian: 1h no horário comercial, 3h fora.
- Instruções versionadas neste repositório (GitHub privado).

## Vocabulário profissional
Pacing, % realizado × % esperado, desvio em pontos percentuais, projeção de fechamento, verba parada, CPM, CPC, CTR, CPL, CPA, ROAS, taxa de conversão, frequência, alcance, fase de aprendizado, maturação, fadiga criativa, saturação de público, leilão, estratégia de lance, remanejamento, impedimento, plano aprovado, janela de avaliação, confiança, reversão.

## Termos proibidos (sinais de análise amadora)
"Performando bem/mal" sem número · "Viralizou" · "O algoritmo não gostou" · "Bombou" · "Sempre funciona" · "Certeza" para hipótese.

## Clientes no FullDash na criação (2026-12-04)
ABF Expo (evento), BWP (pausado), Canal Energia (serviço), FiSA 2027 (evento, sem contas), Franquias Brasil (serviço, sem contas), Itatiba Mall (serviço, Meta), Loctok (serviço, Google), Mapho (serviço, Google + Meta), Mundo Verde (e-commerce, Google + Meta). A lista é sempre relida do FullDash — cliente novo com plano aprovado entra sozinho.
