---
title: Stemma Flow
layout: hextra-home
---

{{< hextra/hero-badge link="download" >}}
  <div class="hx:w-2 hx:h-2 hx:rounded-full hx:bg-primary-400"></div>
  <span>v0.3.0 · Apache 2.0 · Offline-first</span>
  {{< icon name="arrow-circle-right" attributes="height=14" >}}
{{< /hextra/hero-badge >}}

<div class="hx:mt-6 hx:mb-6">
{{< hextra/hero-headline >}}
  Local-first genealogy&nbsp;<br class="hx:sm:block hx:hidden" />for large family trees
{{< /hextra/hero-headline >}}
</div>

<div class="hx:mb-10">
{{< hextra/hero-subtitle >}}
  Keep every tree in a single SQLite file. Import and export GEDCOM 5.5.1,&nbsp;<br class="hx:sm:block hx:hidden" />edit on an interactive graph, and produce charts, reports, and static websites — all offline.
{{< /hextra/hero-subtitle >}}
</div>

<div class="hx:mb-12 hx:flex hx:flex-wrap hx:items-center hx:gap-4">
  {{< hextra/hero-button text="Download v0.3.0" link="download" >}}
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
    Explore multi-generation family graphs alongside the person inspector, places, sources, and research tools in one native desktop window.
  </p>
  <figure class="hx:w-full hx:rounded-2xl hx:overflow-hidden hx:border hx:border-gray-200 hx:dark:border-neutral-800 hx:bg-white hx:dark:bg-neutral-900 hx:shadow-sm">
    <img src="images/overview.png" alt="Stemma Flow graph view with All, Pedigree, Family, and Descendants modes and the person inspector open on the right" class="hx:w-full hx:h-auto hx:block" />
    <figcaption class="hx:px-5 hx:py-3 hx:text-sm hx:text-gray-600 hx:dark:text-gray-400 hx:border-t hx:border-gray-200 hx:dark:border-neutral-800">
      <strong>Graph View &amp; Person Inspector</strong> — Interactive family canvas with All, Pedigree, Family, and Descendants views, paired with profile, names, vital facts, and family editing.
    </figcaption>
  </figure>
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
    subtitle="Pan and zoom the interactive canvas, switch between All, Pedigree, Family, and Descendants views, and double-click a person to edit."
  >}}
  {{< hextra/feature-card
    title="GEDCOM 5.5.1"
    icon="document-text"
    subtitle="Tolerant import with recoverable warnings and encoding fallbacks, plus deterministic, byte-identical export."
  >}}
  {{< hextra/feature-card
    title="Evidence & Research"
    icon="book-open"
    subtitle="Sources, citations, and reusable citation links; facts and events with witnesses; notes, tasks, groups, labels, and bookmarks."
  >}}
  {{< hextra/feature-card
    title="Places & Maps"
    icon="map"
    subtitle="Shared place records, gazetteer search, and optional OpenStreetMap geocoding and raster tiles when enabled in Settings."
  >}}
  {{< hextra/feature-card
    title="Search & Data Cleanup"
    icon="search"
    subtitle="Find Everywhere, search and replace, duplicate detection and merge, plus DataClean and PlaceClean maintenance tools."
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
    title="Cross-Platform & Bilingual"
    icon="translate"
    subtitle="Native desktop app for Linux (X11 & Wayland), macOS, and Windows, with runtime English and German interface switching."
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
