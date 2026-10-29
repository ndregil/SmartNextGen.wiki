# Instalasi

## Persyaratan

- Python 3.9 atau lebih baru (disarankan 3.11+)
- Akun XMPP (satu sampai tiga)
- Sistem operasi: Linux, Windows, atau Termux (Android)

## Dependensi

Wajib:

```bash
pip install slixmpp aiohttp requests google-genai
```

Opsional (sesuai fitur yang dipakai):

| Paket | Kegunaan |
|---|---|
| `groq` | Provider AI Groq |
| `openai` | Provider OpenRouter (klien OpenAI-compatible) |
| `mistralai` | Provider AI Mistral |
| `nudenet` `pillow` | Filter gambar lokal (tanpa kirim gambar ke pihak ketiga); Pillow juga dipakai untuk GIF/WebP animasi |
| `edge-tts` | Suara TTS berkualitas lebih baik (cadangan: Google Translate TTS) |
| `psutil` | Info uptime/memori yang lebih akurat |
| `ffmpeg` (program) | Konversi voice note AMR/3GP/AAC/CAF. Termux: `pkg install ffmpeg` |

## Langkah

1. Salin semua file proyek ke satu folder.
2. Letakkan `main.py` di root, semua `cmd_*.py` dan `zz_aliases.py` di folder `plugins/`.
3. Letakkan kamus bahasa di `lang/main/<kode>.json` dan `lang/<nama_plugin>/<kode>.json`.
4. Buat `config.txt` (lihat [Konfigurasi](Konfigurasi)).
5. Jalankan:

```bash
python main.py
```

Folder `data/` dan `filemanager/` dibuat otomatis.

## Menjalankan di latar belakang

```bash
nohup python main.py > bot.log 2>&1 &
```

Atau gunakan `systemd`, `tmux`, atau `screen`.

## Memperbarui

Gunakan `reload <plugin>` untuk memuat ulang plugin tanpa memutus akun, atau `restart all` bila `main.py`/plugin inti berubah.
