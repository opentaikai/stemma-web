---
title: "1.3 Welcome Dashboard & Creating Your First Tree"
linkTitle: "1.3 Welcome Dashboard & Creating Your First Tree"
weight: 3
toc: true
---

## The welcome dashboard

When Stemma Flow starts, it checks the most recently used tree. If that database still loads, the tree opens automatically. If no tree is available, or the last database no longer loads, the app shows the welcome dashboard.

The dashboard offers four actions:

- **+ Create New Family Tree** — creates a new, empty tree in a new SQLite database file.
- **Open Tree** — opens an existing `.db` or `.sqlite` tree database.
- **Import GEDCOM File** — imports a GEDCOM file into a new tree database.
- **Restore Backup…** — restores a Stemma Flow backup ZIP into a new tree.

### Recent trees

Databases you open or import are remembered as recent trees:

- Up to 8 recent trees are listed on the dashboard.
- The most recently used tree appears first, and duplicates are collapsed into one entry.
- Clicking an entry reopens that database.
- Entries whose file no longer loads are removed automatically.
- Recent trees are also available under **File → Recent**.
- The most recent entry is the tree that reopens automatically on the next launch.

## Creating your first tree

1. Click **+ Create New Family Tree** on the welcome dashboard. You can also choose **File → New Family Tree…**.
2. Choose where to save the database and give it a `.db` or `.sqlite` filename, for example `family_tree.db`. The suggested location is your Documents folder.
3. Click **Create**. Stemma Flow creates the database with the current schema and opens the empty Graph view in Focus mode immediately.

If the native save dialog does not appear on Linux, use the in-app path field in the dialog and click **Create**. The two dialogs work the same way.

Once the tree is open, you can start in either of two ways:

- Switch to the **People** view and click **+ Add Independent Person** to create your first person. A new person starts as an unnamed draft and can be filled in with names, facts, and family links.
- Choose **File → Import GEDCOM…** to populate the tree from an existing GEDCOM file. See [1.4 Importing & Exporting GEDCOM 5.5.1 Files](/docs/getting-started/gedcom/).

## The active tree and File menu

While a tree is open, the status bar shows **Active Tree: `<filename>`** on the right. The **File** menu contains the main tree commands:

- **New Family Tree…** — create another new tree.
- **Open Tree…** — open an existing database.
- **Import GEDCOM…** — import a GEDCOM file into the active tree, or create a new tree from one if no tree is open.
- **Export GEDCOM…** — export the active tree; available once a tree is open.
- **Backup Tree…** / **Restore Backup…** — back up or restore a tree (see [2.3 Creating & Restoring Backups](/docs/trees-storage-backups/backups/)).
- **Recent** — reopen a recently used tree.
- **Close Tree** — close the active database and return to the welcome dashboard. Your data stays saved on disk.
- **Settings…** — open appearance, language, and place/map settings.
- **Quit** — exit Stemma Flow.

The **Help** menu offers **About Stemma Flow…** and **Report a Bug…**.

## Opening an existing tree

Use **Open Tree** on the dashboard or **File → Open Tree…** and choose a `.db` or `.sqlite` file. The database is validated before it opens. Trees created by older versions are upgraded automatically. Databases created by a newer, incompatible version are rejected.

## Next steps

- [1.4 Importing & Exporting GEDCOM 5.5.1 Files](/docs/getting-started/gedcom/)
- [2.1 Single-File SQLite Architecture & WAL Mode](/docs/trees-storage-backups/sqlite-wal/)
- [2.2 Where Your Data Lives](/docs/trees-storage-backups/data-locations/)
