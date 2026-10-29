# Command Reference

In a room, start with the **room prefix** (if set via `prefix`) or just type the command name. Mentioning the bot nick also works (`SmartBot: ping`). In PM, type the command directly. Type `help` or `help <command>` for help, and `lang <code>` to change language.

Every command has **aliases** in many languages (see `zz_aliases.py`), e.g. `cuaca` for `weather`, `помощь` for `help`. The `help` output follows the room language.

## 👤 General

| Command | Function |
|---|---|
| `help [command]` (`commands`, `cmdlist`) | Command list / details of one command |
| `test` | Check the bot is alive |
| `ping [nick/server]` (`p`) | Measure latency |
| `version [nick/server]` (`v`, `ver`) | Client/server version |
| `uptime [server]` | Uptime of the bot or another XMPP server |
| `userslist` (`userlist`, `user`) | List room occupants |
| `access [nick]` | A user's affiliation and role |
| `disco <server/muc> [page/filter]` | Service discovery |
| `next [page]` | Next page of `disco` results |
| `dns <host>` | Look up an IP address |
| `to_admin <message>` | Send a message to the bot owner |
| `www <url>` | Summary of a web page (via Jina Reader) |
| `tr <language_code> <text>` (`translate`) | Translation (MyMemory) |
| `google <keywords>` (`search`, `cari`) | Search result snippet |
| `maps <place>` | Google Maps link |
| `youtube <title>` (`yt`) | YouTube search link |
| `weather [city]` (`cuaca`) | Current weather and forecast |
| `weatherlist` | Cities registered in the room |
| `earthquake [us]` (`gempa`) | Latest earthquake (BMKG, or USGS with `us`) |
| `holiday` | Weekend status and Indonesian national holiday |
| `worldholiday [country] [month/year]` (`holidays`) | Holidays for 100+ countries |
| `rss [url/number]`, `listrss` | Read / list RSS |
| `seen <nick>` | When a nick was last seen |
| `tell <nick> <message>`, `untell <nick>` | Leave a message |
| `transcribe [url]` (`stt`) | Transcribe a voice note |
| `tts [-code] <text>` (`speak`, `ucapkan`) | Speak text as a voice note |
| `image [-l/-p] <description>` | Generate an image from text |
| `meme [category]` | Send a meme |
| `study [category] [question]` (`belajar`) | Study material / ask the AI |
| `trivia` (`quiz`), `ans <answer>` | Quiz |
| `guess [number]` | Guess a number 1–50 |
| `roll` (`dice`), `toss` (`coin`) | Dice and coin |
| `wordchain [word]` (`wc`) | Word chain |
| `pet`, `feed` | Virtual pet |
| `antiflood` | Anti-flood settings info |

## 💎 Room admin and owner

| Command | Function |
|---|---|
| `lang <code>` / `lang list` | Room/PM language |
| `prefix [symbol/del]` | Set the room command prefix |
| `kick <nick> [reason]` | Kick |
| `ban <nick/jid/server>` (`blokir`), `unban` | Ban / unban |
| `banlist`, `adminlist`, `memberlist`, `ownerlist` | Lists (sent by PM) |
| `visitor` (`bungkam`), `participant`, `moderator` | Change role |
| `member`, `admin`, `owner` | Grant affiliation |
| `unmember`, `unadmin`, `unowner` | Revoke affiliation |
| `nickbot <name>` | Change the bot nick in the room |
| `rejoin` | Bot leaves and rejoins |
| `leave [jidN] [room]` | Bot leaves and removes the room from its list |
| `statusbot_here <show> [text]` | Bot status for this room only |
| `ai_on`, `ai_off` | Enable/disable AI in the room |
| `addweather`, `delweather` | Cities for automatic weather broadcast |
| `addrss [10m/1h/1d] <url>`, `delrss` | Manage RSS |
| `holidayalert add/del/list <country>` | Automatic holiday announcements |
| `badword`, `badnick` | Forbidden words/nicks |
| `imgfilter on/off/status` | Image filter |
| `voice on/off/status`, `ttsreply on/off` | Voice note responses |
| `alias [add] <trigger>=<command>` | Custom room alias |
| `stoptrivia`, `stopwordchain` | Stop games |

## 👑 Bot owner

| Command | Function |
|---|---|
| `botowner_add/del/show` | Manage owners (synced to all accounts) |
| `join [jidN] <room>` | Make the bot join a room |
| `say <message>` | Bot speaks in the room |
| `msg_to <jid/muc> <message>` | Send a message to a target |
| `global_msg <message>` | Broadcast to all rooms |
| `bookmark [jidN/all]` | Saved rooms list |
| `statusbot_global <show> [text]` | Global bot status |
| `restart [jidN/all]` | Restart one account or the whole process |
| `shutdown [jidN/all]`, `startup <jidN/all>` | Stop / start accounts |
| `reload <plugin/all/list>` | Reload plugins |
| `ai_on_global`, `ai_off_global` | Global AI |
| `aiprovider`, `aimodel` | AI provider and model |
| `gimgfilter ...`, `gbadword ...`, `gbadnick ...` | Global moderation |
| `gvoice ...`, `gtts ...`, `gimage ...` | Global media settings |
| `galias [add] <trigger>=<command>` | Global alias |

## 🔑 Master Bot (file manager)

See the [File Manager](File-Manager) page.
