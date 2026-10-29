# Configuration

All settings live in `config.txt` (`KEY=value` format; lines starting with `#` are ignored).

## Example

```ini
# Main account (required)
JID=bot@example.org
PASSWORD=secret
DEFAULT_NICK=SmartBot

# Additional accounts (optional)
JID2=bot2@example.org
PASSWORD2=secret2
DEFAULT_NICK2=SmartBot2
JID3=
PASSWORD3=
DEFAULT_NICK3=

RESOURCE=SmartNextGen
DEFAULT_STATUS=online Ready to help
DEFAULT_LANG=en

DEFAULT_ROOMS=room1@conference.example.org,room2@conference.example.org
DEFAULT_OWNERS=admin@example.org

GEMINI_API_KEY=
GROQ_API_KEY=
OPENROUTER_API_KEY=
MISTRAL_API_KEY=
WEATHER_API_KEY=

STREAM_MANAGEMENT=on
USE_IPV6=off
DEBUG_XMPP=off
```

## Keys

| Key | Description |
|---|---|
| `JID`, `PASSWORD` | Main account. **Required**; the bot exits if empty. |
| `JID2`/`PASSWORD2`, `JID3`/`PASSWORD3` | Additional accounts, logged in with 3 and 6 second delays. |
| `DEFAULT_NICK`, `DEFAULT_NICK2`, `DEFAULT_NICK3` | Bot nick per account in rooms. |
| `RESOURCE` | Resource prefix; 5 random characters are appended on each start. Default `SmartNextGen`. |
| `DEFAULT_STATUS` | Presence status. May start with `online`, `chat`, `away`, `xa`, `dnd` (e.g. `dnd Busy`). |
| `DEFAULT_LANG` | Default language (`id`, `en`, `ru`, `de`, `fr`, `ar`, `hi`, `zh`, `jv`, `es`, `pt`, `pl`, `it`, `fa`, `tr`, `ua`). |
| `DEFAULT_ROOMS` | Comma-separated rooms. **Only JID1** loads this value into its database. |
| `DEFAULT_OWNERS` | Comma-separated owner JIDs. |
| `GEMINI_API_KEY`, `GROQ_API_KEY`, `OPENROUTER_API_KEY`, `MISTRAL_API_KEY` | AI provider keys. Set at least one. |
| `WEATHER_API_KEY` | OpenWeatherMap key for the weather command. |
| `STREAM_MANAGEMENT` | `off` disables XEP-0198. Default `on`. |
| `USE_IPV6` | `on` if your network supports IPv6. Default `off` (avoids errors on Termux/mobile). |
| `DEBUG_XMPP` | `on` prints detailed XMPP logs. SASL login data is automatically masked. |

## Storage

- Per-account database: `data/botsettings_<jid>.db` (SQLite) holding owners, rooms, nicks, language, prefix, plugin settings.
- Shared file manager settings: `filemanager/fm_settings.json`.
- Logs: `data/AI.log`, `data/imgfilter-YYYY-MM-DD.jsonl`, `data/filemanager-audit.jsonl`.

> **Security:** `config.txt` contains passwords and API keys. Never commit it to GitHub. Add `config.txt`, `data/`, and `filemanager/` to `.gitignore`.
