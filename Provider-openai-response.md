# Provider: `openai_response`

For upstreams that speak the OpenAI **Responses** protocol (`POST /responses`)
natively, instead of Chat Completions. Requests from Chat clients are converted
to Responses; Responses clients are passed through. This preserves reasoning /
chain-of-thought events and tool calls for clients that render them.

## Config example

```yaml
providers:
  - name: openai-responses
    type: openai_response
    base_url: https://api.openai.com/v1
    api_key_env: OPENAI_API_KEY
#   timeout_sec: 300

models:
  - name: gpt-5.6
    provider: openai-responses
    upstream_model: gpt-5.6
```

## Fields

| Key | Type | Description |
| --- | --- | --- |
| `name` | string | Provider id |
| `type` | string | `openai_response` |
| `base_url` | string | Upstream base URL; the gateway appends `/responses` |
| `api_key` / `api_key_env` | string | Inline key or env var name |
| `timeout_sec` | int | Request timeout |

## Notes

- Live `/models` discovery applies to `type: openai`; for `openai_response`
  declare explicit `models:` entries.
- Downstream, both `POST /v1/chat/completions` and `POST /v1/responses` work.

Source: [`internal/codingplan/openai`](https://github.com/lin-calvin/lmgateway/tree/main/internal/codingplan/openai)
