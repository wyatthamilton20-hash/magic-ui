# Print mode: one-page report memo (PDF)

Use for a report that is read on paper or as a PDF: weekly summary, owner memo, one-pager, executive summary.
It is not a dashboard printed out. No cards, no shadows, no pills, no truncated table rows.
Same palette and type pair as the rest of Magic. CSS: `assets/magic-print.css`.

Sources (2026-11-23 research pass): Stephen Few, *Bullet Graph Design Spec*; IBCS notation (UNIFY rules);
Tufte (data-ink, word-sized graphics); FT Visual Vocabulary; jsath `html-to-pdf` skill (MIT, fixed-page CSS
and page-count check). No public skill covers one-page business reports, so this file holds the rules.

## 1. Page

- Letter, `@page{size:Letter;margin:0}`. One `.page` box 8.5×11in, `overflow:hidden`. Margins 0.5in top/bottom, 0.65in sides.
- Units in pt. Body 10pt, tables 9pt, notes 7.5pt minimum. Nothing below 7.5pt.
- Render with headless Chrome (`--print-to-pdf --no-pdf-header-footer`), `print-color-adjust:exact`.
- The build must fail when the PDF is not exactly one page (`pdfinfo` page count) **and** when content runs past the bottom
  margin. `.page{overflow:hidden}` keeps the PDF at one page while it hides the overflow, so the page count alone passes a
  cut-off page. Measure it: a small script on page load writes `max(child.bottom) - (page.bottom - padding)` to `body[data-overflow]`, read
  it with `chrome --headless --dump-dom --window-size=816,1056`, fail if > 0. Do not let the browser shrink to fit.

## 2. Structure (memo, top to bottom)

1. **Masthead**: one line. Eyebrow left (`ACME · WEEKLY SALES`), period and `as of` right, hairline under it.
2. **Action title**: one sentence, 16–18pt / 600, that states the main fact and its cause. Not a topic label.
3. **Scorecard table**: the few measures as rows, columns *This week · 4-wk avg · Last year · Δ*, plus one bullet graph
   per row. This replaces KPI tiles.
4. **Numbered points** (3, max 5): one sentence each, numbers in bold, 25 words or fewer.
5. **Study section** (optional, e.g. "Lost bids over $2.5K"): numbered findings, each = the fact sentence + a muted
   `Do next:` line, beside one small chart that carries all the findings.
6. **Detail**: one small table, 4–6 rows max ("the jobs that moved the week"). Never a list per measure.
7. **Footnote**: one line, 15 words max. Definitions live in the README, not on the page.

### Sections (2026-11-23: readers asked for more obvious sections)

- Each section is a numbered block: a 1.5pt ink rule across the top, and a 1.1in left gutter with the number
  (18pt/600) over the name (10pt/600) and, if needed, one 7.5pt scope line (`2025–26 · win rate`). Content sits right.
- 3 sections is the target. Merge before adding: a column pair `value + change` beats two columns; a share
  (`53% of lost`) beats a sentence that says "is over half".
- Exceptions only: show a flag (red `Check: …`) when something needs a look; never a "✓ all fine" line.

### Spacing and alignment that survive any text (2026-11-23)

- One scale, in pt: 2 · 4 · 6 · 12 · 18 (`--p1..--p5`). Section gap 18, rule-to-content 6, cell padding 4, group gaps 12.
- Tables are `table-layout:fixed` with explicit column widths, so rows in stacked tables line up.
- Fixed row heights (`--row` 20pt single line, `--row2` 30pt value-over-change). Numbers right-aligned in their own
  column; a change sits on a second line under its value, never beside it, so values align down the column.
- Single-line cells: `nowrap` + `overflow:hidden` + `text-overflow:ellipsis`. Prose cells: clamp to 3 lines.
  Title: clamp to 2 lines. An exception flag gets its own line so an ellipsis never hides it.
- Big numbers: `$1.2M`, `1,234`, changes over 999% print as `>+999%`. Missing values stay blank.
- `.page` is a flex column: set `.page>*{flex-shrink:0}`. Without it the browser squeezes blocks to fit, clamps
  and ellipses hide the cut, and the bottom-overflow check passes on a cut-off page (found 2026-11-23).
- Leave room: the real page keeps ~1in free at the bottom; that is the budget the worst case uses.
- Verify with a **stress render** (a flag in your render script that swaps in worst-case data): long names everywhere, 7-figure $, 4-digit counts, a
  2-line title, six reps, a flag, doubled prose. It must pass the same checks as the real page:
  1 page, no bottom overflow, no text cut without an ellipsis, nothing *visible* past the right content edge
  (an element clipped by an ellipsis parent does not count).

## 3. Notation (IBCS + Few)

| Scenario | Mark |
|---|---|
| Actual (this week) | solid ink bar (`--foreground`), 1/3 of the row height |
| Previous year | solid light grey bar behind it (`--line-strong`), lighter = older |
| Average / target | short perpendicular tick, 2px ink at 75% |
| Plan | outlined bar, white fill (not used yet) |
| Variance | text in `--trend` (good) or `--danger` (bad). Good/bad, not up/down: more lost $ is red |

- Scale starts at zero. Light, thin ticks; no gridlines, no chart boxes.
- One accent at most (indigo) for the single highlight; ink and greys do the rest.
- A segment chart (win rate by segment) is grey bars with ink for the bars the text is about, and an ink tick for the overall rate.

## 4. Words

- Same budget as dashboards §1: every string must change a decision.
- The LLM writes only the action title and the numbered points. The numbers come from a deterministic script.
- Bold the numbers in sentences automatically (regex on `$…K/M` and `…%`), never by hand.
