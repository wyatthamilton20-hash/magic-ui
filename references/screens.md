# App screens

Everything in a product that is not a dashboard: list and detail pages, create dialogs, report drawers, forms,
settings, onboarding, auth, empty and error states, and phones. The hard rules in SKILL.md and the copy rules in
dashboards.md §1 still apply. This file adds what changes per screen type.

The list, dialog and drawer recipes come from the campaigns reference (R9 in sources.md). They are written fresh
from the screen, not from its source code.

## 1. List page with an "Up next" strip (campaigns, R9)

Use when items have a lifecycle (scheduled → sent, draft → live) and the next few matter more than the rest:
email campaigns, posts, releases, shipments, events, invoices.

```
shell     sidebar (grouped nav, 11px caps group labels) | breadcrumb `Workspace › Campaigns` · search · bell
header    title 22/600 · one line: what this page is for or the state     right: secondary `Templates` · ink `+ New campaign`
up next   card: `Up next  2 scheduled · 1 draft`  then 3 equal item cards in a row
list      card: `All campaigns` + `Newest first · 8 of 24`
          toolbar: segmented filter with muted counts (All 24 | Sent 19 | Scheduled 2 | Drafts 3) · search · period select
          table → footer fact line (`19 sent in the last 90 days`) + pager (`Page 1 of 3  ‹ ›`)
```

- **Up next card.** Left a 40px date tile (day 17/500 over a mono caps month `DEC`, 10px); drafts get an icon
  tile instead. Title 14/500, status pill top-right, one meta line (`Wed, Dec 16 · 9:00 AM · 850 subscribers`).
  Max three cards. Fewer than three items: the cards grow; zero: hide the strip, never show an empty one.
- **Table rows.** 28px icon tile, title 14/500 + one muted meta line. Scheduled rows show the send time as a
  small chip with a calendar icon (a promise), sent rows show it as plain text (a fact). Draft rows say
  `Edited 2h ago` instead of a date.
- **Rate in a cell.** Value left (`47.9%`, tabular), then a 60–80px tick meter (`.k-ticks`, accent ticks over
  track ticks). The accent only appears in these meters.
- **Empty metric cells stay blank** for scheduled and draft rows. R9 fills them with `—`; we do not.
- **Row menu.** A `⋯` icon button at the end of the row, visible on hover and on focus, always in the DOM.
- **Filters.** The segmented control holds the lifecycle states with counts in `subtle`; a zero count hides
  unless active. Search and period sit right. No filter row of 5+ dropdowns.

## 2. Create dialog (R9 "New campaign")

The dialog that starts a new thing. Centered, 520px, 16px radius, `shadow-overlay`, backdrop dims the page.

```
header    28px icon tile · title 16/600 · one line ≤ 8 words           close X
fields    Type      3 radio cards in a row: icon, title 14/500, consequence ≤ 4 words (`One send to a list`)
          Name      input, prefilled with a sensible default
          Send to   select showing the count (`All contacts · 18,420`)
          Exclude   removable chips with counts (`Unsubscribed 312 ×`) + `+ Add exclusion`
          When      segmented `Send now | Schedule` · date select · time select
                    one consequence line (`Sends after the design step · batches over 10 min`)
footer    left: the cost or result, number loud (`17,980 sends · $8.99`), source muted (`from $3,420 balance`)
          right: `Cancel` (ghost) · ink primary that names the next step (`Continue to design`)
```

- Labels sit above fields, 12/500 `soft`. Never placeholder-as-label.
- At most one helper line per field, only when it prevents a mistake. R9's name helper states two facts (the team
  sees the name, subscribers see the subject line); keep one: `Subscribers see the subject`.
- Radio cards: selected = 2px ring in the primary color plus a filled radio dot. Unselected cards are flat on
  `card`, no border.
- Disabled schedule controls stay visible but quiet when `Send now` is picked, so the dialog does not jump.
- The footer total updates live as fields change. If it costs money, it shows before the click.
- Enter submits, Esc closes, focus starts in the first empty field.

## 3. Report drawer (R9 campaign detail)

Row click on a finished item opens the floating drawer (dashboards.md §8) as a read-mostly report, 420px.

```
header    icon tile · title 16/600 + status pill · one meta line (`Fri, Nov 27 · 7:00 AM · 17,640 recipients`)   X
stats     2×2 tiles: label · number 22/500 · delta chip (`▲ +9.0 pts`, green tint) · one muted line (`avg 49.1%`)
chart     `Opens in the first 48 hours`: this item (accent line) vs workspace average (accent 40%),
          area ≤ 8%, 4 dotted gridlines, hover = dark tooltip pill `24h · 49.8% opened` + a ringed point
list      `Top links  2,252 clicks`: name, value, muted %, full-width tick meter under each row; tail row `6 other links`
fine      quiet rows without meters: Bounced 128 · 0.7%, Unsubscribed, Marked as spam
footer    muted note left (`5-day attribution`) · secondary `Duplicate` · ink primary `View full report`
```

- Delta chips compare to something named (`avg`, `last send`), never to nothing.
- Secondary actions confirm in place: `Duplicate` flips to `Duplicated ✓` and a toast says
  `Black Friday duplicated as a draft · Open`. No navigation, no modal.
- The tile sub-line follows the noise budget: one fact, ≤ 4 words, or nothing.

## 4. Forms and settings

- One column, 480–560px wide, labels above. Group with a 14/600 heading and 24px between groups, not boxes.
- Settings pages: left a section list (sticky), right the groups. Each setting row: label + one-line effect on
  the left, the control on the right. Toggles apply instantly with a toast; text fields save with one
  `Save changes` bar that appears only when something changed, and names what changed when it can
  (`Save 2 changes`).
- Validate on blur, not on every keystroke. The error sits under the field in `danger`, says how to fix it
  (`Use a work email`), and the field gets a 1px danger ring. Never clear what the user typed.
- Required is the default; mark the optional ones (`Optional`) instead of starring the required ones.
- Destructive actions live at the bottom in their own group, with a red text button. Deleting something big asks
  for the name typed back; deleting something small uses Undo.
- Inputs are 30px in dense UI, 36–40px in forms people fill once (signup, checkout). Mobile inputs are 16px text.

## 5. Empty, loading and error states

- **Empty (first use).** Where the list would be: one 14/500 line saying what will appear (`Campaigns you send
  show up here`), one primary that creates the first one, optional template chips. No illustration over 120px,
  no mascots.
- **Empty (filtered).** `No drafts match "spring"` + `Clear search`. Never the first-use state.
- **Loading.** Skeleton rows in the real layout (same heights, `track` color, no shimmer over 1.5s cycle).
  Under 300ms show nothing. Buttons that wait show a spinner inside and keep their width.
- **Error.** Say what failed and the one way out: `Couldn't load campaigns · Retry`. Keep the shell and any
  cached data on screen. Codes go in a details disclosure, not the headline.
- **Partial.** Show what loaded; mark the missing part in place (`Revenue unavailable · Retry`).

## 6. Onboarding and auth

- Auth: one centered card 380px on the plain background, logo, title (`Sign in to Harbor & Pine`), the fields,
  one primary (`Sign in`, the one place a verb alone is fine), SSO buttons as secondary above or below. No
  split-screen marketing panel unless the brand asks.
- Onboarding is the product with a short checklist (3–5 steps, `2 of 4 done`) in a dismissible card. No
  multi-page tour, no coach marks covering the UI.
- Ask only what the next screen needs. Defer the rest to settings.

## 7. Phones (≤ 640px)

- Sidebar becomes a sheet behind a menu button; the page title moves into the top bar.
- Tables become stacked rows: title + meta left, the one key number right. Extra columns go to the drawer.
- Drawers become bottom sheets (16px top radius, drag handle, 90% max height). Filters open a bottom sheet with
  `Show 12 results`.
- The primary is a full-width bottom bar only on forms and checkouts; elsewhere it stays in the header.
- Hit targets ≥ 44px even when the visual control is 30px (pad the hit area).
