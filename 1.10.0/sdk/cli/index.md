# CLI

O pacote instala o executável `casehub`, para inspeção e operação
ad-hoc no terminal — não para automação em produção (isso é o
[SDK](cliente.md)).

## Configurando a conexão

A conexão é resolvida por **precedência**, e a primeira que existir
vence:

1. Flag da linha de comando (`--base-url`, `--client-id`, ...)
2. `~/.casehub.toml`, gravado pelo `casehub configure`
3. Variáveis de ambiente

| Variável | Para quê |
|---|---|
| `CASEHUB_BASE_URL` | Endereço da API, **sem** `/v1`. |
| `CASEHUB_CLIENT_ID` | Client OIDC — o nome da automação. |
| `CASEHUB_CLIENT_SECRET` | Segredo do client. |
| `CASEHUB_TOKEN_URL` | `<base_url>/v1/auth/token`. |

<div class="pm-terminal" data-pm-terminal data-pm-command="casehub configure">
<div class="termynal" data-termynal data-ty-startDelay="500" data-ty-typeDelay="45" data-ty-lineDelay="800">
<span data-ty="input">casehub configure</span>
<span data-ty="input" data-ty-prompt="Base URL:">https://casehub.interno</span>
<span data-ty>✔ Configuração salva em ~/.casehub.toml</span>
</div>
</div>

!!! warning "Segredo não vai por flag"
    `--client-secret` na linha de comando fica no histórico do shell e
    aparece em `ps` / Gerenciador de Tarefas para qualquer processo da
    máquina. Prefira a variável de ambiente, ou o prompt do
    `casehub configure`, que não ecoa o que você digita.

!!! info "`configure` é o **único** comando que persiste credencial"
    Os demais gravam apenas `base_url`, `client_id` e `token_url` na
    primeira execução, e avisam que o segredo não foi salvo. Persistir
    credencial passou a ser uma escolha, e não algo que acontece por
    acidente no primeiro `casehub health`.

    O arquivo é criado **já** com permissão `600` — restrito antes de
    qualquer byte ser escrito, e não ajustado depois. No Windows o modo é
    ignorado e o arquivo herda a ACL do perfil do usuário, que já não é
    legível por outras contas.

!!! warning "Aviso de tráfego em claro"
    O cliente emite um `UserWarning` quando `base_url` ou `token_url`
    usam `http://` para um host que não é local: nesse caso as
    credenciais e o Bearer token trafegam em texto puro pela rede.

## Comandos

| Comando | O que faz |
|---|---|
| `configure` | Grava base URL e credenciais em `~/.casehub.toml`. |
| `health` | Consulta `/health`. |
| `readiness` | Consulta `/ready`. |
| `list-cases` | Lista casos, com filtros. |
| `get-case` | Consulta um caso pela chave. |
| `upsert-case` | Cria/atualiza um caso. |
| `patch-case-status` | Troca só o estado de um caso: o status, o status customizado (API 0.15.0+) ou os dois. |
| `upsert-cases-batch` | Publica um lote a partir de JSON. |
| `upsert-attachment` | Grava ou substitui um anexo do caso a partir de um arquivo. |
| `list-attachments` | Lista os anexos do caso, sem o conteúdo. |
| `download-attachment` | Baixa um anexo, conferido contra o sha256 da API. |
| `delete-attachment` | Remove um anexo do caso. |
| `count-cases` | Conta casos por ambiente, status e `source_schema`, sem buscar página (API 0.9.0+). |
| `upsert-source-schema` | Cadastra ou substitui um schema, de arquivo ou JSON inline (API 0.9.0+). |
| `get-source-schema` | Mostra os campos de um schema (`--json` imprime o schema). |
| `list-source-schemas` | Lista os schemas da automação. |
| `delete-source-schema` | Remove um schema; nenhum caso muda. |
| `infer-source-schema` | Deduz o schema dos casos gravados (`--output` grava em arquivo). |
| `validate-source-record` | Confere um registro contra o schema, sem gravar. |
| `upsert-render-template` | Cadastra ou substitui um template de montagem, de arquivo ou JSON inline (API 0.10.0+). |
| `get-render-template` | Mostra os campos que um template lê e as assinaturas que o usam (`--json` imprime a definição). |
| `list-render-templates` | Lista os templates, com `--source-schema` e `--kind`. |
| `delete-render-template` | Remove um template; recusado se alguma assinatura o usa. |
| `preview-render-template` | Mostra o que um template monta, contra um caso ou um registro de exemplo. |
| `preview-render-template-draft` | Valida e monta um rascunho, sem gravar. |

Todos aceitam sobrescrever a conexão por flag (`--base-url`,
`--client-id`, `--token-url`, ...) sem depender do arquivo.

!!! tip "Em script, passe `--base-url`"
    Sem a flag, todo comando pergunta a URL, mesmo com `CASEHUB_BASE_URL`
    definida: mostra o valor entre colchetes, e Enter aceita. Sem
    terminal — um script, um job de CI — não há quem responda: o comando
    para em `Aborted.` sem chamar a API.

!!! note "A CLI não cobre webhooks nem o cursor incremental"
    `/v1/webhooks*`, `created_since`/`updated_since`, os operadores de
    conteúdo — `exists`, `not_exists`, `ne` e, desde a API 0.7.0,
    `present`, `blank`, `matches`, `not_matches`, `in` e `not_in` —, o
    `conditions` e o `render_with` não têm comando nem flag. São chamadas
    HTTP diretas — ver [Webhooks](../api/webhooks.md) e
    [Endpoints](../api/endpoints.md#get-listar-e-contar).

## Exemplos

### Verificando se o serviço responde

<div class="pm-terminal" data-pm-terminal data-pm-command="casehub readiness">
<div class="termynal" data-termynal data-ty-startDelay="500" data-ty-typeDelay="45" data-ty-lineDelay="800">
<span data-ty="input">casehub readiness</span>
<span data-ty>{'status': 'ok'}</span>
</div>
</div>

`readiness` toca o banco; `health` não. Para saber se o serviço está
realmente utilizável, use `readiness`.

### Listando casos

<div class="pm-terminal" data-pm-terminal data-pm-command="casehub list-cases --environment prod --status aberto">
<div class="termynal" data-termynal data-ty-startDelay="500" data-ty-typeDelay="45" data-ty-lineDelay="800">
<span data-ty="input">casehub list-cases --environment prod --status aberto</span>
<span data-ty>total: 42  page: 1/1</span>
</div>
</div>

`--filter chave=valor` filtra por conteúdo do `source_record`, e é
repetível: `--filter uf=SP --filter origem.id=42`.

### Trocando só o estado

```bash
casehub patch-case-status --environment prod --automation minha-automacao \
  --case-id a1b2c3 --status cancelado --expected-status aberto
```

`patch-case-status` troca **só** o estado — `--status`,
`--custom-status` (API 0.15.0+) ou os dois — e, ao contrário de
`upsert-case`, **não cria** o caso: um `case_id` inexistente responde
404. Com `--expected-status` ou `--expected-custom-status`, a troca só
acontece se o estado atual bater; senão responde 409 e nada é escrito.

### Status customizado

Desde o SDK 0.13.0, com a API 0.15.0 ou superior. O
[status customizado](../api/endpoints.md#status-customizado) é o estado
de controle próprio de quem publica, independente do status:

```bash
casehub upsert-case --environment prod --automation minha-automacao \
  --case-id a1b2c3 --status em_andamento \
  --started-at 2026-12-01T09:00:00-03:00 --custom-status aguardando_retorno
casehub patch-case-status --environment prod --automation minha-automacao \
  --case-id a1b2c3 --custom-status aprovado --expected-custom-status aguardando_retorno
casehub patch-case-status --environment prod --automation minha-automacao \
  --case-id a1b2c3 --clear-custom-status
casehub list-cases --environment prod --custom-status aguardando_retorno --custom-status aprovado
casehub count-cases --environment prod --group-by custom_status
```

| Opção | Comando | O que faz |
|---|---|---|
| `--custom-status` | `upsert-case` | Grava o status customizado. Omitida, o gravado não muda. |
| `--custom-status` | `patch-case-status` | O novo status customizado. Com ela, ou com `--clear-custom-status`, `--status` é opcional. |
| `--clear-custom-status` | `patch-case-status` | Limpa o status customizado (manda `null`). |
| `--expected-custom-status` | `patch-case-status` | Só troca se o status customizado atual for este; senão 409, e nada é escrito. |
| `--expect-no-custom-status` | `patch-case-status` | Só troca se o caso ainda não tiver status customizado. |
| `--custom-status` | `list-cases`, `count-cases` | Filtra por igualdade exata. Repetível: casa qualquer um dos valores. |

`--clear-custom-status` exclui `--custom-status`, e
`--expect-no-custom-status` exclui `--expected-custom-status`: as duas
juntas são erro de uso, e a CLI para sem chamar a API. No
`upsert-cases-batch`, o campo vai no próprio JSON dos itens.

A tabela de `list-cases` tem a coluna **Custom Status**, com um traço
quando o caso não tem — ou quando a API, anterior à 0.15.0, não traz a
chave. `count-cases --group-by custom_status` mostra os valores em uso,
com a contagem de cada um.

### Publicando um lote de um arquivo

<div class="pm-terminal" data-pm-terminal data-pm-command="casehub upsert-cases-batch --cases-file casos.json --environment prod --automation minha-automacao">
<div class="termynal" data-termynal data-ty-startDelay="500" data-ty-typeDelay="45" data-ty-lineDelay="800">
<span data-ty="input">casehub upsert-cases-batch --cases-file casos.json \</span>
<span data-ty="input">  --environment prod --automation minha-automacao \</span>
<span data-ty="input">  --on-conflict skip</span>
<span data-ty>{'upserted': 0, 'created': [], 'skipped': 2, 'errors': []}</span>
</div>
</div>

O arquivo é uma lista JSON de itens, no mesmo formato do campo `cases`
do [endpoint de lote](../api/endpoints.md#post-upsert-em-lote).
`--cases-json` aceita o mesmo conteúdo inline.

`--on-conflict skip` não escreve nada no caso que já existe — é o que
permite republicar a mesma fonte sem sobrescrever o que já foi tratado.
Omitido, nada é enviado e o servidor decide o default (`update`).

!!! warning "A CLI não valida o conteúdo do arquivo"
    Ela envia o JSON como está. Um item malformado só é recusado pela
    API, e aparece em `errors[]` — não como erro da CLI.

### Anexando e baixando um documento

```bash
casehub upsert-attachment --environment prod --automation minha-automacao   --case-id a1b2c3 --file comprovante.pdf

casehub download-attachment --environment prod --automation minha-automacao   --case-id a1b2c3 --name comprovante.pdf --output ./copia.pdf
```

Os comandos de anexo existem desde o SDK 0.8.1, e exigem a API 0.8.0.

`upsert-attachment` usa o nome do arquivo como nome do anexo e deduz o
tipo pela extensão; `--name` e `--content-type` trocam os dois. A API só
aceita nomes em `[A-Za-z0-9][A-Za-z0-9._-]*`: um arquivo com espaço ou
acento no nome é recusado **antes** do envio, com o pedido de um
`--name`.

`download-attachment` grava em `--output` (padrão: o nome do anexo, no
diretório atual) e não sobrescreve um arquivo que já existe sem
`--force`. Se o conteúdo não conferir com o sha256 da API, nada é
gravado.

### Fundindo em vez de substituir

```bash
casehub upsert-case --environment prod --automation minha-automacao \
  --case-id a1b2c3 --status em_andamento \
  --started-at 2026-08-20T09:00:00-03:00 \
  --source-record '{"enriquecimento": {"etapa_b": {"ok": true}}}' \
  --on-conflict merge
```

Com `--on-conflict merge` (API 0.9.0+), o `source_record` enviado é
fundido no gravado, sem apagar chave nenhuma. Sem a flag, nada vai no
corpo e o registro é substituído, como sempre. No lote,
`upsert-cases-batch --on-conflict merge` faz o mesmo para todos os itens.

### Contando casos

<div class="pm-terminal" data-pm-terminal data-pm-command="casehub count-cases --environment prod --group-by status">
<div class="termynal" data-termynal data-ty-startDelay="500" data-ty-typeDelay="45" data-ty-lineDelay="800">
<span data-ty="input">casehub count-cases --environment prod --group-by status</span>
<span data-ty>Total: 42</span>
<span data-ty>aberto 30 · concluido 12</span>
</div>
</div>

`--group-by` aceita `environment`, `status`, `source_schema`, com a
API 0.11.0 ou superior, `batch_ref` e, com a API 0.15.0 ou superior,
`custom_status`, e é repetível; `--filter` funciona como na listagem. Sem `--group-by`, sai só o total. Para o total de cada
lote, use `--group-by batch_ref` sozinho.

Com a API 0.12.0 ou superior, `--search` procura um termo em qualquer
valor do registro, no `case_id`, no `batch_ref` e, com a API 0.15.0 ou
superior, no `custom_status`, em `list-cases` e em `count-cases`:

```bash
casehub list-cases --environment prod --search maria --started-from 2026-11-01T00:00:00-03:00
casehub count-cases --environment prod --search maria --group-by status
```

### Cadastrando um schema a partir dos casos

```bash
casehub infer-source-schema --name registro.v1 --output registro.json
# ajuste registro.json: títulos, tipos mais estritos, required
casehub upsert-source-schema --name registro.v1 --schema-file registro.json
casehub get-source-schema --name registro.v1
casehub validate-source-record --name registro.v1 --record-json '{"referencia": 7}'
```

`infer-source-schema` deduz o schema dos casos já gravados, e o arquivo
que ele grava é aceito por `upsert-source-schema` como está. Regravar um
schema com mudança incompatível é aceito, e a CLI lista as mudanças.

### Lendo casos pela visão de um template

```bash
casehub upsert-render-template --name mailing.v1 --kind view \
  --definition-file mailing.json --source-schema registro.v1
casehub preview-render-template --name mailing.v1 \
  --record-json '{"cliente": {"nome": "Ana"}}'
casehub get-case --environment prod --automation minha-auto --case-id 123 \
  --render-template mailing.v1
casehub list-cases --environment prod --render-template mailing.v1
```

`preview-render-template-draft` faz o mesmo com uma definição que ainda
não foi gravada, e mostra os campos que ela lê. Com `--render-template`,
`get-case` e `list-cases` imprimem também o que o template monta para cada
caso. Exigem a API 0.10.0 ou superior.
