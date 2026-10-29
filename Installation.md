# Installation

## Requirements

- Python 3.9 or newer (3.11+ recommended)
- One to three XMPP accounts
- Operating system: Linux, Windows, or Termux (Android)

## Dependencies

Required:

```bash
pip install slixmpp aiohttp requests google-genai
```

Optional (depending on the features you use):

| Package | Purpose |
|---|---|
| `groq` | Groq AI provider |
| `openai` | OpenRouter provider (OpenAI-compatible client) |
| `mistralai` | Mistral AI provider |
| `nudenet` `pillow` | Local image filter (images are not sent to third parties); Pillow is also used for animated GIF/WebP |
| `edge-tts` | Better-quality TTS voices (fallback: Google Translate TTS) |
| `psutil` | More accurate uptime/memory info |
| `ffmpeg` (program) | Converting AMR/3GP/AAC/CAF voice notes. Termux: `pkg install ffmpeg` |

## Steps

1. Copy all project files into one folder.
2. Put `main.py` in the root, and all `cmd_*.py` plus `zz_aliases.py` in the `plugins/` folder.
3. Put the language dictionaries in `lang/main/<code>.json` and `lang/<plugin_name>/<code>.json`.
4. Create `config.txt` (see [Configuration](Configuration)).
5. Run:

```bash
python main.py
```

The `data/` and `filemanager/` folders are created automatically.

## Running in the background

```bash
nohup python main.py > bot.log 2>&1 &
```

Or use `systemd`, `tmux`, or `screen`.

## Updating

Use `reload <plugin>` to reload a plugin without disconnecting accounts, or `restart all` when `main.py` or a core plugin has changed.
