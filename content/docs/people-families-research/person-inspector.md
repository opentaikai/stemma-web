---
title: "4.1 Person Inspector: Profile, Alternate Names & Vital Facts"
linkTitle: "4.1 Person Inspector: Profile, Alternate Names & Vital Facts"
weight: 1
toc: true
---

Selecting a person opens the **Person Inspector** on the right side of the window. It is a scrolling panel of framed cards, with the main **Save Changes** footer pinned at the bottom.

<figure class="hx:my-6 hx:rounded-2xl hx:overflow-hidden hx:border hx:border-gray-200 hx:dark:border-neutral-800 hx:bg-white hx:dark:bg-neutral-900 hx:shadow-sm">
  <img src="/images/screenshots/overview.png" alt="Stemma Flow person inspector showing the merged profile header, names card, and vital facts" class="hx:w-full hx:h-auto hx:block" />
  <figcaption class="hx:px-5 hx:py-3 hx:text-sm hx:text-gray-600 hx:dark:text-gray-400 hx:border-t hx:border-gray-200 hx:dark:border-neutral-800">
    <strong>Person Inspector</strong> — The merged header and profile card, followed by Names and Vital Facts; note the lifespan summary, relationship to root, bookmark star, root action, and close button.
  </figcaption>
</figure>

## Header and profile

The top card combines the header and the primary name and gender fields:

- The header shows the person's full name, gender, lifespan summary (for example `Female · 1816–1855`), and either **Root person** or **Relationship to root: …**.
- On the right of the header are the bookmark **star**, **Set as root** / **Clear root**, and the **×** close button.
- Below are the profile fields: **Prefix**, **Given name**, **Middle name**, **Surname**, **Suffix**, **Nickname**, and **Gender** (Male, Female, or Unknown).

At least a given name or surname is required to save a person. Blank names show **Enter at least a first or last name** and disable saving. Imported and newly created blank drafts can still exist as `(unnamed)` records until you name them.

Changes to profile fields and vital facts are buffered until you click **Save Changes**. The button is enabled only when the name and both optional dates are valid. If audit mode is enabled for the tree, the footer changes to draft and full-save controls; that workflow is covered in Chapter 8.

Use **Open full editor…** at the bottom of the inspector to open the pinned, modeless editor window for the same person. See [3.2 Canvas Controls](/docs/interactive-graph/canvas-controls/) for how the quick inspector and pinned editor behave.

## Names

The **Names** card lists alternate names, such as married names, nicknames, or other recorded forms.

- Click **+ Add name** to create an alternate name.
- Click **Edit** or **Delete** on an existing alternate name to change or remove it.
- Each alternate name has a **Type** and its own name pieces: **Prefix**, **Given**, **Middle**, **Surname**, **Suffix**, and **Nickname**.
- The type starts as `aka`. Common examples are `aka`, `married`, `birth`, and `religious`, but any label can be entered.
- **Save name** is enabled once a given name or surname is present. Alternate names save independently of the main profile form.

## Vital Facts

The **Vital Facts** card holds the person's birth and death details:

- **Birth date** and **Birth place**
- **Death date** and **Death place**

Dates accept GEDCOM-style and ISO-style input. For example, you can enter `12 JAN 1850`, `JAN 1850`, `1850`, `1850-01-12`, `ABT 1850`, `BET 1850 AND 1860`, `FROM 1850 TO 1860`, or a free-text phrase in parentheses. Dates are stored in canonical form. Non-Gregorian GEDCOM calendar dates (Julian, Hebrew, and French Republican) are preserved as well.

- Leave a date or place blank to clear it.
- An invalid date shows an inline error and disables **Save Changes**.
- **Age at death** is shown when the stored dates allow it to be calculated.
- When the person has birth or death events, small buttons on the card open the shared notes dialog for those events.

Birth places and death places are entered as names in the vital fields. The tree's shared place records are managed in the **Places** drawer; see Chapter 5 once it is available.

## Notes preview and card actions

The **Notes** card previews the person's notes directly in a bordered monospace box. **Edit notes…** opens the shared notes dialog; when the person has exactly one note, that note opens directly in edit mode. With multiple notes, the dialog lists them so you can choose which to edit. See [4.5 Media Library, Notes, Research Tasks, Groups & Labels](/docs/people-families-research/media-notes-tasks-groups-labels/) for the global Notes view.

Card actions sit on the right edge of their card headings: **+ Add Association**, **LDS ordinances…**, **Manage media…**, **Manage groups…**, **Manage labels…**, and **Edit notes…**. Empty Associations and Other Facts cards collapse to a muted `(none)` line, and the Citations card offers an **Open Sources** button when no sources exist yet.

## Next steps

- [4.2 Couples, Parents, Children & Associations](/docs/people-families-research/relationships/)
- [4.3 Facts, Events, Witnesses & Fact Types](/docs/people-families-research/facts-events-witnesses/)
