# lmgateway

**A lightweight, highly extensible LLM gateway.**

lmgateway is a single static Go binary that fronts any number of LLM backends and
exposes one OpenAI-compatible API. Requests flow through a small composable
`from → match → action → to` pipeline; each provider owns its own authentication
and protocol translation.

Repository: https://github.com/lin-calvin/lmgateway

## Quick start

```bash
go build -o gateway ./cmd/gateway
./gateway --config config/lmgateway.yaml --db sqlite://data/gateway.db --addr :8080
```

```bash
curl -s http://127.0.0.1:8080/v1/chat/completions \
  -H 'Content-Type: application/json' \
  -d '{"model":"deepseek-v4-flash","messages":[{"role":"user","content":"hello"}]}'
```

See the repository [README](https://github.com/lin-calvin/lmgateway#readme) for
the full build/run guide.

## Endpoints

| Method | Path | Description |
| --- | --- | --- |
| `GET` | `/healthz` | Liveness (public) |
| `GET` | `/v1/models` | Model catalog, `?provider=` filter |
| `POST` | `/v1/chat/completions` | OpenAI Chat Completions |
| `POST` | `/v1/responses` | OpenAI Responses (native) |
| `GET` | `/metrics` | Prometheus metrics (public) |
| `*` | `/api/...` | Management API |
| `GET` | `/ui/` | Admin web console (see [[Web-console]]) |

## Supported backends

| `type` | Backend | Page |
| --- | --- | --- |
| `openai` | Any OpenAI-compatible Chat API | [[Provider-openai]] |
| `openai_response` | OpenAI Responses-protocol upstream | [[Provider-openai-response]] |
| `chatgpt_codex` | ChatGPT subscription | [[Provider-chatgpt-codex]] |
| `commandcode` | commandcode.ai coding plan | [[Provider-commandcode]] |

Global configuration reference: [[Configuration]].

## Documentation

- [[Configuration]] — YAML reference, precedence, environment and flags
- [[Web-console]] — the embedded `/ui/` admin console
- [API archive](https://github.com/lin-calvin/lmgateway/blob/main/docs/API.md) — HTTP endpoints and JSON shapes
- [Dispatcher design](https://github.com/lin-calvin/lmgateway/blob/main/docs/DISPATCHER_FLOW_DESIGN.md) — internals
