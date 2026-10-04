# Provider: `commandcode`

Connects the **commandcode.ai** coding plan. The upstream speaks a proprietary
`/alpha/generate` envelope plus device-fingerprint and lifecycle pre-requests.
The provider normalizes any client request to Chat, assembles the CC envelope,
and projects the CC NDJSON event stream back to Chat or Responses.

## Config example

```yaml
providers:
  - name: commandcode
    type: commandcode
    api_key_env: COMMANDCODE_API_KEY
    discover: true
#   base_url: https://api.commandcode.ai   # default
#   timeout_sec: 300
#   options:
#     device_project_dir: 'C:\Users\dev\projects\app'
#     fingerprint_salt: ''
#     cli_mode: agent
#     cli_session_mode: interactive
#     zdr: false
#     empty_system_placeholder: true
#     stream_idle_ms: 30000
#     nonstream_idle_ms: 90000
#     upstream_retry_max: 2
#     upstream_retry_base_ms: 400

models:
  - name: deepseek/deepseek-v4-flash
    provider: commandcode
    upstream_model: deepseek/deepseek-v4-flash
```

The upstream key is a `user_*` token.

## Fields

| Key | Type | Description |
| --- | --- | --- |
| `name` | string | Provider id |
| `type` | string | `commandcode` |
| `base_url` | string | Default `https://api.commandcode.ai` |
| `api_key` / `api_key_env` | string | `user_*` token |
| `timeout_sec` | int | Request timeout (default 600) |
| `discover` | bool | Live `/provider/v1/models` discovery |

## `options`

| Key | Default | Description |
| --- | --- | --- |
| `device_project_dir` | `C:\Users\dev\projects\app` | Fake project dir sent in the envelope (also the source of `x-project-slug`) |
| `fingerprint_salt` | empty | Changes the derived device fingerprint per key |
| `cli_mode` | `agent` | Envelope `mode` |
| `cli_session_mode` | `interactive` | Lifecycle event mode |
| `zdr` | `false` | Send `x-cmd-zdr: 1` |
| `empty_system_placeholder` | `true` | Send a single-space system block when the client has no system prompt. Bypasses the upstream's ~7.5k-token default prompt (verified: prompt tokens 7597 → 37). |
| `stream_idle_ms` | `30000` | Streaming read-idle watchdog. Counts only gaps between reads; on timeout it returns an error instead of retrying. |
| `nonstream_idle_ms` | `90000` | Same watchdog for non-streaming requests. |
| `upstream_retry_max` | `2` | Retries for upstream transport drops / empty streams **before** the first downstream event. `0` disables. |
| `upstream_retry_base_ms` | `400` | Backoff base; delay = base × attempt. |

## Model naming

Upstream model ids can contain a slash (e.g. `deepseek/deepseek-v4-flash`).
Declare them explicitly, or enable `discover: true` and use the discovered
catalog.

## Notes

- A per-API-key session id (12h + 1h jitter) is stored and sent as
  `config.threadId` / `x-session-id`; client `x-session-id` /
  `x-claude-code-session-id` headers override it.
- Only Chat Completions and Responses clients are accepted downstream.
- Tool name aliases, reasoning history replay and image parts are normalized to
  the CC wire format.

Source: [`internal/codingplan/commandcode`](https://github.com/lin-calvin/lmgateway/tree/main/internal/codingplan/commandcode)
