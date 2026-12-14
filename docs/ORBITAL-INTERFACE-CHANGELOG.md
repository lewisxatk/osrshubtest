# OSRS Hub — Ember interface change log

This log tracks the redesign on the isolated OSRS Hub test repository. It records implementation and validation separately: a source change is not considered complete until it has been built and visually checked.

## Target

- Repository: `lewisxatk/osrshubtest`
- Current branch: `livery/ember-redesign-rebased`
- Current pull request: [#17 — Redesign OSRS Hub with Ember UI and mobile navigation](https://github.com/lewisxatk/osrshubtest/pull/17)
- Previous work: [PR #15](https://github.com/lewisxatk/osrshubtest/pull/15), now closed. Its source changes were carried forward; no redesign work was intentionally discarded.
- Deployment: no production deployment. This remains a proposed test-site change.

## Current visual direction — Ember

- One consistent near-black / charcoal interface with warm-white text and restrained ember-orange accents.
- Space Grotesk for interface and display text; IBM Plex Mono for instrumentation and data.
- Consistent treatment for surfaces, filters, inputs, cards, tables, dialogs, buttons and chart controls.
- Clean single-border components; the earlier heavy multi-corner decoration is removed from buttons and cards.
- Orange/white market chart palette and dark chart surfaces.
- No Earth or globe imagery.
- Responsive mobile navigation and safe-area spacing.

## Coverage

The global CSS layer targets shared UI and legacy workspaces, including Market, Trading Terminal, Screener, Analysis, Watchlists, Alerts, Finance, Dashboard, Account Studio, Combat Studio, Quest Pathway, Levelling, OSRS Brain, Money Makers, Recipes, High Alcher and Tools & Utilities. It also styles shared navigation, search, dropdowns, command palette, popovers, dialogs, drawers, forms, tables, chart tooltips, loading and empty states.

Coverage is based on selectors and shared tokens. It is not a claim that every individual page has passed visual QA.

## Motion and dependencies

- Anime.js 5.0.1 (MIT) animates item price-history SVG line paths when chart/range data changes.
- The animation respects `prefers-reduced-motion` and cancels active runs during cleanup.
- CSS provides restrained navigation transitions and interface micro-interactions.
- No paid animation service, API key or hosted animation asset is required.

Free options researched: Motion (MIT), Anime.js (MIT), AutoAnimate (MIT), GSAP (free for permitted commercial use under its Standard No Charge licence, not MIT), and native CSS keyframes. Anime.js is the only new runtime animation dependency in this implementation.

## Implementation log

### Earlier Orbital passes
- Established the first global dark theme, type system, technical borders and workspace token aliases.
- Added initial loading, empty-state, form, modal, table and chart overrides.
- Added reduced-motion handling and restrained CSS motion.
- Those initial passes were subsequently refined into the current Ember direction below.

### 2026-12-14 — Ember redesign
- Reworked the global palette and typography to Ember: near-black surfaces, warm-white text, orange accent, Space Grotesk and IBM Plex Mono.
- Added broad overrides for legacy workspace panels, filters, forms, dialogs, tables and chart surfaces.
- Replaced the mobile More popover with a full-screen grouped workspace menu.
- Added a five-destination floating mobile dock, close control, larger touch targets and safe-area spacing.
- Added Anime.js chart-line reveal and reduced-motion cleanup.
- Reworked chart axes, grid, tooltip, range controls and chart palette.
- Preserved existing market calculations, data contracts, filters, search, chart ranges, zoom/drag, comparison, alerts, watchlists and table interactions.

### 2026-12-14 — Rebase and conflict recovery
- PR #15 was found closed and its branch had diverged from the current `main`.
- Created `livery/ember-redesign-rebased` from the latest `main`.
- Carried forward the five changed implementation/documentation files while retaining the current-main `src/orbital-interface.css` and current-main baseline.
- Verified the new branch is directly ahead of `main` with zero commits behind and no file-level merge conflict reported by GitHub.
- Opened PR #17 so the rebased work can be reviewed independently.

## Files carried forward

- `src/watched-interface.css` — Ember tokens, component/workspace overrides, chart styling and mobile navigation.
- `src/main.jsx` — Anime.js chart reveal, chart palette and mobile menu behaviour.
- `package.json` — Anime.js dependency.
- `index.html` — typography, CSP and startup theme.
- `docs/ORBITAL-INTERFACE-CHANGELOG.md` — this implementation and QA log.

The existing `src/orbital-interface.css` from current `main` is retained as well.

## Validation status

- [x] Rebased on latest `main`.
- [x] GitHub comparison reports branch directly ahead of main, with no divergence.
- [x] PR #17 is open and GitHub currently reports it mergeable.
- [ ] Install dependencies and run `npm test`.
- [ ] Run `npm run build`.
- [ ] Browser QA on desktop and iPhone.
- [ ] Inspect every workspace for pale/white surfaces, blank panels and contrast issues.
- [ ] Check modals, popovers, dropdowns, command palette and navigation.
- [ ] Check loading, empty, error and success states.
- [ ] Check charts, tables, item icons and OSRS badges.
- [ ] Check draggable/resizable columns, chart zoom/drag, filters and saved state.
- [ ] Check reduced-motion behaviour.
- [ ] Deploy to the isolated test Worker only after validation.

## Current status

The merge-conflict problem is resolved on the replacement branch. The redesign is **not yet merged or deployed**, and build/browser QA is still outstanding. Do not describe the live test site as updated until a deployment has actually completed.
