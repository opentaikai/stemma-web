---
title: "1.1 Overview & Local-First Principles"
linkTitle: "1.1 Overview & Local-First Principles"
weight: 1
toc: true
---

**Stemma Flow** is an open-source desktop application for researching, editing, and publishing family trees. It is available for Linux, macOS, and Windows, and is designed to stay responsive even on very large trees.

## What you can do with Stemma Flow

- Keep each family tree in a single SQLite database file that you choose.
- Import GEDCOM 5.5.1 and GEDCOM 7.0 files, and export either format.
- Explore and edit people, couples, and families on an interactive graph.
- Record facts and events, sources, citations, repositories, places, media, notes, research tasks, groups, and labels.
- Search the whole tree, clean up names and places, detect duplicates, and merge people.
- Produce reports, charts, family history books, and static websites.
- Track changes with an optional per-tree audit trail and draft snapshots.

## Local-first principles

Stemma Flow is built around a few simple ideas:

- **Your tree is a file you own.** Each tree is stored in a regular `.db` or `.sqlite` file on your computer, at a location you choose. There is no account and no cloud storage for your family data.
- **Offline by default.** Every core feature works without a network connection: editing, graphs, searching, reports, backups, and GEDCOM import and export.
- **Online features are opt-in.** Optional OpenStreetMap place lookups and map tiles are disabled until you enable them in **Settings**. When enabled, place names are sent to OpenStreetMap Nominatim for geocoding, and map tiles are downloaded and cached on disk.
- **Data safety comes first.** Saves use SQLite transactions, schema upgrades run automatically when opening an older tree, and built-in backup, restore, and maintenance tools help protect your data.
- **Portable by design.** GEDCOM import and export move data between genealogy programs, media paths inside the tree folder are stored relative to it, and share bundles package a tree and its media into a portable folder.
- **Privacy-aware defaults.** GEDCOM exports exclude living and private people/facts by default, and reports provide privacy filtering. Audit mode is optional per tree, and audit history is left out of share bundles unless you choose to include it.
- **Built for large trees.** Trees with more than 50,000 people open in large-tree mode, which uses search-first and focused views instead of loading the full graph at once.

## Next steps

- [1.2 System Requirements & Installation](/docs/getting-started/installation/)
- [1.3 Welcome Dashboard & Creating Your First Tree](/docs/getting-started/first-tree/)
- [2.1 Single-File SQLite Architecture & WAL Mode](/docs/trees-storage-backups/sqlite-wal/)
