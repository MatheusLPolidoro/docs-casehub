# Conditions por template

Desde a API 0.13.0. Cada template de montagem pode ter uma **regra de
seleção**: a lista de `conditions` que diz quando a visão vale. A API guarda
essa lista por automação e por nome de template, para a tela ler a regra
do mesmo lugar. A importação por Excel usa outra coisa: os **cenários de
importação** de cada `source_schema` (abaixo).

A gramática é a de `source_conditions` das [assinaturas](webhooks.md):
condições folha (`path`, `op`, `value`) e grupos `any`/`all`, até 3 níveis.

| Método | Rota | O que faz |
|---|---|---|
| `PUT` | `/v1/conditions/{template}` | Grava ou substitui a regra do template. |
| `GET` | `/v1/conditions/{template}` | Consulta a regra. |
| `GET` | `/v1/conditions` | Lista todas as regras da automação do token, pelo nome do template. |
| `DELETE` | `/v1/conditions/{template}` | Remove a regra. |
| `PUT` | `/v1/conditions/{source_schema}/scenarios/{scenario}` | Grava ou substitui um cenário de importação. |
| `GET` | `/v1/conditions/{source_schema}/scenarios/{scenario}` | Consulta o cenário. |
| `GET` | `/v1/conditions/{source_schema}/scenarios` | Lista os cenários do schema, pelo nome. |
| `DELETE` | `/v1/conditions/{source_schema}/scenarios/{scenario}` | Remove o cenário. |

O `{template}` segue a regra de nome dos [templates](templates.md). A
automação vem do token, nunca do corpo; a regra de outra automação responde
`404`.

## Gravar

```json
PUT /v1/conditions/visao-lote
{
  "conditions": [
    { "path": "base.cenario", "op": "eq", "value": "1" },
    { "any": [
        { "path": "auditoria.anuidade_ok", "op": "eq", "value": "0" },
        { "path": "auditoria.situacao", "op": "in", "value": ["nok", "erro"] }
    ] }
  ]
}
```

- Substituir troca o conjunto **inteiro**, sem mesclar.
- Lista vazia (`"conditions": []`) **remove** a regra.
- Gramática inválida responde `400 invalid_conditions`, com o local do
  problema, e nada é gravado.
- O número de condições folha, contando os grupos, respeita o mesmo teto da
  listagem de casos.
- O template **não precisa existir** no cadastro de templates.

## Cenários de importação

Um cenário é um conjunto de `conditions` com nome, ligado a um
`source_schema`. Na importação por Excel (`POST /v1/imports`), cada linha cai no
primeiro cenário do schema que casar com ela (na ordem do nome), e o nome do
cenário vira o sufixo do `batch_ref`: `NOME-AAAAMMDDHHMMSS-{scenario}`. A
linha que não casa com nenhum fica no `batch_ref` sem sufixo.

- Mesma gramática da regra do template, mas a lista **não** pode ser vazia
  (`400 invalid_conditions`): para apagar, use o `DELETE`.
- O nome do cenário segue a regra de nome dos templates, porque vira parte
  do `batch_ref`.
- Na importação, o campo `scenarios` escolhe quais cenários valem: sem o
  campo, todos; vazio, nenhum; nomes separados por vírgula ou o campo
  repetido.
- Os cenários ficam à parte da regra do template: listar
  `/v1/conditions` não os traz, e remover um template não os apaga.

## Ao remover um template

`DELETE /v1/render-templates/{name}` também apaga a regra do template. Se a
limpeza falhar, o template continua removido e a regra que sobra é
inofensiva: quem consome deve ignorar regra sem template.

## Erros

`invalid_conditions` (`400`), `invalid_render_template_name` (`400`) e
`conditions_not_found` (`404`). Ver [Erros](erros.md).
