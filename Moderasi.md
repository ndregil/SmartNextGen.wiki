# Moderasi

## Anti-flood (`cmd_antiflood.py`)

- Lebih dari **3 pesan per 4 detik** dari satu pengguna → ban otomatis.
- Lebih dari **4 pesan ber-`@` per 3 detik** di satu room (serangan mention massal) → ban.
- Cooldown hukuman 15 detik. Pesan riwayat (delayed) diabaikan.
- Info: `antiflood`.

## Kata dan nick terlarang

Per room (admin) dan global (owner):

```
badword add kata1 kata2      gbadword add kata
badword del kata             gbadword del kata
badword list                 gbadword list
badword on|off               gbadword on|off|defaults on|off|reload
badnick add <pola>           gbadnick add <pola>
```

- Awali/akhiri dengan `*` untuk cocok sebagian (`*kata*`). Awalan `re:` pada nick = regex.
- Pencocokan mengabaikan leet-speak, aksen, huruf berulang, dan huruf yang dipisah spasi (`a n j i n g`).
- Daftar bawaan mencakup banyak bahasa (matikan: `gbadword defaults off`). File opsional `data/badwords.txt` (satu kata per baris) untuk daftar global; muat ulang dengan `gbadword reload`.
- Kata terlarang: **2 peringatan**, lalu kick (jendela 10 menit). Nick terlarang: langsung kick saat join/ganti nick.
- Batas 200 entri per cakupan.

## Filter gambar (`cmd_imgfilter.py`)

Bawaan **mati**. Aktifkan: `gimgfilter on` (owner), lalu per room `imgfilter on|off`.

Alur: URL gambar (HTTP Upload, OOB, atau tautan `.jpg/.png/...`) diunduh dengan aman → diklasifikasi → peringatan/kick/ban, dan pesan dihapus lewat XEP-0425 bila bot moderator dan server mendukung.

| Backend | Keterangan |
|---|---|
| `nudenet` | Model lokal, gambar tidak dikirim ke pihak ketiga |
| `groq`, `gemini`, `mistral`, `openrouter` | Memakai API key bot |
| `auto` | Mencoba berurutan dengan pemblokiran sementara bila gagal |

Pengaturan owner (`gimgfilter`):

```
gimgfilter on|off|status
gimgfilter threshold <0.30-0.95>
gimgfilter level normal|strict
gimgfilter mode warn|kick           # kick; pelanggaran ke-2 dalam 24 jam = ban
gimgfilter backend auto|nudenet|groq|gemini|mistral|openrouter
gimgfilter geminimodel|groqmodel|mistralmodel|openroutermodel <nama>
gimgfilter retract on|off
gimgfilter reply on|off             # balasan ramah untuk gambar aman
gimgfilter caption on|off
gimgfilter log on|off
gimgfilter debug on|off
gimgfilter test <url-gambar>
gimgfilter models
```

Keamanan unduhan: hanya IP publik (anti-SSRF), koneksi dikunci ke IP tervalidasi (anti DNS rebinding), batas 8 MB, maksimal 3 redirect, gambar raksasa ditolak.

Log: `data/imgfilter-YYYY-MM-DD.jsonl` (hanya host + hash URL, disimpan 14 hari).
