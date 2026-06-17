# Signal Rank — Maxim Lighting (mli, org_id=137)
- **Run date**: 2026-06-17
- **Report mode**: Mode 1 (Standard)
- **Total signals evaluated**: 26
- **Signals fired**: 7 (P0: 2, P1: 3, P2: 2)

---

## Ranked Manifest

| Rank | Signal ID | Signal Name | Priority | Section | Surprise | Dollar Impact | Actionability | SIGNAL_RANK | Valence |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | SIG-ANOMALY-02 | Stock-Out on High-Demand Items | P0 | Product | 5.0 | $6,100,000 | 3.0 | 91,500,000 | RISK |
| 2 | SIG-RISK-02 | Dormant High-Value Accounts | P0 | Account | 3.96 | $565,000 | 3.0 | 6,712,200 | RISK |
| 3 | SIG-BEH-01 | Presentation-to-Close Conversion Gap | P1 | Team→Commerce | 5.0 | $112,500 | 3.0 | 1,687,500 | OPPORTUNITY |
| 4 | SIG-RISK-01 | Customer Revenue Concentration | P1 | Account | 1.15 | $307,000 | 2.0 | 706,100 | RISK |
| 5 | SIG-OPP-04 | New Item Adoption Gap | P2 | Product | 2.0 | $50,000 | 2.0 | 200,000 | OPPORTUNITY |
| 6 | SIG-RISK-03 | Data Staleness (Core Entities) | P1 | Platform | 3.48 | $1 | 2.0 | 6.96 | RISK |
| 7 | SIG-COMMERCE-03 | Buyer Acquisition Cliff | P1 | Commerce | 2.0 | $1 | 2.0 | 4.0 | RISK |

## Signals Not Fired

| Signal ID | Reason |
| --- | --- |
| SIG-DECAY-01 | Q-ORG-DECAY returned 0 rows — no accounts met the 5-order minimum + 2.5x gap threshold |
| SIG-DECAY-02 | No item-level decay data |
| SIG-DECAY-03 | HAS_SALES_SECTION=false (only 1 qualifying rep) |
| SIG-DECAY-04 | HAS_PORTAL_ORDERS=false — no ERP order data for YoY comparison |
| SIG-ANOMALY-01 | Q-ORG-GHOST returned 0 rows — no ghost SKUs detected |
| SIG-ANOMALY-03 | Requires both eCat + portal_orders — only eCat present |
| SIG-OPP-01 | Q-ORG-NBP not executed — requires multi-customer item-level history |
| SIG-OPP-02 | HAS_PORTAL_ORDERS=false |
| SIG-OPP-03 | Q-ORG-NBP not executed |
| SIG-MOM-01 | Q-ORG-VELOCITY not executed |
| SIG-MOM-02 | Insufficient category YoY data |
| SIG-MOM-03 | Q-ORG-PRICE-SHIFT not executed |
| SIG-RISK-04 | Only 1 qualifying rep — below threshold |
| SIG-BEH-02 | Subsumed by SIG-BEH-01 (same underlying data) |
| SIG-COMMERCE-01 | HAS_PORTAL_ORDERS=false — capture rate not computable |
| SIG-COMMERCE-02 | Only 3 quote orders — below threshold |
| SIG-PRODUCT-01 | Velocity trend data not available |
| SIG-TEAM-01 | HAS_PORTAL_ORDERS=false |
| SIG-TEAM-02 | HAS_SALES_SECTION=false |

---

## Section Signal Density Table

| Section | P0 | P1 | P2 | Total | Render Order |
| --- | --- | --- | --- | --- | --- |
| §5 Team Intelligence | — | — | — | 0 | SKIP (HAS_SALES_SECTION=false) |
| §2 Account Intelligence | 1 | 1 | 0 | 2 | 1st (tied, wins on P0 count) |
| §3 Product Intelligence | 1 | 0 | 1 | 2 | 2nd (tied, lower P1) |
| §4 Commerce Patterns | 0 | 2 | 0 | 2 | 3rd (no P0) |
| §6 Platform Context | 0 | 1 | 0 | 1 | 4th |

**Render order**: Signal Summary → Account Intelligence → Product Intelligence → Commerce Patterns → Platform Context

Note: §5 Team Intelligence is skipped (only 1 qualifying rep). SIG-BEH-01 (conversion gap) is reassigned to Commerce Patterns where it contextualizes the ordering behavior.

---

## Top 7 Signal Summary Candidates

1. **[POSITIVE/INTELLIGENCE] Extraordinary platform engagement** — 91 users generated 193,415 events in the trailing 12 months. Maxim's team conducts 70,433 product searches, creates 2,467 PDF catalogs, and targets 6,934 customer selections annually through eCat. This is 337% above the Commerce-Active peer median for logins.
2. **[POSITIVE/INTELLIGENCE] $690K in eCat orders from 92 transactions** — an AOV of $7,502 driven by a focused user base. The platform generates meaningful commerce despite minimal ordering adoption across the rep base.
3. **[OPPORTUNITY] Massive untapped ordering potential** — 18 of 20 tracked reps with 200+ presentations have 0% order conversion. If the top 5 presentation-heavy reps converted at even 1%, that's an estimated ~$112K in incremental annual eCat volume.
4. **[RISK] Stock-outs on 9 of Maxim's top 20 selling items** — $6.1M in LTM revenue affected. Trim 57664WTBK ($282K), Lateral 10283SWBK ($230K), and Rail 52102SN ($229K) all at zero available qty. Most have receipts scheduled within 2–3 weeks.
5. **[RISK] 20 high-value accounts dormant since January 2026** — $565K in historical eCat GMV across accounts that last ordered 153–175 days ago. All clustered around the same January window, suggesting a batch ordering event with no follow-through.
6. **[RISK] Revenue concentration: top 5 accounts = 46% of eCat GMV** — Lighting Inc Austin alone represents 15% ($99K). Manageable given the $690K base but worth diversifying.
7. **[RISK] 9 core data entities 313 days stale** — Options, option groups, contract prices, and matrix options last updated August 2025. This degrades the iPad catalog experience for reps actively browsing.

---

## Sections to Skip

| Section | Reason |
| --- | --- |
| §5 Team Intelligence | HAS_SALES_SECTION=false (1 qualifying rep, threshold ≥5) |
| §6 Demand Signal | HAS_CLICKY=false |
