# magic-ui

**A Claude Code skill for the first pass at any UI: dashboards, app screens, forms, landing pages and decks. Hard rules first, so the first draft already looks right.**

Quiet, dense, near-monochrome screens. One accent color. Big numbers, small labels, and a single sentence that tells you where to act. Light and dark themes with measured WCAG contrast. Works with React + Tailwind v4, or as one plain HTML file.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/img/after-dashboard-dark.png">
  <img alt="A sales dashboard built with magic-ui: one header sentence, a KPI strip, a 'Needs you' table and two small charts" src="docs/img/after-dashboard.png">
</picture>

## Before and after

The same screens with the same mock data. **Before** recreates the style that AI tools often produce with no design guidance. **After** follows the magic-ui rules. Both pages are in `docs/showcase/`.

All data on these screens is made up. "Harbor & Pine" is a fictional event-rental company.

### 1. Sales dashboard

**Before**

![Before: a generic SaaS dashboard with a gradient sidebar, emoji, five colored buttons, icon KPI cards, a gradient area chart and a donut chart](docs/img/before-dashboard.png)

**After**

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/img/after-dashboard-dark.png">
  <img alt="After: the magic-ui dashboard" src="docs/img/after-dashboard.png">
</picture>

| Before | After |
|---|---|
| "Welcome back, Alex! 👋 Here's what's happening…" | One sentence with the facts and the next step: **$412K** booked, **6% ahead** of plan · Review Kailua wedding |
| Five buttons in five colors | One primary button: **+ New quote** |
| "↑ 12.5% from last month" under every number | A number, a muted unit and a meter. Sub-lines only for exceptions |
| "Recent Orders" | **Needs you**: only rows that need action, with a plain-language *Why it matters* column |
| Rainbow status badges | Pill weight follows urgency: black = act now, amber = waiting, red = late |
| Chart captions ("dashed line = last year") | No captions. The current week is lighter because it is still running |

### 2. Refund flow

**Before**

![Before: a centered modal form with five required fields, helper text and a yellow warning box](docs/img/before-orders.png)

**After**

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/img/after-orders-dark.png">
  <img alt="After: a floating drawer over a blurred order list, with the selected row still sharp" src="docs/img/after-orders.png">
</picture>

| Before | After |
|---|---|
| Modal covers the list | Floating drawer. The list blurs, but the chosen order stays sharp |
| "Reason for refund *" text field | The customer's own words, quoted |
| Multi-select dropdown with "Use Ctrl/Cmd to select…" | Check rows with item and price. Unchecked items are struck through |
| "Refund method" dropdown + 5–10 day warning | Two cards that state the result: **Back by Dec 2** or **Today, +10%** |
| **Submit** | **Refund $92.00 to Visa** |

### 3. Campaigns list, create dialog, report drawer

Built from the rules alone, after a campaigns screen the owner picked as a reference ([R9](references/sources.md)).
Ideas only, no code from the original kit.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/img/after-campaigns-dark.png">
  <img alt="Campaigns page: an Up next strip of three cards, then a table with tick meters for open rate" src="docs/img/after-campaigns.png">
</picture>

| Create dialog | Report drawer |
|---|---|
| ![New campaign dialog with type cards, recipient count, exclusions and a cost line](docs/img/after-campaigns-new.png) | ![Floating report drawer over the dimmed list, with stat tiles, a 48-hour chart and top links](docs/img/after-campaigns-report.png) |

| Reference did | Magic does |
|---|---|
| `—` in every empty metric cell | Blank cells |
| Orange count badge in the sidebar | Grey mono count. Hue is for data |
| Green "Sent" on every finished row | Quiet grey "Sent". The one loud pill is the draft that needs a date |
| Two-fact helper under the name field | One: `Subscribers see the subject` |

## Hard rules

Every job starts with 15 always-rules, 15 never-rules and an 8-question ship check at the top of
[`SKILL.md`](SKILL.md#hard-rules). A few:

- One filled button per view, and it names its result: `Send to 17,980`, not `Submit`
- One accent, for data and selection only. Chrome stays grey
- Hierarchy from grey and weight, not font size
- No gradients, glows, emoji, greetings, gauges or `Are you sure?` modals

## What the skill contains

| Path | What it is |
|---|---|
| `SKILL.md` | Entry point: hard rules, ship check, and which file to read for which task |
| `references/screens.md` | List pages, create dialogs, report drawers, forms, settings, empty and error states, phones |
| `references/pages.md` | Landing, pricing, waitlist and docs pages |
| `references/dashboards.md` | Copy rules, page anatomy, layouts, fit-to-one-screen recipe, checks |
| `references/components.md` | Class recipes for tiles, tables, pills, drawers, filter menus, cmd-K |
| `references/tokens.md` | Light and dark tokens with contrast ratios |
| `references/motion.md` | Easing curves and durations, reduced-motion rules |
| `references/slides.md` | Decks in the same look |
| `assets/magic-tokens.css` | Drop-in Tailwind v4 tokens |
| `assets/magic-plain.css` | The same look without Tailwind, for single HTML files |
| `assets/magic-deck.css` | Slide styles |
| `assets/*.tsx` | React components: segment bar, sparkline, sliding number, filter menu, command palette, sidebar resizer |
| `assets/check-contrast.mjs` | Measures WCAG contrast for every text token in both themes |
| `assets/fit-audit.js` | Checks a page for clipping, scrollbars and word count |
| `docs/showcase/` | The HTML source of the screenshots above |

## Install

**Recommended: as a plugin** (Claude Code 2.1.275 or later). Run once on each computer:

```
/plugin install magic-ui --marketplace wyatthamilton20-hash/magic-ui
```

On older versions: `/plugin marketplace add wyatthamilton20-hash/magic-ui`, then `/plugin install magic-ui@magic-ui`.
Updates arrive through `/plugin marketplace update magic-ui`, or automatically if you turn on auto-update for
the marketplace in `/plugin`.

**Or clone it as a plain skill.** Personal (all projects):

```bash
git clone https://github.com/wyatthamilton20-hash/magic-ui ~/.claude/skills/magic-ui
```

One project only (commit it so your team gets it too):

```bash
git clone https://github.com/wyatthamilton20-hash/magic-ui .claude/skills/magic-ui
```

Or with the skills CLI:

```bash
npx skills add wyatthamilton20-hash/magic-ui
```

Restart Claude Code. The skill loads when you ask Claude to design or build a screen, page, dashboard or deck. You can also type `/magic-ui`.

## Update

Plugin: `/plugin marketplace update magic-ui`. Clone: `git -C ~/.claude/skills/magic-ui pull`.

## Try the showcase

Open `docs/showcase/after-dashboard.html` or `after-campaigns.html` in a browser. Add `#dark` to the URL for the dark theme. The campaigns page also takes `#new` (create dialog) and `#report` (report drawer).

## Credits and license

The visual language comes from [kargulstudio/sales-crm](https://github.com/kargulstudio/sales-crm) (MIT). This project is not affiliated with Kargul Studio. See [NOTICE](NOTICE).

MIT. See [LICENSE](LICENSE).
