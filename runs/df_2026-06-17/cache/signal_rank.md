# Signal Rank — Designer's Fountain (df, org_id=237)
- **Run date**: 2026-06-17
- **Total signals fired**: 2 (P0: 0, P1: 2, P2: 0)
- **Report mode**: Mode 1: Standard Intelligence Report

## Ranked Manifest

| Rank | Signal ID | Priority | Section Home | Surprise | Dollar Impact | Actionability | SIGNAL_RANK | Headline |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | SIG-RISK-01 | P1 | Commerce Patterns | 1.95 | $7,119 | 2.0 | 27,764 | STAGGS INTERIORS represents 78% of eCat revenue — extreme single-customer concentration |
| 2 | SIG-RISK-03 | P1 (escalated from P2) | Platform Context | 2.1 | 1.0 | 1.0 | 2.1 | Product catalog 190 days stale — 1,496 products may be outdated |

## Section Signal Density Table

| Section | P0 | P1 | P2 | Total | Render Order |
| --- | --- | --- | --- | --- | --- |
| §5 Team Intelligence | 0 | 0 | 0 | 0 | SKIP (no qualifying reps) |
| §2 Account Intelligence | 0 | 0 | 0 | 0 | 1 (alternate gate: has customer data) |
| §3 Product Intelligence | 0 | 0 | 0 | 0 | 2 (alternate gate: HAS_INVENTORY = true) |
| §4 Commerce Patterns | 0 | 1 | 0 | 1 | 3 (SIG-RISK-01 concentration) |
| §6 Platform Context | 0 | 1 | 0 | 1 | 4 (SIG-RISK-03 staleness) |

**Notes:**
- §5 Team Intelligence: SKIP — 0 qualifying reps, HAS_SALES_SECTION = false
- §2 Account Intelligence: Renders via alternate include gate (activation funnel data exists with 4 active accounts)
- §3 Product Intelligence: Renders via alternate gate (HAS_INVENTORY = true, 1,071 items)
- §4 Commerce Patterns: Renders via P1 signal (SIG-RISK-01) + subsection gates (3+ subsections have data)
- §6 Platform Context: Renders via data freshness issues (14 entities > 90 days stale)

## Top 7 Signal Summary Candidates

1. **[POSITIVE/INTELLIGENCE]** STAGGS INTERIORS loyalty — 7 orders in 12 months, $7,119 LTM, averaging every 53 days. Rock-solid eCat adoption.
2. **[POSITIVE/INTELLIGENCE]** Catalog completeness at 98.7% — 1,496 visible products with only 10 missing images and 9 missing price. Best-in-class readiness.
3. **[POSITIVE/INTELLIGENCE]** User engagement 6x peer median — 25 users logged in within 90 days vs peer median of 278 annual logins. Digital catalog activity is strong.
4. **[POSITIVE/OPPORTUNITY]** 106 new introductions loaded — awaiting first orders. Fresh inventory (updated today) positions the catalog for immediate selling.
5. **[RISK]** Single-customer concentration — STAGGS INTERIORS generates 78% of all eCat revenue ($7,119 of $9,178). Three other accounts have gone dormant.
6. **[RISK]** Product catalog 190 days stale — last updated Dec 8, 2025. Collections, trade names, and smart stacks all at 190 days. Catalog may not reflect current product line.
7. **[RISK]** Three dormant accounts — BEST LIGHTING (362 days), INTERIOR DESIGN CENTER (319 days), CUSTOM CARPETS (259 days) have not reordered since mid-2025.

## Top 10 Accounts for Mini-Briefs

| Rank | Customer | LTM GMV | Orders | Signal Density | Status |
| --- | --- | --- | --- | --- | --- |
| 1 | STAGGS INTERIORS | $7,119 | 7 | Active-Loyal | Power buyer, 78% concentration |
| 2 | BEST LIGHTING & ACCESSORIES INC | $935 | 1 | Dormant | Last order 362 days ago |
| 3 | CUSTOM CARPETS & INTERIORS | $850 | 2 | Dormant | Last order 259 days ago |
| 4 | INTERIOR DESIGN CENTER | $276 | 1 | Dormant | Last order 319 days ago |

**Note**: Only 4 accounts have eCat order history. Mini-briefs will be built for all 4.

## Sections to Skip

- §5 Team Intelligence — zero fired signals AND alternate include gate fails (HAS_SALES_SECTION = false, QUALIFYING_REP_COUNT = 0)
