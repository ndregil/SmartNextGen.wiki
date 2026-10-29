# Architecture

## Folder structure

```
.
├── main.py                 # bot core
├── config.txt              # configuration (do not commit)
├── plugins/
│   ├── cmd_admin.py        cmd_ai.py          cmd_alias.py
│   ├── cmd_antiflood.py    cmd_browser.py     cmd_filemanager.py
│   ├── cmd_filetools.py    cmd_games.py       cmd_google.py
│   ├── cmd_imgfilter.py    cmd_info.py        cmd_media.py
│   ├── cmd_meme.py         cmd_muc.py         cmd_reload.py
│   ├── cmd_rss.py          cmd_seen.py        cmd_study.py
│   ├── cmd_tell.py         cmd_users.py       cmd_voice.py
│   ├── cmd_weather.py      cmd_worldholiday.py
│   └── zz_aliases.py       # loaded last
├── lang/
│   ├── main/<code>.json    # core system messages
│   └── <plugin_name>/<code>.json
├── data/                   # databases and logs
└── filemanager/            # file manager workspace
```

## Core flow (`main.py`)

1. `load_config` reads `config.txt`.
2. `main_async` creates one `run_bot_instance` task per account, plus `loop_lag_monitor`.
3. Each account is a `ModernMultiMucBot` instance (subclass of `slixmpp.ClientXMPP`) with its own SQLite data.
4. Plugins are loaded with `pkgutil.iter_modules` from `plugins/` (alphabetical order), and each calls `register(bot)`.
5. On `session_start`: send presence, fetch the roster, start keepalive, then join all saved rooms gradually (2 second delay per room).

## Connection management

- **slixmpp** is the only component that reconnects automatically; the supervisor only monitors.
- The supervisor forces a reconnect if there is no session for `STALL_TIMEOUT` (90 s) or login negotiation exceeds `SESSION_START_TIMEOUT` (60 s), with 5 → 60 second backoff plus jitter.
- Keepalive: ping every 60 s, reconnect after 3 consecutive failed pings.
- Failed authentication: no retry for 120 seconds (avoids bans).
- Room joins: 30 s timeout, 1 retry. Permanent errors (`registration-required`, `forbidden`, `not-allowed`) make the room skipped until restart.
- `loop_lag_monitor` warns when the event loop stalls for more than 3 seconds (a sign of a blocking plugin).

## Command flow

`handle_command` processes messages as follows:

1. Ignores messages addressed to another bot account in the same room.
2. Strips the bot nick at the start, then checks the **room prefix** (if set).
3. `prefix`, `help`, `commands`, `cmdlist` always work without a prefix.
4. Looks up the command in `COMMAND_LOOKUP`, checks permissions, then calls the command function.
5. When access is denied, the refusal is written by the AI (if available) so it sounds natural.

`zz_aliases` wraps `handle_command` so multilingual aliases are converted to the original name **before** permission checks.

## Automatic emoji

`reply_user` adds an emoji based on keywords in the reply (failure ❌, success ✅, restart 🔄, help 🤖) in all supported languages.

## Database (key tables)

`owners`, `rooms`, `settings`, `banned_list`, `room_nicks`, `room_ai_config`, `room_weather_cities`, `room_rss_feeds`, `rss_seen`, `holiday_alerts`, `tell_msgs`, `seen_users`, `mod_badwords`, `mod_badnicks`, `cmd_aliases`.
