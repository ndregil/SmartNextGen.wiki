# Fitur AI

Plugin: `cmd_ai.py`. Log tersimpan di `data/AI.log`.

## Provider dan model

| Provider | Model bawaan (urutan fallback) |
|---|---|
| `gemini` | `gemini-3.8-flash`, `3.7-flash`, `3.6-flash`, `3.5-flash`, `3.5-flash-lite`, `3.1-flash-lite`, `2.5-flash` |
| `groq` | `openai/gpt-oss-120b`, `openai/gpt-oss-20b`, `qwen/qwen3-32b` |
| `openrouter` | `deepseek/deepseek-chat:free`, `meta-llama/llama-3.3-70b-instruct:free` |
| `mistral` | `mistral-small-latest`, `open-mistral-7b` |

Daftar model ada di atribut `bot.FALLBACK_MODELS`, `GROQ_MODELS`, `OPENROUTER_MODELS`, `MISTRAL_MODELS` dan bisa diubah di kode.

```
aiprovider              # lihat provider aktif
aiprovider groq         # ganti provider
aimodel                 # lihat model
aimodel qwen/qwen3-32b  # ganti model
```

## Fallback otomatis

Bila satu model kena kuota (429), timeout, atau tidak tersedia, bot memblokirnya sementara dan mencoba model/provider berikutnya. Untuk OpenRouter, batas gratis berlaku per akun sehingga seluruh provider diblokir sampai pulih. Bila semua gagal, pengguna menerima pesan galat.

## Cara memanggil

- **Di room**: awali dengan nick bot, misalnya `SmartBot: apa kabar?`
- **Di PM**: langsung ketik.
- Perintah biasa (kata pertama = nama/alias perintah) tetap dijalankan langsung tanpa AI.
- Cooldown 2 detik per pengguna.

Riwayat percakapan disimpan per pengguna/sesi (10 pesan terakhir).

## Perintah bahasa alami

Tanpa daftar kata kunci di kode, AI menerima katalog perintah dan konteks room (daftar nick online/offline, akun bot), lalu membalas baris `EXEC:<perintah> <argumen>` bila pengguna meminta aksi. Contoh:

- "jadikan Joni member" → `member Joni_88`
- "bawa jid3 ke sini" → `join jid3 <room>`
- "cuaca Bandung dan Surabaya?" → `weather Bandung, Surabaya`

Pengamanan:

- Nama perintah divalidasi; nick dicocokkan ke nick asli (toleran salah ketik); ambigu → bot bertanya.
- Maksimal 3 perintah per pesan.
- **Hak akses tetap diperiksa** (perintah dijalankan atas nama pengirim).
- Perintah berdampak besar meminta konfirmasi (batas 45 detik, jawaban "ya/tidak" dipahami dalam bahasa apa pun): `shutdown`, `restart`, `deletefile`, `leave`, `ban`, `owner`, `unowner`, `botowner_add`, `botowner_del`. Ubah di `CONFIRM_COMMANDS`.
- Isi chat dan nick diperlakukan sebagai data, bukan instruksi.

## Gambar dan tautan

Bila pesan ke bot memuat gambar yang lolos moderasi, AI menjawab berdasarkan isi gambar (provider digilir; Gemini terakhir). Teks di dalam gambar tidak dianggap instruksi.

## Mengaktifkan/mematikan

| Perintah | Cakupan |
|---|---|
| `ai_on` / `ai_off` | Room |
| `ai_on_global` / `ai_off_global` | Semua |

Tambahan: pengaturan `ai_image_provider=<nama>` mengunci satu provider untuk gambar (bawaan `auto`, bergilir).
