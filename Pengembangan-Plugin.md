# Pengembangan Plugin

Setiap file `plugins/*.py` yang punya fungsi `register(bot)` dimuat otomatis. Nama file berawalan `cmd_` dan `zz_` adalah konvensi; `zz_` agar dimuat terakhir.

## Kerangka minimal

```python
# plugins/cmd_halo.py
import os

def register(bot):
    plugin_name = os.path.splitext(os.path.basename(__file__))[0]
    LANG = bot.load_plugin_messages(plugin_name)   # lang/cmd_halo/<kode>.json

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

    @bot.command("halo", "👤 Participant & Member", aliases=["hi"])
    async def cmd_halo(sender, room, nick, is_private, args):
        """halo [nama]"""
        lang = bot.get_lang(sender, room)
        await bot.reply_user(sender, room, T(lang, "greet", nick=nick), is_private, nick=nick)
```

`lang/cmd_halo/id.json`:

```json
{ "greet": "Halo, {nick}!" }
```

## API yang tersedia pada `bot`

| Anggota | Fungsi |
|---|---|
| `bot.command(nama, kategori, aliases)` | Dekorator perintah; docstring baris pertama jadi deskripsi di `help` |
| `bot.reply_user(sender, room, teks, is_private, nick=)` | Balas (emoji otomatis) |
| `bot.send_message(...)`, `bot.make_message(...)` | Kirim pesan langsung |
| `bot.get_lang(sender, room)` | Bahasa aktif |
| `bot.get_setting(k, default)`, `bot.set_setting(k, v)` | Pengaturan di SQLite |
| `bot.cursor`, `bot.conn` | Database akun |
| `bot.get_rooms()`, `bot.get_room_nick(room)`, `bot.get_room_prefix(room)` | Info room |
| `bot.room_users[room][nick]` | `jid`, `affiliation`, `role` |
| `bot.verify_real_owner_from_server(room, nick, sender)` | Cek owner bot |
| `bot.get_user_room_privilege(room, nick, sender)` | `"admin"` atau `"member"` |
| `bot.ask_ai_with_fallback(prompt, room=, session_key=, lang=, system=, fail_none=)` | Panggil AI |
| `bot.plugin["xep_0045"]` dll. | Plugin slixmpp |
| `bot.add_event_handler(event, fn)` | Event slixmpp |
| `bot.joined_rooms` | Room yang presence-nya terkonfirmasi |

Kategori yang dikenali `help`: `"👤 Participant & Member"`, `"💎 Admin & Owner Group"`, `"👑 Bot Owner"`, `"🔑 Master Bot"`.

## Hak akses

Menambah nama perintah ke `owner_only_cmds`/`moderator_cmds` di `main.py` membuat inti memeriksanya. Atau periksa sendiri di dalam fungsi, seperti plugin `cmd_reload`.

## Praktik yang baik

- **Jangan memblokir event loop.** Pakai `aiohttp`, `asyncio.to_thread`, bukan `requests`/`time.sleep` di handler (periksa peringatan `loop_lag`).
- **Satu tugas latar per bot**: simpan di atribut (`bot._rss_task`) dan buat ulang hanya bila selesai, karena `session_start` terjadi tiap reconnect.
- Abaikan pesan riwayat (`urn:xmpp:delay`) agar tidak memproses ulang saat join.
- Abaikan pesan akun bot sendiri dan akun bot saudara.
- Tambahkan alias di `zz_aliases.py` (`ALIASES`/`EXTRA`) agar tampil di `help` multibahasa.
- Beri cooldown dan batas ukuran untuk fitur yang memakai jaringan atau API berkuota.
- Unduhan dari URL pengguna wajib anti-SSRF (lihat `PublicOnlyResolver` di `cmd_rss.py`).

## Uji dan pasang

Gunakan `reload halo` untuk memuat tanpa restart, atau `deploy <url>` untuk memasang dari URL dengan rollback otomatis.
