---
title: "2.2 Where Your Data Lives"
linkTitle: "2.2 Where Your Data Lives"
weight: 2
toc: true
---

Stemma Flow keeps your family data on your computer. Some files are chosen by you, while a small number of settings and caches live in standard operating system locations.

## Overview

| Data | Location | Notes |
|---|---|---|
| Tree database | Path you choose, e.g. `family_tree.db` or `family.sqlite` | Contains all tree records and tree-level settings |
| WAL sidecar files | Next to the tree database (`*.db-wal`, `*.db-shm`) | Created while the tree is open; do not delete while running |
| Media files | Where you keep them, or `<tree folder>/media/` | Paths inside the tree folder are stored relative to it |
| Global settings | `<config_dir>/stemma-flow/config.toml` | Shared across all trees |
| Recent trees | Desktop app storage used by the windowing shell | For example `~/.local/share/stemmaflow/app.ron` on Linux |
| Map tile cache | `<cache_dir>/stemma-flow/tiles/<z>/<x>/<y>.png` | Only when online map tiles are enabled |
| Geocoding cache | Inside the tree database (`geocode_cache`) | Only when online place lookups are used |
| Backups | Wherever you save the backup ZIP | See [2.3 Creating & Restoring Backups](/docs/trees-storage-backups/backups/) |
| Share bundles | Folder you choose for the bundle | See [2.4 Share Bundles & Database Maintenance](/docs/trees-storage-backups/share-bundles-maintenance/) |

## Tree database

The `.db` file is the heart of a tree. If you move or copy a tree, move the database and any media stored next to it together. When the tree is closed, the database is normally a single self-contained file.

Tree-specific preferences are stored inside the database, including the root person, the surname-first name display option, and whether audit mode is enabled.

## Media files

By default, media files stay where they are on disk and the database stores a reference to each file. When a media file is located inside the tree folder, its path is stored relative to the database so the folder can be moved as a unit. Files outside the folder keep their absolute path.

When adding media, you can enable **Copy into tree** to copy the file into a `media/` folder next to the tree database and store a relative path. The original file is kept. Files larger than 100 MB cannot be copied this way; link them instead. If a media file is moved, renamed, or deleted outside the app, the tree shows it as missing.

Restored backups extract their media into a `<restored-db-stem>_media/` folder, and share bundles copy media into their own `media/` folder (see the next pages).

## Global settings (`config.toml`)

Preferences that are shared across every tree are stored in `config.toml` in your operating system's configuration directory:

| Operating system | Typical path |
|---|---|
| Linux | `~/.config/stemma-flow/config.toml` |
| macOS | `~/Library/Application Support/stemma-flow/config.toml` |
| Windows | `%APPDATA%\stemma-flow\config.toml` |

Global settings include the theme, font size, interface language, place-name order, online lookup and map tile switches, People table columns, saved advanced searches, print profiles, preferred report format, and researcher name used in audit entries.

<figure class="hx:my-6 hx:rounded-2xl hx:overflow-hidden hx:border hx:border-gray-200 hx:dark:border-neutral-800 hx:bg-white hx:dark:bg-neutral-900 hx:shadow-sm">
  <img src="/images/screenshots/settings.png" alt="Stemma Flow Settings dialog showing Appearance and Places options" class="hx:w-full hx:h-auto hx:block" />
  <figcaption class="hx:px-5 hx:py-3 hx:text-sm hx:text-gray-600 hx:dark:text-gray-400 hx:border-t hx:border-gray-200 hx:dark:border-neutral-800">
    <strong>Settings</strong> — Theme, font size (20 pt by default), language, and opt-in online place and map options are stored in <code>config.toml</code>.
  </figcaption>
</figure>

Settings are written safely through a temporary file. If `config.toml` becomes corrupt or contains invalid text, Stemma Flow renames it to `config.toml.corrupt-<timestamp>`, restores default settings, and reports the backup path in the status bar. If the file cannot be read or written, the app falls back to default settings in memory and shows a message instead of crashing.

## Recent trees

The list of recently opened trees is stored by the desktop windowing library in its application storage area, separate from `config.toml`. The exact location is managed by the operating system; on Linux it is typically under `~/.local/share/` (for example `~/.local/share/stemmaflow/app.ron`). Up to 8 recent trees are remembered.

## Map and geocoding caches

- **Map tiles** are downloaded only when **Allow online map tiles** is enabled in Settings. They are cached in the operating system's cache directory under `stemma-flow/tiles/<zoom>/<x>/<y>.png` — for example `~/.cache/stemma-flow/tiles` on Linux, `~/Library/Caches/stemma-flow/tiles` on macOS, or `%LOCALAPPDATA%\stemma-flow\tiles` on Windows. Deleting this cache is safe; tiles are downloaded again if needed.
- **Geocoding results** are stored in the tree database itself, so they travel with the tree. To discard cached lookups and retry missing places, open **Tools → Geocode Places…** and use **Clear cache**.

## Next steps

- [2.3 Creating & Restoring Backups](/docs/trees-storage-backups/backups/)
- [2.4 Share Bundles & Database Maintenance](/docs/trees-storage-backups/share-bundles-maintenance/)
