---
title: "2.1 Single-File SQLite Architecture & WAL Mode"
linkTitle: "2.1 Single-File SQLite Architecture & WAL Mode"
weight: 1
toc: true
---

## One tree, one database file

Each Stemma Flow tree is stored in a single SQLite database file that you choose and name yourself, for example `family_tree.db`. SQLite is built into the application, so you do not need to install a database server or any extra software.

The database holds the tree's records: people, families, events and facts, sources, citations, repositories, places, media records, notes, tasks, groups, labels, bookmarks, tree-level settings, and — if enabled — audit logs and draft snapshots. Media files themselves stay on disk and are referenced by path (see [2.2 Where Your Data Lives](/docs/trees-storage-backups/data-locations/)).

Stemma Flow tracks its schema version inside the database and updates it automatically when you open a tree created by an older version. Your data is migrated in place. A database created by a newer, incompatible version is rejected rather than opened in an unsafe state.

## WAL mode

Every database connection Stemma Flow opens uses SQLite's Write-Ahead Logging (WAL) mode. WAL lets readers continue working while a write is in progress and makes crash recovery safer.

Because of WAL mode, SQLite creates two temporary sidecar files next to your database while a tree is open:

- `family_tree.db-wal` — recent changes not yet merged into the main database file.
- `family_tree.db-shm` — shared indexing state used by SQLite connections.

These files are normal and expected. Do **not** delete or edit them while the tree is open, and do not copy only the `.db` file while the application is running. Use **File → Backup Tree…** or a share bundle when you want a safe, consistent copy.

Alongside WAL, Stemma Flow configures connections with:

- **Foreign keys enabled**, so relationships between records stay consistent.
- **Synchronous mode NORMAL**, which avoids an extra disk sync on every commit for speed while keeping the database consistent after a crash.
- **A 5-second busy timeout**, so a connection waits briefly if another operation is writing instead of failing immediately.

## Transactions and concurrent work

Writes are grouped into short transactions. A write transaction takes the database writer lock up front, so two operations cannot interleave and leave partial data behind.

The interface keeps one connection for the active tree on the UI thread. Background jobs — GEDCOM import and export, backups, restores, geocoding, and database maintenance — open their own connections on worker threads. The interface stays responsive, and person saves are disabled while a background job is working on the tree.

## Large trees

Trees with more than 50,000 people open in large-tree mode. Instead of loading the full graph and all records at once, the overview provides record counts, indexed name search, paged People and record lists, and focused graphs loaded on demand. Import, export, backups, bookmarks, and the overview continue to work in this mode.

## Practical rules

- Let Stemma Flow open, migrate, and close your databases.
- Do not delete `-wal` or `-shm` files manually while the app is open.
- Do not edit the database with another SQLite tool while the tree is open.
- Create a backup before maintenance operations, and make backups regularly.

## Next steps

- [2.2 Where Your Data Lives](/docs/trees-storage-backups/data-locations/)
- [2.3 Creating & Restoring Backups](/docs/trees-storage-backups/backups/)
- [2.4 Share Bundles & Database Maintenance](/docs/trees-storage-backups/share-bundles-maintenance/)
