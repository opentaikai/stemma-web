---
title: "3.1 Graph View Modes (All, Pedigree, Family, Descendants)"
linkTitle: "3.1 Graph View Modes (All, Pedigree, Family, Descendants)"
weight: 1
toc: true
---

The Graph View is the interactive family canvas. It opens on the **Graph View** tab and has a **View:** selector with four modes: **All**, **Pedigree**, **Family**, and **Descendants**.

## All

**All** shows the whole tree at once. People are arranged generation by generation, with couples kept together and unrelated family groups packed into a grid. Names are shortened to fit their nodes when needed.

When a tree opens or reloads, the graph is scaled and centred so the full scene fits in the window. If a tree is in large-tree mode (more than 50,000 people), the full All graph is not loaded; use focused graphs and search instead.

## Pedigree

**Pedigree** shows the ancestors of a chosen root person.

- The root is pinned when you switch to Pedigree, or you can select a person and click **Set selected as root**.
- Choose **5** or **6** generations with the **Generations:** buttons. The root counts as generation one.
- Every parent family is included, and shared ancestors appear once as single nodes.

If no root has been chosen yet, the currently selected person becomes the root when you switch to Pedigree.

## Family

**Family** shows one couple (or single parent) and their direct children around a family root.

- The root is pinned with **Set selected as family root**.
- The view prefers the root's spouse family, falling back to the root's parents' family.
- If a person has several spouse families, a **Family** selector lets you switch between them.
- Only the couple and their direct children are shown.

## Descendants

**Descendants** shows the descendants of a chosen root person.

- Choose **2 to 7** generations with the **Generations** dropdown. The root counts as generation one.
- The root is pinned with **Set selected as descendant root**.
- Descendant spouses and all descendant families are included, stopping at the selected depth.

## Changing roots and modes

Switching between modes does not erase your work or change the tree. Each view keeps its own pinned root. Selecting another person on the canvas does not change the root automatically. To change it, select the person and click the corresponding **Set selected as … root** button in the mode's toolbar; clicking the same button again for the same person does nothing.

## Next steps

- [3.2 Canvas Controls (Pan, Zoom, Selection & Inspector)](/docs/interactive-graph/canvas-controls/)
- [3.3 Bookmarks & Forward/Back Navigation History](/docs/interactive-graph/bookmarks-navigation/)
