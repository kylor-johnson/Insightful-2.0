# Report Architecture — Insightful Product 3.0

> **Status**: Active
> **Replaces**: `external_report_blueprint.md` (Insightful Product 2.0)
> **Organizing principle**: Signal-first. The report leads with what's most surprising and actionable, not what domain it belongs to.
> **Design origin**: Customer Intelligence v4 per-customer briefs scaled to org-level delivery.

---

## Core Philosophy

**This report should make the client say: "Holy shit — I didn't know that about
my business. I need to keep paying for this."**

The 2.0 report was domain-ordered and QBR-flavored. 3.0 is **intelligence-first**:
- Sections lead with what's WORKING, then surface intelligence the client can't
  get elsewhere, then show opportunities, then contextualize risks
- Every insight is item-level specific with named customers, dollar amounts, and
  clear actions
- Sections render if they have any fired signal OR their data gate passes
- The goal is DATA-DENSE, BALANCED output — comprehensive intelligence that
  makes the client smarter about their business, not an alarm board

**The tests**:
1. If a finding could appear on a generic industry dashboard, it doesn't belong here.
2. If the report makes the client feel bad about their business, the framing is wrong.
3. If the client reads only the Signal Summary and says "we should churn," the
   tone balance has failed — rewrite.

### Within-Section Narrative Arc

Every section follows this internal ordering:
1. **Strength** — The headline metric or table that shows what's working
2. **Intelligence** — Data-dense views they can't get elsewhere (penetration
   tables, category breakdowns, behavioral patterns, rep ladders)
3. **Opportunity** — Cross-sell, activation, coaching, conversion improvements
4. **Risk** — Decay, displacement, contraction — always contextualized after
   the positive foundation

---

## Report Modes

### Mode 1 — Standard
**Gate**: LTM commerce > 0 (any channel).
Full signal-first report. All sections eligible.

### Mode 2 — Activation
**Gate**: Zero commerce ever recorded.
Only renders: Platform Context (expanded) and a "What becomes possible" section projecting value based on the org's own data trajectory. No commerce analysis, no account intelligence. ~~Peer Benchmarking excluded — data unreliable.~~

### Mode 3 — Reactivation
**Gate**: Had commerce, now lapsed (zero orders in trailing 90 days after prior activity).
Renders: Historical context (peak metrics, top accounts before lapse), re-engagement signals (which accounts are still active elsewhere), platform readiness state, and a recovery playbook with specific accounts to target first.

---

## Data Mass Assessment (Pre-Report Gate)

Before rendering any section, compute the **DATA_MASS_TIER** for this org. This determines whether the report can produce genuinely surprising intelligence or is limited to confirming what the client already knows.

### Computation

| Factor | Points |
|--------|--------|
| LTM eCat orders > 500 | +2 |
| LTM eCat orders > 2,000 | +2 (cumulative with above) |
| Active accounts (12mo) > 20 | +2 |
| Active accounts (12mo) > 100 | +2 (cumulative) |
| Active reps > 5 | +1 |
| `HAS_PORTAL_ORDERS = true` | +3 |
| `MIXPANEL_USER_DATA_PRESENT = true` | +2 |
| `HAS_INVENTORY = true` | +1 |
| LTM eCat GMV > $500K | +2 |
| Months of order history > 12 | +1 |

### Tier Assignment

| Score | Tier | Label |
|-------|------|-------|
| 14+ | `FULL` | Full Intelligence |
| 10–13 | `STRONG` | Strong Intelligence |
| 6–9 | `MODERATE` | Moderate Intelligence |
| 3–5 | `EARLY` | Early-Stage Intelligence |
| 0–2 | `MINIMAL` | Minimal Data |

### Thin-Data Handling (EARLY or MINIMAL tier)

When `DATA_MASS_TIER` is `EARLY` or `MINIMAL`, the full report still renders (all sections that pass their gates), but the following MANDATORY additions apply:

1. **Prominent Report Header Disclosure**: Immediately after the report title and before §1 Signal Summary, render:

```html
<div class="data-maturity-notice">
  <div class="data-maturity-title">Data Maturity: {{TIER_LABEL}}</div>
  <div class="data-maturity-body">
    <p>This report draws from {{ORDERS}} eCat orders across {{ACCOUNTS}} accounts over {{MONTHS}} months. The intelligence below is accurate for what we can see — but the picture is incomplete.</p>
    <p><strong>What limits this report:</strong></p>
    <ul>
      {{FOR EACH MISSING GATE: <li>{{WHAT_WE_DONT_HAVE}} — {{WHAT_IT_WOULD_ENABLE}}</li>}}
    </ul>
    <p><strong>What becomes possible with more data:</strong> As order volume grows and additional data sources connect, this report will surface cross-customer purchase patterns, predictive reorder intelligence, competitive displacement detection, and behavioral coaching opportunities that are not yet statistically meaningful.</p>
  </div>
</div>
```

2. **Per-Section "With More Data" Enhancement**: Each section's what-this-means block for EARLY/MINIMAL tiers MUST include a forward-looking sentence: "With [X more months of data / N more active accounts / portal_orders connected], this section will show [specific intelligence type]."

3. **Signal Summary Framing**: Finding #1 in thin-data reports should still be positive but grounded: "Your first 4 accounts generated $X in eCat orders over Y months — early, but these are the relationships that will compound as adoption grows."

4. **Never apologize, never dismiss.** The report is NOT less valuable for being early-stage — it's a DIFFERENT kind of value: baseline establishment, first-mover identification, and a clear picture of what's possible. Frame as "here's your starting position and here's the trajectory if adoption continues" — not "sorry we don't have enough data."

### Example "What We Don't Have" Items

| Missing Gate | What We Don't Have | What It Would Enable |
|---|---|---|
| `HAS_PORTAL_ORDERS = false` | Total business order history | Competitive displacement detection, wallet share analysis, capture rate trending |
| `MIXPANEL_USER_DATA_PRESENT = false` | App behavioral data | Rep efficiency ranking, presentation-to-close conversion, archetype coaching |
| Active accounts < 20 | Sufficient account diversity | Cross-customer pattern detection, collaborative filtering, category whitespace analysis |
| LTM orders < 500 | Statistical significance | Reorder velocity prediction, seasonal pattern identification, decay signal confidence |

---

## Section Architecture

### Fixed positions:
- **Signal Summary (§1)** → always rendered FIRST (written last during generation)
- **Team Intelligence (§5)** → always rendered SECOND, immediately after the Signal Summary. The rep leaderboard and team performance data is the most universally relevant section for a VP of Sales — it's *their people*. This is a fixed position, not subject to signal density ordering.
- **Appendix** → always rendered LAST

### Fluid positions (Sections 2–4, 6):
Ordered by signal density for this specific client. The section with the most/strongest fired signals renders first. A section renders if ANY of the following are true: (a) it has >= 1 fired P0 or P1 signal, (b) its section guide's alternate include gate passes (e.g. 3+ subsection gates for Commerce), or (c) it contains a query-driven subsection with data that passes the guide's specificity test. A section is suppressed only if it has zero fired signals AND its alternate gate fails.

---

## Section 1: Signal Summary

**Render position**: Always first.
**Generated**: Last (after all other sections are scored).
**Purpose**: The executive who reads nothing else gets the full picture in 30 seconds.

### Structure

#### Top Findings (5–7 items)

Ordered by narrative arc: momentum → intelligence → opportunity → risk.
Within each tier, ranked by `surprise_score × dollar_impact × actionability_multiplier`.

**CRITICAL BALANCE RULE**: Finding #1 MUST be positive (momentum, opportunity,
or intelligence). Minimum 3 of 7 findings must be positive. Risk findings
occupy slots 5–7, never 1–3.

Each finding contains:
1. **Bold headline phrase** — positive findings celebrate ("37 reps drove $8.6M"),
   risk findings contextualize ("6 accounts shifted $1.2M off-platform")
2. One sentence of context
3. Dollar figure (LTM, opportunity, or at-risk — labeled which)
4. Specific action with section deep-link

**Format per finding**:
```
**[HEADLINE]** — [one sentence context]. $[FIGURE] [LABEL].
→ Action: [specific verb + noun + target]. [§ Section Link]
```

No prose before the findings. They ARE the content.

#### Priority Actions (2–4 items)

| Urgency | Action | Expected Impact | Signal Source |
|---------|--------|-----------------|--------------|
| HIGH | [Specific action with named entity] | $[figure] [LABEL] | [Signal ID] |
| MEDIUM | ... | ... | ... |

Urgency criteria:
- **HIGH**: Either (a) a GROWTH action with high dollar upside and clear next
  step, OR (b) a decay signal where revenue loss is actively accumulating
- **MEDIUM**: Opportunity signal with clear next step but no time pressure
- **LOW**: Pattern worth monitoring; action is "discuss" not "do"

**Balance rule**: At least 1 of 4 priority actions must be a GROWTH action
(expand into accounts, coach reps to median, convert quotes, activate
unactivated accounts). Not all actions can be "fix this" or "re-engage that."

#### Patterns That Warrant a Conversation (2–3 items)

Questions designed to provoke executive discussion. Not recommendations — questions.

Format:
```
• [Question that implies a strategic tension, referencing specific data from the report]
```

Example: "Your top 3 accounts represent 47% of total business but only 12% of eCat orders — is there a reason they aren't on the platform, or is this a coverage gap?"

---

## Section 2: Account Intelligence

**Signal catalog sources**: SIG-DECAY-01, SIG-DECAY-02, SIG-DECAY-04, SIG-ANOMALY-03, SIG-OPPORTUNITY-01, SIG-OPPORTUNITY-02, SIG-OPPORTUNITY-03
**Purpose**: Per-customer deep intelligence. This is the core value — what no ERP dashboard provides.

### Account Selection

**Top 10 featured accounts** selected by signal density:
```
account_signal_density = (count_of_fired_signals × avg_dollar_impact) for that account
```

If fewer than 10 accounts have fired signals, feature all that qualify (minimum: 1 P0 or 2 P1 signals).

### Mini-Brief Structure (per featured account)

Each account gets a self-contained brief:

#### Header
```
## [CUSTOMER NAME]
LTM: $[X] | YoY: [+/-X%] | Trajectory: [ACCELERATING / STABLE / DECELERATING / SILENT]
```

#### Revenue Snapshot
- LTM total business (if portal_orders available) and LTM eCat-specific
- Year-over-year comparison (same period)
- Quarterly trajectory (4-quarter sparkline direction)
- Channel mix: what % of their total business flows through eCat

#### Reorder Decay Detection
- Item-level reorder intervals vs. current gap
- Format: "[ITEM] — normally every [X] days, last ordered [Y] days ago ([RATIO]x normal). $[LTM_ITEM_REV] at risk."
- Only items with 5+ historical reorder cycles qualify
- Sorted by dollar impact descending

#### Next-Best-Product Opportunities
- Collaborative filtering: items purchased by similar accounts (same category mix, same territory, similar revenue band) that THIS account has never ordered
- Format: "[ITEM] ([DESCRIPTION]) — purchased by [N] of [M] similar accounts. Avg annual at those accounts: $[X]."
- Maximum 5 recommendations per account
- Similarity computed on: category purchase distribution, revenue decile, territory overlap

#### Stock-Out Impact
- Cross-reference this account's top 20 items (by LTM revenue) against current inventory
- Any item at QtyAvailable = 0: flag with the account's historical spend on that item
- Format: "[ITEM] — this account spent $[X] LTM, currently zero inventory."

#### Competitive Displacement Signal
- **Only fires when**: Account's eCat orders are declining BUT their total business (portal_orders) is flat or growing
- Interpretation: they're buying the same amount but shifting away from eCat channel
- Format: "eCat orders down [X]% while total business [flat/up Y%]. $[GAP] potentially moving to alternative channels."
- **Data gate**: Requires both `orders` and `portal_orders` for this account

#### Pre-Meeting Priority
- One sentence. One action. Specific.
- Format: "Before your next meeting: [specific action referencing the strongest signal for this account]."

### Remaining Accounts (collapsed section)

Accounts ranked 6–10 (or 11–15 if signal density supports) in a condensed format:

```
| Account | LTM | YoY | Top Signal | Action |
|---------|-----|-----|------------|--------|
| [NAME] | $[X] | [+/-Y%] | [one-line signal summary] | [one-line action] |
```

### Data-Could-Make-This-Better Callout

> **If [specific data] were connected, we could show [specific insight].**
> Examples that apply here:
> - If CRM opportunity data were synced, we could correlate pipeline stage with order timing
> - If customer segmentation tags were imported, we could benchmark within-segment performance
> - Estimated impact: $[X] in identifiable opportunity per quarter

---

## Section 3: Product Intelligence

**Signal catalog sources**: SIG-ANOMALY-01, SIG-ANOMALY-02, SIG-OPPORTUNITY-02, SIG-VELOCITY-01
**Purpose**: Item-level intelligence that connects product performance to specific customer behavior. Not category summaries.

### Ghost SKU Registry

Items that appear in invoices/orders but have NO matching catalog record in eCat.

| Item Code | Description (if available) | LTM Revenue | Order Count | Top Customers |
|-----------|---------------------------|-------------|-------------|---------------|
| [CODE] | [DESC or "Unknown"] | $[X] | [N] | [Customer1], [Customer2] |

**Why it matters**: These items are being sold but reps can't present, quote, or upsell them via the platform.

**Action format**: "Adding [N] ghost SKUs to the catalog would capture $[TOTAL] in presentable revenue. Top priority: [ITEM] at $[X]."

### Stock-Out Impact Board

Items currently at zero inventory that have active customer demand.

| Item | Description | QtyAvailable | LTM Revenue | Active Customers | Last Stocked |
|------|-------------|-------------|-------------|-----------------|--------------|
| [CODE] | [DESC] | 0 | $[X] | [N] accounts | [DATE] |

Per item, list the top 3 customers by spend with their individual LTM on that item.

**Action format**: "Top stock-out: [ITEM] — $[X] LTM across [N] accounts, zero inventory since [DATE]. [CUSTOMER1] alone spent $[Y] on this item."

### Velocity Signals

Items with significant acceleration or deceleration in ordering velocity.

**Accelerating** (monthly order rate increasing > 25% QoQ):
```
[ITEM] ([DESC]) — [PRIOR_QTR] → [CURRENT_QTR] monthly orders (+[X]%).
Driven by: [CUSTOMER1] (+$[Y]), [CUSTOMER2] (+$[Z]).
```

**Decelerating** (monthly order rate declining > 25% QoQ):
```
[ITEM] ([DESC]) — [PRIOR_QTR] → [CURRENT_QTR] monthly orders (-[X]%).
Losing at: [CUSTOMER1] (-$[Y]), [CUSTOMER2] (-$[Z]).
```

Only items with LTM revenue > $10K qualify.

### New Item Adoption Gaps

Items added to the catalog in the last 6 months cross-referenced against customer purchase patterns.

Logic: If Customer A buys heavily in [CATEGORY] but hasn't ordered [NEW_ITEM] in that category → adoption gap.

Format:
```
[NEW_ITEM] ([DESC], added [DATE]) — adopted by [N] of [M] accounts in this category.
NOT YET ordered by: [CUSTOMER1] ($[CAT_LTM] in category), [CUSTOMER2] ($[CAT_LTM]).
```

### Collection Mix Evolution

Category share shifts over trailing 4 quarters with specific item drivers.

Only surfaces when a category's share shifts > 5pp in a quarter:
```
[CATEGORY] share: [Q-3]% → [Q-2]% → [Q-1]% → [Q0]% ([+/-Xpp] over 4Q)
Driven by: [ITEM1] (+$[X]), [ITEM2] (-$[Y])
Implication: [one sentence on what this means for inventory/catalog strategy]
```

### Data-Could-Make-This-Better Callout

> If landed-cost or margin data were available, we could rank stock-outs and ghost SKUs by profit impact, not just revenue. Estimated precision improvement: [X]%.

---

## Section 4: Commerce Patterns

**Signal catalog sources**: SIG-ANOMALY-03, SIG-OPPORTUNITY-04
**Purpose**: Only non-obvious patterns. If it's a metric that appears on any standard dashboard, it doesn't belong here.

**Exclusion rule**: Do not report basic metrics (total GMV, order count, average order value) as standalone findings. Only surface commerce data when it reveals a surprising PATTERN.

### Capture Rate Trajectory

eCat's share of total business (requires both `orders` and `portal_orders`).

Format:
```
eCat capture rate: [X]% of total all-channel business (LTM)
Trajectory: [Q-3]% → [Q-2]% → [Q-1]% → [Q0]%
Movement: [GROWING / FLAT / DECLINING] at [Y]pp per quarter
```

If capture rate is declining, identify the specific accounts driving the shift:
```
Accounts pulling away from eCat: [CUSTOMER1] (capture [X]% → [Y]%), [CUSTOMER2] (...)
```

**Data gate**: Only renders with portal_orders data. Without it, this subsection is suppressed.

### Channel Migration Signals

Only if `order_origin` or equivalent source field is populated.

Detects: Accounts shifting between ordering channels (eCat app, web portal, manual/call-in).

Format:
```
[CUSTOMER] — shifted from [CHANNEL_A] ([X]% of orders 6mo ago) to [CHANNEL_B] ([Y]% now).
Revenue affected: $[Z] per quarter.
```

**Data gate**: `order_origin` field populated on > 50% of orders. Otherwise suppressed.

### Quote-to-Order Economics

Compares quotes/saved carts that convert vs. those that don't.

| Metric | Converted | Abandoned | Gap |
|--------|-----------|-----------|-----|
| Avg Order Value | $[X] | $[Y] | $[DIFF] |
| Avg Line Items | [N] | [M] | [DIFF] |
| Conversion Rate | [X]% | — | — |

**Opportunity statement**: "[N] abandoned quotes worth $[TOTAL] in trailing 90 days. If conversion matched the org's historical rate of [X]%, incremental revenue: $[Y] [HYPOTHETICAL]."

**Data gate**: Requires saved quotes/carts in the system. If < 20 quotes in LTM, suppress.

### Seasonal Timing Intelligence

Identifies ordering cadence patterns by customer segment or territory.

Format:
```
Peak ordering windows:
- [SEGMENT/TERRITORY]: [MONTHS] (accounts for [X]% of annual volume)
- [SEGMENT/TERRITORY]: [MONTHS] (accounts for [Y]% of annual volume)

Current position: [N] weeks until next peak for [SEGMENT].
Preparation action: [specific recommendation tied to inventory/catalog readiness]
```

Only surfaces if coefficient of variation in monthly ordering > 0.3 (i.e., there IS real seasonality, not noise).

### AOV Analysis — Actionable Spreads Only

Not "your AOV is $X." Instead: where are the GAPS between reps, territories, or customer segments that suggest a coaching or coverage intervention?

Format:
```
Rep AOV spread: $[LOW] (bottom quartile) to $[HIGH] (top quartile). Gap: [X]x.
Largest gap: [REP_LOW] at $[X] vs [REP_HIGH] at $[Y] in same territory.
If bottom-quartile reps matched median ($[Z]), incremental annual: $[TOTAL] [HYPOTHETICAL].
```

---

## Section 5: Team Intelligence

**Signal catalog sources**: SIG-DECAY-03, SIG-EFFICIENCY-01
**Purpose**: Lean. Only coaching interventions worth > $50K in estimated annual upside. No vanity metrics.

**Suppression rule**: If the org has < 5 active reps, this section is suppressed entirely (too few for meaningful comparison).

### Efficiency Ranking

Top 5 and bottom 5 reps by GMV per behavioral event (presentations shown, quotes created, orders placed).

| Rank | Rep | LTM GMV | Events | GMV/Event | vs. Median |
|------|-----|---------|--------|-----------|------------|
| 1 | [NAME] | $[X] | [N] | $[Y] | +[Z]% |
| ... | ... | ... | ... | ... | ... |
| Last | [NAME] | $[X] | [N] | $[Y] | -[Z]% |

**Only actionable if**: The spread between top and bottom quartile is > 2x. Otherwise, note "team efficiency is relatively uniform" and suppress detail.

### Presentation-to-Close Conversion

The behavioral funnel: presentations → quotes → confirmed orders.

| Rep | Presentations | Quotes | Orders | Present→Quote | Quote→Order |
|-----|---------------|--------|--------|---------------|-------------|
| [NAME] | [N] | [N] | [N] | [X]% | [Y]% |

**Insight format**: "[REP] shows [N] presentations per order vs team average of [M]. The gap is at the [STAGE] step — [specific observation about where in the funnel they lose]."

### Engagement Trajectory

Rep-level QoQ momentum. Only flags reps with significant acceleration or decline.

**Declining** (> 25% QoQ drop in order volume, LTM GMV > $50K):
```
[REP] — orders declined [X]% QoQ ([N] → [M]). LTM GMV: $[Y].
Annualized risk if trend continues: $[Z] [HYPOTHETICAL].
```

**Accelerating** (> 25% QoQ growth):
```
[REP] — orders grew [X]% QoQ ([N] → [M]). LTM GMV: $[Y].
What's working: [territory/account context if detectable].
```

### Territory Coverage Gaps

Accounts assigned to a rep (via TerritoryCodes) that have NEVER placed an order through eCat.

Format:
```
[REP]: [N] assigned accounts with zero eCat orders.
Top by all-channel revenue (if portal_orders available):
- [CUSTOMER1]: $[X] total business, $0 eCat
- [CUSTOMER2]: $[Y] total business, $0 eCat
```

**Data gate**: Requires customer territory assignments. If TerritoryCodes not populated, suppress.

### Coaching Cards

Only generated for reps where estimated upside > $50K annually.

```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
COACHING CARD: [REP NAME]
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Current LTM: $[X]
Gap to median: $[Y]
Primary signal: [one sentence — the specific behavioral gap]
Suggested intervention: [specific, actionable]
Estimated upside: $[Z] [HYPOTHETICAL]
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

Maximum 3 coaching cards per report. Quality over quantity.

---

## Section 6: Platform Context

**Purpose**: Only surfaces if something is actionable. NOT a system health dashboard.
**Default state**: Collapsed in rendered HTML. Expands only if P0/P1 signals detected.

### Data Freshness (Stale Entities Only)

Do NOT list entities that are fresh. Only flag:
```
STALE: [ENTITY_TYPE] last updated [DATE] ([N] days ago). Recommended refresh: [FREQUENCY].
```

Threshold for "stale":
- Products: > 30 days since last import
- Inventory: > 7 days since last import
- Customers: > 30 days since last import
- Orders: > 3 days since last sync

If nothing is stale, this subsection doesn't render.

### Feature Adoption vs. Peers

Only surfaces features where the gap to peer median is dramatic (> 2x difference).

Format:
```
[FEATURE] — this org: [METRIC]. Peer median: [METRIC]. Gap: [X]x.
Impact if adopted: [one sentence, dollar estimate if possible].
```

Examples: SmartLists configured, option mapping depth, custom fields utilized, image coverage %.

If no dramatic gaps exist, suppress.

### ~~Peer Benchmarking~~ — PERMANENTLY EXCLUDED

**DO NOT RENDER.** Peer benchmark data has been deemed unreliable. This subsection is excluded from all reports regardless of data availability. Do not reference peer comparisons, quartile positioning, or cohort benchmarks anywhere in the report.

---

## Section 7: Appendix

**Render position**: Always last.
**Purpose**: Data provenance and methodology. Nothing actionable lives here.

### Data Sources

| Source | Records | Date Range | Refresh |
|--------|---------|------------|---------|
| eCat Orders | [N] | [START] – [END] | [FREQ] |
| All-Channel Orders (synced from ERP) | [N] | [START] – [END] | [FREQ] |
| Product Catalog | [N] active items | as of [DATE] | [FREQ] |
| Inventory | [N] items | as of [DATE] | [FREQ] |
| Customer Master | [N] accounts | as of [DATE] | [FREQ] |

### Methodology Notes

- LTM = Last Twelve Months from report generation date
- YoY = Same period comparison (LTM vs prior LTM)
- Signal scoring: `surprise_score × dollar_impact × actionability_multiplier` (see signal_catalog.md)
- Collaborative filtering: Jaccard similarity on category purchase vectors, minimum 3 shared categories
- Reorder interval: Median days-between-orders, minimum 5 order cycles to qualify

### Labeling Convention

| Label | Meaning |
|-------|---------|
| `[HYPOTHETICAL]` | Projection assuming a behavioral change. Not guaranteed. |
| `[ESTIMATED]` | Extrapolation from partial data. Directionally correct, not precise. |
| `[eCat ONLY]` | Metric covers eCat platform orders only, not total business. |
| `[ALL-CHANNEL]` | Metric includes all order sources synced from ERP systems. |

---

## Architectural Rules

### 1. Dynamic Section Ordering

After Signal Summary (always first) and before Appendix (always last), sections 2–6 are ordered by:
```
section_signal_density = sum(SIGNAL_RANK) for all fired signals homed in that section
```

The section with the highest aggregate signal density renders first. This means a client with primarily product issues sees Product Intelligence before Account Intelligence.

### 2. Minimum Signal Threshold

A section renders if ANY of the following are true:
- It has **≥ 1 fired P0 or P1 signal**
- Its section guide's alternate include gate passes (e.g. 5+ active reps for Team, 3+ subsection data gates for Commerce)
- It contains a query-driven subsection with data that passes the guide's specificity test

A section is **suppressed only if** it has zero fired signals AND its alternate gate fails. Signals from suppressed sections may still appear in the Signal Summary if they rank high enough globally.

### 3. Specificity Mandate

Every subsection must cite:
- Specific customer names (not "a major account")
- Specific item numbers and descriptions (not "key products")
- Specific dollar figures with labels (not "significant revenue")
- Specific actions with verbs (not "consider addressing")

**FORBIDDEN**: "Consider re-engaging dormant accounts."
**REQUIRED**: "Call Ticking Stripe about the 8-month silence on their $227K annual relationship — their last 3 orders averaged $18K and typically recur every 6 weeks."

### 4. Brevity Over Completeness

The report should be SHORTER than 2.0 output. Rules:
- No introductory paragraphs for sections
- No "this section covers..." framing
- No restating what data was analyzed
- No metrics a client can see in their own ERP/BI tool
- Tables over prose when data is structured
- Maximum 5 bullets per subsection insight (if you need more, the insight isn't focused enough)

### 5. Data-Gap Callouts (In-Section)

When a section could be dramatically more valuable with additional data, include a callout:

```
💡 **If [specific data source] were connected:**
[Specific insight that becomes possible] — estimated impact: $[X] in identifiable opportunity.
```

Place these WITHIN the relevant section, not banished to an appendix. Maximum one per section.

### 6. Channel Attribution — Always Explicit

Every dollar figure must be labeled:
- `[eCat ONLY]` — platform orders only
- `[ALL-CHANNEL]` — includes all orders synced from ERP systems
- `[ESTIMATED]` — if blending sources with assumptions

Never present a number that's ambiguous about which channel it represents.

---

## Dollar Math Rules

### Projections
All forward-looking statements marked `[HYPOTHETICAL]`:
```
If [behavioral change], estimated impact: $[X] [HYPOTHETICAL]
```

### Extrapolations
Derived figures from partial data marked `[ESTIMATED]`:
```
Based on [N months / partial data], annualized: $[X] [ESTIMATED]
```

### Channel Clarity
- "eCat orders" = orders placed through the eCat platform
- "Total business" or "all-channel orders" = all orders synced from ERP systems
- "Capture rate" = eCat orders ÷ total business
- Never conflate the two. If only one source is available, state which.

---

## Forbidden in Delivered HTML

| Forbidden | Use Instead |
|-----------|-------------|
| "ERP" | "total business", "all-channel orders", "orders synced from your systems" |
| Internal segment names | Describe the segment characteristic instead |
| Health scores / VM codes | Natural language description of the signal |
| Gate flags | Don't reference gates at all — just suppress content |
| Generic recommendations | Specific actions with named entities |
| `<!-- HTML comments -->` | Remove entirely |
| "portal orders" | "orders synced from your ERP" / "total business across all channels" |
| "buyer self-service" | "all-channel order volume" |
| "portal ordering" | "total business" |

---

## portal_orders Semantic Rule

The `portal_orders` table contains order history imported from the client's ERP/accounting system. It represents their TOTAL business across all channels — not a specific ordering interface.

**In all client-facing output, refer to this data as:**
- "orders synced from your ERP"
- "total business across all channels"
- "all-channel order volume"
- "your complete order history"

**NEVER use:**
- "portal orders"
- "buyer self-service"
- "portal ordering"
- "Sales Portal orders"

---

## Generation Sequence

The report is built in this order (not the rendered order):

1. **Data gather** — execute query library, materialize results
2. **Signal detection** — run each signal's detection logic against materialized data
3. **Signal scoring** — compute `SIGNAL_RANK` for all fired signals
4. **Section assembly** — group signals by section home, compute section signal density
5. **Section ordering** — rank sections 2–6 by signal density
6. **Section rendering** — build each qualifying section's content
7. **Signal Summary** — select top 5–7 by SIGNAL_RANK, generate Priority Actions and Conversation Patterns
8. **HTML assembly** — compose final document in render order

This ensures the Signal Summary always reflects the actual report content (it's written last, rendered first).

---

## Rendered Document Skeleton

```html
<article class="insightful-report" data-mode="[1|2|3]" data-generated="[ISO_DATE]">

  <section id="signal-summary" data-position="fixed-first">
    <!-- Top findings, priority actions, conversation patterns -->
  </section>

  <!-- Sections 2-6: ordered by signal_density DESC -->
  <!-- Sections render if ≥1 P0/P1 signal OR alternate data gate passes -->

  <section id="[dynamic-first]" data-signal-density="[N]">
    <!-- Highest signal density section for this client -->
  </section>

  <section id="[dynamic-second]" data-signal-density="[N]">
    <!-- Second highest -->
  </section>

  <!-- ... -->

  <section id="appendix" data-position="fixed-last">
    <!-- Data sources, methodology, labels -->
  </section>

</article>
```

---

## Relationship to Other Authority Files

| File | Role |
|------|------|
| `signal_catalog.md` | Defines every detectable signal, its scoring formula, and output format |
| `query_library.md` | SQL queries that materialize the raw data for signal detection |
| ~~`peer_benchmark.md`~~ | ~~Peer comparison methodology~~ — **EXCLUDED** (data unreliable) |
| `html_report_template.html` | The actual HTML/CSS shell that rendered content is injected into |
| **this file** | The structural blueprint — what sections exist, when they render, how they're ordered |
