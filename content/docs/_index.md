---
linkTitle: Documentation
title: Documentation
toc: true
---

Welcome to the **Stemma Flow** documentation.

{{< callout type="info" >}}
The extended documentation on this website is currently organized as a **Table of Contents** while full chapters are being written. In the meantime, you can read the technical [Reference Manual](https://github.com/opentaikai/stemma-flow/blob/main/docs/reference.md) and [Roadmap](https://github.com/opentaikai/stemma-flow/blob/main/docs/roadmap.md) in the GitHub repository.
{{< /callout >}}

## Table of Contents

### 1. Getting Started
- 1.1 Overview & Local-First Principles
- 1.2 System Requirements & Installation
- 1.3 Welcome Dashboard & Creating Your First Tree
- 1.4 Importing & Exporting GEDCOM 5.5.1 Files

### 2. Trees, Storage & Backups
- 2.1 Single-File SQLite Architecture & WAL Mode
- 2.2 Where Your Data Lives (`.db`, Media, Config & Map Cache)
- 2.3 Creating & Restoring Backups
- 2.4 Share Bundles & Database Maintenance

### 3. Interactive Graph & Navigation
- 3.1 Graph View Modes (All, Pedigree, Family, Descendants)
- 3.2 Canvas Controls (Pan, Zoom, Selection & Inspector)
- 3.3 Bookmarks & Forward/Back Navigation History
- 3.4 Keyboard Shortcuts & Mouse Interactions

### 4. People, Families & Research
- 4.1 Person Inspector: Profile, Alternate Names & Vital Facts
- 4.2 Couples, Parents, Children & Associations
- 4.3 Facts, Events, Witnesses & Fact Types
- 4.4 Sources, Citations, Repositories & Reusable Citation Links
- 4.5 Media Library, Notes, Research Tasks, Groups & Labels

### 5. Places, Maps & Gazetteers
- 5.1 Shared Place Records
- 5.2 Gazetteer Search
- 5.3 Optional OpenStreetMap Geocoding & Raster Map Tiles

### 6. Search, Cleanup & Utilities
- 6.1 Find Everywhere (`Ctrl/Cmd + Shift + F`)
- 6.2 Search and Replace
- 6.3 Duplicate Detection & Merging People
- 6.4 DataClean & PlaceClean
- 6.5 Relationship, Date & Soundex Calculators

### 7. Reports & Static Publishing
- 7.1 Individual Summaries & Family Group Sheets
- 7.2 Pedigree, Fan, Hourglass & Wall Charts
- 7.3 Ahnentafel, Descendant, Kinship & Administrative Lists
- 7.4 Timelines, Calendars & Family History Books
- 7.5 Static Website Export

### 8. Privacy, Audit Trail & Settings
- 8.1 Living & Private People Filtering
- 8.2 Per-Tree Audit Mode, Draft Snapshots & Conflict Checks
- 8.3 Exporting Change History (HTML, PDF, CSV)
- 8.4 Appearance, Font Scaling & Languages (English / German)

### 9. Troubleshooting & Developer Reference
- 9.1 Linux Display Backends (`X11` / `Wayland`) & File Dialog Portals
- 9.2 Building from Source & Quality Gates
- 9.3 Contributing & Issue Guidelines
