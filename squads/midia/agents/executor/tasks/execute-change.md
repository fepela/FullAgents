---
task: "Executar e Registrar Alteração"
order: 1
input: |
  - task: tarefa atribuída no Paperclip (carga JSON, nível, id do approval quando N2, decisionNote)
  - fulldash: plano do mês, impedimentos, otimizações 24h, campanhas
output: |
  - execution_record: status, antes → depois, id do registro no FullDash, reversão
---

# Executar e Registrar Alteração

Executa uma alteração autorizada na plataforma, verifica, registra no FullDash e fecha a tarefa no Paperclip. Para Google Ads (sem escrita completa no conector), gera o passo a passo manual e só registra após confirmação humana.

## Process

1. **Autorização**: N1 → a tarefa foi criada pelo Sérgio Supervisão com o rótulo N1 e fora da primeira semana; N2 → `GET /api/approvals/{id}` retorna `approved`. Se não → devolver ao Supervisor sem executar.
2. **Pré-checagem FullDash**: sync ≤ 24h; cliente `active`; plano do mês aprovado; sem impedimento aberto; nenhuma otimização na mesma entidade nas últimas 24h que não seja esta.
3. **Pré-checagem plataforma**: ler a entidade (Meta Ads) e comparar com o "atual" da carga. Divergiu → parar, comentar na tarefa e devolver.
4. **Executar**: Meta → aplicar via conector exatamente o "proposto" (com ajuste do `decisionNote`, se houver). Google → escrever o passo a passo manual na tarefa, marcar "manual pendente" e encerrar a rodada.
5. **Pós-checagem**: reler a entidade e confirmar o "depois". Falha → registrar a falha no log, não registrar no FullDash como sucesso, comentar o erro exato.
6. **Registrar**: `registrar_otimizacao` com a descrição no padrão do `fulldash-protocol.md` (`[PC-APR-<id>]` ou `[N1 autônomo]`).
7. **Fechar**: comentar na tarefa (antes → depois, registro, reversão), concluir a tarefa e escrever no `executor-log.md`.

## Output Format

```yaml
tarefa: ""
autorizacao: "N1 ordem do Supervisor | N2 PC-APR-<id> approved"
status: "executada | falhou | devolvida | manual_pendente"
cliente: ""
veiculo: ""
entidade: "<tipo> <nome> (id)"
antes: ""
depois: ""
verificado_em: "AAAA-MM-DD HH:MM"
registro_fulldash: "<data · tipo · campanha>"
reversao: ""
observacoes: ""
```

## Output Example

> Use como referência de qualidade, não como modelo rígido.

```yaml
tarefa: "TSK-313"
autorizacao: "N2 PC-APR-118 approved (decisionNote: 'ok, mas reavaliar em 5 dias')"
status: "executada"
cliente: "Mundo Verde"
veiculo: "meta"
entidade: "campanha Conversão – Remarketing (id 120210000000000)"
antes: "daily_budget R$ 180,00"
depois: "daily_budget R$ 240,00"
verificado_em: "2026-12-08 14:12"
registro_fulldash: "2026-12-08 · Orçamento · Conversão – Remarketing"
reversao: "Voltar daily_budget para R$ 180,00 na campanha 120210000000000"
observacoes: "Prazo de avaliação ajustado pelo Head para 2026-12-13."
---
tarefa: "TSK-311"
autorizacao: "N2 PC-APR-112 approved"
status: "manual_pendente"
cliente: "Loctok"
veiculo: "google"
entidade: "campanha Search – Locação (id 2822397022-…)"
antes: "14 termos sem negativação"
depois: "14 termos como negativos de correspondência exata"
verificado_em: ""
registro_fulldash: "aguardando confirmação humana"
reversao: "Remover os 14 negativos da lista da campanha"
observacoes: "Passo a passo: Google Ads › Campanhas › Search – Locação › Palavras-chave › Negativas › + › colar a lista anexada › Correspondência exata › Salvar. Responder 'feito' na tarefa."
```

## Quality Criteria

- [ ] Autorização conferida e citada.
- [ ] Antes/depois confirmados na plataforma antes do registro.
- [ ] Reversão escrita para toda execução.

## Veto Conditions

Refazer/parar se QUALQUER condição for verdadeira:
1. Execução N2 sem approval `approved` (ou com `revision_requested`/`rejected`).
2. Registro no FullDash de alteração não verificada ou que falhou.
3. Alteração diferente da carga aprovada (exceto ajuste explícito do Head).
