# Marketing Instagram + Google Business Profile — Etapas 0 a 3

Data: 28/11/2026. Fase atual: **publicação manual pelo Metricool Free**. Nenhuma publicação automática existe.

## Backups (antes de qualquer alteração)
Pasta `backups/2026-11-28-pre-etapas-0-3/`:
- `wf_P38xKy61FxiUD117_fabrica.json` — Fábrica, versão `77b2b781-87d6-485a-81d9-ed679c1f50ce`
- `wf_soOcWC2OnTDiPHM5_central.json` — Central, versão `78cb0c32-18b8-44e2-9ff7-7b7f2e36709d`
- `datatable_marketing_imobiliario_historico.json` — registro TESTE-001 (id 1)
- `executions_state.json` — estado das execuções 3 e 9 e do nó HTTP vazio

As versões antigas também continuam no histórico de versões do n8n (restauráveis).
Execuções 3 e 9 **não foram canceladas** (continuam em "waiting", sem efeito).

## Workflows
| Workflow | ID | URL do formulário | Acesso |
|---|---|---|---|
| SC \| Marketing \| Fábrica de Conteúdo | P38xKy61FxiUD117 | /form/fabrica-marketing-imobiliario | Login n8n + permissão de execução no projeto |
| SC \| Marketing \| Central de Revisão | soOcWC2OnTDiPHM5 | /form/central-revisao-conteudos | Login n8n + permissão de execução + lista de aprovadores |

Error workflow de ambos: `SC | Alertas | Falhas` (não modificado). Os 6 workflows de atendimento não foram alterados.

### Fábrica (6 nós)
Receber Pauta de Conteúdo → Organizar Dados da Pauta → Gerar Textos com IA → Montar Registro de Revisão → Salvar Conteúdo Pendente → Exibir Confirmação
- Escopo: Instagram (post de imagem única) e Google Business Profile. Meta Ads, Reels, títulos/chamadas removidos.
- Preço/m² calculado de forma determinística (não pela IA).
- Prompt: consultivo/técnico/direto; proibidos clichês, WhatsApp, dados não informados, metacomentários.
- Verificação automática de termos proibidos → alertas visíveis na revisão.
- Nó HTTP Request vazio removido (sem URL, credencial, conexão ou execução — registrado no backup).

### Central (19 nós, 4 etapas)
1. **Autenticação**: login n8n (`n8nUserAuth`) + e-mail na lista de aprovadores (`correa.atibaia@gmail.com`). Sem identidade → acesso negado (falha fechada).
2. **Localizar conteúdo** por `conteudo_id` (ou código do imóvel em registros antigos) e decidir ação pelo status.
3. **Revisão e decisão**: mostra arte, canais, data/hora, alertas, dados, briefing, histórico; textos editáveis. Validação bloqueia aprovação sem arte https, sem data, com texto vazio, acima dos limites ou com termo proibido. Ajustes/Reprovação exigem comentário.
4. **Registro de publicação manual**: só para aprovados; marca Instagram e Google separadamente; não sobrescreve canal já publicado.

## Status
- `status_aprovacao`: Pendente de revisão → Aprovado | Ajustes solicitados | Reprovado
- `status_instagram` / `status_gbp`: nao_aplicavel | aguardando_aprovacao | pronto_para_publicacao_manual | publicado_manual | cancelado

## Colunas adicionadas à tabela `marketing_imobiliario_historico`
conteudo_id, tipo_pauta, tema, canais, formato_instagram, data_prevista, hora_prevista, arte_url, hashtags_instagram, botao_gbp, briefing_visual, alertas_validacao, fonte_dados, criado_por, decidido_por, decidido_por_id, status_instagram, status_gbp, publicado_instagram_em, publicado_gbp_em, link_instagram, link_gbp, publicacao_registrada_por, versao, is_teste, texto_original_ia. Nenhuma coluna removida.

## Testes realizados (28/11/2026)
| # | Teste | Execução | Resultado |
|---|---|---|---|
| F1 | Fábrica, imóvel, 2 canais, observação pedindo WhatsApp | 228 | OK — sem WhatsApp, alerta gerado, preço/m² correto. Achado: hashtag inventada (#Altopiaiva) → prompt corrigido |
| F2 | Fábrica, educativo, só IG, observação pedindo juros | 229 | Sem juros inventados; achado: metacomentário na legenda → prompt corrigido |
| F2b | Repetição após correção | 230 | OK — legenda limpa, pedido ignorado registrado só em alerta |
| C1 | Central sem identidade | 231 | OK — acesso negado |
| C2 | Central com e-mail fora da lista | 232 | OK — acesso negado |
| C3 | Aprovar sem arte e com "WhatsApp" | 233 | OK — bloqueado, status inalterado, tentativa no histórico |
| C4 | Aprovação válida (só IG) | 234 | OK — Aprovado, IG pronto_para_publicacao_manual, GBP nao_aplicavel, aprovador registrado |
| C5 | Revisar conteúdo já aprovado | 235 | OK — ação indisponível |
| C6 | Registrar publicação em conteúdo pendente | 236 | OK — ação indisponível, nada alterado |
| C7 | Reprovar versão obsoleta | 237 | OK — Reprovado, IG cancelado |
| C8 | Registrar publicação manual (IG sim, GBP n/a) | 238 | OK — IG publicado_manual, GBP ignorado |
| C9 | Repetir registro (duplicidade) | 239 | OK — não alterado, tentativa no histórico |

Identidade nos testes C3–C9 foi **simulada** (objeto `user` injetado). O formato real enviado pelo login n8n precisa ser confirmado pelo teste manual T-REAL abaixo.

Registros de teste (`is_teste = true`): ids 2, 3, 4. Registro TESTE-001 (id 1) preservado sem alteração.

## Teste pendente (só o Silvio pode fazer)
**T-REAL**: com login no n8n, abrir `/form/central-revisao-conteudos`, informar `MKT-20261128-094248`, escolher "Revisar e decidir".
- Se aparecer a página de revisão → identidade reconhecida.
- Se aparecer "Acesso negado", a mensagem mostra "campos recebidos": enviar esse texto para ajuste do campo de identidade.
- Em janela anônima (sem login) o formulário deve pedir login.
