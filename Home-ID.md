# Smart Next-Gen XMPP Bot

> 🇮🇩 Bahasa Indonesia · [🇬🇧 English](Home-EN)

Bot XMPP multi-akun berbasis **Python + slixmpp** dengan sistem plugin, AI multi-provider, moderasi otomatis, dan dukungan 16 bahasa.

> Versi: `1.0.6 Bulletproof Edition` · © 2026 Ndregil · https://ndregil.eu.org

## Fitur utama

- **Multi-akun**: hingga 3 JID (`jid1`, `jid2`, `jid3`) dalam satu proses.
- **Koneksi tangguh**: Stream Management (XEP-0198), keepalive toleran, supervisor reconnect dengan backoff, join room bertahap dengan retry.
- **AI multi-provider**: Gemini, Groq, OpenRouter, Mistral dengan fallback otomatis, plus perintah bahasa alami.
- **Moderasi**: anti-flood, filter kata/nick terlarang, filter gambar NSFW.
- **Media**: transkripsi voice note, balasan suara (TTS), pembuat gambar, meme.
- **Utilitas**: cuaca, RSS, libur dunia, gempa, seen/tell, terjemahan, pencarian.
- **File manager** (khusus owner): tempat sampah, backup, deploy/rollback plugin.
- **Multibahasa**: id, en, ru, de, fr, ar, hi, zh, jv, es, pt, pl, it, fa, tr, ua.
- **Hot reload** plugin tanpa memutus akun.

## Daftar halaman

| Halaman | Isi |
|---|---|
| [Instalasi](Instalasi) | Persyaratan dan langkah memasang |
| [Konfigurasi](Konfigurasi) | Isi `config.txt` |
| [Arsitektur](Arsitektur) | Struktur proyek dan alur kerja |
| [Hak Akses](Hak-Akses) | Tingkat izin perintah |
| [Daftar Perintah](Daftar-Perintah) | Semua perintah per kategori |
| [Fitur AI](Fitur-AI) | Provider, model, bahasa alami |
| [Moderasi](Moderasi) | Anti-flood, badword, imgfilter |
| [Media dan Suara](Media-dan-Suara) | Voice, TTS, image, meme |
| [Fitur Lainnya](Fitur-Lainnya) | RSS, cuaca, libur, seen, tell, game |
| [Manajer File](Manajer-File) | Perintah owner untuk file |
| [Pengembangan Plugin](Pengembangan-Plugin) | Membuat plugin sendiri |
| [Pemecahan Masalah](Pemecahan-Masalah) | Masalah umum |
