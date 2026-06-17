# Signal Rank — Designer's Fountain (df, org_id=237)
- **Run date**: 2026-06-17
- **Total signals evaluated**: 26
- **Signals fired**: 2 (P0: 0, P1: 2, P2: 0)
- **DATA_MASS_TIER**: MINIMAL (2/18)

## Gate Summary (Signals Skipped Due to Missing Data)

| Signal | Gate Required | Gate Status | Reason |
|--------|--------------|-------------|--------|
| SIG-DECAY-01 | orders 6mo+ | PASS but no accounts meet ratio > 2.5x threshold | Staggs ratio = 0.65x (healthy) |
| SIG-DECAY-02 | portal_order_items OR sales_data | FAIL | Both absent |
| SIG-DECAY-03 | orders 6mo+ & 5+ reps | FAIL | 0 qualifying reps |
| SIG-DECAY-04 | portal_orders 12mo+ | FAIL | HAS_PORTAL_ORDERS=false |
| SIG-ANOMALY-01 | sales_data OR portal_order_items | FAIL | Both absent |
| SIG-ANOMALY-02 | inventories + (sales_data OR portal_order_items) | FAIL | No sales_data/portal_order_items |
| SIG-ANOMALY-03 | orders + portal_orders 12mo+ | FAIL | HAS_PORTAL_ORDERS=false |
| SIG-OPP-01 | portal_order_items OR sales_data | FAIL | Both absent |
| SIG-OPP-02 | portal_orders + orders | FAIL | HAS_PORTAL_ORDERS=false |
| SIG-OPP-03 | portal_order_items OR sales_data | FAIL | Both absent |
| SIG-OPP-04 | new_items + sales_data/portal_order_items | FAIL | No sales_data despite HAS_NEW_ITEMS=true |
| SIG-MOM-01 | portal_orders OR orders 6mo+ | PASS but insufficient per-account quarterly data | Only 4 accounts, max 7 orders |
| SIG-MOM-02 | sales_data/portal_order_items 12mo+ | FAIL | Both absent |
| SIG-MOM-03 | portal_orders OR orders 6mo+ | PASS but < 3 quarters AOV data per account | Insufficient data |
| SIG-RISK-02 | orders 12mo+ | PASS but no account meets $15K threshold | Max historical = $7,119 |
| SIG-RISK-04 | orders + 5+ reps | FAIL | 0 qualifying reps |
| SIG-BEH-01 | Mixpanel + orders | FAIL | MIXPANEL_USER_DATA_PRESENT=false |
| SIG-BEH-02 | Mixpanel + orders | FAIL | No per-user behavioral data |
| SIG-COMMERCE-01 | portal_orders + orders 12mo+ | FAIL | HAS_PORTAL_ORDERS=false |
| SIG-COMMERCE-02 | 10+ quotes LTM | FAIL | 0 quotes |
| SIG-COMMERCE-03 | orders 12mo+ & 10+ new buyers/mo | FAIL | Prior avg = 0.5 buyers/mo |
| SIG-PRODUCT-01 | inventories + sales/portal velocity | FAIL | No sales_data |
| SIG-TEAM-01 | portal_orders + 5+ reps | FAIL | Both fail |
| SIG-TEAM-02 | Mixpanel + 3+ reps 50+ presentations | FAIL | Both fail |

## Ranked Manifest — Fired Signals

| Rank | Signal ID | Priority | Section Home | Surprise | Dollar Impact | Actionability | SIGNAL_RANK |
|------|-----------|----------|-------------|----------|---------------|---------------|-------------|
| 1 | SIG-RISK-01 | P1 | Account Intelligence / Commerce | 2.50 | $9,180 | 3.0 | 68,850 |
| 2 | SIG-RISK-03 | P2→P1 | Platform Context | 2.11 | 1.0 | 3.0 | 6.33 |

## Section Signal Density Table

| Section | P0 | P1 | P2 | Total Density | Render? | Reason |
|---------|----|----|-----|---------------|---------|--------|
| §2 Account Intelligence | 0 | 1 | 0 | 68,850 | YES | SIG-RISK-01 |
| §3 Product Intelligence | 0 | 0 | 0 | 0 | YES | Alternate gate: HAS_INVENTORY + HAS_NEW_ITEMS |
| §4 Commerce Patterns | 0 | 0 | 0 | 0 | YES | Alternate gate: eCat orders exist (11 LTM) |
| §5 Team Intelligence | 0 | 0 | 0 | 0 | SKIP | < 5 active reps (suppression rule) |
| §6 Platform Context | 0 | 1 | 0 | 6.33 | YES | SIG-RISK-03 (escalated) |

## Render Order (fixed + fluid)

1. §1 Signal Summary (fixed first, built last)
2. §2 Account Intelligence (density: 68,850)
3. §3 Product Intelligence (alternate gate, catalog + inventory)
4. §4 Commerce Patterns (alternate gate, eCat orders)
5. §6 Platform Context (density: 6.33)
6. Appendix (fixed last)

SKIP: §5 Team Intelligence (< 5 reps)

## Top 7 Signal Summary Candidates

Given only 2 fired signals, the Signal Summary will draw heavily from section highlights and data-derived findings:

1. [POSITIVE] Staggs Interiors champion account — $7,119 from 7 orders, steady 53-day reorder cycle
2. [POSITIVE] Catalog strength — 1,496 products, 98.7% complete, ready for reps
3. [POSITIVE] 106 new introductions loaded, inventory fresh as of today
4. [INTELLIGENCE] 46 users generating 9,623 app events — significant browsing/presentation activity vs. 11 orders
5. [RISK] Revenue concentration — single account (Staggs) = 77.5% of eCat revenue
6. [RISK] Product catalog 190 days stale — last updated Dec 2025
7. [OPPORTUNITY] 778 ERP customers, only 4 active on eCat — massive onboarding opportunity (data-gap framing)

## Top 10 Accounts for Mini-Briefs

| Rank | Customer | LTM eCat | Orders | Signal Count | Top Signal |
|------|----------|----------|--------|-------------|------------|
| 1 | STAGGS INTERIORS | $7,119 | 7 | 1 | SIG-RISK-01 (concentration) |
| 2 | BEST LIGHTING & ACCESSORIES INC | $935 | 1 | 0 | Dormant (362 days) |
| 3 | CUSTOM CARPETS & INTERIORS | $850 | 2 | 0 | Dormant (259 days) |
| 4 | INTERIOR DESIGN CENTER | $276 | 1 | 0 | Dormant (319 days) |

Only 4 accounts exist — all will receive mini-briefs.
