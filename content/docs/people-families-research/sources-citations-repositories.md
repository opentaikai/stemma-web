---
title: "4.4 Sources, Citations, Repositories & Reusable Citation Links"
linkTitle: "4.4 Sources, Citations, Repositories & Reusable Citation Links"
weight: 4
toc: true
---

Sources describe where information came from; citations link a source to a specific event or fact with a page and quality assessments. Repositories describe where a source is held. **Sources**, **Citations**, and **Repositories** all open as reference drawers from the **More** menu while the graph stays mounted.

## Sources

The **Sources** drawer (**More → Sources**) has a filterable source list showing citation counts, and an editor beside it. Click **+ New Source** to create one or select an existing source.

Each source uses either **Free-form** text or one of five built-in **Template** styles:

- **Book**
- **Census**
- **Certificate**
- **Website**
- **Cemetery memorial**

For free-form sources, enter the title, **Footnote**, **Short footnote**, **Bibliography**, the **Specific item (page)** used for the live preview, and the GEDCOM fields (**Author**, **Publication**, **Abbreviation**, **Data date**, **Data text**), plus notes. The citation preview shows how the footnote, short footnote, and bibliography render with the current page.

Template sources show only the fields that template defines; required fields must be filled before **Save** is enabled. A live preview shows the rendered citation. Switching templates carries matching values, seeds the title and author, and replaces free-form citation text with the template rendering. Templated sources cache their mapped values into the GEDCOM-compatible source columns when saved.

From the source editor you can also:

- **Merge…** another source into the selected one. The survivor keeps its template and style; citations, repositories, fields, and media/task links move from the absorbed source.
- **Delete** the source.
- Open **Media…** and **Tasks…** for the source.
- Edit the source's **Notes** field.

## Citations

The **Citations** card in the Person Inspector attaches sources to events and facts. When no sources exist yet, the card offers an **Open Sources** button that takes you to the Sources drawer.

To add a citation:

1. Choose the target event — Birth, Death, or a family Marriage event.
2. Choose a source.
3. Optionally enter a **Page** and **Citation date** (the date the source recorded the event; this is stored separately from the event date).
4. Click **Add new** to create a citation, or pick an existing citation of that source under **Reuse existing** and click **Attach**.

Each citation can also record quality assessments, all optional and set to **Don't know** by default:

- Source quality: **Original**, **Derivative**, or **Authored**
- Information quality: **Primary**, **Secondary**, or **Undetermined**
- Evidence quality: **Direct**, **Indirect**, or **Negative**
- Certainty: **Unreliable**, **Questionable**, **Secondary**, or **Primary** (with GEDCOM certainty values)

### Reusable citations

A citation can be linked to several events instead of being duplicated. In the inspector:

- A shared citation is shown once with a **used by N facts** count. Editing its page, date, or quality updates every event that uses it.
- Click **Detach** next to one use to remove the link only for that event.
- Click **Delete** (or **Delete (N)** for a shared citation) to remove the citation and all its links after confirmation.
- Each citation has **Notes** and **Tasks** buttons.
- Click **Save citations** after editing page, date, or quality fields.

### Citations view

The **Citations** drawer (**More → Citations**) lists every canonical citation in the tree. A citation that is reused by several events appears once, with all uses shown in the detail pane.

- Filter with the text box (source title, page, date, data text, quality ratings, usage event labels, dates, places, and owner names), the source chooser, and **Show private**.
- The sortable table shows **Source**, **Owner**, **Page**, **Date**, and **Quality** columns. Unlinked citations appear as unlinked, and private citations are marked.
- Click a row to open the detail pane. The source link opens the Sources drawer, usage events open the event editor, and owner links open the person or family. The pane also shows imported media type and data text when present.
- Edit **Page**, **Citation date**, **Source**, **Information**, **Evidence**, and **Certainty** in the detail pane and click **Save citations** to update every use. **Notes…** and **Tasks…** open the shared dialogs for the citation.
- Adding, attaching, reusing, detaching, and deleting citations remain in the inspector's Citations card.

Citations and their metadata round-trip through GEDCOM.

## Repositories

The **Repositories** drawer (**More → Repositories**) is a filterable, sortable grid with **Name**, **Type**, **Address**, **Sources** count, and row actions. Click **+ New Repository** or select a repository to edit it.

The editor stores:

- **Name** (required) and **Type** (for example Archive, Library, Museum, Courthouse, Church, Cemetery, Historical Society, Genealogical Society, Website, or Other)
- Multiline **Address**, **Email**, **Website**, and **Notes**
- **Linked sources**, each with a **Call** number and **Media** type. Add a link by choosing a source from the picker and clicking **Add link**; remove links with **Remove**.

Deleting a repository asks for confirmation, reports how many source links will be removed, and unlinks its sources without deleting the sources themselves. Repository metadata, contact fields, and source links round-trip through GEDCOM.

## Next steps

- [4.5 Media Library, Notes, Research Tasks, Groups & Labels](/docs/people-families-research/media-notes-tasks-groups-labels/)
- [2.3 Creating & Restoring Backups](/docs/trees-storage-backups/backups/)
