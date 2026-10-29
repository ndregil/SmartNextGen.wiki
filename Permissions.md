# Permissions

The bot has four levels. Category names appear in `help`.

| Level | Who | Category |
|---|---|---|
| 👤 Participant & Member | Everyone | general |
| 💎 Admin & Owner Group | Room owners/admins/moderators, or bot owners | room moderation |
| 👑 Bot Owner | JIDs in the `owners` table (from `DEFAULT_OWNERS`) | bot management |
| 🔑 Master Bot | JIDs in `DEFAULT_OWNERS` in `config.txt` | file manager |

## How owners are verified

`verify_real_owner_from_server` checks the sender JID, then the real JID from the MUC roster, then stored presence data. A nick alone is not enough, so nick impersonation grants no access.

## Owner-only commands (list in `main.py`)

`botowner_add`, `botowner_del`, `botowner_show`, `msg_to`, `bookmark`, `statusbot_global`, `statusbot`, `shutdown`, `startup`, `restart`, `join`, `aimodel`, `aiprovider`, `ai_off_global`, `ai_on_global`, `gimgfilter`, `gbadword`, `gbadnick`, `say`, `global_msg`, `download`, `upload`, `deletefile`, `deletefile_all`, `renamefile`, `movefile`, `copyfile`.

## Moderator-only commands

`ai_on`, `ai_off`, `nickbot`, `kick`, `ban`, `unban`, `banlist`, `rejoin`, `lang`, `adminlist`, `unadmin`, `visitor`, `participant`, `member`, `moderator`, `admin`, `owner`, `statusbot_here`, `unmember`, `unowner`, `prefix`, `addweather`, `delweather`, `addrss`, `delrss`, `stopwordchain`, `memberlist`, `ownerlist`, `leave`, `badword`, `badnick`, `imgfilter`.

Some plugins check permissions themselves (e.g. `reload`, `gvoice`, `gtts`, `gimage`, `galias`, and all file manager commands).

## Moderation exemptions

Bot owners, room owners/admins, and moderators are **not** subject to the word, nick, and image filters, nor to punishing rules.
