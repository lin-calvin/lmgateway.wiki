# Web console

An admin console is embedded in the gateway binary and served at `/ui/` — no
build step and no CDN. It is a thin browser client over the same JSON
management API as [`lmgcli`](https://github.com/lin-calvin/lmgateway#cli), so
the two share one operation vocabulary.

## Layout

- **Left panel** — resource groups: Dashboard; Configuration (Provider, Model,
  Pool, Key, Rule, Alias, Setting); Coding plans (Codex login); Operations
  (Actions, Spend / TS).
- **Middle** — the resource list (the `list` verb) with a filter.
- **Right** — a slide-over drawer opened by clicking a row: detail plus the
  verb buttons, a form editor, and a raw-JSON tab.

## Operations

Every button maps to the same call the CLI makes:

| UI | API |
| --- | --- |
| Edit existing | `PATCH /api/<kind>/patch/<name>` (changed fields only, `If-Match: version`) |
| Create | `PUT /api/<kind>/set/<name>` |
| Reset / Delete | `POST .../reset/<name>`, `DELETE .../delete/<name>` |
| Pool runtime | `/api/pool/{status,rotate,clear,recover}/<model>` |
| Key create | `POST /api/action/key/create` (plaintext returned once) |
| Rules / Aliases | `/api/config/rules/*` (`alias-<name>` convention) |
| Settings | `/api/config/settings/*` |
| Codex | `/api/action/codex/*` |
| Config reload / seed, rollup, flush | `POST /api/action/*` |

Editing an existing resource uses a JSON merge patch of changed fields, so a
masked secret (e.g. a provider `api_key`, shown as `****`) is never clobbered.

## Enumerated pickers

Fields the gateway can enumerate are rendered as pickers rather than free text,
with options loaded from the management API (cached briefly, invalidated on any
write):

- **select** — `provider.type` (fixed set), `model.provider`, `pool.policy`,
  `pool.on_all_limited`, `pool.fallback`, `key.status`.
- **multi-select** — a dropdown + checkbox combobox (filter + add-value) for
  `pool.backend`, `key.groups`, and every `allowed_groups` / `denied_groups`.
  Custom values are shown as removable rows.
- **datalist** — `rule.action`, `rule.to` (suggestions; free text allowed);
  `rule.from` is a select of known positions.

## Pool status

Opening a pool shows its runtime status: summary chips (`active`, `policy`,
`fallback`, `on_all_limited`, `cooldown_sec`, `reselect_ttft_ms`, `downgraded`)
and a per-backend table (`health`, `ttft`, `cost`, `samples`, `cooldown`,
`reason`). It refreshes after Rotate / Clear cooldowns / Recover.

## Auth

The page itself is public. Paste a gateway key into the top bar; it is kept in
`localStorage` under `lmgateway.apiKey` and sent as `Authorization: Bearer` (or
`X-API-Key`, selectable). With no master key and no API keys configured, the
console works without one. Creating the first key turns authentication on; the
console offers to save the new key for you.

The old `/ui/codex/` URL now redirects to `/ui/#codex`.

## Rule graph

The Rules view has a **Table / Graph** toggle. The graph renders the compiled
rule table (`from → action → to`) as a layered directed graph: nodes are
positions/handlers, coloured by role (entry, position, sink/provider,
terminal). Self-loops (pure transform rules such as an alias returning to
`http`) and back edges are drawn as curves. Clicking an edge opens that rule in
the drawer (generated edges open read-only).
