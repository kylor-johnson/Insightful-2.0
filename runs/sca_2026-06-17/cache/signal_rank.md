# Signal Detection — Shadow Catchers (sca, org_id=90)
- **Run date**: 2026-06-17
- **Report mode**: Mode 1: Standard Intelligence Report
- **Total signals evaluated**: 26
- **Signals fired**: 8 (P0: 3, P1: 3, P2: 2)

## Ranked Manifest

| Rank | Signal ID | Priority | Section | surprise_score | dollar_impact | actionability | SIGNAL_RANK | Valence |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | SIG-RISK-01 | P1 | Commerce | 1.43 | $654,133 | 2.0 | 1,870,860 | negative |
| 2 | SIG-RISK-02 (GDC) | P0 | Accounts | 4.48 | $112,032 | 3.0 | 1,505,710 | negative |
| 3 | SIG-DECAY-01 (GDC) | P0 | Accounts | 2.90 | $112,032 | 3.0 | 974,678 | negative |
| 4 | SIG-MOM-MARKET | P1 | Commerce | 1.78 | $693,525 | 2.0 | 2,468,949 | positive |
| 5 | SIG-MOM-HFC | P1 | Commerce | 3.54 | $1,151,296 | 2.0 | 8,151,176 | positive |
| 6 | SIG-MOM-POWER-USER | P2 | Team | 2.0 | $660,000 | 2.0 | 2,640,000 | positive |
| 7 | SIG-RISK-02 (Gary Riggs) | P0 | Accounts | 1.0 | $21,569 | 3.0 | 64,707 | negative |
| 8 | SIG-RISK-02 (Bay Design) | P0 | Accounts | 1.0 | $16,690 | 3.0 | 50,070 | negative |
| 9 | SIG-RISK-03 (staleness) | P1→escalated | Platform | 3.48 | $1 | 2.0 | 6.96 | negative |
| 10 | SIG-MOM-AOV | P2 | Commerce | 1.67 | $2,073,137 | 1.0 | 3,462,139 | positive |

## Section Signal Density Table

| Section | P0 | P1 | P2 | Total | Render Order |
| --- | --- | --- | --- | --- | --- |
| §2 Account Intelligence | 3 | 0 | 0 | 3 | 2nd (after Team) |
| §3 Product Intelligence | 0 | 0 | 0 | 0 | 4th (alternate gate: HAS_INVENTORY) |
| §4 Commerce Patterns | 0 | 3 | 1 | 4 | 1st (highest density) |
| §5 Team Intelligence | 0 | 0 | 1 | 1 | FIXED (always after §1) |

**Section render order**: §1 Signal Summary → §5 Team Intelligence → §4 Commerce Patterns → §2 Account Intelligence → §3 Product Intelligence

## Top 7 Signal Summary Candidates

1. **[POSITIVE] HFC workflow captures $1.15M** — 108 Hold-for-Confirmation orders averaging $10,660 prove eCat handles Shadow Catchers' largest project-based deals (May 2025–May 2026). [Commerce]
2. **[POSITIVE] Q2 2026 on pace for record quarter** — $693K in April–June (partial) already surpasses any complete prior quarter, with market momentum accelerating. [Commerce]
3. **[POSITIVE] $2.1M in eCat sales from 411 orders** — $5,044 average order value across 100 active buyers demonstrates strong adoption of digital ordering for premium lighting/furniture. [Commerce]
4. **[INTELLIGENCE] Market-synchronized ordering pattern** — 82% of annual eCat volume concentrates in four market months (Jul, Oct, Jan, Apr), revealing a team that uses eCat intensively at High Point and Atlanta markets. [Commerce]
5. **[RISK] GDC reorder silence at 2.9× normal cadence** — $112K LTM account last ordered Jan 16, 2026 (151 days). Historical rhythm: every 52.6 days. Missed the April market window entirely. [Accounts]
6. **[RISK] 12 post-market accounts at risk** — $156K in combined LTM eCat spend from accounts that last ordered October 2025 and did NOT return at April 2026 market. [Accounts]
7. **[RISK] Inventory data 313 days stale** — last updated Aug 7, 2025. Reps showing customers products with no current stock visibility. [Platform/Product]

## Top 10 Accounts for Mini-Briefs

See `cache/top_accounts.md`.

## Sections to Skip

- §6 Platform/Demand: HAS_CLICKY = False, no alternate gate data
