# Asynchronous client

`AsyncCaseHubClient` has the **same public API** as the synchronous client —
same methods, same parameters, same exceptions. What differs is the
transport (`httpx.AsyncClient`) and the fact that the methods are
coroutines.

```python
from casehub import AsyncCaseHubClient

async with AsyncCaseHubClient(
    base_url='https://casehub.interno',
    client_id='minha-automacao',
    client_secret='...',
    token_url='https://casehub.internal/v1/auth/token',
) as client:
    await client.upsert_cases_batch(
        environment='prod',
        automation='minha-automacao',
        cases=[...],
    )
```

## When to use it

!!! danger "Inside asynchronous code, the synchronous client blocks the event loop"
    Calling `CaseHubClient` from inside a coroutine blocks the whole loop
    for the duration of the HTTP request. In a worker serving several flows
    in the same process, that delays **everything** — including heartbeats
    of other tasks, which may miss their window and be cancelled.

    That is exactly why `AsyncCaseHubClient` exists.

Rule of thumb:

| Context | Client |
|---|---|
| Script, synchronous job, CLI | `CaseHubClient` |
| An `async def` Activity, FastAPI, any coroutine | `AsyncCaseHubClient` |

## Usage differences

| | Synchronous | Asynchronous |
|---|---|---|
| Context manager | `with` | `async with` |
| Closing | `close()` | `await aclose()` |
| Calling | `client.get_case(...)` | `await client.get_case(...)` |

Nothing else changes: method names, parameters and exceptions are
identical.

Attachments have one detail that is specific to this side: the
content's sha256, which the SDK computes on upload and on download,
runs in a thread (`asyncio.to_thread`). A 25 MB attachment does not
stall the other coroutines while the hash is computed.

The API 0.9.0 features exist in both clients, under the same names:
`on_conflict='merge'` on `upsert_case` and `upsert_cases_batch`,
`count_cases` and the six schema methods (`upsert_source_schema`,
`get_source_schema`, `list_source_schemas`, `delete_source_schema`,
`infer_source_schema` and `validate_source_record`). Here, with
`await` — for instance, `await client.count_cases(group_by='status')`.
See [Synchronous client](cliente.md#counting-cases).

So do the API 0.10.0 ones: the six template methods
(`upsert_render_template`, `get_render_template`,
`list_render_templates`, `delete_render_template`,
`preview_render_template` and `preview_render_template_draft`), and
`render_template` on `get_case` and `list_cases`. See
[Synchronous client](cliente.md#render-templates).

And the API 0.15.0 ones, since SDK 0.13.0: `custom_status` on
`upsert_case`, on batch items, on `list_cases` and on `count_cases`,
`custom_status` and `expected_custom_status` on `patch_case_status`, the
`CLEAR` sentinel and `list_custom_statuses` — here,
`await client.list_custom_statuses(source_schema='registro.v1')`. See
[Synchronous client](cliente.md#custom-status).

## Sharing between concurrent tasks

`httpx.AsyncClient` is *task-safe*, so a single instance can be shared by
several tasks running in parallel with `asyncio.gather`. That is the
recommended pattern: build the client once per worker life cycle and reuse
it.

```python
async def executar(origens: list[str]) -> None:
    async with AsyncCaseHubClient(...) as client:
        # o mesmo client, em N tarefas concorrentes
        await asyncio.gather(*[
            processar(client, origem) for origem in origens
        ])
```

!!! tip "Building one per call wastes what the client offers"
    A new client on every publication throws away the connection pool and
    the OIDC token cache — going back to fetching a fresh token from
    Keycloak on every batch.
