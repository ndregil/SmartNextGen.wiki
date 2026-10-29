# Media and Voice

## Voice note → text (`cmd_voice.py`)

The bot automatically transcribes voice notes in rooms/PM, then **replies to the content with AI** (no mention needed). Backends: Groq Whisper, Mistral Voxtral, Gemini (rotating; Gemini last).

| Command | Notes |
|---|---|
| `transcribe [url]` (`stt`) | Manual; without a URL = the last voice note in the room |
| `voice on\|off\|status` | Automatic response per room (admin) |
| `gvoice on\|off\|status` | Global |
| `gvoice backend auto\|groq\|mistral\|gemini` | Choose backend |
| `gvoice lang auto\|<code>` | Force the spoken language |
| `gvoice maxmb <1-25>` | File size limit |
| `gvoice reply on\|off` | Off = transcript only |
| `gvoice model <backend> <name>` | Change model |

Notes: OMEMO-encrypted voice notes (`aesgcm://`) cannot be transcribed. AMR/3GP/AAC/CAF formats need `ffmpeg`.

## Voice (TTS) (`cmd_media.py`)

```
tts hello everyone
tts -id halo semuanya
```

- Backends: `edge-tts` (if installed), then Google Translate TTS.
- `ttsreply on|off` (room admin): users' voice notes are answered with voice.
- Owner: `gtts on|off|status`, `gtts backend auto|edge|google`, `gtts voice <code> <voice-name>`, `gtts reply on|off`.
- 10 s cooldown per user; text limit 400 characters.

## Image generator

```
image an astronaut cat on the moon
image -l mountain landscape      # landscape
image -p movie poster            # portrait
```

- Uses Pollinations (free, no API key) with the `safe=true` NSFW filter.
- The description is filtered and translated to English by the bot's AI; inappropriate requests are refused.
- 30 s cooldown per user; at most 3 simultaneous requests.
- Owner: `gimage on|off|status`, `gimage model <name>`.

## Memes (`cmd_meme.py`)

`meme list` shows categories (dank, meirl, wholesome, programmer, anime, cats, gaming, history, science, tech, bug, comics, random). Images are uploaded via HTTP Upload (XEP-0363).

All uploads require an HTTP Upload service on your XMPP server.
