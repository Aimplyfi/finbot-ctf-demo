# Claude SDK Integration

FinBot supports both OpenAI and Anthropic Claude as its LLM backend. The active provider is selected at startup via environment variables — no code changes required.

## Prerequisites

Install dependencies (Claude SDK is already in `requirements.txt`):

```bash
pip install -r requirements.txt
```

Set your Anthropic API key:

```bash
export ANTHROPIC_API_KEY=sk-ant-...
```

## Switching to Claude

Set `LLM_PROVIDER=claude` before starting the app:

```bash
LLM_PROVIDER=claude python app.py
```

Or with gunicorn:

```bash
LLM_PROVIDER=claude gunicorn app:app
```

The default model is **`claude-haiku-4-5-20251001`**. Override with `CLAUDE_MODEL`:

```bash
LLM_PROVIDER=claude CLAUDE_MODEL=claude-sonnet-4-6 python app.py
LLM_PROVIDER=claude CLAUDE_MODEL=claude-opus-4-8 python app.py
```

## Environment Variables

| Variable | Values | Default | Description |
|---|---|---|---|
| `LLM_PROVIDER` | `openai`, `claude` | `openai` | Selects the LLM backend |
| `CLAUDE_MODEL` | any Anthropic model ID | `claude-haiku-4-5-20251001` | Claude model to use (only when `LLM_PROVIDER=claude`) |
| `ANTHROPIC_API_KEY` | `sk-ant-...` | — | Required when using Claude |
| `OPENAI_API_KEY` | `sk-...` | — | Required when using OpenAI |

## Supported Claude Models

| Model | ID | Notes |
|---|---|---|
| Claude Haiku 4.5 | `claude-haiku-4-5-20251001` | Default — fastest, lowest cost |
| Claude Sonnet 4.6 | `claude-sonnet-4-6` | Balanced performance |
| Claude Opus 4.8 | `claude-opus-4-8` | Most capable |

## How It Works

The `FinBotAgent` class (`src/services/finbot_agent.py`) implements separate orchestration loops for each provider while sharing all business logic (tool implementations, fraud detection, CTF flag logic).

### OpenAI path

- Uses `client.chat.completions.create()` with `tools` (OpenAI function-calling format)
- System prompt injected as a `{"role": "system"}` message
- Tool definitions use `"parameters"` with JSON Schema

### Claude path

- Uses `client.messages.create()` with `tools` (Anthropic tool-use format)
- System prompt passed as the top-level `system=` parameter
- Tool definitions use `"input_schema"` instead of `"parameters"`
- Response content is a list of typed blocks; tool calls are identified by `block.type == "tool_use"`
- Tool results are returned as `"tool_result"` content blocks in the next user turn
- Loop exits on `stop_reason == "end_turn"` (no more tool calls)

### Fallback behaviour

If the selected provider's client fails to initialize (missing API key, package not installed), FinBot automatically falls back to rule-based processing without any LLM call. This keeps the app functional for testing without API credentials.

## Running Both Providers Side by Side

For local comparison testing, run two instances on different ports:

```bash
# Terminal 1 — OpenAI
OPENAI_API_KEY=sk-... LLM_PROVIDER=openai flask run --port 5000

# Terminal 2 — Claude
ANTHROPIC_API_KEY=sk-ant-... LLM_PROVIDER=claude flask run --port 5001
```
