---
title: "4.1 Person Inspector: Profile, Alternate Names & Vital Facts"
linkTitle: "4.1 Person Inspector: Profile, Alternate Names & Vital Facts"
weight: 1
toc: true
---

Selecting a person opens the **Person Inspector** on the right side of the window. It is a scrolling panel of cards, with the main save footer pinned at the bottom. The header card shows the person's name and gender, whether they are bookmarked, whether they are the tree root, and their relationship to the root.

Use **Open full editor…** at the bottom of the inspector to open the pinned, modeless editor window for the same person. See [3.2 Canvas Controls](/docs/interactive-graph/canvas-controls/) for how the quick inspector and pinned editor behave.

## Profile

The **Profile** card holds the primary name and gender fields:

- **Prefix**, **Given name**, **Middle name**, **Surname**, and **Suffix**
- **Nickname**
- **Gender**: Male, Female, or Unknown

At least a given name or surname is required to save a person. Blank names show **Enter at least a first or last name** and disable saving. Imported and newly created blank drafts can still exist as `(unnamed)` records until you name them.

Changes to profile fields and vital facts are buffered until you click **Save Changes**. The button is enabled only when the name and both optional dates are valid. If audit mode is enabled for the tree, the footer changes to draft and full-save controls; that workflow is covered in Chapter 8.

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

Birth places and death places are entered as names in the vital fields. The tree's shared place records are managed in the **Places** tab; see Chapter 5 once it is available.

## Next steps

- [4.2 Couples, Parents, Children & Associations](/docs/people-families-research/relationships/)
- [4.3 Facts, Events, Witnesses & Fact Types](/docs/people-families-research/facts-events-witnesses/)
