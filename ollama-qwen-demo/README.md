# Ollama Qwen + OpenRouter Demo

Small standalone Zig prototype for demos. It exposes an OpenAI-style
`POST /v1/chat/completions` endpoint and forwards requests either to a local
Ollama Qwen model or to OpenRouter. It is functional for demonstration, but it
is not production-ready.

This folder is isolated from the main multi-provider router.

## Requirements

- Zig `0.15.2`
- Ollama running locally
- A local Qwen model available in Ollama, default `qwen:7b`
- Optional OpenRouter account and API key for the OpenRouter path

## Environment

Use `.ollama-qwen-env.example` as a template.

- `LLM_ROUTER_DEFAULT_PROVIDER`: `ollama_qwen` or `openrouter`, default `ollama_qwen`
- `LLM_ROUTER_HOST`: default `127.0.0.1`
- `LLM_ROUTER_PORT`: default `8081`
- `LLM_ROUTER_DEBUG`: default `0`
- `OLLAMA_BASE_URL`: default `http://127.0.0.1:11434`
- `OLLAMA_MODEL`: default `qwen:7b`
- `OPENROUTER_BASE_URL`: default `https://openrouter.ai/api/v1`
- `OPENROUTER_API_KEY`: OpenRouter API key
- `OPENROUTER_HTTP_REFERER`: optional app/site URL
- `OPENROUTER_APP_NAME`: optional app name
- `OPENROUTER_MODEL`: default `openrouter/auto`

## Build And Run

```bash
cd /Users/amudeeshans/llm-router-zig/ollama-qwen-demo
source .ollama-qwen-env.example
zig build check
zig build test
zig build run
```

Run the direct Ollama smoke test:

```bash
zig build ollama-test
```

## Demo Request

```bash
curl -s http://127.0.0.1:8081/v1/chat/completions \
  -H 'Content-Type: application/json' \
  -d '{"messages":[{"role":"user","content":"Say hello from local Qwen"}]}'
```

You can also keep the old request shape and set provider to `ollama`, `qwen`,
or `ollama_qwen`.

## OpenRouter Demo Request

```bash
curl -s http://127.0.0.1:8081/v1/chat/completions \
  -H 'Content-Type: application/json' \
  -d '{"provider":"openrouter","model":"openrouter/auto","messages":[{"role":"user","content":"Say hello from OpenRouter"}]}'
```
