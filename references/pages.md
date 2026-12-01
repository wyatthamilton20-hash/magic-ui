# Pages: landing, pricing, waitlist, docs

First pass for anything people read before they use the product. The hard rules in SKILL.md hold. What changes:
pages scroll, type can climb higher, and there is more air. The palette, fonts, one-accent rule and copy
discipline do not change.

## 1. Section order (landing page)

```
nav       logo · 3–4 links · secondary `Sign in` · primary `Start free`        (sticky, 56px, blurs only on scroll)
hero      eyebrow (optional) · headline · one sentence · primary + quiet secondary · the product itself
proof     one row: logos (grey, same height) or one hard number (`$4.2M booked through it last year`)
how       3 steps or 3 features, each = short title + one sentence + a real UI crop
detail    1–2 alternating sections that show the product doing the job, with the outcome as the heading
pricing   2–3 tiers (see §3) or a single line + link
faq       5–7 questions people actually ask, as a disclosure list
cta       the headline restated as a promise + the same primary
footer    small, grey, two or three columns of links
```

Cut any section that does not answer "why should I care" or "why should I believe it".

## 2. Hero

- **Headline** 44–56px/600, -0.03em, max 8 words, says the outcome: `Quotes that close themselves`. Not the
  category (`AI-powered sales platform`).
- **One sentence** under it, 18px `muted-foreground`, max 20 words: who it is for and what changes.
- **Buttons**: one primary that names the result (`Start free`, `Book a 15-min demo`), one ghost or text link.
  Never two filled buttons.
- **The visual is the product**: a real screen built with this skill, in a 16px-radius frame with
  `shadow-overlay`, not an illustration, not a stock photo, not floating 3D shapes.
- Left-aligned by default. Center only when the hero is text-only.

## 3. Pricing

- 2–3 tiers in equal cards. The recommended one gets the 2px ring and the only filled button; the others are
  secondary.
- Price 36px/600 + muted `/mo`. Under it one line saying who it is for.
- Feature lists: 4–6 items per tier, only the differences. A full comparison table goes below, collapsed.
- Show the annual saving as a fact (`$96/yr off`), not a badge with a percent sign and confetti.

## 4. Copy for pages

- Lead with the pain or the outcome, not the feature. `Stop chasing deposits` beats `Automated payment reminders`.
- Headings are sentences or fragments that carry a claim. No `Features`, `Why us`, `Our solution`.
- One idea per section. If a section needs two paragraphs, it is two sections or a docs page.
- Numbers beat adjectives: `Set up in 9 minutes` over `Lightning-fast setup`.
- Never: `revolutionary`, `seamless`, `next-gen`, `unlock`, `supercharge`, `empower`, `elevate`, `in today's fast-paced world`.
- Social proof is specific: a name, a role, a company, one sentence with a number. No five-star rows without a source.

## 5. Docs and long reads

- One column, 680–720px measure, 16px/1.6 body, headings 24/20/16 at 600.
- Number top sections `01 / 02 / 03` with a big numeral when it is an About page (dashboards.md §2).
- Code blocks in IBM Plex Mono 13px on `card`, 12px radius, a copy button top-right.
- A sticky table of contents on the right above 1200px; hidden below.
- Callouts: one style, `card` background, a one-word bold lead (`Note`, `Warning` in danger). No colored
  boxes for every kind.

## 6. Layout and motion

- Section padding 96–128px vertical on desktop, 64px on phones. Content max width 1120px; text max 640px.
- Grid of 12 with 24px gutters. Feature grids are 3-up on desktop, 1-up on phones, never 2-up with an orphan.
- Motion: sections may fade and rise 8px once, 400ms power3-out, when they enter the viewport. Nothing loops,
  nothing follows the cursor, no parallax, no autoplay video with sound.
- Images: real product crops at 2x, `loading="lazy"` below the fold, explicit width and height.

## 7. Never on a page

- Gradient mesh or aurora backgrounds, glow behind the hero, glass cards, 3D blobs.
- A hero of stock photography or AI-generated people.
- More than one accent color, or the accent on body text.
- Popups on load, cookie walls taller than 120px, chat bubbles that open themselves.
- Countdown timers and fake scarcity (`Only 3 spots left!`) unless they are true.
- Logo walls of companies that are not customers.
