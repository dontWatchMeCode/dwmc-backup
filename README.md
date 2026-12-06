# Dwmc Backup

> **Warning:** This project is a prototype and is not ready for production use. Test your backups and restores before relying on it for important data.

Dwmc Backup is a Deno command-line tool for creating compressed incremental filesystem backups and restoring a selected backup point. The first backup is full; each later backup uses GNU tar snapshot metadata to store changes since the previous backup.

## Usage

Requires a Unix-like system with [Deno](https://deno.com/), GNU `tar`, `pigz`, and `fzf` on `PATH` (`sudo apt install tar pigz fzf` on Debian or Ubuntu).

Create `~/.dwmc-backup.conf` with absolute paths:

```toml
SOURCE_DIR = '/home/user/documents'
BACKUP_DIR = '/mnt/backups/documents'
```

Then run from the repository:

```sh
deno task run backup
deno task run restore
```

`deno task compile` builds `dwmc-backup.bin`, which still needs GNU tar, `pigz`, and `fzf`.

- [How it works](docs/how-it-works.md): the incremental chain, restore, backup directory layout, and operating notes.
- [Build or run with Docker](docs/docker.md): the container helper and its limits.

## License

Licensed under the [MIT License](LICENSE).
