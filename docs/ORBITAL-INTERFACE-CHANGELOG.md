# OSRS Hub Orbital Interface — change log

This document tracks the visual-system work on the isolated test build.

## Target

- Repository: `lewisxatk/osrshubtest`
- Branch: `livery/watched-earth-v1`
- Pull request: [#15 — Apply Watched.earth-inspired Orbital Interface](https://github.com/lewisxatk/osrshubtest/pull/15)
- Scope: test branch only; no production deployment.

## Design system

- One theme: Orbital Interface.
- Near-black canvas, charcoal surfaces, warm off-white text, restrained amber targeting accent.
- Martian Mono for instrumentation and data labels; Instrument Sans for interface copy; Instrument Serif for occasional editorial emphasis.
- Square panels and controls, fine technical borders, clipped corner marks, crosshair cues and subtle grid texture.
- Consistent semantic colours for positive, negative and warning states.
- Responsive rules for narrow iPhone layouts and wide desktop workspaces.
- Reduced-motion support.

## Coverage

The global layer is designed to unify the Market, Trading Terminal, Screener, Analysis, Watchlists, Alerts, Finance, Dashboard, Account Studio, Combat Studio, Quest Pathway, Levelling, OSRS Brain, Money Makers, Recipes, High Alcher and Tools & Utilities. It also covers shared navigation, search, dropdowns, command palette, popovers, dialogs, drawers, forms, tables, chart tooltips, loading and empty states.

## Motion added

All motion is native CSS; no paid service, API key, hosted animation asset or new runtime dependency is required.

- Ambient scan sweep across the page.
- Slow abstract radar sweep and rotating reticle in the command-centre hero (no Earth/globe imagery).
- Restrained live-status pulse.
- Page entrance and staggered data/list arrival.
- Button border signal on hover.
- Existing market price flash feedback retained.
- Reduced-motion preferences disable non-essential motion.

## Free animation research

- Motion: MIT, good React layout/gesture and presence transitions.
- Anime.js: MIT, useful for timeline and SVG/data-point choreography.
- AutoAnimate: MIT, useful for list and filter changes.
- GSAP: free for permitted commercial use under the GSAP Standard No Charge licence; not MIT/open source.
- CSS keyframes: zero dependency and the preferred option for ambient HUD effects.

The current implementation deliberately uses CSS only. Motion/Anime.js/AutoAnimate remain optional future tools, not installed dependencies.

## Update log

### Pass 1 — Core visual identity
- Added `src/watched-interface.css`.
- Loaded the three typefaces and updated the test boot screen.
- Set the Orbital theme at startup and removed the theme selector from the visible header.
- Applied the first global surfaces, corner brackets, typography, nav and Trading Terminal treatment.

### Pass 2 — Workspace consistency
- Added shared dark token aliases for legacy `--surface`, `--panel`, `--hub-*`, `--oh-*`, Trading Terminal, Combat Studio, Quest Pathway and Loadout variables.
- Added overrides for older light-theme card, form, modal, filter, empty-state and loading-state styles.
- Harmonised Combat Studio and Trading Terminal accents with the same amber/green/red semantic palette.
- Kept OSRS item icons, badges, charts and underlying app interactions intact.

### Pass 3 — Motion and details
- Added subtle native button hover signalling, data/list entrance motion, radar sweep and reticle movement.
- Added corner coordinate marks to chart/table surfaces.
- Added `prefers-reduced-motion` handling.
- Corrected the radar reticle's responsive CSS dimensions.

## Validation status

- GitHub source writes succeeded on the isolated feature branch.
- CSS brace/parenthesis and key HTML/CSP checks have been performed.
- GitHub Actions has not yet returned a workflow run for the branch/PR.
- A local install/build could not be run in this environment because outbound GitHub access was unavailable.
- Therefore, this is not yet marked as runtime-verified or deployed. Visual inspection at desktop and iPhone widths remains outstanding.

## Next QA checklist

- [ ] Run `npm test`.
- [ ] Run `npm run build`.
- [ ] Check every workspace at desktop width.
- [ ] Check every workspace at iPhone width.
- [ ] Check every modal, popover, dropdown and command palette.
- [ ] Check no white surfaces, blank panels or unreadable contrast remain.
- [ ] Check loading, empty, error and success states.
- [ ] Check charts, tables, item icons and OSRS badges remain legible.
- [ ] Check reduced-motion behaviour.
- [ ] Deploy only to the isolated test Worker after validation.


## 2026-12-14 — Ember redesign and mobile navigation

### Direction
Replaced the earlier corner-bracket-heavy Orbital treatment with a more substantial Ember interface direction: near-black surfaces, strong orange accents, warm white typography, Space Grotesk display/UI type and IBM Plex Mono instrumentation. The prior multi-corner background graphics are explicitly removed from buttons and card surfaces in the final override layer.

### Implementation changes
- Added Anime.js 5.0.1 (MIT) as a runtime dependency; the item price-history SVG line paths now draw in with a short stagger when the selected range, chart mode or data count changes. The effect respects `prefers-reduced-motion` and cancels active runs on cleanup.
- Rebuilt the mobile navigation as a floating five-destination dock with a full-screen, grouped workspace menu for the deeper tool hierarchy. Added a labelled close control, larger touch targets, safe-area spacing and a dedicated orange active state.
- Reworked chart surfaces, axes, grid, tooltip, range controls and item-action controls to use the Ember materials. Replaced the pale chart canvas and filter surfaces with dark panels and restrained orange signal styling.
- Added broad legacy workspace overrides for filter/search panels, tables, cards, dialogs, Trading Terminal, Combat Studio, Quest Pathway, Loadout, High Alcher, account and utility surfaces.
- Preserved the existing filter/search/table/chart interactions and the existing desktop navigation/layout.

### Files changed
- `src/watched-interface.css`
- `src/main.jsx`
- `package.json`
- `index.html`

### Validation still required
This commit has not yet been built or visually checked in a browser. Verify the package install, `npm test`, `npm run build`, all page families, chart interactions, movable/resizable columns, filter persistence, mobile menu opening/closing and iPhone safe-area behaviour before merging or deploying.

- Follow-up polish: the mobile dock labels the fifth destination **Menu**, anchors the active marker to its own tab, and removes the legacy alternate chart-colour palette so the orange/white chart identity stays consistent.
