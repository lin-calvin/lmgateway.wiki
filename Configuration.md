# Configuration

lmgateway reads a YAML **baseline** at startup and reconciles it into the store.
The database holds only overrides and database-only entities, so editing the YAML
never silently overwrites them.

## Precedence and lifecycle

```text
DB-only entity      (source = db)
DB override         (source = db_override)   ← wins over the YAML baseline
YAML baseline       (source = yaml)
```

- On startup the baseline is seeded/reconciled; matching DB overrides are kept.
- Writes through the management API are validated first. An invalid write is
  rejected and **the previous config keeps running**; a valid write triggers a
  hot reload (no restart).
- `POST /api/{provider,model}/reset/{name}` and
  `POST /api/config/rules/reset/{id}` drop a DB override so the YAML baseline
  becomes effective again.
- Updates support optimistic locking with `If-Match: <version>`; a mismatch
  returns `409 Conflict`.

## File skeleton

```yaml
server:
  addr: ":8080"
  master_key: "sk-local"

providers: [...]
models: [...]
pools: [...]
keys: [...]
rules: [...]
spend: {...}
logprobs: {...}
```

## `server`

| Key | Type | Default | Description |
| --- | --- | --- | --- |
| `addr` | string | `:8080` | Listen address (overridden by `--addr`) |
| `master_key` | string | — | API key clients must present. Empty = auth disabled. Takes precedence over `LMGATEWAY_API_KEY`. |

## `providers`

A provider is a pure endpoint connector; it owns authentication, the upstream
endpoint and protocol translation. Models reference providers by `name`.

Common fields:

| Key | Type | Description |
| --- | --- | --- |
| `name` | string | Provider id referenced by models and rules |
| `type` | string | `openai`, `openai_response`, `chatgpt_codex`, `commandcode` |
| `base_url` | string | Upstream base URL |
| `api_key` | string | Inline key (prefer `api_key_env`) |
| `api_key_env` | string | Environment variable holding the key |
| `timeout_sec` | int | Upstream request timeout |
| `discover` | bool | Enable live `/models` discovery (`openai` only); default `false` |
| `options` | map | Provider-specific options (below) |
| `originator` | string | `chatgpt_codex` only |
| `forward_client_metadata` | bool | `chatgpt_codex` only |

`discover: true` on an `openai` provider pulls the live `/models` list, adds the
models to `/v1/models`, and creates a `[provider]/model` prefix route. Explicitly
configured models always win over same-named discovered models.

Per-type pages:

- [[Provider-openai]]
- [[Provider-openai-response]]
- [[Provider-chatgpt-codex]]
- [[Provider-commandcode]]

## `models`

```yaml
models:
  - name: deepseek-v4-flash       # id clients send
    provider: deepseek
    upstream_model: deepseek-chat # id sent upstream (default = name)
    default: false                # fallback when the request omits model
    extra_body: {}                # hard extra fields merged into the upstream body
    default_extra_body: {}        # soft fields, only when the client omitted them
    input_per_mtok: 0.14
    output_per_mtok: 0.28
```

Precedence of rewritten fields (low → high):

```text
client request
  → rule.default          (only when missing)
  → rule.set              (hard override)
  → protocol conversion
  → model.default_extra_body
  → model.extra_body
  → provider protocol-forced fields
```

## `pools`

A pool maps a logical model alias to an ordered list of backend model ids and
rotates only when the active backend returns a rate limit. Selection is
**sticky** — no round-robin — so upstream prefix/KV cache is preserved.

```yaml
pools:
  - model: deepseek-v4.1
    backend: [aaa/deepseek-v4.1, bbb/deepseek-v4.1, deepseek-v4.1]
    cooldown_sec: 60            # fallback when no retry-after is sent
    on_all_limited: fail        # fail | force-least-recent
    policy: speed_first         # speed_first (default) | price_first
    reselect_ttft_ms: 5000      # switch when active probe ttft exceeds this
    probe_interval_min: 30      # synthetic probe cadence
    fallback: deepseek-v4.1-lite  # last-resort target (pool or model); never probed
```

| Key | Description |
| --- | --- |
| `model` | Alias clients call; must not collide with a `models:` name |
| `backend` | Ordered backend model ids, resolved by normal routing (explicit model or `provider/model` prefix) |
| `cooldown_sec` | Cooldown applied to a member when the upstream sends no `retry-after` |
| `on_all_limited` | `fail` returns 429; `force-least-recent` keeps serving the member whose cooldown expires soonest |
| `policy` | Sort key order: `speed_first` (probe ttft, then price) or `price_first` (price, then ttft). Subscription plans have no `*_per_mtok` → price 0 |
| `reselect_ttft_ms` | Absolute trigger: switch the active backend when its probe ttft exceeds this |
| `probe_interval_min` | Cadence of synthetic streaming probes per backend; measurement rides the spend tracker (TTFT) |
| `fallback` | Last-resort routing target (another pool name or a plain model id), used only when all backends are unavailable. Never probed |

### Backend health

Each backend has a 4-state health. The probe is the health oracle: a **failure**
cools or deadens the backend, a **success** revives it.

| State | Meaning | Recovers when |
| --- | --- | --- |
| `normal` | reachable, ttft ≤ `reselect_ttft_ms` | — |
| `slow` | reachable, ttft > `reselect_ttft_ms` | probe/real success drops ttft |
| `ratelimit` | transient 429/503 | cooldown expiry or a success |
| `dead` | network/5xx/auth error, or out of balance (quota) | probe success only |

Balance/quota errors (HTTP 402, or body codes like `insufficient_quota` /
`insufficient_balance`) classify as `dead` and are returned to clients as `402`.
`pool status` shows each backend's `health`, `ttft_ms`, `cost`, `reason` and
`until_sec`.

Per-model `probe_max_tokens` overrides probe output length (default 1024); the
probe prompt embeds a fresh timestamp so every probe is a cache miss (cold,
comparable TTFT).

Behavior: a pool compiles to a managed alias rule (there is no dedicated
data-path handler). A passive reporter feeds the control-plane controller, which
ranks the eligible backends and recompiles routing in memory — no config writes.
When every backend is ineligible the alias points at `fallback`. Manage pools
with the entity API (`/api/pool/...`).

## `keys`

A key authenticates a data-plane caller. Only the hash is stored; the plaintext
is returned exactly once by `lmgcli key create` / `POST /api/action/key/create`.

```yaml
keys:
  - id: ci
    key_hash: "<sha256 of the key>"
    groups: [eng]
    status: active          # active (default) | disabled
    # expires_at: 2026-12-31T00:00:00Z
```

Each key is also implicitly a member of a **namesake group** (its own id), so a
resource can grant to one key with `allowed_groups: [ci]`.

## Access control (public namespace)

Authorization happens **once**, against the set of names a client may call — the
*public namespace*. Each public name carries `allowed_groups`/`denied_groups`
(deny wins; empty `allowed_groups` = any authenticated caller). The routing graph
(pool backends, alias targets, provider bindings) is **internal and ACL-free**.

Public names: models (default), pool aliases, alias rules, and `[provider]/model`
prefixes (providers public by default). `public: false` on a model makes it an
**internal routing target** (e.g. a pool backend) that clients cannot address.

```yaml
models:
  - { name: gpt-5, provider: openai, allowed_groups: [eng] }
  - { name: openai/gpt-5.6, provider: openai, upstream_model: gpt-5.6, public: false }
pools:
  - { model: smart, backend: [openai/gpt-5.6], allowed_groups: [eng] }
rules:
  - id: alias-agent
    from: http
    match: [{field: model, op: eq, value: agent}]
    set: {model: gpt-5}
    to: http
    allowed_groups: [ops]
keys:
  - { id: ci, key_hash: "<sha256>", groups: [eng] }
```

Root (master key) passes everything. A name present in routing but not in the
public namespace returns `403` (`error_kind=policy`); an unknown name returns
`404`. `/v1/models` lists the public names the caller may use. Rate limiting /
quotas are not part of this version.

## `rules`

Rules are compiled into dispatcher edges. A rule matches on a packet, optionally
rewrites it, then routes to an `action` or `to`.

```yaml
rules:
  - id: alias-agent
    from: http
    match:
      - { field: model, op: eq, value: agent }
    set: { model: deepseek-v4-flash }
    # action: provider name, builtin handler, or empty for a pure transform
    to: http
```

| Field | Description |
| --- | --- |
| `id` | Stable id used by the management API |
| `from` | Source/location (`http`, a provider name, `response`, `usage`, …) |
| `match` | List of conditions (all must match) |
| `set` | Hard rewrite, applied before the action |
| `default` | Soft rewrite, only when the field is missing/null/empty |
| `action` | Handler/provider to run; empty for a pure transform |
| `to` | Next location; defaults to `action` |

Match fields: `type`, `model`, `stream`, `metadata.*`, `raw.*`, `provider`,
`error`, `error_kind`.

Match operators: `eq`, `neq`, `in`, `prefix`, `regex`, `exists`, `empty`.

- `set` wins over any client-supplied value; `default` yields to it.
- When several rules match, `default` is first-come-first-served in declaration
  order.
- A rule with `set` + `to` (no `action`) is a pure transform.

## `spend`

```yaml
spend:
  raw_retention_days: 7
  rollup_dimensions: [provider, model, stream]
  timezone: Asia/Shanghai
```

Raw spend rows older than `raw_retention_days` are rolled up by
`rollup_dimensions` (a watermark prevents double counting). Timezone controls
day bucketing.

## `logprobs`

Passive webhook export. The gateway never adds or modifies the client's
`logprobs`/`top_logprobs`; only when the upstream actually returns logprobs are
they POSTed asynchronously with the response content, reasoning, tool calls and
usage. Delivery failures are dropped and never affect the client response.

```yaml
logprobs:
  webhook_url: http://collector.example:8080/logprobs
  timeout_sec: 10
```

## Environment and flags

| Flag | Environment | Default |
| --- | --- | --- |
| `--config` | `LMGATEWAY_CONFIG` | `config/lmgateway.yaml` |
| `--db` | `LMGATEWAY_DB_DSN` | `sqlite://data/gateway.db` |
| `--addr` | — | `server.addr`, else `:8080` |

Other environment variables: `LMGATEWAY_API_KEY` (auth fallback when
`server.master_key` is empty), `LMGATEWAY_CORS_ORIGINS` (comma-separated browser
origin allow-list).

## Managing configuration over HTTP

Everything in the YAML can also be managed at runtime (validated, hot-reloaded,
with version/`If-Match` and reset). See the
[API archive](https://github.com/lin-calvin/lmgateway/blob/main/docs/API.md):

```text
/api/provider/...
/api/model/...
/api/config/rules/...
/api/config/settings/...   (server, spend, logprobs)
```

`lmgcli` wraps these endpoints:

```bash
lmgcli provider list
lmgcli model get deepseek-v4-flash
lmgcli rule patch alias-agent --file patch.yaml
lmgcli setting get spend
lmgcli config reload
```

Pools have config CRUD plus runtime operations:

```text
lmgcli pool list
lmgcli pool set deepseek-v4.1 --json '{"model":"deepseek-v4.1","backend":["aaa/x","bbb/x"],"cooldown_sec":60}'
lmgcli pool status deepseek-v4.1
lmgcli pool rotate deepseek-v4.1
lmgcli pool clear deepseek-v4.1
lmgcli pool recover deepseek-v4.1 aaa/deepseek-v4.1   # reset one backend to normal
```

Aliases (rules with the `alias-<name>` convention) get a positional command:

```text
lmgcli alias list
lmgcli alias set agent model gpt-5.6-luna-fast
lmgcli alias set agent-max model gpt-5.6-luna-fast effort max summary concise
lmgcli alias unset agent-max summary
lmgcli alias reset agent-max
lmgcli alias delete agent-max
```

`model` writes the hard `set.model`; `effort`, `summary`, `temperature`,
`top_p`, `max_tokens` (or any dotted request path) write soft `default` values.
`alias set` merges with the existing rule, so changing one default keeps the
others.

Shell completion for bash and zsh:

```bash
source <(lmgcli completion bash)
lmgcli completion zsh > "${fpath[1]}/_lmgcli"
```

It completes commands, flags, live names (providers, models, settings, rules,
aliases) and alias keys; model values merge `/api/model/list` with discovered
models from `/v1/models`.
