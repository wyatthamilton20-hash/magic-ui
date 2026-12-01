---
name: magic-ui
description: The default first-pass design skill for any UI. Use it whenever Claude designs, builds, restyles, declutters or reviews a screen, page or deck and the project has no design system of its own: dashboards, consoles, ops and map views, CRM and admin UIs, list and detail pages, forms, create dialogs, settings, onboarding, empty and error states, landing and marketing pages, docs pages, Claude artifacts, and slide decks (via the Slides artifact type). Starts with hard always/never rules and a ship check, then the Kargul Studio visual language from the MIT kargulstudio/sales-crm reference. Covers copy rules (fewer words, show exceptions, buttons name the result), page anatomy, map-first, table-first and list-with-up-next layouts, fit-to-one-screen, KPI tiles, sidebar shell, dense tables, filter menus, tags and status pills, tick meters, sparklines, cmd-K palette, act-in-place drawers, create dialogs, report drawers, motion, and a measured fit and contrast audit. Works in React + Tailwind v4 or as one plain HTML file. Ships light and dark tokens with WCAG contrast.
---

# Magic UI

A quiet, dense, near-monochrome work surface. One indigo (or ink) CTA per view, color reserved for data
(tags, meters, charts, status dots), hierarchy from six grey text steps instead of size.
Everything is 12–16px, 30px controls, 42px rows, pill buttons, 8–12px radii, power3 easing.

This is the first-pass skill: read **Hard rules** below on every job, pick the mode, then open only the
reference file the mode names. Project rules (its own AGENTS/CLAUDE/design docs, brand palette) win where
they conflict.

## Hard rules

These hold in every mode. If a later section or a reference image seems to disagree, these win.

### Always

1. **Start from the next action.** Before layout, write the title and the one sentence the screen must make
   true: `2 sends scheduled · New Year draft waiting on you`. Build the screen to serve that sentence.
2. **One filled button per view.** Indigo `#4124fb`, or ink (near-black) when the accent is busy as a data color.
   It names its result with a number or target: `Send to 17,980`, `Refund $92.00 to Visa`, `Apply to step 2`.
3. **One accent, used for data and selection only.** Meters, charts, the selected ring, the current item. Chrome
   (sidebar, headers, nav counts, icons) stays grey.
4. **Hierarchy from grey and weight, not size.** Text is 12/13/14/16, titles 20–24, weights 400/500/600.
   Numbers are the one exception: KPI values 30px/500 with a muted unit.
5. **Numbers are tabular.** `tabular-nums`, right-aligned in tables, units and denominators muted
   (`4.6 days`, `31/50`). Money gets a muted `$`.
6. **Rows hold two lines at most.** Title, then one meta line (`Sent to 17,960 · Wed, Dec 9`). IDs,
   coordinates and long timestamps move to the detail view.
7. **Status weight follows urgency.** Needs-you is the one loud pill (ink fill). Waiting is amber, late is red,
   scheduled is a blue tint, settled is a quiet grey pill with no dot.
8. **Act in place.** Row click opens a floating drawer or popover over the list. After the action, update the row
   where it is and show a toast with `Undo`.
9. **Pills and concentric radii.** Buttons, tags and pills are fully round. Cards 12px, dialogs and popovers 16px,
   drawers 20px. Each child steps one radius down.
10. **Density constants.** Controls 30px, table rows 42px, gutters 16px, one gutter held across every panel.
11. **Specific, plausible copy and data.** Named things, real dates and amounts, fictional companies. Unknown
    figures are `[__]` and listed in the reply. Never present made-up numbers as real.
12. **Design every state.** Empty, loading, error, longest string and full list, not only the happy path.
13. **Real elements.** `button`, `a`, `label` + `input`, `aria-label` on icon-only buttons, a visible focus ring,
    `role="meter"` with values on meters. Color is never the only signal: a pill always carries its word.
14. **Both themes from tokens.** No raw hex in components. Body text ≥ 4.5:1, large text and UI parts ≥ 3:1.
15. **Check the sizes.** 320px (stacks, sheets), 1024×768, 1440×900. Consoles and dashboards fit one screen.

### Never

1. Gradients, glows, glassmorphism, neon, heavy drop shadows, 3D or skeuomorphic chrome.
2. Emoji in UI, greetings (`Welcome back, Alex 👋`), exclamation marks, marketing voice inside the product.
3. Icon-in-a-colored-square KPI tiles, gauges, donuts or pies over 3 slices, chart captions.
4. A delta under every number (`↑ 12.5% from last month`). Sub-lines only for exceptions.
5. Rainbow badges, or hue in chrome: colored nav icons, colored count badges in the sidebar, tinted headers.
6. `Submit`, `Confirm`, `Save`, `OK` or `Continue` on a primary when a result can be named.
7. Two filled buttons in one view, outlined buttons for depth, a button row of 4+ equal choices.
8. An `Are you sure?` modal when Undo is possible.
9. Placeholder-as-label, helper text that explains the form, more than one helper line per field.
10. `—`, `n/a`, `None` or `0` fillers in cells that have no value. Leave them blank.
11. `transition-all`, bouncy or springy popups, staggered row entrances, parallax, autoplay carousels.
12. Centered, hero-sized headings inside an app, or text above 24px other than KPI numbers.
13. Lorem ipsum, `John Doe`, `Acme Inc`, `$1,234.56` on every row, or stock-photo people.
14. Code, icons, fonts or images copied from paid or restricted UI kits. Take the idea, write it fresh.
15. Text that clips without a fade, or a label that truncates before its value.

### Ship check

Answer each before you hand it over. Any "no" goes back.

- In 3 seconds, can a stranger tell what needs doing and where to click?
- Exactly one filled button in each view?
- Zero hue outside data, selection and status?
- Every primary names its result?
- Console words outside tables ≤ 40 (`fitAudit().words`)?
- Light and dark both checked, contrast measured after any token change?
- Tab order works, focus ring shows, 320px stacks cleanly?
- Empty and error states exist?

## Pick the mode first

| The ask | Mode | Read |
|---|---|---|
| dashboard, console, admin, CRM, ops/map view, KPI page | Dashboard (default) | `references/dashboards.md`, then components/tokens as needed |
| list + detail page, create dialog, form, settings, onboarding, auth, empty/error state, mobile screen | App screen | `references/screens.md`, plus dashboards.md §1 copy rules |
| landing page, marketing site, pricing, waitlist, product page | Page | `references/pages.md` |
| deck, slides, pitch, review, readout, one slide | Slides | `references/slides.md` + `assets/magic-deck.css` |
| PDF report, one-pager, memo, weekly summary on paper | Print | `references/print.md` + `assets/magic-print.css` (after `magic-plain.css`) |
| About tab, docs page, long read | Document | `references/pages.md` §5 and dashboards.md §2 (About) |

All modes share one palette, one type pair (Inter + IBM Plex Mono), the hard rules, the noise budget and
`references/sources.md`. Never mix modes in one file: a deck does not embed dashboard chrome, a dashboard does
not use slide sizes, a landing page does not borrow console density.

## Files

| Path | What |
|---|---|
| `references/dashboards.md` | dashboard playbook: copy rules, page anatomy, map-first / table-first / process layouts, handoff map (§3h), three-state ownership (§3c), gaps panel (§3i), knowledge pages, hierarchy switcher, generated header sentence, sensitive subjects (§8), fit one screen, KPI tile, verification, single-file and artifact notes |
| `references/screens.md` | app screens outside dashboards: list with up-next strip, create dialog, report drawer, forms, settings, empty/loading/error states, onboarding and auth, mobile |
| `references/pages.md` | landing, pricing, waitlist and docs pages: section order, hero, proof, copy rules, what never ships |
| `references/sources.md` | the reference passes (2026-11): what each reference gave and where it lives; Process Atlas applied example; pulling references from X; read before inventing a new pattern |
| `references/slides.md` | slides mode: where decks go (Slides artifact type), 25-word slide budget, 5-size type scale, 11 slide kinds, motion, checks |
| `references/print.md` | print mode: one-page report memo as PDF (Letter page, memo structure, numbered sections, IBCS/Few notation, one-page and overflow checks) |
| `assets/magic-print.css` | print layer, load after `magic-plain.css`: Letter page, pt spacing scale, numbered sections, scorecard with bullet graphs, fixed-layout tables, week strip |
| `assets/magic-deck.css` | publish as `project/deck.css` in a Slides artifact: tokens, type scale, index, hero number, KPI strip, cards, pills, table, meters, footer, rise motion |
| `references/tokens.md` | every color token light↔dark with contrast ratios, tag tones, radii, spacing, shadows, easings, type scale, fonts, install steps |
| `references/components.md` | class recipes + TSX for shell, sidebar, header, table, outline grid, filter menu, tags, badges, segment bar, sparkline, command, overlays, tabs, buttons, inputs, cards; Radix → Base UI mapping |
| `references/motion.md` | curves, per-element durations, recipes, what never animates, reduced motion |
| `assets/magic-tokens.css` | drop-in Tailwind v4 block: `:root` light, `.dark` dark, `@theme inline`, easings, `@utility` type scale, reduced-motion |
| `assets/magic-variants.ts` | `buttonVariants`, `tagVariants` (cva) and `k.*` class strings |
| `assets/filter-menu.tsx` | split-label single-select menu on `@base-ui/react` Menu |
| `assets/command-palette.tsx` | cmdk + Base UI Dialog palette parts + `useCommandShortcut` |
| `assets/segment-bar.tsx`, `assets/sparkline.tsx` | data micro-visuals (plain React) |
| `assets/sliding-number.tsx` / `sliding-number-css.tsx` | odometer digits (motion spring / zero-dep CSS) |
| `assets/sidebar-resizer.tsx` | drag + keyboard resizable sidebar edge, persisted width |
| `assets/easings.ts` | power curves as bezier tuples, durations, spring |
| `assets/magic-plain.css` | tokens + core classes (`.k-card`, `.k-float`, `.k-tile`, `.k-btn`, `.k-seg`, `.k-chip`, `.k-tag`, `.k-row`, `.k-meter`, `.k-fade`) plus the reference-pass set (`.k-num`, `.k-ticks`, `.k-pips`, `.k-split`, `.k-req`, `.k-pill`, `.k-well`, `.k-drawer`, `.k-dimmable`, `.k-radio-card`, `.k-check-row`, `.k-toast`, `.k-bars`, `.k-rank`, `.k-asof`, `.k-kbd`) plus `.k-mode` (`.human|.assist|.auto`) and `.k-gap` without Tailwind |
| `assets/fit-audit.js` | `fitAudit({roots,scrollers,pairs})` in the page: page overflow, container overflow, clipped text, overlapping overlays |
| `assets/check-contrast.mjs` | `node check-contrast.mjs [tokens.css]`, which re-measures every text pair in both themes |
| `NOTICE` | MIT attribution (Kargul Studio, motion-primitives) |

TSX assets import `cn` from `@/lib/utils` (shadcn convention) and expect the token CSS to be loaded. Single-file
pages use `magic-plain.css` instead.

## Workflow

0. **Set the copy budget.** List every string the screen shows and cut with dashboards.md §1: show exceptions
   not normal states, one next-action sentence, one-word labels, say each thing once, explanations go to an
   About/Docs tab.
1. **Recon the target.** Find the Tailwind entry CSS, `components/ui/*`, the primitive library (Radix vs
   `@base-ui/react`), the theme switch (`.dark` class?), and the font setup. Read the project's own
   AGENTS/CLAUDE/design docs first. Project rules win where they conflict. Ask before replacing a brand
   palette the owner chose.
2. **Install tokens.** Copy `assets/magic-tokens.css` next to the entry CSS and import it after
   `tailwindcss` + `tw-animate-css`. Remove the old shadcn `:root`/`.dark`/`@theme inline` color blocks, and keep
   project-only tokens (charts, brand) in their own block. Back up any file you overwrite if the project asks.
3. **Restyle primitives in place.** Swap class strings in the existing `components/ui/*` using
   components.md. Do not add a second primitive library. Map Radix state selectors to Base UI ones (table in
   components.md §0).
4. **Compose screens** from the patterns: app bar → header (switcher, title, next-action line, live controls) →
   work area. Pick the layout in dashboards.md §3 (map-first floating cards, table-first, process). Table-first:
   toolbar (filters left, Export + primary right) → scrolling table → outline-grid footer → right sheet.
4b. **Fit one screen** for consoles and ops views (dashboards.md §4): height chain, shared-height rows, dense
   lists, cards that shed detail, clamped KPI lines, fades instead of cut lines.
5. **Verify.** Run `assets/fit-audit.js` at 1024×768, 1280×720, 1440×900, 1920×1080 and 2560×1440 plus the
   late/full state (all zeros, no clips). Run `node assets/check-contrast.mjs` after any token change, check both themes, check 320px width
   (filters collapse to a bottom sheet, sidebar becomes a sheet), and tab through every control (focus ring
   `ring-2 ring-ring/60`).

## Principles

- **Noise budget.** No small grey explainer text on the work surface: KPI tiles are label + number + one
  visual, sub-lines only for exceptions, empty cells blank, no chart captions. Keep visible words outside tables
  ≤ 40 per console screen (`fitAudit().words`). See dashboards.md §1.
- **Words are a cost.** The data talks; chrome stays quiet. Status chips appear only when something needs
  attention, labels are one or two words, and anything explanatory lives off the work surface.
- **Show what to do next, then let them do it here.** The title line states the slip and the next action; the
  primary names its result (`Refund $92.00 to Visa`); acting happens in a drawer or popover over the list, with
  the consequence visible and Undo after. See dashboards.md §8.
- **One screen.** A console never scrolls the page. Lists, cards and tiles shed detail by container size
  before anything clips, and partial lines fade instead of being cut.

- **Grey ladder, not size ladder.** Text roles: `foreground` (values) > `icon`/`chip` > `soft` (secondary copy,
  resting menu items) > `muted-foreground` (`$` prefix, meta) > `subtle` (table heads, labels, placeholders) >
  `faint` (decorative eyebrows, units, denominators). Text sizes stay at 12/14/16 (18–24 for titles). Numbers are
  the exception: KPI values are 30px/500 `.k-num` with muted units, so the eye lands on the number first.
- **Mono for machine strings.** IDs, dates, clocks, zoom %, counts in meters and column eyebrows use the mono;
  names and sentences never do.
- **One fill.** Exactly one primary action per view: indigo `#4124fb` by default, or ink (near-black,
  `.k-btn.ink`) when hue is already busy with data. Everything else is `secondary` (white/near-black pill +
  `shadow-control`), `subtle`, or `ghost`.
- **Color = data.** Hue appears only in tags (categorical), status pills (tone by urgency), meters and charts,
  status dot (teal), danger dot (unread), and the selection ring. Amber means waiting, red means the promise
  slips, accent means selected or an agent at work. Never decorate chrome with hue.
- **Loud only when it needs you.** A status that needs action is the one inverse ink pill on the row; settled
  states are quiet grey pills with no dot.
- **Shadows elevate, borders structure.** Buttons/cards/overlays use layered shadows; rows, dividers,
  inputs and overlay edges use 1px `border`/`line-strong`. Inside sheets, dividers are
  `shadow-[inset_0_-1px_0_var(--line-strong)]` so they never move layout.
- **Density constants.** Controls 30px (`h-[30px]`, `size-[30px]`, `p-[9px]` + 12px text), icon buttons 24/30,
  table head 38 / row 42, sheet header 56 / footer 62, command input 48 / item 40. Gutters `px-4` (page),
  `p-3` (sidebar), `p-5` (sheet sections), `px-6` (sheet/dialog chrome). Tag gap 3px.
- **Pills and concentric radii.** Buttons, tags, badges `rounded-full`; menus/inputs/cards `rounded-lg`; dialogs,
  popovers, command `rounded-xl`; items inside a padded container step down one radius.
- **Width-stable states.** Tabs reserve bold width with an invisible twin; numbers use `tabular-nums`;
  percent columns `w-[4ch] text-right`; sliding numbers keep fixed digit widths.
- **Motion is short and asymmetric.** Enter 200ms power3-out, exit 150ms power3-in (dialogs 250/200, sheets
  350/250). Hover is a 150ms color change. Nothing staggers, bounces, or animates rows.
- **Overlays over navigation.** Row click opens a floating drawer (400px, 12px inset, 20px radius) over a
  blurred, dimmed list with the picked row lifted; use the edge sheet (560px) only for long read-only detail. Owner chip opens a
  profile sheet. ⌘K opens the palette. Mobile filters open a bottom sheet with a "Show N results" primary.

## Do

- Use the tokens (`bg-hover`, `bg-overlay`, `text-chevron`, `shadow-control`) instead of `white/6`, `#898b8d`, raw
  shadows, so light mode works.
- Name transition properties: `transition-[background-color,color,box-shadow] duration-150 ease-power3-out`.
- Right-align numeric columns with `justify-end tabular-nums`; prefix currency with a `text-muted-foreground` `$`.
- Pair every segment bar/sparkline with the number it encodes, and give meters `role="meter"` + `aria-valuenow`.
- Give icon-only buttons `aria-label`; keep `sr-only` titles/descriptions on sheets, dialogs and command.
- Use the outline-grid pattern (`grid gap-px p-px` + children `outline-1 outline-border`) for tiled footers and
  stat grids, and `divide-y` for plain stacked lists.
- Keep icons 12px (`size-3`) in sm buttons and meta rows, 14px (`size-3.5`) in nav/icon buttons/inputs, and 16px
  (`size-4`) for close X and checkboxes. Use one stroke family with `currentColor`.
- Use `text-[16px] sm:text-[14px]` on inputs (iOS zoom) and `leading-[1.45]` on any text that wraps 3+ lines.
- In dark mode, if AA matters, apply the strict overrides in tokens.md (`--subtle: #858585`,
  `--muted-foreground: #8f8f8f`).

## Don't

- Don't use `next/image`, `next/font`, `next/link`, SVGR imports or the reference's `Asset`/Rive/Lottie stack. Use
  plain `<img>`/inline SVG/lucide at the sizes above.
- Don't add a second accent color, gradients, glows, or glassmorphism. Blur only modal backdrops and the rows
  behind an act-in-place drawer.
- Don't write `Submit`, `Confirm` or `Save` on a primary when you can name the result with its number.
- Don't use icon-in-a-square KPI tiles, gauges, or greetings (`Hello, Alex 👋`); they cost space and decide nothing.
- Don't use `transition-all`, spring/bounce on popups, staggered row entrances, or sliding tab indicators.
- Don't use `text-faint` or `text-subtle` for information a user must read on `card`/`muted` surfaces in dark
  mode (2.5–3.0:1).
- Don't put borders on buttons or cards for depth (use the shadow tokens), and don't double borders between tiles.
- Don't make tags carry status semantics. Tag hues are categories. Status uses segment tones/dots + text.
- Don't scale fonts up for hierarchy. Change the grey step or the weight (400/500/600 only).
- Don't copy Inter/InterDisplay font files from the reference (OFL, separate license). Install via
  `@fontsource-variable/inter`.
- Don't publish numbers, targets or new screens in a client project without that project's approval rules.
