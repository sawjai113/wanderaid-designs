# wanderaid-designs

Interactive HTML design explorations for **Wanderaid** (Group Trip App). Every round is a set of throwaway mockup variants you can review from any device — the point is to compare directions, not to ship production code.

## Live site

https://sawjai113.github.io/wanderaid-designs/

## Selected direction

The selected app direction is the **Calm Editorial** visual language. It started with the Calm User Dashboard and now includes an app-wide Round 4 screen set for the major follow-on pages.

The earlier Utilitarian Dense and Playful Social variants are no longer shown in the gallery so future work can focus on the approved direction.

Implementation tracking:

- App spec: `Group Trip App/docs/plans/calm-user-dashboard-design-direction.md`
- GitHub issue: https://github.com/sawjai113/GroupTrip/issues/1

### Round 5 — Trip sections: owner pick C, refined (issue #43)

The owner picked **C · Forest plates** (one forest plate per icon on the existing 2 × 3 grid). E · Bento was liked but
not chosen. This round also removes two blocks the owner flagged as redundant on the same screen.

Review first:

- Refined before → after, implementation notes: [`variants/007-trip-sections-refined/index.html`](variants/007-trip-sections-refined/index.html)
- The proposal round (considered only): [`variants/006-trip-sections/index.html`](variants/006-trip-sections/index.html)

What changes on the trip-details page:

- Body order: hero → Trip sections → Activity (the Who’s going card and the Open group chat card are removed — both were
  duplicates of the People and Chat tiles, which keep their count, unread dot and signed-out copy).
- Icons: solid forest plate (light `forestDeep`, dark `forest`), cream / dark glyph; placeholders get an outlined plate.
- Rename (owner, 2026-12-25): the tile, the room nav title and the Home card become **Expenses** (was Money); copy-only, fits the tile at 390 pt and XXL.
- Flagged, not removed: the Activity empty-state card reads like a placeholder now that it is the only block under the tiles.
- Not included: avatar faces on tiles, any grid/bento change, anything else on the page.

### Round 5 (archive) — Trip sections direction proposals (issue #43)

A design pass on the six “Trip sections” cards on the trip-details screen — the icon colours predate Calm Editorial
(`AppTheme.FeatureColor`) and the 2 × 3 grid may not be the best layout. Proposals only; nothing picked, no app code changed.

Review first:

- Directions (light + dark, XXL pass, icon study): [`variants/006-trip-sections/index.html`](variants/006-trip-sections/index.html)

| # | Direction | Icon treatment | Layout |
|---|-----------|----------------|--------|
| A | **Ledger** | solid forest plate | six rows in one grouped card |
| B | **Contents** | none — serif numerals 01–06 | six serif rows like a contents page |
| C | **Forest plates** | solid forest plate | the existing 2 × 3 grid, colour fixed only |
| D | **Lead + tiles** | ink glyphs, no plate | Money as a full-width lead card + 2 × 2 compact tiles |
| E | **Bento** | sand-tint plates | Places tall, then stacked tiles, wide Memories row |

Key points:

- Icon treatment and layout are independent: any treatment can sit in any layout.
- Every direction keeps the section header, the six SF Symbols, the exact subtitles and the `owed` unread dot.
- No new colours or assets; existing `AppTheme.Editorial` tokens only.
- Not proposed: 3 × 2 grid, horizontal scroller, six re-tinted hues, photo cards, duotone.

### Round 4 — Calm App Screens

This screen set explores how the selected Calm Editorial direction scales beyond the dashboard.

Review first:

- App-wide screen set: [`variants/004-calm-app-screens/index.html`](variants/004-calm-app-screens/index.html)

Included screens:

- Current Trip / Trip Detail
- All Trips
- Expenses / Balances
- People / Participants
- Places
- Itinerary / Planning
- Create / Join / Invite
- Confirmations / destructive actions

Key design decisions:

- Keep the same light/dark tokens and forest-green accent language across pages.
- Use emotional trip/photo anchors on trip-level screens.
- Prioritize current-user next actions, balances, roles, and decisions.
- Prefer tappable rows/cards and contextual controls over repeated large buttons.
- Give destructive confirmations enough room for shared-data safety copy.

### Round 3 — Calm User Dashboard

User feedback shifted the home page from a trip-centered landing page to a current-user dashboard.

| # | Stance | One-liner |
|---|--------|-----------|
| 1c | **Calm User Dashboard** | Keeps the tappable current/future trip card and past-trip access, but surfaces user-centered info: net outstanding balance, decisions, personal actions, profile-menu create/join, and bottom navigation. |
| 1d | **Calm User Dashboard Dark** | Same dashboard structure translated into warm dark surfaces with cream typography, subdued borders, and forest-green highlights. |

Review first:

- Light: [`variants/001c-calm-user-dashboard/index.html`](variants/001c-calm-user-dashboard/index.html)
- Dark: [`variants/001d-calm-user-dashboard-dark/index.html`](variants/001d-calm-user-dashboard-dark/index.html)

Key design decisions:

- The current trip card remains visually prominent, but the whole card is tappable instead of using internal buttons.
- The old trip-level “spent” metric becomes a user-level **net outstanding** card.
- Drill-in rows split money into **Owed to you** and **You owe** across trips.
- **Needs your attention** appears above the money card so actionable items lead.
- Create/join actions move into the top-right profile dropdown.
- Bottom navigation introduces `Dashboard`, `Current`, and `All Trips`, anchored to the bottom edge.
- Past trips stay easy to find, but no longer compete with the primary user dashboard.
- Dark mode should preserve the same information hierarchy instead of becoming a separate layout.

## Prior calm references

### Round 2 — Trip Dashboard refinement

| # | Stance | One-liner |
|---|--------|-----------|
| 1b | **Calm Editorial Refined** | Warm travel-journal feel with clearer app actions, a “today at a glance” anchor, quieter stats, and calm collaboration cues. |

Reference: [`variants/001b-calm-editorial-refined/index.html`](variants/001b-calm-editorial-refined/index.html)

### Round 1 — Trip Dashboard exploration

| # | Stance | One-liner |
|---|--------|-----------|
| 1 | **Calm Editorial** | Travel-journal warmth: serif type, paper tones, forest-green accent, content-first. |

Reference: [`variants/001-calm-editorial/index.html`](variants/001-calm-editorial/index.html)

## How to review

- Open the live site (or `index.html` locally) — it embeds the current calm variants plus prior calm references in phone frames.
- Click **Open full screen** on a variant to try it on a real phone.
- Mockups are interactive: profile menu, tappable current trip card, and collapsible past trips.
- All content is fake sample data.

## Workflow

1. I build/refine the selected direction from the real app structure.
2. You review on any device and call out what feels right/wrong.
3. Once the mockup feels close, the winning direction gets translated into SwiftUI + design tokens.

## Conventions

- Self-contained HTML (inline CSS/JS, system fonts) — opens anywhere, no build step.
- Realistic fake content only, no lorem ipsum.
- Every revision is a commit — history doubles as the design log.
