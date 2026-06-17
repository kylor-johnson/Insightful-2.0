# Section 4 Context Bundle — Bulbrite (bri)
Run date: 2026-06-17

## Gate Flags

# Gate Flags — Bulbrite (bri, org_id=222)
- **Run date**: 2026-06-17
- **Report mode**: Mode 1: Standard Intelligence Report

## Primary Gates

| Flag | Value | Evidence |
| --- | --- | --- |
| HAS_CLICKY | False | has_clicky_portal=False |
| HAS_CART | True | recurring_services contains B2B Cart: True |
| HAS_PORTAL_ORDERS | True | portal_order_count=117227, portal_order_gmv=$18.8M |
| HAS_INVENTORY | True | inventory_count=896 |
| HAS_SALES_DATA | True | sales_data_count=45314 |
| HAS_SALES_SECTION | True | qualifying_reps=5 (threshold: >=5) |
| HAS_PEER_DATA | True | segment_peer_comparison row found, segment=Platform-Embedded |
| BENCHMARK_ELIGIBLE | True |  |
| BENCHMARK_CONFIDENCE | N/A |  |
| PEER_GROUP_LEVEL | N/A |  |
| PEER_GROUP_N | 0 |  |
| PEER_GROUP_ID_EFFECTIVE | N/A |  |
| CLICKY_PREFIX | N/A |  |

## Derived Gates

| Flag | Value | Evidence |
| --- | --- | --- |
| VM45_GATE_1 | PASS | erp_gmv=$18.8M > ecat_gmv=$3.5M: True |
| VM45_GATE_2 | PASS | ecat_gmv >= 5% of erp_gmv: True |
| VM45_RENDER | True | Both gates pass |
| QUALIFYING_REP_COUNT | 5 | 5 |
| MIXPANEL_USER_DATA_PRESENT | True | Q-01 Step 1 returned 107 rows |
| SHOWROOM_EXCLUSIONS | 0 | 0 accounts flagged |
| MIXPANEL_ORDER_TRACKING_GAP | False | Postgres LTM orders: 3132, Mixpanel total submit_order (Q-01): 435 |
| USER_GROUP_SPLIT_AVAILABLE | False | join_rate=97.2%, ambiguous_rate=1.0%, showroom_event_share=2.0% |
| USER_GROUP_JOIN_RATE | 97% | 104 of 107 Mixpanel users matched |
| USER_GROUP_SHOWROOM_EVENT_SHARE | 2% | showroom+admin share of matched events: 2.0% |
| ADMIN_REPS_IN_LEADERBOARD | False | 0 admin/showroom users in leaderboard |

## ERP Enrichment Gates

| Flag | Value | Evidence |
| --- | --- | --- |
| PORTAL_ORDERS_FRESH | True | days_since_last_erp_order=1 (threshold: <=60) |
| PORTAL_REP_DATA_PRESENT | False | distinct_rep_names=0 |
| PORTAL_CUSTOMER_DATA_PRESENT | True | distinct_bill_to_customers=1307 |
| INVENTORY_FRESH | True | inventories last_updated 0d ago (threshold: <=30d) |
| SALES_DATA_FRESH | False | sales_data not found in Q-08 data_versions |
| CUSTOMER_DATA_FRESH | True | customers last_updated 0d ago (threshold: <=30d) |
| HAS_COMMITMENT_DATA | False | commitment_reports_count=0 |
| HAS_NEW_ITEMS | True | new_item_count=179 |
| HAS_BUYER_DATA | False | distinct_buyers_6mo=0 |

## Confidence Tiers

| Flag | Value | Formula Inputs |
| --- | --- | --- |
| SECTION_CONFIDENCE_2 | STRONG | See Derived Gate 6 §2 formula |
| SECTION_CONFIDENCE_3 | FULL | See Derived Gate 6 §3 formula |
| SECTION_CONFIDENCE_4 | STRONG | See Derived Gate 6 §4 formula |
| SECTION_CONFIDENCE_5 | FULL | See Derived Gate 6 §5 formula |

## Org Identity

- **Client name**: Bulbrite
- **Shortname**: bri
- **Org ID**: 222
- **Bundle**: 5
- **Bundle label for report**: 5

## Validation Log

- (none)

## Section Confidence

# Section Confidence Tiers — Bulbrite (bri, org_id=222)
- **Run date**: 2026-06-17

## Input Flags

| Flag | Value |
| --- | --- |
| HAS_SALES_SECTION | True |
| MIXPANEL_USER_DATA_PRESENT | True |
| PORTAL_REP_DATA_PRESENT | False |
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
| §2 Sales Team | STRONG | See Derived Gate 6 §2 formula |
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

# Q-13 Results — Bulbrite (bri, org_id=222)
- **Query**: Q-13 — Customer Concentration Risk
- **Period**: LTM (2025-06-17 to 2026-06-17)
- **Row count**: 15
- **Run date**: 2026-06-17


| customer_num | bill_to_company_name | orders | gmv | pct_of_ecat_gmv |
| --- | --- | --- | --- | --- |
| 160655 | Parallax Industries Inc. dba Square Deal Shop | 48 | $602,055 | $17 |
| 025958 | BULBS.COM | 295 | $476,032 | $14 |
| 130075 | M & M LIGHTING-HOUSTON ** | 29 | $117,972 | $3 |
| 090395 | ILLUMINATIONS | 31 | $94,560 | $3 |
| 127320 | Lumber One Home Center - Little Rock Inc | 40 | $90,182 | $3 |
| 056100 | EXWAY ELECTRIC SUPPLY CO | 84 | $81,510 | $2 |
| 161950 | PINE TREE LIGHTING ** | 25 | $69,261 | $2 |
| 194927 | SOUTHERN LIGHTS, INC. ** | 40 | $62,498 | $2 |
| 163305 | PRECISION LIGHTING & TRANSFORMER, INC. (aka) PLT | 25 | $61,581 | $2 |
| 130645 | MADISON LIGHTING | 44 | $55,551 | $2 |
| 025160 | BRIGHT IDEAS | 38 | $55,484 | $2 |
| 085025 | HUNZICKER BROS** | 35 | $55,269 | $2 |
| 073075 | GRAHAMS LIGHTING | 16 | $50,169 | $1 |
| 073090 | GRAND BRASS LAMP PARTS INC | 45 | $48,003 | $1 |
| 121155 | KLS LLC dba SPECTRUM LIGHTING ** | 41 | $47,629 | $1 |

### Q-16_results.md

# Q-16 Results — Bulbrite (bri, org_id=222)
- **Query**: Q-16 — ERP Total Business Visibility
- **Period**: LTM (2025-06-17 to 2026-06-17)
- **Row count**: 13
- **Run date**: 2026-06-17


| month | total_erp_orders | unique_accounts | total_erp_gmv | ecat_originated_orders | ecat_originated_gmv | market_orders |
| --- | --- | --- | --- | --- | --- | --- |
| 2026-6-1 | 3,835 | 352 | $803,265 | 0 | $0 | 0 |
| 2026-5-1 | 9,043 | 522 | $1.6M | 0 | $0 | 0 |
| 2026-4-1 | 10,457 | 528 | $1.7M | 0 | $0 | 0 |
| 2026-3-1 | 10,537 | 553 | $1.5M | 0 | $0 | 0 |
| 2026-2-1 | 9,093 | 518 | $1.5M | 0 | $0 | 0 |
| 2026-1-1 | 9,346 | 510 | $1.5M | 0 | $0 | 0 |
| 2025-12-1 | 8,386 | 522 | $1.4M | 0 | $0 | 0 |
| 2025-11-1 | 9,831 | 537 | $1.4M | 0 | $0 | 0 |
| 2025-10-1 | 10,243 | 556 | $1.8M | 0 | $0 | 0 |
| 2025-9-1 | 10,558 | 588 | $1.9M | 0 | $0 | 0 |
| 2025-8-1 | 10,196 | 551 | $1.6M | 0 | $0 | 0 |
| 2025-7-1 | 10,792 | 570 | $1.5M | 0 | $0 | 0 |
| 2025-6-1 | 4,910 | 346 | $726,285 | 0 | $0 | 0 |

### Q-18_partA_results.md

# Q-18-A Results — Bulbrite (bri, org_id=222)
- **Query**: Q-18-A — eCat Order Velocity — Part A
- **Period**: LTM (2025-06-17 to 2026-06-17)
- **Row count**: 13
- **Run date**: 2026-06-17


| month | total_ecat_orders | ipad_orders | ecat_online_orders | ecat_gmv | ecat_aov |
| --- | --- | --- | --- | --- | --- |
| 2026-6-1 | 137 | 9 | 128 | $145,296 | $1,061 |
| 2026-5-1 | 261 | 30 | 231 | $264,115 | $1,012 |
| 2026-4-1 | 274 | 31 | 243 | $273,688 | $999 |
| 2026-3-1 | 248 | 19 | 229 | $296,132 | $1,194 |
| 2026-2-1 | 212 | 14 | 198 | $224,359 | $1,058 |
| 2026-1-1 | 239 | 21 | 218 | $341,280 | $1,428 |
| 2025-12-1 | 241 | 18 | 223 | $269,574 | $1,119 |
| 2025-11-1 | 252 | 21 | 231 | $257,814 | $1,023 |
| 2025-10-1 | 318 | 29 | 289 | $309,720 | $974 |
| 2025-9-1 | 263 | 25 | 238 | $374,422 | $1,424 |
| 2025-8-1 | 281 | 31 | 250 | $332,111 | $1,182 |
| 2025-7-1 | 279 | 20 | 259 | $284,508 | $1,020 |
| 2025-6-1 | 127 | 12 | 115 | $126,236 | $994 |

### Q-18_partB_results.md

# Q-18-B Results — Bulbrite (bri, org_id=222)
- **Query**: Q-18-B — eCat Order Velocity — Part B (ERP)
- **Period**: LTM (2025-06-17 to 2026-06-17)
- **Row count**: 13
- **Run date**: 2026-06-17


| month | total_erp_orders | total_erp_gmv |
| --- | --- | --- |
| 2026-6-1 | 3,835 | $803,265 |
| 2026-5-1 | 9,043 | $1.6M |
| 2026-4-1 | 10,457 | $1.7M |
| 2026-3-1 | 10,537 | $1.5M |
| 2026-2-1 | 9,093 | $1.5M |
| 2026-1-1 | 9,346 | $1.5M |
| 2025-12-1 | 8,386 | $1.4M |
| 2025-11-1 | 9,831 | $1.4M |
| 2025-10-1 | 10,243 | $1.8M |
| 2025-9-1 | 10,558 | $1.9M |
| 2025-8-1 | 10,196 | $1.6M |
| 2025-7-1 | 10,792 | $1.5M |
| 2025-6-1 | 4,910 | $726,285 |

### Q-18_results.md

(not present — file does not exist or is empty)

### Q-19_results.md

(not present — file does not exist or is empty)

### Q-20_results.md

# Q-20 Results — Bulbrite (bri, org_id=222)
- **Query**: Q-20 — eCat AOV Analysis
- **Period**: LTM (2025-06-17 to 2026-06-17)
- **Row count**: 4
- **Run date**: 2026-06-17


| dimension | order_count | avg_order_value | total_ecat_gmv |
| --- | --- | --- | --- |
| Quote Orders | 5 | $398 | $1,988 |
| All eCat Orders | 3,132 | $1,117 | $3.5M |
| eCat Online Orders | 2,852 | $1,058 | $3.0M |
| iPad Orders | 280 | $1,718 | $480,949 |

### Q-21_results.md

# Q-21 Results — Bulbrite (bri, org_id=222)
- **Query**: Q-21 — eCat Order Type & Workflow Analysis
- **Period**: LTM (2025-06-17 to 2026-06-17)
- **Row count**: 2
- **Run date**: 2026-06-17


| order_type | orders | pct | gmv | avg_value |
| --- | --- | --- | --- | --- |
| Confirmed | 3,127 | 99.80 | $3.5M | 1,118.41 |
| Quote | 5 | 0.20 | $1,988 | 397.57 |

### Q-41_results.md

# Q-41 Results — Bulbrite (bri, org_id=222)
- **Query**: Q-41 — First-Time eCat Orderers — By Channel
- **Period**: LTM (2025-06-17 to 2026-06-17)
- **Row count**: 27
- **Run date**: 2026-06-17


| month | acquisition_channel | first_time_ecat_buyers |
| --- | --- | --- |
| 2025-03-01 | Rep-Acquired (iPad) | 1 |
| 2025-03-01 | eCat Online-Acquired (self-serve) | 7 |
| 2025-04-01 | Rep-Acquired (iPad) | 1 |
| 2025-04-01 | eCat Online-Acquired (self-serve) | 12 |
| 2025-05-01 | eCat Online-Acquired (self-serve) | 11 |
| 2025-06-01 | eCat Online-Acquired (self-serve) | 7 |
| 2025-07-01 | eCat Online-Acquired (self-serve) | 7 |
| 2025-08-01 | Rep-Acquired (iPad) | 5 |
| 2025-08-01 | eCat Online-Acquired (self-serve) | 8 |
| 2025-09-01 | Rep-Acquired (iPad) | 3 |
| 2025-09-01 | eCat Online-Acquired (self-serve) | 9 |
| 2025-10-01 | Rep-Acquired (iPad) | 2 |
| 2025-10-01 | eCat Online-Acquired (self-serve) | 7 |
| 2025-11-01 | Rep-Acquired (iPad) | 1 |
| 2025-11-01 | eCat Online-Acquired (self-serve) | 4 |
| 2025-12-01 | Rep-Acquired (iPad) | 1 |
| 2025-12-01 | eCat Online-Acquired (self-serve) | 7 |
| 2026-01-01 | Rep-Acquired (iPad) | 2 |
| 2026-01-01 | eCat Online-Acquired (self-serve) | 9 |
| 2026-02-01 | Rep-Acquired (iPad) | 2 |
| 2026-02-01 | eCat Online-Acquired (self-serve) | 5 |
| 2026-03-01 | eCat Online-Acquired (self-serve) | 3 |
| 2026-04-01 | Rep-Acquired (iPad) | 1 |
| 2026-04-01 | eCat Online-Acquired (self-serve) | 5 |
| 2026-05-01 | Rep-Acquired (iPad) | 1 |
| 2026-05-01 | eCat Online-Acquired (self-serve) | 6 |
| 2026-06-01 | eCat Online-Acquired (self-serve) | 5 |

### Q-45_results.md

# Q-45 Results — Bulbrite (bri, org_id=222)
- **Query**: Q-45 — eCat Capture Rate vs. Total Business
- **Period**: LTM (2025-06-17 to 2026-06-17)
- **Row count**: 1
- **Run date**: 2026-06-17


| ecat_order_count | erp_order_count | ecat_order_capture_pct | ecat_gmv | erp_gmv | ecat_gmv_capture_pct | ecat_posture |
| --- | --- | --- | --- | --- | --- | --- |
| 3,132 | 117,227 | 2.70 | $3.5M | $18.8M | 18.60 | Partial capture; eCat is growing |

### Q-52_results.md

# Q-52 Results — Bulbrite (bri, org_id=222)
- **Query**: Q-52 — Customer-Level eCat Penetration
- **Period**: LTM (2025-06-17 to 2026-06-17)
- **Row count**: 30
- **Run date**: 2026-06-17


| customer_code | customer_name | state | erp_orders | erp_gmv | ecat_orders | ecat_gmv | ecat_penetration_pct |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 083172 | THE HOME DEPOT | — | 15,063 | $573,354 | 0 | $0 | 0 |
| 090043 | IBS Lighting | — | 75 | $475,133 | 0 | $0 | 0 |
| 161335 | PDI- PLUMBING DISTRIBUTORS INC. (PDI) *** | — | 163 | $474,138 | 0 | $0 | 0 |
| 160655 | Parallax Industries Inc. dba Square Deal Shop | — | 65 | $467,595 | 48 | $602,055 | 128.80 |
| 025958 | BULBS.COM | — | 306 | $466,223 | 295 | $476,032 | 102.10 |
| 163134 | WILLIAMS-SONOMA INC (PB-DS) | — | 13,208 | $387,069 | 0 | $0 | 0 |
| 128413 | LONESTAR ELECTRIC - AUSTIN, Houston | — | 206 | $384,582 | 0 | $0 | 0 |
| 163305 | PRECISION LIGHTING & TRANSFORMER, INC. (aka) PLT | — | 116 | $359,848 | 25 | $61,581 | 17.10 |
| 038017 | WAYFAIR, LLC -CASTLEGATE | — | 14,483 | $358,953 | 0 | $0 | 0 |
| 125240 | LIGHTING DESIGN LLC | — | 91 | $349,365 | 0 | $0 | 0 |
| 163136 | WILLIAMS-SONOMA INC  (WE-DS) | — | 16,995 | $332,320 | 0 | $0 | 0 |
| 128745 | LUMENS LIGHT & LIVING *** | — | 9,519 | $316,104 | 0 | $0 | 0 |
| 080488 | HANSEN LIGHTING INC. | — | 64 | $268,788 | 0 | $0 | 0 |
| 030398 | CFA TRADING | — | 59 | $247,146 | 1 | $4,190 | 1.70 |
| 080488 | NOVA LIGHTING INC. | — | 41 | $227,553 | 0 | $0 | 0 |
| 025720 | BUILD.COM | — | 4,345 | $201,433 | 0 | $0 | 0 |
| 062374 | Winsupply C Houston Co. | — | 14 | $201,123 | 0 | $0 | 0 |
| 128610 | LOWES COMPANY, INC. | — | 4,825 | $198,195 | 0 | $0 | 0 |
| 038019 | WAYFAIR, LLC *** | — | 6,113 | $186,249 | 0 | $0 | 0 |
| 182800 | REAL LIGHTING INC. | — | 270 | $184,511 | 0 | $0 | 0 |
| 161335 | PDI- PLUMBING DISTRIBUTORS INC. (PDI) | — | 59 | $171,017 | 0 | $0 | 0 |
| 070565 | GADSDEN LIGHTING SHOWROOM INC | — | 43 | $169,727 | 0 | $0 | 0 |
| 074020 | GREER LIGHTING CENTER, LLC | — | 28 | $157,495 | 0 | $0 | 0 |
| 192650 | SHADES OF LIGHT | — | 44 | $152,930 | 0 | $0 | 0 |
| 060501 | LIGHTING FIRST | — | 182 | $148,621 | 0 | $0 | 0 |
| 220210 | SERVICE LIGHTING (MN) *** | — | 173 | $138,396 | 0 | $0 | 0 |
| 127927 | LITECRAFT LIGHTING INC | — | 42 | $135,525 | 0 | $0 | 0 |
| 031105 | CAPITOL LIGHTING - FL location *** | — | 136 | $134,537 | 0 | $0 | 0 |
| 031099 | CAPITOL LIGHTING - NJ location | — | 235 | $129,717 | 0 | $0 | 0 |
| 163823 | PROGRESSIVE LIGHTING INC dba LEE LIGHTING(TX) | — | 43 | $127,164 | 0 | $0 | 0 |

### Q-55_results.md

# Q-55 Results — Bulbrite (bri, org_id=222)
- **Query**: Q-55 — Category-Level Competitive Displacement
- **Period**: LTM (2025-06-17 to 2026-06-17)
- **Row count**: 15
- **Run date**: 2026-06-17


| category | prior_total_gmv | current_total_gmv | total_growth_pct | prior_ecat_gmv | current_ecat_gmv | current_ecat_share_pct | prior_ecat_share_pct | ecat_share_change_ppts |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| CAT10 | $553,024 | $607,956 | 9.90 | $0 | $0 | 0 | 0 | 0 |
| CAT12 | $486,158 | $579,632 | 19.20 | $0 | $0 | 0 | 0 | 0 |
| FLUSH | $516,391 | $520,579 | 0.80 | $0 | $0 | 0 | 0 | 0 |
| Uncategorized | $564,012 | $500,828 | -11.20 | $0 | $0 | 0 | 0 | 0 |
| CAT11 | $311,161 | $329,524 | 5.90 | $0 | $0 | 0 | 0 | 0 |
| MINI | $295,344 | $299,028 | 1.20 | $0 | $0 | 0 | 0 | 0 |
| CAT1 | $189,641 | $243,250 | 28.30 | $0 | $0 | 0 | 0 | 0 |
| CAT14 | $213,521 | $220,786 | 3.40 | $0 | $0 | 0 | 0 | 0 |
| CAT15 | $216,053 | $211,816 | -2 | $0 | $0 | 0 | 0 | 0 |
| CAT9 | $238,897 | $185,448 | -22.40 | $0 | $0 | 0 | 0 | 0 |
| CAT8 | $118,565 | $126,895 | 7 | $0 | $0 | 0 | 0 | 0 |
| OTHER | $75,169 | $105,510 | 40.40 | $0 | $0 | 0 | 0 | 0 |
| PAR | $81,239 | $84,260 | 3.70 | $0 | $0 | 0 | 0 | 0 |
| CAT2 | $97,459 | $65,493 | -32.80 | $0 | $0 | 0 | 0 | 0 |
| CAT5 | $95,966 | $60,190 | -37.30 | $0 | $0 | 0 | 0 | 0 |

### Q-56_results.md

(not present — file does not exist or is empty)

### Q-58_results.md

(not present — file does not exist or is empty)

### Q-58b_results.md

(not present — file does not exist or is empty)

### Q-60_results.md

# Q-60 Results — Bulbrite (bri, org_id=222)
- **Query**: Q-60 — Price Erosion / Trade-Down Detection
- **Period**: LTM (2025-06-17 to 2026-06-17)
- **Row count**: 20
- **Run date**: 2026-06-17


| customer_bill_to_name | prior_avg_price | current_avg_price | price_change_pct | current_quarter_gmv | prior_quarter_gmv | current_orders | current_line_items |
| --- | --- | --- | --- | --- | --- | --- | --- |
| PDI- PLUMBING DISTRIBUTORS INC. (PDI) | 12.12 | 7.16 | -40.90 | $156,141 | $134,129 | 54 | 282 |
| LIGHTING DESIGN LLC | 8.95 | 4.61 | -48.50 | $114,978 | $99,263 | 31 | 188 |
| IBS Lighting | 8.86 | 6.05 | -31.80 | $112,581 | $129,272 | 26 | 43 |
| LONESTAR ELECTRIC - AUSTIN, Houston | 4.07 | 3.41 | -16.10 | $86,884 | $90,822 | 53 | 112 |
| WILLIAMS-SONOMA INC  (WE-DS) | 9.70 | 9.05 | -6.70 | $82,080 | $72,089 | 4,275 | 4,405 |
| WILLIAMS-SONOMA INC (PB-DS) | 17.29 | 16.03 | -7.30 | $73,299 | $95,417 | 2,664 | 2,812 |
| SHADES OF LIGHT | 8.17 | 6.60 | -19.20 | $68,658 | $40,762 | 14 | 55 |
| Winsupply C Houston Co. | 16.90 | 9.89 | -41.50 | $62,636 | $54,450 | 6 | 7 |
| LOWES COMPANY, INC. | 21.05 | 20.14 | -4.30 | $57,429 | $65,223 | 1,314 | 1,445 |
| IMAGINE MORE SERVICE CORP | 3.89 | 3.53 | -9.20 | $42,672 | $10,690 | 18 | 261 |
| GADSDEN LIGHTING SHOWROOM INC | 5.37 | 5.03 | -6.40 | $36,734 | $37,777 | 9 | 41 |
| PROJECT LIGHTING CO INC/CED | 10.23 | 9.14 | -10.60 | $34,318 | $40,093 | 5 | 34 |
| GREER LIGHTING CENTER, LLC | 10.74 | 6.15 | -42.70 | $33,602 | $33,046 | 6 | 44 |
| EXWAY ELECTRIC SUPPLY CO | 5.42 | 5.14 | -5.20 | $29,598 | $28,950 | 32 | 219 |
| THREE JORDANS INC dba FORT WORTH LIGHTING | 7.01 | 6.54 | -6.80 | $29,105 | $31,385 | 11 | 98 |
| ILLUMINATIONS | 14.92 | 7.04 | -52.80 | $25,977 | $23,258 | 8 | 46 |
| PDI- (TN) PLUMBING DISTRIBUTORS INC. (PDI) | 4.62 | 4.28 | -7.40 | $23,344 | $11,728 | 17 | 83 |
| CAPITOL LIGHTING - FL location | 7.46 | 6.24 | -16.30 | $23,310 | $27,377 | 53 | 203 |
| Lumber One Home Center - Little Rock Inc | 3.79 | 3.35 | -11.70 | $21,973 | $22,356 | 16 | 16 |
| AMERICAN LIGHTING INC | 4.50 | 3.63 | -19.30 | $20,827 | $11,870 | 10 | 37 |

### Q-69_results.md

# Q-69 Results — Bulbrite (bri, org_id=222)
- **Query**: Q-69 — Order Timing Distribution
- **Period**: LTM (2025-06-17 to 2026-06-17)
- **Row count**: 0
- **Run date**: 2026-06-17


*(No data returned)*

### Q-ORG-VELOCITY_results.md

# Q-ORG-VELOCITY Results — Bulbrite (bri, org_id=222)
- **Query**: Q-ORG-VELOCITY — Account Quarterly Velocity Trajectory
- **Period**: LTM (2025-06-17 to 2026-06-17)
- **Row count**: 15
- **Run date**: 2026-06-17


| customer_code | customer_name | accel_quarters | peak_quarter_revenue | max_qoq | trajectory |
| --- | --- | --- | --- | --- | --- |
| 031099 | CAPITOL LIGHTING - NJ location | 2 | 81,899.69 | 228.60 | [{'quarter': '2025-07-01', 'revenue': 81899.69, 'qoq_pct': 228.6}, {'quarter': '2025-10-01', 'revenue': 11290.55, 'qoq_pct': -86.2}, {'quarter': '2026-01-01', 'revenue': 17176.05, 'qoq_pct': 52.1}, {'quarter': '2026-04-01', 'revenue': 16457.56, 'qoq_pct': -4.2}] |
| 128610 | LOWES COMPANY, INC. | 2 | 68,616.22 | 72 | [{'quarter': '2025-07-01', 'revenue': 29326.09, 'qoq_pct': -33.0}, {'quarter': '2025-10-01', 'revenue': 50446.2, 'qoq_pct': 72.0}, {'quarter': '2026-01-01', 'revenue': 68616.22, 'qoq_pct': 36.0}, {'quarter': '2026-04-01', 'revenue': 45101.4, 'qoq_pct': -34.3}] |
| 192650 | SHADES OF LIGHT | 3 | 65,470.57 | 133.70 | [{'quarter': '2025-07-01', 'revenue': 9623.15, 'qoq_pct': -86.8}, {'quarter': '2025-10-01', 'revenue': 22485.63, 'qoq_pct': 133.7}, {'quarter': '2026-01-01', 'revenue': 35792.95, 'qoq_pct': 59.2}, {'quarter': '2026-04-01', 'revenue': 65470.57, 'qoq_pct': 82.9}] |
| 074020 | GREER LIGHTING CENTER, LLC | 2 | 59,214.23 | 41.40 | [{'quarter': '2025-07-01', 'revenue': 59214.23, 'qoq_pct': 40.4}, {'quarter': '2025-10-01', 'revenue': 35919.2, 'qoq_pct': -39.3}, {'quarter': '2026-01-01', 'revenue': 23831.44, 'qoq_pct': -33.7}, {'quarter': '2026-04-01', 'revenue': 33702.94, 'qoq_pct': 41.4}] |
| 163845 | PROJECT LIGHTING CO INC/CED *** | 2 | 45,281.66 | 164.20 | [{'quarter': '2025-07-01', 'revenue': 29977.37, 'qoq_pct': 39.0}, {'quarter': '2025-10-01', 'revenue': 17140.29, 'qoq_pct': -42.8}, {'quarter': '2026-01-01', 'revenue': 45281.66, 'qoq_pct': 164.2}, {'quarter': '2026-04-01', 'revenue': 29665.35, 'qoq_pct': -34.5}] |
| 101255 | JAMES & COMPANY LIGHTING | 2 | 38,048.10 | 72.40 | [{'quarter': '2025-07-01', 'revenue': 38048.1, 'qoq_pct': 72.4}, {'quarter': '2025-10-01', 'revenue': 13057.17, 'qoq_pct': -65.7}, {'quarter': '2026-01-01', 'revenue': 2147.06, 'qoq_pct': -83.6}, {'quarter': '2026-04-01', 'revenue': 3394.05, 'qoq_pct': 58.1}] |
| 201735 | THREE JORDANS INC dba FORT WORTH LIGHTING | 2 | 36,004.22 | 32.70 | [{'quarter': '2025-07-01', 'revenue': 36004.22, 'qoq_pct': 32.2}, {'quarter': '2025-10-01', 'revenue': 23879.76, 'qoq_pct': -33.7}, {'quarter': '2026-01-01', 'revenue': 31677.53, 'qoq_pct': 32.7}, {'quarter': '2026-04-01', 'revenue': 27563.86, 'qoq_pct': -13.0}] |
| 043724 | DIVISION CONSTRUCTION SUPPLY | 2 | 32,473.12 | 6,587.80 | [{'quarter': '2025-07-01', 'revenue': 5552.14, 'qoq_pct': 804.0}, {'quarter': '2025-10-01', 'revenue': 485.56, 'qoq_pct': -91.3}, {'quarter': '2026-01-01', 'revenue': 32473.12, 'qoq_pct': 6587.8}, {'quarter': '2026-04-01', 'revenue': 428.93, 'qoq_pct': -98.7}] |
| 201500 | TEXAS BRIGHT IDEAS INC | 2 | 27,082.95 | 5,476.30 | [{'quarter': '2025-07-01', 'revenue': 21661.71, 'qoq_pct': 5476.3}, {'quarter': '2025-10-01', 'revenue': 15116.65, 'qoq_pct': -30.2}, {'quarter': '2026-01-01', 'revenue': 27082.95, 'qoq_pct': 79.2}, {'quarter': '2026-04-01', 'revenue': 5689.26, 'qoq_pct': -79.0}] |
| 063455 | STEWART LIGHTING | 2 | 25,398.30 | 235.40 | [{'quarter': '2025-07-01', 'revenue': 4966.67, 'qoq_pct': -50.2}, {'quarter': '2025-10-01', 'revenue': 7571.77, 'qoq_pct': 52.5}, {'quarter': '2026-01-01', 'revenue': 25398.3, 'qoq_pct': 235.4}, {'quarter': '2026-04-01', 'revenue': 3062.48, 'qoq_pct': -87.9}] |
| 143305 | IMAGINE MORE SERVICE CORP | 2 | 24,992.99 | 55.80 | [{'quarter': '2025-07-01', 'revenue': 12769.02, 'qoq_pct': -23.9}, {'quarter': '2025-10-01', 'revenue': 11256.84, 'qoq_pct': -11.8}, {'quarter': '2026-01-01', 'revenue': 17541.76, 'qoq_pct': 55.8}, {'quarter': '2026-04-01', 'revenue': 24992.99, 'qoq_pct': 42.5}] |
| 034350 | Labtrb, Inc dba CITY LIGHTS | 2 | 23,829.14 | 150.10 | [{'quarter': '2025-07-01', 'revenue': 9526.5, 'qoq_pct': 113.1}, {'quarter': '2025-10-01', 'revenue': 23829.14, 'qoq_pct': 150.1}, {'quarter': '2026-01-01', 'revenue': 20138.41, 'qoq_pct': -15.5}, {'quarter': '2026-04-01', 'revenue': 10134.11, 'qoq_pct': -49.7}] |
| 025160 | BRIGHT IDEAS | 2 | 20,053.55 | 32.90 | [{'quarter': '2025-07-01', 'revenue': 15158.08, 'qoq_pct': 20.6}, {'quarter': '2025-10-01', 'revenue': 20053.55, 'qoq_pct': 32.3}, {'quarter': '2026-01-01', 'revenue': 9603.12, 'qoq_pct': -52.1}, {'quarter': '2026-04-01', 'revenue': 12759.33, 'qoq_pct': 32.9}] |
| 013957 | AMERICAN LIGHTING INC | 2 | 19,761.70 | 40.90 | [{'quarter': '2025-07-01', 'revenue': 14022.44, 'qoq_pct': -41.6}, {'quarter': '2025-10-01', 'revenue': 19761.7, 'qoq_pct': 40.9}, {'quarter': '2026-01-01', 'revenue': 14656.42, 'qoq_pct': -25.8}, {'quarter': '2026-04-01', 'revenue': 19592.06, 'qoq_pct': 33.7}] |
| 032191 | CED - National Accounts | 3 | 19,621.19 | 320.90 | [{'quarter': '2025-07-01', 'revenue': 2172.84, 'qoq_pct': 57.4}, {'quarter': '2025-10-01', 'revenue': 9145.81, 'qoq_pct': 320.9}, {'quarter': '2026-01-01', 'revenue': 19621.19, 'qoq_pct': 114.5}, {'quarter': '2026-04-01', 'revenue': 2530.01, 'qoq_pct': -87.1}] |
