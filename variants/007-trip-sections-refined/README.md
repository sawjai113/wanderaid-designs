# Variant 007 — Trip sections, direction C refined (owner pick, issue #43)

**Owner pick: C · Forest plates.** This page is the consolidated mock for approval: C applied to the trip-details screen,
with the two redundant blocks the owner flagged removed.

Open: `variants/007-trip-sections-refined/index.html`

## Owner's ruling (2026-12-25)

> "I think the forest plate direction is best out of the suggested. I like the looks of the asymmetric tiles but I don't know
> if it's functionally the best because I'm not sure what people might want as the larger tile and if they would all agree on this."

- **C (Forest plates) is the pick.**
- **E (Bento) was liked visually but rejected** — which section earns the big tile is not a decision that would hold across
  users. It stays on the round-5 page (`variants/006-trip-sections/`) as considered-only.
- Two redundancies flagged on the same screen: the **Who's going** card (duplicates the People tile) and the **Open group chat**
  card (duplicates the Chat tile).

## Rename: Money → Expenses (owner, 2026-12-25)

The tile title is **Expenses**, not Money. Three strings change, copy only — no layout change:

| Where | Line | Change |
|---|---|---|
| Trip-sections tile | `TripSummaryView.swift:546` | `title: "Money"` → `"Expenses"` (`moneySubtitle` “You owe $42” stays) |
| Expenses room nav title | `ExpenseViews.swift:38` | `RoomContentScaffold(navigationTitle: "Money")` → `"Expenses"` |
| Home card (unmapped balance) | `TripDashboardView.swift:1605` | “Money across trips” → “Expenses across trips” |

**Fit check (measured in the rendered mock):** the tile's text column is 146 pt at 390 pt (174 pt tile − 13 pt padding each side).
“Expenses” at 15 pt semibold measures 69.5 pt (47 % of the column, ~76 pt spare; “Money” was 48.4 pt) and at 140 % / XXL
(21 pt) 93.8 pt (64 %, still one line; “Money” was 65.6 pt). No wrap, no ellipsis, no dot collision — the dot sits in the top
row beside the plate and the title has its own line. The room nav title and the Home headline are single-line too.
**No adjustment to the subtitle, dot or tile height is needed.**

**Not renamed** (the owner named three strings): Home’s “Your money” section header, the “Owed to you” / “You owe”
metric labels, the room toolbar’s “Add Expense”, and the `MoneyMetric` / `MoneyRoomContentOrder` type names.

## What the page shows

### 1 · Before → after

Body order today (`GroupTripApp/TripSummaryView.swift` lines 43–114):

```
hero → TripSectionsGrid → WhosGoingCard → ActivityEmptyStateCard → chatActionCard
```

After:

```
hero → TripSectionsGrid → ActivityEmptyStateCard
```

- **C applied:** every active icon sits on one solid forest plate — light `forestDeep #1F4F39` with `card #FFFDF8` glyph
  (9.2 : 1), dark `forest #83C59B` with `background #12100E` glyph (9.4 : 1). Placeholders (Memories, signed-out Chat) get an
  outlined plate (`card` fill + 1 pt `border`, `secondaryText` glyph, 4.9 / 7.2 : 1) with a muted title.
- Same grid, same card size (min-height 96, radius 20, padding 13), same unread dot.

### 2 · Nothing is lost

| Removed block | Already in the tile / room |
|---|---|
| `WhosGoingCard` — avatar cluster, "7 travelers", names preview | **People** tile subtitle `7 going` + the People room (names, roles, invite, per-person activity). The hero metadata also still says "7 travelers". The card only showed a `lineLimit(1)` names line. |
| `chatActionCard` — "Open group chat / Start the shared trip conversation." | **Chat** tile: opens chat, carries the unread dot (`chatShowsUnreadDot`), and when signed out shows the same placeholder copy "Chat needs a signed-in account" with the same "coming soon" alert. |

Signed out the page is the same minus the sign-in: the Chat tile takes the placeholder treatment (see the signed-out phone
on the page). The only sentence that goes away is the chat card's "Start the shared trip conversation.".

### 3 · Tile study — should the People tile carry faces?

Shown but **not picked**: a miniature avatar row on the tile pushes it from 96 pt to ~112 pt, adds four sub-views that fight the
title at XXL, and repeats a list the room already shows in full. Keep the count only.

### 4 · Flagged (not removed): the Activity empty-state card

With the two duplicates gone, "Activity" is the only block under the tiles and the only thing on the page that is not live.
Its copy — *"Trip activity will appear here after shared updates are wired in."* — is build language, not trip language, and now
reads like a placeholder in the middle of a finished page. It is **not** redundant with any tile (there is no Activity tile) and
it was **not** part of the owner's ruling, so it stays. Options for a later round, listed on the page and not decided:
hide until there is activity · rewrite the copy in trip language · leave as is.

### 5 · XXL (140 %)

The After page at 140 % text: tiles keep two columns, subtitles wrap rather than truncate, no plate/dot collision.

## Implementation (design handoff for @coding)

Only `GroupTripApp/TripSummaryView.swift` plus a small plate style. No `AppTheme` change; no other screen touched.

1. **Body:** delete `WhosGoingCard(participants:)` (line 110) and `chatActionCard` (line 114). Order becomes hero → `TripSectionsGrid` → `ActivityEmptyStateCard`.
2. **Dead code:** delete the private `WhosGoingCard` (650–684) and `chatActionCard` (292–311); `channelChatDestination` (261) becomes unused → delete. `chatLandingDestination` stays (the Chat tile uses it).
3. **Rename (owner, 2026-12-25):** `title: "Money"` → `"Expenses"` in `TripSectionGridCard` (`TripSummaryView.swift:546`); `RoomContentScaffold(navigationTitle: "Expenses")` (`ExpenseViews.swift:38`); “Money across trips” → “Expenses across trips” (`TripDashboardView.swift:1605`). Copy only — see the rename section above for the fit check.
4. **Plate:** drop `tint:` from `TripSectionGridCard` / `PlaceholderTripSectionGridCard` and the six `AppTheme.FeatureColor.*` arguments in `TripSectionsGrid` (516–578). Draw the forest plate:
   - active: plate = `colorScheme == .dark ? Editorial.forest : Editorial.forestDeep`, glyph = `colorScheme == .dark ? Editorial.background : Editorial.card`;
   - placeholder: `card` fill + 1 pt `border` stroke, glyph `secondaryText`;
   - either a ~12-line private `TripSectionPlate` view or a `filled` style on `WaniIconBadge` (whose `tint.opacity(0.1)` back plate is what today's colours ride on).
5. **`AppTheme.FeatureColor` stays** — still used by `TripPlanningView`, `TripPlacesView`, `ChatViews`, `PeoplePreviewCard`. Only the trip-sections call sites stop using it.
6. **Tests:** no unit tests reference "Who's going" / "Open group chat" on this screen (only assistant copy does). Check the UI-test lane for taps on `Open group chat` or scrolls for "Who's going" — retarget to the Chat tile / the People tile.

**Not in this handoff:** the Activity card (flagged only), avatar faces on tiles, any grid/layout change, any other “Money”
copy (Home’s “Your money” header, the “Owed to you” / “You owe” labels, “Add Expense”, `MoneyMetric` /
`MoneyRoomContentOrder`), anything else on the trip-details screen.

## Rebuild

Generated by `~/.hermes/profiles/design/cache/scratch/sections_refined.py`. Self-contained HTML, inline SVG glyphs, no external
fonts/scripts/images.
