# Smart Next-Gen XMPP Bot

> 🇬🇧 English · [🇮🇩 Bahasa Indonesia](Home-ID)

A multi-account XMPP bot built on **Python + slixmpp**, with a plugin system, multi-provider AI, automatic moderation, and support for 16 languages.

> Version: `1.0.6 Bulletproof Edition` · © 2026 Ndregil · https://ndregil.eu.org

## Key features

- **Multi-account**: up to 3 JIDs (`jid1`, `jid2`, `jid3`) in a single process.
- **Resilient connection**: Stream Management (XEP-0198), tolerant keepalive, a reconnect supervisor with backoff, staggered room joins with retry.
- **Multi-provider AI**: Gemini, Groq, OpenRouter, Mistral with automatic fallback, plus natural-language commands.
- **Moderation**: anti-flood, forbidden word/nick filters, NSFW image filter.
- **Media**: voice note transcription, voice replies (TTS), image generator, memes.
- **Utilities**: weather, RSS, world holidays, earthquakes, seen/tell, translation, search.
- **File manager** (owner only): trash bin, backups, plugin deploy/rollback.
- **Multilingual**: id, en, ru, de, fr, ar, hi, zh, jv, es, pt, pl, it, fa, tr, ua.
- **Hot reload** of plugins without disconnecting accounts.

## Pages

| Page | Contents |
|---|---|
| [Installation](Installation) | Requirements and setup steps |
| [Configuration](Configuration) | The `config.txt` file |
| [Architecture](Architecture) | Project layout and how it works |
| [Permissions](Permissions) | Command permission levels |
| [Command Reference](Command-Reference) | All commands by category |
| [AI Features](AI-Features) | Providers, models, natural language |
| [Moderation](Moderation) | Anti-flood, badword, imgfilter |
| [Media and Voice](Media-and-Voice) | Voice, TTS, image, meme |
| [Other Features](Other-Features) | RSS, weather, holidays, seen, tell, games |
| [File Manager](File-Manager) | Owner commands for files |
| [Plugin Development](Plugin-Development) | Writing your own plugins |
| [Troubleshooting](Troubleshooting) | Common problems |
