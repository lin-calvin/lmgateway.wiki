# Provider: `chatgpt_codex`

Uses a **ChatGPT subscription** through the Codex backend
(`https://chatgpt.com/backend-api/codex`). Authentication is a device OAuth
flow, not an API key.

## 1. Log in

Start the device flow at the built-in UI:

```text
http://<gateway>/ui/codex/
```

or via the management API:

```text
POST /api/action/codex/login/device/start
POST /api/action/codex/login/device/poll
GET  /api/action/codex/status
POST /api/action/codex/logout
```

Tokens are stored in the gateway store under `auth/chatgpt_codex` and refreshed
automatically.

## 2. Config example

```yaml
providers:
  - name: chatgpt_codex
    type: chatgpt_codex
#   base_url: https://chatgpt.com/backend-api/codex   # default
#   originator: opencode
#   forward_client_metadata: true
#   discover: true
#   timeout_sec: 300

models:
  - name: gpt-5.6-luna
    provider: chatgpt_codex
    upstream_model: gpt-5.6-luna
```

## Fields

| Key | Type | Description |
| --- | --- | --- |
| `name` | string | Provider id |
| `type` | string | `chatgpt_codex` |
| `base_url` | string | Default `https://chatgpt.com/backend-api/codex` |
| `originator` | string | Value sent as the `originator` header |
| `forward_client_metadata` | bool | Forward client metadata to the upstream |
| `discover` | bool | Enable Codex model discovery |
| `timeout_sec` | int | Request timeout |

## Model naming and reasoning

Codex model ids are bare OpenAI ids (for example `gpt-5.6-luna`). Reasoning is
controlled through request parameters, not the model name — set them on a model
or a rule:

```yaml
models:
  - name: gpt-5.6-luna
    provider: chatgpt_codex
    upstream_model: gpt-5.6-luna

rules:
  - id: agent-max
    from: http
    match: [{ field: model, op: eq, value: agent-max }]
    set: { model: gpt-5.6-luna }
    default: { reasoning.effort: max, reasoning.summary: concise }
```

- `reasoning_effort` → `reasoning.effort`; `reasoning_summary` →
  `reasoning.summary`.
- `max` is a reasoning **effort** level, not a model name.

## Notes

- Only models the ChatGPT account is entitled to are accepted; unsupported ids
  are rejected upstream.
- `discover: true` lists Codex models (and `-fast` tiers) in `/v1/models`.

Source: [`internal/codingplan/codex`](https://github.com/lin-calvin/lmgateway/tree/main/internal/codingplan/codex)
