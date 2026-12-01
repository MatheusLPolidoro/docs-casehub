# Conditions per template

Since API 0.13.0. Each render template can have a **selection rule**: the
`conditions` list that says when the view applies. The API stores it per
automation and per template name, so the screen reads the rule from one
place. The Excel import uses something else: each `source_schema`'s **import
scenarios** (below).

The grammar is the one used by `source_conditions` on
[subscriptions](webhooks.en.md): leaf conditions (`path`, `op`, `value`) and
`any`/`all` groups, up to 3 levels.

| Method | Route | What it does |
|---|---|---|
| `PUT` | `/v1/conditions/{template}` | Saves or replaces the template's rule. |
| `GET` | `/v1/conditions/{template}` | Reads the rule. |
| `GET` | `/v1/conditions` | Lists every rule of the token's automation, by template name. |
| `DELETE` | `/v1/conditions/{template}` | Removes the rule. |
| `PUT` | `/v1/conditions/{source_schema}/scenarios/{scenario}` | Saves or replaces an import scenario. |
| `GET` | `/v1/conditions/{source_schema}/scenarios/{scenario}` | Reads the scenario. |
| `GET` | `/v1/conditions/{source_schema}/scenarios` | Lists the schema's scenarios, by name. |
| `DELETE` | `/v1/conditions/{source_schema}/scenarios/{scenario}` | Removes the scenario. |

`{template}` follows the [template](templates.en.md) naming rule. The
automation comes from the token, never from the body; another automation's
rule answers `404`.

## Saving

```json
PUT /v1/conditions/batch-view
{
  "conditions": [
    { "path": "base.scenario", "op": "eq", "value": "1" },
    { "any": [
        { "path": "audit.fee_ok", "op": "eq", "value": "0" },
        { "path": "audit.status", "op": "in", "value": ["nok", "error"] }
    ] }
  ]
}
```

- Replacing swaps the **whole** set, with no merging.
- An empty list (`"conditions": []`) **removes** the rule.
- An invalid grammar answers `400 invalid_conditions`, pointing at the
  problem, and nothing is saved.
- The number of leaf conditions, counting groups, respects the same cap as the
  case listing.
- The template **does not need to exist** in the template registry.

## Import scenarios

A scenario is a named set of `conditions` tied to a `source_schema`. In the
Excel import, each row falls into the first scenario of the schema that
matches it (by name order), and the scenario name becomes the `batch_ref`
suffix: `NAME-YYYYMMDDHHMMSS-{scenario}`. A row that matches none stays in
the `batch_ref` without a suffix.

- Same grammar as the template rule, but the list **cannot** be empty
  (`400 invalid_conditions`): to remove it, use `DELETE`.
- The scenario name follows the template naming rule, because it becomes
  part of the `batch_ref`.
- In the import, the `scenarios` field picks which scenarios apply: no
  field, all of them; empty, none; names separated by commas or the field
  repeated.
- Scenarios are kept apart from the template rule: listing
  `/v1/conditions` does not return them, and removing a template does not
  delete them.

## When a template is removed

`DELETE /v1/render-templates/{name}` also deletes the template's rule. If the
cleanup fails the template stays removed, and the leftover rule is harmless:
consumers should ignore a rule that has no template.

## Errors

`invalid_conditions` (`400`), `invalid_render_template_name` (`400`) and
`conditions_not_found` (`404`). See [Errors](erros.en.md).
