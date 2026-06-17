# Section 4 Context Bundle — Kalco Lighting / Allegri Crystal (kal)
Run date: 2026-06-17

## Gate Flags

# Gate Flags — Kalco Lighting / Allegri Crystal (kal, org_id=146)
- **Run date**: 2026-06-17
- **Report mode**: Mode 1: Standard Intelligence Report

## Primary Gates

| Flag | Value | Evidence |
| --- | --- | --- |
| HAS_CLICKY | False | has_clicky_portal=False |
| HAS_CART | True | recurring_services contains B2B Cart: True |
| HAS_PORTAL_ORDERS | True | portal_order_count=10066, portal_order_gmv=$11.7M |
| HAS_INVENTORY | True | inventory_count=2273 |
| HAS_SALES_DATA | True | sales_data_count=50129 |
| HAS_SALES_SECTION | True | qualifying_reps=6 (threshold: >=5) |
| HAS_PEER_DATA | True | segment_peer_comparison row found, segment=Commerce-Active |
| BENCHMARK_ELIGIBLE | True |  |
| BENCHMARK_CONFIDENCE | N/A |  |
| PEER_GROUP_LEVEL | N/A |  |
| PEER_GROUP_N | 0 |  |
| PEER_GROUP_ID_EFFECTIVE | N/A |  |
| CLICKY_PREFIX | N/A |  |

## Derived Gates

| Flag | Value | Evidence |
| --- | --- | --- |
| VM45_GATE_1 | PASS | erp_gmv=$11.7M > ecat_gmv=$2.6M: True |
| VM45_GATE_2 | PASS | ecat_gmv >= 5% of erp_gmv: True |
| VM45_RENDER | True | Both gates pass |
| QUALIFYING_REP_COUNT | 6 | 6 |
| MIXPANEL_USER_DATA_PRESENT | True | Q-01 Step 1 returned 79 rows |
| SHOWROOM_EXCLUSIONS | 0 | 0 accounts flagged |
| MIXPANEL_ORDER_TRACKING_GAP | False | Postgres LTM orders: 197, Mixpanel total submit_order (Q-01): 266 |
| USER_GROUP_SPLIT_AVAILABLE | False | join_rate=79.7%, ambiguous_rate=0.0%, showroom_event_share=13.8% |
| USER_GROUP_JOIN_RATE | 80% | 63 of 79 Mixpanel users matched |
| USER_GROUP_SHOWROOM_EVENT_SHARE | 14% | showroom+admin share of matched events: 13.8% |
| ADMIN_REPS_IN_LEADERBOARD | True | 3 admin/showroom users in leaderboard: Bob Ross, Claudia Carrillo, Snehal Shah |

## ERP Enrichment Gates

| Flag | Value | Evidence |
| --- | --- | --- |
| PORTAL_ORDERS_FRESH | True | days_since_last_erp_order=1 (threshold: <=60) |
| PORTAL_REP_DATA_PRESENT | True | distinct_rep_names=42 |
| PORTAL_CUSTOMER_DATA_PRESENT | True | distinct_bill_to_customers=818 |
| INVENTORY_FRESH | True | inventories last_updated 0d ago (threshold: <=30d) |
| SALES_DATA_FRESH | False | sales_data not found in Q-08 data_versions |
| CUSTOMER_DATA_FRESH | True | customers last_updated 0d ago (threshold: <=30d) |
| HAS_COMMITMENT_DATA | False | commitment_reports_count=0 |
| HAS_NEW_ITEMS | True | new_item_count=400 |
| HAS_BUYER_DATA | False | distinct_buyers_6mo=0 |

## Confidence Tiers

| Flag | Value | Formula Inputs |
| --- | --- | --- |
| SECTION_CONFIDENCE_2 | FULL | See Derived Gate 6 §2 formula |
| SECTION_CONFIDENCE_3 | FULL | See Derived Gate 6 §3 formula |
| SECTION_CONFIDENCE_4 | STRONG | See Derived Gate 6 §4 formula |
| SECTION_CONFIDENCE_5 | FULL | See Derived Gate 6 §5 formula |

## Org Identity

- **Client name**: Kalco Lighting / Allegri Crystal
- **Shortname**: kal
- **Org ID**: 146
- **Bundle**: 5
- **Bundle label for report**: 5

## Validation Log

- (none)

## Section Confidence

# Section Confidence Tiers — Kalco Lighting / Allegri Crystal (kal, org_id=146)
- **Run date**: 2026-06-17

## Input Flags

| Flag | Value |
| --- | --- |
| HAS_SALES_SECTION | True |
| MIXPANEL_USER_DATA_PRESENT | True |
| PORTAL_REP_DATA_PRESENT | True |
| PORTAL_CUSTOMER_DATA_PRESENT | True |
| PORTAL_ORDERS_FRESH | True |
| HAS_PORTAL_ORDERS | True |
| HAS_INVENTORY | True |
| HAS_SALES_DATA | True |
| INVENTORY_FRESH | True |
| SALES_DATA_FRESH | False |
| CUSTOMER_DATA_FRESH | True |

## Computed Tiers

| Section | Tier | Determining Condition |
| --- | --- | --- |
| §2 Sales Team | FULL | See Derived Gate 6 §2 formula |
| §3 Customer | FULL | See Derived Gate 6 §3 formula |
| §4 Product | STRONG | See Derived Gate 6 §4 formula |
| §5 Commerce | FULL | See Derived Gate 6 §5 formula |

## Section Guide — section_04_commerce.md

# Section Guide: Commerce Patterns
> **v3.0** — signal-first architecture. Only non-obvious patterns a client can't see in their own systems.

## Section Identity

- **id**: `commerce`
- **title**: Commerce Patterns
- **section number**: 4
- **include when**: `signal_rank.md` shows ≥ 1 P0/P1 signal with `Section Home = Commerce Patterns`, OR at least 3 of the 12 subsections below pass their individual gates
- **skip when**: 0 relevant P0/P1 signals AND fewer than 3 subsections have data

## Query Inputs

Read these cache files:

- `cache/signal_rank.md` — ranked signal manifest
- `cache/Q-13_results.md` — Customer concentration risk (top-buyer eCat GMV share)
- `cache/Q-18_results.md` — eCat order trend, channel breakdown, and rep-level performance
- `cache/Q-19_results.md` — Order channel mix (iPad vs eCat Online vs other)
- `cache/Q-20_results.md` — Order type breakdown (Confirmed, Quote, etc.)
- `cache/Q-21_results.md` — Order type & workflow distribution
- `cache/Q-41_results.md` — New eCat buyer acquisition trend
- `cache/Q-45_results.md` — eCat capture rate
- `cache/Q-52_results.md` — eCat penetration of total business by customer (**MANDATORY when gate met**: if `PORTAL_CUSTOMER_DATA_PRESENT = true` AND this file contains data rows, subsection 4 Top Buyers table MUST include enrichment columns)
- `cache/Q-55_results.md` — Category-level competitive displacement (**MANDATORY when gate met**: if `HAS_PORTAL_ORDERS = true` AND this file contains displacement rows, subsection 9 MUST be rendered)
- `cache/Q-56_results.md` — Per-rep capture rate trend (conditional: render Part B of subsection 9 if `PORTAL_REP_DATA_PRESENT = true` AND data rows show declining reps)
- `cache/Q-58_results.md` — Market commitment conversion (**MANDATORY when gate met**: if `HAS_COMMITMENT_DATA = true` AND this file contains data rows, subsection 11 MUST be rendered)
- `cache/Q-58b_results.md` — Uncommitted market items in stock (conditional: render Part B of subsection 11 if `HAS_COMMITMENT_DATA = true` AND `HAS_INVENTORY = true` AND data rows exist)
- `cache/Q-60_results.md` — Price erosion / trade-down detection (**MANDATORY when gate met**: if `HAS_PORTAL_ORDERS = true` AND this file contains data rows, subsection 10 MUST be rendered)
- `cache/Q-69_results.md` — Order timing distribution (reserved for future use)
- `cache/Q-ORG-VELOCITY_results.md` — Account velocity patterns
- `cache/gate_flags.md` — data availability gates
- `cache/section_confidence.md` — for `SECTION_CONFIDENCE_4` tier

## CRITICAL REQUIREMENTS — Read Before Building

These rules are non-negotiable. Failing ANY of them produces a defective fragment:

1. **Q-52 MANDATORY ENRICHMENT**: If `PORTAL_CUSTOMER_DATA_PRESENT = true` AND `Q-52_results.md` has data rows, the Top Buyers table (subsection 4) MUST include "Total Business" and "eCat Share" columns.
2. **HAS_PORTAL_ORDERS GATE**: If `HAS_PORTAL_ORDERS = false`, subsections 1 (Part B of eCat Capture Rate), 3 (Channel Migration share-of-total overlay), 9 (Competitive Displacement), and 10 (Price Erosion) are ALL skipped. Do not mention total business anywhere.
3. **Q-55 COMPETITIVE DISPLACEMENT**: If `HAS_PORTAL_ORDERS = true` AND `Q-55_results.md` has rows where total grew but eCat share shrank, subsection 9 MUST be rendered. MANDATORY.
4. **Q-60 PRICE EROSION**: If `HAS_PORTAL_ORDERS = true` AND `Q-60_results.md` has data rows, subsection 10 MUST be rendered. MANDATORY.
5. **Q-58 MARKET ATTRIBUTION**: If `HAS_COMMITMENT_DATA = true` AND `Q-58_results.md` has data rows, subsection 11 MUST be rendered. MANDATORY.
6. **Q-58b IN-STOCK ITEMS**: If `HAS_COMMITMENT_DATA = true` AND `HAS_INVENTORY = true` AND `Q-58b_results.md` has data rows, subsection 11 Part B MUST be rendered.
7. **CONFIDENCE HEADER**: Every §4 fragment MUST contain a confidence header **at the top of the section** (immediately after the header metrics, before any subsection content). This is NOT optional — if the confidence header is missing, the fragment is defective. Read `SECTION_CONFIDENCE_4` from `section_confidence.md` — use the EXACT tier value, do NOT infer it from gate flags.
8. **VERIFICATION**: After building, run through the Conditional Subsection Checklist at the bottom of this guide. Fix any failures before saving.

---

## PRE-BUILD GATE CHECK

Before rendering ANY subsection, read `cache/gate_flags.md` and resolve these flags. Record each as `true` or `false`:

| Flag | Used by |
|------|---------|
| `HAS_PORTAL_ORDERS` | Subsections 1 (Part B), 3 (share overlay), 9, 10 |
| `HAS_CART` | Subsection 3 (channel breakdown) |
| `HAS_COMMITMENT_DATA` | Subsection 11 |
| `HAS_INVENTORY` | Subsection 11 (Part B) |
| `VM45_RENDER` | Subsection 1 (capture rate denominator validity) |
| `PORTAL_CUSTOMER_DATA_PRESENT` | Subsection 4 (Q-52 enrichment) |
| `PORTAL_REP_DATA_PRESENT` | Subsection 9 (Part B) |

Then, for each subsection, evaluate its gate condition. Render the subsection ONLY if the gate is met. Skip silently if not — no placeholder text, no "data not available" messages.

---

## Fragment Structure

Uses the standard `<details class="section-collapse">` wrapper per shared_rules.md Section E.

```
Section ID: commerce
Section Number: §4
```

---

## Guiding Principle

**Our value = cross-system patterns only our data position enables.** If a client could pull this from their own dashboard, don't show it. Every subsection must reveal something that requires cross-referencing eCat behavioral data, multi-source order data, or platform-specific intelligence.

---

## Content Blocks (render in NARRATIVE ARC order — each is independently gated)

**Rendering order within this section (strength → intelligence → opportunity → risk):**
1. Digital Ordering Share (STRENGTH — what share you've won)
2. eCat Order Trend (STRENGTH — the growth trajectory)
4. Top Buyers & Concentration (INTELLIGENCE — who's buying)
6. Order Type & Workflow (INTELLIGENCE — how they're buying)
3. Channel Migration (INTELLIGENCE — where they're buying)
11. Market Commitment Attribution (OPPORTUNITY — pipeline conversion)
5. Quote Economics (OPPORTUNITY — conversion upside)
8. AOV Spread by Rep (OPPORTUNITY — coaching upside)
12. First-Time Buyer Acquisition (INTELLIGENCE — pipeline health)
7. Seasonal Timing (INTELLIGENCE — timing patterns)
9. Competitive Displacement (RISK — render late)
10. Price Erosion (RISK — render last)

### 1. Digital Ordering Share (conditional)

**Gate**: `HAS_PORTAL_ORDERS = true` (from gate_flags) AND gate_flags shows commerce data sufficient for capture rate computation.

What share of total business flows through eCat, trending over time.

```html
<div class="subsection">
  <div class="subsection-title">Digital Ordering Share</div>
  <div class="metrics-grid">
    <div class="metric-card">
      <div class="metric-val">{{CAPTURE_PCT}}%</div>
      <div class="metric-label">Share of Orders Through eCat</div>
      <div class="metric-note">Trailing 12 months</div>
    </div>
    <div class="metric-card">
      <div class="metric-val">{{CLASSIFICATION}}</div>
      <div class="metric-label">Adoption Stage</div>
      <div class="metric-note">{{CLASSIFICATION_DEFINITION}}</div>
    </div>
  </div>
```

**Classification tiers** (render as `.badge` with color):
- **Dominant** (> 60%): `.badge.ok` — "More than 60% of total business flows through eCat"
- **Significant** (30–60%): `.badge.ok` — "eCat handles 30–60% of total business"
- **Emerging** (10–30%): `.badge.warn` — "eCat is established but handles under 30% of orders"
- **Early** (< 10%): `.badge.danger` — "Less than 10% of total business flows through eCat"

If quarterly trend data available, show the trajectory: QoQ capture rate change. Use `.callout.insight` if the trend is meaningful (> 2pp change QoQ).

If `VM45_RENDER = false` (denominator gate failed): render total business context only with a metrics grid showing all-channel business volume. Do NOT attempt an ordering share calculation without a valid denominator. Add a single prose line: "Digital ordering share analysis requires consistent data between eCat and total-business records — this will be available when data synchronization is validated."

```html
  <div class="what-this-means">
    <p><strong>What this tells you:</strong> {{CAPTURE_RATE_IMPLICATION}}. {{TREND_IMPLICATION}}. {{If early/emerging: "Moving from X% to Y% capture would add an estimated $Z in platform-attributed revenue — the customers already exist, the ordering behavior just needs to shift."}}</p>
  </div>
</div>
```

**Data source**: `Q-45_results.md`, `Q-16_results.md`

**Claim rules**: Frame the gap as opportunity, not failure. If the share is low (< 15%), frame as runway with a dollar-equivalent projection (hedged). If high (> 30%), celebrate eCat adoption. Always hedge projections with "estimated," "approximately," or "potential." Never say "platform capture rate" in client-facing text — say "digital ordering share" or "share of orders through eCat."

---

### 2. eCat Order Trend (always)

**Gate**: Always render Part A. Part B conditional on `HAS_PORTAL_ORDERS = true`.

**Data source**: `Q-18_results.md`

**Part A** (always): eCat order trend — eCat-originated orders only. Show monthly or quarterly volume over time.

```html
<div class="subsection">
  <div class="subsection-title">eCat Order Trend</div>
  <table>
    <tr><th>Period</th><th>eCat Orders</th><th>eCat GMV</th><th>Avg Order Value</th></tr>
    {{ROWS — one per month/quarter, chronological}}
  </table>
```

**Part B** (only if `HAS_PORTAL_ORDERS = true`): Add eCat share of total business trend alongside Part A. Extend the table with additional columns:

```html
  <table>
    <tr><th>Period</th><th>eCat Orders</th><th>eCat GMV</th><th>Total Business</th><th>eCat Share</th><th>Avg Order Value</th></tr>
    {{ROWS — one per month/quarter, chronological, with total business and share columns}}
  </table>
```

**What-this-means guidance**: Frame like an analyst comparing seasonality to growth. Highlight peak months, note partial-period artifacts, and contextualize whether the trend is stable, accelerating, or cyclical. Example: "eCat ordering peaked in [month] with consistent monthly volume of X–Y orders. The partial-month dip at period boundaries reflects data truncation, not declining demand."

```html
  <div class="what-this-means">
    <p><strong>What this tells you:</strong> {{TREND_NARRATIVE — contextualize whether volume is stable, accelerating, seasonal, or cyclical. Highlight the peak period and note any partial-period artifacts at data boundaries.}}</p>
  </div>
</div>
```

**Claim rules**: Never attribute a partial-period drop to declining demand without explicit evidence. Always note when the first or last period in the range is truncated. If Part B is present, frame the eCat share trajectory — is it growing, flat, or declining relative to total business?

---

### 3. Channel Migration / Channel Breakdown (conditional)

**Gate**: `order_origin` or `order_source` populated across orders, with at least 2 distinct channels AND 6+ months of history. If `HAS_CART = true`, render iPad vs eCat Online channel split from Q-18 data.

**Data source**: `Q-18_results.md`, `Q-19_results.md`

Shifts between iPad / eCat Online / other channels over time.

```html
<div class="subsection">
  <div class="subsection-title">Channel Migration</div>
  <table>
    <tr><th>Channel</th><th>Prior Period GMV</th><th>Current Period GMV</th><th>Share Change</th><th>Order Count Change</th></tr>
    {{ROWS — one per channel}}
  </table>
```

Key question to answer: Is self-service (eCat Online) growing relative to rep-mediated (iPad)? Frame the shift narrative:

```html
  <div class="what-this-means">
    <p><strong>What this tells you:</strong> {{CHANNEL_SHIFT_NARRATIVE — e.g., "Self-service ordering grew from X% to Y% of platform volume. Your buyers are increasingly comfortable ordering without rep involvement — protect this by ensuring the online catalog and pricing are current."}}</p>
  </div>
</div>
```

**Channel attribution statement** (required when `HAS_CART = true`): "All eCat orders originate from one of two sources: iPad (rep-submitted) or eCat Online (buyer self-service)." Do not use code literals like `order_source = 'ipad'` in client-facing prose.

**What-this-means guidance**: Frame the channel mix as adoption signal. If one channel dominates, explain what that implies about buyer behavior. Example: "100% iPad ordering reflects a rep-driven sales model. Activating eCat Online would add a self-service channel for reorders and lower-touch accounts without displacing rep relationships."

**Claim rules**: Never use "portal ordering" — say "self-service ordering" or "eCat Online." Frame channel shifts as adoption evolution, not channel conflict.

---

### 4. Top Buyers & Concentration (always)

**Gate**: Always render. Q-52 enrichment is MANDATORY when `PORTAL_CUSTOMER_DATA_PRESENT = true` AND `cache/Q-52_results.md` exists with data rows.

**Data source**: `Q-13_results.md`, `Q-52_results.md` (when gate met)

Show top 10 buyers by eCat GMV with these exact columns:

| Column | Content |
|--------|---------|
| Customer | Buyer name |
| Orders | eCat order count |
| GMV | eCat GMV |
| % of eCat GMV | Buyer's share of total eCat GMV |

```html
<div class="subsection">
  <div class="subsection-title">Top Buyers & Concentration</div>
```

Include a concentration callout if top-5 buyers exceed 25% of total eCat GMV:

```html
  <div class="callout insight">
    <div class="callout-title">Revenue Concentration</div>
    <p>Your top 5 eCat buyers account for {{TOP5_PCT}}% of total platform GMV (${{TOP5_GMV}} of ${{TOTAL_GMV}}). {{CONCENTRATION_IMPLICATION}}.</p>
  </div>
```

```html
  <table>
    <tr><th>Customer</th><th>Orders</th><th>GMV</th><th>% of eCat GMV</th></tr>
    {{ROWS — top 10 by GMV, sorted descending}}
  </table>
```

**MANDATORY ENRICHMENT** (when `PORTAL_CUSTOMER_DATA_PRESENT = true` AND `cache/Q-52_results.md` exists with data rows): You MUST add two columns to the table using `cache/Q-52_results.md` data joined on customer identifier — "Total Business" (all-channel GMV) and "eCat Share" (`ecat_gmv / total_business_gmv × 100`). When `PORTAL_CUSTOMER_DATA_PRESENT = false` OR the file is absent OR it contains zero rows, render the Q-13-only table unchanged — do not add empty columns or placeholders.

Enriched table header when Q-52 is available:

```html
  <table>
    <tr><th>Customer</th><th>Orders</th><th>GMV</th><th>% of eCat GMV</th><th>Total Business</th><th>eCat Share</th></tr>
    {{ROWS — top 10 by GMV, sorted descending, with total business and penetration columns from Q-52}}
  </table>
```

```html
  <div class="what-this-means">
    <p><strong>What this tells you:</strong> {{CONCENTRATION_NARRATIVE — assess concentration risk like a portfolio analyst. Low concentration = stability but broad-based growth needed. High concentration = key-account dependency risk. When enrichment is present, highlight penetration gaps: "Your largest eCat buyer generates $X on the platform but $Y in total business — there's headroom to capture more of their spend digitally."}}</p>
  </div>
</div>
```

**Claim rules**: Never expose internal customer identifiers (`customer_bill_to_number`, etc.). Use buyer names only. Frame concentration as portfolio risk analysis. When enrichment is present, frame penetration gaps as growth opportunity.

---

### 5. Quote Economics (conditional)

**Gate**: `Q-20_results.md` or `Q-45_results.md` shows Quote-type orders AND Confirmed-type orders with sufficient volume (10+ quotes).

**Data source**: `Q-20_results.md`, `Q-45_results.md`

The spread between Quote AOV and Confirmed AOV, and the dollar opportunity if conversion improved.

```html
<div class="subsection">
  <div class="subsection-title">Quote Economics</div>
  <div class="metrics-grid">
    <div class="metric-card">
      <div class="metric-val">${{QUOTE_AOV}}</div>
      <div class="metric-label">Avg Quote Value</div>
      <div class="metric-note">{{QUOTE_COUNT}} quotes, trailing 12 months</div>
    </div>
    <div class="metric-card">
      <div class="metric-val">${{CONFIRMED_AOV}}</div>
      <div class="metric-label">Avg Confirmed Order Value</div>
      <div class="metric-note">{{CONFIRMED_COUNT}} orders, trailing 12 months</div>
    </div>
    <div class="metric-card">
      <div class="metric-val">${{SPREAD}}</div>
      <div class="metric-label">AOV Spread</div>
      <div class="metric-note">Quotes {{HIGHER_OR_LOWER}} than confirmed</div>
    </div>
  </div>
  <p class="prose">If quote-to-confirmed conversion improved by 10 percentage points, that's an estimated ${{INCREMENTAL}} in incremental annual revenue.</p>
  <div class="what-this-means">
    <p><strong>What this tells you:</strong> {{QUOTE_ECONOMICS_IMPLICATION — e.g., "Quotes are 40% larger than confirmed orders on average, which means your highest-value opportunities are the ones most likely to stall. Focus rep follow-up on quotes > $X to capture the top of the pipeline."}}</p>
  </div>
</div>
```

Hedge the 10pp improvement projection with "estimated" language.

**Claim rules**: Always hedge conversion improvement projections. Never promise specific ROI — use "estimated," "potential," "approximately."

---

### 6. Order Type & Workflow (always)

**Gate**: Always render. Build from `Q-21_results.md`.

**Data source**: `Q-21_results.md`

**Framing principle**: Lead with the quote premium insight — the AOV difference between quote orders and confirmed orders. The full type distribution table is supporting detail, not the headline. Most clients already know their team places confirmed orders; what they don't know is the dollar multiplier on quotes.

**Required content:**
- `.callout.insight` leading with the quote premium: "Your quote orders average $X — Nx the standard confirmed order value ($Y). Increasing quote-to-confirmed conversion is your highest-leverage volume opportunity." If no quote orders exist, lead with the dominant workflow pattern instead.
- Full order type distribution table inside a collapsed `<details>` block with summary "View order type breakdown":

| Column | Content |
|--------|---------|
| Order Type | Type name (Confirmed, Quote, HFC, etc.) |
| Orders | Count |
| Share | Percentage of total orders |
| Avg Order Value | AOV for that type |

```html
<div class="subsection">
  <div class="subsection-title">Order Type & Workflow</div>
  <div class="callout insight">
    <div class="callout-title">Quote Premium</div>
    <p>Your quote orders average ${{QUOTE_AOV}} — {{MULTIPLIER}}x the standard confirmed order value (${{CONFIRMED_AOV}}). Increasing quote-to-confirmed conversion is your highest-leverage volume opportunity.</p>
  </div>
  <details>
    <summary>View order type breakdown</summary>
    <table>
      <tr><th>Order Type</th><th>Orders</th><th>Share</th><th>Avg Order Value</th></tr>
      {{ROWS — one per order type, sorted by order count descending}}
    </table>
  </details>
```

- If HFC (Hold for Confirmation) orders exist, note in prose that the approval workflow serves compliance or high-value transaction governance.

```html
  <div class="what-this-means">
    <p><strong>What this tells you:</strong> {{ORDER_TYPE_IMPLICATION — Focus on the actionable insight from the type distribution, not the distribution itself. Example: "The Nx AOV premium on quotes means each converted quote is worth N standard orders. If even X% more quotes converted to confirmed, that would add $Y in platform GMV." Do not restate "96% of your orders are confirmed" — the reader can see that in the collapsed table.}}</p>
  </div>
</div>
```

**Claim rules**: Lead with the non-obvious insight (quote premium multiplier), not the obvious (order type distribution). Hedge conversion improvement estimates. Never expose internal order type codes.

---

### 7. Seasonal Timing (conditional)

**Gate**: 12+ months of order data available (check Q-21 for monthly time series spanning at least 12 months).

**Data source**: `Q-21_results.md`

Monthly revenue pattern with peak identification.

```html
<div class="subsection">
  <div class="subsection-title">Ordering Seasonality</div>
  <table>
    <tr><th>Month</th><th>Avg Monthly Revenue</th><th>% of Annual</th><th>Relative Intensity</th></tr>
    {{12 ROWS — one per month, averaged across available years}}
  </table>
  <div class="what-this-means">
    <p><strong>What this tells you:</strong> Your ordering peaks in {{PEAK_MONTHS}} — align inventory builds, rep outreach campaigns, and new product launches to lead these peaks by 4–6 weeks. {{TROUGH_INSIGHT — e.g., "The Q3 trough (July–August) may be an opportunity for targeted promotions to flatten the curve."}}</p>
  </div>
</div>
```

"Relative Intensity" column: show as a visual indicator. Use `.badge.ok` for peak months (> 10% of annual), `.badge.muted` for average months, `.badge.warn` for trough months (< 6% of annual). `[COLLAPSE]`

**Claim rules**: Frame troughs as promotional opportunities, not failures. Never attribute seasonality to a single cause without evidence.

---

### 8. AOV Spread by Rep (conditional)

**Gate**: `Q-18_results.md` shows rep-level AOV data AND the spread between highest and lowest active rep AOV is > 2x.

**SKIP if spread ≤ 2x.** A small spread is normal and not actionable.

**Data source**: `Q-18_results.md`

```html
<div class="subsection">
  <div class="subsection-title">Average Order Value Spread by Rep</div>
  <div class="callout insight">
    <div class="callout-title">{{SPREAD_RATIO}}x AOV gap across your team</div>
    <p>Your highest-AOV rep averages ${{HIGH_AOV}} per order. Your lowest: ${{LOW_AOV}}. If the bottom quartile matched the median (${{MEDIAN_AOV}}), that's an estimated ${{UPSIDE}} in incremental annual revenue.</p>
  </div>
  <table>
    <tr><th>Rep</th><th>Orders (LTM)</th><th>GMV (LTM)</th><th>AOV</th><th>vs Median</th></tr>
    {{ROWS — sorted by AOV desc, top 5 visible, rest in <details>}}
  </table>
  <div class="what-this-means">
    <p><strong>What this tells you:</strong> A large AOV spread usually means reps are selling into different customer segments, or some reps are better at bundling and upselling. Investigate whether low-AOV reps are serving smaller accounts (normal) or leaving money on the table with the same customers (coachable).</p>
  </div>
</div>
```

"vs Median" column: `.badge.ok` if above median, `.badge.warn` if below. Show as percentage above/below.

**Claim rules**: Frame AOV gaps as coaching opportunity, not rep failure. Always acknowledge that customer mix may explain differences.

---

### 9. Competitive Displacement Signals (conditional) — MANDATORY WHEN GATE MET

**Gate**: `HAS_PORTAL_ORDERS = true` — if false, skip this entire subsection silently.

**MANDATORY RENDER**: If `cache/Q-55_results.md` exists AND contains data rows showing at least one category where `total_growth_pct > 0` AND `ecat_share_change_ppts < 0`, this subsection MUST appear. If no category meets the displacement criteria (total grew but eCat share shrank), skip silently — no false alarm.

**Data sources**: `cache/Q-55_results.md` (category displacement), `cache/Q-56_results.md` (rep capture trend)

**Part A — Category Displacement (Q-55):**

Open with a `.callout.insight` (NOT `.callout.alert`) titled "Channel Share Opportunity". Frame as recapturable revenue, not loss.

```html
<div class="subsection">
  <div class="subsection-title">Channel Share Opportunity</div>
  <div class="callout insight">
    <div class="callout-title">Platform Share Gap in Growing Categories</div>
    <p>In {{COUNT}} categories, total business grew while platform share declined — an estimated ${{DISPLACED_TOTAL}} in additional platform revenue is available if channel share is recovered.</p>
  </div>
  <table>
    <tr>
      <th>Category</th>
      <th>Total Business (Current Qtr)</th>
      <th>Total Growth</th>
      <th>Platform Share (Prior)</th>
      <th>Platform Share (Current)</th>
      <th>Share Change</th>
      <th>Est. Displaced</th>
    </tr>
    {{ROWS — categories where total_growth_pct > 0 AND ecat_share_change_ppts < 0}}
  </table>
```

Render table with categories that show displacement (where `total_growth_pct > 0` AND `ecat_share_change_ppts < 0`):

| Column | Content |
|--------|---------|
| Category | Product category name |
| Total Business (Current Qtr) | `current_total_gmv` |
| Total Growth | `total_growth_pct` with `.badge.ok` |
| Platform Share (Prior) | `prior_ecat_share_pct` |
| Platform Share (Current) | `current_ecat_share_pct` |
| Share Change | `ecat_share_change_ppts` with `.badge.danger` (negative = red) |
| Est. Displaced | Calculated: `(prior_ecat_share_pct/100 × current_total_gmv) - current_ecat_gmv` |

Show all displacement categories (typically 3–8). If more than 5, collapse remaining in `<details>`.

**Part B — Rep Capture Rate Trend (Q-56, conditional):**

If `cache/Q-56_results.md` exists AND contains data rows AND `PORTAL_REP_DATA_PRESENT = true`, render a supplementary table showing reps whose capture rate declined:

| Column | Content |
|--------|---------|
| Rep | Rep name (never expose internal identifiers) |
| Total Business (Current) | `current_total_gmv` |
| Prior Capture % | `prior_capture_pct` |
| Current Capture % | `current_capture_pct` |
| Change | `capture_change_ppts` with badge (`.badge.danger` if ≤ -5, `.badge.warn` if -5 to 0) |

```html
  <h4>Rep Capture Rate Trend</h4>
  <table>
    <tr>
      <th>Rep</th>
      <th>Total Business (Current)</th>
      <th>Prior Capture %</th>
      <th>Current Capture %</th>
      <th>Change</th>
    </tr>
    {{ROWS — reps where capture_change_ppts < 0, sorted by current_total_gmv desc, top 5 visible}}
  </table>
```

Show only reps where `capture_change_ppts < 0` (declining), sorted by `current_total_gmv` descending. Top 5 visible, remaining in `<details>`. If no reps show decline, omit Part B silently.

```html
  <div class="what-this-means">
    <p><strong>What this tells you:</strong> {{DISPLACEMENT_NARRATIVE — investigative, not accusatory. Example: "In X categories, total business grew while your platform share declined. This pattern may reflect buyers shifting to alternative ordering channels, seasonal procurement timing, or competitive displacement — it warrants rep-level follow-up to understand the root cause." For Part B: "These reps manage growing accounts but are capturing less of that growth on the platform — a focused enablement conversation could recapture share."}}</p>
  </div>
</div>
```

**Claim rules**: "Total business in [Category] grew X%, but your platform captured Y fewer percentage points of that growth — an estimated $Z shifted to other channels." ALWAYS hedge: "estimated," "may have shifted," "suggests." Never say definitively "lost to competitors" — could be channel shift, timing, or seasonal patterns. Frame rep-level data as coaching opportunity, not failure. Never use "ERP," "portal_orders," or "portal ordering." Use "total business" and "all-channel."

---

### 10. Price Erosion / Trade-Down Detection (conditional) — MANDATORY WHEN GATE MET

**Gate**: Render ONLY if `HAS_PORTAL_ORDERS = true` AND `cache/Q-60_results.md` has data rows.

**Data source**: `cache/Q-60_results.md` (deduplicated rows — one row per account showing QoQ avg unit price decline ≥ 4%)

**Rendering**: Open with a `.callout.insight` (NOT `.callout.warn`) titled "Product Mix Shift" — frame as an investigative finding, not an alarm.

```html
<div class="subsection">
  <div class="subsection-title">Product Mix & Pricing Trends</div>
  <div class="callout insight">
    <div class="callout-title">Product Mix Shift</div>
    <p>{{COUNT}} accounts show declining average unit prices quarter-over-quarter — combined current-quarter business: ${{COMBINED_GMV}}. This may indicate competitive pressure, shifting buyer mix, or product substitution.</p>
  </div>
  <table>
    <tr>
      <th>Account</th>
      <th>Prior Avg Price</th>
      <th>Current Avg Price</th>
      <th>Change</th>
      <th>Current Quarter GMV</th>
      <th>Orders</th>
    </tr>
    {{ROWS — sorted by current_quarter_gmv desc, top 5 visible, rest in <details>}}
  </table>
```

| Column | Content |
|--------|---------|
| Account | `customer_bill_to_name` |
| Prior Avg Price | `prior_avg_price` formatted as currency |
| Current Avg Price | `current_avg_price` formatted as currency |
| Change | `price_change_pct` with `.badge.danger` styling (all values are negative — use badge for visual urgency) |
| Current Quarter GMV | `current_quarter_gmv` formatted as currency |
| Orders | `current_orders` |

After the table, add a `.callout.insight` titled "Investigative Context":

```html
  <div class="callout insight">
    <div class="callout-title">Investigative Context</div>
    <p>Declining unit prices may reflect several dynamics: competitive pricing pressure driving buyers to request discounts, a natural shift toward lower-priced product tiers, changing buyer mix within an account, or seasonal promotional activity. These patterns warrant individual account review — they are signals to investigate, not conclusions to act on.</p>
  </div>
  <div class="what-this-means">
    <p><strong>What this tells you:</strong> {{PRICE_EROSION_NARRATIVE — investigative, measured, multi-causal. Example: "X accounts are trending toward lower unit prices. This could reflect competitive pricing pressure, a shift toward different product tiers, or evolving buyer preferences within these accounts. The pattern is worth a focused conversation — particularly for accounts where current-quarter volume remains strong, suggesting the relationship is active but the product mix is shifting."}}</p>
  </div>
</div>
```

**Tone**: Investigative, not alarmist. The `.badge.danger` on percentage declines provides visual urgency but the prose must remain measured and multi-causal. Never say "price erosion alert" in a way that implies the client is failing — frame as "pattern worth understanding."

**Claim rules**: Always hedge — "may indicate competitive pressure, shifting buyer mix, or product substitution." Never assert a single cause. Never say "losing to competitors" or "trading down" definitively — use "trending toward lower price points" or "average unit price declining." Never expose `customer_bill_to_number` or any internal identifier. Never use "ERP" — use "your order history" or "all-channel data."

---

### 11. Market Commitment Attribution (conditional) — MANDATORY WHEN GATE MET

**Gate**: `HAS_COMMITMENT_DATA = true` (read from `gate_flags.md`) — if false, skip this entire subsection silently.

**MANDATORY RENDER**: If `cache/Q-58_results.md` exists AND contains data rows, this subsection MUST appear in the fragment. Omit ONLY when the file is absent, contains zero rows, or the gate is false.

**Data source**: `cache/Q-58_results.md`, `cache/Q-58b_results.md`

**Rendering**: Open with a `.callout.insight` block titled "Market Commitment Conversion" with a summary computed from the most recent market row: "At [market_code], your accounts committed to X items. Within 90 days, Y% converted to orders — Z items remain unrealized."

```html
<div class="subsection">
  <div class="subsection-title">Market Commitment Attribution</div>
  <div class="callout insight">
    <div class="callout-title">Market Commitment Conversion</div>
    <p>At {{MOST_RECENT_MARKET}}, your accounts committed to {{TOTAL_COMMITTED}} items. Within 90 days, {{CONVERSION_PCT}}% converted to orders — {{UNREALIZED}} items remain unrealized.</p>
  </div>
  <table>
    <tr>
      <th>Market</th>
      <th>Date</th>
      <th>Customers</th>
      <th>Items Committed</th>
      <th>Items Converted</th>
      <th>Conversion Rate</th>
      <th>Unrealized Items</th>
    </tr>
    {{ROWS — all market rows, typically 2–6}}
  </table>
```

| Column | Content |
|--------|---------|
| Market | `market_code` (e.g., "High Point April 2026") — format nicely from code |
| Date | `market_start_date` formatted as month/year |
| Customers | `customers_committing` |
| Items Committed | `total_committed_items` |
| Items Converted | `items_converted` |
| Conversion Rate | `item_conversion_pct` with `.badge.ok` if ≥ 70%, `.badge.warn` if 40–69%, `.badge.danger` if < 40% |
| Unrealized Items | `unrealized_items` — committed items with zero follow-through |

Show all market rows (no collapse unless > 6 rows).

After the table, include a `.callout.insight` summary:

```html
  <div class="callout insight">
    <div class="callout-title">Unrealized Pipeline</div>
    <p>Across all markets, {{TOTAL_UNREALIZED}} total items remain committed-but-not-ordered. These represent buying intent that was expressed but not yet fulfilled — ideal targets for rep follow-up.</p>
  </div>
```

**Part B — In-Stock Actionable Items (Q-58b)**

**Gate**: Render ONLY if `HAS_COMMITMENT_DATA = true` AND `HAS_INVENTORY = true` AND `cache/Q-58b_results.md` has data rows.

**Data source**: `cache/Q-58b_results.md`

**Rendering**: After the market conversion table, add a `.callout.opportunity` block titled "Immediate Action: Committed Items Currently In Stock". Open with: "These items were committed at market, never ordered, and are sitting in your warehouse right now — the shortest path from intent to revenue."

```html
  <div class="callout opportunity">
    <div class="callout-title">Immediate Action: Committed Items Currently In Stock</div>
    <p>These items were committed at market, never ordered, and are sitting in your warehouse right now — the shortest path from intent to revenue.</p>
  </div>
  <table>
    <tr>
      <th>Item</th>
      <th>Market</th>
      <th>Accounts</th>
      <th>Committed Qty</th>
      <th>In Stock</th>
      <th>Stock Value</th>
    </tr>
    {{ROWS — all in-stock actionable items}}
  </table>
  <p class="prose">Total actionable value: ${{TOTAL_STOCK_VALUE}} across {{ITEM_COUNT}} items.</p>
```

| Column | Content |
|--------|---------|
| Item | `item_description` (fall back to `item_number` if blank) |
| Market | `market_code` formatted as readable name |
| Accounts | `customers_committed` |
| Committed Qty | `total_committed_qty` |
| In Stock | `current_stock` |
| Stock Value | `stock_value` formatted as currency |

```html
  <div class="what-this-means">
    <p><strong>What this tells you:</strong> {{MARKET_COMMITMENT_NARRATIVE — Frame market conversion as pipeline visibility. Example: "Market commitments represent explicit buying intent captured at the point of enthusiasm. The X% conversion rate means Y items still have unrealized demand — these are warm leads that require re-engagement, not cold outreach." For Part B, emphasize zero-friction: "These items are already in your warehouse with committed buyers — they represent revenue waiting to be invoiced."}}</p>
  </div>
</div>
```

**Claim rules**: Never expose `item_number` as raw internal code — use `item_description` in prose. Frame as the lowest-friction opportunity available. Never use "ERP." Use `.callout.opportunity` (green border) for Part B — NOT `.callout.success`.

---

### 12. First-Time Buyer Acquisition Trend (conditional)

**Gate**: `Q-41_results.md` has monthly new buyer counts spanning 6+ months.

**Data source**: `Q-41_results.md`

New eCat buyers per month, trending. Flag if declining.

```html
<div class="subsection">
  <div class="subsection-title">New Buyer Acquisition</div>
  <div class="metrics-grid">
    <div class="metric-card">
      <div class="metric-val">{{AVG_MONTHLY_NEW_BUYERS}}</div>
      <div class="metric-label">Avg New Buyers / Month</div>
      <div class="metric-note">Trailing {{N}} months</div>
    </div>
    <div class="metric-card">
      <div class="metric-val">{{TREND_DIRECTION}}</div>
      <div class="metric-label">Acquisition Trend</div>
      <div class="metric-note {{ok_or_warn}}>{{FIRST_HALF_VS_SECOND_HALF}}</div>
    </div>
  </div>
```

If declining (second-half average < first-half average by > 25%):

```html
  <div class="callout alert">
    <div class="callout-title">Acquisition Rate Declining</div>
    <p>New buyer acquisition dropped from {{FIRST_HALF_AVG}} per month ({{FIRST_HALF_PERIOD}}) to {{SECOND_HALF_AVG}} per month ({{SECOND_HALF_PERIOD}}). At this rate, natural attrition may outpace new buyer onboarding.</p>
  </div>
```

```html
  <div class="what-this-means">
    <p><strong>What this tells you:</strong> {{ACQUISITION_TREND_IMPLICATION — frame as pipeline health. Is the funnel healthy, or are you relying on existing buyers without replenishing?}}</p>
  </div>
</div>
```

`[COLLAPSE]`

**Claim rules**: Frame declining acquisition as pipeline risk, not operational failure. Hedge attrition projections.

---

## Section-Level What-This-Means (MANDATORY)

After all subsections, one `.what-this-means` for the entire section. Max 3 sentences:

1. The most important commerce pattern insight (capture rate trajectory, channel shift, displacement signal, or AOV opportunity)
2. The dollar implication of the pattern continuing
3. (Optional) What additional data would enable (e.g., order_origin for precise channel attribution)

---

## Data Confidence Header (MANDATORY — ALWAYS AT TOP)

**⚠ ENFORCEMENT: If this header is missing from the rendered section, the fragment is DEFECTIVE. Do NOT skip it under any circumstances.**

**You MUST render this header.** Follow the numbered steps below exactly. Do NOT skip or reorder them.

**STEP 1 — Read the tier (MANDATORY).** Open `cache/section_confidence.md` and read the EXACT value of `SECTION_CONFIDENCE_4`. It is one of: `FULL`, `STRONG`, `PARTIAL`, `LIMITED`. **Use THIS value. Do NOT infer or recompute the tier from gate flags — the data gathering script already computed it.**

**STEP 2 — Select the template** matching the tier from STEP 1:

| STEP 1 value | Template | Label |
|---|---|---|
| `FULL` | `§4-FULL` | `FULL PICTURE` |
| `STRONG` | `§4-STRONG` | `STRONG VIEW` |
| `PARTIAL` | `§4-PARTIAL` | `PARTIAL VIEW` |
| `LIMITED` | `§4-PARTIAL` (with `.limited` class) | `LIMITED VIEW` |

Resolve template variables: `{{LAST_PORTAL_ORDER_DATE}}` from enrichment preflight in `gate_flags.md`. If it can't be resolved for FULL or STRONG, fall back to `§4-PARTIAL`.

**STEP 3 — Position the header:**
**ALWAYS place the confidence header immediately after the header metrics, BEFORE the first subsection content.** This applies to ALL tiers including FULL. The header tells the reader upfront how complete the data picture is.

**STEP 4 — Build the HTML:**

```html
<div class="data-confidence">
  <span class="data-confidence-label">{{TIER_LABEL}}</span>
  <span class="data-confidence-action">{{TEMPLATE_TEXT}}</span>
</div>
```

If STEP 1 value is `LIMITED`, use `<div class="data-confidence limited">` instead.

---

## Highlight File Output

Save `cache/section_04_highlights.md`:

- 2–4 candidate highlights from the strongest commerce signals
- Each: bold headline, one sentence context, dollar figure, signal_id (or "derived"), `[→ §commerce]`
- 0–1 priority action candidates with urgency level

---

## Section-Specific Rules

**If `HAS_PORTAL_ORDERS = false`**: Commerce Patterns shows eCat-only data. Do not mention total business or all-channel anywhere in this section. Subsections 1 (Part B of Capture Rate), 9 (Competitive Displacement), and 10 (Price Erosion) are all skipped. Channel Migration (subsection 3) renders eCat channel split only without share-of-total overlay.

**Channel attribution statement** (required in section body when `HAS_CART = true`): "All eCat orders originate from one of two sources: iPad (rep-submitted) or eCat Online (buyer self-service)." Do not use code literals like `order_source = 'ipad'` in client-facing prose.

## DOES NOT COVER (hard boundaries)

This section does NOT produce:
1. Rep-level performance, coaching, or behavioral analysis → belongs in §2 Sales Team Performance
2. Customer activation, dormancy, or buyer-level analysis → belongs in §3 Customer & Buyer Intelligence
3. Product catalog health, inventory status, or sales-line analysis → belongs in §4 Product & Inventory (if numbered differently, the relevant product section)
4. Portal traffic or geographic demand → belongs in Demand Signal Intelligence
5. Peer benchmarking or cohort comparisons → belongs in Peer Benchmarking
6. Platform feature utilization or data freshness → belongs in Platform & Feature
7. Health score, churn risk, or expansion signals → internal only (GUARDRAILS.md)

Read: `GUARDRAILS.md` for the full query ownership table and rule set.

---

## Conditional Subsection Checklist (verify before saving fragment)

Before writing `fragments/section_04.html`, confirm each item. Every checked box must be TRUE for the fragment to ship.

| # | Subsection | Gate Condition | Action When Met | Action When Not Met |
|---|-----------|----------------|-----------------|---------------------|
| 1 | Digital Ordering Share | `HAS_PORTAL_ORDERS = true` | Render ordering share metrics + classification badge | Skip silently |
| 1+ | Ordering Share (VM45) | `VM45_RENDER = true` | Include ordering share calculation | Render total business context only (no share) |
| 2A | eCat Order Trend | Always | Render eCat-only trend table | — |
| 2B | eCat Share of Total Trend | `HAS_PORTAL_ORDERS = true` | Add total business + share columns to trend | Skip Part B silently |
| 3 | Channel Migration / Breakdown | `HAS_CART = true` OR 2+ channels with 6+ months | Render channel split table | Skip silently |
| 4 | Top Buyers (base) | Always | Render Q-13 top-10 table | — |
| 4+ | Top Buyers enrichment | `PORTAL_CUSTOMER_DATA_PRESENT = true` + `Q-52` has rows | Add "Total Business" + "eCat Share" columns | Render Q-13-only table |
| 5 | Quote Economics | 10+ quotes + confirmed orders exist | Render quote vs confirmed AOV spread | Skip silently |
| 6 | Order Type & Workflow | Always | Render quote premium callout + collapsed type table | — |
| 7 | Seasonal Timing | 12+ months of monthly data | Render seasonality table with intensity badges. `[COLLAPSE]` | Skip silently |
| 8 | AOV Spread by Rep | Spread > 2x between highest and lowest rep AOV | Render AOV spread callout + rep table | Skip silently (spread ≤ 2x is normal) |
| 9A | Category Displacement | `HAS_PORTAL_ORDERS = true` + `Q-55` has displacement rows | Render `.callout.alert` + displacement table. **MANDATORY.** | Skip silently |
| 9B | Rep Capture Trend | `PORTAL_REP_DATA_PRESENT = true` + `Q-56` has declining reps | Render rep decline table | Skip Part B silently |
| 10 | Price Erosion | `HAS_PORTAL_ORDERS = true` + `Q-60` has rows | Render `.callout.warn` + accounts table + `.callout.insight`. **MANDATORY.** | Skip silently |
| 11 | Market Commitment | `HAS_COMMITMENT_DATA = true` + `Q-58` has rows | Render market conversion table. **MANDATORY.** | Skip silently |
| 11B | In-Stock Actionable | `HAS_COMMITMENT_DATA = true` + `HAS_INVENTORY = true` + `Q-58b` has rows | Render `.callout.opportunity` + in-stock table | Skip Part B silently |
| 12 | First-Time Buyer Acquisition | 6+ months of monthly new buyer data | Render acquisition trend. Decline flagged if > 25% drop. `[COLLAPSE]` | Skip silently |

**Final checks:**

- [ ] At least 3 subsections rendered (otherwise section should be skipped per include condition)
- [ ] Every rendered subsection ends with a `<div class="what-this-means">` block (analyst-quality, actionable)
- [ ] `HAS_PORTAL_ORDERS = false` → subsections 1, 2B, 9, 10 all skipped, no "total business" mentions anywhere
- [ ] Section-level `.what-this-means` present (max 3 sentences)
- [ ] `cache/section_04_highlights.md` saved
- [ ] No forbidden terms (ERP, health score, Mixpanel, Clicky, segment labels, internal IDs, literal `[HYPOTHETICAL]`/`[ESTIMATED]`, "portal ordering")
- [ ] `portal_orders` is referenced only as "total business" — never "portal ordering" or "buyer self-service portal"
- [ ] Every dollar figure has a time qualifier
- [ ] Every projection hedged with "estimated," "potential," or "approximately"
- [ ] No insight a client could get from their own systems — every finding requires cross-source intelligence
- [ ] Q-55/Q-56 prose is investigative (hedged, never "lost to competitors") — `.badge.danger` on share-change numbers only
- [ ] Q-60 prose is investigative (hedged, multi-causal) — `.badge.danger` on price-change numbers only
- [ ] Q-58b uses `.callout.opportunity` (green border) — NOT `.callout.success`
- [ ] Confidence header present **at top of section** (after metrics, before subsections) and matches `SECTION_CONFIDENCE_4` tier
- [ ] `section-contents` middot list reflects ONLY subsections actually rendered (not skipped ones)

## Shared Rules

(ERROR: shared_rules.md not found)

## Cache Data

### signal_rank.md

(not present — file does not exist or is empty)

### Q-13_results.md

# Q-13 Results — Kalco Lighting / Allegri Crystal (kal, org_id=146)
- **Query**: Q-13 — Customer Concentration Risk
- **Period**: LTM (2025-06-17 to 2026-06-17)
- **Row count**: 15
- **Run date**: 2026-06-17


| customer_num | bill_to_company_name | orders | gmv | pct_of_ecat_gmv |
| --- | --- | --- | --- | --- |
| 0000053 | SPACIAL EFX | 11 | $152,319 | $11 |
| 0001015 | LIGHTING INC | 6 | $105,057 | $8 |
| 0010023 | FEI  FERGUSON MAIN ACCOUNT | 6 | $95,890 | $7 |
| 0005517 | LBX LIGHTING INC | 7 | $90,995 | $7 |
| 0000967 | VALLEY LGT GALLERY | 1 | $84,489 | $6 |
| 0003476 | LUX LIGHTING LTD | 2 | $67,288 | $5 |
| 0001580 | HERMITAGE ELECTRIC SUPPLY | 2 | $45,214 | $3 |
| 0006114 | VP SUPPLY CORP | 2 | $44,820 | $3 |
| 0000831 | CAROL'S LIGHTING | 1 | $32,526 | $2 |
| 0006119 | LUXURY FURNITURE INC. DBA VENICASA | 1 | $31,412 | $2 |
| 0010424 | LIGHT & DAY LLC | 4 | $25,334 | $2 |
| 0002274 | CAPITOL LIGHTING BOCA RATON | 1 | $25,108 | $2 |
| 0005299 | RBDELAA LIGHTING | 1 | $23,495 | $2 |
| 0006162 | SOVEREIGN INTERIORS PTY. LTD. | 2 | $23,208 | $2 |
| 0002052 | CARRINGTON LIGHTING | 2 | $20,421 | $2 |

### Q-16_results.md

# Q-16 Results — Kalco Lighting / Allegri Crystal (kal, org_id=146)
- **Query**: Q-16 — ERP Total Business Visibility
- **Period**: LTM (2025-06-17 to 2026-06-17)
- **Row count**: 13
- **Run date**: 2026-06-17


| month | total_erp_orders | unique_accounts | total_erp_gmv | ecat_originated_orders | ecat_originated_gmv | market_orders |
| --- | --- | --- | --- | --- | --- | --- |
| 2026-6-1 | 397 | 157 | $461,347 | 0 | $0 | 0 |
| 2026-5-1 | 802 | 222 | $797,066 | 0 | $0 | 0 |
| 2026-4-1 | 831 | 271 | $1.3M | 0 | $0 | 0 |
| 2026-3-1 | 932 | 286 | $1.1M | 0 | $0 | 0 |
| 2026-2-1 | 883 | 253 | $1.1M | 0 | $0 | 0 |
| 2026-1-1 | 841 | 267 | $1.2M | 0 | $0 | 0 |
| 2025-12-1 | 765 | 246 | $804,146 | 0 | $0 | 0 |
| 2025-11-1 | 787 | 222 | $879,933 | 0 | $0 | 0 |
| 2025-10-1 | 852 | 256 | $838,708 | 0 | $0 | 0 |
| 2025-9-1 | 927 | 253 | $927,922 | 0 | $0 | 0 |
| 2025-8-1 | 841 | 249 | $828,150 | 0 | $0 | 0 |
| 2025-7-1 | 849 | 261 | $1.0M | 0 | $0 | 0 |
| 2025-6-1 | 359 | 145 | $400,767 | 0 | $0 | 0 |

### Q-18_partA_results.md

# Q-18-A Results — Kalco Lighting / Allegri Crystal (kal, org_id=146)
- **Query**: Q-18-A — eCat Order Velocity — Part A
- **Period**: LTM (2025-06-17 to 2026-06-17)
- **Row count**: 13
- **Run date**: 2026-06-17


| month | total_ecat_orders | ipad_orders | ecat_online_orders | ecat_gmv | ecat_aov |
| --- | --- | --- | --- | --- | --- |
| 2026-6-1 | 4 | 2 | 2 | $7,638 | $1,910 |
| 2026-5-1 | 4 | 3 | 1 | $13,159 | $3,290 |
| 2026-4-1 | 6 | 2 | 4 | $566,730 | $94,455 |
| 2026-3-1 | 10 | 9 | 1 | $39,347 | $3,935 |
| 2026-2-1 | 28 | 26 | 2 | $295,098 | $10,539 |
| 2026-1-1 | 44 | 39 | 5 | $621,738 | $14,130 |
| 2025-12-1 | 11 | 7 | 4 | $127,496 | $11,591 |
| 2025-11-1 | 8 | 5 | 3 | $51,636 | $6,455 |
| 2025-10-1 | 22 | 19 | 3 | $126,184 | $5,736 |
| 2025-9-1 | 10 | 8 | 2 | $59,534 | $5,953 |
| 2025-8-1 | 7 | 5 | 2 | $12,237 | $1,748 |
| 2025-7-1 | 18 | 14 | 4 | $368,283 | $20,460 |
| 2025-6-1 | 25 | 25 | 0 | $345,247 | $13,810 |

### Q-18_partB_results.md

# Q-18-B Results — Kalco Lighting / Allegri Crystal (kal, org_id=146)
- **Query**: Q-18-B — eCat Order Velocity — Part B (ERP)
- **Period**: LTM (2025-06-17 to 2026-06-17)
- **Row count**: 13
- **Run date**: 2026-06-17


| month | total_erp_orders | total_erp_gmv |
| --- | --- | --- |
| 2026-6-1 | 397 | $461,347 |
| 2026-5-1 | 802 | $797,066 |
| 2026-4-1 | 831 | $1.3M |
| 2026-3-1 | 932 | $1.1M |
| 2026-2-1 | 883 | $1.1M |
| 2026-1-1 | 841 | $1.2M |
| 2025-12-1 | 765 | $804,146 |
| 2025-11-1 | 787 | $879,933 |
| 2025-10-1 | 852 | $838,708 |
| 2025-9-1 | 927 | $927,922 |
| 2025-8-1 | 841 | $828,150 |
| 2025-7-1 | 849 | $1.0M |
| 2025-6-1 | 359 | $400,767 |

### Q-18_results.md

(not present — file does not exist or is empty)

### Q-19_results.md

(not present — file does not exist or is empty)

### Q-20_results.md

# Q-20 Results — Kalco Lighting / Allegri Crystal (kal, org_id=146)
- **Query**: Q-20 — eCat AOV Analysis
- **Period**: LTM (2025-06-17 to 2026-06-17)
- **Row count**: 4
- **Run date**: 2026-06-17


| dimension | order_count | avg_order_value | total_ecat_gmv |
| --- | --- | --- | --- |
| Quote Orders | 30 | $34,333 | $1.0M |
| All eCat Orders | 197 | $13,372 | $2.6M |
| eCat Online Orders | 33 | $1,598 | $52,746 |
| iPad Orders | 164 | $15,741 | $2.6M |

### Q-21_results.md

# Q-21 Results — Kalco Lighting / Allegri Crystal (kal, org_id=146)
- **Query**: Q-21 — eCat Order Type & Workflow Analysis
- **Period**: LTM (2025-06-17 to 2026-06-17)
- **Row count**: 6
- **Run date**: 2026-06-17


| order_type | orders | pct | gmv | avg_value |
| --- | --- | --- | --- | --- |
| Confirmed | 112 | 56.90 | $646,777 | 5,774.79 |
| HFC | 39 | 19.80 | $654,398 | 16,779.45 |
| Quote | 30 | 15.20 | $1.0M | 34,333.05 |
| Wishlist | 11 | 5.60 | $221,899 | 20,172.61 |
| Market Hold | 4 | 2 | $77,188 | 19,297.13 |
| Market Confirmed | 1 | 0.50 | $4,075 | 4,075 |

### Q-41_results.md

# Q-41 Results — Kalco Lighting / Allegri Crystal (kal, org_id=146)
- **Query**: Q-41 — First-Time eCat Orderers — By Channel
- **Period**: LTM (2025-06-17 to 2026-06-17)
- **Row count**: 19
- **Run date**: 2026-06-17


| month | acquisition_channel | first_time_ecat_buyers |
| --- | --- | --- |
| 2025-03-01 | Rep-Acquired (iPad) | 3 |
| 2025-04-01 | Rep-Acquired (iPad) | 2 |
| 2025-06-01 | Rep-Acquired (iPad) | 8 |
| 2025-07-01 | Rep-Acquired (iPad) | 2 |
| 2025-08-01 | eCat Online-Acquired (self-serve) | 1 |
| 2025-09-01 | Rep-Acquired (iPad) | 3 |
| 2025-10-01 | Rep-Acquired (iPad) | 2 |
| 2025-11-01 | eCat Online-Acquired (self-serve) | 2 |
| 2025-12-01 | Rep-Acquired (iPad) | 1 |
| 2025-12-01 | eCat Online-Acquired (self-serve) | 1 |
| 2026-01-01 | Rep-Acquired (iPad) | 8 |
| 2026-02-01 | Rep-Acquired (iPad) | 3 |
| 2026-02-01 | eCat Online-Acquired (self-serve) | 1 |
| 2026-03-01 | Rep-Acquired (iPad) | 1 |
| 2026-03-01 | eCat Online-Acquired (self-serve) | 1 |
| 2026-04-01 | eCat Online-Acquired (self-serve) | 1 |
| 2026-05-01 | Rep-Acquired (iPad) | 1 |
| 2026-05-01 | eCat Online-Acquired (self-serve) | 1 |
| 2026-06-01 | eCat Online-Acquired (self-serve) | 1 |

### Q-45_results.md

# Q-45 Results — Kalco Lighting / Allegri Crystal (kal, org_id=146)
- **Query**: Q-45 — eCat Capture Rate vs. Total Business
- **Period**: LTM (2025-06-17 to 2026-06-17)
- **Row count**: 1
- **Run date**: 2026-06-17


| ecat_order_count | erp_order_count | ecat_order_capture_pct | ecat_gmv | erp_gmv | ecat_gmv_capture_pct | ecat_posture |
| --- | --- | --- | --- | --- | --- | --- |
| 197 | 10,066 | 2 | $2.6M | $11.7M | 22.50 | Partial capture; eCat is growing |

### Q-52_results.md

# Q-52 Results — Kalco Lighting / Allegri Crystal (kal, org_id=146)
- **Query**: Q-52 — Customer-Level eCat Penetration
- **Period**: LTM (2025-06-17 to 2026-06-17)
- **Row count**: 30
- **Run date**: 2026-06-17


| customer_code | customer_name | state | erp_orders | erp_gmv | ecat_orders | ecat_gmv | ecat_penetration_pct |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 0010023 | FEI  FERGUSON MAIN ACCOUNT | VA | 590 | $652,848 | 6 | $95,890 | 14.70 |
| 0003937 | LUMENS LIGHT & LIVING | CA | 699 | $523,844 | 0 | $0 | 0 |
| 0004575 | BUILD.COM | CA | 692 | $448,622 | 0 | $0 | 0 |
| 0004961 | LIGHTING NEW YORK (INTERNET) | PA | 511 | $377,166 | 0 | $0 | 0 |
| 0010558 | CLIVE DANIEL HOME | FL | 29 | $329,862 | 0 | $0 | 0 |
| 0001416 | LAMPS PLUS | CA | 468 | $303,121 | 0 | $0 | 0 |
| 0005456 | WAYFAIR LLC | MA | 541 | $282,361 | 0 | $0 | 0 |
| 0005685 | LIGHTOLOGY LLC | IL | 219 | $245,901 | 0 | $0 | 0 |
| 0003299 | SHADES OF LIGHT | VA | 79 | $197,145 | 0 | $0 | 0 |
| 0005575 | CAPITOL LIGHTING / 1-800LIGHTI | FL | 340 | $181,361 | 0 | $0 | 0 |
| 0010336 | LIGHT LAB DESIGN | NY | 11 | $174,788 | 0 | $0 | 0 |
| 0002274 | CAPITOL LIGHTING BOCA RATON | FL | 116 | $167,213 | 1 | $25,108 | 15 |
| 0005789 | DESIGNER LIGHTING & FAN/DECOR | NJ | 194 | $164,144 | 0 | $0 | 0 |
| 0001551 | PROGRESSIVE LIGHTING | GA | 125 | $144,782 | 0 | $0 | 0 |
| 0000967 | VALLEY LGT GALLERY | AZ | 45 | $121,050 | 1 | $84,489 | 69.80 |
| 0002321 | DOLAN NORTHWEST LLC  PORTLAND | OR | 56 | $119,130 | 0 | $0 | 0 |
| 0001139 | SOUTHERN LIGHTING INC | MN | 67 | $114,274 | 0 | $0 | 0 |
| 0003006 | LIGHTING WORLD DECORATOR | NY | 115 | $99,822 | 0 | $0 | 0 |
| 0005130 | 1-800-MY-LAMPS | CA | 114 | $99,329 | 0 | $0 | 0 |
| 0011388 | GRUPO INMOBILIARIO SUSTAIN | NL | 3 | $95,469 | 0 | $0 | 0 |
| 0002825 | RAINBOW LIGHTING II LLC | NY | 35 | $86,506 | 0 | $0 | 0 |
| 0004803 | BELAMI, INC / 1STOP LIGHTING | CA | 134 | $84,106 | 0 | $0 | 0 |
| 0004913 | WES ULMO INTERIOR DESIGN | LA | 8 | $83,626 | 0 | $0 | 0 |
| 0001015 | LIGHTING INC | TX | 39 | $74,506 | 6 | $105,057 | 141 |
| 0001802 | HINKLEY'S LTG FACTORY | AZ | 36 | $74,391 | 1 | $6,270 | 8.40 |
| 0000053 | SPACIAL EFX | MD | 12 | $74,289 | 11 | $152,319 | 205 |
| 0002855 | BEAUTIFUL THINGS LIGHTING | FL | 40 | $74,004 | 1 | $11,875 | 16 |
| 0003476 | LUX LIGHTING LTD | GA | 4 | $70,219 | 2 | $67,288 | 95.80 |
| 0006064 | LIGHTOPIA, LLC | CA | 97 | $68,180 | 0 | $0 | 0 |
| 0003014 | Lighting Design Center | NV | 25 | $66,796 | 0 | $0 | 0 |

### Q-55_results.md

# Q-55 Results — Kalco Lighting / Allegri Crystal (kal, org_id=146)
- **Query**: Q-55 — Category-Level Competitive Displacement
- **Period**: LTM (2025-06-17 to 2026-06-17)
- **Row count**: 15
- **Run date**: 2026-06-17


| category | prior_total_gmv | current_total_gmv | total_growth_pct | prior_ecat_gmv | current_ecat_gmv | current_ecat_share_pct | prior_ecat_share_pct | ecat_share_change_ppts |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| CAT1 | $1.2M | $1.1M | -12.90 | $1.2M | $1.1M | 100 | 100 | 0 |
| Uncategorized | $307,938 | $642,422 | 108.60 | $307,938 | $642,422 | 100 | 100 | 0 |
| CAT2 | $546,872 | $325,613 | -40.50 | $546,872 | $325,613 | 100 | 100 | 0 |
| CAT7 | $400,191 | $295,112 | -26.30 | $400,191 | $295,112 | 100 | 100 | 0 |
| CAT9 | $250,875 | $216,559 | -13.70 | $250,875 | $216,559 | 100 | 100 | 0 |
| CAT11 | $58,864 | $71,178 | 20.90 | $58,864 | $71,178 | 100 | 100 | 0 |
| CAT3 | $63,254 | $55,630 | -12.10 | $63,254 | $55,630 | 100 | 100 | 0 |
| CAT4 | $93,411 | $54,616 | -41.50 | $93,411 | $54,616 | 100 | 100 | 0 |
| CAT6 | $66,330 | $54,381 | -18 | $66,330 | $54,381 | 100 | 100 | 0 |
| CAT34 | $47,239 | $46,972 | -0.60 | $47,239 | $46,972 | 100 | 100 | 0 |
| CAT5 | $59,555 | $45,330 | -23.90 | $59,555 | $45,330 | 100 | 100 | 0 |
| CAT14 | $33,692 | $40,676 | 20.70 | $33,692 | $40,676 | 100 | 100 | 0 |
| CAT20 | $20,981 | $36,576 | 74.30 | $20,981 | $36,576 | 100 | 100 | 0 |
| CAT12 | $32,282 | $29,937 | -7.30 | $32,282 | $29,937 | 100 | 100 | 0 |
| CAT15 | $10,931 | $16,068 | 47 | $10,931 | $16,068 | 100 | 100 | 0 |

### Q-56_results.md

# Q-56 Results — Kalco Lighting / Allegri Crystal (kal, org_id=146)
- **Query**: Q-56 — Per-Rep Capture Rate Trend
- **Period**: LTM (2025-06-17 to 2026-06-17)
- **Row count**: 20
- **Run date**: 2026-06-17


| rep_name | current_total_gmv | prior_total_gmv | current_ecat_gmv | prior_ecat_gmv | current_capture_pct | prior_capture_pct | capture_change_ppts |
| --- | --- | --- | --- | --- | --- | --- | --- |
| CHERYL LA ROSA & ASSOCIATES LL | $474,487 | $343,673 | $0 | $0 | 0 | 0 | 0 |
| House Account | $442,120 | $463,461 | $0 | $0 | 0 | 0 | 0 |
| Pacific Liteforce Sales LLC | $378,566 | $295,267 | $0 | $0 | 0 | 0 | 0 |
| GRILLO GROUP | $266,435 | $388,152 | $0 | $0 | 0 | 0 | 0 |
| PACIFIC LTFRCE SALES - NORTH | $168,863 | $207,847 | $0 | $0 | 0 | 0 | 0 |
| A-Z LIGHTING ASSOCIATES | $126,744 | $83,533 | $0 | $0 | 0 | 0 | 0 |
| RICHARD ALAN & ASSOCIATES S TX | $122,097 | $97,001 | $0 | $0 | 0 | 0 | 0 |
| KRJ SALES, INC. | $112,757 | $94,169 | $0 | $0 | 0 | 0 | 0 |
| ELITE SALES GROUP LA, MS | $110,468 | $69,542 | $0 | $0 | 0 | 0 | 0 |
| SPACIAL EFX LLC | $81,237 | $112,062 | $0 | $0 | 0 | 0 | 0 |
| Alco Lighting Sales | $69,038 | $60,702 | $0 | $0 | 0 | 0 | 0 |
| Doeren Sales & Associates Inc. | $63,173 | $72,277 | $0 | $0 | 0 | 0 | 0 |
| ELITE SALES GROUP | $59,143 | $73,355 | $0 | $0 | 0 | 0 | 0 |
| Kirk Marshall Sales | $56,279 | $83,131 | $0 | $0 | 0 | 0 | 0 |
| RICHARD ALAN & ASSOCIATES N.TX | $45,229 | $108,728 | $0 | $0 | 0 | 0 | 0 |
| WILLIAMS LIGHTING SOURCE | $45,047 | $29,013 | $0 | $0 | 0 | 0 | 0 |
| PACIFIC LITEFORCE NW CK | $40,235 | $34,269 | $0 | $0 | 0 | 0 | 0 |
| Integrity Lighting Sales INC | $37,747 | $37,148 | $0 | $0 | 0 | 0 | 0 |
| ELITE LIGHTING INC | $33,757 | $38,706 | $0 | $0 | 0 | 0 | 0 |
| Northway Lighting  LLC | $32,970 | $61,748 | $0 | $0 | 0 | 0 | 0 |

### Q-58_results.md

(not present — file does not exist or is empty)

### Q-58b_results.md

(not present — file does not exist or is empty)

### Q-60_results.md

# Q-60 Results — Kalco Lighting / Allegri Crystal (kal, org_id=146)
- **Query**: Q-60 — Price Erosion / Trade-Down Detection
- **Period**: LTM (2025-06-17 to 2026-06-17)
- **Row count**: 20
- **Run date**: 2026-06-17


| customer_bill_to_name | prior_avg_price | current_avg_price | price_change_pct | current_quarter_gmv | prior_quarter_gmv | current_orders | current_line_items |
| --- | --- | --- | --- | --- | --- | --- | --- |
| FEI  FERGUSON MAIN ACCOUNT | 702.05 | 607.08 | -13.50 | $151,967 | $192,334 | 151 | 209 |
| LUMENS LIGHT & LIVING | 584.53 | 554.53 | -5.10 | $114,530 | $101,409 | 156 | 160 |
| BUILD.COM | 585.77 | 449.57 | -23.30 | $106,710 | $130,089 | 191 | 198 |
| WAYFAIR LLC | 402.16 | 384.02 | -4.50 | $51,572 | $95,913 | 108 | 110 |
| PROGRESSIVE LIGHTING | 892.56 | 669.78 | -25 | $48,138 | $39,872 | 34 | 63 |
| 1-800-MY-LAMPS | 644.58 | 598.64 | -7.10 | $33,703 | $37,165 | 45 | 50 |
| LIGHTING INC | 1,464.35 | 1,027 | -29.90 | $30,962 | $25,829 | 11 | 15 |
| BELAMI, INC / 1STOP LIGHTING | 451.49 | 395.43 | -12.40 | $24,213 | $6,866 | 45 | 46 |
| SOUTHERN LIGHTING INC | 581.53 | 483.09 | -16.90 | $23,234 | $28,955 | 16 | 32 |
| METRO ELECTRIC | 1,235.85 | 846.95 | -31.50 | $20,736 | $17,379 | 12 | 22 |
| GRUPO INMOBILIARIO SUSTAIN | 1,735.92 | 1,592.14 | -8.30 | $19,941 | $81,268 | 2 | 5 |
| CAPITOL LIGHTING--E. HANOVER | 826.93 | 764.05 | -7.60 | $18,699 | $23,804 | 15 | 21 |
| NOVA LIGHTING | 724.44 | 553.30 | -23.60 | $17,934 | $7,123 | 11 | 27 |
| ELEMENTS AT HOME | 997.25 | 731.50 | -26.60 | $14,927 | $19,286 | 11 | 18 |
| LIGHTING WORLD DECORATOR | 619.14 | 516.33 | -16.60 | $14,257 | $37,312 | 24 | 24 |
| GRAHAMS LIGHTING INC FRANKLI | 877.29 | 685.93 | -21.80 | $13,503 | $12,756 | 8 | 15 |
| HYE LIGHTING CO INC | 2,558.56 | 804.46 | -68.60 | $11,624 | $25,971 | 9 | 13 |
| BLACK WHALE LIGHTING | 942.47 | 564.38 | -40.10 | $10,786 | $14,137 | 5 | 8 |
| CONNECTICUT LTG CENTER | 537.82 | 497.29 | -7.50 | $10,763 | $10,103 | 10 | 14 |
| THE LIGHT HOUSE | 673.82 | 627.30 | -6.90 | $9,432 | $9,907 | 7 | 10 |

### Q-69_results.md

# Q-69 Results — Kalco Lighting / Allegri Crystal (kal, org_id=146)
- **Query**: Q-69 — Order Timing Distribution
- **Period**: LTM (2025-06-17 to 2026-06-17)
- **Row count**: 0
- **Run date**: 2026-06-17


*(No data returned)*

### Q-ORG-VELOCITY_results.md

# Q-ORG-VELOCITY Results — Kalco Lighting / Allegri Crystal (kal, org_id=146)
- **Query**: Q-ORG-VELOCITY — Account Quarterly Velocity Trajectory
- **Period**: LTM (2025-06-17 to 2026-06-17)
- **Row count**: 15
- **Run date**: 2026-06-17


| customer_code | customer_name | accel_quarters | peak_quarter_revenue | max_qoq | trajectory |
| --- | --- | --- | --- | --- | --- |
| 0010558 | CLIVE DANIEL HOME | 2 | 258,073.75 | 596.80 | [{'quarter': '2025-07-01', 'revenue': 19501.0, 'qoq_pct': -22.9}, {'quarter': '2025-10-01', 'revenue': 11949.0, 'qoq_pct': -38.7}, {'quarter': '2026-01-01', 'revenue': 37039.3, 'qoq_pct': 210.0}, {'quarter': '2026-04-01', 'revenue': 258073.75, 'qoq_pct': 596.8}] |
| 0010336 | LIGHT LAB DESIGN | 2 | 135,692 | 4,527 | [{'quarter': '2025-07-01', 'revenue': 2932.6, 'qoq_pct': 372.4}, {'quarter': '2026-01-01', 'revenue': 135692.0, 'qoq_pct': 4527.0}, {'quarter': '2026-04-01', 'revenue': 36163.88, 'qoq_pct': -73.3}] |
| 0000967 | VALLEY LGT GALLERY | 3 | 83,208.90 | 331.30 | [{'quarter': '2025-07-01', 'revenue': 6491.5, 'qoq_pct': -52.7}, {'quarter': '2025-10-01', 'revenue': 11020.9, 'qoq_pct': 69.8}, {'quarter': '2026-01-01', 'revenue': 19290.5, 'qoq_pct': 75.0}, {'quarter': '2026-04-01', 'revenue': 83208.9, 'qoq_pct': 331.3}] |
| 0003476 | LUX LIGHTING LTD | 2 | 56,059.50 | 650.60 | [{'quarter': '2025-07-01', 'revenue': 56059.5, 'qoq_pct': 650.6}, {'quarter': '2025-10-01', 'revenue': 9403.2, 'qoq_pct': -83.2}, {'quarter': '2026-01-01', 'revenue': 1924.0, 'qoq_pct': -79.5}, {'quarter': '2026-04-01', 'revenue': 2832.0, 'qoq_pct': 47.2}] |
| 0005789 | DESIGNER LIGHTING & FAN/DECOR | 2 | 55,467.17 | 43 | [{'quarter': '2025-07-01', 'revenue': 32041.03, 'qoq_pct': 43.0}, {'quarter': '2025-10-01', 'revenue': 43716.3, 'qoq_pct': 36.4}, {'quarter': '2026-01-01', 'revenue': 55467.17, 'qoq_pct': 26.9}, {'quarter': '2026-04-01', 'revenue': 31917.99, 'qoq_pct': -42.5}] |
| 0003014 | Lighting Design Center | 2 | 48,568 | 693.40 | [{'quarter': '2025-07-01', 'revenue': 7618.0, 'qoq_pct': -67.1}, {'quarter': '2025-10-01', 'revenue': 4488.9, 'qoq_pct': -41.1}, {'quarter': '2026-01-01', 'revenue': 6121.5, 'qoq_pct': 36.4}, {'quarter': '2026-04-01', 'revenue': 48568.0, 'qoq_pct': 693.4}] |
| 0005299 | RBDELAA LIGHTING | 2 | 39,116.50 | 1,225.70 | [{'quarter': '2025-07-01', 'revenue': 7022.44, 'qoq_pct': 297.0}, {'quarter': '2025-10-01', 'revenue': 2950.64, 'qoq_pct': -58.0}, {'quarter': '2026-01-01', 'revenue': 39116.5, 'qoq_pct': 1225.7}] |
| 0004803 | BELAMI, INC / 1STOP LIGHTING | 2 | 37,731.84 | 252.60 | [{'quarter': '2025-07-01', 'revenue': 37731.84, 'qoq_pct': 182.2}, {'quarter': '2025-10-01', 'revenue': 12135.67, 'qoq_pct': -67.8}, {'quarter': '2026-01-01', 'revenue': 6660.41, 'qoq_pct': -45.1}, {'quarter': '2026-04-01', 'revenue': 23486.61, 'qoq_pct': 252.6}] |
| 0002825 | RAINBOW LIGHTING II LLC | 2 | 33,084.11 | 1,117.80 | [{'quarter': '2025-07-01', 'revenue': 33084.11, 'qoq_pct': 1117.8}, {'quarter': '2025-10-01', 'revenue': 16017.84, 'qoq_pct': -51.6}, {'quarter': '2026-01-01', 'revenue': 11512.3, 'qoq_pct': -28.1}, {'quarter': '2026-04-01', 'revenue': 24731.4, 'qoq_pct': 114.8}] |
| 0000525 | GARBE INDUSTRIES INC  TU | 2 | 29,724 | 199.50 | [{'quarter': '2025-07-01', 'revenue': 10740.0, 'qoq_pct': 87.0}, {'quarter': '2025-10-01', 'revenue': 9926.0, 'qoq_pct': -7.6}, {'quarter': '2026-01-01', 'revenue': 29724.0, 'qoq_pct': 199.5}, {'quarter': '2026-04-01', 'revenue': 2547.25, 'qoq_pct': -91.4}] |
| 0002661 | SUNBELT FANS & LTG LAUREL | 3 | 29,018.36 | 670.70 | [{'quarter': '2025-07-01', 'revenue': 2290.38, 'qoq_pct': 200.0}, {'quarter': '2025-10-01', 'revenue': 17652.42, 'qoq_pct': 670.7}, {'quarter': '2026-01-01', 'revenue': 29018.36, 'qoq_pct': 64.4}, {'quarter': '2026-04-01', 'revenue': 594.0, 'qoq_pct': -98.0}] |
| 0001015 | LIGHTING INC | 4 | 26,856.90 | 79.90 | [{'quarter': '2025-07-01', 'revenue': 11270.4, 'qoq_pct': 79.9}, {'quarter': '2025-10-01', 'revenue': 15760.0, 'qoq_pct': 39.8}, {'quarter': '2026-01-01', 'revenue': 20618.65, 'qoq_pct': 30.8}, {'quarter': '2026-04-01', 'revenue': 26856.9, 'qoq_pct': 30.3}] |
| 0002855 | BEAUTIFUL THINGS LIGHTING | 2 | 26,247.80 | 50.70 | [{'quarter': '2025-07-01', 'revenue': 26247.8, 'qoq_pct': 50.7}, {'quarter': '2025-10-01', 'revenue': 14872.99, 'qoq_pct': -43.3}, {'quarter': '2026-01-01', 'revenue': 22056.95, 'qoq_pct': 48.3}, {'quarter': '2026-04-01', 'revenue': 6971.15, 'qoq_pct': -68.4}] |
| 0001414 | HYE LIGHTING CO INC | 2 | 24,677.40 | 83.10 | [{'quarter': '2025-07-01', 'revenue': 15535.45, 'qoq_pct': 40.2}, {'quarter': '2025-10-01', 'revenue': 13474.7, 'qoq_pct': -13.3}, {'quarter': '2026-01-01', 'revenue': 24677.4, 'qoq_pct': 83.1}, {'quarter': '2026-04-01', 'revenue': 9359.85, 'qoq_pct': -62.1}] |
| 0010671 | BISONOFFICE LLC | 2 | 23,417.39 | 209.40 | [{'quarter': '2025-07-01', 'revenue': 12795.82, 'qoq_pct': 209.4}, {'quarter': '2025-10-01', 'revenue': 23417.39, 'qoq_pct': 83.0}, {'quarter': '2026-01-01', 'revenue': 6443.32, 'qoq_pct': -72.5}, {'quarter': '2026-04-01', 'revenue': 2539.0, 'qoq_pct': -60.6}] |
