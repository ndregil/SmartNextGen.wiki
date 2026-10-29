# Troubleshooting

| Gejala | Penyebab / solusi |
|---|---|
| `Configuration file 'config.txt' not found` | Buat `config.txt` di folder tempat `python main.py` dijalankan. |
| `The primary JID or PASSWORD cannot be empty` | Isi `JID` dan `PASSWORD`. |
| `OSError 101 Network is unreachable` | IPv6 tidak tersedia. Biarkan `USE_IPV6=off`. |
| Login ditolak, bot diam 2 menit | Kredensial salah; bot menunggu 120 detik agar tidak diblokir server. Periksa password. |
| `stream_error conflict` berulang | Resource sama login ganda. Pastikan hanya satu proses bot berjalan. |
| Room tidak ter-join: "ditolak (...)" | `registration-required` (room khusus member), `forbidden` (banned), `not-allowed`. Dilewati sampai restart. |
| "belum ada konfirmasi join (timeout)" | Server MUC lambat; bot mungkin sudah masuk. Dicoba lagi saat reconnect. |
| `loop_lag` muncul | Ada kode yang memblokir event loop (mis. `requests`, `time.sleep`). Pindahkan ke `asyncio.to_thread`. |
| Semua AI gagal | Periksa API key dan kuota; lihat `data/AI.log`. Cek `aiprovider`. |
| Pesan tidak terhapus oleh imgfilter | Bot harus **moderator** dan server mendukung XEP-0425 serta `stanza-id`; kick/ban tetap berjalan. |
| Unggah meme/TTS/gambar gagal | Server tidak menyediakan HTTP Upload (XEP-0363) atau file melebihi batas server. |
| Filter gambar "tidak ada backend" | Isi salah satu API key (Groq/Gemini/Mistral/OpenRouter) atau `pip install nudenet pillow`. |
| Cuaca: "API key" | Isi `WEATHER_API_KEY`. |
| Plugin file manager dilewati | `cmd_filetools` butuh `cmd_filemanager` termuat lebih dulu. |
| `reload` menolak plugin | `cmd_users`, `zz_aliases`, `cmd_reload` butuh `restart all`. |
| Voice note AMR tidak terbaca | Pasang `ffmpeg`. |
| Perintah tidak merespons di room | Cek `prefix` room (`prefix`), dan pastikan AI/room tidak dimatikan bila memakai bahasa alami. |

## Debug

- `DEBUG_XMPP=on` di `config.txt` untuk log XMPP (password disamarkan).
- `gimgfilter debug on` dan setting `mod_flood_debug=1` untuk log moderasi.
- Untuk perintah `restart`/`shutdown`, balasan terkirim lebih dulu lalu aksi dijalankan terpisah (jeda ±2,5 detik).

## .gitignore yang disarankan

```
config.txt
data/
filemanager/
__pycache__/
*.pyc
```
