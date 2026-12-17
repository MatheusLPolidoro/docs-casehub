# O que mudou

Registro das mudanças de comportamento que afetam quem integra. Não
substitui o `CHANGELOG.md` de cada repositório — aqui ficam apenas as que
mudam o **contrato** ou exigem ação de quem consome.

Versões atuais: **API 0.15.0** e **SDK 0.13.1**.

---

## Publicação no PyPI — SDK 0.13.1

**O que mudou.** O SDK passa a ser publicado no
[PyPI](https://pypi.org/project/casehub/), sob a licença MIT, e
`pip install casehub` funciona sem configurar índice. O código é o da
0.13.0: nenhum método, parâmetro ou comportamento mudou.

**O que fazer.** Nada, para quem já usa a 0.13.0. As versões anteriores
à 0.13.1 continuam só no registry interno, então quem fixa uma delas
mantém a configuração de índice que já tem.

---

## Status customizado — API 0.15.0 e SDK 0.13.0

=== "Status customizado"

    **O que mudou.** O caso ganha o campo `custom_status`: o estado de
    controle próprio de quem publica, independente do `status` do ciclo
    de vida. É texto livre de 1 a 100 caracteres, sem caractere de
    controle ou invisível e sem espaço nas pontas, guardado como veio.
    No `PUT` e nos itens do lote, omitido mantém o gravado e `null`
    limpa. O `PATCH` de caso passa a trocar o `status`, o
    `custom_status` ou os dois, com `expected_custom_status` para a
    troca condicional (`null` exige que o caso ainda não tenha um). A
    listagem e os totais ganham o filtro `custom_status`, repetível, e
    os totais, `group_by=custom_status` — que é também como se descobre
    quais valores existem, sem rota própria. `search` passa a procurar
    também no campo, e a assinatura de webhook ganha a regra
    `custom_status`. Ver
    [Endpoints](api/endpoints.md#status-customizado).

    **O que fazer.** Nada, para quem não usa: o corpo de antes do `PUT`,
    do lote e do `PATCH` continua aceito, com o mesmo efeito, e não
    apaga o valor que outro processo tenha gravado. Mas todo caso
    devolvido pela API — e o objeto `case` do webhook — passa a trazer a
    chave `custom_status`, com `null` quando não tem: quem valida o
    payload com schema estrito precisa aceitar a chave nova. O valor
    aparece em log e trace, como o de `batch_ref`, então não grave dado
    pessoal nele. Numa API anterior à 0.15.0, o filtro é ignorado sem
    erro, e a consulta vem inteira.

=== "Teto da busca"

    **O que mudou.** A busca textual (`search`) passa a ser cortada
    depois de 120 s, e não mais de 15 s: uma busca sem período numa
    automação grande, que antes voltava `400 invalid_request`, tem tempo
    de terminar. Passou do teto, a resposta continua
    `400 invalid_request`, com o mesmo log `WARNING`. Vale em produção
    desde 2026-11-27, e entra no registro da 0.15.0. Ver
    [Endpoints](api/endpoints.md#get-listar-e-contar).

    **O que fazer.** Nada no contrato. O SDK espera 30 s por padrão
    (`timeout`): uma busca mais longa volta como `APITimeoutError`
    antes do corte da API. Quem busca sem período sobe o `timeout` do
    cliente, ou continua mandando o período (`started_from`), que segue
    sendo o caminho barato.

=== "SDK 0.13.0"

    **O que mudou.** `custom_status` em `upsert_case`, nos itens de
    `upsert_cases_batch`, em `list_cases` e em `count_cases`, nos dois
    clientes. `patch_case_status` ganha `status` opcional e
    `custom_status` e `expected_custom_status` nomeados. O sentinela
    `CLEAR` manda `null` (limpar), e `None` continua sendo "não
    informado". `list_custom_statuses` devolve os valores em uso a
    partir dos totais, e levanta `TruncatedResultError` se a resposta
    vier cortada. Na CLI, `--custom-status`, `--clear-custom-status`,
    `--expected-custom-status`, `--expect-no-custom-status` e a coluna
    **Custom Status** em `list-cases`. Ver
    [Cliente síncrono](sdk/cliente.md#status-customizado) e
    [CLI](sdk/cli.md#status-customizado).

    **O que fazer.** Nada: a chamada posicional de antes de
    `patch_case_status` continua igual, e quem não passa os campos novos
    manda o mesmo corpo de antes. Exige a API 0.15.0 para os recursos
    novos.

---

## Busca textual e query redigida — API 0.12.0 e SDK 0.12.0

=== "Busca textual"

    **O que mudou.** `GET /v1/cases` e `GET /v1/cases/totals` aceitam
    `search`: o caso casa quando o termo aparece como parte de algum
    valor do `source_record` (em qualquer nível, inclusive dentro de
    listas), do `case_id` ou do `batch_ref`. Não diferencia maiúsculas,
    mas diferencia acentos, e nomes de chave não entram. Soma com os
    demais filtros, e o `total`, a paginação e os totais por status saem
    exatos. Até 200 caracteres; uma busca que passa de 15 s (120 s desde
    2026-11-27) responde `400 invalid_request`. Ver
    [Endpoints](api/endpoints.md#get-listar-e-contar).

    **O que fazer.** Nada, para quem não usa: sem `search`, a resposta é
    a de antes. Quem usa manda sempre o período (`started_from`), porque
    a busca lê os registros que sobram depois dos outros filtros. Numa
    API anterior à 0.12.0 o parâmetro é ignorado sem erro, e a listagem
    vem sem a busca. No SDK, `search` em `list_cases` e `count_cases`, e
    `--search` na CLI.

=== "Query redigida"

    **O que mudou.** A linha de acesso do servidor HTTP e o trace deixam
    de gravar os valores da query string que vêm do `source_record`: o
    termo de `search` e os valores de `filter`, `ne`, `matches`,
    `not_matches`, `in`, `not_in` e `conditions` aparecem como
    `REDACTED`, com o nome do parâmetro. Ver
    [Observabilidade](operacao/observabilidade.md).

    **O que fazer.** Nada no contrato. Quem depurava pelos valores da
    query no trace passa a vê-los redigidos; os parâmetros fixos
    (`environment`, `status`, datas, paginação) continuam com o valor.

---

## Totais por lote, chave com ponto e destinos internos — API 0.11.0 e SDK 0.11.0

=== "Totais por lote"

    **O que mudou.** `GET /v1/cases/totals` aceita `group_by=batch_ref`,
    combinável com as outras dimensões: `group_by=batch_ref` dá o total de
    cada lote numa chamada só, e `group_by=batch_ref&group_by=status`, a
    divisão por status de cada lote. Caso sem lote entra no grupo
    `"batch_ref": null`, e valem a mesma ordem e o mesmo teto de 1000
    grupos das outras dimensões. A contagem por lote, sozinho ou com
    status, sai de um índice próprio, sem ler a tabela. Ver
    [Endpoints](api/endpoints.md#get-totais).

    **O que fazer.** Nada, para quem não usa: quem não pede o lote recebe a
    mesma resposta de antes. Num painel por lote, tire o total de cada lote
    de `group_by=batch_ref` sozinho, e não da soma da divisão por status:
    cortada no teto (`truncated: true`), ela traz o último lote pela
    metade. O SDK já repassa a dimensão; contra uma API anterior à 0.11.0,
    o servidor responde `400 invalid_request`.

=== "Chave com ponto"

    **O que mudou.** Um caminho sobre o `source_record` aceita `\.` para o
    ponto que faz parte do nome da chave: `filter=cod\.cliente=123` filtra
    pela chave `cod.cliente`, e `filter=origem.nota\.fiscal=7` pela chave
    `nota.fiscal` dentro de `origem`. Até aqui, uma chave com ponto era
    sempre lida como caminho aninhado, e a resposta vinha vazia, sem erro.
    O escape vale para todo caminho: os filtros e operadores da listagem e
    dos totais, `conditions`, o `source_conditions` e o `fields` das
    assinaturas, o `$from` dos templates e o `token_path` das conexões, nos
    dois backends. `\\` é a barra invertida literal antes de um ponto ou no
    fim da chave. Ver [Endpoints](api/endpoints.md#get-listar-e-contar).

    **O que fazer.** Nada: caminho sem `\` significa exatamente o mesmo de
    antes, e o que já estava cadastrado segue igual. Na URL, a barra
    invertida vai como `%5C`.

=== "Destinos internos"

    **O que mudou.** Uma conexão de destino pode apontar para a rede
    interna quando quem opera o ambiente libera o destino em
    `CASEHUB_DELIVERY_INTERNAL_DESTINATIONS`, por faixa de endereços e por
    automação, com portas, `http` sem TLS (sempre pelo IP) e uma CA
    própria opcionais. A
    liberação casa pelo endereço para onde o host resolve, e laço local,
    link-local, metadata, multicast e faixas reservadas nunca são
    liberáveis. As recusas da guarda passam a contar em
    `casehub.delivery.destination_refusals`. Ver
    [Entregas para outras APIs](api/entregas.md#base_url-exige-tls-e-destino-externo).

    **O que fazer.** Nada, para quem não usa: sem entrada que cubra o
    endereço, o cadastro responde o mesmo `400 invalid_connection_config`
    de antes. Uma conexão que só existe por exceção (`http`, ou IP interno
    na URL) é conferida de novo antes de cada login, entrega e teste: se a
    entrada sair do ambiente, nada mais é enviado ao destino, e a conexão
    acaba desativada com o motivo em `disabled_reason`.

=== "Só /v1 no prod"

    **O que mudou.** No profile `prod`, a API passa a responder só em
    `/v1/`, `/health` e `/ready`, e o resto da raiz é do painel do CaseHub.
    Até aqui, um caminho sem o prefixo, como `/cases`, também chegava à
    API. No `uat`, que não tem painel, a raiz continua indo para a API.

    **O que fazer.** Confira que toda chamada leva o `/v1`. O SDK já monta
    as rotas com ele, mas a `CASEHUB_TOKEN_URL` é escrita à mão e precisa
    terminar em `/v1/auth/token`. Uma chamada sem o prefixo passa a
    receber a página do painel, em HTML, no lugar da resposta da API.

=== "SDK 0.11.0"

    **O que mudou.** Só texto: as docstrings de `count_cases` e a ajuda do
    comando `count-cases` passam a citar `batch_ref` como dimensão de
    `group_by`. Nenhum método mudou de comportamento.

    **O que fazer.** Nada. O SDK 0.10.0 já repassa `group_by=batch_ref`; o
    que decide se a dimensão existe é a API, a partir da 0.11.0.

---

## Templates de montagem — API 0.10.0 e SDK 0.10.0

=== "Templates de montagem"

    **O que mudou.** O motor que monta a requisição de uma entrega ganhou
    cadastro próprio, fora de qualquer assinatura: `/v1/render-templates`,
    seis rotas novas. Um template `request` é a requisição de entrega, na
    gramática do `request_spec`; um `view` é uma visão do `source_record`,
    que transforma o registro na saída sem gravar nada. O template declara
    o `source_schema` que lê, e a consulta devolve os campos que ele usa
    (`inputs`), conferidos contra o schema cadastrado — só alerta, nunca
    recusa. Há prévia de um template gravado e de um rascunho, contra um
    caso ou contra um registro de exemplo. Ver
    [Templates de montagem](api/templates.md).

    **O que fazer.** Nada, para quem não usa: nenhuma rota que já existia
    mudou de comportamento. A revisão do banco desta versão só acrescenta
    (uma tabela vazia e uma coluna nula), e o serviço a aplica sozinho na
    subida.

=== "Leituras montadas"

    **O que mudou.** `GET /v1/cases` e a consulta de um caso aceitam
    `render_template=<nome>`, e devolvem `rendered` com o que o template
    monta para cada caso. É como um frontend lê o mesmo caso em visões
    diferentes; as visões de um schema se descobrem por
    `GET /v1/render-templates?source_schema=<nome>&kind=view`. Ver
    [Endpoints](api/endpoints.md#get-listar-e-contar).

    **O que fazer.** Nada: sem o parâmetro, a resposta é a de antes, sem a
    chave `rendered`. Um cliente que valide a resposta da consulta de um
    caso com modelo estrito só vê a chave nova quando pedir.

=== "Assinaturas com template"

    **O que mudou.** Uma assinatura pode usar `template` no lugar de
    `request_spec`: um `request` na entrega para outra API, ou um `view` no
    webhook clássico, onde o `source_record` do payload passa a sair
    montado pela visão. A referência é viva — editar o template muda as
    próximas entregas — e remover um template em uso responde
    `409 render_template_in_use`. Ver [Webhooks](api/webhooks.md) e
    [Entregas para outras APIs](api/entregas.md).

    **O que fazer.** Nada: assinatura sem `template` responde e entrega
    exatamente como antes, inclusive sem a chave `template` na resposta.
    Para trocar um `request_spec` inline por um template, cadastre o
    template, confira com a prévia e mande
    `{"template": "<nome>", "request_spec": null}` num `PATCH`. **A ordem
    das chaves do corpo muda nessa troca**: o template guarda a ordem
    declarada, e o inline não guardava — confira com o destino se ela
    importa antes de trocar.

=== "SDK 0.10.0"

    **O que mudou.** Os seis métodos de template nos dois clientes
    (`upsert_render_template`, `get_render_template`,
    `list_render_templates`, `delete_render_template`,
    `preview_render_template` e `preview_render_template_draft`),
    `render_template` e `render_connection` em `get_case` e `list_cases`,
    e os comandos correspondentes na CLI. Nenhum método que já existia
    mudou de comportamento sem os parâmetros novos.

    **O que fazer.** Para usar os recursos novos, `casehub>=0.10.0` e a
    API a partir da 0.10.0. Contra uma API anterior, as rotas novas
    respondem `404`. Ver
    [Cliente síncrono](sdk/cliente.md#templates-de-montagem).

---

## Merge, totais e schemas do registro — API 0.9.0 e SDK 0.9.0

=== "Merge do `source_record`"

    **O que mudou.** O `PUT` de caso ganhou `on_conflict` (`update`, o
    padrão, ou `merge`) e o lote passou a aceitar `merge`. Com `merge`, o
    `source_record` enviado é **fundido** no gravado: objetos se fundem em
    qualquer nível, lista, texto, número, booleano e `null` enviados
    substituem, e nenhuma chave gravada é apagada. A fusão é atômica e
    idempotente, e o registro fundido respeita o mesmo limite de tamanho
    (`413 source_record_too_large`, sem gravar nada). Ver
    [Endpoints](api/endpoints.md#merge-do-source_record).

    **O que fazer.** Nada, para quem não usa: sem `on_conflict`, o `PUT`
    e o lote substituem o registro inteiro, como sempre. Quem hoje lê o
    caso, mescla no cliente e regrava pode passar a mandar só o que é
    novo, com `merge`.

=== "Totais de casos"

    **O que mudou.** Rota nova, `GET /v1/cases/totals`: quantos casos
    casam com os filtros, e quantos em cada grupo, sem buscar página nem
    ler o `source_record`. Aceita os mesmos filtros da listagem, e
    `group_by` por `environment`, `status` e `source_schema`. Ver
    [Endpoints](api/endpoints.md#get-totais).

    **O que fazer.** Nada: a listagem não muda. Na primeira subida da
    0.9.0, o serviço cria um índice novo em `case_import` antes de
    atender — 2,3 s medidos com 1 milhão de casos.

=== "Schemas do registro"

    **O que mudou.** Seis rotas em `/v1/source-schemas`: cadastrar,
    consultar (com a lista plana `fields`), listar, remover, inferir dos
    casos gravados e validar um registro sem gravar. Com schema
    cadastrado para o `source_schema` enviado, o `PUT` e o lote passam a
    trazer `schema_check` com os alertas — **nada é recusado**. Três
    códigos de erro novos: `source_schema_not_found`,
    `invalid_source_schema` e `invalid_source_schema_name`. Ver
    [Schemas do registro](api/schemas.md).

    **O que fazer.** Nada: sem schema cadastrado, a resposta da gravação é
    a de antes, byte por byte. Quem valida a resposta com um modelo
    estrito precisa aceitar a chave opcional `schema_check` antes de
    cadastrar o primeiro schema.

=== "SDK 0.9.0"

    **O que mudou.** `on_conflict` em `upsert_case` (e `merge` no lote),
    `count_cases` e os seis métodos de schema, nos dois clientes, com os
    comandos correspondentes na CLI. Nenhum método que já existia mudou
    de assinatura, e nenhum parâmetro novo tem padrão do lado do SDK.

    **O que fazer.** Para usar os recursos novos, `casehub>=0.9.0` e a API
    a partir da 0.9.0. Contra uma API anterior, as chamadas novas
    respondem `400` (o `on_conflict` no corpo estrito) ou `404` (as rotas
    novas); todo o resto funciona como antes. Ver
    [Cliente síncrono](sdk/cliente.md#fundindo-em-vez-de-substituir).

---

## Anexos de caso, expurgo protegido e observabilidade — API 0.8.0 e SDK 0.8.1

=== "Anexos de caso"

    **O que mudou.** Quatro rotas novas sob o caso, para gravar (com
    substituição pelo mesmo nome), listar, baixar e remover documentos
    binários, como o PDF de um comprovante. Conteúdo cru no corpo do
    `PUT`, download em streaming com `ETag` igual ao sha256. Por padrão,
    só `application/pdf`, até 25 MB, 50 por caso. Nenhum modelo publicado
    muda. Ver [Endpoints](api/endpoints.md#anexos-de-caso) e os códigos
    novos em [Erros](api/erros.md).

    O anexo tem **prazo próprio**, separado do prazo do caso:
    `ATTACHMENT_RETENTION_DAYS_<AUTOMATION>[_<ENVIRONMENT>]`, padrão de 15
    dias. Ele nunca sobrevive ao caso. Ver
    [Retenção](api/retencao.md#anexos-de-caso).

    **O que fazer.** Nada, para quem não usa anexos: a mudança é
    aditiva.

=== "SDK: anexos"

    **O que mudou.** `upsert_attachment`, `list_attachments`,
    `download_attachment` e `delete_attachment`, nos dois clientes, e os
    comandos correspondentes na CLI. O SDK manda o sha256 do conteúdo no
    upload e confere o download contra o sha256 anunciado pela API; um
    download que não confere levanta `AttachmentChecksumError`, nova, e
    não devolve o conteúdo.

    **O que fazer.** Fixe `casehub>=0.8.1` (não a 0.8.0, ver
    [Versões do SDK a evitar](#versoes-do-sdk-a-evitar)) e a API a partir
    da 0.8.0: contra uma API anterior, as chamadas de anexo respondem
    404. Ver [Cliente síncrono](sdk/cliente.md#anexos-de-caso).

=== "Métricas e logs com nomes novos"

    **O que mudou.** As métricas e os atributos HTTP passaram para a
    convenção semântica **estável** do OpenTelemetry.

    | Antes | Agora |
    |---|---|
    | `http_server_duration_milliseconds_*` | `http_server_request_duration_seconds_*` |
    | rótulo `http_target` | `http_route`, sem o `/v1` (`/cases`) |
    | rótulo `http_status_code` | `http_response_status_code` |
    | rótulo `http_method` | `http_request_method` |
    | span `net.peer.ip` | `client.address` |

    Nos logs, os campos `otelTraceID`, `otelSpanID`, `otelServiceName` e
    `otelTraceSampled` saíram: eram cópias de `trace_id`, `span_id` e
    `service_name`, que continuam chegando.

    **O que fazer.** Painel, alerta ou query salva que use os nomes
    antigos precisa trocar para os novos. Para voltar à convenção antiga
    sem trocar de versão, defina `OTEL_SEMCONV_STABILITY_OPT_IN=` (vazio)
    no ambiente do serviço; com `http/dup`, ele emite as duas. Ver
    [Observabilidade](operacao/observabilidade.md).

=== "Erros e recusas de credencial com rastro"

    **O que mudou.** Toda resposta de erro (4xx e 5xx), em qualquer
    rota, gera um log com o código do erro, a rota e, com token válido,
    a automação; e conta na métrica nova `casehub.api.errors`. Toda
    recusa de credencial (401, 403) sai no log com a etapa e o
    **motivo** — token vencido, assinatura inválida, automação errada —
    e conta em `casehub.auth.failures`.

    **O que fazer.** Nada: nenhuma resposta muda, e o motivo não vai
    para o corpo. É o que responde "por que este client novo recebe
    401?" sem depurar às cegas. Ver
    [Observabilidade](operacao/observabilidade.md#quando-algo-e-recusado).

=== "`source_record` de até 10 MB"

    **O que mudou.** O teto por registro subiu de 256 KB para **10 MB**
    (`CASEHUB_MAX_SOURCE_RECORD_BYTES`). A página que devolve ou monta
    os registros (`include=source_record` ou `render_with`) ganhou um
    orçamento de bytes, `CASEHUB_MAX_LIST_SOURCE_BYTES`, padrão 100 MB:
    passou dele, a resposta é `400 invalid_request`, e basta pedir um
    `page_size` menor.

    **O que fazer.** Um ambiente que fixe
    `CASEHUB_MAX_SOURCE_RECORD_BYTES=262144` mantém o limite antigo:
    troque por `10485760` ou remova a variável. Quem pagina com
    `include=source_record` e registros grandes deve estar pronto para
    o 400 e reduzir a página.

!!! danger "Ação obrigatória para quem opera: a sentinela do expurgo"
    O expurgo por prazo, **inclusive o de casos**, passa a exigir o
    parâmetro `CASEHUB_RETENTION_CANARY` no namespace do serviço no
    ParamManager. Sem ele, nada é removido por prazo e
    `casehub.retention.skipped` sobe. Cadastre-o (valor `ok`) **antes**
    de atualizar. Ver [Retenção](api/retencao.md#sem-a-sentinela-nada-sai-por-prazo).

---

## Motor único de montagem e condições unificadas — API 0.7.0

Tudo aqui é **aditivo**: assinatura, consulta e especificação de
requisição cadastradas antes continuam significando o mesmo, sem
migração. Duas recusas novas no cadastro pedem conferência, e estão no
aviso ao fim da seção.

- **Dez operadores de conteúdo, e grupos.** `present`, `blank`,
  `matches`, `not_matches`, `in` e `not_in` se juntam a `eq`, `ne`,
  `exists` e `not_exists`, em `source_conditions`, em
  `success_rule.body` e na listagem. Um item pode ser um grupo
  `{"any": [...]}` (OU) ou `{"all": [...]}` (E), aninhável até 3
  níveis, e `GET /v1/cases` aceita a gramática inteira em
  `conditions`. Ver [Endpoints](api/endpoints.md#get-listar-e-contar).
- **Expressão regular portável.** `matches`/`not_matches` aceitam só o
  subconjunto que significa o mesmo no serviço e no banco; o que sai
  dele é recusado com `400`, inclusive as formas que custariam tempo
  exponencial. A lista está na mesma página.
- **Escolha ordenada no `request_spec`.** `$first` usa o primeiro
  candidato que tem valor, com guarda opcional por `$when`/`$then`;
  `$null_as_absent` trata `null` gravado como ausência; `$alert`
  registra o rótulo de um campo que ficou vazio, sem derrubar a
  entrega. Ver [Entregas para outras APIs](api/entregas.md).
- **Aviso de campo vazio.** O que `$alert` marca aparece em `warnings`
  no `/preview` e num log do serviço por rótulo, **só na primeira
  tentativa** de cada entrega. O aviso carrega rótulo e contagem, nunca
  o conteúdo do caso.
- **`GET /v1/cases?render_with=<assinatura>`** acrescenta a cada item
  um `rendered` com o que aquela assinatura enviaria para o caso, na
  mesma forma do `/preview`. Nada é enviado.
- **`once_per_case`** na assinatura (padrão `false`): com `true`, o
  caso é entregue no máximo uma vez, por mais que mude depois. É o que
  um destino que **inicia um processo** a cada chamada precisa. Ver
  [Webhooks](api/webhooks.md).

!!! warning "Duas recusas novas no cadastro, e como conferir"
    As duas valem para especificação **já gravada**, e nenhuma delas
    muda o que é entregue — elas recusam no `POST`/`PATCH` o que antes
    era aceito e só quebrava na hora de montar.

    **Substituição de `regex_replace` que não combina com o padrão**
    (`\9` sem grupo 9, por exemplo) passa a responder `400`. Antes era
    aceita e derrubava a montagem depois.

    **`$secret` ou `$const` com chave extra no mesmo objeto**, no
    template de login de uma conexão, passa a ser recusado. Quem já
    tem conexões cadastradas pode listar as que seriam recusadas com
    `scripts/auditar_conexoes.py`, sem imprimir segredo nenhum, antes
    de atualizar o serviço.

!!! note "Quem instala o serviço: `pydantic>=2.12`"
    Abaixo dessa versão o campo `rendered` aparecia como `null` em
    todo item de `GET /v1/cases`, mesmo sem `render_with`.

## Entrega para APIs de terceiros — API 0.6.0

Uma assinatura deixou de só saber entregar o payload do CaseHub: ela
pode entregar **no formato de uma API que já existe**, com o verbo, o
caminho, os cabeçalhos e o corpo que aquela API exige.

Ver [Entregas para outras APIs](api/entregas.md) para o desenho
completo. O essencial:

- **Conexão de destino** (`/v1/delivery-connections`): para onde
  entregar e como autenticar, **compartilhada** entre assinaturas. Sete
  modos de autenticação, incluindo login em endpoint próprio do destino
  com o token lido por caminho configurável.
- **Especificação de requisição** na assinatura: um template JSON cuja
  **forma é a forma do destino** — é o que permite montar um corpo em
  array de pares rótulo-valor a partir de um registro aninhado. Quinze
  tratamentos de valor (expressão regular, dicionário, data, caixa,
  recorte, conversão).
- **Pré-visualização** (`POST /v1/webhooks/{id}/preview`): mostra o que
  seria enviado, sem enviar nada.
- **Teste de conexão**: autentica de verdade no destino, para credencial
  errada aparecer no cadastro e não como entrega falhando de madrugada.

!!! danger "Mudança de comportamento: redirecionamento não é mais seguido"
    Vale **também para o webhook clássico**, e é a única coisa aqui que
    um consumidor pode notar.

    Antes, uma entrega cujo destino respondesse `301`/`302`/`303` era
    seguida automaticamente — e ao seguir, o serviço trocava o verbo por
    `GET` e **descartava o corpo**. O destino respondia `200` a uma
    leitura vazia, e o caso era registrado como entregue **sem nada ter
    chegado**. O cabeçalho de autorização também era reenviado ao
    endereço apontado, que pode ser de outro host.

    Agora o redirecionamento é erro de configuração: a entrega falha,
    entra no backoff, e o registro nomeia o endereço apontado. **Se
    alguma assinatura sua depende de um destino que redireciona, aponte-a
    para o endereço final.**

**Assinatura sem especificação continua idêntica**: mesmo verbo, mesmo
corpo, mesmos cabeçalhos `X-Casehub-*` e a mesma assinatura HMAC.

## HTTPS no profile `prod` e `total_pages` — API 0.5.0

A troca para HTTPS **exige ação** de quem consome uma instalação que usa o
profile `prod`. O `total_pages` é aditivo.

=== "Só HTTPS no `prod`"

    **O que mudou.** O nginx do profile `prod` passa a atender a API só
    por HTTPS, na porta 443. A porta 80 responde `308` para o endereço
    `https://` e não atende mais a API. O profile `uat` continua em HTTP.

    **Por quê.** O token Bearer trafegava em texto claro entre o consumidor
    e o proxy.

    **O que fazer.** Troque `CASEHUB_BASE_URL` e `CASEHUB_TOKEN_URL` para
    `https://`. **O SDK não segue redirecionamento**: um cliente ainda em
    `http://` recebe o `308` como erro HTTP, em vez de ser levado ao
    HTTPS — e o token dessa tentativa já saiu em texto claro.

=== "`total_pages` nas listagens"

    **O que mudou.** `GET /v1/cases`, `GET /v1/webhooks` e
    `GET /v1/webhooks/{id}/deliveries` devolvem `total_pages` ao lado de
    `total`, `page` e `page_size`. Lista vazia devolve `0`.

    **Por quê.** Saber quantas páginas uma listagem tinha exigia calcular
    `ceil(total / page_size)` no cliente.

    **O que fazer.** Nada é obrigatório: o campo é aditivo. No SDK,
    `list_cases` devolve o corpo como veio, então o campo já aparece sem
    atualizar o `casehub`.

---

## Webhooks — API 0.4.0

Um consumidor passa a poder cadastrar uma URL própria e **receber** os
casos que lhe interessam, em vez de só puxar `GET /v1/cases` em laço.

=== "O que mudou"

    Sete rotas novas em `/v1/webhooks`: cadastro, listagem, consulta,
    alteração, remoção, o log de entregas e o reenvio de uma entrega que
    falhou.

    As regras de cada assinatura são **os mesmos filtros que a listagem
    já aceita** — nenhum vocabulário de consulta novo. A assinatura
    pertence à automação do client OIDC que a criou, como todo o resto do
    serviço.

    Cada entrega vai assinada com HMAC-SHA256 no header
    `X-Casehub-Signature`, sobre `<t>.<corpo>`. O segredo é devolvido
    **uma única vez**, na criação.

=== "O que fazer"

    Nada é obrigatório: quem consome por `GET /v1/cases` continua
    consumindo igual. O cursor incremental permanece sendo a recuperação
    de longo prazo — o log de entregas tem prazo de 30 dias.

    Se for cadastrar, leia antes a regra que decide se a assinatura vai
    funcionar: **regra que depende de conteúdo exige
    `cursor_field: updated`**. Com `created`, o caso é avaliado só no
    instante em que nasce, e o que a automação gravar depois nunca é
    reconsiderado — a assinatura fica muda, sem erro.

    Ver [Webhooks](api/webhooks.md).

!!! info "O SDK não cobre essas rotas"
    `casehub` cobre as rotas de caso. As de webhook se chamam por HTTP
    direto, com o mesmo `Bearer`. Cadastrar é operação de configuração,
    feita uma vez — não de fluxo.

### Regras mais finas de entrega, e a reavaliação — API 0.4.0 e 0.4.1

`source_conditions` (`exists`, `not_exists`, `eq`, `ne` sobre o
`source_record`) e `events` (`case.created`, `case.updated`) respondem
juntos *"só me mande depois que a automação terminar de montar o caso"*.

A regra é **reavaliada no momento da entrega**, e desde a 0.4.1 isso
cobre **todas** as regras da assinatura — `status`, `batch_ref`,
`source_schema`, `source_filters` e o tipo de evento. Apertar a regra com
um `PATCH` faz o que já estava na fila e deixou de casar terminar em
`abandoned`, com o motivo no log, sem sair para a URL do parceiro.

!!! warning "Condição booleana estava invertida antes da 0.4.1"
    `{"op": "eq", "value": true}` era guardado como `"True"` enquanto o
    banco compara `"true"`: a condição nunca casava, e a `ne` equivalente
    casava sempre — sem erro em lugar nenhum. Se você cadastrou uma
    condição com valor booleano antes da 0.4.1, **recadastre-a**.

---

## Cursor incremental e três filtros novos — API 0.4.0

=== "`created_since` / `updated_since`"

    **O que mudou.** `GET /v1/cases` passou a aceitar os dois parâmetros
    de cursor. Até aqui não havia como perguntar "o que mudou desde a
    última vez que olhei": `started_from` filtra a data do registro **na
    origem**, que pode ser de anos atrás num caso criado hoje.

    Quando um dos dois é usado, a listagem ordena pelo campo do cursor;
    sem eles, segue ordenando por `started_at`.

    **O que fazer.** Se você paginava a lista inteira para descobrir
    novidades, troque pelo cursor — e **releia uma janela de alguns
    segundos para trás**. Uma linha carimbada antes pode ser gravada
    depois, e apareceria atrás de um cursor que já passou. Os filtros são
    `>=`, então repetir o instante devolve a linha do limite de novo:
    trate por `case_id` e a repetição sai de graça. A perda, não tem
    conserto.

=== "`exists`, `not_exists` e `ne`"

    **O que mudou.** Três operadores novos sobre o `source_record`,
    somando com o `filter` que já existia. Todos repetíveis, com `AND`
    entre eles.

    **O que fazer.** Nada — são aditivos. Mas saiba que **`not_exists`
    não é `ne`**: comparar valor exige que haja valor, então um caminho
    ausente não casa com `ne` nem com `filter`. E `exists` pergunta pela
    **chave**, não pelo valor: casa inclusive quando o valor é `null`,
    objeto ou lista.

    Os quatro operadores contam para o **mesmo** teto
    (`CASEHUB_MAX_SOURCE_FILTERS`), agora somados — dividir a consulta
    entre eles não dobra mais o limite.

    Ver [Endpoints](api/endpoints.md#get-listar-e-contar).

!!! note "O SDK não declara esses parâmetros"
    `ListCasesParams` não inclui o cursor nem os três operadores. Eles
    atravessam mesmo assim, mas um verificador de tipos reclama, e a CLI
    não os expõe. Ver [Cliente síncrono](sdk/cliente.md).

---

## Trocar só o status — API 0.4.0 e SDK 0.6.0

=== "`PATCH` de caso e o status `cancelado`"

    **O que mudou.** Nova rota
    `PATCH /v1/cases/{environment}/{automation}/{case_id}`, que muda
    **só o status**. E um status novo, `cancelado` — para o caso que
    deixou de existir na origem antes de ser tratado, distinto de
    `concluido` (foi tratado e acabou) e de `falhou` (tentou e não
    conseguiu).

    **Por quê.** `PUT` e lote exigem `status` **e** `started_at`, então
    corrigir só o estado obrigava a ler o caso antes para reescrever o
    resto igual — duas chamadas, e uma janela entre elas.

    **O que fazer.** Acrescentar um valor ao enum é aditivo: nada que já
    era aceito deixou de ser. Se o seu código valida `status` contra uma
    lista própria, acrescente `cancelado` a ela.

=== "SDK: `patch_case_status`"

    **O que mudou.** O método existe nos dois clientes, síncrono e
    assíncrono. `expected_status` é opcional: preenchido, a troca só
    acontece se o estado atual bater, e a API responde 409 sem escrever
    nada quando não bate.

    **O que fazer.** Fixe `casehub>=0.6.0` e a API a partir da 0.4.0.

    ```python
    client.patch_case_status(
        environment='prod',
        automation='minha-automacao',
        case_id='a1b2c3',
        status='cancelado',
        expected_status='aberto',
    )
    ```

    !!! danger "Ele **não cria** o caso — e isso é 404"
        Ao contrário do `upsert_case`. Um `case_id` que nunca foi
        importado, ou publicado sob outro `environment`/`automation`,
        levanta `APIHTTPError` com `status_code=404`, nos dois modos.
        Quem tratava só o 409 recebe essa exceção sem esperar.

=== "SDK 0.6.1: `status_code` virou atributo"

    **O que mudou.** `APIHTTPError` passa a expor `status_code` e
    `message` como atributos.

    **Por quê.** O número existia só dentro da mensagem formatada, então
    distinguir um erro esperado de um inesperado obrigava a procurar
    substring no texto da exceção — texto que muda quando alguém
    reescreve a frase. O caso concreto é o 409 do `expected_status`, que
    não é falha: é outro processo tendo escrito primeiro, com informação
    mais nova.

    **O que fazer.** Troque a busca por substring por
    `except APIHTTPError as e: if e.status_code == 409:`.

---

## Lote sabe pular o que já existe — API 0.3.0 e SDK 0.5.0

Nada a fazer para continuar como está: o default não mudou e as chaves
novas na resposta são aditivas. É opt-in.

=== "`on_conflict` no lote"

    **O que mudou.** `POST /v1/cases/batch` aceita `on_conflict`, com
    `update` (default, idêntico ao de antes) ou `skip`. No SDK,
    `upsert_cases_batch` ganhou o parâmetro homônimo nos dois clientes;
    omitido, nada é enviado e quem decide é o servidor. Desde a **0.7.0**
    a CLI também o expõe, em `--on-conflict`.

    **Por quê.** O upsert substitui os campos enviados, **sem merge**.
    Quem republica a mesma fonte a cada ciclo regrava o caso inteiro toda
    vez e apaga o que outro processo tenha acrescentado depois — sem erro
    e sem log.

    **O que fazer.** Se a sua fonte é relida periodicamente, passe
    `on_conflict='skip'` e fixe `casehub>=0.5.0`. Espere `upserted` cair
    a `0` em regime estacionário — isso é sucesso, e é o `skipped` ao
    lado que diz por quê.

    !!! tip "É também o que torna um webhook silencioso quando nada mudou"
        No modo `update` a recaptura carimba `updated_at` de tudo, e uma
        assinatura com `cursor_field: updated` receberia a base inteira a
        cada ciclo.

=== "`created` e `skipped` na resposta"

    **O que mudou.** A resposta do lote traz `created` (os `case_id`
    criados naquela chamada) e `skipped` (quantos já existiam e foram
    deixados como estavam), além do `upserted` de sempre.

    **Por quê.** A informação já existia do lado do servidor e era
    descartada. Sem ela, quem publica não tem como agir só sobre o que é
    novo — disparar um enriquecimento, por exemplo — sem uma consulta a
    mais.

    **O que fazer.** Nada é obrigatório. `upserted` mantém o sentido de
    "linhas gravadas", então o que foi pulado não entra nele. O SDK
    repassa o corpo como veio.

---

## Token pela própria API — API 0.2.0 e SDK 0.4.0

Quem integra deixa de precisar conhecer o endereço do provedor de
identidade: o token se pede à própria API do CaseHub.

=== "Peça o token em `/v1/auth/token`"

    **O que mudou.** A API expõe `POST /v1/auth/token` e
    `POST /v1/auth/refresh`. As duas aceitam o formato OAuth2
    (`application/x-www-form-urlencoded`) e também JSON, e nenhuma exige
    credencial — são o caminho para obtê-la.

    **Por quê.** O endereço do realm passa a ser configuração do serviço,
    e não algo que cada automação carregue em cada ambiente.

    **O que fazer.** Aponte o `token_url` do SDK para
    `<base_url>/v1/auth/token`. Nada mais muda: a API repassa ao provedor
    de identidade, que continua sendo quem assina o token.

    ```python
    client = CaseHubClient(
        base_url='https://casehub.interno',
        client_id='minha-automacao',
        client_secret='...',
        token_url='https://casehub.interno/v1/auth/token',
    )
    ```

    Pedir direto ao provedor continua funcionando — é o caminho para
    depurar com a API fora do ar.

    Ver [Autenticação](api/autenticacao.md).

=== "`api_key` saiu — e não volta"

    **O que mudou.** `Authorization: Bearer <JWT>` é a única forma de
    autenticar. No servidor, os modos `apikey` e `dual` foram removidos:
    um serviço configurado com eles **não sobe**. No SDK, o parâmetro
    `api_key` saiu de `CaseHubClient`/`AsyncCaseHubClient`, junto da flag
    `--api-key` da CLI.

    A CLI **parou de pedir credencial interativamente**: antes, sete
    comandos perguntavam por uma chave antes de qualquer outra coisa.
    `casehub health` responde direto.

    **Por quê.** O header `X-API-Key` autenticava com qualquer string não
    vazia e escapava da autorização por automação. O que restava no SDK
    era um caminho que só produzia `401` — configurável, e por isso capaz
    de enganar.

    **O que fazer.** Provisione um client `client_credentials` por
    automação, com `client_id` igual ao nome dela, e configure
    `client_id`, `client_secret` e `token_url` (os três juntos; parcial
    falha na construção).

---

## Versões do SDK a evitar

!!! danger "Não use a 0.8.0 para anexos"
    Dois defeitos, corrigidos na **0.8.1**. Um nome de anexo (ou um
    `case_id`) igual a `.` ou `..` levava a requisição a outro recurso:
    `..` num upload mandava o PDF para a rota de gravação **do caso**. E
    um download sem `ETag` — removido por um proxy no caminho — voltava
    **sem conferência** do sha256. Use a **0.8.1** ou superior.

!!! danger "Não instale a 0.7.0"
    Ela saiu com `casehub.__version__` parado em `'0.6.1'` enquanto a
    distribuição já dizia `0.7.0`: qualquer consumidor que leia
    `__version__` recebe a versão errada. Use a **0.7.1** ou superior.

!!! warning "Exceções voltaram a sobreviver a `pickle` — SDK 0.7.0"
    `APIHTTPError`, `APIConnectionError` e `APITimeoutError` levantavam
    `TypeError` ao serem reconstruídas, o que **mascarava o erro HTTP
    real** justamente onde ele cruza fronteira de processo:
    `ProcessPoolExecutor`, multiprocessing, ou qualquer camada de retry
    que serialize a exceção capturada.

    Isso passou a importar mais desde a 0.6.1, que pede que o chamador
    guarde e inspecione a exceção para ler o `status_code`.

---

## Robustez do contrato — API 0.4.0

Sem ação necessária, mas mudam o que você vê quando algo dá errado.

**Caractere nulo no `source_record` vira erro do item, não 500.** Um
`U+0000` em qualquer chave ou valor é recusado com `invalid_source_record`
— no lote, sem derrubar os demais itens. Antes, a exceção do driver subia
até o handler genérico e virava `500 internal_error` sem indicar qual
item do lote falhou. É comum em dado vindo de arquivo de largura fixa de
mainframe.

**O `status` da resposta passou a declarar o enum no schema publicado**,
em vez de uma string livre. A entrada já declarava os estados possíveis e
a saída não — quem lia só o contrato de resposta no Swagger não tinha
como saber quais valores esperar.

**`created_at` e `updated_at` são carimbados pelo banco**, não pelo
relógio do processo. Sem consequência com um processo só, e pré-requisito
de qualquer consumo incremental confiável quando houver mais de um.

**A página `/docs` voltou a abrir.** As rotas de `/v1/auth/*` declaravam
o corpo por referência a um schema que nunca era registrado, e o Swagger
UI substituía a página inteira por "Could not resolve reference" — nenhuma
rota era exibida.
