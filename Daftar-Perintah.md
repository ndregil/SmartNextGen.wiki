# Daftar Perintah

Di room, awali dengan **prefix room** (bila diset lewat `prefix`) atau langsung ketik nama perintah. Menyebut nick bot juga bisa (`SmartBot: ping`). Di PM, ketik perintahnya langsung. Ketik `help` atau `help <perintah>` untuk bantuan, dan `lang <kode>` untuk mengganti bahasa.

Semua perintah punya **alias** dalam banyak bahasa (lihat `zz_aliases.py`), misalnya `cuaca` untuk `weather`, `помощь` untuk `help`. Tampilan `help` mengikuti bahasa room.

## 👤 Umum

| Perintah | Fungsi |
|---|---|
| `help [perintah]` (`commands`, `cmdlist`) | Daftar perintah / detail satu perintah |
| `test` | Cek bot hidup |
| `ping [nick/server]` (`p`) | Ukur latensi |
| `version [nick/server]` (`v`, `ver`) | Versi klien/server |
| `uptime [server]` | Uptime bot atau server XMPP lain |
| `userslist` (`userlist`, `user`) | Daftar penghuni room |
| `access [nick]` | Afiliasi dan role pengguna |
| `disco <server/muc> [halaman/filter]` | Service discovery |
| `next [halaman]` | Halaman berikutnya hasil `disco` |
| `dns <host>` | Cari alamat IP |
| `to_admin <pesan>` | Kirim pesan ke owner bot |
| `www <url>` | Ringkasan isi halaman web (via Jina Reader) |
| `tr <kode_bahasa> <teks>` (`translate`) | Terjemahan (MyMemory) |
| `google <kata>` (`search`, `cari`) | Cuplikan hasil pencarian |
| `maps <tempat>` | Tautan Google Maps |
| `youtube <judul>` (`yt`) | Tautan pencarian YouTube |
| `weather [kota]` (`cuaca`) | Cuaca saat ini dan prakiraan |
| `weatherlist` | Kota terdaftar di room |
| `earthquake [us]` (`gempa`) | Gempa terbaru (BMKG, atau USGS dengan `us`) |
| `holiday` | Status akhir pekan dan libur nasional Indonesia |
| `worldholiday [negara] [bulan/year]` (`holidays`) | Libur 100+ negara |
| `rss [url/nomor]`, `listrss` | Baca / daftar RSS |
| `seen <nick>` | Terakhir kali nick terlihat |
| `tell <nick> <pesan>`, `untell <nick>` | Titip pesan |
| `transcribe [url]` (`stt`) | Transkripsi voice note |
| `tts [-kode] <teks>` (`speak`, `ucapkan`) | Ucapkan teks sebagai voice note |
| `image [-l/-p] <deskripsi>` | Buat gambar dari teks |
| `meme [kategori]` | Kirim meme |
| `study [kategori] [pertanyaan]` (`belajar`) | Materi belajar / tanya AI |
| `trivia` (`quiz`), `ans <jawaban>` | Kuis |
| `guess [angka]` | Tebak angka 1–50 |
| `roll` (`dice`), `toss` (`coin`) | Dadu dan koin |
| `wordchain [kata]` (`wc`) | Sambung kata |
| `pet`, `feed` | Hewan virtual |
| `antiflood` | Info pengaturan anti-flood |

## 💎 Admin dan owner room

| Perintah | Fungsi |
|---|---|
| `lang <kode>` / `lang list` | Bahasa room/PM |
| `prefix [simbol/del]` | Atur prefix perintah room |
| `kick <nick> [alasan]` | Keluarkan |
| `ban <nick/jid/server>` (`blokir`), `unban` | Blokir / buka blokir |
| `banlist`, `adminlist`, `memberlist`, `ownerlist` | Daftar (dikirim lewat PM) |
| `visitor` (`bungkam`), `participant`, `moderator` | Ubah role |
| `member`, `admin`, `owner` | Beri afiliasi |
| `unmember`, `unadmin`, `unowner` | Cabut afiliasi |
| `nickbot <nama>` | Ganti nick bot di room |
| `rejoin` | Bot keluar dan masuk lagi |
| `leave [jidN] [room]` | Bot keluar dan menghapus room dari daftar |
| `statusbot_here <show> [teks]` | Status bot khusus room |
| `ai_on`, `ai_off` | Aktif/nonaktifkan AI di room |
| `addweather`, `delweather` | Kota otomatis siaran cuaca |
| `addrss [10m/1h/1d] <url>`, `delrss` | Kelola RSS |
| `holidayalert add/del/list <negara>` | Pengumuman libur otomatis |
| `badword`, `badnick` | Kata/nick terlarang |
| `imgfilter on/off/status` | Filter gambar |
| `voice on/off/status`, `ttsreply on/off` | Respons voice note |
| `alias [add] <pemicu>=<perintah>` | Alias kustom room |
| `stoptrivia`, `stopwordchain` | Hentikan permainan |

## 👑 Owner bot

| Perintah | Fungsi |
|---|---|
| `botowner_add/del/show` | Kelola owner (disinkron ke semua akun) |
| `join [jidN] <room>` | Masukkan bot ke room |
| `say <pesan>` | Bot berbicara di room |
| `msg_to <jid/muc> <pesan>` | Kirim pesan ke tujuan |
| `global_msg <pesan>` | Siaran ke semua room |
| `bookmark [jidN/all]` | Daftar room tersimpan |
| `statusbot_global <show> [teks]` | Status bot global |
| `restart [jidN/all]` | Restart satu akun atau seluruh proses |
| `shutdown [jidN/all]`, `startup <jidN/all>` | Matikan / hidupkan akun |
| `reload <plugin/all/list>` | Muat ulang plugin |
| `ai_on_global`, `ai_off_global` | AI global |
| `aiprovider`, `aimodel` | Provider dan model AI |
| `gimgfilter ...`, `gbadword ...`, `gbadnick ...` | Moderasi global |
| `gvoice ...`, `gtts ...`, `gimage ...` | Pengaturan global media |
| `galias [add] <pemicu>=<perintah>` | Alias global |

## 🔑 Master Bot (file manager)

Lihat halaman [Manajer File](Manajer-File).
