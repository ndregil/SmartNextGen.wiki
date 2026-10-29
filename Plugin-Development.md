# Plugin Development

Every `plugins/*.py` file with a `register(bot)` function is loaded automatically. File names starting with `cmd_` and `zz_` are a convention; `zz_` makes it load last.

## Minimal skeleton

```python
# plugins/cmd_hello.py
import os

def register(bot):
    plugin_name = os.path.splitext(os.path.basename(__file__))[0]
    LANG = bot.load_plugin_messages(plugin_name)   # lang/cmd_hello/<code>.json

    def T(lang, key, **kw):
        for code in (lang, "en", "id"):
            text = LANG.get(code, {}).get(key)
            if text:
                break
        else:
            text = key
        try:
            return text.format(**kw)
        except Exception:
            return text

    @bot.command("hello", "👤 Participant & Member", aliases=["hi"])
    async def cmd_hello(sender, room, nick, is_private, args):
        """hello [name]"""
        lang = bot.get_lang(sender, room)
        await bot.reply_user(sender, room, T(lang, "greet", nick=nick), is_private, nick=nick)
```

`lang/cmd_hello/en.json`:

```json
{ "greet": "Hello, {nick}!" }
```

## API available on `bot`

| Member | Function |
|---|---|
| `bot.command(name, category, aliases)` | Command decorator; the first docstring line becomes the description in `help` |
| `bot.reply_user(sender, room, text, is_private, nick=)` | Reply (automatic emoji) |
| `bot.send_message(...)`, `bot.make_message(...)` | Send messages directly |
| `bot.get_lang(sender, room)` | Active language |
| `bot.get_setting(k, default)`, `bot.set_setting(k, v)` | Settings in SQLite |
| `bot.cursor`, `bot.conn` | Account database |
| `bot.get_rooms()`, `bot.get_room_nick(room)`, `bot.get_room_prefix(room)` | Room info |
| `bot.room_users[room][nick]` | `jid`, `affiliation`, `role` |
| `bot.verify_real_owner_from_server(room, nick, sender)` | Bot owner check |
| `bot.get_user_room_privilege(room, nick, sender)` | `"admin"` or `"member"` |
| `bot.ask_ai_with_fallback(prompt, room=, session_key=, lang=, system=, fail_none=)` | Call the AI |
| `bot.plugin["xep_0045"]` etc. | slixmpp plugins |
| `bot.add_event_handler(event, fn)` | slixmpp events |
| `bot.joined_rooms` | Rooms whose presence is confirmed |

Categories recognized by `help`: `"👤 Participant & Member"`, `"💎 Admin & Owner Group"`, `"👑 Bot Owner"`, `"🔑 Master Bot"`.

## Permissions

Adding a command name to `owner_only_cmds`/`moderator_cmds` in `main.py` makes the core check it. Or check inside the function yourself, like the `cmd_reload` plugin does.

## Good practices

- **Never block the event loop.** Use `aiohttp` and `asyncio.to_thread`, not `requests`/`time.sleep` in handlers (watch for `loop_lag` warnings).
- **One background task per bot**: store it in an attribute (`bot._rss_task`) and recreate it only when finished, because `session_start` fires on every reconnect.
- Ignore history messages (`urn:xmpp:delay`) so they are not reprocessed on join.
- Ignore messages from the bot's own and sibling bot accounts.
- Add aliases in `zz_aliases.py` (`ALIASES`/`EXTRA`) so they show in multilingual `help`.
- Add cooldowns and size limits to features that use the network or quota-limited APIs.
- Downloads from user URLs must be anti-SSRF (see `PublicOnlyResolver` in `cmd_rss.py`).

## Test and deploy

Use `reload hello` to load without a restart, or `deploy <url>` to install from a URL with automatic rollback.
