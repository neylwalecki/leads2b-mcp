# Changelog

Mudanças ainda não distribuídas ficam em `Unreleased`. Versões publicadas estão em [Releases](https://github.com/neylwalecki/leads2b-mcp/releases).

## [Unreleased]

## [0.6.0] - 2026-12-04

### Adicionado

- Registros normalizados e candidatos de oportunidade incluem `recordUrl` para abrir a ficha no Leads2b.
- A consulta direta `leads2b_get_opportunity` retorna o link ao lado de `data` quando o ID da ficha confere com o solicitado.

### Segurança

- Dependência de produção `cross-spawn` atualizada de 7.0.6 para 7.1.2, com correções para execução de comandos no Windows.

## [0.5.1] - 2026-11-16

### Corrigido

- O health check separa o diretório V2 da consulta de responsáveis da caixa e preserva os erros originais de cada leitura. Os pré-requisitos de ferramentas de conversa usam o teste da caixa.

## [0.5.0] - 2026-11-15

### Adicionado

- Falhas de histórico e detalhe de oportunidade incluem `readState` com requisição, cobertura desconhecida e contexto de usuário não verificado. Erros HTTP 400/500 orientam diagnóstico sem trocar tokens ou repetir consultas automaticamente.
- `leads2b_list_history`: consulta somente leitura de histórico de lead ou oportunidade, com `limit`/`offset` enviados à API v1 e preservação do envelope integral. A paginação nativa e a cobertura total permanecem não verificadas.
- `leads2b_list_history` aceita filtros observados de `type`, `unfinished` e `pinned`, sem normalizar ou descartar o envelope retornado.
- Leitura experimental de conversas v2 por oportunidade e por chat, com mensagens paginadas, vínculo explícito, validação do detalhe antes das mensagens, verificação de ordem e preservação de texto, direção, timestamps e metadados de mídia/transcrição.
- `leads2b_list_activities` e o catálogo de responsáveis ativos do funil apoiam a conferência de atividades planejadas antes de uma gravação.
- Notas e atividades preservam o texto integral, conferem possíveis duplicidades antes de enviar e acrescentam `verification` por ID, alvo e campos após a gravação. Falhas de pré-leitura ou possíveis duplicatas impedem o POST. Os modos de escrita e a ausência de retry em mutações continuam preservados.
- Guia e demonstração offline do resumo comercial com escolha entre nota e atividade e piloto separado para uma gravação sintética autorizada.
- Cobertura estruturada por fonte em `leads2b_find_records`, incluindo falhas, fontes desconhecidas e busca global de contatos indisponível.

- Consultas operacionais P1 a P3 para caixa de conversas, canais, fila comercial, atividades por etapa, cadastros, jornadas, agentes, insights, formulários, landing pages, prospecção, painéis, relatórios, anexos, orçamentos e telefonia. A Caixa de Leads e as listas de prospecção têm POSTs de consulta dedicados.
- Histórico entre chats confere o vínculo de cada referência. A leitura de mensagens indica áudio identificado sem texto de transcrição.

- Criação de atividade aceita assunto separado da descrição. Novas ferramentas tipadas reagendam ou concluem atividades existentes, com confirmação de vínculo e releitura do histórico e de Planejado.
- Consultas experimentais de jornada publicada, filtros de segmentação, participantes, responsáveis de chat, áudio por mensagem e relatório de ações por intervalo.
- Ferramentas experimentais para registrar tentativa de contato, encerrar sem atingir o objetivo e excluir atividade. O catálogo de chat em modo de escrita inclui atribuição, texto, agendamento, reação no CRM e exclusão de conversa WhatsApp Web.

### Corrigido

- A suíte padrão ignora backups em `.internal` e os testes STDIO usam configuração isolada do runtime local.
- A verificação do MCPB confere o catálogo registrado e testa prévias de atividades e mensagens. O lockfile resolve versões corrigidas das dependências apontadas pelo `npm audit`.
- Registro de tentativa de atividade verifica o novo comentário vinculado e a permanência da atividade original em Planejado. Uma tentativa com o mesmo vínculo, data e motivo bloqueia a repetição.
- O detalhe do chat reconhece o envelope `{chat}` devolvido pela V2. A verificação de atividade concilia os campos do histórico com a linha enxuta da lista de planejadas.

- Busca de registros e oportunidades recentes coletam até 20 páginas de deals por entidade por padrão, em vez de somente a primeira. Limites explícitos continuam respeitados; filtros e ordenação são aplicados à coleção coletada.
- Resumos distinguem correspondências na coleta de cobertura completa. Resposta inválida de customers produz falha daquela fonte sem ocultar oportunidades obtidas com sucesso.
- Coleta de deals preserva páginas válidas quando uma resposta posterior tem formato inválido, com cobertura parcial `invalid_response`. Formato inválido na primeira página continua sendo erro.
- Totais de deals inválidos ou inferiores ao offset consumido não comprovam completude: a coleta preserva os registros e retorna cobertura parcial `inconsistent_total`.

### Migração

`maxPages` aceita 1..20 e agora tem padrão 20 em `leads2b_find_records` e `leads2b_list_recent_opportunities`; `fetchLimit` mantém o padrão 100. A coleta pode realizar mais requisições. Informe um orçamento menor para reduzir consultas e confira `coverage` antes de concluir que um registro não existe. `limit`/`offset` continuam recortando somente a saída; aumentar `offset` não avança a coleta remota. `leads2b_scan_lead_ops` mantém seu padrão de 5 páginas.

Consumidores de `DealCoverage.reason` devem aceitar também `invalid_response` e `inconsistent_total`. `pagesFetched` conta somente páginas com uma coleção válida; `nextOffset` mantém a posição após os registros recebidos, sem avançar sobre uma resposta de formato inválido. Um total presente deve ser número inteiro não negativo e seguro; valores de outros tipos não são convertidos automaticamente.

## [0.4.2] - 2026-10-06

### Adicionado

- Ferramentas experimentais para marcar oportunidades como ganhas ou perdidas com motivo, criar anotações e registrar atividades no histórico.
- Releitura após as novas mutações, com solicitação aceita, rejeição e resultado incerto distinguidos. Ganho/perda exigem confirmação extra.
- Preservação de `custom_columns` nos detalhes normalizados, incluindo JSON, arrays, zero e null.
- Validação do manifesto MCPB 0.3 por schema oficial e geração ZIP com `fflate`.
- Testes de manifesto, filtros, permissões, links e preservação de arquivos existentes.

### Alterado

- Health check separa catálogo registrado, endpoints testados, pré-visualização e requisitos de execução. Falha em `/users` não omite outras ferramentas v2.
- Busca de customers retorna até 25 registros por padrão, com `limit`/`offset` locais e cobertura explícita. `returnAll=true` preserva a resposta integral.
- CI verifica o audit completo, incluindo dependências de desenvolvimento.
- Guias de instalação, configuração, ferramentas e contribuição atualizados; cobertura e empacotamento documentados separadamente.
- Pacote MCPB inclui o guia de contribuição referenciado pela documentação.

### Segurança

- Atualizado `@modelcontextprotocol/sdk` para 1.31.0, com correção de [GHSA-6qxp-vccf-f47h](https://github.com/advisories/GHSA-6qxp-vccf-f47h).
- Atualizados `fast-uri`, `ip-address`, `proxy-addr` e `source-map-js` no lockfile.
- Removida a cadeia de desenvolvimento `@anthropic-ai/mcpb`/`node-forge` e o override de `tmp`.

### Migração

`availableTools` do health check representa o catálogo registrado. Use `verifiedCapabilities` para os GETs testados e `writeTools.livePrerequisitesMetTools` para requisitos conhecidos, sem inferir permissão de escrita. `writeTools.previewTools` independe de tokens ou contexto de usuário.

`leads2b_search_customers` retorna `{customers, coverage}`. Para a resposta original, use `returnAll=true`, que retorna `{response, coverage}`; não combine com `limit`/`offset`. O recorte local não reduz a transferência original e chamadas de páginas refazem a consulta, sem snapshot atômico.

## 0.3.0 (pré-release) - 2026-09-08

- Pacote `.mcpb` com tokens sensíveis, leitura por padrão e dependências de produção; instruções de Claude Desktop e PowerShell.
- Node >=22, lockfile atualizado e matriz CI Linux/Windows com Node 22/24. Override de `tmp` para versão corrigida usada pelo empacotador de desenvolvimento.
- HTTP com timeout, cancelamento e retries limitados somente de leitura; mutações nunca são repetidas automaticamente.
- Coleta `/deals` com paginação e cobertura explícita, interpretação explícita de fuso e limite final ISO respeitado.
- Entrada pública `leads2b-mcp/lead-ops`, tipos e `leads2b_scan_lead_ops`, preservando registros sem tracking.
- CRUD básico de customers, contatos, leads e oportunidades com schemas, preview e confirmação de exclusão.
- Autenticação com contexto de usuário para negócios; erro de escrita acompanhado de releitura quando há ID conhecido.
- Detalhes diretos de contato/oportunidade, equipe interna e etapas de pipeline; correção de envelopes de lead, parâmetros JSON e valores decimais da API.
- Documentação consolidada e exclusão de pesquisa privada do Git/pacote.

### Migração

Customer create/update agora usa a API v1 observada. Criação exige `fields.type` (`PERSON` ou `ORGANIZATION`); campos arbitrários de escrita não são mais aceitos. Métodos experimentais `Leads2bV2Client.createCustomer/updateCustomer` foram removidos. Caminhos legados de leitura em `dist/*` continuam disponíveis; a migração de automações instaladas é manual.

Tokens v1 de empresa podem continuar válidos para leitura/customers sem permitir CRUD de negócios. Configure token v1 com contexto de usuário somente no ambiente que for operar esses negócios.


## 0.2.0

- Replaced per-call dry-run write gating with `LEADS2B_WRITE_MODE=disabled|preview|live`.
- Added experimental `leads2b_create_customer`.
- Simplified `leads2b_update_customer` for direct live updates when write mode is `live`.
- Added advanced `leads2b_api_request` behind `LEADS2B_ENABLE_RAW_API=true`.
- Documented current CRUD confidence for customers, leads, opportunities, contacts, and activities.

## 0.1.0

- Added MCP `stdio` server for Leads2b.
- Added separate HTTP clients for API v1 and API v2.
- Added read-only tools for users, origins, pipelines, forms, columns, customers, webhooks, snippet config, conversions, tracking, dashboard counts, tags, actions, campaigns, flows, segmentations, calendar events, CNAEs, and Receita/CNPJ lookup.
- Added local customer search, attribution candidate discovery, source normalization, and attribution diagnosis.
- Added opt-in experimental write tool `leads2b_update_customer` with dry-run default, live confirmation, and required reason.
- Added unit tests, MCP stdio smoke tests, and opt-in live integration tests.
