---
title: "3.1 Graph View Modes (Focus, All, Pedigree, Family, Descendants)"
linkTitle: "3.1 Graph View Modes (Focus, All, Pedigree, Family, Descendants)"
weight: 1
toc: true
---

The **Graph** view is the interactive family canvas and the primary workspace view. Its toolbar has a **View:** selector with five modes: **Focus**, **All**, **Pedigree**, **Family**, and **Descendants**. **Focus** is selected by default.

## Focus

**Focus** shows a bounded neighborhood around one focal person instead of the entire tree.

- By default it shows three generations around the focal person. Change this with the **Depth** selector in the floating canvas HUD (2, 3, or 4), or choose **All** there to switch to the full All view.
- Spouses are pulled in at the same distance as their partner, so couples stay together.
- A person at the edge of the neighborhood whose branch has more relatives shows a small **+** control. Hover it to see how many relatives are hidden, then click it to expand one generation beyond the base depth. An expanded card shows **−** to collapse the branch again.
- Changing the focal root, depth, or graph mode clears branch expansions.
- The toolbar shows **Root:** with the focal person and a **Set selected as root** button. The focal person defaults to the tree's configured root person, then the selected person, then the first person in the tree.

<figure class="hx:my-6 hx:rounded-2xl hx:overflow-hidden hx:border hx:border-gray-200 hx:dark:border-neutral-800 hx:bg-white hx:dark:bg-neutral-900 hx:shadow-sm">
  <img src="/images/screenshots/overview.png" alt="Stemma Flow Focus graph showing a focal neighborhood with the root person highlighted, floating HUD, and person inspector open" class="hx:w-full hx:h-auto hx:block" />
  <figcaption class="hx:px-5 hx:py-3 hx:text-sm hx:text-gray-600 hx:dark:text-gray-400 hx:border-t hx:border-gray-200 hx:dark:border-neutral-800">
    <strong>Focus view</strong> — The root person is highlighted with a Root person badge, cards show lifespan years, and the floating HUD offers zoom, fit, root-centering, and depth controls.
  </figcaption>
</figure>

## All

**All** shows the whole tree at once. People are arranged generation by generation, with couples kept together and unrelated family groups packed into a grid. Names wrap onto two lines when needed and are shortened to fit their nodes. The configured tree root is highlighted with an orange border and a **Root person** badge.

When a tree opens or reloads, the graph is scaled and centred so the scene fits in the window. If a tree is in large-tree mode (more than 50,000 people), the full All graph is not loaded; use focused graphs and search instead.

## Pedigree

**Pedigree** shows the ancestors of a chosen root person.

- The root is pinned when you switch to Pedigree, or you can select a person and click **Set selected as root**.
- Choose **5** or **6** generations with the **Generations:** buttons. The root counts as generation one.
- Every parent family is included, and shared ancestors appear once as single nodes.
- Ancestors only are shown, with the root at the bottom of the chart.

If no root has been chosen yet, the currently selected person becomes the root when you switch to Pedigree.

<figure class="hx:my-6 hx:rounded-2xl hx:overflow-hidden hx:border hx:border-gray-200 hx:dark:border-neutral-800 hx:bg-white hx:dark:bg-neutral-900 hx:shadow-sm">
  <img src="/images/screenshots/pedigree.png" alt="Stemma Flow Pedigree view with five generations, lifespan years, and the root person pinned" class="hx:w-full hx:h-auto hx:block" />
  <figcaption class="hx:px-5 hx:py-3 hx:text-sm hx:text-gray-600 hx:dark:text-gray-400 hx:border-t hx:border-gray-200 hx:dark:border-neutral-800">
    <strong>Pedigree view</strong> — Five generations of ancestors with lifespan years and the pinned root person.
  </figcaption>
</figure>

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

Switching between modes does not change the tree. Each view keeps its own pinned root. Selecting another person on the canvas does not change the root automatically. To change it, select the person and click the corresponding **Set selected as … root** button in the mode's toolbar.

On the canvas, node cards show lifespan years when available and simplify their detail when you zoom far out. Full names are available in the hover tooltip. Coloured groups and person labels add an accent and up to two small label chips.

## Next steps

- [3.2 Canvas Controls (Pan, Zoom, Selection & Inspector)](/docs/interactive-graph/canvas-controls/)
- [3.3 Bookmarks & Forward/Back Navigation History](/docs/interactive-graph/bookmarks-navigation/)
