# Konfigurasi

Semua pengaturan ada di `config.txt` (format `KUNCI=nilai`, baris berawalan `#` diabaikan).

## Contoh

```ini
# Akun utama (wajib)
JID=bot@example.org
PASSWORD=rahasia
DEFAULT_NICK=SmartBot

# Akun tambahan (opsional)
JID2=bot2@example.org
PASSWORD2=rahasia2
DEFAULT_NICK2=SmartBot2
JID3=
PASSWORD3=
DEFAULT_NICK3=

RESOURCE=SmartNextGen
DEFAULT_STATUS=online Siap membantu
DEFAULT_LANG=id

DEFAULT_ROOMS=ruang1@conference.example.org,ruang2@conference.example.org
DEFAULT_OWNERS=admin@example.org

GEMINI_API_KEY=
GROQ_API_KEY=
OPENROUTER_API_KEY=
MISTRAL_API_KEY=
WEATHER_API_KEY=

STREAM_MANAGEMENT=on
USE_IPV6=off
DEBUG_XMPP=off
```

## Daftar kunci

| Kunci | Keterangan |
|---|---|
| `JID`, `PASSWORD` | Akun utama. **Wajib**; bot berhenti bila kosong. |
| `JID2`/`PASSWORD2`, `JID3`/`PASSWORD3` | Akun tambahan, login dengan jeda 3 dan 6 detik. |
| `DEFAULT_NICK`, `DEFAULT_NICK2`, `DEFAULT_NICK3` | Nick bot per akun di room. |
| `RESOURCE` | Awalan resource; ditambah 5 karakter acak tiap start. Bawaan `SmartNextGen`. |
| `DEFAULT_STATUS` | Status presence. Boleh diawali `online`, `chat`, `away`, `xa`, `dnd` (contoh `dnd Sibuk`). |
| `DEFAULT_LANG` | Bahasa bawaan (`id`, `en`, `ru`, `de`, `fr`, `ar`, `hi`, `zh`, `jv`, `es`, `pt`, `pl`, `it`, `fa`, `tr`, `ua`). |
| `DEFAULT_ROOMS` | Daftar room dipisah koma. **Hanya JID1** yang membaca nilai ini ke database. |
| `DEFAULT_OWNERS` | Daftar JID owner dipisah koma. |
| `GEMINI_API_KEY`, `GROQ_API_KEY`, `OPENROUTER_API_KEY`, `MISTRAL_API_KEY` | Kunci provider AI. Isi minimal satu. |
| `WEATHER_API_KEY` | Kunci OpenWeatherMap untuk perintah cuaca. |
| `STREAM_MANAGEMENT` | `off` untuk mematikan XEP-0198. Bawaan `on`. |
| `USE_IPV6` | `on` bila jaringan mendukung IPv6. Bawaan `off` (menghindari error di Termux/seluler). |
| `DEBUG_XMPP` | `on` mencetak log XMPP detail. Data login SASL otomatis disamarkan. |

## Penyimpanan

- Database per akun: `data/botsettings_<jid>.db` (SQLite) berisi owner, room, nick, bahasa, prefix, pengaturan plugin.
- Pengaturan bersama file manager: `filemanager/fm_settings.json`.
- Log: `data/AI.log`, `data/imgfilter-YYYY-MM-DD.jsonl`, `data/filemanager-audit.jsonl`.

> **Keamanan:** `config.txt` berisi password dan API key. Jangan commit ke GitHub. Tambahkan `config.txt`, `data/`, dan `filemanager/` ke `.gitignore`.
