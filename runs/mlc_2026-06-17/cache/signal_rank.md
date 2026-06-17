# Signal Rank — Matteo Lighting (mlc, org_id=221)
- **Run date**: 2026-06-17
- **Total signals evaluated**: 26
- **Total signals fired**: 6 (P0: 1, P1: 3, P2: 2)
- **Data profile**: eCat orders only — no portal_orders, no sales_data, no Clicky. Inventory present and fresh.

## Ranked Manifest

| Rank | Signal ID | Priority | Section | SIGNAL_RANK | Surprise | Dollar Impact | Description |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | SIG-RISK-02 | P0 | Account Intelligence | 822,150 | 1.45 | $189,000 | 7 dormant high-value accounts with $15K+ and 90-155 days dormant — $189K total at risk |
| 2 | SIG-BEH-01 | P1 | Team Intelligence | 15,000 | 5.0 | $1,000 | 2 reps with 274 combined presentations and zero orders (0% conversion) vs peer at 46.7% |
| 3 | SIG-RISK-03 | P1 | Platform Context | 6.96 | 3.48 | $1 | 11 entities 313 days stale — including options, option_groups, price_levels |
| 4 | INTEL-ACTIVATION-GAP | P1 | Account Intelligence | N/A | N/A | N/A | 1,211 ERP customers, only 63 active on eCat LTM (5.2% penetration) — massive onboarding whitespace |
| 5 | INTEL-MARKET-BURST | P2 | Commerce Patterns | N/A | N/A | N/A | January 2026 = $339K/54 orders (66% of LTM GMV in one month) — market show effect |
| 6 | INTEL-CATALOG-HEALTH | P2 | Product Intelligence | N/A | N/A | N/A | 99.8% catalog completeness — only 5 items missing images, 0 missing price |

## Section Signal Density Table

| Section | P0 | P1 | P2 | Total | Render Order |
| --- | --- | --- | --- | --- | --- |
| §2 Account Intelligence | 1 | 1 | 0 | 2 | 1st (fluid) |
| §4 Commerce Patterns | 0 | 0 | 1 | 1 | 2nd (fluid) |
| §3 Product Intelligence | 0 | 0 | 1 | 1 | 3rd (fluid) |
| §5 Team Intelligence | 0 | 1 | 0 | 1 | SKIP (HAS_SALES_SECTION = false) |
| §6 Platform Context | 0 | 1 | 0 | 1 | 4th (fluid) |

**§5 Team Intelligence**: SKIP — only 4 qualifying reps (threshold: 5). Behavioral data (Q-63, Q-65) available but insufficient for full team section. Key team findings folded into Account Intelligence and Commerce Patterns.

**Render order**: §1 Signal Summary → §2 Account Intelligence → §4 Commerce Patterns → §3 Product Intelligence → §6 Platform Context → Appendix

## Top 7 Signal Summary Candidates

1. **[MOMENTUM]** Rey Lighting & Accessories — 38 orders across the trailing 12 months (every 9.7 days average), $26K LTM, last ordered June 10, 2026. The most consistently engaged eCat buyer on your platform.
2. **[INTELLIGENCE]** Royaume Luminaire chain — 5 locations across Quebec (Sherbrooke, Terrebonne, Drummondville, Beauport, Sainte-Julie) placed $136K combined through eCat. Multi-location dealer relationships concentrated in one region.
3. **[INTELLIGENCE]** January 2026 Market Show Burst — $339K in eCat orders from 54 transactions, representing 66% of your trailing 12-month eCat volume in a single month. 13 new buyers onboarded during that period.
4. **[OPPORTUNITY]** eCat Activation Whitespace — 1,211 customers in your CRM but only 63 ordered through eCat in the trailing 12 months (5.2% penetration). Even onboarding 10% of the inactive base could represent significant incremental volume.
5. **[RISK]** 7 Dormant High-Value Accounts — $189K in historical eCat spend across 7 accounts silent for 90-362 days. ROYAUME LUMINAIRE SHERBROOKE ($36K, 156 days), ROYAUME LUMINAIRE TERREBONNE ($36K, 156 days), ROYAUME LUMINAIRE BEAUPORT ($29K, 156 days) lead the list.
6. **[RISK]** Data Staleness on 11 Entities — options, option_groups, price_levels, and 8 other entity types last updated August 7, 2025 (313 days ago). Customer data 148 days stale.
7. **[RISK]** Presentation-to-Close Gap — smeshwork: 151 presentations across 6 accounts, 0 orders. cmeshwork: 123 presentations across 3 accounts, 0 orders. Meanwhile hreyes converts at 46.7% on 15 presentations. 274 presentations with zero output suggests a coaching opportunity.

## Sections to Skip

- §5 Team Intelligence: HAS_SALES_SECTION = false (4 qualifying reps, threshold 5). Behavioral data (Q-63 presentation conversion, Q-65 selling time) exists but rep count insufficient for full team section.
- §6 Demand Signal Intelligence: HAS_CLICKY = false
