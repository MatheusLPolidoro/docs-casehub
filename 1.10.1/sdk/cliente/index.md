# Cliente síncrono

`CaseHubClient` é o caminho padrão para consumir a API a partir de
código Python síncrono.

```python
from casehub import CaseHubClient

with CaseHubClient(
    base_url='https://casehub.interno',
    client_id='minha-automacao',
    client_secret='...',
    token_url='https://casehub.interno/v1/auth/token',
) as client:
    client.upsert_case(
        environment='prod',
        automation='minha-automacao',
        case_id='a1b2c3',
        status='aberto',
        started_at='2026-08-20T09:00:00-03:00',
        source_record={'referencia': 'REF-12345', 'origem': 'lote-a'},
    )
```

!!! tip "Use `with` (ou chame `close()`)"
    O cliente mantém uma sessão HTTP persistente — é o que evita
    reabrir conexão a cada chamada e permite reaproveitar o token OIDC
    em cache. Sem fechar, a conexão vaza.

## Construção

```python
CaseHubClient(
    base_url,
    *,
    client_id=None,
    client_secret=None,
    token_url=None,
    timeout=30,
)
```

| Parâmetro | Observação |
|---|---|
| `base_url` | Endereço da API. |
| `client_id` / `client_secret` / `token_url` | OIDC. **Os três juntos, ou nenhum** — configuração parcial levanta `ValueError` na construção. |
| `timeout` | Segundos, default 30. |

O `token_url` aponta para a própria API (`/v1/auth/token`), que
repassa ao provedor de identidade.

## Métodos

| Método | Corresponde a |
|---|---|
| `health()` | `GET /health` |
| `readiness()` | `GET /ready` |
| `upsert_case(...)` | `PUT /v1/cases/{env}/{automation}/{case_id}` |
| `patch_case_status(...)` | `PATCH /v1/cases/{env}/{automation}/{case_id}` |
| `upsert_cases_batch(...)` | `POST /v1/cases/batch` |
| `get_case(...)` | `GET /v1/cases/{env}/{automation}/{case_id}` |
| `list_cases(...)` | `GET /v1/cases` |
| `upsert_attachment(...)` | `PUT /v1/cases/{env}/{automation}/{case_id}/attachments/{name}` |
| `list_attachments(...)` | `GET /v1/cases/{env}/{automation}/{case_id}/attachments` |
| `download_attachment(...)` | `GET /v1/cases/{env}/{automation}/{case_id}/attachments/{name}` |
| `delete_attachment(...)` | `DELETE /v1/cases/{env}/{automation}/{case_id}/attachments/{name}` |
| `count_cases(...)` | `GET /v1/cases/totals` (API 0.9.0+) |
| `list_custom_statuses(...)` | `GET /v1/cases/totals?group_by=custom_status` (API 0.15.0+) |
| `upsert_source_schema(...)` | `PUT /v1/source-schemas/{name}` (API 0.9.0+) |
| `get_source_schema(...)` | `GET /v1/source-schemas/{name}` |
| `list_source_schemas()` | `GET /v1/source-schemas` |
| `delete_source_schema(...)` | `DELETE /v1/source-schemas/{name}` |
| `infer_source_schema(...)` | `GET /v1/source-schemas/{name}/inferred` |
| `validate_source_record(...)` | `POST /v1/source-schemas/{name}/validate` |
| `upsert_render_template(...)` | `PUT /v1/render-templates/{name}` (API 0.10.0+) |
| `get_render_template(...)` | `GET /v1/render-templates/{name}` |
| `list_render_templates(...)` | `GET /v1/render-templates` |
| `delete_render_template(...)` | `DELETE /v1/render-templates/{name}` |
| `preview_render_template(...)` | `POST /v1/render-templates/{name}/preview` |
| `preview_render_template_draft(...)` | `POST /v1/render-templates/preview` |
| `close()` | Fecha a sessão HTTP. |

Devolvem o JSON da resposta como `dict`, com três exceções:
`download_attachment` devolve os `bytes` do anexo, `delete_attachment`
devolve `None`, e `list_custom_statuses`, uma lista de textos.

!!! info "As rotas de webhook não têm método no SDK"
    `/v1/webhooks*` se chama por HTTP direto, com o mesmo `Bearer`. Ver
    [Webhooks](../api/webhooks.md#o-sdk-nao-cobre-webhooks).

### Publicando em lote

```python
resultado = client.upsert_cases_batch(
    environment='prod',
    automation='minha-automacao',
    cases=[
        {
            'case_id': 'a1',
            'status': 'aberto',
            'started_at': '2026-08-20T09:00:00-03:00',
            'source_record': {'referencia': 'REF-111'},
        },
        {
            'case_id': 'a2',
            'status': 'aberto',
            'started_at': '2026-08-20T09:01:00-03:00',
            'source_record': {'referencia': 'REF-222'},
        },
    ],
)

if resultado['errors']:
    logger.error('itens recusados: %s', resultado['errors'])
```

#### Não sobrescrever o que já existe

`on_conflict='skip'` deixa intacto o caso cujo `case_id` já existe — a
API não escreve **nada** nele. É o que uma fonte relida periodicamente
precisa: sem isso, cada releitura regrava o caso inteiro e desfaz o que
outro processo tenha acrescentado depois, sem erro e sem log.

```python
resultado = client.upsert_cases_batch(
    environment='prod',
    automation='minha-automacao',
    cases=casos,
    on_conflict='skip',
)

# `created` traz os case_id criados NESTA chamada — é o que permite
# agir só sobre o que é novo sem uma consulta antes.
for case_id in resultado['created']:
    disparar_enriquecimento(case_id)
```

Omitido, o campo não é enviado e quem decide o default é o servidor
(`update`, o comportamento de sempre). Com `skip`, espere `upserted`
cair a `0` e `skipped` subir em regime estacionário: é sucesso, não
falha. Ver [Endpoints](../api/endpoints.md).

!!! danger "Sempre inspecione `errors[]`"
    O lote responde 200 mesmo com itens recusados — o SDK **não**
    levanta exceção nesse caso, porque do ponto de vista HTTP a
    requisição funcionou. Ignorar `errors[]` é perder casos em silêncio.

!!! warning "Sempre envie `case_id` explícito"
    A API aceita itens sem `case_id` e gera um `auto-<hex>`, mas isso
    abre mão de idempotência: reprocessar duplica. Calcule uma chave
    natural estável a partir da fonte e envie sempre.

### Fundindo em vez de substituir

Desde o SDK 0.9.0, com a API 0.9.0 ou superior. `on_conflict='merge'` em
`upsert_case` — e em `upsert_cases_batch` — pede à API que **funda** o
`source_record` enviado no gravado, em vez de substituí-lo. É o que um
enriquecimento precisa: mandar só o que é novo, sem ler o caso antes.

```python
client.upsert_case(
    environment='prod',
    automation='minha-automacao',
    case_id='a1b2c3',
    status='em_andamento',
    started_at='2026-08-20T09:00:00-03:00',
    source_record={'enriquecimento': {'etapa_b': {'ok': True}}},
    on_conflict='merge',
)
```

Nenhuma chave gravada é apagada; objetos se fundem em qualquer nível, e
lista, texto, número, booleano e `None` enviados substituem. A regra
completa está em [Endpoints](../api/endpoints.md#merge-do-source_record).

!!! tip "Seguro de repetir"
    A fusão é atômica e idempotente: reenviar o mesmo corpo deixa o mesmo
    registro. Por isso o retry automático em 401 continua valendo.

!!! warning "Contra uma API anterior à 0.9.0, é 400"
    `on_conflict` no `PUT` é campo novo, e o corpo do contrato é estrito:
    a API antiga recusa com `400` em vez de substituir em silêncio. Sem o
    parâmetro, nada vai no corpo, e a escrita é a de sempre.

### Trocando só o estado

`patch_case_status` existe porque `upsert_case` e `upsert_cases_batch`
exigem `status` **e** `started_at`: corrigir só o estado obrigaria a ler
o caso antes para reescrever o resto igual — duas chamadas, e uma janela
entre elas.

```python
client.patch_case_status(
    environment='prod',
    automation='minha-automacao',
    case_id='a1b2c3',
    status='cancelado',
    expected_status='aberto',   # opcional
)
```

`expected_status` fecha essa janela sem exigir a leitura: se o estado
atual não bater, a API responde 409 e **não escreve nada**. Omitido, a
troca é incondicional.

Desde o SDK 0.13.0, com a API 0.15.0 ou superior, `status` é opcional, e
o método troca também o status customizado, com `custom_status` e
`expected_custom_status` nomeados — ver
[Status customizado](#status-customizado). A chamada posicional de antes
continua igual.

```python
from casehub.exceptions import APIHTTPError

try:
    client.patch_case_status(..., status='concluido', expected_status='aberto')
except APIHTTPError as e:
    if e.status_code == 409:
        ...   # outro processo escreveu primeiro, com informação mais nova
    elif e.status_code == 404:
        ...   # o caso não existe sob esse environment/automation
    else:
        raise
```

!!! warning "Ao contrário do `upsert_case`, ele **não cria** o caso"
    Um `case_id` que nunca foi importado — ou publicado sob outro
    `environment`/`automation` — responde **404**, nos dois modos. Quem
    trata só o 409 leva essa exceção sem esperar.

!!! tip "`status_code` é atributo, não substring da mensagem"
    Desde a 0.6.1, `APIHTTPError` expõe `status_code` e `message`.
    Distinguir um 409 esperado de um erro de verdade não exige mais
    procurar o número dentro do texto da exceção — texto que muda quando
    alguém reescreve a frase.

### Consultando

```python
pagina = client.list_cases(
    environment='prod',
    automation='minha-automacao',
    status='aberto',
    page=1,
    page_size=100,
    include='source_record',
    source_filters={'referencia': 'REF-12345'},
)

print(pagina['total'], len(pagina['items']))
```

`source_filters` vira um `filter=<caminho>=<valor>` por item na
query string.
Sem `include='source_record'`, os itens vêm sem o JSON.

!!! note "O que a assinatura tipada declara, e o que ela não declara"
    `ListCasesParams` declara `environment`, `automation`, `status`,
    `batch_ref`, `source_schema`, `started_from`, `started_to`,
    `include`, `page`, `page_size`, desde o SDK 0.8.0 `render_with` e,
    desde o SDK 0.10.0, `render_template` e `render_connection`, desde
    o SDK 0.12.0, `search` e, desde o SDK 0.13.0, `custom_status`.

    Os parâmetros de cursor (`created_since`, `updated_since`), os
    operadores de conteúdo — `exists`, `not_exists`, `ne` e, desde a
    API 0.7.0, `present`, `blank`, `matches`, `not_matches`, `in` e
    `not_in` — e o `conditions` em JSON **não** estão
    declarados. Eles
    atravessam mesmo assim — o que não é `None` vai para a query string
    como veio —, mas um verificador de tipos vai reclamar, e a CLI não
    os expõe. Ver [Endpoints](../api/endpoints.md#get-listar-e-contar).

### Contando casos

Desde o SDK 0.9.0, com a API 0.9.0 ou superior. `count_cases` conta direto
no banco, sem buscar página de casos — é o caminho de um painel.

```python
totais = client.count_cases(
    environment='prod',
    group_by=['source_schema', 'status'],
    source_filters={'referencia': 'REF-12345'},
)
# {'total': 1520, 'group_by': ['source_schema', 'status'],
#  'groups': [{'source_schema': 'registro.v1', 'status': 'aberto',
#              'count': 1000}, ...],
#  'truncated': False}
```

Aceita os mesmos filtros de `list_cases`. `group_by` aceita
`environment`, `status`, `source_schema`, com a API 0.11.0 ou superior,
`batch_ref` e, com a API 0.15.0 ou superior, `custom_status`, como texto
ou lista, e `conditions` em lista ou dicionário é serializado em JSON
pela lib. Ver
[Endpoints](../api/endpoints.md#get-totais).

Num painel por lote, o total de cada lote vem de
`count_cases(group_by='batch_ref')`, e a divisão por status, de
`count_cases(group_by=['batch_ref', 'status'])`. Não some a segunda para
ter o total: com `truncated` verdadeiro, o último lote vem pela metade.

### Procurando um termo

Desde o SDK 0.12.0, com a API 0.12.0 ou superior. `search` procura o
termo como parte de qualquer valor do `source_record`, do `case_id`, do
`batch_ref` e, com a API 0.15.0 ou superior, do `custom_status`, sem
saber o campo, e vale em `list_cases` e em `count_cases`:

```python
pagina = client.list_cases(
    environment='prod',
    search='maria',
    started_from='2026-11-01T00:00:00-03:00',
)
chips = client.count_cases(
    environment='prod', search='maria', group_by='status'
)
```

Não diferencia maiúsculas, mas diferencia acentos, e nomes de chave não
entram. Soma com os demais filtros, e o `total` e os totais saem exatos.
Até 200 caracteres; uma busca que passa de 120 s volta como `APIHTTPError`
com `status_code=400`, então mande sempre o período. O `timeout` do
cliente, de 30 s por padrão, corta antes: uma busca mais longa volta como
`APITimeoutError`. Numa API anterior à
0.12.0, o parâmetro é ignorado e a listagem vem **sem** a busca. Ver
[Endpoints](../api/endpoints.md#get-listar-e-contar).

### Status customizado

Desde o SDK 0.13.0, com a API 0.15.0 ou superior. `custom_status` é o
estado de controle **próprio de quem publica**, independente do `status`
do ciclo de vida: texto livre de 1 a 100 caracteres, sem caractere de
controle ou invisível e sem espaço nas pontas, guardado como veio. A
regra completa está em [Endpoints](../api/endpoints.md#status-customizado).

```python
from casehub import CLEAR

client.upsert_case(
    environment='prod',
    automation='minha-automacao',
    case_id='a1b2c3',
    status='em_andamento',
    started_at='2026-12-01T09:00:00-03:00',
    custom_status='aguardando_retorno',
)

# troca só ele, e só se ainda estiver como foi lido (senão 409)
client.patch_case_status(
    'prod',
    'minha-automacao',
    'a1b2c3',
    custom_status='aprovado',
    expected_custom_status='aguardando_retorno',
)

# limpa (manda null) e consulta
client.patch_case_status(
    'prod', 'minha-automacao', 'a1b2c3', custom_status=CLEAR
)
pagina = client.list_cases(custom_status=['aguardando_retorno', 'aprovado'])
totais = client.count_cases(group_by='custom_status', source_schema='registro.v1')

# os valores em uso, sem a contagem
client.list_custom_statuses(source_schema='registro.v1', environment='prod')
# ['aguardando_retorno', 'aprovado']
```

| Detalhe | Comportamento |
|---|---|
| `None` e `CLEAR` | `None` quer dizer "não informado" e não vai no corpo — no `PUT`, omitir mantém o gravado. `CLEAR` vai como `null`: em `custom_status`, limpa; em `expected_custom_status`, exige que o caso ainda não tenha status customizado. |
| itens do lote | vão como vieram, e `CLEAR` e `None` valem igual: os dois vão como `null`, e limpam. Para manter o gravado, não ponha a chave no item. |
| `patch_case_status` | `status`, `custom_status` ou os dois. Os campos novos são nomeados, e a chamada posicional de antes (`patch_case_status(env, auto, id, 'concluido')`) continua igual. Sem nenhum dos dois, a API responde 400. |
| filtro | `custom_status` em `list_cases` e em `count_cases`, como texto ou lista; a lista casa qualquer um dos valores (até 50), por igualdade exata. |
| `list_custom_statuses` | atalho sobre `count_cases(group_by='custom_status')`, com os mesmos filtros: devolve os valores não nulos, na ordem da API, sem a contagem. Se a API cortar os grupos no teto, levanta `TruncatedResultError` em vez de devolver a lista pela metade — estreite os filtros. |

!!! warning "Numa API anterior à 0.15.0, o filtro some em silêncio"
    A escrita com `custom_status`, o `patch_case_status` sem `status` e
    o `list_custom_statuses` voltam como `APIHTTPError` com
    `status_code=400`. Já o **filtro** de `list_cases` e `count_cases` é
    ignorado pela API, e a consulta vem inteira. Confira a versão antes
    de depender dele.

### Schemas do registro

Desde o SDK 0.9.0, com a API 0.9.0 ou superior.

```python
client.upsert_source_schema('registro.v1', {
    'type': 'object',
    'properties': {'referencia': {'type': 'integer'}},
    'required': ['referencia'],
})
client.get_source_schema('registro.v1')          # schema + 'fields'
client.list_source_schemas()                     # {'items': [...]}
client.infer_source_schema('registro.v1', sample_size=200)
client.validate_source_record('registro.v1', {'referencia': 'sete'})
client.delete_source_schema('registro.v1')       # {'ok': True}
```

Com schema cadastrado para o `source_schema` que você envia,
`upsert_case` e `upsert_cases_batch` devolvem também `schema_check`, com
os alertas de conformidade — **o caso é gravado de qualquer jeito**. O
nome do schema vai escapado como segmento de caminho. Ver
[Schemas do registro](../api/schemas.md).

### Templates de montagem

Desde o SDK 0.10.0, com a API 0.10.0 ou superior. Um template `view`
monta uma visão do `source_record`; um `request`, a requisição de
entrega. As leituras de caso aceitam `render_template` e devolvem
`rendered`.

```python
client.upsert_render_template(
    'mailing.v1',
    'view',
    {'nome': {'$from': 'case.source_record.cliente.nome'}},
    source_schema='registro.v1',
)
client.get_render_template('mailing.v1')   # definition, inputs, used_by
client.list_render_templates(source_schema='registro.v1', kind='view')
client.preview_render_template('mailing.v1', source_record={'cliente': {'nome': 'Ana'}})
client.preview_render_template_draft('view', {'n': {'$from': 'case.case_id'}})
client.get_case('prod', 'minha-automacao', 'c-1', render_template='mailing.v1')
client.list_cases(environment='prod', render_template='mailing.v1')
client.delete_render_template('mailing.v1')  # {'ok': True}
```

O nome do template vai escapado como segmento de caminho. Remover um
template que alguma assinatura usa sobe como `APIHTTPError` com
`status_code` 409. Ver [Templates de montagem](../api/templates.md).

### Anexos de caso

Desde o SDK 0.8.1, com a API 0.8.0 ou superior. O caso precisa existir.

```python
from pathlib import Path

resposta = client.upsert_attachment(
    environment='prod',
    automation='minha-automacao',
    case_id='a1b2c3',
    name='comprovante.pdf',
    content=Path('comprovante.pdf').read_bytes(),
    content_type='application/pdf',   # o padrão
)
# resposta['created']: o caso não tinha anexo com esse nome
# resposta['changed']: False quando o conteúdo é igual ao já gravado

client.list_attachments('prod', 'minha-automacao', 'a1b2c3')
# {'items': [{'name': ..., 'content_type': ..., 'size_bytes': ...,
#             'sha256': ..., 'created_at': ..., 'updated_at': ...}]}

pdf = client.download_attachment(
    'prod', 'minha-automacao', 'a1b2c3', 'comprovante.pdf'
)

client.delete_attachment('prod', 'minha-automacao', 'a1b2c3', 'comprovante.pdf')
```

Mesmo nome substitui o anexo. Reenviar o mesmo conteúdo responde
`changed: False` sem gravar nada, então a retentativa é segura — e é
por isso que o retry em 401 também vale aqui.

O SDK confere a integridade nas duas pontas, sem nada a fazer do lado
de quem chama:

- **No envio**, calcula o sha256 do conteúdo e o manda em
  `X-Content-SHA256`. Um corpo que chegue diferente à API é recusado
  (`400 checksum_mismatch`) em vez de gravado.
- **No download**, confere os bytes contra o sha256 que a API anuncia no
  `ETag`. Se um proxy no caminho remover ou trocar o `ETag`, o hash vem
  da listagem do caso, com uma chamada a mais. Bytes que não conferem
  levantam `AttachmentChecksumError`, e o conteúdo **não** é devolvido.

!!! warning "Os limites são da API, e chegam como `APIHTTPError`"
    Tipo fora da lista (`415`), anexo grande demais (`413`), anexos
    demais no caso ou cota da automação esgotada (`507`), caso ou anexo
    inexistente (`404`) e storage fora do ar (`503`, com `Retry-After`).
    O SDK não replica esses limites: eles são configuráveis no serviço.
    Ver [Endpoints](../api/endpoints.md#anexos-de-caso).

!!! note "O conteúdo fica na memória"
    `content` é `bytes`, e o download devolve `bytes`. Com o limite
    padrão de 25 MB por anexo isso é o caminho simples; o SDK não tem
    envio nem download em streaming.

## Tratamento de erro

O SDK normaliza as falhas em sete exceções:

```python
from casehub.exceptions import (
    APIConnectionError,
    APIHTTPError,
    APITimeoutError,
    APIUnexpectedError,
    AttachmentChecksumError,
    OidcTokenError,
    TruncatedResultError,
)

try:
    client.upsert_case(...)
except APIHTTPError as e:
    # A API respondeu com status de erro — e.status_code, e.message
    ...
except (APIConnectionError, APITimeoutError):
    # Rede: vale retentar
    ...
except OidcTokenError:
    # Credencial errada, ou o endpoint de token fora do ar
    ...
```

| Exceção | Quando |
|---|---|
| `APIHTTPError` | Status de erro. Expõe `status_code` e `message` como atributos. |
| `APIConnectionError` | Não alcançou a API. |
| `APITimeoutError` | Sem resposta no tempo. |
| `OidcTokenError` | Falha ao obter o token. |
| `AttachmentChecksumError` | O anexo baixado não confere com o sha256 da API. Expõe `expected` (`None` se a API não anunciou nenhum) e `received`. Não é erro HTTP: a resposta foi 200. |
| `TruncatedResultError` | A API cortou a resposta no teto, e o método precisava dela inteira. Desde o SDK 0.13.0, e hoje só `list_custom_statuses` a levanta. Não é erro HTTP: a resposta foi 200. |
| `APIUnexpectedError` | Qualquer outra. |

## Renovação de token e o retry em 401

O token OIDC é mantido em cache e renovado ao expirar. Além disso,
**uma** resposta 401 dispara uma nova obtenção de token e uma única
repetição da chamada — cobre o caso do token ter sido revogado ou
rotacionado no Keycloak antes do vencimento.

!!! warning "O lote sem `case_id` desliga o retry, de propósito"
    Um 401 espúrio durante um `upsert_cases_batch` cujo lote tenha itens
    **sem** `case_id` republicaria esses itens — e sem chave natural eles
    virariam linhas novas. Por isso, nesse caso específico, o reenvio
    automático não acontece: o 401 sobe como `APIHTTPError` e quem chamou
    decide.

    Reautenticar e reenviar é seguro só para quem sabe o que tem no lote.
    Mandando `case_id` sempre, o reenvio é idempotente e a questão não
    aparece.

O retry acontece uma vez só: um `401` que persiste chega ao chamador.
