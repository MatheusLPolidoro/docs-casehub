## docs-casehub — o site publicado

Documentação central do ecossistema CaseHub (a API `fast-casehub` e o SDK
`casehub`). mkdocs-material, **português e inglês**, versionada por `mike` — a versão
do site é própria (`VERSION`, hoje `1.10.1`), **não** a da API nem a do SDK, porque ele
documenta os dois com números diferentes.

**Publicada em dois lugares, a partir do mesmo `main`** (2026-08-21):

| Onde | URL | Quem publica |
|---|---|---|
| GitHub Pages (público) | `https://matheuslpolidoro.github.io/docs-casehub/` | `.github/workflows/pages.yml` |
| GitLab Pages (interno) | `http://docs-casehub-0dafe0.pages.127.0.0.1.nip.io:8090` | job `pages` do `.gitlab-ci.yml` |

Não é redundância por descuido: o interno é o que a rede fechada alcança e
continua no ar sem internet. A mecânica difere porque o provedor difere — o
GitLab Pages publica um artefato (o job extrai a árvore da `gh-pages` para
`public/`), o GitHub publica a branch direto (`mike --push` basta, e o
`GITHUB_TOKEN` cobre o push, sem o `MIKE_TOKEN`).

**Dois remotos, e o nome importa**: `gitlab` (interno, `id 9`) e `origin`
(GitHub). `git push origin main` vai para o GitHub — o interno é
`git push gitlab main`. Branches `main` e `desenv`, promoção por merge
`--no-ff`.

**O deploy interno falha em silêncio quando o site passa do limite do
Pages** (descoberto em 2026-10-28). O `mike` acumula versões na
`gh-pages` (~23 MB cada, metade disso o `LogoAnimation.js` e um
`logo_animation_casehub.gif` que nenhuma página usa), e o GitLab Pages
recusa o artefato acima de `max_pages_size`. Os jobs `build` e `pages`
ficam **verdes**; só o pipeline fica `failed`, e o site interno segue
servindo a versão antiga. Foi assim da 1.4.0 à 1.5.0: o interno ficou
parado na 1.3.0 por quase um mês, com 114 MB contra o limite padrão de
100 MB. O limite da instância foi para **500 MB** (Admin → Settings →
Preferences → Pages, ou `PUT application/settings max_pages_size`). Ao
publicar, confira o **conteúdo** servido (`versions.json` e a frase de
versão da capa), não a cor dos jobs; o GitHub (1 GB) não tem o problema.
O Pages manda `Cache-Control: max-age=600`, então releia depois de uns
minutos antes de concluir que não atualizou.

### Bilinguismo — o que ele impõe

`mkdocs-static-i18n`, `docs_structure: suffix`: `pagina.md` é o português,
`pagina.en.md` o inglês. O build em `pt` vai para a raiz e o `en` para `/en/`.
**Página nova entra em dois arquivos** — com `fallback_to_default: true`, esquecer
o inglês entrega a página em português sem aviso nenhum.

**Editar usando um heading como ancora engole o heading.** Ao inserir
secao nova por `replace('## X', 'secao nova

## X')`, esquecer de
recolocar o `## X` numa das linguas deixa o conteudo orfao sob o
heading errado — e **nada reprova**: `--strict` passa, o link continua
resolvendo, a pagina so perde uma secao. Foi o que aconteceu com
`## Retention` em `arquitetura.en.md` (2026-09-11). O que pega isso e
comparar a estrutura das duas linguas — contagem de `##`/`###`,
admonicoes, abas, tabelas e fences por par `pagina.md`/`pagina.en.md`.
Rode essa comparacao antes de fechar qualquer edicao bilingue.

Os assets ficam **só na raiz**; não existe `/en/assets/`. `extra_css` e
`extra_javascript` resolvem sozinhos, mas `<img src>` cru em HTML apontaria para
um caminho inexistente no inglês — use imagem em Markdown dentro de bloco com
atributo `markdown`. Em JavaScript, derive a URL de `document.currentScript.src`.

`overrides/partials/alternate.html` existe por um defeito do plugin: ele desiste
de relativizar o link do seletor quando `page.url` é `.`, e o `/en/` absoluto que
sobra cai fora da árvore que o `mike` publica sob `/latest/` — 404 só na capa,
nos dois idiomas. `site_url` não resolve: apontaria todas as versões para a
`latest`.

### A página "Estrutura" é um hook, e não gen-files

`hooks/estrutura.py` grava `docs/estrutura.md` e `docs/estrutura.en.md` **dentro
do `docs_dir`**, em `on_config`, antes da coleta. Os dois são artefatos de build,
ignorados pelo git.

Era um script do `mkdocs-gen-files`, e a troca **não é preferência**: o i18n
classifica cada arquivo por `is_relative_to(file.abs_src_path, docs_dir)`, e o
gen-files cria a página num diretório temporário. Ela cai no ramo final do
`reconfigure_files`, sai de lá como `Unhandled file case` e reprova o `--strict`.
**Reordenar os plugins não resolve**: o `on_files` do i18n tem
`event_priority(-100)` e roda por último de qualquer jeito. O `mkdocs-gen-files`
saiu do `requirements.txt` junto.

O hook só grava quando o conteúdo mudou — o `mkdocs serve` observa o `docs_dir`,
e reescrever igual a cada `on_config` faria o watcher entrar em laço.

### Terceiro destino: cópia no fast-casehub, servida em /mkdocs (2026-09-16)

`fast-casehub/mkdocs/` tem `docs/`, `hooks/`, `overrides/` e `mkdocs.yml`
**copiados daqui** (origem registrada no `mkdocs/README.md` de lá), servidos
pela VM de produção da API, no subcaminho `/mkdocs/` (o endereço está no
`fast-casehub`, não aqui: este repositório é público). Este
repositório continua sendo a fonte da verdade — **uma edição aqui não chega lá
sozinha**: depois de promover, rode `fast-casehub/mkdocs/sincronizar.sh` e
commite no fast-casehub. Tudo o que é só daquele destino (`site_url` do
subcaminho, `mike` desligado, pins exatos, Dockerfile) fica em arquivos
próprios de lá, para a cópia continuar fiel.

### `hooks/idiomas.py` e `overrides/404.html` — dois defeitos do i18n (2026-09-16)

Achados na validação daquela cópia, e presentes no GitHub Pages também:

- **404 de `sitemap.xml` a cada página.** Quem busca **não** é o seletor de
  idioma, e sim o `integrations/alternate` do tema: para cada
  `<link rel="alternate" hreflang>` do `<head>` (escrito pelo `base.html` a
  partir de `config.extra.alternate`), ele baixa `sitemap.xml` relativo ao
  `href`. Foi feito para idiomas em sites separados; o i18n reescreve esse
  `href` para a página equivalente, então a busca caía em
  `api/endpoints/sitemap.xml` — e, sob o `mike`, até em `/sitemap.xml` na raiz
  do domínio. O hook tira **só essas tags do `<head>`** (`on_post_page` e
  `on_post_template`). Nada depende delas: o seletor é o `alternate.html`, que
  navega sozinho, e o `hreflang` para buscadores segue no `sitemap.xml` (72
  `xhtml:link`).
- **`404.html` da raiz em inglês.** O i18n gera o 2º idioma chamando `build()`
  de novo no **mesmo `site_dir`**; o `404.html` é *static template* do tema e
  vai sempre para a raiz, então o último idioma vence. O hook guarda o 404 do
  idioma padrão e o devolve no build dos outros. E o título: o `404.html` do
  Material 9.7.7 escreve `404 - Not found` **fixo**, fora das traduções — daí o
  `overrides/404.html`, que escolhe o texto por `config.theme.language`.

Medido com Chromium num deploy **real** do `mike` (repo temporário, servido em
`/docs-casehub/latest/`): sem a correção, 16 pedidos de sitemap num roteiro de
troca de idioma; com ela, zero, e a troca pela capa e por páginas internas
segue funcionando nos dois sentidos, com o seletor de versões intacto.

Sobra um 404 **externo** no console, sem relação: o tema consulta
`api.github.com/.../releases/latest` para a barra do repositório, e o repo não
tem release publicada. O `docs-param-manager` usa o mesmo i18n e
provavelmente tem os mesmos dois defeitos — não verificado.

### Página `api/entregas` (2026-09-30, ADR-0005 do fast-casehub)

A entrega para APIs de terceiros: conexão de destino, os sete modos de
autenticação, o template que monta a requisição, os quinze tratamentos
de valor e a pré-visualização. Nos dois idiomas, com a nav traduzida
(`Entregas para outras APIs` / `Delivering to other APIs`).

**Prosa auditada para o site público**: nenhum nome de cliente, tenant,
host interno ou endereço de rede. Os exemplos usam `api.exemplo.com` /
`api.example.com`. Isso não é zelo genérico — é a regra da seção "O que
este site não pode dizer", aplicada a uma página que descreve uma
integração com um produto de terceiro identificável.

O render foi conferido por inspeção do HTML servido (título traduzido,
mermaid, 16 admoestações, 7 tabelas, nada de markdown cru vazando);
**a conferência visual em navegador ficou pendente** na sessão que a
escreveu, porque a extensão não estava conectada. `--strict` verde com a
página quebrada é rotina aqui.

### Os arquivos de interface são cópias do docs-param-manager

**Byte a byte, e de propósito.** Estes vieram de lá e devem continuar
idênticos, para que uma correção num dos sites seja um `cp` no outro:

    docs/assets/css/{a11y,tipografia,termynal}.css
    docs/assets/js/{pm-i18n,terminal,typography,doc-actions,logo-animation,termynal}.js
    hooks/downloads.py
    overrides/partials/header.html

O que é **deste** site: `docs/assets/css/{marca,extra}.css` (paleta azul e as
regras da árvore de arquivos), `docs/assets/marca-animada.svg`,
`docs/gen_tree.py` e o conteúdo.

Antes de editar qualquer um da lista de cima, considere se a mudança não vale
para o `docs-param-manager` também — e aplique nos dois.

`overrides/partials/header.html` é o parcial do tema copiado inteiro, o que
cria dívida com a próxima atualização. Verificado: a 9.6.12 (usada no
docs-param-manager) e a 9.7.7 (usada aqui) trazem esse arquivo idêntico.

### Animação e terminais

A marca desenha e recomeça a cada 9 s, sem controle na tela. O
`LogoAnimation.js` tem 6 MB e **não** está no `extra_javascript`:
`logo-animation.js` o busca sob demanda, só na página que tem o bloco. O
`termynal-init.js` herdado foi removido — era ele que chamava
`renderLogoAnimation()` em toda página, inclusive onde a função não existia.

Blocos de terminal usam
`<div class="pm-terminal" data-pm-terminal data-pm-command="…">`; os botões
de copiar e parar são montados por `terminal.js`. O formato antigo tinha
`onclick="copyText(...)"` no Markdown e `data-termynal-startDelay`, que o
termynal **nunca leu** (o prefixo dele é `data-ty`).

### Acessibilidade

Não há página sobre o assunto, e é decisão. O registro é
`docs/assets/css/a11y.css`, que cita o critério WCAG de cada bloco e aponta,
no cabeçalho, o que vive nos scripts: as verificações de
`prefers-reduced-motion` em `logo-animation.js` e `terminal.js`, que nenhuma
media query de CSS alcança. Tirá-las de lá reprova o critério sem nada ficar
vermelho no build.

### Exemplos são genéricos, por pedido explícito

Em 2026-08-21 o usuário pediu que a documentação **não** vinculasse os
exemplos a fluxos já implementados. Saíram o nome de automação real (virou
`minha-automacao`), as colunas da fonte real (viraram `referencia`, `origem`,
`item`), o `source_schema` que a nomeava e os rótulos de origem no diagrama do
`sobre.md`. **Ao escrever exemplo novo, não use nome de fluxo real.**

### Selos e repositório na barra

Quatro selos estáticos na capa (SDK, API, Python, contrato). O SDK está no
PyPI público desde a 0.13.1 (2026-12-17), mas o selo dele **continua
estático**: um selo dinâmico do PyPI mudaria sozinho, antes das páginas que
descrevem a versão nova. **Não há selo de cobertura**: nenhum número é
declarado nos dois repositórios — inventar um seria pior.

O `repo_url` aponta para **o repositório desta documentação no GitHub**, e não
para o código: nem o `fast-casehub` nem o `casehub-connect` são públicos, e um
link que responde 404 para o leitor é pior que link nenhum.

### O que este site não pode dizer

A documentação é pública. Duas afirmações foram reescritas por causa disso, e
a regra que as separou vale para o texto novo: **descrever como o software se
comporta é o trabalho da página; declarar em que estado a instalação de alguém
está hoje é informação operacional, e não pertence a um site público.**

O que saiu: que a validação de `aud` segue desligada num ambiente real, com a
condição de exploração junto (`mudancas.md`); e, no `docs-param-manager`, que
`client_secret` reais permanecem num histórico e não foram rotacionados. As
duas viraram descrição de mecanismo — o aviso no log de subida como
verificação, e a regra de rotacionar o que alcança o histórico.

### SDK no PyPI — site 1.10.1 (2026-12-17)

`VERSION` 1.10.0 → 1.10.1, nos dois idiomas: selo e aviso da capa em SDK
0.13.1, `instalacao` com a caixa "PyPI" no lugar de "Registry interno"
(versões anteriores à 0.13.1 seguem só no registry interno), e uma entrada
em `mudancas`. A cópia do `fast-casehub/mkdocs/` **não** foi sincronizada
nesta rodada.

### Alinhamento com o codigo (2026-09-11)

O site foi recolocado em dia com **API 0.4.2** e **SDK 0.7.2** — eram
0.2.0 e 0.4.0 no texto anterior. O que entrou, e onde:

- **`docs/api/webhooks.md`** (pt+en), pagina nova no nav: era a lacuna
  inteira. Sete rotas, assinatura HMAC, `source_conditions`/`events`,
  projecao por `fields`, log de entregas, redrive, pausa por
  `enabled: false`, e as `CASEHUB_WEBHOOK_*`.
- Quatro operadores de `source_record` (`filter`/`ne`/`exists`/
  `not_exists`), o cursor `created_since`/`updated_since`, as rotas
  `/v1/auth/*` na tabela, `status_conflict`/`invalid_webhook_url`/
  `webhook_not_found` nos erros.
- SDK: `patch_case_status`, `APIHTTPError.status_code`, e a CLI com
  `patch-case-status` e `--on-conflict`.
- `mudancas.md` reescrito, mais novo primeiro. Saiu o que so falava de
  versoes anteriores a 0.2.0 (os endpoints de tratamento, o
  `worker_id` -> `case_id`) e a lista da auditoria de agosto que ja
  virou comportamento normal descrito nas outras paginas.

**A entrada da `api-key` em `mudancas.md` continua, e continua
deliberada** — a credencial foi expurgada de todas as outras paginas a
pedido do dono do produto ("como se nunca tivesse existido"), mas
apagar tambem essa deixaria quem integra sem entender por que a
credencial dele parou.

**Tres correcoes de conteudo que estavam erradas, nao so velhas**: o
`on_conflict` era atribuido a API 0.2.0 (e 0.3.0); a `sdk/cli.md`
listava a flag `--api-key`, removida na 0.4.0; e a `sdk/cliente.md`
dizia que o retry de 401 podia duplicar itens de lote sem `case_id` —
desde a 0.3.0 o retry e **desligado** justamente nesse caso.

**Realinhado com a API 0.5.0 em 2026-09-16** (`VERSION` 1.1.0 -> 1.2.0,
mesmo precedente do realinhamento com a 0.4.2). A nota do `total_pages`
em `api/endpoints.md` e `api/webhooks.md` (pt+en) passou a dizer "desde
a API 0.5.0". Entrou em `mudancas.md` a secao da 0.5.0 com duas abas: o
`prod` so HTTPS (exige acao: `CASEHUB_BASE_URL`/`CASEHUB_TOKEN_URL` em
`https://`, porque o SDK nao segue o `308`) e o `total_pages`. O aviso
"Ainda sem TLS" de `operacao/deploy.md` virou o do HTTPS. Selos, aviso da
capa e `instalacao.md` citam 0.5.0. **Sem o dominio interno**: a regra de
"o que este site nao pode dizer" vale - o texto descreve o profile, nao a
instalacao. A armadilha que tinha criado a duvida continua valendo para a
proxima vez: o `info.version` do `openapi.yaml` vem do metadado
instalado, entao o numero nele nao prova o que o arquivo descreve.

**O que o SDK nao cobre, e o site agora diz**: as rotas de webhook, o
cursor e os operadores `exists`/`not_exists`/`ne` nao tem metodo nem
flag. O cursor atravessa em runtime (`**params` repassa o que nao e
`None`), mas nao esta em `ListCasesParams` — verificado rodando
`_build_list_query`.

### Status customizado — API 0.15.0 e SDK 0.13.0, site 1.10.0 (2026-12-01)

Change `adicionar-status-customizado` do `fast-casehub`, nos dois idiomas:
- **`api/endpoints`**: seção "Status customizado" (tabela da regra), o
  `PATCH` virou "trocar só o estado" (`custom_status`,
  `expected_custom_status`, `null` = ainda não tem), o filtro na
  listagem e nos totais, `group_by=custom_status` e a receita "quais
  valores existem" pelos totais (não há rota própria, decisão do
  usuário);
- **`api/webhooks`** (regra `custom_status`, aviso de cursor `created`,
  chave nova no `case`), **`api/erros`** (`status_conflict` também do
  `expected_custom_status`), **`operacao/observabilidade`**
  (`custom_status` na lista de permissão, e o teto da busca 15 → 120 s);
- **`sdk/cliente`**, **`sdk/assincrono`** e **`sdk/cli`**: `CLEAR`,
  `list_custom_statuses`, `TruncatedResultError` (sétima exceção) e as
  opções novas da CLI; o `timeout` de 30 s do SDK corta antes do teto de
  120 s da busca;
- **`mudancas`**: seção com três abas (status customizado, teto da
  busca, SDK 0.13.0).

**Lacuna conhecida**: a API 0.13.0 e a 0.14.0 foram documentadas direto
na cópia `mkdocs/` do `fast-casehub`, e não aqui. No corte 1.10.0 isso
veio para cá (a página `api/conditions`, o menu e os seis códigos de
erro de conditions e da importação), senão a sincronização da cópia os
apagaria. Ainda faltam a página de `/v1/imports` (Excel, CSV, TXT,
cenários, `custom_status_column`) e as entradas da 0.13.0 e da 0.14.0
em `mudancas`. **Antes de sincronizar a cópia, compare-a com a origem
declarada no `mkdocs/README.md` do `fast-casehub`**: o que existir só
lá precisa vir para cá primeiro.

No corte (2026-12-01), `VERSION` 1.9.0 → 1.10.0, e selos, aviso da capa,
instalação e "Versões atuais" em API 0.15.0 / SDK 0.13.0.

Conferido: `mkdocs build --strict` verde e a estrutura pt/en idêntica.

### Busca textual e query redigida — API 0.12.0 e SDK 0.12.0, site 1.9.0 (2026-11-09)

Change `adicionar-busca-textual-na-listagem` do `fast-casehub`, na
`desenv`, nos dois idiomas. No corte (2026-11-09), `VERSION` 1.8.0 → 1.9.0,
e selos, aviso da capa, instalação e "Versões atuais" em 0.12.0/0.12.0:
- **`api/endpoints`**: `search` na tabela de filtros, a seção "Procurar
  sem saber o campo" (tabela do que casa, o teto de 15 s, o termo fora
  do log, API anterior ignora) e `search` nos filtros dos totais;
- **`operacao/observabilidade`**: a query redigida (`REDACTED`) na linha
  de acesso e no trace, por lista de permissão, e o termo de `search` no
  aviso dos logs de acesso;
- **`sdk/cliente`** ("Procurando um termo", e `search` no que
  `ListCasesParams` declara) e **`sdk/cli`** (`--search`);
- **`mudancas`**: seção "Busca textual e query redigida", com duas abas.

Conferido: `--strict` verde e a estrutura pt/en idêntica nas cinco
páginas. Depois da medição, por decisão do usuário a busca segue **sem índice**,
com teto de 15 s: o aviso de `api/endpoints` diz para contar com segundos,
e `operacao/observabilidade` ganhou a linha do log `WARNING` do corte em
"O que observar". Para o build local, o `mkdocs` do pyenv não tem os plugins: um
venv com `requirements.txt` resolve.

### API 0.11.0 e SDK 0.11.0 — site 1.8.0 (2026-11-06)

`VERSION` 1.7.0 → 1.8.0, no corte da 0.11.0 da API e do SDK, nos dois
idiomas. Entrou o que a seção abaixo, dos totais por lote, tinha deixado
para o release:

- **`mudancas`**: a seção da 0.11.0 virou cinco abas — totais por lote,
  chave com ponto, destinos internos, só `/v1` no `prod` (a que quebra)
  e SDK 0.11.0 (só texto) —, e "Versões atuais" 0.11.0/0.11.0.
- **`api/endpoints`** (o `\.` na regra de caminho), **`api/webhooks`**
  (`fields`), **`api/entregas`** (caminhos, `token_path` e a allowlist
  com exemplo genérico: `10.0.0.15/32`, `minha-automacao`, nada do caso
  real), **`api/schemas`** (a dica do `segments`).
- **`operacao/observabilidade`** (`casehub.delivery.destination_refusals`,
  com os oito motivos, e a linha em "O que observar"),
  **`operacao/deploy`** (o painel na raiz e o aviso do `/v1`),
  **`instalacao`** (a variável da allowlist e as versões) e a capa
  (selos e aviso).

**Sem domínio, IP ou nome de destino reais**, pela regra de "O que este
site não pode dizer". Conferido: `--strict` verde, estrutura pt/en
idêntica em todos os pares (títulos, admoestações, abas, tabelas, cercas
e itens), e o HTML com as abas, o aviso e as linhas novas, sem markdown
cru.

### Totais por lote — API 0.11.0 (2026-11-05)

Change `agrupar-totais-por-lote` do `fast-casehub`: `group_by=batch_ref` em
`GET /v1/cases/totals`. Entrou nos dois idiomas, na `desenv`:
- **`api/endpoints`**: a linha da tabela de rotas, a dimensão no
  parâmetro `group_by`, o grupo `"batch_ref": null`, o corte por
  combinação no aviso do teto, o exemplo de `400` (que antes era
  justamente `group_by=batch_ref`) e o bloco "Lotes num painel" com as
  duas chamadas. O parágrafo "Desempenho" diz que a contagem por lote,
  sozinho ou com status, sai de um índice próprio (a revisão `0013` da
  API, medida no `docs/go-live.md` dela, passo 11);
- **`sdk/cliente`** e **`sdk/cli`**, com a mesma regra: o total do lote
  vem de `group_by=batch_ref` sozinho, nunca da soma da divisão por
  status. `sdk/assincrono` não lista dimensões e não mudou;
- **`mudancas`**: seção "Totais por lote — API 0.11.0", com a mesma frase
  do índice.

`VERSION`, selos e "Versões atuais" subiram no release (seção acima).

### Templates de montagem — API 0.10.0 e SDK 0.10.0 (2026-11-03)

`VERSION` 1.6.0 → 1.7.0, escrito junto com a implementação (change
`cadastrar-templates-de-montagem` do `fast-casehub`), nos dois idiomas:

- **`api/templates`**, página nova no nav ("Templates de montagem" /
  "Render templates"): os dois tipos (`request`, `view`), `inputs` para o
  front, as duas prévias, as leituras montadas (`render_template`) e o uso
  em assinatura (`request` com conexão, `view` no webhook clássico).
- **`api/webhooks`** (campo `template` e a seção "Entregar uma visão do
  registro"), **`api/entregas`** (dica do template `request`),
  **`api/endpoints`** (`render_template` na listagem e na consulta de um
  caso, e a linha da família de rotas), **`api/erros`** (os quatro
  códigos `render_template_*`/`invalid_render_template*`).
- **SDK**: `sdk/cliente` (seção e métodos), `sdk/assincrono` e `sdk/cli`.
- `mudancas` (seção da 0.10.0 em quatro abas, versões atuais 0.10.0),
  selos e aviso da capa, `instalacao`.

Conferido: `--strict` verde (o `mkdocs.yml` valida âncoras), estrutura
pt/en idêntica nos 20 pares — a comparação foi um script no scratchpad
(títulos, admonições, abas, linhas de tabela e cercas por par) —, e
captura do Edge headless de `api/templates` (pt e en) e `mudancas`. **Não
há Chrome nesta máquina**: o headless que funciona é o
`C:/Program Files (x86)/Microsoft/Edge/Application/msedge.exe`, contra um
`python -m http.server` servindo `site/`.

### Merge, totais e schemas do registro — API 0.9.0 e SDK 0.9.0 (2026-11-02)

`VERSION` 1.5.0 → 1.6.0, escrito junto com a implementação (change
`adicionar-merge-schemas-e-totais` do `fast-casehub`), nos dois idiomas:

- **`api/endpoints`**: o merge do `source_record` (`on_conflict` no
  `PUT` e `merge` no lote, a regra da fusão, atomicidade, teto do
  fundido) e a rota `GET /v1/cases/totals`, com linhas novas na tabela
  de rotas.
- **`api/schemas`**, página nova no nav ("Schemas do registro" /
  "Record schemas"): o subconjunto de JSON Schema aceito, a lista plana
  `fields` para o front, a conferência que só alerta (`schema_check`),
  a inferência, a validação avulsa e o alerta de troca incompatível.
- **`api/erros`**: `source_schema_not_found`, `invalid_source_schema` e
  `invalid_source_schema_name`.
- **SDK**: `sdk/cliente` (merge, `count_cases`, os seis métodos de
  schema), `sdk/assincrono` e `sdk/cli` (comandos novos e exemplos), e
  a nota de que a CLI pergunta a `base_url` sem `--base-url` — sem
  terminal ela para em `Aborted.` (achado no teste de fumaça).
- `mudancas` (seção da 0.9.0 em quatro abas, versões atuais 0.9.0),
  selos e aviso da capa, `instalacao` e `arquitetura`.

Conferido: `--strict` verde, estrutura pt/en idêntica nos 19 pares, e
captura do Chrome headless de `api/schemas`, `api/endpoints`,
`mudancas` e `sdk/cli`. Para o trecho do meio de uma página, também
funciona janela alta (`--window-size=1280,3400`) e recorte com Pillow,
que a venv do `param-manager` tem — a âncora não rola no headless, e a
imagem sai do topo.

### Anexos, observabilidade e SDK 0.8.1 — API 0.8.0 (2026-10-28)

`VERSION` 1.4.0 → 1.5.0. Os anexos e a sentinela tinham entrado antes
(`4a9dd45`); este corte completou a 0.8.0 com o que tinha ficado de
fora, nos dois idiomas:

- **`operacao/observabilidade`**: a convenção HTTP estável (nomes e
  rótulos novos, rollback por `OTEL_SEMCONV_STABILITY_OPT_IN`), as
  métricas `casehub.api.errors`, `casehub.auth.failures` e
  `casehub.retention.skipped`, a seção "Quando algo é recusado" com a
  tabela fechada de etapa × motivo, logs no stdout
  (`CASEHUB_LOG_CONSOLE`), os campos `otel*` que saíram e o trace do
  expurgo.
- **Afirmação que a 0.8.0 tornou falsa, corrigida em dois lugares**:
  "ParamManager fora → tudo cai no default de 90 dias", em
  `observabilidade` ("O que observar") e no diagrama de `arquitetura`.
  Com a sentinela, ParamManager fora **para** o expurgo. Ao realinhar
  com uma versão nova, procure as frases que ela desmente, não só as
  que ela acrescenta.
- **`instalacao`**: `CASEHUB_MAX_SOURCE_RECORD_BYTES` em 10 MB (a tabela
  dizia 256 KB), `CASEHUB_MAX_LIST_SOURCE_BYTES` e `CASEHUB_LOG_CONSOLE`.
- **SDK 0.8.1**: anexos em `sdk/cliente`, `sdk/cli` e `sdk/assincrono`,
  a sexta exceção (`AttachmentChecksumError`), `render_with` agora
  declarado, e a **0.8.0 do SDK em "Versões a evitar"** (segmento `..`
  ia para a rota do caso; download sem `ETag` passava sem conferência).
- `mudancas`: a seção da 0.8.0 virou cinco abas, no formato das outras.

Conferido: estrutura pt/en idêntica nos 9 pares, `--strict` verde, as
14 âncoras novas existindo no HTML, nenhum markdown cru no `<article>`,
e captura do Chrome headless de `mudancas` (pt) e `observabilidade`
(en).

### Motor único e condições unificadas — API 0.7.0 (2026-10-01)

**Promovido e publicado** no mesmo dia, depois de a 0.7.0 ser cortada
no `fast-casehub` (tag `v0.7.0`). O texto tinha sido escrito antes do
corte, com o número 0.7.0 **suposto**; o corte confirmou a suposição, e
os quatro "desde a API 0.7.0" ficaram certos sem edição. `VERSION`
1.3.0 → 1.4.0, e `fast-casehub/mkdocs/sincronizar.sh` rodado depois da
promoção (origem `docs-casehub@93a10f7`).

O que entrou, nos dois idiomas:

- **`api/entregas`**: `$first` com `$when`/`$then`, `$null_as_absent`,
  `$alert` com os avisos agregados por rótulo, a nota de "mesmo motor,
  dois perfis" (`$secret` só na conexão) e os avisos no `/preview`.
- **`api/endpoints`**: os seis operadores novos (`present`, `blank`,
  `matches`, `not_matches`, `in`, `not_in`), o subconjunto portável de
  regex **e o que ele recusa**, `conditions` com grupos `any`/`all`, e
  `render_with`.
- **`api/webhooks`**: os mesmos operadores e grupos em
  `source_conditions`, e `once_per_case`.

Entrou junto, no corte: a seção da 0.7.0 em `mudancas.md` (pt+en), com
as duas recusas novas no cadastro que valem para especificação já
gravada e a nota do `pydantic>=2.12` para quem instala; e a precisão
do `$alert`, que só dispara quando o campo fica mesmo sem valor.

A conferência do render foi feita com o Chrome headless, e vale a
receita: **ele não captura nada depois de um scroll programático nem de
âncora** — a imagem sai em branco. O que funciona é montar uma página
temporária com só o trecho novo no topo (o `<head>` original mais a
fatia do `<article>` dentro de `md-typeset`), capturar e apagar. A
comparação estrutural pt/en (contagem de `##`, `###`, admoestações,
tabelas e fences) bateu nas três páginas.

### Conferir o render, não só o build

`mkdocs build --strict` fica verde com a página quebrada. Sem extensão de
navegador, use o Chrome em linha de comando:

    chrome --headless=new --disable-gpu --hide-scrollbars \
      --window-size=1300,860 --virtual-time-budget=7000 \
      --screenshot=tela.png http://127.0.0.1:8012/

`--dump-dom` com as mesmas flags devolve o DOM já mexido pelo JavaScript.
`--virtual-time-budget` adianta os temporizadores, então o instante capturado
não é tempo de relógio. E **no Windows a janela não desce abaixo de ~489 px de
viewport**: pedir menos devolve um PNG cortado de uma página que não
transbordou.

O `NO_MKDOCS_2_WARNING=true` silencia o aviso do tema; o CI o define em
`variables`.
