---
title: "4.5 Media Library, Notes, Research Tasks, Groups & Labels"
linkTitle: "4.5 Media Library, Notes, Research Tasks, Groups & Labels"
weight: 5
toc: true
---

## Media library

The **Media** primary view manages photos, documents, and other files linked to records. Media files are not stored inside the database by default; records keep a file path and can optionally copy files into the tree's `media/` folder.

- **Adding media:** Click **+ New Media**, then **Browse…** to choose a file. Fields include **File**, **Copy into tree**, **Format**, **Caption**, and **Notes**. With **Copy into tree** checked, the file is copied under `<tree folder>/media/` and the path is stored relative to the tree; the original stays where it is.
- **Linking to records:** Use **Manage media…** in a person's **Media** card, or the **Media…** button in a source or place editor. Attached media are listed with missing-file markers; use **Add from file…**, **Attach existing** (search the media library), and **Detach**. Media linked to families, events, citations, or places through GEDCOM import stay linked and round-trip. Deleting a media record never deletes a copied file.
- **Portraits:** Media attached to a person can be marked as that person's **Portrait** (or cleared with **Set portrait** / **Clear**). Portraits are used by the Photo Tree and other portrait-enabled reports.
- **Albums:** The Media sidebar lists **All media** plus general and per-person albums. Create an album with **+ New album** (name, description, optional person), drag media onto an album to add it, drag within an album to reorder, and use **Remove** to take an item out. Media can belong to several albums. Deleting an album keeps its media records; deleting a person removes that person's albums.
- **EXIF metadata:** The editor reads all EXIF tags for JPEG, PNG, and WebP images and warns when GPS location data is present. You can edit **Description**, **Artist**, **Copyright**, and **Date taken**, or use **Remove GPS data** / **Remove all metadata…**. Saving writes to the original file after keeping a one-time `<name>.stemma-original` backup and atomically replacing the file. Thumbnails apply EXIF orientation. GIF/BMP files and missing paths are read-only. Because share bundles copy the file, EXIF data travels with shared media.
- **Missing files:** Click **Repair missing…** in the Media view or **Tools → Repair Media…**. Use **Locate…** to choose a replacement while keeping the record's caption, notes, links, and album memberships, or **Search folder…** to scan a folder for unique filename matches, preview old → new paths, and apply the checked rows.

## Notes

Notes are plain text and are owned by a record: people, families, events/facts, citations, and places. Each record can have multiple ordered notes.

- **Shared notes dialog:** Opens from the Person Inspector's **Notes** card, the **Families** card, vital and other fact rows, citation rows, and the place editor. Sources, repositories, and media records have their own inline **Notes** fields in their editors and are not included in the global Notes view.
- **Inspector preview:** The person inspector's **Notes** card shows that person's notes directly in a bordered monospace box, wrapping long notes. **Edit notes…** opens the shared dialog; if the person has exactly one note, it opens directly in edit mode. With multiple notes, the dialog lists them so you can choose one.
- **Editing:** Click **+ Add note**, type your text, and **Save note**; existing notes can be edited or deleted. The dialog title shows the owner's name, for example **Notes — Ada King**. Notes save independently of the person profile form and round-trip through GEDCOM inline or shared note records.

### Notes view

The **Notes** drawer (**More → Notes**) lists every first-class note in the tree in a filterable, sortable table.

- Use the text filter, the **Type:** chooser (Person, Family, Event, Citation, Place), and **Show private**. Notes attached to private owners are marked **private**.
- The table has **Type**, **Owner**, **Note**, **Updated**, and **Actions** columns. The note cell shows a one-line preview; click a row to select it and open the full wrapped text, owner details, and timestamps in the detail pane below.
- Clicking the owner opens that record: people focus in Graph view, families open Family mode, events open the event editor, places open the Places drawer, and citations open the selected citation in the Citations drawer.
- **Edit** in a row or in the detail pane opens the shared notes dialog with that note already selected for editing; adding and deleting stay in the same dialog. Saving or deleting refreshes the list.

## Research tasks

The **Research** drawer (**More → Research**) includes subtabs for **Tasks**, **Groups**, **Labels**, and **Problems**. Tasks form a research log.

- Click **+ New Task** and fill in a required **Title**, **Status** (Open/Done), **Priority** (None, Low, Normal, High, Urgent), **Folder**, **Due date**, and a multiline **Research log / results** field. A completion time is shown for completed tasks.
- Filter the task list by text (title or folder), status, and folder.
- **Print log…** exports the current filtered research log as printable HTML, grouped by folder.
- Attach tasks to citations, sources, places, and media using their **Tasks…** dialog. Each dialog lists attached tasks and lets you detach or **Attach existing** by searching tasks. The selected task editor also lists linked records with a **Detach** action.
- Tasks are app-only data and use custom `_TASK` GEDCOM records that other programs ignore.

## Groups

Groups are named collections of people managed in **More → Research → Groups**.

- Click **+ New Group**. Enter a required name and optional description.
- Choose **Manual members** to add and remove people yourself with the people search, or **Rule-based members** to define criteria using the same fields as Advanced Search (name, alternate name, gender, birth/death years, place, fact type, fact text, notes). Rule matches update automatically as people change, and the editor lists the matching people.
- Switching a rule-based group back to manual restores its preserved manual member list.
- Enable **Colour-code this group** to pick a colour used on graph nodes and lists.
- **Delete** removes the group. **Print group…** exports a printable HTML roster with names, birth/death dates, and places.
- Groups appear in the Person Inspector's **Groups** card; **Manage groups…** switches to the Groups pane.
- Groups are app-only data and use custom `_GROUP` GEDCOM records that other programs ignore.

## Labels

Labels are coloured tags with manual membership, managed in **More → Research → Labels** and independent of groups.

- Click **+ New Label**, enter a required name and a **Colour**, then add or remove people with the member picker.
- **Delete** removes the label from its members.
- Labels appear in the inspector's **Labels** card; **Manage labels…** switches to the Labels pane.
- Coloured groups and labels add accents and up to two label chips on graph nodes, appear in the People view's **Labels** column, and are shown in the person editor.
- Labels are app-only data and are not exported to GEDCOM.

## Next steps

- Return to [4. People, Families & Research](/docs/people-families-research/).
- See [2.2 Where Your Data Lives](/docs/trees-storage-backups/data-locations/) for on-disk media and cache locations.
