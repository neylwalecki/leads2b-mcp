# Ferramentas MCP

Referência das ferramentas do servidor. Schemas completos estão disponíveis em `tools/list`; o catálogo registrado não comprova permissão da conta nem cobertura dos dados.

## Formato de retorno

Os resultados MCP incluem `structuredContent` com dados estruturados e `content` com resumo ou mensagem de erro. Em falhas, `isError=true`. Campos de resultado:

```ts
type ToolResult<T> = {
  ok: boolean;
  data?: T;
  summary?: string;
  warnings?: string[];
  source?: {
    api: "v1" | "v2" | "snippet" | "local";
    endpoint?: string;
    stability: "confirmed" | "observed" | "experimental" | "unknown";
  };
  error?: {
    status?: number;
    code?: string;
    message: string;
    endpoint?: string;
    details?: unknown;
  };
};
```

Erros HTTP preservam status, endpoint e detalhes quando disponíveis. Falhas de mutação podem incluir `writeState` e releitura; confira a seção da operação antes de repetir a chamada.

Falhas de `leads2b_list_history`, `leads2b_get_opportunity` e de `leads2b_get_record_detail` para `OPPORTUNITY` acrescentam `readState` e `warnings`, mantendo `ok=false`, `isError=true` e o erro original:

```ts
readState: {
  outcome: "unavailable";
  request: {
    api: "v1";
    method: "GET";
    endpoint: string;
    entity: "LEAD" | "OPPORTUNITY";
    id: string | number;
    limit?: number;
    offset?: number;
  };
  coverage: { status: "unknown"; reason: "request_failed" };
  userContext: "unverified";
}
```

Não há `data` substituto ou leitura adicional automática para diagnosticar a falha. `userContext="unverified"` informa que a chamada não consultou o usuário, não que o token perdeu esse contexto. Em HTTP 400/500, o aviso orienta conferir `leads2b_health_check.apis.v1.userContext`, sem atribuir a causa pelo status. Consulte o [procedimento de diagnóstico](READ-ACCESS.md).

## Health

| Ferramenta | Finalidade |
|---|---|
| `leads2b_health_check` | Mostra catálogo registrado, resultado dos endpoints testados e pré-requisitos de escrita. |

O health testa `GET v1 /user/logged/` em `apis.v1`, o diretório `GET v2 /users` em `apis.v2` e os responsáveis da caixa aberta em `apis.v2Chat` por `GET v2 /messages/chats/users?situation=open&order=desc`. `includeSnippet=true` acrescenta `GET /latest`. Os campos `endpoint`, `method` e `scope` delimitam cada teste. Em erro da API, `error.details` preserva o retorno original do endpoint, inclusive o motivo e o escopo de permissão quando presentes.

- Catálogo: `registeredTools` e seu alias de compatibilidade `availableTools`: ferramentas registradas, inclusive leituras sem token; não são permissões verificadas.
- Capacidade verificada: `verifiedCapabilities`: somente GETs bem-sucedidos nesta chamada; não armazena validações de consultas anteriores.
- Preview: `writeTools.previewTools`: todas as escritas em preview, mesmo sem tokens/usuário.
- Pré-requisitos live: `writeTools.livePrerequisitesMetTools` usa o resultado de `apis.v2Chat` para as operações de conversa. A leitura bem-sucedida da caixa verifica esse pré-requisito. Permissão e regras de escrita ainda exigem verificação por operação e alvo.
- Execução verificada: `writeTools.verifiedExecutionTools`: vazio; health não faz mutação. `writeTools.availableTools` é o alias dos previews ou pré-requisitos live, conforme o modo.


## Catálogos e operação

| Ferramenta | API | Endpoint |
|---|---|---|
| `leads2b_get_logged_user` | v1 | `/user/logged/` |
| `leads2b_list_users` | v2 | `/users` (não usar como cadastro de responsáveis sem conferir o escopo) |
| `leads2b_list_team_users` | v1 | `/user/all` (equipe interna) |
| `leads2b_list_pipeline_stages` | v1 | `/pipeline/pipeline_items/{pipelineId}` |
| `leads2b_list_users_by_access_level` | v1 | `/user/users_by_access_level` |
| `leads2b_list_origins` | v1 | `/origin/index/` |
| `leads2b_list_pipelines` | v1 | `/pipeline/active` |
| `leads2b_list_pipelines_by_entity` | v1 | `/pipeline/byEntity/{entity}` |
| `leads2b_get_dashboard_counts` | v1 | `/dashboard/*_count/` |
| `leads2b_list_forms` | v1 | `/form/index` |
| `leads2b_get_lead_columns` | v1 | `/lead/columns` |
| `leads2b_get_entity_columns` | v1 | `/custom_column/entity_columns/{entity}/` |
| `leads2b_list_tags` | v1 | `/tag/index/` |
| `leads2b_list_loss_reasons` | v1 | `/loss/index/opportunity` |
| `leads2b_list_actions` | v1 | `/action/list/` |
| `leads2b_search_campaigns` | v1 | `/campaign/search` |
| `leads2b_search_flows` | v1 | `/flow/search` |
| `leads2b_count_deals` | v1 | `/deal/count_deals` |
| `leads2b_list_customer_types` | v1 | `/customer_type` |
| `leads2b_get_receita_by_cnpj` | v1 | `/receita/index/{cnpj}` |
| `leads2b_list_cnaes` | v2 | `/markets/cnaes/all` |
| `leads2b_list_segmentations` | v2 | `/segmentations` |
| `leads2b_list_calendar_events` | v2 | `/mail/calendars/events` |
| `leads2b_list_mail_accounts` | v2 | `/mail/accounts` |
| `leads2b_list_company_feedbacks` | v2 | `/feedbacks/company` |
| `leads2b_get_company_events` | v2 | `/companies/event` |
| `leads2b_list_chrome_extension_users` | v1 | `/chrome_extension/users` |

## Customers e leads

| Ferramenta | API | Observação |
|---|---|---|
| `leads2b_list_customers` | v1 | Lista customers via `/customer/index`; aceita `limit`, `offset`, `search` e `summaryOnly`. |
| `leads2b_find_customer` | v1/local | Filtra localmente por e-mail, telefone, documento, nome ou texto. |
| `leads2b_search_customers` | v2 | Busca por `search`; saída padrão de até 25 registros com cobertura, `limit`/`offset` locais e resposta integral opt-in. |
| `leads2b_get_customer` | v2 | Consulta `/customer/{id}`. |
| `leads2b_get_customer_v1` | v1 | Consulta `/customer/index/{id}`. |
| `leads2b_list_contacts` | v1 | Contatos vinculados a `customerId`. |
| `leads2b_get_contact` | v1 | Detalhe integral por ID. |
| `leads2b_get_opportunity` | v1 | Retorna o detalhe integral em `data`. Inclui `recordUrl` ao lado de `data` quando a resposta identifica uma única oportunidade com o ID solicitado. |
| `leads2b_get_lead_detail` | v1 | Consulta `/lead/index/{id}/defaultLead`. |

### Volume da busca v2

`search` é obrigatório. `limit` aceita 1..500 (padrão 25), `offset` é local (padrão 0). O retorno é `{customers, coverage}`, preservando todos os campos de cada registro selecionado. `coverage.fetched`, `returned`, `offset`, `limit`, `nextOffset` e `outputTruncated` descrevem o recorte da resposta recebida. `collection="unknown"`, `nativePagination="unverified"` e `transferLimited=false` deixam explícito que a cobertura da conta e a paginação nativa não foram verificadas. `nextOffset` navega somente pelos registros recebidos.

`returnAll=true` devolve `{response, coverage}` com o envelope original integral, inclusive formatos desconhecidos; não combine com `limit` ou `offset`. Um formato desconhecido na saída limitada gera erro explícito, nunca zero clientes. A busca transfere a resposta original inteira antes do recorte. Chamadas de páginas locais refazem a busca; alterações na conta podem mudar os resultados entre chamadas.

## Histórico

`leads2b_list_history` solicita `GET /history/index/` com `entity` (`LEAD` ou `OPPORTUNITY`), `id` inteiro positivo ou string numérica positiva, `limit` (1..100, padrão 25) e `offset` (inteiro não negativo, padrão 0). Os filtros opcionais `type` (`comment`, `action` ou `tracking`), `unfinished` e `pinned` são encaminhados sem normalização. A ferramenta fica disponível em todos os modos de escrita e não exige habilitar a API avançada. Não cria anotação, atividade, convite ou mensagem.

O retorno é `{response, coverage}`. `response` preserva integralmente o envelope da API; `coverage.requested` informa o `limit` e o `offset` solicitados. `coverage.status="unknown"` e `reason="native_pagination_unverified"` indicam que o servidor não confirmou se a API respeita esses parâmetros nem se a página esgota o histórico. Não há `nextOffset` calculado nem interpretação de formatos desconhecidos como lista vazia. Para consultar outra página, informe o offset desejado e compare as entradas recebidas antes de concluir que a paginação avançou.

Os valores brutos de `entity` também são preservados: eventos de e-mail podem usar `opportunity` em vez de `OPPORTUNITY`. Confira o alias e `id_entity` no consumidor; o MCP não normaliza nem descarta esses eventos.

A leitura usa um endpoint interno observado, sujeito a mudanças. Não há bloqueio prévio por contexto de usuário; erros de acesso ou do servidor são preservados. Uma chave de empresa pode ler alguns históricos e falhar em outros; o detalhe de oportunidade também pode depender do contexto. Sucesso parcial não valida acesso aos demais registros. As ferramentas de criação de anotação/atividade continuam sujeitas ao modo de escrita e aos seus pré-requisitos.

`leads2b_list_activities` solicita `GET /history/activities/` para uma entidade e um ID. A resposta integral fica em `data.response`, com `coverage.status="unknown"` enquanto a paginação e a cobertura do endpoint não forem verificadas. Use essa leitura para conferir ações planejadas e para a releitura de uma atividade, sem tratar uma lista vazia como prova de ausência.

`leads2b_list_pipeline_responsible_users` consulta os responsáveis ativos do funil por `GET /pipeline/responsible_users/{pipelineId}/active`. O catálogo serve apenas para validar elegibilidade no funil escolhido; a ferramenta não altera responsáveis nem cria atividade.

## Conversas comerciais

As ferramentas de chat usam rotas internas experimentais da API v2. O vínculo entre chat e oportunidade usa os IDs confirmados no detalhe do chat. O telefone só é usado para conferir o destinatário explícito nas operações de mensagem.

### `leads2b_list_chats`

Entrada: `id` obrigatório; `entity` opcional (`OPPORTUNITY`, padrão `OPPORTUNITY`); `order` opcional (`asc` ou `desc`, padrão `desc`); `situation` opcional; `limit` opcional (1..100, padrão 25); `offset` opcional (inteiro não negativo, padrão 0).

Solicita `GET /messages/chats` com `id_entity`, `entity=opportunity`, `order`, `situation`, `limit` e `offset`. A ferramenta valida os campos de entidade e ID quando aparecem nas linhas, rejeita vínculo incompleto, remove duplicidades técnicas da página e retorna `data.response` integral, `data.chats`, `data.scope` e `data.coverage`. A cobertura desta consulta é `unknown`, com `reason="native_pagination_unverified"`, pois a ferramenta lê uma página por chamada. `recordsFetched` conta as linhas recebidas e `recordsReturned` as linhas depois da deduplicação. `scope.verified` só fica `confirmed` quando todas as linhas retornadas trazem o par entidade e ID.

### `leads2b_get_chat`

Entrada: `chatId` e `entityId` obrigatórios; `entity` opcional (`OPPORTUNITY`, padrão `OPPORTUNITY`).

Solicita `GET /messages/chats/{chatId}` e retorna `data.response`, `data.chat` e `data.scope`. Campos de chat, entidade e ID presentes no retorno são comparados com os valores solicitados; um conflito ou vínculo incompleto produz erro. Se o envelope não trouxer os campos de entidade, `scope.verified` permanece `unknown`, mas o ID do chat continua sendo conferido quando retornado.

### `leads2b_list_chat_messages`

Entrada: `chatId` e `entityId` obrigatórios; `entity` opcional (`OPPORTUNITY`, padrão `OPPORTUNITY`); `limit` opcional (1..100, padrão 25); `offset` opcional (inteiro não negativo, padrão 0); `order` opcional (`asc` ou `desc`, padrão `desc`); `maxPages` opcional (1..20, padrão 20).

Antes de ler mensagens, a ferramenta solicita `GET /messages/chats/{chatId}` e valida o vínculo com `entity` e `entityId`. Só depois solicita `GET /messages/chats/{chatId}/messages` em páginas consecutivas. A ferramenta preserva cada envelope em `data.pages`; quando há uma só página, `data.response` é o envelope original, e quando há mais de uma, `data.response` contém `{pages}`. `data.messages` mantém uma ocorrência por identificador técnico, sem perder os envelopes brutos. Campos de ID, timestamp, direção, texto, mídia, payload e transcrição são preservados quando retornados.

`coverage.status="complete"` somente quando a coleta começa em offset zero, mantém identificadores e ordem verificáveis e uma página vazia encerra a coleta (`reason="empty_page"`). `status="partial"` acompanha `reason="empty_page_after_offset"`, `"page_limit"`, `"repeated_page"`, `"duplicate_rows"`, `"missing_identifier"`, `"order_unverified"`, `"unstable_order"`, `"invalid_response"` ou `"request_failed"`; nesses casos, `nextOffset` indica onde uma leitura posterior pode começar. `rawRecordsFetched`, `recordsReturned`, `duplicatesRemoved`, `missingIdentifiers` e `order` descrevem a coleta. A deduplicação, a validação de escopo, a verificação de ordem e a interrupção por repetição são feitas pela ferramenta; o cliente deve respeitar a cobertura e não interpretar um recorte `partial` como ausência de mensagens.

Esta coleta por offset não usa snapshot atômico. `complete` descreve o fim observado nessa coleta, sem garantir uma coleção imutável enquanto novas mensagens chegam. `nextOffset` permite retomar uma leitura parcial, mas unir recortes de momentos diferentes não comprova cobertura completa.

`leads2b_list_chat_participants` consulta o chat confirmado com `chatId` e `entityId`. A API pode retornar HTTP 403 conforme a permissão da credencial. `leads2b_list_chat_users` consulta o catálogo de responsáveis da caixa com `situation` (`open` ou `closed`). `leads2b_get_chat_audio` aceita os mesmos parâmetros de `leads2b_list_chat_messages` e `messageId`. Retorna o registro de áudio, a cobertura da busca e um dos estados `transcribed`, `audio_without_transcript`, `not_audio` ou `not_found_in_window`. Para áudio sem texto, o cliente MCP pode usar um motor de transcrição escolhido pela equipe.

### Alterações experimentais de chat

As cinco ferramentas exigem `chatId`, `entityId` da oportunidade e `channelId`. `preview` devolve um plano sem consultar a API. `live` verifica IDs e estado antes de enviar uma única requisição. A resposta distingue a aceitação da API da verificação posterior. Uma releitura de mensagem usa o ID retornado pela API e confirma registro no CRM. Entrega ao destinatário tem evidência própria. Quando a mutação falha com resultado ambíguo, confira o estado antes de tentar novamente.

| Ferramenta | Entradas adicionais | Escopo |
|---|---|---|
| `leads2b_assign_chat` | `assigneeId`, `priorAssigneeId` (`null` para conversa sem responsável) | Atualiza a atribuição do chat aberto e verifica o responsável no detalhe. A interface cria uma mensagem de sistema em uma chamada separada. |
| `leads2b_send_chat_text` | `recipient`, `text` | Texto para o destinatário conferido no chat aberto do WhatsApp oficial com sessão ativa. |
| `leads2b_schedule_chat_text` | `recipient`, `text`, `scheduledAt` (ISO com fuso) | Mesmo escopo de texto para horário futuro dentro das próximas 24 horas. A disponibilidade no horário de envio depende da API e do canal. |
| `leads2b_react_to_chat_message` | `messageId`, `reaction`, `offset` opcional | Apenas mensagem confirmada na página do chat e no canal informado. A releitura busca a reação no CRM. |
| `leads2b_delete_chat` | `confirm_destructive=true` | Exclusão no canal WhatsApp Web. A releitura distingue marca de exclusão, 404 e estado inconclusivo. |

## Consultas operacionais P1 a P3

A [matriz de cobertura](COVERAGE-MATRIX.md) lista cada ferramenta por função, endpoint, método, teste e limite. Consultas paginadas experimentais devolvem `{response, coverage}`. A cobertura fica desconhecida quando a paginação nativa ainda não está comprovada. Caixa de Leads, busca de listas de prospecção e `leads2b_run_activity_report` usam POST de consulta tipado. O relatório aceita `interval.start` e `interval.end` em `YYYY-MM-DD HH:mm:ss`, no horário da conta, para o Relatório de ações. `leads2b_get_published_journey` e `leads2b_get_segmentation` consultam definições pelo `id`. Chamadas pela ferramenta bruta seguem o modo de escrita.

## Operação comercial de leads

Ferramentas de coleta e busca para automações, planilhas e relatórios.

| Ferramenta | API | Observação |
|---|---|---|
| `leads2b_scan_lead_ops` | v1/v2/local | Coleta paginada com `coverage`, `pagination` e candidatos sem excluir registros sem tracking. |
| `leads2b_find_records` | v1/v2/local | Busca por e-mail, telefone, documento, nome, empresa ou texto em customers e deals disponíveis. |
| `leads2b_list_recent_opportunities` | v2/local | Lista `/deals?entity=OPPORTUNITY` e aplica filtros locais por data, status, funil, etapa, responsável e texto. |
| `leads2b_get_record_detail` | v1/v2/local | Retorna detalhe normalizado de `CUSTOMER`, `LEAD`, `CONTACT` ou `OPPORTUNITY`; inclui atribuição quando disponível. |
| `leads2b_get_lead_ops_candidates` | v1/v2/local | Retorna candidatos com dados básicos, comerciais, atribuição, duplicidades, campos ausentes e warnings. |

Nas respostas dessas ferramentas, cada registro normalizado ou candidato de `OPPORTUNITY` com ID inteiro positivo válido inclui `recordUrl`. O link abre a aba de dados da oportunidade e exige acesso à conta correspondente. A rota da interface é observada e pode mudar. A montagem do link usa o ID retornado pela API e dispensa uma consulta adicional.

### Limites da busca e das oportunidades recentes

`leads2b_find_records` e `leads2b_list_recent_opportunities` usam `fetchLimit` (1..500, padrão 100) como tamanho solicitado de página e `maxPages` (1..20, padrão 20) como orçamento de coleta por entidade de negócio. O padrão permite até 2.000 registros por entidade quando a API respeita o tamanho solicitado; uma coleção maior ou páginas menores podem deixar a cobertura parcial. A coleta termina antes do orçamento quando alcança o total informado ou uma página vazia válida; falhas, repetição de páginas e mudanças observadas na coleção impedem declarar cobertura completa.

`limit` (1..100, padrão 25) e `offset` (padrão 0) recortam somente os resultados após filtros e ordenação. Cada chamada refaz a coleta desde o início, sem snapshot atômico. O `nextOffset` em uma cobertura de deals descreve a coleta remota e não deve ser usado como offset da saída dessas ferramentas. Se a coleção ultrapassar o orçamento, a busca por texto não substitui um detalhe direto por ID nem garante encontrar o registro.

Em deals, `reason="invalid_response"` preserva as páginas válidas quando uma resposta posterior tem formato inválido. `pagesFetched` conta somente páginas de coleção válida e `nextOffset` não avança sobre a resposta inválida. Se a primeira página tiver formato inválido, a consulta falha. `reason="inconsistent_total"` indica total presente de tipo/formato inválido ou incompatível com os registros da página; os registros válidos permanecem disponíveis, com cobertura parcial. `totalAvailable`, quando presente, é metadado observado e não comprova completude nesse estado.

Na busca, `coverage.sources` é uma lista por entidade, com `status` e `reason`; fontes de deals também incluem `pagesFetched`, `recordsFetched`, `startOffset`, `nextOffset` quando parcial e `totalAvailable` quando informado. `coverage.status` é `partial` se qualquer fonte estiver parcial, `unknown` se houver fonte desconhecida e nenhuma parcial, ou `complete` se todas as fontes solicitadas estiverem completas. Customers sem metadados de completude ficam `unknown`; CONTACT fica `partial` por falta de busca global. Resposta de customers fora do envelope observado `data.customers` gera falha da fonte. Os demais resultados válidos são preservados.

Nas oportunidades recentes, `coverage` descreve o scan de OPPORTUNITY. Filtros por criação não alteram a ordenação: cada registro usa primeiro atualização, depois criação, depois próxima ação, em ordem decrescente. Com cobertura parcial, a ordenação vale somente entre os registros coletados. Zero correspondências com cobertura `partial` ou `unknown` não comprova ausência na conta.

Schema resumido de candidato:

```ts
type LeadOpsCandidate = {
  technicalId: string;
  primaryEntity: { id?: string; type: "CUSTOMER" | "LEAD" | "CONTACT" | "OPPORTUNITY" };
  lead: { name?: string; company?: string; email?: string; phone?: string; document?: string };
  commercial: {
    operationalOrigin?: string;
    pipeline?: string;
    stage?: string;
    status?: string;
    responsible?: string;
    value?: number;
    lossReason?: string;
    dates: Record<string, string | undefined>;
    customFields?: Record<string, unknown>;
  };
  attribution: {
    firstTouchObserved?: unknown;
    lastTouchObserved?: unknown;
    lastConversion?: unknown;
    conversionPage?: string;
    utms: Record<string, string | undefined>;
    clickIds: Record<string, string | undefined>;
  };
  duplicateSignals: Array<{ field: string; value: string; recordTechnicalIds: string[] }>;
  missingFields: string[];
  warnings: string[];
};
```

Observações:

- Contatos possuem detalhe direto e listagem por customer; a busca global de contatos ainda não foi implementada.
- Filtros de oportunidade são locais sobre a janela buscada por `fetchLimit` e `maxPages`. O parâmetro remoto `search` foi ignorado pela API nos testes; confirme os filtros locais.
- `Origem`/`origin_name` é tratada como origem operacional/cadastral. Atribuição de marketing vem de conversões/tracking, UTMs, click IDs, host e referrer.

## Atribuição

| Ferramenta | API | Observação |
|---|---|---|
| `leads2b_get_conversions` | v2 | Exige `id` e `entity`. |
| `leads2b_get_tracking` | v2 | Exige `id` e `entity`. |
| `leads2b_normalize_source` | local | Classifica origem por UTMs, click IDs, referrer e host. |
| `leads2b_find_attribution_candidates` | v1/v2/local | Cruza customers v1 com eventos v2 para descobrir IDs úteis. |
| `leads2b_diagnose_attribution` | v2/local | Calcula first touch observado, last touch observado e divergências. |
| `leads2b_diagnose_customer_attribution` | v1/v2/local | Busca customer e diagnostica atribuição em uma chamada. |
| `leads2b_diagnose_records_attribution` | v1/v2/local | Diagnóstico em lote por `records`, `ids` + `entity`, ou `searches`; falhas ficam por registro. |

`entity` deve ser `LEAD`, `CONTACT` ou `OPPORTUNITY`.

## Snippet e webhooks

| Ferramenta | API | Endpoint |
|---|---|---|
| `leads2b_list_webhooks` | v2 | `/webhooks` |
| `leads2b_get_snippet_config` | v2 | `/integrations/config/token` |
| `leads2b_get_snippet_script` | v2 | `/integrations/config/script` |

## Coleta para automações

`leads2b_scan_lead_ops` recebe `entities`, `createdFrom`, `createdTo`, `pageSize` (1–500), `maxPages` (1–20; padrão 5), `limit` (1–500; padrão 100), `offset` e `includeAttribution`.

- `coverage.sources`: limite de páginas, falhas, repetição de páginas, mudanças na coleção e totais observados. Customers v1 não comprovam completude e ficam como `unknown`.
- `pagination`: janela da saída, `matchedTotal`, `returned` e `nextOffset`. Paginar a saída refaz a coleta; não é snapshot atômico.
- `createdFrom`/`createdTo`: timestamps ISO respeitam o fuso explícito. Timestamp da API sem fuso é interpretado como UTC-03, observado em testes controlados, independentemente do computador. Data isolada usa início/fim do dia UTC; para um dia local, informe ambos os limites com o offset desejado.
- A v2 também foi observada rotulando horário local com `Z`. O padrão respeita offsets explícitos recebidos; quando a conta comprovar essa rotulagem incorreta, `apiTimestampOffset="-03:00"` corrige a interpretação no filtro sem modificar dados brutos. A opção não altera eventos de atribuição.
- Atribuição ausente não elimina o candidato. Erro de uma fonte produz cobertura parcial, não a conclusão “nenhum lead”.

## Escrita

`disabled` não registra ferramentas de escrita. `preview` retorna um plano e `live` permite enviar a operação. Exclusão requer `confirm_destructive=true`. As ferramentas de CRUD na tabela usam a API interna v1 e schemas explícitos, com campos livres em `parameters` e `custom_fields`.

| Entidade | Criar | Editar | Excluir |
|---|---|---|---|
| Empresa/pessoa | `leads2b_create_customer` | `leads2b_update_customer` | `leads2b_delete_customer` |
| Contato | `leads2b_create_contact` | `leads2b_update_contact` | `leads2b_delete_contact` |
| Lead | `leads2b_create_lead` | `leads2b_update_lead` | `leads2b_delete_lead` |
| Oportunidade | `leads2b_create_opportunity` | `leads2b_update_opportunity` | `leads2b_delete_opportunity` |

Entrada de criação: `{fields: {...}}`. Edição: `{id, fields: {...}}`. Exclusão: `{id, confirm_destructive: true}`. IDs devem ser inteiros positivos ou strings numéricas positivas.

| Criação | Campos obrigatórios |
|---|---|
| Customer | `name`, `type` (`PERSON` ou `ORGANIZATION`) |
| Contato | `name`, `id_customer` |
| Lead/oportunidade | `name_contact`, `id_pipeline`, `id_pipeline_item`, `id_user` |

A conta pode exigir campos customizados adicionais. Consulte equipe, pipelines, etapas e colunas antes de criar. Não invente IDs. O esquema completo aparece em `tools/list` e em `src/crud/schemas.ts`.

Em leads, `email`/`phone` são copiados para `email_contact`/`phone_contact` quando estes não forem fornecidos, pois a criação usa os campos de contato. Para nome do negócio, use `parameters.deal_name` em lead ou `parameters.op_name` em oportunidade. Na edição de lead, `name` refere-se ao contato; na oportunidade, `description` edita a descrição. Para adicionar uma anotação ao histórico, use `leads2b_create_note`. O envio de objetos deve preservar chaves existentes quando a intenção for alterar somente uma delas.

A edição de leads/oportunidades usa `PUT /deal/index` com `{deal: {id, type}, edit_data: fields}`. As antigas rotas de edição não persistiram todos os campos nos testes. Criações/edições de customers v2 presumidas na 0.2.0 foram substituídas pelas rotas v1 observadas.

CRUD de negócios exige token v1 com contexto de usuário; uma chave de empresa pode consultar dados e editar customers sem atender a esse requisito. A verificação ocorre antes da mutação em `live` e não troca credenciais automaticamente.

Em sucesso, `data.result` preserva a resposta da API e `readback.status=not_performed`: releia o registro para confirmar persistência. Em erro após envio, `writeState.outcome=unknown`; havendo ID conhecido, o MCP tenta uma releitura e informa `requestedFieldsMatch`. Isso não converte uma resposta HTTP 500 em sucesso da chamada. Falha na criação sem ID requer busca antes de uma nova tentativa. Não há retry de escrita.

## Raw API

`leads2b_api_request` exige `LEADS2B_ENABLE_RAW_API=true`. Aceita `api` (`v1`/`v2`), `method`, `path`, `query`, `body` e `confirm_destructive`.

GET/OPTIONS executam diretamente. Métodos mutantes respeitam write-mode. Exclusões, bulk, merge, ganho/perda e conversões reconhecidos pelo caminho exigem confirmação extra. A classificação por caminho é uma proteção limitada, não um analisador universal da semântica de endpoints desconhecidos.

## Fora da cobertura específica

Importações em massa, merges, ganho/perda de lead, pedidos, produtos e conversões artificiais não possuem ferramentas específicas nesta versão. A ausência no MCP não significa ausência na Leads2b. A API pública tem contratos próprios, separados das APIs internas.

## Encerramento e histórico experimentais

As ferramentas abaixo respeitam `disabled` (não registradas), `preview` (sem chamadas, inclusive autenticação) e `live` (uma mutação, sem retry automático). Exigem usuário v1 para execução. A [matriz de cobertura](COVERAGE-MATRIX.md) registra quais contratos foram confirmados em pilotos e quais foram observados no frontend.

| Ferramenta | Schema | Comportamento |
|---|---|---|
| `leads2b_win_opportunity` | `id`, `confirm_destructive?` | Ganho com confirmação extra em live, sem clonar nem criar pós-venda. |
| `leads2b_lose_opportunity` | `id`, `id_loss`, `loss_reason`, `confirm_destructive?` | Perda com motivo e confirmação extra, sem clonar, reativar lead ou terminar workflows. Consulte `leads2b_list_loss_reasons` para IDs. |
| `leads2b_create_note` | `entity: LEAD\|OPPORTUNITY`, `id`, `message`, `id_pipeline_item?` | Anotação `comment` no histórico; receiver é o usuário autenticado. |
| `leads2b_create_activity` | `entity: LEAD\|OPPORTUNITY`, `id`, `message`, `receiver`, `action`, `data`, `final_date?`, `action_type_label?`, `id_pipeline_item?` | Registra atividade com assunto opcional separado de `message`. Consulte `leads2b_list_actions` e equipe para os IDs. |
| `leads2b_reschedule_activity` | `entity`, `id`, `activity_id`, `action_date`, `close_description` | Reagenda para a data e hora informadas. A releitura confere o ID, a duração e a permanência em Planejado. |
| `leads2b_complete_activity` | `entity`, `id`, `activity_id`, `close_date`, `close_description` | Registra conclusão com data e motivo. A releitura confere o estado concluído e a ausência de pendência aberta para o ID. |
| `leads2b_record_activity_attempt` | `entity`, `id`, `activity_id`, `action_date`, `close_description` | Registra motivo e data em um comentário vinculado à atividade. O solicitante vem da credencial V1. Para mover a atividade em Planejado, use `leads2b_reschedule_activity`. |
| `leads2b_close_activity_without_goal` | `entity`, `id`, `activity_id`, `close_date`, `close_description` | Encerra com `unfinishedGoal` e `done=false`. |
| `leads2b_delete_activity` | `entity`, `id`, `activity_id`, `reason` para atividade encerrada, `confirm_destructive=true` | Solicita a exclusão de uma atividade comum do CRM sem vínculo externo. `absent_in_readback` indica ausência nos recortes relidos. |

Datas devem ser válidas em `YYYY-MM-DD HH:mm:ss`, no horário da conta, com término igual ou posterior ao início. Não são convertidas silenciosamente. Restrições de agenda, campos obrigatórios, tipo de atividade, pipeline e permissões continuam sujeitas à API. As ferramentas de atividade operam no histórico do CRM.

Antes de uma nota ou atividade em `live`, o MCP consulta o histórico filtrado para o mesmo alvo. Envelope ilegível ou possível duplicidade por texto e campos bloqueia a operação com `outcome=not_sent`; não há POST nesse caso. Após uma chamada enviada, `outcome=request_accepted` significa somente resposta aceita; `outcome=rejected` representa rejeição de negócio. `readback` consulta até 100 entradas, e atividades também consultam `/history/activities/`. `verification.status="observed"` só aparece quando o ID retornado coincide com uma ocorrência única no recorte e os campos pertinentes, alvo e texto integral conferem; em atividades, o estado pendente também deve ser observado. `verification.uniqueness="unverified"` permanece sempre, pois a paginação global da API v1 não foi validada. Formatos não reconhecidos ficam `unconfirmed` e exigem conciliação. Se houver erro da mutação, o retorno permanece erro e inclui `writeState.outcome="unknown"`, `automaticRetry=false`, alvo, corpo solicitado e releitura. Se a releitura falhar após resposta aceita, a aceitação permanece registrada com a verificação correspondente. Confira o estado antes de repetir.

Para operar sobre uma atividade existente, informe `entity` (`LEAD` ou `OPPORTUNITY`), o `id` do negócio e o `activity_id` do histórico. A pré-leitura precisa confirmar uma única atividade comum sem vínculo externo e consistência com Planejado. As transições exigem atividade aberta. A exclusão aceita também atividade encerrada com motivo. As ferramentas informam a aceitação da API e o resultado da releitura, inclusive quando a resposta da mutação é ambígua. O piloto cobriu reagendamento e conclusão de um FollowUp sem evento de calendário externo.

Ao registrar tentativa, a pré-leitura confere `parentComments` e bloqueia outra tentativa com o mesmo vínculo, motivo e data. `verification.attempt.id` identifica o novo comentário relido. Quando a API devolve `new_history_id`, o MCP compara esse ID ao comentário encontrado. `verification.attempt.requestedBy` identifica o usuário enviado no pedido. A releitura confirma vínculo, motivo e data do comentário e confere a preservação da atividade original em Planejado.

### Valores de campos personalizados

Use `leads2b_get_record_detail` por ID, com `includeAttribution=false` para uma leitura isolada e `includeRaw=true` para preservar a fonte. Lead usa `/lead/index/{id}/defaultLead`; oportunidade usa `/opportunity/index/{id}`. `customFields` preserva os grupos `parameters`, `contactParameters`, `custom_fields`, `custom_columns` e `fields` quando retornados como objetos/arrays ou JSON válido. Zero e null dentro dos grupos não são descartados. Strings opacas permanecem em raw quando solicitado. O catálogo `leads2b_get_entity_columns` descreve definições, não comprova valores preenchidos. Ausência na listagem `/deals` não comprova ausência no detalhe nem na conta.
