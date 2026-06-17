# Signal Rank — RENWIL (rw, org_id=248)
- **Run date**: 2026-06-16
- **Mode**: Mode 1 (Standard)
- **Total signals fired**: 11 (P0: 8, P1: 1, P2: 2)

## Ranked Manifest

| Rank | Signal ID | Priority | Entity | SIGNAL_RANK | Section Home |
| --- | --- | --- | --- | --- | --- |
| 1 | SIG-RISK-02 | P0 | Ticking Stripe — $227K dormant, 243 days silent | 6,205,531 | Account Intelligence |
| 2 | SIG-BEH-01 | P1 | B. Graham — 94 presentations, 8 orders (8.5% conv vs 61% peer) | 532,743 | Team Intelligence |
| 3 | SIG-DECAY-01 | P0 | Interior Design House — 4.4x reorder decay, $37K LTM | 490,816 | Account Intelligence |
| 4 | SIG-DECAY-01 | P0 | Schneiderman's Furniture — 3.7x decay, $40K LTM | 446,364 | Account Intelligence |
| 5 | SIG-DECAY-01 | P0 | Gauvreau Design — 5.6x decay, $25K LTM | 417,883 | Account Intelligence |
| 6 | SIG-DECAY-01 | P0 | Allan Moore & Associates — 3.4x decay, $29K LTM | 300,237 | Account Intelligence |
| 7 | SIG-DECAY-01 | P0 | Maison Olive — 2.6x decay, $33K LTM | 256,058 | Account Intelligence |
| 8 | SIG-BEH-02 | P2 | Laurie Reinhardt — 1,918 events, 4 orders | 192,000 | Team Intelligence |
| 9 | SIG-RISK-02 | P0 | These Four Walls — $30K dormant, 161 days silent | 90,078 | Account Intelligence |
| 10 | SIG-RISK-02 | P0 | Elite Home Staging — $23K dormant, 225 days silent | 68,910 | Account Intelligence |
| 11 | SIG-RISK-03 | P2 | Options 221 days stale, portal_orders 95 days, 11 entities 300+ days | 7 | Platform Context |

## Section Signal Density Table

| Section | P0 | P1 | P2 | Total | Render Order |
| --- | --- | --- | --- | --- | --- |
| Account Intelligence | 8 | 0 | 0 | 8 | 1 (HIGHEST) |
| Team Intelligence | 0 | 1 | 1 | 2 | 2 |
| Commerce Patterns | 0 | 0 | 0 | 0 | 3 (data-driven) |
| Platform Context | 0 | 0 | 1 | 1 | 4 |
| Product Intelligence | 0 | 0 | 0 | 0 | SKIP |

## Top 7 Signal Summary Candidates

1. **Ticking Stripe** — $227K in historical eCat spend, silent for 243 days. Your highest-value dormant account is 4x overdue. (SIG-RISK-02, RANK 6.2M)
2. **Interior Design House** — reorder rhythm collapsed to 4.4x normal cadence, $37K LTM at risk. 88 days since last order vs 20-day average. (SIG-DECAY-01, RANK 491K)
3. **Schneiderman's Furniture** — dual signal: reorder decay at 3.7x normal AND classified dormant at 96 days silent. $40K LTM account. (SIG-DECAY-01 + SIG-RISK-02, combined RANK 639K)
4. **Gauvreau Design** — 5.6x reorder decay, the highest ratio detected. $25K LTM. Last ordered 25 days ago but historically orders every 4.5 days. (SIG-DECAY-01, RANK 418K)
5. **B. Graham** — 94 customer-facing presentations but only 8 orders (8.5% conversion). Peer median: 61%. Estimated upside: ~$25K if conversion improved to half peer rate. (SIG-BEH-01, RANK 533K)
6. **$594K in dormant high-value accounts** — 20 accounts with $15K+ historical spend are past 90 days of silence. Combined LTM at risk. (SIG-RISK-02 aggregate)
7. **New buyer acquisition declining 58%** — from ~107/month (H2 2025) to ~45/month (H1 2026). Natural attrition may outpace new onboarding. (Derived from Q-41)

## Top 10 Accounts (for mini-briefs)

See `cache/top_accounts.md`.

## Sections to Skip

- **Product Intelligence** — 0 P0/P1 signals. No sales_data or portal_order_items available for item-level analysis (Ghost SKU, Stock-Out, NBP, Category Breakout all gated off). Catalog completeness at 99.9% (Q-07). Nothing actionable.
- **Demand Signal Intelligence** — No 3.0 section guide exists. Clicky data (Q-CL-01) shows 1-2 daily unique visitors — insufficient traffic for meaningful demand signal analysis.
- **Peer Benchmarking** — Disabled per section manifest.

## Gated-Off Signals

| Signal | Gate | Reason |
| --- | --- | --- |
| SIG-DECAY-02 | portal_order_items OR sales_data | Neither present |
| SIG-DECAY-04 | portal_orders 12+ months | HAS_PORTAL_ORDERS=False |
| SIG-ANOMALY-01 | sales_data OR portal_order_items | Neither present |
| SIG-ANOMALY-02 | inventories + (sales_data OR portal_order_items) | No item-level transaction data |
| SIG-ANOMALY-03 | orders + portal_orders both | HAS_PORTAL_ORDERS=False |
| SIG-OPP-01 | portal_order_items OR sales_data | Neither present |
| SIG-OPP-02 | portal_orders + orders | HAS_PORTAL_ORDERS=False |
| SIG-OPP-03 | portal_order_items OR sales_data | Neither present |
| SIG-OPP-04 | new items + transaction data | HAS_SALES_DATA=False |
| SIG-MOM-01 | portal_orders OR orders 6+ months | Q-ORG-VELOCITY not in cache |
| SIG-MOM-02 | sales_data OR portal_order_items 12+ months | Neither present |
| SIG-MOM-03 | portal_orders OR orders 6+ months | Q-ORG-PRICE-SHIFT not in cache |
| SIG-RISK-01 | orders OR portal_orders | Top 5 = 17% (below 40% threshold), no single customer > 20% |
| SIG-RISK-04 | orders with rep attribution | Per-rep GMV not available in cache |
| SIG-DECAY-03 | orders 6+ months, 5+ reps | Q-06 not in cache |
