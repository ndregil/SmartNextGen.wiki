# Arsitektur

## Struktur folder

```
.
├── main.py                 # inti bot
├── config.txt              # konfigurasi (jangan di-commit)
├── plugins/
│   ├── cmd_admin.py        cmd_ai.py          cmd_alias.py
│   ├── cmd_antiflood.py    cmd_browser.py     cmd_filemanager.py
│   ├── cmd_filetools.py    cmd_games.py       cmd_google.py
│   ├── cmd_imgfilter.py    cmd_info.py        cmd_media.py
│   ├── cmd_meme.py         cmd_muc.py         cmd_reload.py
│   ├── cmd_rss.py          cmd_seen.py        cmd_study.py
│   ├── cmd_tell.py         cmd_users.py       cmd_voice.py
│   ├── cmd_weather.py      cmd_worldholiday.py
│   └── zz_aliases.py       # dimuat paling akhir
├── lang/
│   ├── main/<kode>.json    # pesan sistem inti
│   └── <nama_plugin>/<kode>.json
├── data/                   # database & log
└── filemanager/            # area kerja file manager
```

## Alur kerja inti (`main.py`)

1. `load_config` membaca `config.txt`.
2. `main_async` membuat satu tugas `run_bot_instance` per akun, ditambah `loop_lag_monitor`.
3. Setiap akun adalah instance `ModernMultiMucBot` (turunan `slixmpp.ClientXMPP`) yang menyimpan data di SQLite sendiri.
4. Plugin dimuat dengan `pkgutil.iter_modules` dari folder `plugins/` (urut abjad) dan masing-masing memanggil `register(bot)`.
5. Saat `session_start`: kirim presence, ambil roster, jalankan keepalive, lalu join semua room terdaftar secara bertahap (jeda 2 detik per room).

## Manajemen koneksi

- **slixmpp** adalah satu-satunya yang melakukan reconnect otomatis; supervisor hanya memantau.
- Supervisor memaksa reconnect bila tidak ada sesi selama `STALL_TIMEOUT` (90 dtk) atau negosiasi login melebihi `SESSION_START_TIMEOUT` (60 dtk), dengan backoff 5 → 60 detik plus jitter.
- Keepalive: ping tiap 60 dtk, reconnect setelah 3 ping gagal berturut-turut.
- Autentikasi gagal: tidak mencoba ulang selama 120 detik (menghindari ban).
- Join room: timeout 30 dtk, 1 kali retry. Kesalahan permanen (`registration-required`, `forbidden`, `not-allowed`) membuat room dilewati sampai restart.
- `loop_lag_monitor` memperingatkan bila event loop macet lebih dari 3 detik (tanda plugin memblokir).

## Alur perintah

`handle_command` memproses pesan:

1. Mengabaikan pesan yang ditujukan ke akun bot lain di room yang sama.
2. Membuang nick bot di awal pesan, lalu memeriksa **prefix room** (bila diset).
3. `prefix`, `help`, `commands`, `cmdlist` selalu bisa dipakai tanpa prefix.
4. Mencari perintah di `COMMAND_LOOKUP`, memeriksa hak akses, lalu memanggil fungsi perintah.
5. Bila akses ditolak, penolakan dibuat oleh AI (bila tersedia) agar terdengar natural.

`zz_aliases` membungkus `handle_command` agar alias multibahasa diubah menjadi nama asli **sebelum** pemeriksaan hak akses.

## Emoji otomatis

`reply_user` menambah emoji berdasarkan kata kunci balasan (gagal ❌, sukses ✅, restart 🔄, bantuan 🤖) di semua bahasa yang didukung.

## Database (tabel penting)

`owners`, `rooms`, `settings`, `banned_list`, `room_nicks`, `room_ai_config`, `room_weather_cities`, `room_rss_feeds`, `rss_seen`, `holiday_alerts`, `tell_msgs`, `seen_users`, `mod_badwords`, `mod_badnicks`, `cmd_aliases`.
