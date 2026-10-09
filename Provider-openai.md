# Provider: `openai`

For any OpenAI-compatible **Chat Completions** endpoint: OpenAI, DeepSeek,
Volcengine, OpenRouter, GLM/ZAI, and many others. The gateway converts each
client request (Chat **or** Responses) to Chat, calls the upstream
`/chat/completions`, and projects the response back to the client's protocol.

## Config example

```yaml
providers:
  - name: deepseek
    type: openai
    base_url: https://api.deepseek.com/v1
    api_key_env: DEEPSEEK_API_KEY
    discover: true
#   timeout_sec: 120
#   options:
#     stream_usage: true      # force stream_options.include_usage (default true)

models:
  - name: deepseek-v4-flash
    provider: deepseek
    upstream_model: deepseek-chat
    input_per_mtok: 0.14
    output_per_mtok: 0.28
```

## Fields

| Key | Type | Description |
| --- | --- | --- |
| `name` | string | Provider id |
| `type` | string | `openai` |
| `base_url` | string | e.g. `https://api.openai.com/v1` |
| `api_key` / `api_key_env` | string | Inline key or env var name |
| `timeout_sec` | int | Request timeout (default 120) |
| `discover` | bool | Enable live `/models` discovery; default `false` |
| `options.stream_usage` | bool | Force `stream_options.include_usage` on streaming requests; default `true`. Set `false` for upstreams that reject it. |

## Discovery and prefix routing

`[provider]/model` prefix routing works for **every** provider: a request for
`deepseek/deepseek-v4-flash` is sent to `deepseek` with the prefix stripped, even
when `discover` is false. With `discover: true` the gateway additionally calls the
upstream `GET /models`, merges the results into `GET /v1/models`, so
clients can address a discovered model as `deepseek/deepseek-v4-flash` without an
explicit `models:` entry. Explicitly configured models take precedence over a
same-named discovered model.
`GET /v1/models?provider=deepseek` lists only that provider's catalog.

## Notes

- Streaming usage is injected by default (`stream_options.include_usage`) so the
  gateway can account for providers like DeepSeek that omit usage otherwise.
- Model aliasing and parameter defaults are done with `rules` or
  `default_extra_body`; see [[Configuration]].

Source: [`internal/codingplan/openai`](https://github.com/lin-calvin/lmgateway/tree/main/internal/codingplan/openai)
