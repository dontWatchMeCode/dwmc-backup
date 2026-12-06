# How It Works

## How Backups Work

The first `backup` command creates a full archive and `backup.snar`, the GNU tar snapshot metadata file. Each later command uses that metadata to create an incremental archive containing changes since the previous backup.

Archives are written as:

```text
BACKUP_DIR/snapshots/backup_<unix-timestamp>.tar.gz
```

Treat `backup.snar` and every archive in `snapshots/` as one backup set. Do not delete an intermediate archive: later restore points depend on the complete chain.

## How Restore Works

Run the restore command and select an archive in `fzf`:

```sh
deno task run restore
```

The program then:

1. Deletes any existing `BACKUP_DIR/restore` directory.
2. Recreates the restore directory.
3. Extracts archives in order, from the first backup through the selected backup.
4. Leaves the recovered tree under `BACKUP_DIR/restore` for inspection or manual copying.

The source directory is not modified. Always inspect the restored data before replacing live files.

## Backup Directory Layout

```text
BACKUP_DIR/
|-- backup.snar
|-- snapshots/
|   `-- backup_<unix-timestamp>.tar.gz
|-- restore/
|-- _backup.log
`-- _error.log
```

- `backup.snar`: state used to create the incremental chain
- `snapshots/`: compressed backup archives
- `restore/`: reconstructed files from the latest restore operation
- `_backup.log`: backup and restore activity
- `_error.log`: runtime errors and stack traces

## Operating Notes

- Run only one backup at a time. Concurrent runs can corrupt snapshot state or overwrite archives created in the same second.
- Back up the entire `BACKUP_DIR`, including `backup.snar`, when copying a backup set elsewhere.
- The project does not provide scheduling, retention, pruning, encryption, remote storage, archive verification, or locking.
- Regularly perform test restores and verify the recovered files.
- Review `_error.log` after a failed operation.
