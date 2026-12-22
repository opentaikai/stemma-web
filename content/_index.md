---
title: Stemma Flow
layout: hextra-home
---

{{< hextra/hero-badge link="download" >}}
  <div class="hx:w-2 hx:h-2 hx:rounded-full hx:bg-primary-400"></div>
  <span>v0.6.0 · Apache 2.0 · Offline-first</span>
  {{< icon name="arrow-circle-right" attributes="height=14" >}}
{{< /hextra/hero-badge >}}

<div class="hx:mt-6 hx:mb-6">
{{< hextra/hero-headline >}}
  Local-first genealogy&nbsp;<br class="hx:sm:block hx:hidden" />for large family trees
{{< /hextra/hero-headline >}}
</div>

<div class="hx:mb-10">
{{< hextra/hero-subtitle >}}
  Keep every tree in a single SQLite file. Import and export GEDCOM 5.5.1 and 7.0,&nbsp;<br class="hx:sm:block hx:hidden" />explore a focused interactive graph, and produce charts, reports, and static websites — all offline.
{{< /hextra/hero-subtitle >}}
</div>

<div class="hx:mb-12 hx:flex hx:flex-wrap hx:items-center hx:gap-4">
  {{< hextra/hero-button text="Download v0.6.0" link="download" >}}
  <a href="docs/" class="not-prose hx:font-medium hx:px-6 hx:py-3 hx:rounded-full hx:border hx:border-gray-300 hx:dark:border-neutral-700 hx:text-gray-800 hx:dark:text-gray-200 hx:hover:border-gray-400 hx:dark:hover:border-neutral-500 hx:transition-all">
    Read Documentation
  </a>
  <a href="https://github.com/opentaikai/stemma-flow" target="_blank" rel="noreferrer" class="not-prose hx:font-medium hx:px-5 hx:py-3 hx:rounded-full hx:inline-flex hx:items-center hx:gap-2 hx:text-gray-700 hx:dark:text-gray-300 hx:hover:text-gray-900 hx:dark:hover:text-white hx:transition-all">
    {{< icon name="github" attributes="height=18" >}}
    <span>GitHub</span>
  </a>
</div>

<section class="hx:w-full hx:mt-4 hx:mb-16">
  <h2 class="hx:text-2xl hx:font-bold hx:tracking-tight hx:mb-2">Screenshots</h2>
  <p class="hx:text-gray-600 hx:dark:text-gray-400 hx:mb-6">
    A focused, organised workspace: explore a focal neighborhood with the person inspector open, jump between views from the command palette, and open reference drawers without losing the graph.
  </p>
  <figure class="hx:w-full hx:rounded-2xl hx:overflow-hidden hx:border hx:border-gray-200 hx:dark:border-neutral-800 hx:bg-white hx:dark:bg-neutral-900 hx:shadow-sm">
    <img src="images/screenshots/overview.png" alt="Stemma Flow 0.6.0 graph view in Focus mode with the person inspector open on the right" class="hx:w-full hx:h-auto hx:block" />
    <figcaption class="hx:px-5 hx:py-3 hx:text-sm hx:text-gray-600 hx:dark:text-gray-400 hx:border-t hx:border-gray-200 hx:dark:border-neutral-800">
      <strong>Focus Graph &amp; Person Inspector</strong> — Focal neighborhood around the root person with lifespan cards, branch controls, the floating canvas HUD, and the inspector showing profile, alternate names, and vital facts.
    </figcaption>
  </figure>
  <div class="hx:grid hx:grid-cols-1 hx:md:grid-cols-2 hx:gap-6 hx:mt-6">
    <figure class="hx:rounded-2xl hx:overflow-hidden hx:border hx:border-gray-200 hx:dark:border-neutral-800 hx:bg-white hx:dark:bg-neutral-900 hx:shadow-sm">
      <img src="images/screenshots/pedigree.png" alt="Stemma Flow Pedigree view with five generations and lifespan years" loading="lazy" class="hx:w-full hx:h-auto hx:block" />
      <figcaption class="hx:px-5 hx:py-3 hx:text-sm hx:text-gray-600 hx:dark:text-gray-400 hx:border-t hx:border-gray-200 hx:dark:border-neutral-800">
        <strong>Pedigree</strong> — Ancestor chart with 5 or 6 generations, lifespan years, and root controls.
      </figcaption>
    </figure>
    <figure class="hx:rounded-2xl hx:overflow-hidden hx:border hx:border-gray-200 hx:dark:border-neutral-800 hx:bg-white hx:dark:bg-neutral-900 hx:shadow-sm">
      <img src="images/screenshots/people.png" alt="Stemma Flow People view with relationship to root and row actions" loading="lazy" class="hx:w-full hx:h-auto hx:block" />
      <figcaption class="hx:px-5 hx:py-3 hx:text-sm hx:text-gray-600 hx:dark:text-gray-400 hx:border-t hx:border-gray-200 hx:dark:border-neutral-800">
        <strong>People</strong> — Virtualized table with relationship to root, root actions, merge, edit, and delete.
      </figcaption>
    </figure>
    <figure class="hx:rounded-2xl hx:overflow-hidden hx:border hx:border-gray-200 hx:dark:border-neutral-800 hx:bg-white hx:dark:bg-neutral-900 hx:shadow-sm">
      <img src="images/screenshots/places-drawer.png" alt="Stemma Flow Places drawer open beside the graph view" loading="lazy" class="hx:w-full hx:h-auto hx:block" />
      <figcaption class="hx:px-5 hx:py-3 hx:text-sm hx:text-gray-600 hx:dark:text-gray-400 hx:border-t hx:border-gray-200 hx:dark:border-neutral-800">
        <strong>Places Drawer</strong> — Secondary views open beside the graph in a resizable drawer, keeping the canvas mounted.
      </figcaption>
    </figure>
    <figure class="hx:rounded-2xl hx:overflow-hidden hx:border hx:border-gray-200 hx:dark:border-neutral-800 hx:bg-white hx:dark:bg-neutral-900 hx:shadow-sm">
      <img src="images/screenshots/command-palette.png" alt="Stemma Flow command palette listing workspace views" loading="lazy" class="hx:w-full hx:h-auto hx:block" />
      <figcaption class="hx:px-5 hx:py-3 hx:text-sm hx:text-gray-600 hx:dark:text-gray-400 hx:border-t hx:border-gray-200 hx:dark:border-neutral-800">
        <strong>Command Palette</strong> — Press Ctrl/Cmd+K to jump to any mode or drawer by name.
      </figcaption>
    </figure>
    <figure class="hx:rounded-2xl hx:overflow-hidden hx:border hx:border-gray-200 hx:dark:border-neutral-800 hx:bg-white hx:dark:bg-neutral-900 hx:shadow-sm">
      <img src="images/screenshots/more-menu.png" alt="Stemma Flow More menu with grouped relationship, context, evidence, and schema views" loading="lazy" class="hx:w-full hx:h-auto hx:block" />
      <figcaption class="hx:px-5 hx:py-3 hx:text-sm hx:text-gray-600 hx:dark:text-gray-400 hx:border-t hx:border-gray-200 hx:dark:border-neutral-800">
        <strong>More Menu</strong> — Relationship, Context, Evidence, and Schema views grouped in the More menu.
      </figcaption>
    </figure>
    <figure class="hx:rounded-2xl hx:overflow-hidden hx:border hx:border-gray-200 hx:dark:border-neutral-800 hx:bg-white hx:dark:bg-neutral-900 hx:shadow-sm">
      <img src="images/screenshots/settings.png" alt="Stemma Flow Settings dialog with theme, font size, language, and Places options" loading="lazy" class="hx:w-full hx:h-auto hx:block" />
      <figcaption class="hx:px-5 hx:py-3 hx:text-sm hx:text-gray-600 hx:dark:text-gray-400 hx:border-t hx:border-gray-200 hx:dark:border-neutral-800">
        <strong>Settings</strong> — Theme, font size, language, and opt-in online place and map options.
      </figcaption>
    </figure>
  </div>
</section>

<section class="hx:w-full hx:mb-16">
  <h2 class="hx:text-2xl hx:font-bold hx:tracking-tight hx:mb-2">Features</h2>
  <p class="hx:text-gray-600 hx:dark:text-gray-400 hx:mb-6">
    Built in Rust for speed and data safety — tuned for 10,000+ individuals on Linux, macOS, and Windows.
  </p>

{{< hextra/feature-grid >}}
  {{< hextra/feature-card
    title="Single-File SQLite Trees"
    icon="database"
    subtitle="One SQLite `.db` database per tree with transactional saves, backups, and share bundles. No account, no cloud."
  >}}
  {{< hextra/feature-card
    title="Graph-First Editing"
    icon="folder-tree"
    subtitle="Explore a focal neighborhood with expandable branches, switch between Focus, All, Pedigree, Family, and Descendants views, and use the floating HUD for zoom, fit, root, and depth."
  >}}
  {{< hextra/feature-card
    title="GEDCOM 5.5.1 & 7.0"
    icon="document-text"
    subtitle="Tolerant import with automatic version detection and recoverable warnings; deterministic GEDCOM 5.5.1 export by default, with an opt-in 7.0 profile."
  >}}
  {{< hextra/feature-card
    title="Evidence & Research"
    icon="book-open"
    subtitle="Sources, reusable citations and a global Citations view; facts and events with witnesses; inspector note previews, a global Notes view, tasks, groups, labels, and bookmarks."
  >}}
  {{< hextra/feature-card
    title="Places & Maps"
    icon="map"
    subtitle="Shared place records, gazetteer search, and optional OpenStreetMap geocoding and raster tiles when enabled in Settings."
  >}}
  {{< hextra/feature-card
    title="Search & Data Cleanup"
    icon="search"
    subtitle="Command palette (`Ctrl/Cmd+K`), Find Everywhere, search and replace, duplicate detection and merge, plus DataClean and PlaceClean maintenance tools."
  >}}
  {{< hextra/feature-card
    title="Reports & Publishing"
    icon="document-report"
    subtitle="Family group sheets, individual summaries, ahnentafel, descendant lists, kinship, timelines, calendars, family history books, and static websites."
  >}}
  {{< hextra/feature-card
    title="Change History & Privacy"
    icon="shield-check"
    subtitle="Optional per-tree save explanations, draft snapshots with conflict detection, audit logs (HTML/PDF/CSV), and living/private filtering."
  >}}
  {{< hextra/feature-card
    title="Cross-Platform & Multilingual"
    icon="translate"
    subtitle="Native desktop app for Linux (X11 & Wayland), macOS, and Windows, with runtime switching across seven interface languages."
  >}}
{{< /hextra/feature-grid >}}
</section>

<section class="hx:w-full hx:rounded-2xl hx:border hx:border-gray-200 hx:dark:border-neutral-800 hx:p-6 hx:flex hx:flex-col hx:sm:flex-row hx:items-start hx:sm:items-center hx:justify-between hx:gap-4">
  <div>
    <h3 class="hx:text-lg hx:font-semibold hx:mb-1">Get started with Stemma Flow</h3>
    <p class="hx:text-sm hx:text-gray-600 hx:dark:text-gray-400">
      Download a prebuilt binary, browse the documentation table of contents, or reach out on GitHub.
    </p>
  </div>
  <div class="hx:flex hx:flex-wrap hx:gap-3">
    <a href="download/" class="not-prose hx:text-sm hx:font-medium hx:px-4 hx:py-2 hx:rounded-lg hx:bg-primary-600 hx:text-white hx:hover:bg-primary-700">Download</a>
    <a href="docs/" class="not-prose hx:text-sm hx:font-medium hx:px-4 hx:py-2 hx:rounded-lg hx:border hx:border-gray-300 hx:dark:border-neutral-700">Docs</a>
    <a href="contact/" class="not-prose hx:text-sm hx:font-medium hx:px-4 hx:py-2 hx:rounded-lg hx:border hx:border-gray-300 hx:dark:border-neutral-700">Contact</a>
  </div>
</section>
