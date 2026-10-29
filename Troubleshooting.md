# Troubleshooting

| Symptom | Cause / solution |
|---|---|
| `Configuration file 'config.txt' not found` | Create `config.txt` in the folder where `python main.py` is run. |
| `The primary JID or PASSWORD cannot be empty` | Fill in `JID` and `PASSWORD`. |
| `OSError 101 Network is unreachable` | IPv6 is unavailable. Keep `USE_IPV6=off`. |
| Login rejected, bot idle for 2 minutes | Wrong credentials; the bot waits 120 seconds to avoid being blocked by the server. Check the password. |
| Repeated `stream_error conflict` | The same resource logged in twice. Make sure only one bot process is running. |
| Room not joined: "rejected (...)" | `registration-required` (members-only room), `forbidden` (banned), `not-allowed`. Skipped until restart. |
| "no join confirmation (timeout)" | Slow MUC server; the bot may already be in. Retried on reconnect. |
| `loop_lag` appears | Some code blocks the event loop (e.g. `requests`, `time.sleep`). Move it to `asyncio.to_thread`. |
| All AI fail | Check API keys and quota; see `data/AI.log`. Check `aiprovider`. |
| Messages not deleted by imgfilter | The bot must be a **moderator** and the server must support XEP-0425 and `stanza-id`; kick/ban still work. |
| Meme/TTS/image upload fails | The server provides no HTTP Upload (XEP-0363) or the file exceeds the server limit. |
| Image filter "no backend" | Set one API key (Groq/Gemini/Mistral/OpenRouter) or `pip install nudenet pillow`. |
| Weather: "API key" | Set `WEATHER_API_KEY`. |
| File manager plugin skipped | `cmd_filetools` needs `cmd_filemanager` loaded first. |
| `reload` refuses a plugin | `cmd_users`, `zz_aliases`, `cmd_reload` need `restart all`. |
| AMR voice note unreadable | Install `ffmpeg`. |
| Command gets no response in a room | Check the room `prefix` (`prefix`), and make sure AI/room are not disabled if you use natural language. |

## Debugging

- `DEBUG_XMPP=on` in `config.txt` for XMPP logs (passwords masked).
- `gimgfilter debug on` and the setting `mod_flood_debug=1` for moderation logs.
- For `restart`/`shutdown`, the reply is sent first, then the action runs separately (about 2.5 s delay).

## Recommended .gitignore

```
config.txt
data/
filemanager/
__pycache__/
*.pyc
```
