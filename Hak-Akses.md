# Hak Akses

Bot mengenal empat tingkat. Nama kategori tampil di `help`.

| Tingkat | Siapa | Kategori |
|---|---|---|
| 👤 Participant & Member | Semua pengguna | umum |
| 💎 Admin & Owner Group | Owner/admin/moderator room, atau owner bot | moderasi room |
| 👑 Bot Owner | JID di tabel `owners` (dari `DEFAULT_OWNERS`) | pengelolaan bot |
| 🔑 Master Bot | JID di `DEFAULT_OWNERS` pada `config.txt` | file manager |

## Cara owner diverifikasi

`verify_real_owner_from_server` memeriksa JID pengirim, lalu JID asli dari roster MUC, lalu data presence yang tersimpan. Nick saja tidak cukup, sehingga peniruan nick tidak memberi akses.

## Perintah khusus owner (daftar di `main.py`)

`botowner_add`, `botowner_del`, `botowner_show`, `msg_to`, `bookmark`, `statusbot_global`, `statusbot`, `shutdown`, `startup`, `restart`, `join`, `aimodel`, `aiprovider`, `ai_off_global`, `ai_on_global`, `gimgfilter`, `gbadword`, `gbadnick`, `say`, `global_msg`, `download`, `upload`, `deletefile`, `deletefile_all`, `renamefile`, `movefile`, `copyfile`.

## Perintah khusus moderator

`ai_on`, `ai_off`, `nickbot`, `kick`, `ban`, `unban`, `banlist`, `rejoin`, `lang`, `adminlist`, `unadmin`, `visitor`, `participant`, `member`, `moderator`, `admin`, `owner`, `statusbot_here`, `unmember`, `unowner`, `prefix`, `addweather`, `delweather`, `addrss`, `delrss`, `stopwordchain`, `memberlist`, `ownerlist`, `leave`, `badword`, `badnick`, `imgfilter`.

Plugin tertentu memeriksa sendiri hak aksesnya (mis. `reload`, `gvoice`, `gtts`, `gimage`, `galias`, dan semua perintah file manager).

## Pengecualian moderasi

Owner bot, owner/admin room, dan moderator **tidak** terkena filter kata, nick, gambar, maupun aturan yang menghukum.
