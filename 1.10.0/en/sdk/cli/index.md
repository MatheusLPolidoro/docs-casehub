# CLI

The package installs the `casehub` executable, for ad-hoc inspection and
operation in the terminal — not for production automation (that is the
[SDK](cliente.md)).

## Configuring the connection

The connection is resolved by **precedence**, and the first one that
exists wins:

1. Command-line flag (`--base-url`, `--client-id`, ...)
2. `~/.casehub.toml`, written by `casehub configure`
3. Environment variables

| Variable | What for |
|---|---|
| `CASEHUB_BASE_URL` | API address, **without** `/v1`. |
| `CASEHUB_CLIENT_ID` | OIDC client — the automation's name. |
| `CASEHUB_CLIENT_SECRET` | The client secret. |
| `CASEHUB_TOKEN_URL` | `<base_url>/v1/auth/token`. |

<div class="pm-terminal" data-pm-terminal data-pm-command="casehub configure">
<div class="termynal" data-termynal data-ty-startDelay="500" data-ty-typeDelay="45" data-ty-lineDelay="800">
<span data-ty="input">casehub configure</span>
<span data-ty="input" data-ty-prompt="Base URL:">https://casehub.internal</span>
<span data-ty>✔ Configuration saved to ~/.casehub.toml</span>
</div>
</div>

!!! warning "Secrets do not go in a flag"
    `--client-secret` on the command line stays in the shell history and
    shows up in `ps` / Task Manager for any process on the machine.
    Prefer the environment variable, or the `casehub configure` prompt,
    which does not echo what you type.

!!! info "`configure` is the **only** command that persists a credential"
    The others store only `base_url`, `client_id` and `token_url` on the
    first run, and warn that the secret was not saved. Persisting a
    credential became a choice, rather than something that happens by
    accident on the first `casehub health`.

    The file is created **already** with permission `600` — restricted
    before a single byte is written, not adjusted afterwards. On Windows
    the mode is ignored and the file inherits the user profile's ACL,
    which is already not readable by other accounts.

!!! warning "Clear-text traffic warning"
    The client raises a `UserWarning` when `base_url` or `token_url` use
    `http://` for a host that is not local: in that case the credentials
    and the Bearer token travel in plain text over the network.

## Commands

| Command | What it does |
|---|---|
| `configure` | Writes base URL and credentials to `~/.casehub.toml`. |
| `health` | Calls `/health`. |
| `readiness` | Calls `/ready`. |
| `list-cases` | Lists cases, with filters. |
| `get-case` | Fetches one case by its key. |
| `upsert-case` | Creates/updates a case. |
| `patch-case-status` | Changes only a case's state: the status, the custom status (API 0.15.0+) or both. |
| `upsert-cases-batch` | Publishes a batch from JSON. |
| `upsert-attachment` | Stores or replaces a case attachment from a file. |
| `list-attachments` | Lists the case's attachments, without the content. |
| `download-attachment` | Downloads an attachment, checked against the API's sha256. |
| `delete-attachment` | Removes a case attachment. |
| `count-cases` | Counts cases by environment, status and `source_schema`, without fetching a page (API 0.9.0+). |
| `upsert-source-schema` | Registers or replaces a schema, from a file or inline JSON (API 0.9.0+). |
| `get-source-schema` | Shows a schema's fields (`--json` prints the schema). |
| `list-source-schemas` | Lists the automation's schemas. |
| `delete-source-schema` | Removes a schema; no case changes. |
| `infer-source-schema` | Infers the schema from the stored cases (`--output` writes it to a file). |
| `validate-source-record` | Checks a record against the schema, without storing anything. |
| `upsert-render-template` | Registers or replaces a render template, from a file or inline JSON (API 0.10.0+). |
| `get-render-template` | Shows the fields a template reads and the subscriptions that use it (`--json` prints the definition). |
| `list-render-templates` | Lists the templates, with `--source-schema` and `--kind`. |
| `delete-render-template` | Removes a template; refused while a subscription uses it. |
| `preview-render-template` | Shows what a template builds, against a case or a sample record. |
| `preview-render-template-draft` | Validates and renders a draft, storing nothing. |

All of them accept overriding the connection by flag (`--base-url`,
`--client-id`, `--token-url`, ...) without relying on the file.

!!! tip "In a script, pass `--base-url`"
    Without the flag, every command asks for the URL, even with
    `CASEHUB_BASE_URL` set: it shows the value in brackets, and Enter
    accepts it. Without a terminal — a script, a CI job — nobody answers:
    the command stops at `Aborted.` without calling the API.

!!! note "The CLI covers neither webhooks nor the incremental cursor"
    `/v1/webhooks*`, `created_since`/`updated_since`, the content
    operators — `exists`, `not_exists`, `ne` and, since API 0.7.0,
    `present`, `blank`, `matches`, `not_matches`, `in` and `not_in` —,
    the JSON `conditions` and `render_with` have no command and no
    flag.
    They are direct HTTP calls — see [Webhooks](../api/webhooks.md) and
    [Endpoints](../api/endpoints.md#get-list-and-count).

## Examples

### Checking that the service answers

<div class="pm-terminal" data-pm-terminal data-pm-command="casehub readiness">
<div class="termynal" data-termynal data-ty-startDelay="500" data-ty-typeDelay="45" data-ty-lineDelay="800">
<span data-ty="input">casehub readiness</span>
<span data-ty>{'status': 'ok'}</span>
</div>
</div>

`readiness` touches the database; `health` does not. To know whether the
service is actually usable, use `readiness`.

### Listing cases

<div class="pm-terminal" data-pm-terminal data-pm-command="casehub list-cases --environment prod --status aberto">
<div class="termynal" data-termynal data-ty-startDelay="500" data-ty-typeDelay="45" data-ty-lineDelay="800">
<span data-ty="input">casehub list-cases --environment prod --status aberto</span>
<span data-ty>total: 42  page: 1/1</span>
</div>
</div>

`--filter key=value` filters by `source_record` content, and is
repeatable: `--filter uf=SP --filter origem.id=42`.

### Changing only the state

```bash
casehub patch-case-status --environment prod --automation minha-automacao \
  --case-id a1b2c3 --status cancelado --expected-status aberto
```

`patch-case-status` changes **only** the state — `--status`,
`--custom-status` (API 0.15.0+) or both — and, unlike `upsert-case`,
does **not** create the case: a `case_id` that does not exist answers
404. With `--expected-status` or `--expected-custom-status`, the change
only happens if the current state matches; otherwise it answers 409 and
nothing is written.

### Custom status

Since SDK 0.13.0, with API 0.15.0 or later. The
[custom status](../api/endpoints.md#custom-status) is the publisher's own
control state, independent of the status:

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

| Option | Command | What it does |
|---|---|---|
| `--custom-status` | `upsert-case` | Stores the custom status. Omitted, the stored one does not change. |
| `--custom-status` | `patch-case-status` | The new custom status. With it, or with `--clear-custom-status`, `--status` is optional. |
| `--clear-custom-status` | `patch-case-status` | Clears the custom status (sends `null`). |
| `--expected-custom-status` | `patch-case-status` | Only changes if the current custom status is this one; otherwise 409, and nothing is written. |
| `--expect-no-custom-status` | `patch-case-status` | Only changes if the case has no custom status yet. |
| `--custom-status` | `list-cases`, `count-cases` | Filters by exact equality. Repeatable: matches any of the values. |

`--clear-custom-status` excludes `--custom-status`, and
`--expect-no-custom-status` excludes `--expected-custom-status`: both
together are a usage error, and the CLI stops without calling the API. In
`upsert-cases-batch`, the field goes in the items' own JSON.

The `list-cases` table has a **Custom Status** column, with a dash when
the case has none — or when the API, older than 0.15.0, does not send the
key. `count-cases --group-by custom_status` shows the values in use, with
each one's count.

### Publishing a batch from a file

<div class="pm-terminal" data-pm-terminal data-pm-command="casehub upsert-cases-batch --cases-file casos.json --environment prod --automation minha-automacao">
<div class="termynal" data-termynal data-ty-startDelay="500" data-ty-typeDelay="45" data-ty-lineDelay="800">
<span data-ty="input">casehub upsert-cases-batch --cases-file casos.json \</span>
<span data-ty="input">  --environment prod --automation minha-automacao \</span>
<span data-ty="input">  --on-conflict skip</span>
<span data-ty>{'upserted': 0, 'created': [], 'skipped': 2, 'errors': []}</span>
</div>
</div>

The file is a JSON list of items, in the same format as the `cases` field
of the [batch endpoint](../api/endpoints.md#post-batch-upsert).
`--cases-json` takes the same content inline.

`--on-conflict skip` writes nothing to a case that already exists — it is
what lets you republish the same source without overwriting what has
already been handled. Omitted, nothing is sent and the server decides the
default (`update`).

!!! warning "The CLI does not validate the file's content"
    It sends the JSON as it is. A malformed item is rejected only by the
    API, and shows up in `errors[]` — not as a CLI error.

### Attaching and downloading a document

```bash
casehub upsert-attachment --environment prod --automation my-automation \
  --case-id a1b2c3 --file receipt.pdf

casehub download-attachment --environment prod --automation my-automation \
  --case-id a1b2c3 --name receipt.pdf --output ./copy.pdf
```

The attachment commands exist since SDK 0.8.1, and require API 0.8.0.

`upsert-attachment` uses the file name as the attachment name and
guesses the type from the extension; `--name` and `--content-type`
change both. The API only accepts names in `[A-Za-z0-9][A-Za-z0-9._-]*`:
a file with a space or an accent in its name is refused **before**
sending, with a request for `--name`.

`download-attachment` writes to `--output` (default: the attachment's
name, in the current directory) and does not overwrite an existing file
without `--force`. If the content does not match the API's sha256,
nothing is written.

### Merging instead of replacing

```bash
casehub upsert-case --environment prod --automation my-automation \
  --case-id a1b2c3 --status em_andamento \
  --started-at 2026-08-20T09:00:00-03:00 \
  --source-record '{"enrichment": {"step_b": {"ok": true}}}' \
  --on-conflict merge
```

With `--on-conflict merge` (API 0.9.0+), the `source_record` you send is
merged into the stored one, without deleting any key. Without the flag,
nothing goes in the body and the record is replaced, as always. In a
batch, `upsert-cases-batch --on-conflict merge` does the same for every
item.

### Counting cases

<div class="pm-terminal" data-pm-terminal data-pm-command="casehub count-cases --environment prod --group-by status">
<div class="termynal" data-termynal data-ty-startDelay="500" data-ty-typeDelay="45" data-ty-lineDelay="800">
<span data-ty="input">casehub count-cases --environment prod --group-by status</span>
<span data-ty>Total: 42</span>
<span data-ty>aberto 30 · concluido 12</span>
</div>
</div>

`--group-by` accepts `environment`, `status`, `source_schema`, with API
0.11.0 or later, `batch_ref` and, with API 0.15.0 or later,
`custom_status`, and can be repeated; `--filter` works as in the
listing. Without `--group-by`, only the total comes out. For each
batch's total, use `--group-by batch_ref` alone.

With API 0.12.0 or later, `--search` looks for a term in any value of
the record, in `case_id`, in `batch_ref` and, with API 0.15.0 or later,
in `custom_status`, in `list-cases` and in `count-cases`:

```bash
casehub list-cases --environment prod --search maria --started-from 2026-11-01T00:00:00-03:00
casehub count-cases --environment prod --search maria --group-by status
```

### Registering a schema from the cases

```bash
casehub infer-source-schema --name record.v1 --output record.json
# adjust record.json: titles, stricter types, required
casehub upsert-source-schema --name record.v1 --schema-file record.json
casehub get-source-schema --name record.v1
casehub validate-source-record --name record.v1 --record-json '{"reference": 7}'
```

`infer-source-schema` infers the schema from the cases already stored, and
the file it writes is accepted by `upsert-source-schema` as it is.
Re-registering a schema with an incompatible change is accepted, and the
CLI lists the changes.

### Reading cases through a template's view

```bash
casehub upsert-render-template --name mailing.v1 --kind view \
  --definition-file mailing.json --source-schema registro.v1
casehub preview-render-template --name mailing.v1 \
  --record-json '{"cliente": {"nome": "Ana"}}'
casehub get-case --environment prod --automation minha-auto --case-id 123 \
  --render-template mailing.v1
casehub list-cases --environment prod --render-template mailing.v1
```

`preview-render-template-draft` does the same with a definition not yet
stored, and shows the fields it reads. With `--render-template`,
`get-case` and `list-cases` also print what the template builds for each
case. They require API 0.10.0 or later.
