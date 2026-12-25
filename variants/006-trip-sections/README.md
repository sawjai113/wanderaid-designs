# Variant 006 — Trip sections, direction proposals (issue #43)

Round 5. **Proposals only — no direction picked yet, and no app code was changed.**

Open: `variants/006-trip-sections/index.html`

## The question

Owner, 2026-12-25 (GitHub issue #43):

> "The 6 buttons for the different sections inside the trip details. I do not like the colors being used in the icons because
> they deviate from our color scheme. The icons were created before the theme was added. Also i'm not sure if that lay out is
> the best fit but I can't think of a better way to lay them out. Can we have a design pass on this and get several direction
> proposals we can pick from"

Two questions, answered together in each direction:

1. **Icon colour / treatment** inside Calm Editorial — today's icons come from `AppTheme.FeatureColor` (red, warning orange,
   purple, primary blue, sand, light blue) and predate the theme.
2. **Layout of the six** — today a 2-column `LazyVGrid` of 88 pt `TripSectionGridCard`s
   (`GroupTripApp/TripSummaryView.swift:506–583`).

## Directions

| # | Name | Icon treatment | Layout |
|---|------|----------------|--------|
| A | **Ledger** | one solid forest plate per icon (T2) | six rows in one grouped card, hairline dividers, trailing chevron |
| B | **Contents** | no icons — serif numerals 01–06 | six rows, serif titles, like a contents page |
| C | **Forest plates** | solid forest plate (T2) | the existing 2 × 3 grid, otherwise unchanged |
| D | **Lead + tiles** | ink glyphs, no plate (T1) | Money as a full-width lead card ($42 in serif, `owed`), 2 × 2 compact tiles, slim Memories row |
| E | **Bento** | sand-tint plates (T3) | Places tall on the left, Itinerary/People stacked, Money/Chat, wide Memories row |

The icon treatment and the layout are independent choices: A's rows can take C's plates, B's numerals can sit in the grid, etc.

### What each one answers

- **A · Ledger** — one accent instead of six hues; rows absorb any subtitle length and are the most XXL-proof. Follows the
  grouped-list pattern the app already uses for the activity feed.
- **B · Contents** — nothing to colour, so the colour complaint cannot recur; the most editorial option and the cheapest to
  build (no tiles, no plates). Numerals are decorative (`accessibilityHidden`, 3.48 : 1).
- **C · Forest plates** — the smallest possible diff: same grid, same card size, same dot placement; only the tile behind the
  glyph changes (placeholders get an outlined plate instead of a filled one).
- **D · Lead + tiles** — gives the block a lead instead of six equal weights; the accent (`owed`) is spent only on the lead.
  Needs a small priority rule for which section leads (unread chat → money owed → open votes → first).
- **E · Bento** — a shape rather than a uniform grid; Places runs tall; plates are a warm sand tint (T3). The tallest option.

## Icon treatment study (in the page)

| | Treatment | Light | Dark | Contrast |
|---|---|---|---|---|
| T1 | Ink glyph, no plate | `primaryText` | `primaryText` | 16.0 : 1 / 14.4 : 1 on card |
| T2 | Forest plate | `forestDeep` #1F4F39 + #FFFDF8 glyph | `forest` #83C59B + #12100E glyph | 9.2 : 1 / 9.4 : 1 |
| T3 | Sand-tint plate | `sand` @ 0.18 + `forest` glyph | same | 5.5 : 1 / 5.7 : 1 |
| T4 | Hairline plate (placeholders) | `forest` glyph on 1 pt `border` | same | 6.4 : 1 / 8.2 : 1 |
| — | Today: six hues | `FeatureColor.*` | — | off-palette, not a token |

## What every direction keeps

- `EditorialSectionHeader(title: "Trip sections", subtitle: "Tap into the room you need.")`.
- The six destinations, their SF Symbols and the exact subtitles: `21 saved · 1 vote`, `3 open`, `7 going`, `You owe $42`,
  `Guest book later`, `Group thread` (and `Chat needs a signed-in account` when signed out).
- The unread dot stays `Editorial.owed`. **Note:** today's rule fires the dot for *any* content, so five of six cards carry
  one — if that reads noisy, the rule is what should change, not the layout.
- Placeholders (Memories, signed-out Chat) stay tappable and still raise the "coming soon" alert; they are only de-emphasised
  (muted title, no chevron, outlined plate).
- No new colours or assets: existing `AppTheme.Editorial` tokens only.

## XXL (140 % text)

Shown at the bottom of the page for all five. Rows and tiles all hold; subtitles wrap rather than truncate. The first pass of
D put the glyph *beside* the text in half-width tiles and the subtitles broke mid-phrase at 140 % — fixed by stacking the
glyph above the text, same as C.

## Not proposed

- **Three-up grid (3 × 2)** — 112 pt tiles at 390 pt; "Itinerary" truncates, subtitles do not fit, unusable at XXL.
- **Horizontal scroller / word chips** — hides two of six destinations and drops the counts.
- **Six re-tinted accent hues** — the palette has one accent (forest) plus a warm sand, so six distinguishable hues cannot come
  from it; this is what the complaint is about.
- **Photo-led cards** — Memories is the only section with imagery; six photo cards would be heavy and need assets that do not
  exist.
- **Duotone** — `.symbolRenderingMode(.hierarchical)` on these six SF Symbols gives only a faint two-step; a real duotone
  needs custom symbol assets. Not cheap, not proposed.

## Build cost

- **A, B, C** — cheapest: the existing card view, a `VStack` of rows with `Divider`s, or the same 2-column `LazyVGrid`; a plate
  is a `RoundedRectangle` fill behind the glyph.
- **D** — one small pure priority function for the lead + two card types.
- **E** — one tall tile (two-column `HStack` of stacks, or `Grid` with row spans on iOS 16+); slightly more layout code.

## My read (not a decision)

A is the safest answer to both questions (one accent, rows), B the most distinctive and cheapest, C the minimal colour-only
fix if the grid stays. D and E change the hierarchy more and cost a little more code.

## Rebuild

Generated by `~/.hermes/profiles/design/cache/scratch/sections_gallery.py` (writes this variant's `index.html`).
Self-contained HTML with inline SVG glyphs; no external fonts, scripts or images.
