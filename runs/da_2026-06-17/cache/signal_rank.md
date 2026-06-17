# Signal Rank — Dainolite Ltd. (da, org_id=62)
- **Run date**: 2026-06-17
- **Total signals evaluated**: 26
- **Signals fired**: 10
- **P0 fired**: 2 | **P1 fired**: 5 | **P2 fired**: 3

## Data Availability Notes

- HAS_PORTAL_ORDERS = False → Signals requiring portal_orders SKIPPED: SIG-DECAY-04, SIG-ANOMALY-03, SIG-OPP-01, SIG-OPP-02, SIG-OPP-03, SIG-COMMERCE-01, SIG-COMMERCE-02, SIG-TEAM-01, SIG-MOM-01, SIG-MOM-03
- HAS_CLICKY = False → No demand/portal section
- Q-ORG-DECAY returned 0 rows → SIG-DECAY-01 did not fire
- Q-ORG-GHOST returned 0 rows → SIG-ANOMALY-01 did not fire

---

## Ranked Manifest (all fired signals, ordered by SIGNAL_RANK descending)

| Rank | Signal ID | Priority | Section Home | Surprise | Dollar Impact | Actionability | SIGNAL_RANK | Valence |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | SIG-DECAY-03 | P1 | Team Intelligence (§5) | 4.00 | $501,371 | 3.0 | 6,016,452 | RISK |
| 2 | SIG-RISK-04 | P1 | Team Intelligence (§5) | 1.04 | $1,536,845 | 2.0 | 3,196,636 | RISK |
| 3 | SIG-TEAM-02 | P1 | Team Intelligence (§5) | 1.73 | $256,700 | 3.0 | 1,332,273 | OPPORTUNITY |
| 4 | SIG-ANOMALY-02 | P0 | Product Intelligence (§3) | 2.00 | $248,000 | 3.0 | 1,488,000 | RISK |
| 5 | SIG-BEH-01 | P1 | Team Intelligence (§5) | 5.00 | $41,872 | 3.0 | 628,080 | OPPORTUNITY |
| 6 | SIG-RISK-02 | P0 | Account Intelligence (§2) | 0.66 | $16,377 | 3.0 | 32,427 | RISK |
| 7 | SIG-OPP-04 | P2 | Product Intelligence (§3) | 2.00 | $50,000 | 2.0 | 200,000 | OPPORTUNITY |
| 8 | SIG-RISK-03 | P2 | Platform Context (§6) | 1.50 | $1 | 1.0 | 1.50 | RISK |
| 9 | SIG-BEH-02 | P2 | Team Intelligence (§5) | 4.62 | $25,000 | 2.0 | 231,000 | RISK |
| 10 | SIG-COMMERCE-03 | P1 | Commerce Patterns (§4) | — | — | — | — | POSITIVE (reversed — new buyer acquisition INCREASED) |

### Positive Momentum Signals (not risk/opportunity — intelligence)

These are not "fired" signals in the traditional sense but are momentum and intelligence findings that MUST be surfaced per the editorial mandate:

| Finding | Type | Data Source | Dollar Figure | Section |
| --- | --- | --- | --- | --- |
| $4.8M in eCat sales from 4,180 iPad orders (LTM) | MOMENTUM | Q-20, Q-18A | $4,783,844 | Commerce (§4), Signal Summary |
| Charles Meshwork: orders +66.5% QoQ (230→383), $264K current 90-day GMV | MOMENTUM | Q-06 | $264,435 | Team (§5) |
| Russel Trudeau: orders +85.7% QoQ (35→65), $71.9K current 90-day GMV | MOMENTUM | Q-06 | $71,939 | Team (§5) |
| Peer standing: "Top Performer" — 125.6% vs peer median on orders | INTELLIGENCE | Q-CI-02 | N/A | Commerce (§4) |
| 222 active eCat buyers in LTM, 174 active in last 90 days (78% retention) | INTELLIGENCE | Q-12 | N/A | Account (§2) |
| New buyer acquisition trending UP: ~2.8/month (recent 6mo) vs ~1.8/month (prior 6mo) | MOMENTUM | Q-41 | N/A | Commerce (§4) |
| The Lighting Shoppe: 427 orders, avg 0.8 days between orders — ordering daily | INTELLIGENCE | Q-14 | $97,674 | Account (§2) |
| Charles Meshwork converts at 43.3% — highest on the team | INTELLIGENCE | Q-63 | $835,695 | Team (§5) |

---

## Section Signal Density Table

| Section | P0 | P1 | P2 | Total Density | Render Order |
| --- | --- | --- | --- | --- | --- |
| §5 Team Intelligence | 0 | 4 | 1 | 5 | **FIXED FIRST** (always after Signal Summary) |
| §2 Account Intelligence | 1 | 0 | 0 | 1 | 2nd |
| §3 Product Intelligence | 1 | 0 | 1 | 2 | 3rd |
| §4 Commerce Patterns | 0 | 1 | 0 | 1 | 4th |
| §6 Platform Context | 0 | 0 | 1 | 1 | 5th |

**Section render order**: §1 Signal Summary → §5 Team → §3 Product → §2 Accounts → §4 Commerce

Note: §6 Platform has only P2 data staleness signal; renders as collapsed per shared_rules L.

---

## Top 7 Signal Summary Candidates

| Slot | Finding | Valence | Source Signal | Dollar | Section |
| --- | --- | --- | --- | --- | --- |
| 1 | **$4.8M in eCat sales — Dainolite's 14-rep team drove 4,180 iPad orders in the trailing 12 months** | POSITIVE (momentum) | Derived from Q-20 | $4,783,844 | Commerce |
| 2 | **Charles Meshwork: orders surged +66.5% QoQ, converting at 43.3% — the highest on your team** | POSITIVE (intelligence) | SIG-MOM + Q-06 + Q-63 | $264,435 (90d) | Team |
| 3 | **20 top-selling items stocked out with active demand — inventory × sales crossover detected** | RISK (P0) | SIG-ANOMALY-02 | ~$248K LTM revenue at stake | Product |
| 4 | **Coaching opportunity: 43-point conversion spread across your rep team — closing the gap unlocks ~$257K** | OPPORTUNITY | SIG-TEAM-02 | $256,700 [HYPOTHETICAL] | Team |
| 5 | **Maurice Cohen: $501K LTM rep, orders dropped 100% QoQ — zero orders in current 90 days** | RISK | SIG-DECAY-03 | $501,371 | Team |
| 6 | **220 new introductions with zero sales through the catalog — launch velocity stalled** | OPPORTUNITY | SIG-OPP-04 | Est. $50K+ [ESTIMATED] | Product |
| 7 | **Peter Scalia generates 31.3% of all eCat revenue ($1.5M of $4.8M) — team depth opportunity** | RISK (contextualized) | SIG-RISK-04 | $1,536,845 | Team |

**Balance check**: Finding #1 is positive ✓. 2 of 7 positive + #4 is opportunity (positive-framed) = 3 positive ✓. Risk in slots 3,5,7 (slot 3 is risk but actionable) ✓. Min 1 GROWTH action in Priority Actions ✓.

---

## Sections to Skip

| Section | Reason |
| --- | --- |
| §6 Demand Signal Intelligence | HAS_CLICKY = False, no portal traffic data |
| §7 Peer Benchmarking | Disabled |

---

## Priority Actions (for Signal Summary construction)

| # | Action | Urgency | Dollar Impact |
| --- | --- | --- | --- |
| 1 | **Resolve 20 stocked-out top sellers** — prioritize receipt dates and identify substitute products for affected customers. Immediate revenue protection on ~$248K in annual demand. | HIGH | $248K |
| 2 | **Coach bottom-quartile reps on post-presentation follow-up** — bridging the 43-point conversion spread between Charles Meshwork (43.3%) and Stephen Inglehart (0%) could unlock ~$257K in incremental annual GMV. | HIGH | $257K [HYPOTHETICAL] |
| 3 | **Re-engage Maurice Cohen** — $501K LTM rep with zero activity in 90+ days. Determine if territory reassignment or re-onboarding is needed. | HIGH | $501K at risk |
| 4 | **Launch new product push campaign** — 220 new items at $0 catalog sales. Arm top-converting reps (Meshwork, Scalia) with new item presentation kits targeting their top 20 accounts. | MEDIUM | Est. $50K+ [ESTIMATED] |

---

## Patterns That Warrant a Conversation

1. Maurice Cohen drove $501K through the app but has gone completely silent. Is this a personnel change, territory reassignment, or competitive loss?
2. Your team converts presentations to orders at wildly different rates (0% to 43%). Is there a process difference between top and bottom converters that could be systematized?
3. 220 new introductions exist in the catalog with zero sales. Are reps aware of the new products, and do they have the tools to present them to dealers?
