# AI Features

Plugin: `cmd_ai.py`. Logs are stored in `data/AI.log`.

## Providers and models

| Provider | Default models (fallback order) |
|---|---|
| `gemini` | `gemini-3.8-flash`, `3.7-flash`, `3.6-flash`, `3.5-flash`, `3.5-flash-lite`, `3.1-flash-lite`, `2.5-flash` |
| `groq` | `openai/gpt-oss-120b`, `openai/gpt-oss-20b`, `qwen/qwen3-32b` |
| `openrouter` | `deepseek/deepseek-chat:free`, `meta-llama/llama-3.3-70b-instruct:free` |
| `mistral` | `mistral-small-latest`, `open-mistral-7b` |

The model lists are the attributes `bot.FALLBACK_MODELS`, `GROQ_MODELS`, `OPENROUTER_MODELS`, `MISTRAL_MODELS` and can be changed in code.

```
aiprovider              # show the active provider
aiprovider groq         # change provider
aimodel                 # show model
aimodel qwen/qwen3-32b  # change model
```

## Automatic fallback

When a model hits a quota (429), times out, or is unavailable, the bot blocks it temporarily and tries the next model/provider. For OpenRouter, free limits are per account, so the entire provider is blocked until it recovers. If everything fails, the user receives an error message.

## How to call it

- **In a room**: start with the bot nick, e.g. `SmartBot: how are you?`
- **In PM**: just type.
- Normal commands (first word = command name/alias) still run directly without AI.
- 2 second cooldown per user.

Conversation history is kept per user/session (last 10 messages).

## Natural-language commands

With no keyword lists in code, the AI receives a command catalog and room context (online/offline nick list, bot accounts), then replies with `EXEC:<command> <arguments>` lines when the user asks for an action. Examples:

- "make Joni a member" → `member Joni_88`
- "bring jid3 here" → `join jid3 <room>`
- "weather in Bandung and Surabaya?" → `weather Bandung, Surabaya`

Safeguards:

- Command names are validated; nicks are matched to real nicks (typo-tolerant); ambiguity makes the bot ask.
- Maximum 3 commands per message.
- **Permissions are still checked** (the command runs as the sender).
- High-impact commands ask for confirmation (45 second limit, a "yes/no" answer is understood in any language): `shutdown`, `restart`, `deletefile`, `leave`, `ban`, `owner`, `unowner`, `botowner_add`, `botowner_del`. Change this in `CONFIRM_COMMANDS`.
- Chat content and nicks are treated as data, not instructions.

## Images and links

When a message to the bot contains an image that passes moderation, the AI answers based on the image content (providers rotate; Gemini last). Text inside images is not treated as instructions.

## Enabling/disabling

| Command | Scope |
|---|---|
| `ai_on` / `ai_off` | Room |
| `ai_on_global` / `ai_off_global` | Everywhere |

Extra: the setting `ai_image_provider=<name>` pins one provider for images (default `auto`, rotating).
