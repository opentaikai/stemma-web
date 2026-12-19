---
title: "2.4 Share Bundles & Database Maintenance"
linkTitle: "2.4 Share Bundles & Database Maintenance"
weight: 4
toc: true
---

## Share bundles

A share bundle is a portable folder containing a snapshot of a tree, its media files, a manifest, and a short README. It is designed for copying a complete tree to a USB drive or another computer.

### Creating a share bundle

1. Open the tree and choose **Tools → Share Bundle…**.
2. Enter a **Bundle name**.
3. Optionally check **Include research audit history and change explanations**. This is off by default.
4. Click **Create bundle…** and choose a destination folder.

Stemma Flow creates a new folder named `<name>-share-<timestamp>` inside the chosen directory. It refuses to overwrite an existing bundle folder. The current tree is not modified.

{{< callout type="warning" >}}
A share bundle contains the complete tree, including private and living people. Share it only with trusted recipients.
{{< /callout >}}

### What is inside a share bundle

- `<name>.db` — a consistent snapshot of the tree database with media paths rewritten relative to the bundle.
- `media/` — copies of referenced media files that exist on disk. Files shared by several records are copied once.
- `share-manifest.toml` — format/version metadata, the audit inclusion choice, and media entries. It does not contain your original source paths.
- `README.txt` — a short explanation of how to open the bundled database and keep the media folder beside it.

Missing media files are represented as placeholder paths under `missing/` in the bundle database and are marked as missing in the manifest. The bundled database remains usable, and the missing files stay visible as missing in the Media tab.

### Audit history in share bundles

Research audit history and draft snapshots can contain sensitive notes. They are excluded by default: when the checkbox is off, those tables are cleared in the bundled database and the manifest records that history was not included. Check the option if you are sharing with a research collaborator who needs the change history.

To use a share bundle, open `<name>.db` in Stemma Flow and keep the `media/` folder next to it.

## Database maintenance

**Tools → Database Tools…** provides on-demand SQLite maintenance for the active tree. While a maintenance operation runs, a blocking progress panel is shown so no edits can happen at the same time.

### Integrity check

Runs SQLite's full `PRAGMA integrity_check` plus `PRAGMA foreign_key_check`. It is read-only, needs no confirmation, and reports either that the database is healthy or lists the integrity issues, foreign-key violations, page counts, free pages, and elapsed time.

### Rebuild indexes

Rebuilds every index with `REINDEX` and refreshes query-planner statistics with `ANALYZE`. This can improve query performance after large imports or changes. The action asks for confirmation and offers **Back up first**, which is enabled by default. The result shows how many indexes were rebuilt and the elapsed time.

### Compress database

Checkpoints the WAL and runs `VACUUM` to rebuild the database file and reclaim free pages. Compression needs temporary disk space roughly the size of the database and can take time on a large tree. The action asks for confirmation and also offers **Back up first** by default. The result reports before and after sizes, space saved, and elapsed time.

### Semantic data check

The Database Tools window also includes **Check and repair…** for the semantic data check. Unlike SQLite's integrity check, this scans for structural problems SQLite cannot see, such as:

- dangling links and optional references
- missing fact or role definitions
- invalid child relationship (pedigree) values
- a dangling root person
- place hierarchy cycles
- invalid coordinates
- self-parent child links

The check opens a separate preview window listing the issues. Only unambiguous repairable categories can be selected for automatic repair, and the window shows a sample of what will change. Automatic repair creates a full tree backup first, applies the selected fixes in one transaction, and rescans afterwards. Ambiguous issues remain review-only and stay in **Research → Problems** or are handled by DataClean and PlaceClean.

### Maintenance vs. data cleanup

Database maintenance works on SQLite storage and record integrity. DataClean and PlaceClean are separate tools for normalizing names and places; they are covered in later chapters.

## Next steps

- Return to [2. Trees, Storage & Backups](/docs/trees-storage-backups/).
- Continue to [3. Interactive Graph & Navigation](/docs/) once that chapter is available.
