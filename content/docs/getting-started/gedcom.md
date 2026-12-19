---
title: "1.4 Importing & Exporting GEDCOM 5.5.1 Files"
linkTitle: "1.4 Importing & Exporting GEDCOM 5.5.1 Files"
weight: 4
toc: true
---

GEDCOM is the standard file format for exchanging genealogy data between applications. Stemma Flow treats GEDCOM 5.5.1 as its default and reference format. It can also read and write GEDCOM 7.0; the version is detected on import and chosen explicitly on export.

## Importing a GEDCOM file

You can start an import in two ways:

- From the welcome dashboard, click **Import GEDCOM File**. This creates a new tree from the GEDCOM file.
- With a tree open, choose **File → Import GEDCOM…**. This imports the file into the active tree.

For a new tree, choose the GEDCOM file and a destination path for the new `.db` database. For an existing tree, choose the GEDCOM file to add to the open tree. In both cases, the import runs as a background job: the status bar shows progress and you can cancel it while it runs.

### How import works

- **Dialect detection:** Stemma Flow reads the GEDCOM version from the file header. GEDCOM 5.5.1 is the default, and GEDCOM 7.0 structures are also supported.
- **Tolerant parsing:** Common real-world GEDCOM quirks are handled instead of rejected, including split `CONC`/`CONT` lines, UTF-8 and fallback encodings (Windows-1251 and Latin-1), vendor name tags, shared notes, and both inline and shared sources and media.
- **Single transaction:** The whole import runs in one database transaction. If an error interrupts the import, the transaction is rolled back so the target tree is not left partially imported.
- **Recoverable warnings:** Problems such as dangling pointers, malformed lines, or unsupported tags do not stop the import. Instead they are collected as warnings.

When the import finishes, the status bar reports how many people, families, events, citations, and warnings were imported. If any warnings were logged, the **Import Report** window opens. It shows the detected GEDCOM format, a summary count, and a scrollable list of every warning message so you can review anything that was skipped or adjusted.

### What is imported

GEDCOM import preserves the tree's people, families, parent-child and spouse links, events and facts, dates and places, notes, sources, citations, repositories, media records and links, associations, and custom records such as tasks and groups. Relative media paths are resolved against the GEDCOM file's folder and stored relative to the tree folder when possible.

## Exporting a GEDCOM file

Choose **File → Export GEDCOM…** while a tree is open. Before the file picker appears, the **Export GEDCOM** dialog lets you choose:

- **GEDCOM version:** **5.5.1 (recommended)** is the default; **7.0** is also available. 5.5.1 is the most widely supported format, while 7.0 uses UTF-8 and newer structures.
- **Privacy options:** Living people and private people/facts are excluded by default. You can check **Include living people** and/or **Include private people and facts** to export them.
- **Living-age threshold:** Used only for automatic living detection (default 110 years). Manual living overrides in the tree always take precedence.

Click **Export**, then choose the destination `.ged` file. Existing files at that path are replaced.

### How export works

- **Deterministic output:** Export writes records in a stable order with canonical GEDCOM dates. Exporting the same tree with the same options produces byte-identical output, which makes version control and comparisons reliable.
- **Round-trip data:** People, names, families, events and facts, dates, places, notes, sources, citations, repositories, media, associations, and custom task/group records are written back into GEDCOM.
- **Privacy filtering:** Hidden people, private facts, and family links to excluded people are omitted according to the export options.
- **Streaming and cancellation:** The export streams directly to disk in the background, reports progress in the status bar, and can be cancelled.
- **Audit history excluded:** Change history and draft snapshots are app-only data and are never included in GEDCOM exports. Use a backup or share bundle if you need to move the complete tree.

{{< callout type="info" >}}
GEDCOM is ideal for exchanging data with other genealogy programs. To move a complete Stemma Flow tree with all app-specific data and media, use a [backup](/docs/trees-storage-backups/backups/) or [share bundle](/docs/trees-storage-backups/share-bundles-maintenance/) instead.
{{< /callout >}}

## Next steps

- [2.1 Single-File SQLite Architecture & WAL Mode](/docs/trees-storage-backups/sqlite-wal/)
- [2.3 Creating & Restoring Backups](/docs/trees-storage-backups/backups/)
