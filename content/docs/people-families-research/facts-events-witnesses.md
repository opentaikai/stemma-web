---
title: "4.3 Facts, Events, Witnesses & Fact Types"
linkTitle: "4.3 Facts, Events, Witnesses & Fact Types"
weight: 3
toc: true
---

Stemma Flow uses an event-centric model: facts such as birth, death, marriage, census, occupation, and LDS ordinances are stored as events linked to people or families. An event can carry a date, a place, a description or value, a private flag, notes, citations, media, tasks, and — for shared events — additional participants.

## Where facts appear

### Person Inspector

- **Birth** and **Death** are edited in the **Vital Facts** card. Those events' notes are opened from buttons on that card.
- All other facts appear in the **Other Facts** card with their label, date, place, value, and derived age when the birth date is usable. An empty card collapses to a muted `(none)` line.
- Facts that the person witnessed also appear there with their role and a link to the principal person.
- Each fact row has **Add witnesses** or **Edit witnesses** to manage shared-event participants, plus a notes button.
- The **LDS ordinances…** button sits at the right edge of the card heading and opens the LDS ordinance editor for the person.

### Events view

The **Events** drawer (**More → Events**) lists every event in the tree in a read-only, filterable table while the graph stays mounted. Use the text filter, **Category** chooser, and **Show private** checkbox to narrow the list. Columns cover category, event, date, owner, place, and details.

Clicking a person owner selects that person; clicking a place opens the Places drawer with that place selected. Family events show both spouses and link to either one. Unlinked events and events without a category appear under **Unlinked** / **Other**.

### Editing an existing event

An event's **date**, **description**, and **Private event** flag can be edited with **Edit event** from the Places drawer's event usage list. Birth and death are normally edited in the inspector's Vital Facts; marriage details are displayed on spouse rows. Aside from LDS ordinances and GEDCOM import, Stemma Flow does not yet provide a general dialog for creating arbitrary non-vital facts from scratch.

## LDS ordinances

The **LDS Ordinances** window records baptisms, confirmations, endowments, and sealings for a person and their families. Click **+ Add ordinance…**, then fill in the ordinance type, date, place, temple, status, spouse or parent family where required, and privacy flag.

A sealing requires the person to be linked to the relevant family before it can be saved. Editing an ordinance is done from the same window. Deleting an ordinance asks for confirmation and notes that attached notes, media, citations, and tasks will also be removed.

## Witnesses and shared events

Shared events use participants with roles defined by the event's fact type.

1. Make sure the fact type has the roles you need in the **Fact Types** drawer (**More → Fact Types**).
2. In the inspector, click **Add witnesses** or **Edit witnesses** on a fact row (or **Witnesses** on a spouse row for a marriage).
3. In the witnesses window, search for a person, choose a role, click **Add**, and repeat. Use **Remove** to delete a participant.
4. Click **Save**.

Each fact type defines its own role list, such as Godparent, Witness, or Officiant. Shared events and their witnesses round-trip through GEDCOM.

## Fact Types

The **Fact Types** drawer (**More → Fact Types**) manages the built-in fact catalogue and custom fact types. The filterable, sortable grid shows each type's label, category, event usage count, scope, kind, GEDCOM tag, and role count. Built-in types include Birth, Death, Census, Occupation, Marriage, Divorce, and LDS ordinances.

Click **+ New Fact Type** or select an existing custom type to open the editor:

- **Label** is required.
- **Key** is generated on save for new types and is immutable afterwards.
- **Category**, **Scope** (Person, Family, or Both), and **Kind** (Event or Attribute).
- **GEDCOM tag**: custom tags are uppercase and must be unique; an underscore prefix avoids clashing with standard tags.
- **Roles**: add or remove roles for the fact type.

Built-in metadata is read-only. A custom fact type cannot be deleted while any events still use it. Custom types and their tags round-trip through GEDCOM.

## Next steps

- [4.4 Sources, Citations, Repositories & Reusable Citation Links](/docs/people-families-research/sources-citations-repositories/)
- [4.1 Person Inspector: Profile, Alternate Names & Vital Facts](/docs/people-families-research/person-inspector/)
