---
title: "3.2 Canvas Controls (Pan, Zoom, Selection & Inspector)"
linkTitle: "3.2 Canvas Controls (Pan, Zoom, Selection & Inspector)"
weight: 2
toc: true
---

The Graph view is a free-form canvas inside an organised workspace. You can move around the canvas, zoom in and out, select people to inspect or edit, and open reference views beside the graph.

## Workspace layout

The top menu bar keeps the global menus: **File**, **View**, **Tools**, **Reports**, **Bookmarks**, and **Help**. Below it, the workspace toolbar starts with **Back** / **Forward** history buttons and a **star** bookmark button, followed by the four primary view pills and the **More** menu:

- **Primary views:** **Graph**, **People**, **Map**, and **Media** fill the central workspace as modes.
- **More menu:** secondary views open in a right-hand **drawer** while the graph stays mounted in the center. The groups are **Relationships** (Couples, Associations), **Context** (Places, Events), **Evidence** (Research, Notes, Citations, Sources, Repositories), and **Schema** (Fact Types). When a drawer is active, the menu button shows its name, such as **More: Places**. Use the drawer's **×** button to close it and return to Graph.
- **Search (`Ctrl+K`):** the button on the right opens the command palette, which can jump to any view by name (see [3.4 Keyboard Shortcuts](/docs/interactive-graph/shortcuts/)).

<figure class="hx:my-6 hx:rounded-2xl hx:overflow-hidden hx:border hx:border-gray-200 hx:dark:border-neutral-800 hx:bg-white hx:dark:bg-neutral-900 hx:shadow-sm">
  <img src="/images/screenshots/more-menu.png" alt="Stemma Flow More menu showing grouped Relationships, Context, Evidence, and Schema views" class="hx:w-full hx:h-auto hx:block" />
  <figcaption class="hx:px-5 hx:py-3 hx:text-sm hx:text-gray-600 hx:dark:text-gray-400 hx:border-t hx:border-gray-200 hx:dark:border-neutral-800">
    <strong>More menu</strong> — Secondary views are grouped by Relationships, Context, Evidence, and Schema.
  </figcaption>
</figure>

<figure class="hx:my-6 hx:rounded-2xl hx:overflow-hidden hx:border hx:border-gray-200 hx:dark:border-neutral-800 hx:bg-white hx:dark:bg-neutral-900 hx:shadow-sm">
  <img src="/images/screenshots/places-drawer.png" alt="Stemma Flow Places drawer open on the right while the Focus graph stays visible on the left" class="hx:w-full hx:h-auto hx:block" />
  <figcaption class="hx:px-5 hx:py-3 hx:text-sm hx:text-gray-600 hx:dark:text-gray-400 hx:border-t hx:border-gray-200 hx:dark:border-neutral-800">
    <strong>Reference drawer</strong> — Opening Places keeps the graph mounted on the left while the drawer renders on the right.
  </figcaption>
</figure>

## Panning and zooming

- Drag on empty background with the left mouse button to pan the view.
- Drag with the middle mouse button to pan from anywhere, including over a person.
- Dragging that starts on a person does not pan the canvas.
- Use the mouse wheel to zoom in and out. Zoom is anchored to the cursor, and ranges from 0.02x to 3.0x.

### Floating canvas HUD

A compact HUD sits in the bottom-right corner of the graph:

- **+** and **−** zoom in and out around the viewport center.
- **Fit** scales and centres the whole scene in the viewport.
- **Root** centres the view on the current mode's root person.
- **Depth:** offers 2, 3, 4, and All when the view is not in All mode. Choosing 2, 3, or 4 switches to Focus mode at that depth; choosing **All** switches to the full All graph.

## Selecting a person

- **Left-click a person** to select them. The selected node gets a blue accent border, and the person appears in the Person Inspector on the right.
- **Double-click a person** to select them and open the pinned full person editor window.
- **Click empty space** to clear the selection and close the inspector.
- On Focus-mode cards at the edge of the neighborhood, click the **+** button to expand a branch one generation further, or **−** to collapse it. Hovering shows **Show N more relatives** or **Collapse branch**.

Node cards wrap names onto two lines, show lifespan years when available, and simplify their detail when you zoom far out. The tree's root person is highlighted with an orange border and a **Root person** badge. Hovering a card shows its full name, root status, and lifespan in a tooltip.

## The Person Inspector

Selecting a person opens the right-side **Person Inspector**. Use the **×** button in the profile header to close it and clear the selection. The inspector shows the person's profile, alternate names, vital facts, families, associations, groups, labels, other facts, privacy, citations, relationships, media, and notes.

The **Open full editor…** button at the bottom opens a pinned, modeless **Edit Person — <name>** window. This editor stays attached to that person while you browse the graph or other views. Clicking a parent or spouse name inside the pinned editor switches the editor to that person; a **Focus** button shows them on the graph. If you close or switch away with unsaved profile or vital changes, Stemma Flow asks whether to save, discard, or cancel.

## Large trees

If a tree has more than 50,000 people, it opens in large-tree mode. The full All graph is replaced by an overview with search, paged lists, and focused graphs for a selected neighborhood.

## Next steps

- [3.3 Bookmarks & Forward/Back Navigation History](/docs/interactive-graph/bookmarks-navigation/)
- [3.4 Keyboard Shortcuts & Mouse Interactions](/docs/interactive-graph/shortcuts/)
- [4.1 Person Inspector: Profile, Alternate Names & Vital Facts](/docs/people-families-research/person-inspector/)
