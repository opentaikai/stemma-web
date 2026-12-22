---
title: "2.3 Creating & Restoring Backups"
linkTitle: "2.3 Creating & Restoring Backups"
weight: 3
toc: true
---

Backups package a consistent snapshot of your tree database and all referenced media files into a single ZIP archive. Restoring a backup always creates a new tree, so it never overwrites your active database.

## Creating a backup

1. Open the tree you want to back up.
2. Choose **File → Backup Tree…**.
3. Choose where to save the archive. The default filename is `<tree>-backup-YYYYMMDD-HHMMSS.zip`, based on the database filename and the current local time.
4. Wait for the background job to finish. The status bar reports how many media files were included and whether any were missing. Person saves and menu actions that need to write to the tree are disabled while the backup job is running.

### What is inside a backup archive

| Entry | Contents |
|---|---|
| `tree.db` | A consistent SQLite snapshot of the tree database taken with SQLite's online backup API |
| `manifest.toml` | Backup format and version, creation time, app version, schema version, database entry name, and the list of media records |
| `media/…` | Copies of the referenced media files that exist on disk, named `<record-id>_<filename>` |

Additional details:

- A media file referenced by several records is stored only once in the archive.
- Missing media files do not abort the backup. They are recorded in the manifest as missing, and the status message shows how many were missing.
- The snapshot includes the complete tree database, so audit logs and draft snapshots are included in backups.
- The archive does not include `config.toml`, the recent-trees list, or the map tile cache.

## Restoring a backup

Use either:

- **File → Restore Backup…** while a tree is open, or
- **Restore Backup…** on the welcome dashboard.

Then:

1. Choose the backup ZIP archive.
2. Choose the destination path for the restored database. The suggested filename follows `<archive>-restored-YYYYMMDD-HHMMSS.db`.
3. Wait for the background job to finish. The restored tree is validated, migrated to the current schema if needed, and opened automatically.

### How restore handles data

- **Always a new tree:** Restore never overwrites an existing database. It refuses to continue if the destination database file or its media folder already exists. Your original tree files are not modified.
- **Media extraction:** Media files are extracted next to the restored database into a folder named `<restored-db-stem>_media/`. Paths inside the restored database are rewritten relative to that folder, so the restored tree stays portable.
- **Validation:** The archive manifest and format are checked, the database is opened and migrated if necessary, and SQLite's `quick_check` must pass before the restored tree is accepted.
- **Rejected archives:** Malformed archives, backups with a newer format or schema version than the app supports, and archives containing unsafe media paths are rejected.
- **Missing media:** Media that was already missing when the backup was created keep their original stored paths and remain visible as missing in the Media view.
- **Cleanup on failure:** If restore fails partway through, any partially written database or media folder is removed.

## Recommendations

- Back up your trees regularly and keep backup archives on a separate drive or location.
- Create a backup before running index rebuilds, database compression, or semantic repairs.
- Use backups or [share bundles](/docs/trees-storage-backups/share-bundles-maintenance/) to move a complete tree. Use [GEDCOM export](/docs/getting-started/gedcom/) only when you want data for another genealogy program.

## Next steps

- [2.4 Share Bundles & Database Maintenance](/docs/trees-storage-backups/share-bundles-maintenance/)
