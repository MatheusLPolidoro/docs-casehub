# What changed

A record of the behaviour changes that affect whoever integrates. It does
not replace each repository's `CHANGELOG.md` — only the ones that change
the **contract** or require action from a consumer live here.

Current versions: **API 0.15.0** and **SDK 0.13.1**.

---

## Published on PyPI — SDK 0.13.1

**What changed.** The SDK is now published on
[PyPI](https://pypi.org/project/casehub/), under the MIT license, and
`pip install casehub` works with no index configuration. The code is
0.13.0's: no method, parameter or behaviour changed.

**What to do.** Nothing, for whoever already runs 0.13.0. Versions
before 0.13.1 remain only on the internal registry, so whoever pins one
of them keeps the index configuration they already have.

---

## Custom status — API 0.15.0 and SDK 0.13.0

=== "Custom status"

    **What changed.** Cases gain the `custom_status` field: the
    publisher's own control state, independent of the lifecycle
    `status`. It is free text of 1 to 100 characters, with no control or
    invisible character and no surrounding space, stored as it came. On
    the `PUT` and on batch items, omitted keeps the stored value and
    `null` clears it. The case `PATCH` now changes `status`,
    `custom_status` or both, with `expected_custom_status` for the
    conditional change (`null` requires the case to have none yet). The
    listing and the totals gain the repeatable `custom_status` filter,
    and the totals, `group_by=custom_status` — which is also how you find
    out which values exist, with no dedicated route. `search` now also
    looks in the field, and webhook subscriptions gain the
    `custom_status` rule. See
    [Endpoints](api/endpoints.md#custom-status).

    **What to do.** Nothing, if you do not use it: the previous `PUT`,
    batch and `PATCH` bodies are still accepted, with the same effect,
    and do not erase a value another process stored. But every case the
    API returns — and the webhook's `case` object — now carries the
    `custom_status` key, with `null` when there is none: whoever
    validates the payload with a strict schema must accept the new key.
    The value shows up in logs and traces, like `batch_ref`'s, so do not
    store personal data in it. On an API older than 0.15.0, the filter is
    ignored without error, and the query comes back whole.

=== "Search ceiling"

    **What changed.** The text search (`search`) is now cut after 120 s,
    no longer after 15 s: a search without a period on a large
    automation, which used to come back `400 invalid_request`, has time
    to finish. Past the ceiling, the response is still
    `400 invalid_request`, with the same `WARNING` log. It holds in
    production since 2026-11-27, and goes into the 0.15.0 record. See
    [Endpoints](api/endpoints.md#get-list-and-count).

    **What to do.** Nothing in the contract. The SDK waits 30 s by
    default (`timeout`): a longer search comes back as `APITimeoutError`
    before the API's cut. Whoever searches without a period raises the
    client's `timeout`, or keeps sending the period (`started_from`),
    which is still the cheap path.

=== "SDK 0.13.0"

    **What changed.** `custom_status` on `upsert_case`, on
    `upsert_cases_batch` items, on `list_cases` and on `count_cases`, in
    both clients. `patch_case_status` gets an optional `status` and the
    keyword arguments `custom_status` and `expected_custom_status`. The
    `CLEAR` sentinel sends `null` (clear), and `None` still means "not
    given". `list_custom_statuses` returns the values in use from the
    totals, and raises `TruncatedResultError` if the response comes back
    cut. In the CLI, `--custom-status`, `--clear-custom-status`,
    `--expected-custom-status`, `--expect-no-custom-status` and the
    **Custom Status** column in `list-cases`. See
    [Synchronous client](sdk/cliente.md#custom-status) and
    [CLI](sdk/cli.md#custom-status).

    **What to do.** Nothing: the previous positional call of
    `patch_case_status` stays the same, and whoever does not pass the
    new fields sends the same body as before. The new features require
    API 0.15.0.

---

## Text search and redacted query — API 0.12.0 and SDK 0.12.0

=== "Text search"

    **What changed.** `GET /v1/cases` and `GET /v1/cases/totals` accept
    `search`: a case matches when the term appears as part of some value
    of `source_record` (at any level, including inside lists), of
    `case_id` or of `batch_ref`. Case is ignored but accents are not, and
    key names are not searched. It adds up with the other filters, and
    `total`, paging and the totals by status come out exact. Up to 200
    characters; a search that takes longer than 15 s (120 s since
    2026-11-27) answers `400 invalid_request`. See
    [Endpoints](api/endpoints.md#get-list-and-count).

    **What to do.** Nothing, if you do not use it: without `search`, the
    response is the same as before. If you do, always send the period
    (`started_from`), because the search reads the records left after
    the other filters. On an API older than 0.12.0 the parameter is
    ignored without error, and the listing comes back without the
    search. In the SDK, `search` in `list_cases` and `count_cases`, and
    `--search` in the CLI.

=== "Redacted query"

    **What changed.** The HTTP server's access line and the trace no
    longer record the query string values that come from
    `source_record`: the `search` term and the values of `filter`, `ne`,
    `matches`, `not_matches`, `in`, `not_in` and `conditions` show up as
    `REDACTED`, with the parameter name. See
    [Observability](operacao/observabilidade.md).

    **What to do.** Nothing in the contract. Whoever debugged by the
    query values in the trace now sees them redacted; the fixed
    parameters (`environment`, `status`, dates, paging) keep their
    value.

---

## Totals by batch, keys with a dot and internal destinations — API 0.11.0 and SDK 0.11.0

=== "Totals by batch"

    **What changed.** `GET /v1/cases/totals` accepts `group_by=batch_ref`,
    combinable with the other dimensions: `group_by=batch_ref` gives each
    batch's total in a single call, and
    `group_by=batch_ref&group_by=status`, the split by status of each
    batch. A case without a batch lands in the `"batch_ref": null` group,
    and the same order and the same ceiling of 1000 groups as the other
    dimensions apply. The count by batch, alone or with status, comes
    from a dedicated index, without reading the table. See
    [Endpoints](api/endpoints.md#get-totals).

    **What to do.** Nothing, if you do not use it: whoever does not ask for
    the batch gets the same response as before. On a dashboard by batch,
    take each batch's total from `group_by=batch_ref` alone, not from
    adding up the split by status: cut at the ceiling (`truncated: true`),
    it carries the last batch incomplete. The SDK already passes the
    dimension on; against an API older than 0.11.0, the server answers
    `400 invalid_request`.

=== "Keys with a dot"

    **What changed.** A path over `source_record` accepts `\.` for a dot
    that is part of the key's name: `filter=cod\.cliente=123` filters by
    the key `cod.cliente`, and `filter=origem.nota\.fiscal=7` by the key
    `nota.fiscal` inside `origem`. Until now, a key with a dot was always
    read as a nested path, and the response came back empty, with no
    error. The escape applies to every path: the listing's and the
    totals' filters and operators, `conditions`, the subscriptions'
    `source_conditions` and `fields`, the templates' `$from` and the
    connections' `token_path`, on both backends. `\\` is a literal
    backslash before a dot or at the end of the key. See
    [Endpoints](api/endpoints.md#get-list-and-count).

    **What to do.** Nothing: a path without `\` means exactly what it
    meant before, and whatever was already registered stays the same. In
    the URL, the backslash goes as `%5C`.

=== "Internal destinations"

    **What changed.** A delivery connection may point at the internal
    network when whoever operates the environment releases the
    destination in `CASEHUB_DELIVERY_INTERNAL_DESTINATIONS`, by address
    range and by automation, with optional ports, `http` without TLS
    (always by IP) and a CA of its own. The release matches on the address the host
    resolves to, and loopback, link-local, metadata, multicast and
    reserved ranges can never be released. The guard's refusals are now
    counted in `casehub.delivery.destination_refusals`. See
    [Delivering to other APIs](api/entregas.md#base_url-requires-tls-and-an-external-destination).

    **What to do.** Nothing, if you do not use it: with no entry covering
    the address, registration answers the same
    `400 invalid_connection_config` as before. A connection that only
    exists by exception (`http`, or an internal IP in the URL) is checked
    again before every login, delivery and test: if the entry leaves the
    environment, nothing else is sent to the destination, and the
    connection ends up disabled with the reason in `disabled_reason`.

=== "Only /v1 on prod"

    **What changed.** On the `prod` profile, the API now answers only on
    `/v1/`, `/health` and `/ready`, and the rest of the root belongs to the
    CaseHub dashboard. Until now, a path without the prefix, such as
    `/cases`, also reached the API. On `uat`, which has no dashboard, the
    root still goes to the API.

    **What to do.** Check that every call carries `/v1`. The SDK already
    builds its routes with it, but `CASEHUB_TOKEN_URL` is written by hand
    and must end in `/v1/auth/token`. A call without the prefix now gets
    the dashboard's HTML page instead of the API's response.

=== "SDK 0.11.0"

    **What changed.** Text only: the `count_cases` docstrings and the
    `count-cases` command's help now name `batch_ref` as a `group_by`
    dimension. No method changed behaviour.

    **What to do.** Nothing. SDK 0.10.0 already passes
    `group_by=batch_ref` on; what decides whether the dimension exists is
    the API, from 0.11.0 on.

---

## Render templates — API 0.10.0 and SDK 0.10.0

=== "Render templates"

    **What changed.** The engine that builds a delivery's request has its
    own registry, outside any subscription: `/v1/render-templates`, six
    new routes. A `request` template is the delivery request, in the
    `request_spec` grammar; a `view` is a view of the `source_record`,
    which reshapes the record on the way out without storing anything. The
    template declares the `source_schema` it reads, and the lookup returns
    the fields it uses (`inputs`), checked against the registered schema —
    a warning only, never a refusal. There is a preview of a stored
    template and of a draft, against a case or a sample record. See
    [Render templates](api/templates.md).

    **What to do.** Nothing, if you do not use it: no existing route
    changed its behaviour. This version's database revision only adds (an
    empty table and a nullable column), and the service applies it on its
    own at startup.

=== "Rendered reads"

    **What changed.** `GET /v1/cases` and the single-case lookup accept
    `render_template=<name>`, and return `rendered` with what the template
    builds for each case. It is how a frontend reads the same case in
    different views; a schema's views are discovered with
    `GET /v1/render-templates?source_schema=<name>&kind=view`. See
    [Endpoints](api/endpoints.md#get-list-and-count).

    **What to do.** Nothing: without the parameter, the response is the
    previous one, without the `rendered` key. A client that validates the
    single-case response with a strict model only sees the new key when it
    asks for it.

=== "Subscriptions with a template"

    **What changed.** A subscription can use `template` instead of
    `request_spec`: a `request` on a delivery to another API, or a `view`
    on the classic webhook, where the payload's `source_record` is built
    by the view. The reference is live — editing the template changes the
    next deliveries — and removing a template in use answers
    `409 render_template_in_use`. See [Webhooks](api/webhooks.md) and
    [Delivering to other APIs](api/entregas.md).

    **What to do.** Nothing: a subscription without `template` answers and
    delivers exactly as before, including no `template` key in the
    response. To switch an inline `request_spec` for a template, register
    the template, check it with the preview and send
    `{"template": "<name>", "request_spec": null}` in a `PATCH`. **The
    body's key order changes in that switch**: the template keeps the
    declared order, and the inline one did not — check with the
    destination whether it matters before switching.

=== "SDK 0.10.0"

    **What changed.** The six template methods in both clients
    (`upsert_render_template`, `get_render_template`,
    `list_render_templates`, `delete_render_template`,
    `preview_render_template` and `preview_render_template_draft`),
    `render_template` and `render_connection` on `get_case` and
    `list_cases`, and the matching CLI commands. No existing method
    changed its behaviour without the new parameters.

    **What to do.** To use the new features, `casehub>=0.10.0` and the API
    from 0.10.0 onwards. Against an older API, the new routes answer
    `404`. See [Synchronous client](sdk/cliente.md#render-templates).

---

## Merging, totals and record schemas — API 0.9.0 and SDK 0.9.0

=== "Merging `source_record`"

    **What changed.** The case `PUT` gained `on_conflict` (`update`, the
    default, or `merge`) and the batch now accepts `merge`. With `merge`,
    the `source_record` you send is **merged** into the stored one:
    objects merge at any depth, a list, text, number, boolean or `null`
    you send replaces the stored value, and no stored key is deleted. The
    merge is atomic and idempotent, and the merged record honours the
    same size limit (`413 source_record_too_large`, storing nothing). See
    [Endpoints](api/endpoints.md#merging-source_record).

    **What to do.** Nothing, if you do not use it: without `on_conflict`,
    the `PUT` and the batch replace the whole record, as always. A
    publisher that today reads the case, merges on the client side and
    writes it back can start sending only what is new, with `merge`.

=== "Case totals"

    **What changed.** A new route, `GET /v1/cases/totals`: how many cases
    match the filters, and how many in each group, without fetching a
    page or reading `source_record`. It accepts the listing's filters,
    and `group_by` by `environment`, `status` and `source_schema`. See
    [Endpoints](api/endpoints.md#get-totals).

    **What to do.** Nothing: the listing does not change. On the first
    start of 0.9.0, the service creates a new index on `case_import`
    before serving — 2.3 s measured with 1 million cases.

=== "Record schemas"

    **What changed.** Six routes under `/v1/source-schemas`: register,
    fetch (with the flat `fields` list), list, remove, infer from the
    stored cases and validate a record without storing it. With a schema
    registered for the `source_schema` you send, the `PUT` and the batch
    start carrying `schema_check` with the warnings — **nothing is
    rejected**. Three new error codes: `source_schema_not_found`,
    `invalid_source_schema` and `invalid_source_schema_name`. See
    [Record schemas](api/schemas.md).

    **What to do.** Nothing: with no schema registered, the write
    response is the one from before, byte for byte. A client that
    validates the response with a strict model needs to accept the
    optional `schema_check` key before registering its first schema.

=== "SDK 0.9.0"

    **What changed.** `on_conflict` on `upsert_case` (and `merge` on the
    batch), `count_cases` and the six schema methods, in both clients,
    with the matching CLI commands. No existing method changed its
    signature, and no new parameter has an SDK-side default.

    **What to do.** To use the new features, `casehub>=0.9.0` and the API
    from 0.9.0 onwards. Against an older API, the new calls answer `400`
    (the `on_conflict` in the strict body) or `404` (the new routes);
    everything else works as before. See
    [Synchronous client](sdk/cliente.md#merging-instead-of-replacing).

---

## Case attachments, a protected purge and observability — API 0.8.0 and SDK 0.8.1

=== "Case attachments"

    **What changed.** Four new routes under the case, to store (with
    replacement under the same name), list, download and remove binary
    documents, such as the PDF of a receipt. Raw content in the `PUT`
    body, streamed download with an `ETag` equal to the sha256. By
    default, only `application/pdf`, up to 25 MB, 50 per case. No
    published model changes. See [Endpoints](api/endpoints.md#case-attachments)
    and the new codes in [Errors](api/erros.md).

    An attachment has **a term of its own**, separate from the case's:
    `ATTACHMENT_RETENTION_DAYS_<AUTOMATION>[_<ENVIRONMENT>]`, 15-day
    default. It never outlives its case. See
    [Retention](api/retencao.md#case-attachments).

    **What to do.** Nothing, if you do not use attachments: the change is
    additive.

=== "SDK: attachments"

    **What changed.** `upsert_attachment`, `list_attachments`,
    `download_attachment` and `delete_attachment`, on both clients, and
    the matching CLI commands. The SDK sends the content's sha256 on
    upload and checks the download against the sha256 the API announces;
    a download that does not match raises `AttachmentChecksumError`, a
    new exception, and the content is not returned.

    **What to do.** Pin `casehub>=0.8.1` (not 0.8.0, see
    [SDK versions to avoid](#sdk-versions-to-avoid)) and the API from
    0.8.0 on: against an older API, the attachment calls answer 404. See
    [Synchronous client](sdk/cliente.md#case-attachments).

=== "New names for metrics and logs"

    **What changed.** HTTP metrics and attributes moved to the **stable**
    OpenTelemetry semantic convention.

    | Before | Now |
    |---|---|
    | `http_server_duration_milliseconds_*` | `http_server_request_duration_seconds_*` |
    | label `http_target` | `http_route`, without `/v1` (`/cases`) |
    | label `http_status_code` | `http_response_status_code` |
    | label `http_method` | `http_request_method` |
    | span `net.peer.ip` | `client.address` |

    In the logs, the fields `otelTraceID`, `otelSpanID`,
    `otelServiceName` and `otelTraceSampled` are gone: they were copies of
    `trace_id`, `span_id` and `service_name`, which still arrive.

    **What to do.** A dashboard, alert or saved query using the old names
    has to switch to the new ones. To go back to the old convention
    without changing versions, set `OTEL_SEMCONV_STABILITY_OPT_IN=`
    (empty) in the service's environment; with `http/dup`, it emits both.
    See [Observability](operacao/observabilidade.md).

=== "A trail for errors and refused credentials"

    **What changed.** Every error response (4xx and 5xx), on any route,
    produces a log with the error code, the route and, with a valid
    token, the automation; and counts in the new metric
    `casehub.api.errors`. Every refused credential (401, 403) is logged
    with the stage and the **reason** — expired token, invalid
    signature, wrong automation — and counts in `casehub.auth.failures`.

    **What to do.** Nothing: no response changes, and the reason does not
    go into the body. It is what answers "why does this new client get
    401?" without debugging blind. See
    [Observability](operacao/observabilidade.md#when-something-is-refused).

=== "`source_record` up to 10 MB"

    **What changed.** The ceiling per record went from 256 KB to **10 MB**
    (`CASEHUB_MAX_SOURCE_RECORD_BYTES`). A page that returns or renders
    the records (`include=source_record` or `render_with`) got a byte
    budget, `CASEHUB_MAX_LIST_SOURCE_BYTES`, 100 MB by default: past it,
    the response is `400 invalid_request`, and a smaller `page_size` is
    all it takes.

    **What to do.** An environment that pins
    `CASEHUB_MAX_SOURCE_RECORD_BYTES=262144` keeps the old limit: change
    it to `10485760` or remove the variable. Whoever pages with
    `include=source_record` and large records should be ready for the
    400 and shrink the page.

!!! danger "Mandatory action for operators: the purge sentinel"
    Purging by term, **case purging included**, now requires the
    `CASEHUB_RETENTION_CANARY` parameter in the service's ParamManager
    namespace. Without it, nothing is removed by term and
    `casehub.retention.skipped` goes up. Register it (value `ok`)
    **before** upgrading. See [Retention](api/retencao.md#without-the-sentinel-nothing-leaves-by-term).

---

## One assembly engine and unified conditions — API 0.7.0

Everything here is **additive**: a subscription, a query or a request
specification stored before means exactly the same, with no migration.
Two new rejections at registration deserve a check, and they are in the
warning at the end of this section.

- **Ten content operators, and groups.** `present`, `blank`,
  `matches`, `not_matches`, `in` and `not_in` join `eq`, `ne`,
  `exists` and `not_exists`, in `source_conditions`, in
  `success_rule.body` and in the listing. An item may be a group
  `{"any": [...]}` (OR) or `{"all": [...]}` (AND), nestable up to 3
  levels, and `GET /v1/cases` accepts the whole grammar in
  `conditions`. See [Endpoints](api/endpoints.md#get-list-and-count).
- **Portable regular expressions.** `matches`/`not_matches` only
  accept the subset that means the same thing in the service and in
  the database; anything else is rejected with `400`, including the
  forms that would cost exponential time. The list is on the same
  page.
- **Ordered choice in `request_spec`.** `$first` uses the first
  candidate that has a value, with an optional `$when`/`$then` guard;
  `$null_as_absent` treats a stored `null` as missing; `$alert`
  records the label of a field that came out empty, without dropping
  the delivery. See [Delivering to other APIs](api/entregas.md).
- **Empty-field warning.** What `$alert` marks shows up under
  `warnings` in `/preview` and in one service log per label, **only on
  the first attempt** of each delivery. The warning carries a label and
  a count, never the content of the case.
- **`GET /v1/cases?render_with=<subscription>`** adds a `rendered` to
  each item with what that subscription would send for the case, in
  the same shape as `/preview`. Nothing is sent.
- **`once_per_case`** on the subscription (default `false`): with
  `true`, the case is delivered at most once, however much it changes
  afterwards. That is what a destination which **starts a process** on
  every call needs. See [Webhooks](api/webhooks.md).

!!! warning "Two new rejections at registration, and how to check"
    Both apply to a specification that is **already stored**, and
    neither changes what is delivered — they reject at `POST`/`PATCH`
    what used to be accepted and only broke at assembly time.

    **A `regex_replace` replacement that does not match the pattern**
    (`\9` with no group 9, for instance) now answers `400`. It used to
    be accepted and brought the assembly down later.

    **`$secret` or `$const` with an extra key in the same object**, in
    a connection's login template, is now rejected. If you already have
    connections registered, `scripts/auditar_conexoes.py` lists the
    ones that would be rejected, printing no secret, before you update
    the service.

!!! note "For whoever installs the service: `pydantic>=2.12`"
    Below that version the `rendered` field showed up as `null` on
    every item of `GET /v1/cases`, even with no `render_with`.

## Delivering to third-party APIs — API 0.6.0

A subscription is no longer limited to delivering the CaseHub payload:
it can deliver **in the format of an API that already exists**, with the
verb, path, headers and body that API requires.

See [Delivering to other APIs](api/entregas.en.md) for the full design.
The essentials:

- **Delivery connection** (`/v1/delivery-connections`): where to deliver
  and how to authenticate, **shared** across subscriptions. Seven
  authentication modes, including logging in at the destination's own
  endpoint with the token read by a configurable path.
- **Request specification** on the subscription: a JSON template whose
  **shape is the shape of the destination** — that is what allows
  building a body as an array of label/value pairs out of a nested
  record. Fifteen value transforms (regular expression, dictionary,
  date, case, slicing, conversion).
- **Preview** (`POST /v1/webhooks/{id}/preview`): shows what would be
  sent, without sending anything.
- **Connection test**: authenticates for real against the destination,
  so a wrong credential shows up at registration instead of as a
  delivery failing in the middle of the night.

!!! danger "Behavior change: redirects are no longer followed"
    This applies **to the classic webhook too**, and it is the only
    thing here a consumer may notice.

    Previously, a delivery whose destination answered `301`/`302`/`303`
    was followed automatically — and on following, the service switched
    the verb to `GET` and **dropped the body**. The destination answered
    `200` to an empty read, and the case was recorded as delivered
    **with nothing having arrived**. The authorization header was also
    resent to the address pointed at, possibly another host.

    Redirects are now a configuration error: the delivery fails, enters
    the backoff, and the record names the address pointed at. **If any
    of your subscriptions relies on a destination that redirects, point
    it at the final address.**

**A subscription without a specification is unchanged**: same verb, same
body, same `X-Casehub-*` headers and the same HMAC signature.

## HTTPS on the `prod` profile and `total_pages` — API 0.5.0

The switch to HTTPS **requires action** from whoever consumes an
installation on the `prod` profile. `total_pages` is additive.

=== "HTTPS only on `prod`"

    **What changed.** The nginx of the `prod` profile now serves the API
    over HTTPS only, on port 443. Port 80 answers `308` to the `https://`
    address and no longer serves the API. The `uat` profile stays on HTTP.

    **Why.** The Bearer token travelled in clear text between the consumer
    and the proxy.

    **What to do.** Switch `CASEHUB_BASE_URL` and `CASEHUB_TOKEN_URL` to
    `https://`. **The SDK does not follow redirects**: a client still on
    `http://` gets the `308` as an HTTP error instead of being taken to
    HTTPS — and the token of that attempt has already gone out in clear
    text.

=== "`total_pages` on listings"

    **What changed.** `GET /v1/cases`, `GET /v1/webhooks` and
    `GET /v1/webhooks/{id}/deliveries` return `total_pages` next to
    `total`, `page` and `page_size`. An empty list returns `0`.

    **Why.** Knowing how many pages a listing had meant computing
    `ceil(total / page_size)` on the client.

    **What to do.** Nothing is required: the field is additive. In the SDK,
    `list_cases` returns the body as it came, so the field already shows
    up without upgrading `casehub`.

---

## Webhooks — API 0.4.0

A consumer can now register a URL of its own and **receive** the cases it
cares about, instead of only polling `GET /v1/cases` in a loop.

=== "What changed"

    Seven new routes under `/v1/webhooks`: create, list, read, update,
    delete, the delivery log and the resend of a failed delivery.

    Each subscription's rules are **the same filters the listing already
    accepts** — no new query vocabulary. The subscription belongs to the
    automation of the OIDC client that created it, like everything else
    in the service.

    Every delivery is signed with HMAC-SHA256 in the
    `X-Casehub-Signature` header, over `<t>.<body>`. The secret is
    returned **exactly once**, at creation.

=== "What to do"

    Nothing is mandatory: whoever consumes through `GET /v1/cases` keeps
    consuming the same way. The incremental cursor remains the long-term
    recovery path — the delivery log has a 30-day deadline.

    If you are going to register one, read first the rule that decides
    whether the subscription will work at all: **a content rule requires
    `cursor_field: updated`**. With `created`, the case is evaluated only
    at the instant it is born, and whatever the automation writes later
    is never reconsidered — the subscription goes silent, with no error.

    See [Webhooks](api/webhooks.md).

!!! info "The SDK does not cover these routes"
    `casehub` covers the case routes. The webhook ones are called over
    plain HTTP, with the same `Bearer`. Registering is a configuration
    operation, done once — not a flow one.

### Finer delivery rules, and re-evaluation — API 0.4.0 and 0.4.1

`source_conditions` (`exists`, `not_exists`, `eq`, `ne` over
`source_record`) and `events` (`case.created`, `case.updated`) together
answer *"only send it to me once the automation has finished assembling
the case"*.

The rule is **re-evaluated at delivery time**, and since 0.4.1 that
covers **every** rule of the subscription — `status`, `batch_ref`,
`source_schema`, `source_filters` and the event type. Tightening a rule
with a `PATCH` makes whatever was already queued and stopped matching end
up `abandoned`, with the reason in the log, without going out to the
partner URL.

!!! warning "Boolean conditions were inverted before 0.4.1"
    `{"op": "eq", "value": true}` was stored as `"True"` while the
    database compares `"true"`: the condition never matched, and the
    equivalent `ne` always did — with no error anywhere. If you
    registered a condition with a boolean value before 0.4.1,
    **register it again**.

---

## Incremental cursor and three new filters — API 0.4.0

=== "`created_since` / `updated_since`"

    **What changed.** `GET /v1/cases` now accepts both cursor parameters.
    Until now there was no way to ask "what changed since I last looked":
    `started_from` filters the record's date **at the source**, which may
    be years old on a case created today.

    When either is used, the listing orders by the cursor field; without
    them, it keeps ordering by `started_at`.

    **What to do.** If you were paging the whole list to find news,
    switch to the cursor — and **re-read a window of a few seconds
    backwards**. A row stamped earlier may be written later, and would
    appear behind a cursor you already passed. The filters are `>=`, so
    repeating the instant returns the boundary row again: key by
    `case_id` and the repetition costs nothing. The loss cannot be
    undone.

=== "`exists`, `not_exists` and `ne`"

    **What changed.** Three new operators over `source_record`, adding to
    the `filter` that already existed. All repeatable, combined with
    `AND`.

    **What to do.** Nothing — they are additive. But know that
    **`not_exists` is not `ne`**: comparing a value requires a value to
    exist, so a missing path matches neither `ne` nor `filter`. And
    `exists` asks about the **key**, not the value: it matches even when
    the value is `null`, an object or a list.

    All four operators count towards the **same** ceiling
    (`CASEHUB_MAX_SOURCE_FILTERS`), now added up — splitting the query
    between them no longer doubles the limit.

    See [Endpoints](api/endpoints.md#get-list-and-count).

!!! note "The SDK does not declare these parameters"
    `ListCasesParams` includes neither the cursor nor the three
    operators. They go through anyway, but a type checker complains, and
    the CLI does not expose them. See
    [Synchronous client](sdk/cliente.md).

---

## Changing only the status — API 0.4.0 and SDK 0.6.0

=== "Case `PATCH` and the `cancelado` status"

    **What changed.** A new route
    `PATCH /v1/cases/{environment}/{automation}/{case_id}`, which changes
    **only the status**. And a new status, `cancelado` — for a case that
    ceased to exist at the source before being handled, distinct from
    `concluido` (handled and finished) and `falhou` (tried and failed).

    **Why.** `PUT` and the batch require `status` **and** `started_at`,
    so fixing only the state forced a read of the case first, to rewrite
    the rest unchanged — two calls, and a window between them.

    **What to do.** Adding a value to the enum is additive: nothing that
    was accepted before stopped being accepted. If your code validates
    `status` against a list of its own, add `cancelado` to it.

=== "SDK: `patch_case_status`"

    **What changed.** The method exists on both clients, synchronous and
    asynchronous. `expected_status` is optional: filled in, the change
    only happens if the current state matches, and the API answers 409
    without writing anything when it does not.

    **What to do.** Pin `casehub>=0.6.0` and the API from 0.4.0 on.

    ```python
    client.patch_case_status(
        environment='prod',
        automation='minha-automacao',
        case_id='a1b2c3',
        status='cancelado',
        expected_status='aberto',
    )
    ```

    !!! danger "It does **not** create the case — and that is a 404"
        Unlike `upsert_case`. A `case_id` that was never imported, or
        published under a different `environment`/`automation`, raises
        `APIHTTPError` with `status_code=404`, in both modes. Anyone
        handling only the 409 gets that exception unexpectedly.

=== "SDK 0.6.1: `status_code` became an attribute"

    **What changed.** `APIHTTPError` now exposes `status_code` and
    `message` as attributes.

    **Why.** The number only existed inside the formatted message, so
    telling an expected error from an unexpected one meant searching for
    a substring in the exception text — text that changes whenever
    somebody rewrites the sentence. The concrete case is the 409 from
    `expected_status`, which is not a failure: it is another process
    having written first, with newer information.

    **What to do.** Replace the substring search with
    `except APIHTTPError as e: if e.status_code == 409:`.

---

## The batch can skip what already exists — API 0.3.0 and SDK 0.5.0

Nothing to do to keep things as they are: the default did not change and
the new response keys are additive. It is opt-in.

=== "`on_conflict` in the batch"

    **What changed.** `POST /v1/cases/batch` accepts `on_conflict`, with
    `update` (default, identical to before) or `skip`. In the SDK,
    `upsert_cases_batch` gained the parameter of the same name on both
    clients; omitted, nothing is sent and the server decides. Since
    **0.7.0** the CLI exposes it too, as `--on-conflict`.

    **Why.** The upsert replaces the fields sent, **without merging**.
    Whoever republishes the same source every cycle rewrites the whole
    case every time and erases what another process added afterwards —
    with no error and no log.

    **What to do.** If your source is re-read periodically, pass
    `on_conflict='skip'` and pin `casehub>=0.5.0`. Expect `upserted` to
    fall to `0` in steady state — that is success, and the `skipped`
    beside it is what says why.

    !!! tip "It is also what keeps a webhook quiet when nothing changed"
        In `update` mode a re-capture stamps `updated_at` on everything,
        and a subscription with `cursor_field: updated` would receive the
        whole base every cycle.

=== "`created` and `skipped` in the response"

    **What changed.** The batch response carries `created` (the
    `case_id`s created in that call) and `skipped` (how many already
    existed and were left alone), besides the usual `upserted`.

    **Why.** The information already existed on the server side and was
    discarded. Without it, a publisher cannot act only on what is new —
    triggering an enrichment, say — without an extra query.

    **What to do.** Nothing is mandatory. `upserted` keeps meaning "rows
    written", so what was skipped is not counted in it. The SDK passes
    the body through as it came.

---

## Token from the API itself — API 0.2.0 and SDK 0.4.0

Whoever integrates no longer needs to know the identity provider's
address: the token is requested from the CaseHub API itself.

=== "Ask for the token at `/v1/auth/token`"

    **What changed.** The API exposes `POST /v1/auth/token` and
    `POST /v1/auth/refresh`. Both accept the OAuth2 format
    (`application/x-www-form-urlencoded`) and JSON, and neither requires
    a credential — they are the way to obtain one.

    **Why.** The realm address becomes configuration of the service, not
    something each automation carries in each environment.

    **What to do.** Point the SDK's `token_url` at
    `<base_url>/v1/auth/token`. Nothing else changes: the API relays to
    the identity provider, which is still the one signing the token.

    ```python
    client = CaseHubClient(
        base_url='https://casehub.internal',
        client_id='minha-automacao',
        client_secret='...',
        token_url='https://casehub.internal/v1/auth/token',
    )
    ```

    Asking the provider directly still works — it is the way to debug
    with the API down.

    See [Authentication](api/autenticacao.md).

=== "`api_key` is gone — and is not coming back"

    **What changed.** `Authorization: Bearer <JWT>` is the only way to
    authenticate. On the server, the `apikey` and `dual` modes were
    removed: a service configured with them **does not start**. In the
    SDK, the `api_key` parameter left
    `CaseHubClient`/`AsyncCaseHubClient`, along with the CLI's
    `--api-key` flag.

    The CLI **stopped asking for a credential interactively**: before,
    seven commands asked for a key before anything else. `casehub health`
    answers straight away.

    **Why.** The `X-API-Key` header authenticated with any non-empty
    string and escaped per-automation authorization. What remained in the
    SDK was a path that only produced `401` — configurable, and therefore
    able to mislead.

    **What to do.** Provision a `client_credentials` client per
    automation, with `client_id` equal to its name, and configure
    `client_id`, `client_secret` and `token_url` (the three together;
    partial configuration fails at construction).

---

## SDK versions to avoid

!!! danger "Do not use 0.8.0 for attachments"
    Two defects, fixed in **0.8.1**. An attachment name (or a `case_id`)
    equal to `.` or `..` sent the request to another resource: `..` on an
    upload sent the PDF to the **case's** store route. And a download
    without an `ETag` — removed by a proxy along the way — came back
    **without** the sha256 check. Use **0.8.1** or later.

!!! danger "Do not install 0.7.0"
    It shipped with `casehub.__version__` stuck at `'0.6.1'` while the
    distribution already said `0.7.0`: any consumer reading
    `__version__` gets the wrong version. Use **0.7.1** or later.

!!! warning "Exceptions survive `pickle` again — SDK 0.7.0"
    `APIHTTPError`, `APIConnectionError` and `APITimeoutError` raised
    `TypeError` when reconstructed, which **masked the real HTTP error**
    exactly where it crosses a process boundary: `ProcessPoolExecutor`,
    multiprocessing, or any retry layer that serialises the captured
    exception.

    That started to matter more from 0.6.1 on, which asks the caller to
    keep and inspect the exception to read `status_code`.

---

## Contract robustness — API 0.4.0

No action required, but they change what you see when something goes
wrong.

**A null character in `source_record` becomes a per-item error, not a
500.** A `U+0000` in any key or value is rejected with
`invalid_source_record` — in a batch, without taking the other items
down. Before, the driver's exception reached the generic handler and
became `500 internal_error` without saying which item of the batch
failed. It is common in data coming from mainframe fixed-width files.

**The response `status` now declares the enum in the published schema**,
instead of a free string. The input already declared the possible states
and the output did not — whoever read only the response contract in
Swagger had no way to know which values to expect.

**`created_at` and `updated_at` are stamped by the database**, not by the
process clock. No consequence with a single process, and a prerequisite
for any reliable incremental consumption once there is more than one.

**The `/docs` page opens again.** The `/v1/auth/*` routes declared their
body by reference to a schema that was never registered, and Swagger UI
replaced the whole page with "Could not resolve reference" — no route was
shown at all.
