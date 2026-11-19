**English** · [Español](Backup-es)

# Backup

CyberNotes keeps notes, folders, metadata and images on the device, so a backup is a single portable file you control. Export, import and the automatic backups all live in **Settings → Backup & Data**.

## Export

| Format | Contents |
|---|---|
| **Markdown** | Plain text with markdown formatting |
| **HTML** | Styled HTML document |
| **JSON** | Full backup with all metadata |

The JSON export is the one to keep as a backup: it carries all folders and notes, and the images are included in the same file, so it stays portable between machines.

## Import

1. Go to Settings → Backup & Data → **Import**
2. Select the JSON backup file
3. A snapshot of the current database is saved before the import
4. The notes and folders in the file are **merged** into your library; existing notes are kept

To replace the library with a backup instead of merging, use **Restore…** in the automatic backups list.

## Automatic backups

| Setting | Options / Default |
|---|---|
| **Automatic backup** | On by default |
| **Frequency** | Every 6 hours, 12 hours, daily (default) or weekly |
| **Copies kept** | 1, 3 (default), 5 or 7; the oldest ones are deleted automatically |
| **Backups folder** | Any folder (default: inside the CyberNotes data folder) |

Each automatic backup is a single portable JSON file that carries the database and the images together. Use **Back up now** to create a copy immediately and **Restore…** to recover a backup from inside the app.

## What a backup does not include

Version history snapshots are stored locally and are **not** part of the JSON backups. See [Editing](Editing) for how snapshots work.

## Related

- [Settings](Settings) — the Data Management section and the database details
- [Editing](Editing) — version history and snapshots
- [Installation & Setup](Installation-and-Setup) — where notes and images are stored
