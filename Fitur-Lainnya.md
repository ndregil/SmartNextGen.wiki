# Fitur Lainnya

## RSS (`cmd_rss.py`)

Mendukung RSS 2.0/1.0/0.9x, Atom, dan JSON Feed. URL boleh tanpa skema, `feed://`, atau alamat situs biasa (feed ditemukan otomatis).

```
addrss https://contoh.com/feed          # siaran hanya berita BARU
addrss 30m https://contoh.com/feed      # kirim 3 berita terbaru tiap 30 menit
delrss 2                                # hapus berdasarkan nomor atau URL
listrss
rss [url/nomor]
```

- Interval kustom: 5 menit – 7 hari (`10m`, `1h`, `1d`).
- Maksimal 10 feed per room. Unduhan aman (anti-SSRF, batas 2 MB).
- Berita diterjemahkan otomatis ke bahasa room oleh AI. Matikan: setting `rss_translate=0` (global) atau `rss_tr_<room>=0`.
- Panjang cuplikan: setting `rss_snippet` (0–400, bawaan 150). Interval bawaan tanpa jadwal: `rss_interval` (bawaan 1800 dtk).

## Cuaca (`cmd_weather.py`)

Butuh `WEATHER_API_KEY` (OpenWeatherMap). `weather Bandung, Surabaya`. Siaran otomatis tiap 4 jam untuk kota yang ditambah dengan `addweather` (kota "Jakarta" bawaan tidak disiarkan).

## Libur dunia (`cmd_worldholiday.py`)

Sumber: Nager.Date (gratis, tanpa key).

```
worldholiday                 # 5 libur mendatang negara bawaan (ID)
worldholiday jepang          # nama atau kode ISO
worldholiday jp 5            # libur bulan Mei
worldholiday jp year         # semua libur tahun ini
worldholiday today           # negara yang libur hari ini
worldholiday world           # 7 hari ke depan
worldholiday countries
holidayalert add|del|list <negara>   # pengumuman otomatis tiap pagi (maks 5 negara/room)
```

Setting: `holiday_country` (negara bawaan), `holiday_alert_hour` (jam pengumuman, bawaan 7).

## Info (`cmd_info.py`)

- `earthquake` / `gempa`: BMKG; `earthquake us` untuk USGS.
- Siaran otomatis gempa M ≥ 5.0 (cek tiap 10 menit), pengumuman hari Minggu dan libur nasional pukul 07:00.

## Seen dan Tell

- `seen <nick>`: kapan terakhir terlihat (pesan/masuk/keluar/ganti nick). Setting `seen_store_msg=0` agar isi pesan tidak disimpan. Data disimpan 180 hari.
- `tell <nick> <pesan>`: disampaikan saat nick bicara atau masuk room lagi (maks 300 karakter, 10 pesan per target, kedaluwarsa 30 hari). `untell <nick>` membatalkan.

## Alias kustom (`cmd_alias.py`)

```
galias add pg=ping        # owner, semua room
alias add t=test          # admin, hanya room ini
alias del t
alias list
```

Pemicu tidak boleh sama dengan nama perintah, tidak tampil di `help`, dan tidak menaikkan hak akses.

## Pengelolaan akun (`cmd_admin.py`)

`restart jid2`, `shutdown jid3`, `startup jid3`, `join jid2 room@conference.server`. `restart all` memulai ulang seluruh proses (memuat ulang kode).

## Reload plugin (`cmd_reload.py`)

```
reload rss        # atau reload cmd_rss
reload all
reload list
```

Kode diperiksa dulu (sintaks dan import); bila gagal, plugin lama tetap berjalan. Tidak bisa di-reload: `cmd_users`, `zz_aliases`, `cmd_reload` (gunakan `restart all`).

## Game dan belajar

`trivia`/`ans`, `guess`, `roll`, `toss`, `wordchain`, `pet`, `feed`, `study`. Pertanyaan `study` dengan teks diteruskan ke AI.
