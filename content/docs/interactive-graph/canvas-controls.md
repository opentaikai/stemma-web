---
title: "3.2 Canvas Controls (Pan, Zoom, Selection & Inspector)"
linkTitle: "3.2 Canvas Controls (Pan, Zoom, Selection & Inspector)"
weight: 2
toc: true
---

The Graph View is a free-form canvas. You can move around it, zoom in and out, and select people to inspect or edit them.

## Panning

- Drag on empty background with the left mouse button to pan the view.
- Drag with the middle mouse button to pan from anywhere, including over a person.
- Dragging that starts on a person does not pan the canvas.

## Zooming

- Use the mouse wheel to zoom in and out.
- Zoom is anchored to the cursor: the point under the pointer stays in place while the view scales.
- Zoom ranges from 0.02x to 3.0x.

## Selecting a person

- **Left-click a person** to select them. The selected node gets a blue accent border, and the person appears in the Person Inspector on the right.
- **Double-click a person** to select them and open the pinned full person editor window.
- **Click empty space** to clear the selection and close the inspector.
- Pinned view roots are separate from the current selection: changing selection does not move a Pedigree, Family, or Descendants root.

Coloured groups and person labels appear as an accent on matching nodes and as up to two small label chips.

## The Person Inspector

Selecting a person opens the right-side **Person Inspector**. Use the **×** button in its top corner to close it and clear the selection. The inspector shows the person's profile, alternate names, vital facts, families, associations, groups, labels, other facts, privacy, citations, relationships, media, and notes.

The **Open full editor…** button at the bottom opens a pinned, modeless **Edit Person — <name>** window. This editor stays attached to that person while you browse the graph or other tabs. Clicking a parent or spouse name inside the pinned editor switches the editor to that person; a **Focus** button shows them on the graph. If you close or switch away with unsaved profile or vital changes, Stemma Flow asks whether to save, discard, or cancel.

## Large trees

If a tree has more than 50,000 people, it opens in large-tree mode. The full All graph is replaced by an overview with search, paged lists, and focused graphs for a selected neighborhood.

## Next steps

- [3.3 Bookmarks & Forward/Back Navigation History](/docs/interactive-graph/bookmarks-navigation/)
- [3.4 Keyboard Shortcuts & Mouse Interactions](/docs/interactive-graph/shortcuts/)
- [4.1 Person Inspector: Profile, Alternate Names & Vital Facts](/docs/people-families-research/person-inspector/)
