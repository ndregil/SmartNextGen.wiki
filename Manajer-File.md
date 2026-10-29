# File Manager

Plugin: `cmd_filemanager.py` dan `cmd_filetools.py` (**butuh** `cmd_filemanager`). Hanya untuk JID di `DEFAULT_OWNERS` pada `config.txt`. Lokasi awal: folder `filemanager/`.

## Dasar

| Perintah | Fungsi |
|---|---|
| `cd [path]`, `back` | Pindah/naik folder |
| `catfile <file>` | Tampilkan 2000 byte pertama |
| `mkdir <folder>` | Buat folder |
| `download <url> [nama]` | Unduh ke `filemanager/downloads` (batas 200 MB) |
| `upload <file>` | Unggah file lewat HTTP Upload |
| `deletefile [-f] <file>` | Pindah ke tempat sampah; `-f` = permanen |
| `renamefile`, `movefile`, `copyfile` | Kelola file |
| `zip`, `unzip`, `tar`, `untar` | Arsip (isi arsip diperiksa) |
| `trash [empty\|days <n>]`, `undelete <nomor/id>` | Tempat sampah (bersih otomatis setelah 7 hari) |
| `fmroot [add\|del\|clear] [folder]` | Batasi akses ke folder tertentu |
| `audit [n]` | Catatan operasi terakhir |

## Lanjutan

| Perintah | Fungsi |
|---|---|
| `find <pola> [folder]` | Cari nama file (boleh `*` `?`) |
| `grep <teks> [-p <path>]` | Cari teks dalam file |
| `tree [folder] [kedalaman]` | Struktur folder |
| `du [path]`, `df` | Ukuran dan ruang disk |
| `head`/`tail <file> [baris]` | Awal/akhir file |
| `hash <file> [md5\|sha1\|sha256\|sha512]` | Checksum |
| `writefile [-a] <file> <teks>` | Tulis file (`\n` = baris baru) |
| `edit <file> replace <lama> => <baru>` | Ganti teks |
| `edit <file> line\|insert\|delete <n> ...` | Edit per baris |
| `backup [full] [send]` | Cadangan `data/*.db`, `plugins`, `lang` (`full` + `config.txt`) |
| `backup auto <1h\|12h\|1d\|off>` | Cadangan otomatis |
| `deploy <url> [nama] [sha256=<hex>]` | Pasang/ganti plugin dari URL lalu reload; gagal = dikembalikan |
| `rollback <plugin> [nomor\|list]` | Kembali ke versi sebelumnya |
| `inbox on\|off\|status` | Simpan file yang dikirim owner lewat PM ke `filemanager/inbox` |

## Keamanan

- `config.txt` dan `data/*.db` dilindungi dari hapus/pindah/ganti nama/tulis.
- File sensitif (`config.txt`, `*.db`, `.env`, kunci) hanya bisa dibuka lewat **PM**; nilai seperti password/token disamarkan.
- `deploy` menolak file tanpa `register(bot)` atau dengan sintaks salah.
- `backup full` berisi password, sehingga tidak boleh dikirim lewat chat.
- Operasi berat berjalan di thread terpisah. Semua operasi dicatat di `data/filemanager-audit.jsonl`.
