# File Manager

Plugins: `cmd_filemanager.py` and `cmd_filetools.py` (**requires** `cmd_filemanager`). For JIDs in `DEFAULT_OWNERS` in `config.txt` only. Starting location: the `filemanager/` folder.

## Basics

| Command | Function |
|---|---|
| `cd [path]`, `back` | Change/go up a folder |
| `catfile <file>` | Show the first 2000 bytes |
| `mkdir <folder>` | Create a folder |
| `download <url> [name]` | Download to `filemanager/downloads` (200 MB limit) |
| `upload <file>` | Upload a file via HTTP Upload |
| `deletefile [-f] <file>` | Move to trash; `-f` = permanent |
| `renamefile`, `movefile`, `copyfile` | Manage files |
| `zip`, `unzip`, `tar`, `untar` | Archives (archive contents are checked) |
| `trash [empty\|days <n>]`, `undelete <number/id>` | Trash bin (auto-cleaned after 7 days) |
| `fmroot [add\|del\|clear] [folder]` | Restrict access to specific folders |
| `audit [n]` | Latest logged operations |

## Advanced

| Command | Function |
|---|---|
| `find <pattern> [folder]` | Search file names (`*` `?` allowed) |
| `grep <text> [-p <path>]` | Search text inside files |
| `tree [folder] [depth]` | Folder structure |
| `du [path]`, `df` | Size and disk space |
| `head`/`tail <file> [lines]` | Start/end of a file |
| `hash <file> [md5\|sha1\|sha256\|sha512]` | Checksum |
| `writefile [-a] <file> <text>` | Write a file (`\n` = new line) |
| `edit <file> replace <old> => <new>` | Replace text |
| `edit <file> line\|insert\|delete <n> ...` | Edit by line |
| `backup [full] [send]` | Backup `data/*.db`, `plugins`, `lang` (`full` adds `config.txt`) |
| `backup auto <1h\|12h\|1d\|off>` | Automatic backup |
| `deploy <url> [name] [sha256=<hex>]` | Install/replace a plugin from a URL then reload; on failure it is restored |
| `rollback <plugin> [number\|list]` | Go back to a previous version |
| `inbox on\|off\|status` | Save files the owner sends via PM into `filemanager/inbox` |

## Security

- `config.txt` and `data/*.db` are protected from delete/move/rename/write.
- Sensitive files (`config.txt`, `*.db`, `.env`, keys) can only be opened in **PM**; values such as passwords/tokens are masked.
- `deploy` rejects files without `register(bot)` or with syntax errors.
- A `backup full` contains passwords, so it must not be sent over chat.
- Heavy operations run in separate threads. All operations are logged in `data/filemanager-audit.jsonl`.
