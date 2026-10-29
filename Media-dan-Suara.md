# Media dan Suara

## Voice note → teks (`cmd_voice.py`)

Bot otomatis mentranskripsi voice note di room/PM, lalu **menjawab isinya dengan AI** (tanpa mention). Backend: Groq Whisper, Mistral Voxtral, Gemini (digilir; Gemini terakhir).

| Perintah | Keterangan |
|---|---|
| `transcribe [url]` (`stt`) | Manual; tanpa URL = voice note terakhir di room |
| `voice on\|off\|status` | Respons otomatis per room (admin) |
| `gvoice on\|off\|status` | Global |
| `gvoice backend auto\|groq\|mistral\|gemini` | Pilih backend |
| `gvoice lang auto\|<kode>` | Paksa bahasa ucapan |
| `gvoice maxmb <1-25>` | Batas ukuran file |
| `gvoice reply on\|off` | Matikan = hanya transkrip |
| `gvoice model <backend> <nama>` | Ganti model |

Catatan: voice note terenkripsi OMEMO (`aesgcm://`) tidak bisa ditranskripsi. Format AMR/3GP/AAC/CAF butuh `ffmpeg`.

## Suara (TTS) (`cmd_media.py`)

```
tts halo semuanya
tts -en hello everyone
```

- Backend: `edge-tts` (bila terpasang) lalu Google Translate TTS.
- `ttsreply on|off` (admin room): voice note pengguna dijawab dengan suara.
- Owner: `gtts on|off|status`, `gtts backend auto|edge|google`, `gtts voice <kode> <nama-suara>`, `gtts reply on|off`.
- Cooldown 10 dtk/pengguna; batas teks 400 karakter.

## Pembuat gambar

```
image kucing astronot di bulan
image -l pemandangan gunung      # lebar
image -p poster film             # tegak
```

- Memakai Pollinations (gratis, tanpa API key) dengan filter NSFW `safe=true`.
- Deskripsi disaring dan diterjemahkan ke Inggris oleh AI bot; permintaan tidak pantas ditolak.
- Cooldown 30 dtk/pengguna; maksimal 3 permintaan bersamaan.
- Owner: `gimage on|off|status`, `gimage model <nama>`.

## Meme (`cmd_meme.py`)

`meme list` menampilkan kategori (dank, meirl, wholesome, programmer, anime, cats, gaming, history, science, tech, bug, comics, random). Gambar diunggah lewat HTTP Upload (XEP-0363).

Semua unggahan butuh layanan HTTP Upload di server XMPP.
