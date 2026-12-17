# Instalação

## SDK `casehub`

O que uma automação precisa. Traz o cliente síncrono, o assíncrono e a
CLI.

<div class="pm-terminal" data-pm-terminal data-pm-command="pip install casehub">
<div class="termynal" data-termynal data-ty-startDelay="500" data-ty-typeDelay="45" data-ty-lineDelay="800">
<span data-ty="input">pip install casehub</span>
<span data-ty="progress"></span>
<span data-ty>Successfully installed casehub</span>
</div>
</div>

Requer **Python 3.11+**. As dependências de runtime são `httpx`,
`typer`, `toml` e `rich`.

!!! warning "Fixe a versão"
    A versão atual do SDK é a **0.13.1**, e a da API é a **0.15.0**.
    Prefira `pip install "casehub==0.13.1"` a instalar sem piso, para que
    um ambiente não acorde numa versão incompatível.

    Duas versões a evitar. A **0.8.0** tem dois defeitos nos anexos de
    caso: um nome `.` ou `..` levava a requisição a outro recurso, e um
    download sem `ETag` voltava sem conferência. A **0.7.0** saiu com
    `casehub.__version__` parado em `'0.6.1'`. As versões seguintes de
    cada uma corrigem.

    O que cada versão mudou para quem consome está em
    [O que mudou](mudancas.md).

!!! info "PyPI"
    Desde a 0.13.1 o pacote está no [PyPI](https://pypi.org/project/casehub/),
    sob a licença MIT, e o `pip` o encontra sem configuração de índice.
    As versões anteriores continuam só no registry interno: quem fixa uma
    delas ainda precisa do `PIP_INDEX_URL` / `pip.conf` apontando para lá.

### Verificando a instalação

<div class="pm-terminal" data-pm-terminal data-pm-command="casehub --help">
<div class="termynal" data-termynal data-ty-startDelay="500" data-ty-typeDelay="45" data-ty-lineDelay="800">
<span data-ty="input">casehub --help</span>
<span data-ty>Usage: casehub [OPTIONS] COMMAND [ARGS]...</span>
<span data-ty>  configure, health, readiness, list-cases, get-case,</span>
<span data-ty>  upsert-case, patch-case-status, upsert-cases-batch</span>
</div>
</div>

---

## API `fast-casehub`

Só quem opera o serviço precisa disto. Quem apenas consome a API
precisa do SDK acima e de um endereço.

### Com Docker (recomendado)

Sobe API, Postgres e Keycloak juntos.

<div class="pm-terminal" data-pm-terminal data-pm-command="docker compose --profile uat up -d">
<div class="termynal" data-termynal data-ty-startDelay="500" data-ty-typeDelay="45" data-ty-lineDelay="800">
<span data-ty="input">cp .env.example .env</span>
<span data-ty="input">docker compose --profile uat up -d</span>
<span data-ty="progress"></span>
<span data-ty>✔ Container postgres_casehub  Healthy</span>
<span data-ty>✔ Container keycloak          Healthy</span>
<span data-ty>✔ Container casehub_api_uat   Started</span>
</div>
</div>

O `.env` precisa existir antes: o compose lê dele via `env_file`, e sem
ele os valores caem em defaults de desenvolvimento.

### Direto, para desenvolvimento

<div class="pm-terminal" data-pm-terminal data-pm-command="python -m casehub_api --storage memory">
<div class="termynal" data-termynal data-ty-startDelay="500" data-ty-typeDelay="45" data-ty-lineDelay="800">
<span data-ty="input">pip install -e ".[dev]"</span>
<span data-ty="progress"></span>
<span data-ty="input">python -m casehub_api --storage memory</span>
<span data-ty>INFO:     Uvicorn running on http://127.0.0.1:8080</span>
</div>
</div>

`--storage memory` sobe sem Postgres — o mock in-memory implementa o
mesmo contrato e serve para desenvolver contra a API sem infraestrutura.

!!! warning "`--storage memory` não persiste nada"
    Ao reiniciar o processo, todos os casos somem. É para desenvolvimento
    e teste, nunca para um ambiente compartilhado.

---

## Variáveis de ambiente

### Do SDK

| Variável | Para quê |
|---|---|
| `CASEHUB_BASE_URL` | Endereço da API. |
| `CASEHUB_CLIENT_ID` / `CASEHUB_CLIENT_SECRET` / `CASEHUB_TOKEN_URL` | Credenciais OIDC. **Os três juntos, ou nenhum.** |

### Da API

| Variável | Default | Para quê |
|---|---|---|
| `CASEHUB_STORAGE` | `memory` | `memory` ou `postgres`. |
| `CASEHUB_AUTH_MODE` | `oidc` | Único valor aceito; qualquer outro derruba a subida. Ver [Autenticação](api/autenticacao.md). |
| `CASEHUB_OIDC_ISSUER` | — | Obrigatória: sem ela o serviço não sobe. |
| `CASEHUB_OIDC_JWKS_URL` | — | Obrigatória: sem ela o serviço não sobe. |
| `CASEHUB_OIDC_AUDIENCE` | vazio | Vazio = não valida `aud`. Ver o aviso em [Autenticação](api/autenticacao.md). |
| `CASEHUB_DB` | — | URL completa do Postgres. Tem precedência sobre `CASEHUB_DB_*`. |
| `CASEHUB_MAX_BATCH_ITEMS` | `1000` | Teto de itens por lote. |
| `CASEHUB_MAX_SOURCE_RECORD_BYTES` | `10485760` | Teto por `source_record`, medido pelo JSON em UTF-8 (10 MB; era 256 KB até a API 0.7.x). |
| `CASEHUB_MAX_LIST_SOURCE_BYTES` | `104857600` | Orçamento de bytes de `source_record` por página da listagem, com `include=source_record` ou `render_with` (100 MB). |
| `CASEHUB_MAX_SOURCE_FILTERS` | `20` | Teto de filtros sobre `source_record` por consulta — e por assinatura de webhook. |
| `CASEHUB_RETENTION_ENABLED` | `true` | Liga o job de expurgo. |
| `CASEHUB_WEBHOOK_ENABLED` | `true` | Liga o despachante de webhooks. As demais `CASEHUB_WEBHOOK_*` estão em [Webhooks](api/webhooks.md#operacao). |
| `CASEHUB_DELIVERY_INTERNAL_DESTINATIONS` | vazio | Destinos da rede interna liberados para conexões de destino, por faixa e por automação. Vazio = nenhum. Desde a API 0.11.0; ver [Entregas para outras APIs](api/entregas.md#base_url-exige-tls-e-destino-externo). |
| `CASEHUB_LOG_CONSOLE` | `true` | Escreve os logs também no stdout do processo, além do OTLP. Ver [Observabilidade](operacao/observabilidade.md#correlacao). |
| `CASEHUB_NGINX_MAX_BODY` | `300m` | Corpo máximo aceito pelo proxy reverso. |
| `CASEHUB_HOST` | `127.0.0.1` | Interface em que o Uvicorn escuta. |
| `CASEHUB_PORT` | `8080` | Porta do serviço. |
| `CASEHUB_OIDC_LEEWAY_SECONDS` | `10` | Tolerância de relógio ao validar o token. |
| `CASEHUB_OIDC_JWKS_CACHE_TTL_SECONDS` | `300` | Tempo de cache do JWKS. |

!!! tip "As duas últimas explicam 401 que parece sem causa"
    `LEEWAY_SECONDS` é a folga de relógio aceita entre o emissor e o
    serviço: um 401 intermitente em máquina com relógio à deriva
    costuma ser skew maior que esse valor, não token inválido.

    `JWKS_CACHE_TTL_SECONDS` é o atraso máximo entre rotacionar a chave
    no Keycloak e ela passar a valer aqui — durante essa janela, tokens
    assinados com a chave nova são recusados.

!!! danger "Configuração incompleta derruba o processo, de propósito"
    Sem `issuer`/`jwks_url`, o serviço **recusa subir**. É deliberado: é
    muito mais barato falhar no deploy do que descobrir por um 401
    inexplicável em produção — ou, pior, subir aceitando qualquer
    requisição.

### Comandos avulsos da API

Além do servidor, o pacote instala dois comandos que disparam uma
passada única dos jobs que já rodam agendados dentro do processo. São
complementares ao scheduler, não substitutos — úteis logo após um
deploy, ou depois de reativar uma assinatura, sem esperar o ciclo.

| Comando | O que faz |
|---|---|
| `casehub-retention` | Uma passada do expurgo. Ver [Retenção](api/retencao.md). |
| `casehub-webhook` | Uma passada de descoberta e entrega. Ver [Webhooks](api/webhooks.md). |

### Do banco

Só valem com `CASEHUB_STORAGE=postgres`. `CASEHUB_DB` (a URL completa,
na tabela acima) **tem precedência sobre todas elas** — quando ela está
preenchida, as demais são ignoradas.

| Variável | Default | Para quê |
|---|---|---|
| `CASEHUB_DB_HOST` | vazio | Host do Postgres. |
| `CASEHUB_DB_PORT` | `5432` | Porta. |
| `CASEHUB_DB_NAME` | vazio | Nome do banco. |
| `CASEHUB_DB_USER` | vazio | Usuário. |
| `CASEHUB_DB_PASSWORD` | vazio | Senha. |
| `CASEHUB_DB_DRIVER` | `postgresql+psycopg` | Driver SQLAlchemy. |
| `CASEHUB_DB_POOL_SIZE` | `5` | Conexões mantidas abertas no pool. |
| `CASEHUB_DB_MAX_OVERFLOW` | `10` | Conexões extras além do pool sob pico. |
| `CASEHUB_DB_POOL_TIMEOUT` | `30` | Segundos esperando uma conexão livre. |
| `CASEHUB_DB_POOL_RECYCLE` | `1800` | Segundos até reciclar uma conexão ociosa. |
| `CASEHUB_DB_CONNECT_TIMEOUT` | `10` | Segundos para estabelecer a conexão. |
| `CASEHUB_DB_ECHO` | `false` | Loga o SQL emitido. |

!!! danger "`CASEHUB_DB_ECHO` vaza `source_record` para o stdout"
    O echo do SQLAlchemy imprime a query **com os parâmetros**, e isso
    inclui o conteúdo de `source_record`. Serve para depuração local e
    **não deve ser ligado em ambiente compartilhado** — ver
    [Observabilidade](operacao/observabilidade.md).
