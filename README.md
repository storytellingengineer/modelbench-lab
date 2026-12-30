# ModelBench Lab

A standalone, provider-agnostic LLM benchmarking workbench. This repository is intentionally separate from AI Eval Platform.

## Current MVP

- Local-first app; no Replit, cloud account, or paid builder required.
- Demo mode with clearly labelled synthetic outputs.
- Benchmark categories: coding, research, reasoning, summarization, extraction, structured output, instruction following, RAG/document QA, tool calling/agents, safety, multimodal.
- Select a provider and model ID; custom model IDs are supported.
- Server-side provider calls for OpenAI-compatible APIs, Anthropic, Gemini, and local Ollama (OpenAI-compatible endpoint).
- API keys are supplied per run and held in process memory only for that request; they are not stored in the browser's local storage, files, or database.
- Case-level results, deterministic exact-match / contains / JSON validity checks, latency, token counts when returned, and CSV export.

## Run locally

Requires Python 3.11+ (tested with Python 3.13). No third-party Python packages are needed.

```bash
python -m app.server
```

Open http://127.0.0.1:8000.

Run tests:

```bash
python -m unittest discover -s tests -v
```

## Real provider runs

Choose the provider, enter a model ID, and provide an API key in the run panel. Keys are sent to the local backend for that request only. Do not expose the server to an untrusted network. Provider/model availability and pricing change; this MVP does not claim that its starter list is exhaustive or live-discovered. Add adapters or model discovery endpoints as needed.

Supported adapters:

- OpenAI-compatible: OpenAI, OpenRouter, Groq, Together, Fireworks and compatible endpoints (configure base URL).
- Anthropic Messages API.
- Google Gemini generateContent API.
- Ollama local OpenAI-compatible endpoint at `http://127.0.0.1:11434/v1` by default.

## Metric notes

- Exact match and contains checks are deterministic and intentionally simple.
- JSON validity checks syntax only, not semantic correctness or schema conformance.
- Latency is measured end-to-end by this local server.
- Token counts are provider-reported where available; missing values remain unavailable.
- Cost is not estimated in this MVP because model pricing changes and must be maintained with dated source data. Unknown is better than fabricated.
- Demo outputs are synthetic and must never be presented as actual model benchmark results.

## Security and limitations

- This is a local development MVP, not a production multi-user service.
- No authentication, database, team sharing, multimodal execution, isolated code execution, or LLM-as-a-judge in this initial build.
- Never run generated code directly on the host. Coding tasks are prompt/response evaluations only.
- Do not enter confidential data into third-party model APIs unless authorised.
