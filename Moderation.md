# Moderation

## Anti-flood (`cmd_antiflood.py`)

- More than **3 messages per 4 seconds** from one user → automatic ban.
- More than **4 messages containing `@` per 3 seconds** in a room (mass-mention attack) → ban.
- 15 second punishment cooldown. History (delayed) messages are ignored.
- Info: `antiflood`.

## Forbidden words and nicks

Per room (admin) and global (owner):

```
badword add word1 word2      gbadword add word
badword del word             gbadword del word
badword list                 gbadword list
badword on|off               gbadword on|off|defaults on|off|reload
badnick add <pattern>        gbadnick add <pattern>
```

- Start/end with `*` for partial matching (`*word*`). The `re:` prefix on a nick = regex.
- Matching ignores leet-speak, accents, repeated letters, and letters separated by spaces (`a n j i n g`).
- The built-in list covers many languages (turn off: `gbadword defaults off`). An optional file `data/badwords.txt` (one word per line) provides a global list; reload with `gbadword reload`.
- Forbidden words: **2 warnings**, then kick (10 minute window). Forbidden nicks: immediate kick on join/nick change.
- Limit of 200 entries per scope.

## Image filter (`cmd_imgfilter.py`)

**Off** by default. Enable: `gimgfilter on` (owner), then per room `imgfilter on|off`.

Flow: image URLs (HTTP Upload, OOB, or `.jpg/.png/...` links) are downloaded safely → classified → warning/kick/ban, and the message is deleted via XEP-0425 if the bot is a moderator and the server supports it.

| Backend | Notes |
|---|---|
| `nudenet` | Local model, images not sent to third parties |
| `groq`, `gemini`, `mistral`, `openrouter` | Use the bot's API keys |
| `auto` | Tries in order, with temporary blocking on failure |

Owner settings (`gimgfilter`):

```
gimgfilter on|off|status
gimgfilter threshold <0.30-0.95>
gimgfilter level normal|strict
gimgfilter mode warn|kick           # kick; 2nd violation within 24 h = ban
gimgfilter backend auto|nudenet|groq|gemini|mistral|openrouter
gimgfilter geminimodel|groqmodel|mistralmodel|openroutermodel <name>
gimgfilter retract on|off
gimgfilter reply on|off             # friendly reply for safe images
gimgfilter caption on|off
gimgfilter log on|off
gimgfilter debug on|off
gimgfilter test <image-url>
gimgfilter models
```

Download safety: public IPs only (anti-SSRF), the connection is pinned to the validated IP (anti DNS rebinding), 8 MB limit, at most 3 redirects, huge images rejected.

Log: `data/imgfilter-YYYY-MM-DD.jsonl` (host + URL hash only, kept for 14 days).
