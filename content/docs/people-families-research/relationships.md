---
title: "4.2 Couples, Parents, Children & Associations"
linkTitle: "4.2 Couples, Parents, Children & Associations"
weight: 2
toc: true
---

## Relationships in the inspector

The **Relationships** card lists a person's closest family ties in four groups: **Parents**, **Siblings**, **Spouses**, and **Children**. Siblings include half-siblings from all families of the person's parents.

- Click a relative's name to select that person and centre the graph on them.
- In the pinned full editor, clicking a parent or spouse switches the editor to that person; use **Focus** to show them on the graph.
- Spouse rows show the marriage date and place when a `MARRIAGE` event exists, along with the person's age at that marriage. A **Witnesses** button opens the shared-event witness editor for the marriage event.
- Child rows include a **Relationship:** selector for the child's relationship to the family: **Birth**, **Adopted**, **Foster**, **Step**, or **Sealing**.

### Adding parents, spouses, and children

The card offers **+ Add father…**, **+ Add mother…**, **+ Add spouse…**, and **+ Add child…** buttons.

1. Click the appropriate add button. For parents, you can switch the role between **Father** and **Mother**; the new person's gender is preset to match.
2. Search for and select an existing person to **Link**, or fill in the name and vital fields to **Create a new person**.
3. Continue with **Save Changes** in the inspector if you changed the current person's own fields.

The person picker filters by role and excludes people who already fill that role for the family, the person themself, and links that would create a cycle. Possible duplicates are suggested while typing a new person's name. The parent slots remain available even after one parent is linked, so you can add the other parent later.

## Couples tab

The **Couples** tab lists every family with at least one recorded spouse in a filterable, sortable table.

- Columns: **Partner 1**, **Partner 2**, **Married** (first marriage date), **Place**, **Children**, and an **Open family** action.
- Single-parent families remain in the list with a blank partner cell.
- Click a partner name to select that person; double-click to open the pinned full editor.
- Click **Open family** to switch to Graph View → **Family** mode with that exact family selected.

## Associations

Associations are directed person-to-person links with a free-text relationship label, such as Friend, Neighbour, or Godparent. They are stored exactly in the direction entered; no reverse row is created automatically.

- In the Person Inspector's **Associations** card, click **+ Add Association** to choose an associate and relationship label. Click the associate's name to focus them, or use **Edit** / **Delete** on an existing association.
- The **Associations** tab lists all associations with **From**, **Associate**, and **Relationship** columns, a filter, and **Edit** / **Delete** actions with a confirmation step. Clicking a name selects the person, and double-clicking opens the pinned editor.
- Associations round-trip through GEDCOM `ASSO`/`RELA`, and witness-style event associations are covered in [4.3 Facts, Events, Witnesses & Fact Types](/docs/people-families-research/facts-events-witnesses/).

## Tree root and relationship

Each tree stores its own root person, separate from any graph view's pinned root.

- Use **Set as root** or **Clear root** in the inspector header or People row actions.
- The header shows the selected person's relationship to the root, and the **People** tab can show a **Relationship to Root** column.
- Relationship labels cover ancestors, descendants, siblings, aunts and uncles, nieces and nephews, cousins, and spouses, with explicit fallback labels for unrelated people or relatives by marriage.

## Next steps

- [4.3 Facts, Events, Witnesses & Fact Types](/docs/people-families-research/facts-events-witnesses/)
- [3.1 Graph View Modes (All, Pedigree, Family, Descendants)](/docs/interactive-graph/modes/)
