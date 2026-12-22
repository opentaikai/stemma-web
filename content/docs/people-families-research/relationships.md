---
title: "4.2 Couples, Parents, Children & Associations"
linkTitle: "4.2 Couples, Parents, Children & Associations"
weight: 2
toc: true
---

## Relationships in the inspector

The **Relationships** card lists a person's closest family ties in four groups: **Parents**, **Siblings**, **Spouses**, and **Children**. Siblings include half-siblings from all families of the person's parents. Add buttons sit inline at the right of each section heading.

- Click a relative's name to select that person and centre the graph on them.
- In the pinned full editor, clicking a parent or spouse switches the editor to that person; use **Focus** to show them on the graph.
- Spouse rows show the marriage date and place when a `MARRIAGE` event exists, along with the person's age at that marriage. They also carry **Witnesses** and **Notes…** actions for the marriage event and family notes.
- Child rows keep a compact **Relationship:** dropdown on the same line as the name for the child's relationship to the family: **Birth**, **Adopted**, **Foster**, **Step**, or **Sealing**.
- A separate **Families** card appears only for family-of-origin or single-parent families that are not already represented by a spouse row.

### Adding parents, spouses, and children

The card offers **+ Add father…**, **+ Add mother…**, **+ Add spouse…**, and **+ Add child…** buttons.

1. Click the appropriate add button. For parents, you can switch the role between **Father** and **Mother**; the new person's gender is preset to match.
2. Search for and select an existing person to **Link**, or fill in the name and vital fields to **Create a new person**.
3. Continue with **Save Changes** in the inspector if you changed the current person's own fields.

The person picker filters by role and excludes people who already fill that role for the family, the person themself, and links that would create a cycle. Possible duplicates are suggested while typing a new person's name. The parent slots remain available even after one parent is linked, so you can add the other parent later.

## Couples

**Couples** is a reference drawer: choose **More → Couples**. It lists every family with at least one recorded spouse in a filterable, sortable table.

- Columns: **Partner 1**, **Partner 2**, **Married** (first marriage date), **Place**, **Children**, and an **Open family** action.
- Single-parent families remain in the list with a blank partner cell.
- Click a partner name to select that person; double-click to open the pinned full editor.
- Click **Open family** to switch to Graph → **Family** mode with that exact family selected.

## Associations

Associations are directed person-to-person links with a free-text relationship label, such as Friend, Neighbour, or Godparent. They are stored exactly in the direction entered; no reverse row is created automatically.

- In the Person Inspector's **Associations** card, click **+ Add Association** to choose an associate and relationship label. Click the associate's name to focus them, or use **Edit** / **Delete** on an existing association.
- The **Associations** drawer (**More → Associations**) lists all associations with **From**, **Associate**, and **Relationship** columns, a filter, and **Edit** / **Delete** actions with a confirmation step. Clicking a name selects the person, and double-clicking opens the pinned editor.
- Associations round-trip through GEDCOM `ASSO`/`RELA`, and witness-style event associations are covered in [4.3 Facts, Events, Witnesses & Fact Types](/docs/people-families-research/facts-events-witnesses/).

## Tree root, People view, and relationship

Each tree stores its own root person, separate from each graph view's pinned root.

- Use **Set as root** or **Clear root** in the inspector header or in the **People** view's row actions.
- On the graph, the configured root is highlighted with an orange border and a **Root person** badge; the HUD **Root** button centres the view on it.
- The **People** view is a primary workspace view. It shows **Relationship to Root**, birth and death dates, and row actions for root, **Merge…**, **Edit**, and **Delete**, alongside its filter, **Columns…**, and **Advanced…** controls.
- The inspector header shows the selected person's relationship to the root. Labels cover ancestors, descendants, siblings, aunts and uncles, nieces and nephews, cousins, and direct spouses, with explicit fallback labels for unrelated people or relatives by marriage.

<figure class="hx:my-6 hx:rounded-2xl hx:overflow-hidden hx:border hx:border-gray-200 hx:dark:border-neutral-800 hx:bg-white hx:dark:bg-neutral-900 hx:shadow-sm">
  <img src="/images/screenshots/people.png" alt="Stemma Flow People view showing Relationship to Root and row actions for root, merge, edit, and delete" class="hx:w-full hx:h-auto hx:block" />
  <figcaption class="hx:px-5 hx:py-3 hx:text-sm hx:text-gray-600 hx:dark:text-gray-400 hx:border-t hx:border-gray-200 hx:dark:border-neutral-800">
    <strong>People view</strong> — Relationship to Root and per-row root, merge, edit, and delete actions.
  </figcaption>
</figure>

## Next steps

- [4.3 Facts, Events, Witnesses & Fact Types](/docs/people-families-research/facts-events-witnesses/)
- [3.1 Graph View Modes (Focus, All, Pedigree, Family, Descendants)](/docs/interactive-graph/modes/)
