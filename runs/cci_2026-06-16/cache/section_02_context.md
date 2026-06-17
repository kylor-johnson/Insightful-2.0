# Section 2 Context Bundle — Currey & Company (cci)
Run date: 2026-06-16

## Gate Flags

# Gate Flags — Currey & Company (cci, org_id=161)
- **Run date**: 2026-06-16
- **Report mode**: Mode 1: Standard Intelligence Report

## Primary Gates

| Flag | Value | Evidence |
| --- | --- | --- |
| HAS_CLICKY | False | has_clicky_portal=False |
| HAS_CART | False | recurring_services contains B2B Cart: False; server_order_count=0 — overridden to false |
| HAS_PORTAL_ORDERS | True | portal_order_count=57723, portal_order_gmv=$87.8M |
| HAS_INVENTORY | True | inventory_count=3441 |
| HAS_SALES_DATA | True | sales_data_count=110629 |
| HAS_SALES_SECTION | True | qualifying_reps=37 (threshold: >=5) |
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
| VM45_GATE_1 | PASS | erp_gmv=$87.8M > ecat_gmv=$8.6M: True |
| VM45_GATE_2 | PASS | ecat_gmv >= 5% of erp_gmv: True |
| VM45_RENDER | True | Both gates pass |
| QUALIFYING_REP_COUNT | 37 | 37 |
| MIXPANEL_USER_DATA_PRESENT | True | Q-01 Step 1 returned 76 rows |
| SHOWROOM_EXCLUSIONS | 3 | 3 accounts flagged |
| MIXPANEL_ORDER_TRACKING_GAP | False | Postgres LTM orders: 3982, Mixpanel total submit_order (Q-01): 6587 |
| USER_GROUP_SPLIT_AVAILABLE | False | join_rate=97.4%, ambiguous_rate=0.0%, showroom_event_share=8.5% |
| USER_GROUP_JOIN_RATE | 97% | 74 of 76 Mixpanel users matched |
| USER_GROUP_SHOWROOM_EVENT_SHARE | 9% | showroom+admin share of matched events: 8.5% |
| ADMIN_REPS_IN_LEADERBOARD | True | 4 admin/showroom users in leaderboard: Atlanta Showroom, CC Dallas Showroom, Highpoint Showroom, Allan Otto |

## ERP Enrichment Gates

| Flag | Value | Evidence |
| --- | --- | --- |
| PORTAL_ORDERS_FRESH | True | days_since_last_erp_order=2 (threshold: <=60) |
| PORTAL_REP_DATA_PRESENT | True | distinct_rep_names=53 |
| PORTAL_CUSTOMER_DATA_PRESENT | True | distinct_bill_to_customers=7905 |
| INVENTORY_FRESH | True | inventories last_updated 0d ago (threshold: <=30d) |
| SALES_DATA_FRESH | False | sales_data not found in Q-08 data_versions |
| CUSTOMER_DATA_FRESH | True | customers last_updated 0d ago (threshold: <=30d) |
| HAS_COMMITMENT_DATA | False | commitment_reports_count=0 |
| HAS_NEW_ITEMS | True | new_item_count=369 |
| HAS_BUYER_DATA | True | distinct_buyers_6mo=3187 |

## Confidence Tiers

| Flag | Value | Formula Inputs |
| --- | --- | --- |
| SECTION_CONFIDENCE_2 | FULL | See Derived Gate 6 §2 formula |
| SECTION_CONFIDENCE_3 | FULL | See Derived Gate 6 §3 formula |
| SECTION_CONFIDENCE_4 | STRONG | See Derived Gate 6 §4 formula |
| SECTION_CONFIDENCE_5 | FULL | See Derived Gate 6 §5 formula |

## Org Identity

- **Client name**: Currey & Company
- **Shortname**: cci
- **Org ID**: 161
- **Bundle**: 5
- **Bundle label for report**: 5

## Validation Log

- (none)

## Section Confidence

# Section Confidence Tiers — Currey & Company (cci, org_id=161)
- **Run date**: 2026-06-16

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

## Section Guide — section_02_accounts.md

# Section Guide: Account Intelligence
> **v3.0** — signal-first architecture. The core value section.

## Section Identity

- **id**: `accounts`
- **title**: Account Intelligence
- **section number**: 2
- **include when**: `signal_rank.md` shows ≥ 1 P0/P1 signal with `Section Home = Account Intelligence` OR its alternate include gates pass (activation funnel data exists with sufficient account count)
- **skip when**: 0 P0/P1 account-level signals fired AND alternate gates fail (fall back to Mode 2/3)

## Query Inputs

Read these cache files:

- `cache/signal_rank.md` — ranked signal manifest
- `cache/top_accounts.md` — top 10 accounts by signal density (produced by signal detection pass)
- `cache/Q-12_results.md` — Customer activation & network health
- `cache/Q-14_results.md` — Reorder velocity & early warning
- `cache/Q-14b_results.md` — Account velocity deceleration detection (**MANDATORY when gate met**: if `HAS_PORTAL_ORDERS = true` AND data rows exist, subsection 8b MUST render)
- `cache/Q-17_results.md` — Dormant high-value accounts
- `cache/Q-40_results.md` — Geographic distribution
- `cache/Q-41_results.md` — New eCat buyer acquisition
- `cache/Q-52_results.md` — eCat penetration of total business by customer (**MANDATORY when gate met**: if `PORTAL_CUSTOMER_DATA_PRESENT = true` AND data rows exist, subsection 3b MUST render)
- `cache/Q-53_results.md` — Unactivated high-value accounts
- `cache/Q-54_results.md` — Geographic total-business enrichment
- `cache/Q-57_results.md` — Cross-sell whitespace by category (**MANDATORY when gate met**: if `HAS_PORTAL_ORDERS = true` AND `PORTAL_CUSTOMER_DATA_PRESENT = true` AND data rows exist, subsection 9 MUST render)
- `cache/Q-66_results.md` — Buyer-within-account intelligence (conditional: render subsection 10 if `HAS_PORTAL_ORDERS = true` AND `HAS_BUYER_DATA = true` AND data rows exist)
- `cache/Q-67_results.md` — Geographic revenue displacement (**MANDATORY when gate met**: if `HAS_PORTAL_ORDERS = true` AND `PORTAL_CUSTOMER_DATA_PRESENT = true` AND data rows exist, subsection 11 MUST render)
- `cache/Q-68_results.md` — Spending Contraction Detection (**MANDATORY when gate met**: if `HAS_PORTAL_ORDERS = true` AND `PORTAL_CUSTOMER_DATA_PRESENT = true` AND data rows exist, subsection 12 MUST render)
- `cache/Q-ORG-DECAY_results.md` — Customer & item-level reorder decay
- `cache/Q-ORG-CONTRACTION_results.md` — Spending contraction & competitive displacement
- `cache/Q-ORG-VELOCITY_results.md` — Account acceleration detection
- `cache/Q-ORG-NBP_results.md` — Companion product opportunities (customers who buy X also buy Y)
- `cache/Q-ORG-STOCKOUT_results.md` — Stock-out cross-referenced with customer impact
- `cache/gate_flags.md` — data availability gates
- `cache/section_confidence.md` — for `SECTION_CONFIDENCE_2` tier

## PRE-BUILD GATE CHECK — Complete Before Writing Any HTML

**Before generating any HTML**, read `gate_flags.md` and check each cache file below. Record which MANDATORY subsections will render. Skipping a MANDATORY subsection when its gate is met = defective fragment.

| Cache File | Gate Condition | If gate met + data rows exist → | Subsection |
|---|---|---|---|
| `Q-52_results.md` | `PORTAL_CUSTOMER_DATA_PRESENT = true` | **MUST render** | 3b (eCat Penetration) |
| `Q-14b_results.md` | `HAS_PORTAL_ORDERS = true` | **MUST render** | 8b (Deceleration Alert) |
| `Q-57_results.md` | `HAS_PORTAL_ORDERS = true` + `PORTAL_CUSTOMER_DATA_PRESENT = true` | **MUST render** | 9 (Cross-Sell Whitespace) |
| `Q-67_results.md` | `HAS_PORTAL_ORDERS = true` + `PORTAL_CUSTOMER_DATA_PRESENT = true` | **MUST render** | 11 (Geographic Trends) |
| `Q-68_results.md` | `HAS_PORTAL_ORDERS = true` + `PORTAL_CUSTOMER_DATA_PRESENT = true` | **MUST render** | 12 (Spending Contraction) |

**Write down your list of MANDATORY subsections that will render before proceeding.** Use this list as a checklist while building.

## CRITICAL REQUIREMENTS

These rules are non-negotiable. Failing ANY of them produces a defective fragment:

1. **MANDATORY SUBSECTIONS**: Every row in the Pre-Build Gate Check table above where the gate is met AND the cache file has data rows MUST produce a rendered subsection. If you skip one, the fragment is defective.
2. **CONFIDENCE HEADER**: Every §2 fragment MUST contain a confidence header **at the top of the section** (immediately after the header metrics, before any subsection content). This is NOT optional — if the confidence header is missing, the fragment is defective. Read `SECTION_CONFIDENCE_2` from `section_confidence.md` — use the EXACT tier value, do NOT infer it from gate flags.
3. **SIGNAL-FIRST ARCHITECTURE**: The mini-briefs (subsection 3) remain the core of this section. New subsections ADD depth after mini-briefs — they do not replace them.
4. **VERIFICATION**: After building, run through the Conditional Subsection Checklist at the bottom of this guide. Cross-check against your Pre-Build Gate Check list. Fix any failures before saving.

---

## Fragment Structure

Uses the standard `<details class="section-collapse">` wrapper per shared_rules.md Section E.

```
Section ID: accounts
Section Number: §2
```

---

## Content Blocks (render in NARRATIVE ARC order below)

**Rendering order within this section (intelligence → opportunity → risk):**
1. Header Metrics (mandatory)
2. Data Confidence Header (MANDATORY — renders at TOP of section, immediately after metrics)
3. Top 10 Mini-Briefs (mandatory — internal arc: trajectory → NBP → decay → displacement)
3b. eCat Penetration (INTELLIGENCE)
11. Geographic Revenue Trends (INTELLIGENCE)
10. Buyer-Within-Account Intelligence (INTELLIGENCE)
9. Untapped Category Opportunities (OPPORTUNITY)
5. Unactivated High-Value Accounts (OPPORTUNITY)
6. Geographic Distribution (neutral)
8. Reorder Velocity & Early Warning (early warning)
4. Dormant High-Value Accounts (RISK)
7. Velocity Deceleration (RISK)
12. Spending Contraction (RISK — render last, collapsed)

### 1. Header Metrics (MANDATORY)

Four `.metric-card` items in a `.metrics-grid`:

| Metric | Source | Notes |
|--------|--------|-------|
| Total Accounts | Q-12 | All account records in system |
| Active Accounts (12mo) | Q-12 | Accounts with ≥ 1 order in trailing 12 months |
| Active Accounts (90d) | Q-12 | Accounts with ≥ 1 order in last 90 days |
| Avg LTM Revenue per Active Account | Computed | Total LTM GMV ÷ active (12mo) count |

Every metric-card includes a `.metric-note` with time qualifier.

### 2. Data Confidence Header (MANDATORY — ALWAYS AT TOP)

**⚠ ENFORCEMENT: If this header is missing from the rendered section, the fragment is DEFECTIVE. Do NOT skip it under any circumstances.**

**You MUST render this header.** Follow the numbered steps below exactly. Do NOT skip or reorder them.

**STEP 1 — Read the tier (MANDATORY).** Open `cache/section_confidence.md` and read the EXACT value of `SECTION_CONFIDENCE_2`. It is one of: `FULL`, `STRONG`, `PARTIAL`, `LIMITED`. **Use THIS value. Do NOT infer or recompute the tier from gate flags — the data gathering script already computed it.**

**STEP 2 — Select the template** matching the tier from STEP 1:

| STEP 1 value | Template | Label |
|---|---|---|
| `FULL` | `§2-FULL` | `FULL PICTURE` |
| `STRONG` | `§2-STRONG` | `STRONG VIEW` |
| `PARTIAL` | `§2-PARTIAL` | `PARTIAL VIEW` |
| `LIMITED` | `§2-PARTIAL` (with `.limited` class) | `LIMITED VIEW` |

Resolve template variables: `{{ACCOUNT_COUNT}}` from `gate_flags.md`, `{{LAST_PORTAL_ORDER_DATE}}` from enrichment preflight in `gate_flags.md`. If `{{ACCOUNT_COUNT}}` cannot be resolved, omit the parenthetical. If `{{LAST_PORTAL_ORDER_DATE}}` cannot be resolved for FULL or STRONG, fall back to `§2-PARTIAL`.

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

### 3. Top 10 Accounts by Signal Density (MANDATORY)

This is the core of the section. Source: `cache/top_accounts.md`.

**Top 5 accounts**: Fully rendered mini-briefs (see Mini-Brief Spec below).

**Accounts 6–10**: Rendered inside a collapsed `<details>` block:

```html
<details>
  <summary>Accounts 6–10 by signal density &#9662;</summary>
  {{MINI_BRIEFS_6_THROUGH_10}}
</details>
```

---

## Mini-Brief Spec (per account)

Each mini-brief renders as a `.subsection` with the account name as `.subsection-title`. Include ONLY the components where the relevant signal fired for this account. Skip components silently when their signal did not fire.

**RENDER ORDER within each mini-brief follows the narrative arc:**
1. Account Header (mandatory) — establishes the relationship
2. Spending Trajectory — if accelerating, this is the LEAD story (positive)
3. Companion products — opportunity framing
4. Reorder Decay — risk (only after positive context)
5. Stock-Out Impact — operational risk
6. Competitive Displacement — strategic risk
7. Pre-Meeting Priority (mandatory) — action close

### A. Account Header (MANDATORY for every mini-brief)

```html
<div class="metrics-grid">
  <div class="metric-card">
    <div class="metric-val">{{CUSTOMER_NAME}}</div>
    <div class="metric-label">{{CITY}}, {{STATE}}</div>
  </div>
  <div class="metric-card">
    <div class="metric-val">{{LAST_ORDER_DATE}}</div>
    <div class="metric-label">Last Order</div>
    <div class="metric-note {{warn_if_stale}}">{{DAYS_SINCE}} days ago</div>
  </div>
  <div class="metric-card">
    <div class="metric-val">${{LTM_REVENUE}}</div>
    <div class="metric-label">LTM Revenue</div>
    <div class="metric-note {{ok_or_warn}}">{{YOY_CHANGE}}% YoY</div>
  </div>
</div>
```

Use `.metric-note.warn` if last order > 60 days. Use `.metric-note.danger` if > 120 days. YoY change: `.ok` if positive, `.warn` if -1% to -15%, `.danger` if < -15%.

### B. Spending Trajectory (conditional: Q-ORG-VELOCITY or Q-ORG-CONTRACTION data exists for this account)

QoQ revenue trend with inflection callout. **This renders FIRST after the header because acceleration is the strongest positive signal.**

```html
<div class="callout insight">
  <div class="callout-title">Spending Trajectory</div>
  <p>Quarterly trend: ${{Q-3}} → ${{Q-2}} → ${{Q-1}} → ${{Q-CURRENT}}</p>
  <p>{{INFLECTION_NARRATIVE}}</p>
</div>
```

`INFLECTION_NARRATIVE`: If accelerating (SIG-MOM-01), frame positively: "Accelerating at X% QoQ for N consecutive quarters — annualized run rate: $Y." If contracting (SIG-DECAY-04), frame constructively: "Total business contracted X% YoY ($PRIOR → $LTM) — a $GAP recovery opportunity if engagement momentum returns."

### C. Companion Products (conditional: SIG-OPP-01 data available for this account)

```html
<div class="callout opportunity">
  <div class="callout-title">Products Frequently Bought Together</div>
  <p><strong>{{N}}</strong> customers who buy <strong>{{ANCHOR_ITEM}}</strong> ({{ANCHOR_DESC}}) also buy <strong>{{SUGGESTED_ITEM}}</strong> ({{SUGGESTED_DESC}}) — this account hasn't.</p>
  <p>Estimated opportunity: ${{AVG_REVENUE}} based on {{N}}-customer purchase pattern.</p>
</div>
```

If multiple NBP signals fired for this account, show top 2 by estimated opportunity. Rest omitted.

### D. Reorder Decay (conditional: SIG-DECAY-01 or SIG-DECAY-02 fired for this account)

Use `.callout.insight` (NOT `.callout.alert`) — frame as early warning, not alarm.

```html
<div class="callout insight">
  <div class="callout-title">Reorder Pattern Change</div>
  <p><strong>Account-level:</strong> {{CURRENT_GAP}} days since last order — {{RATIO}}x their normal cadence (avg every {{AVG_INTERVAL}} days). Worth a check-in.</p>
  <p><strong>Item-level:</strong></p>
  <table>
    <tr><th>Item</th><th>Description</th><th>Reorder Cycles</th><th>Avg Interval</th><th>Current Gap</th><th>Ratio</th><th>LTM Revenue</th></tr>
    {{ROWS_FOR_ITEMS_WITH_DECAY}}
  </table>
  <p>Dollar exposure if pattern persists: ${{SUM_LTM_OF_DECAYED_ITEMS}} in items where reorder frequency has stretched.</p>
</div>
```

Only include item rows where SIG-DECAY-02 fired. If only SIG-DECAY-01 (account-level) fired, omit the item table and show only the account-level paragraph.

### E. Stock-Out Impact (conditional: SIG-ANOMALY-02 fired for items this account buys)

```html
<div class="callout insight">
  <div class="callout-title">Fulfillment Gap</div>
  <table>
    <tr><th>Item</th><th>Description</th><th>LTM Revenue (this account)</th><th>Qty Available</th><th>Next Receipt</th></tr>
    {{ROWS}}
  </table>
  <p>{{N}} items this account orders are currently out of stock, representing ${{SUM}} in LTM revenue. Proactive communication about restock timing protects the relationship.</p>
</div>
```

### F. Competitive Displacement (conditional: SIG-ANOMALY-03 fired for this account)

```html
<div class="callout insight">
  <div class="callout-title">Channel Share Shift</div>
  <p>eCat orders: {{ECAT_YOY}}% (${{ECAT_PRIOR}} → ${{ECAT_LTM}})</p>
  <p>Total business: {{TOTAL_YOY}}% (${{TOTAL_PRIOR}} → ${{TOTAL_LTM}})</p>
  <p>This account's total business is {{growing/flat}} but a smaller share flows through the platform. Re-engaging them on eCat could recapture an estimated ~${{GAP}}.</p>
</div>
```

### G. Pre-Meeting Priority (MANDATORY for every mini-brief)

A single bold sentence at the bottom of each mini-brief. The single most important thing to do about this account.

```html
<p class="prose"><strong>Priority:</strong> {{ONE_SENTENCE_ACTION}}</p>
```

This must name a specific action (call, email, visit), a specific person if rep data available, and reference the highest-ranked signal for this account.

---

## Additional Subsections (after mini-briefs)

**Render order follows the narrative arc**: Intelligence → Opportunity → Risk.
Subsections are numbered for reference but render in the order below, not
numerically.

### 3b. eCat Penetration of Total Business per Customer (Q-52) — INTELLIGENCE

**MANDATORY RENDER**: If `cache/Q-52_results.md` exists AND contains data rows AND `PORTAL_CUSTOMER_DATA_PRESENT = true` in `gate_flags.md`, this subsection MUST appear in the fragment. Omit ONLY when the file is absent, contains zero rows, or the gate is false.

**Data source**: `cache/Q-52_results.md`

**Rendering**: Table with top 15 customers by total business GMV:

| Column | Content |
|--------|---------|
| Customer Name | Display name (never expose `customer_code`) |
| State | Customer state |
| Total Business Orders | All-channel order count |
| Total Business GMV | All-channel GMV |
| eCat Orders | eCat-originated order count |
| eCat GMV | eCat-originated GMV |
| eCat Penetration % | `ecat_gmv / total_business_gmv × 100` |

Highlight customers with eCat Penetration > 50% using `.row-highlight` class. Show top 5 visible; remaining in a collapsed `<details>` element.

```html
<div class="subsection">
  <div class="subsection-title">eCat Penetration of Total Business</div>
  <table>
    <tr><th>Customer</th><th>State</th><th>Total Orders</th><th>Total GMV</th><th>eCat Orders</th><th>eCat GMV</th><th>Penetration</th></tr>
    {{ROWS — top 5 visible, rest in <details>}}
  </table>
  <div class="what-this-means">{{PENETRATION_NARRATIVE}}</div>
</div>
```

**Framing principle**: The penetration spread tells a story about where eCat is winning and where it hasn't landed yet. The what-this-means should identify geographic or customer-segment patterns: "Your New York accounts average 45% eCat adoption while your California accounts average 8% — is that a territory coverage gap or a market difference?" Frame penetration as a winnable game: "Going from 8% to 20% in California alone would add an estimated $X in eCat orders."

**Claim rules**: Reference by `customer_name` only — never expose `customer_code`. "Your top account does $X in total business — Y% flows through eCat." Customers at 0% penetration are legitimate — they buy through other channels but haven't adopted eCat. Frame constructively as activation opportunity, not failure. Never use "ERP."

### 4. Dormant High-Value Accounts (conditional: SIG-RISK-02 signals exist) — RISK (render late)

Source: Q-17 filtered by SIG-RISK-02 threshold ($15K+ historical spend, 90+ days silent).

```html
<div class="subsection">
  <div class="subsection-title">Dormant High-Value Accounts</div>
  <table>
    <tr><th>Customer</th><th>State</th><th>Last Order</th><th>Historical GMV</th><th>Silence vs Normal</th></tr>
    {{ROWS — top 5 visible, rest in <details>}}
  </table>
  <div class="what-this-means">{{ACTION_IMPLICATIONS}}</div>
</div>
```

"Silence vs Normal" column: show current gap in days and the ratio to normal cadence (e.g., "244 days — 4.7x normal").

### 5. Unactivated High-Value Accounts (conditional: SIG-OPP-02 signals exist) — OPPORTUNITY

Source: Q-53 filtered by SIG-OPP-02 threshold ($50K+ total business, zero eCat).

```html
<div class="subsection">
  <div class="subsection-title">Unactivated High-Value Accounts</div>
  <table>
    <tr><th>Customer</th><th>State</th><th>Total Business GMV (LTM)</th><th>Total Orders</th><th>eCat Orders</th></tr>
    {{ROWS — top 5 visible, rest in <details>}}
  </table>
  <div class="what-this-means">{{ACTIVATION_OPPORTUNITY_NARRATIVE}}</div>
</div>
```

Frame as "These accounts represent $X in proven demand flowing through other channels. Zero customer acquisition cost — this is pure activation."

### 6. Geographic Distribution (conditional: geographic concentration or gaps are interesting)

**SKIP if distribution is uniform.** Only render if one state/region accounts for > 30% of revenue OR a clear geographic cluster exists. This is a conditional subsection — do not force it.

If rendered: use a compact table (State, Accounts, LTM GMV, % of Total) with enrichment from Q-54 if available. Collapse after top 5 states.

### 7. Velocity Deceleration Alerts (conditional: SIG-DECAY-04 signals exist) — RISK (render late)

Source: Q-ORG-CONTRACTION filtered by SIG-DECAY-04 threshold (YoY decline > 20%, LTM > $50K).

```html
<div class="subsection">
  <div class="subsection-title">Accounts Contracting Year-Over-Year</div>
  <table>
    <tr><th>Customer</th><th>State</th><th>Prior Year GMV</th><th>LTM GMV</th><th>YoY Change</th><th>Dollar Decline</th></tr>
    {{ROWS — top 5 visible, rest in <details>}}
  </table>
  <div class="what-this-means">{{CONTRACTION_IMPLICATIONS}}</div>
</div>
```

YoY Change column: use `.badge.danger` for > 30% decline, `.badge.warn` for 20–30%.

### 8. Reorder Velocity & Early Warning (Q-14, Q-14b)

Build from `Q-14_results.md`. Surface reorder frequency patterns and flag accounts showing declining reorder velocity as early churn warnings.

**Gate**: Always render from Q-14. Q-14b enrichment is MANDATORY when its gate is met.

**Rendering**: Show top 5 high-frequency buyers and flagged decelerating accounts.

```html
<div class="subsection">
  <div class="subsection-title">Reorder Velocity & Early Warning</div>
  <table>
    <tr><th>Account</th><th>State</th><th>Orders (LTM)</th><th>Avg Interval (days)</th><th>LTM Revenue</th></tr>
    {{ROWS — top 5 high-frequency buyers}}
  </table>
</div>
```

**8b. Account Velocity Deceleration Alert (Q-14b)**

**MANDATORY RENDER**: If `cache/Q-14b_results.md` exists AND contains data rows AND `HAS_PORTAL_ORDERS = true` in `gate_flags.md`, this enrichment MUST be rendered as a second part within subsection 8. Omit ONLY when the file is absent, contains zero rows, or the gate is false.

**Data source**: `cache/Q-14b_results.md`

**Rendering**: After the Q-14 reorder frequency table, add a `.callout.alert` titled "Deceleration Alert" followed by a table:

| Column | Content |
|--------|---------|
| Account | Customer name (never expose `customer_bill_to_number`) |
| Historical Avg | Historical average order interval (days) |
| Recent Avg | Recent 6-month average order interval (days) |
| Deceleration | Ratio displayed as "X.Xx" (e.g., "1.8x") with `.badge.danger` if ≥2.0, `.badge.warn` if 1.5–1.99 |
| Annual Value | LTM all-channel GMV for this account |

Sort by annual GMV descending. Show top 5 visible; remaining in collapsed `<details>`.

```html
<div class="callout alert">
  <div class="callout-title">Deceleration Alert</div>
  <table>
    <tr><th>Account</th><th>Historical Avg</th><th>Recent Avg</th><th>Deceleration</th><th>Annual Value</th></tr>
    {{ROWS — top 5 visible, rest in <details>}}
  </table>
  <div class="callout-summary">X accounts show order frequency stretching beyond 1.5x their historical average. Combined annual value at risk: $Y.</div>
</div>
<div class="what-this-means">These accounts are ordering less frequently than their established pattern. If this trend continues, projected at-risk revenue is approximately $Z. Proactive outreach to understand the cause — whether it's seasonal, competitive, or operational — is the highest-leverage action for your team right now.</div>
```

**Claim rules**: "These accounts are ordering less frequently than their established pattern." Always hedge projections: "If this trend continues, projected at-risk revenue is approximately $Z." Use "all-channel order frequency" — never "portal orders" or "ERP." Reference accounts by name only.

### 9. Untapped Category Opportunities (Q-57) — OPPORTUNITY

**MANDATORY RENDER**: If `cache/Q-57_results.md` exists AND contains data rows AND `HAS_PORTAL_ORDERS = true` AND `PORTAL_CUSTOMER_DATA_PRESENT = true` in `gate_flags.md`, this subsection MUST appear in the fragment. Omit ONLY when the file is absent, contains zero rows, or either gate is false.

**Data source**: `cache/Q-57_results.md`

**Rendering**: Open with a `.callout.insight` block titled "Untapped Category Opportunity" with a summary: "Your top accounts have zero purchases in X categories where similar accounts are actively buying. Estimated addressable whitespace: $Y." Compute X as count of distinct `missing_category` values; compute Y as sum of `addressable_gap` across all rows.

Then render a table with top 10 rows sorted by `peer_median_spend` descending:

| Column | Content |
|--------|---------|
| Customer | `customer_bill_to_name` (never expose `customer_bill_to_number`) |
| Missing Category | `missing_category` |
| Customer Annual GMV | `customer_annual_gmv` formatted as currency |
| Peer Median Spend | `peer_median_spend` — what similar accounts spend in this category |
| Peers Buying | Count of other accounts actively purchasing in this category |

Show top 5 visible; remaining in collapsed `<details>`.

```html
<div class="subsection">
  <div class="subsection-title">Untapped Category Opportunities</div>
  <div class="callout insight">
    <div class="callout-title">Untapped Category Opportunity</div>
    <p>Your top accounts have zero purchases in {{X}} categories where similar accounts are actively buying. Estimated addressable whitespace: ${{Y}}.</p>
  </div>
  <table>
    <tr><th>Customer</th><th>Missing Category</th><th>Annual GMV</th><th>Peer Median Spend</th><th>Peers Buying</th></tr>
    {{ROWS — top 5 visible, rest in <details>}}
  </table>
  <div class="what-this-means">These gaps represent product categories where your existing accounts are buying nothing — but similar accounts are actively purchasing. Each row is a specific conversation starter for your reps: "You buy heavily in Lighting but nothing in Mirrors — other accounts your size typically do both." This isn't a guarantee of captured revenue, but it identifies the lowest-friction expansion paths.</div>
</div>
```

**Claim rules**: Always use hedging language — "estimated addressable whitespace," "if adoption matched peer behavior," "opportunity, not certainty." Never guarantee dollar amounts are capturable. Use "similar accounts" not "peers" in client-facing text. Never expose `customer_bill_to_number`. Never use "ERP" — use "your account base" or "accounts in your system."

### 10. Buyer-Within-Account Intelligence (Q-66) — INTELLIGENCE

**Gate**: Render ONLY if `HAS_PORTAL_ORDERS = true` AND `HAS_BUYER_DATA = true` AND `cache/Q-66_results.md` has data rows.

**Display**: Standalone (NOT collapsed). New decision-maker detection within existing accounts — a unique signal no other section provides.

**Data source**: `cache/Q-66_results.md`

**Rendering**: Open with a `.callout.insight` titled "New Decision-Maker Detection" summarizing: "X of your accounts show a new buyer placing orders in the last 90 days. The highest-impact: [top account] added a new contact who placed $Y in their first engagement. New decision-makers signal either internal expansion or a changing buying committee — both demand immediate rep attention."

Compute `X` as row count. Identify the top row by `new_buyer_revenue`.

Then render a table of accounts with new buyers (sorted by `new_buyer_revenue` descending):

| Column | Content |
|--------|---------|
| Account | `customer_bill_to_name` |
| New Buyers | `new_buyers` |
| Existing Buyers | `existing_buyers` |
| New Buyer Orders | `new_buyer_orders` |
| New Buyer Revenue | `new_buyer_revenue` formatted as currency |

Show top 5 visible; remaining in collapsed `<details>`.

```html
<div class="subsection">
  <div class="subsection-title">Buyer-Within-Account Intelligence</div>
  <div class="callout insight">
    <div class="callout-title">New Decision-Maker Detection</div>
    <p>{{X}} of your accounts show a new buyer placing orders in the last 90 days. The highest-impact: {{TOP_ACCOUNT}} added a new contact who placed ${{Y}} in their first engagement.</p>
  </div>
  <table>
    <tr><th>Account</th><th>New Buyers</th><th>Existing Buyers</th><th>New Buyer Orders</th><th>New Buyer Revenue</th></tr>
    {{ROWS — top 5 visible, rest in <details>}}
  </table>
  <div class="what-this-means">A new name placing orders within an existing account is one of the clearest signals that your customer relationship is evolving — either the business is growing and bringing on additional buyers, or a new decision-maker has taken over the account. In both cases, your rep needs to know immediately. Proactive outreach to these contacts — while they're still forming vendor preferences — is the highest-ROI relationship action available.</div>
</div>
```

**Claim rules**: Never expose `buyer_name` or `customer_bill_to_number`. Use only account name. Frame as "new decision-maker detected" — expansion opportunity that demands immediate rep relationship-building. Never use "ERP." Never reveal internal buyer identifiers.

### 11. Geographic Revenue Trends (Q-67) — INTELLIGENCE

**MANDATORY RENDER**: If `cache/Q-67_results.md` exists AND contains data rows AND `HAS_PORTAL_ORDERS = true` AND `PORTAL_CUSTOMER_DATA_PRESENT = true` in `gate_flags.md`, this subsection MUST appear in the fragment. Omit ONLY when the file is absent, contains zero rows, or either gate is false.

**Display**: Standalone (NOT collapsed). Quarter-over-quarter geographic shift analysis.

**Data source**: `cache/Q-67_results.md`

**Rendering**: This is a standalone geographic analysis subsection (separate from subsection 6's static distribution view). Open with a `.callout.insight` titled "Geographic Revenue Shifts" with a punchy data-driven headline. Build it dynamically:

1. Identify the state with the largest positive `gmv_change_pct` — this is the "breakout market."
2. Identify the state with the largest negative `gmv_change_pct` — this is the "contracting market."
3. Construct the headline: "[Breakout state full name] grew [X]% quarter-over-quarter ($[prior]→$[current]) while [contracting state full name] contracted [Y]%. Your reps added [N] net new customers in growing states — that's market share being won in real time."

Use full state names in the callout headline (Virginia, not VA). Table rows may use abbreviations.

Then render a table of states (top 15 by `current_gmv` descending):

| Column | Content |
|--------|---------|
| State | `state` (abbreviation acceptable in table) |
| Current Quarter | `current_gmv` formatted as currency |
| Prior Quarter | `prior_gmv` formatted as currency |
| QoQ Change | `gmv_change_pct` with `.badge.ok` if positive, `.badge.warn` if -1% to -10%, `.badge.danger` if < -10% |
| Customers | `current_customers` (show `customer_change` as +/- delta, e.g., "643 (+30)") |

Show top 10 visible; remaining in collapsed `<details>`.

```html
<div class="subsection">
  <div class="subsection-title">Geographic Revenue Trends</div>
  <div class="callout insight">
    <div class="callout-title">Geographic Revenue Shifts</div>
    <p>{{DYNAMIC_HEADLINE}}</p>
  </div>
  <table>
    <tr><th>State</th><th>Current Quarter</th><th>Prior Quarter</th><th>QoQ Change</th><th>Customers</th></tr>
    {{ROWS — top 10 visible, rest in <details>}}
  </table>
  <div class="what-this-means">Geography isn't static — it shifts quarter to quarter as reps win or lose momentum. States gaining both revenue and customers are proof of effective coverage; states losing revenue (especially while customer counts hold steady) may signal competitive displacement or shrinking wallet share. Use this as a territory-planning input: where you're growing, double down on coverage; where you're contracting, investigate whether you're losing deals or losing the relationship.</div>
</div>
```

**Claim rules**: Never attribute decline to a specific named competitor or specific cause — say "may indicate competitive pressure," "could signal a coverage gap," or "warrants investigation." Frame growing states as momentum to protect and declining states as requiring attention. Use full state names in headline callouts; abbreviations are acceptable in table cells. Never use internal field names. Never use "ERP."

### 12. Spending Contraction Detection (Q-68) `[COLLAPSE]` — RISK (render last)

**MANDATORY RENDER**: If `cache/Q-68_results.md` exists AND contains data rows AND `HAS_PORTAL_ORDERS = true` AND `PORTAL_CUSTOMER_DATA_PRESENT = true` in `gate_flags.md`, this subsection MUST appear in the fragment. Omit ONLY when the file is absent, contains zero rows, or either gate is false.

**Display**: `[COLLAPSE]` — useful directional insight but historical-peak comparisons are approximate. Collapse keeps the section scannable while making this available for detail-oriented readers.

**Data source**: `cache/Q-68_results.md`

**Methodology**: Compare each account's trailing-12-month spend to their own **historical peak spending period** (highest rolling 12-month total in their order history). This surfaces accounts with a demonstrated spending capacity that has contracted — accounts that HAVE spent more, not accounts that SHOULD spend more based on peers.

**Methodology explanation (MUST include in rendered output)**: Before the table, include a `.prose` paragraph:

> "We compare each account's trailing-12-month spend to their own historical peak — the highest rolling 12-month total in their order history. This surfaces accounts with a demonstrated spending capacity that has contracted. These are accounts that have spent more in the past, making re-engagement a recovery conversation rather than a cold growth pitch."

This explanation must appear every time this subsection renders — it is not optional.

**Rendering**: Open with a `.callout.insight` titled "Spending Contraction: Accounts Below Their Peak" summarizing: "X accounts are spending below their historical peak. The combined gap between current and peak spend represents $Y in demonstrated capacity that has not been recaptured."

Compute `X` as row count. Compute `Y` as sum of `gap_to_peak` across all rows.

Then render the methodology explanation `.prose` paragraph (above).

Then render a table of accounts with highest contraction (sorted by `gap_to_peak` descending):

| Column | Content |
|--------|---------|
| Account | `customer_bill_to_name` |
| State | `primary_state` |
| Current Annual Spend | `customer_spend` formatted as currency |
| Historical Peak Spend | `peak_spend` formatted as currency |
| Contraction | `gap_to_peak` formatted as currency with `.badge.warn` styling |
| Current vs Peak | `current_vs_peak_pct` displayed as percentage (e.g., "38% of peak") |

Show top 8 visible; remaining in collapsed `<details>`.

```html
<div class="subsection collapsed">
  <div class="subsection-title">Spending Contraction Detection</div>
  <div class="callout insight">
    <div class="callout-title">Spending Contraction: Accounts Below Their Peak</div>
    <p>{{X}} accounts are spending below their historical peak. The combined gap between current and peak spend represents ${{Y}} in demonstrated capacity that has not been recaptured.</p>
  </div>
  <p class="prose">We compare each account's trailing-12-month spend to their own historical peak — the highest rolling 12-month total in their order history. This surfaces accounts with a demonstrated spending capacity that has contracted. These are accounts that have spent more in the past, making re-engagement a recovery conversation rather than a cold growth pitch.</p>
  <table>
    <tr><th>Account</th><th>State</th><th>Current Annual Spend</th><th>Historical Peak</th><th>Contraction</th><th>Current vs Peak</th></tr>
    {{ROWS — top 8 visible, rest in <details>}}
  </table>
  <div class="what-this-means">These accounts have a demonstrated spending capacity that exceeds their current level — they've proven they can buy at their peak amount, and something changed. The contraction could reflect competitive displacement, changing business needs, relationship drift, or simply a market cycle. What makes these accounts high-value targets is that the rep conversation isn't "you should spend more" — it's "you used to spend $X, what changed?" That's a fundamentally different and more productive dialogue.</div>
</div>
```

**Claim rules**: Always use "demonstrated capacity," "historical peak," and "contraction" — not "should be spending" or "underperforming." Frame as recovery opportunity, not failure. Never expose internal identifiers. Never use "ERP."

---

## Section-Level What-This-Means (MANDATORY)

After all subsections, one `.what-this-means` div for the entire section:

- **Sentence 1**: The actionable takeaway (what to DO first)
- **Sentence 2**: The cost of inaction (what happens if nothing changes)
- **Sentence 3 (optional)**: What additional data would sharpen the picture

---

## Highlight File Output

Save `cache/section_02_highlights.md`:

- 2–4 candidate highlights from the strongest account-level signals
- Each: bold headline, one sentence context, dollar figure, signal_id, `[→ §accounts]`
- 0–1 priority action candidates with urgency level

---

## Conditional Subsection Checklist (verify before saving fragment)

Before writing `fragments/section_02.html`, confirm each item. **Treatment** column is authoritative — violating it is a rendering defect.

| # | Subsection | Gate(s) | Treatment | Mandatory? |
|---|-----------|---------|-----------|-----------|
| 1 | Header Metrics (Q-12) | Always | Standalone | Yes — always rendered |
| 2 | Data Confidence Header | Always | **ALWAYS at top** (after metrics, before first subsection) | Yes — always rendered |
| 3 | Top 10 Mini-Briefs | Always | Top 5 standalone, 6–10 collapsed | Yes — always rendered |
| 3b | eCat Penetration (Q-52) | `PORTAL_CUSTOMER_DATA_PRESENT = true` + data rows | Standalone | Yes when gate met |
| 4 | Dormant High-Value (Q-17) | SIG-RISK-02 signals exist | Standalone | Conditional |
| 5 | Unactivated High-Value (Q-53) | SIG-OPP-02 signals exist | Standalone | Conditional |
| 6 | Geographic Distribution (Q-40/Q-54) | Notable non-uniform distribution | Standalone | Conditional |
| 7 | Velocity Deceleration (Q-ORG-CONTRACTION) | SIG-DECAY-04 signals exist | Standalone | Conditional |
| 8 | Reorder Velocity (Q-14/Q-14b) | Always (Q-14b enrichment conditional) | Standalone | Yes — always rendered |
| 9 | Untapped Category Opportunities (Q-57) | `HAS_PORTAL_ORDERS` + `PORTAL_CUSTOMER_DATA_PRESENT` + data rows | Standalone | Yes when gate met |
| 10 | Buyer-Within-Account (Q-66) | `HAS_PORTAL_ORDERS` + `HAS_BUYER_DATA` + data rows | **Standalone** | Conditional |
| 11 | Geographic Revenue Trends (Q-67) | `HAS_PORTAL_ORDERS` + `PORTAL_CUSTOMER_DATA_PRESENT` + data rows | **Standalone** | Yes when gate met |
| 12 | Spending Contraction (Q-68) | `HAS_PORTAL_ORDERS` + `PORTAL_CUSTOMER_DATA_PRESENT` + data rows | **`[COLLAPSE]`** | Yes when gate met |

### Gate Verification Checklist

- [ ] Header metrics rendered with 4 metric cards, each with time qualifier
- [ ] Data confidence header present **at top of section** (immediately after metrics, before any subsection) and matches `SECTION_CONFIDENCE_2` tier
- [ ] `top_accounts.md` read and all 10 accounts processed
- [ ] Top 5 mini-briefs fully rendered with account headers
- [ ] Accounts 6–10 in collapsed `<details>` block
- [ ] Each mini-brief: account header present (name, state, last order, LTM revenue, YoY)
- [ ] Each mini-brief: conditional components included ONLY when their signal fired
- [ ] Each mini-brief: pre-meeting priority sentence present
- [ ] Q-52 subsection (3b): `PORTAL_CUSTOMER_DATA_PRESENT = true` + `Q-52_results.md` has data rows → rendered? (or gate false / 0 rows → correctly skipped?)
- [ ] Dormant high-value subsection (4): rendered if SIG-RISK-02 signals exist, skipped if not
- [ ] Unactivated high-value subsection (5): rendered if SIG-OPP-02 signals exist, skipped if not
- [ ] Geographic subsection (6): rendered ONLY if distribution is notably non-uniform, skipped if uniform
- [ ] Velocity deceleration subsection (7): rendered if SIG-DECAY-04 signals exist, skipped if not
- [ ] Q-14b deceleration alert (8b): `HAS_PORTAL_ORDERS = true` + `Q-14b_results.md` has data rows → alert table rendered within subsection 8? (or gate false / 0 rows → Q-14-only subsection rendered?)
- [ ] Q-57 whitespace (9): `HAS_PORTAL_ORDERS = true` + `PORTAL_CUSTOMER_DATA_PRESENT = true` + `Q-57_results.md` has data rows → subsection 9 rendered? (or gates false / 0 rows → correctly skipped?)
- [ ] Q-66 buyer intelligence (10): `HAS_PORTAL_ORDERS = true` + `HAS_BUYER_DATA = true` + `Q-66_results.md` has data rows → subsection 10 rendered as **standalone** (not collapsed)? (or gates false / 0 rows → correctly skipped?)
- [ ] Q-67 geographic trends (11): `HAS_PORTAL_ORDERS = true` + `PORTAL_CUSTOMER_DATA_PRESENT = true` + `Q-67_results.md` has data rows → subsection 11 rendered as **standalone** (not collapsed)? (or gates false / 0 rows → correctly skipped?)
- [ ] Q-68 spending contraction (12): `HAS_PORTAL_ORDERS = true` + `PORTAL_CUSTOMER_DATA_PRESENT = true` + `Q-68_results.md` has data rows → subsection 12 rendered inside `[COLLAPSE]`? Methodology explanation paragraph present? (or gates false / 0 rows → correctly skipped?)
- [ ] Every rendered subsection has a `<div class="what-this-means">` close?
- [ ] Section-level `.what-this-means` present (max 3 sentences)
- [ ] `cache/section_02_highlights.md` saved
- [ ] No forbidden terms (ERP, health score, Mixpanel, Clicky, segment labels, internal IDs, literal `[HYPOTHETICAL]`/`[ESTIMATED]`)
- [ ] Every dollar figure has a time qualifier
- [ ] Every finding names a specific entity — no generic "your accounts"
- [ ] Tables: top 5 visible, remainder in `<details>` collapse (except where spec says otherwise)

## Shared Rules

(ERROR: shared_rules.md not found)

## Cache Data

### signal_rank.md

# Signal Rank Manifest — Currey & Company (cci)
- **Run date**: 2026-06-16
- **Signals detected**: 14
- **Narrative arc applied**: momentum → intelligence → opportunity → risk

## Ranked Signals (by SIGNAL_RANK)

| Rank | Signal ID | Category | Priority | Section | Headline | Dollar Impact | Surprise Score | SIGNAL_RANK | Tone |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | SIG-MOM-01 | Momentum | P0 | Accounts | Bay Design: $824 → $78.9K in 4 quarters | $78,912 | 5.19 | 1,228,288 | POSITIVE |
| 2 | SIG-MOM-01 | Momentum | P0 | Accounts | Lillian James: $2.3K → $110.4K (934% QoQ) | $110,380 | 9.34 | 3,090,844 | POSITIVE |
| 3 | SIG-COMMERCE-01 | Commerce | P0 | Commerce | 9.7% capture of $88.1M = $881K per point | $881,000 | 4.52 | 11,946,360 | POSITIVE |
| 4 | SIG-OPP-01 | Opportunity | P0 | Accounts | 77 co-purchasers cross-buy Nottaway pair | $250,000 | 7.7 | 5,775,000 | POSITIVE |
| 5 | SIG-DECAY-01 | Decay | P0 | Accounts | Furnitureland South: 116-day gap (3.4x) | $105,944 | 3.4 | 1,080,629 | RISK |
| 6 | SIG-ANOMALY-03 | Anomaly | P0 | Accounts | Robb & Stucky: +52% total, -20% eCat | $23,351 | 4.78 | 334,715 | RISK |
| 7 | SIG-DECAY-04 | Decay | P0 | Accounts | 5 major accounts contracting >$1M combined | $1,106,000 | 2.15 | 7,133,700 | RISK |
| 8 | SIG-BEH-01 | Behavioral | P1 | Team | Chiavetta 26.8% vs Shelton 0.6% conversion | $200,000 | 44.7 | 26,820,000 | INTELLIGENCE |
| 9 | SIG-DECAY-03 | Decay | P1 | Team | 4 reps declining >30% QoQ ($800K+ combined) | $800,000 | 1.5 | 3,600,000 | RISK |
| 10 | SIG-RISK-02 | Risk | P0 | Accounts | $520K in dormant high-value eCat accounts | $520,000 | 2.08 | 3,244,800 | RISK |
| 11 | SIG-ANOMALY-02 | Anomaly | P0 | Product | 20 items stocked out with customer demand | N/A | 3.0 | — | RISK |
| 12 | SIG-OPP-04 | Opportunity | P2 | Product | 369 new items; top adopters sell 47% | $257,050 | 1.5 | 1,156,725 | POSITIVE |
| 13 | SIG-MOM-03 | Momentum | P2 | Accounts | Wren+Revel trading up consistently (5Q) | $25,000 | 1.88 | 141,000 | POSITIVE |
| 14 | SIG-COMMERCE-03 | Commerce | P1 | Commerce | New buyer acquisition stable at ~70/month | N/A | 1.0 | — | POSITIVE |

## Signal Summary Slot Assignment (Narrative Arc Order)

| Slot | Signal | Tone | Headline |
| --- | --- | --- | --- |
| 1 | SIG-MOM-01 | POSITIVE | 37 reps drove $8.6M through the platform — Bay Design alone grew from $824 to $78.9K |
| 2 | SIG-COMMERCE-01 | POSITIVE | 9.7% capture rate on $88.1M total business — each +1 point = $881K |
| 3 | SIG-OPP-01 | POSITIVE | Next Best Product engine identifies $250K+ in cross-sell from 77-customer purchase patterns |
| 4 | SIG-BEH-01 | INTELLIGENCE | Stacey Chiavetta converts at 26.8% — 45x spread to bottom; coaching upside ~$200K |
| 5 | SIG-DECAY-01 | RISK | Furnitureland South: 116-day silence at 3.4x cadence on $105.9K eCat relationship |
| 6 | SIG-ANOMALY-03 | RISK | 6 accounts growing total business but declining eCat share — channel displacement |
| 7 | SIG-DECAY-04 | RISK | 5 accounts contracting $1M+ combined — contextualized within $88.1M total business |

## Balance Check
- Positive findings: 4 of 7 ✓ (minimum 3 required)
- Finding #1 positive: ✓
- Risk findings in slots 5-7 only: ✓
- Diversity: Accounts=4, Commerce=1, Team=1, Product=0 → Accounts at max 4 ✓
- Priority Actions include growth action: ✓

### top_accounts.md

# Top 10 Accounts by Signal Density — Currey & Company (cci)
- **Run date**: 2026-06-16

## Ranked Accounts

| Rank | Account | Signals | Aggregate RANK | Top Signal | Key Metric |
| --- | --- | --- | --- | --- | --- |
| 1 | LILLIAN JAMES DESIGN GROUP | SIG-MOM-01, SIG-ANOMALY-03 | 26,350,000+ | Account Acceleration (4 consec Qs, +934% QoQ) | Total biz $128K (from $572), eCat prior $485 → $0 |
| 2 | BAY DESIGN | SIG-MOM-01 | 10,864,400 | Account Acceleration (3 consec Qs, +519% QoQ) | eCat Q2 2026 $78.9K, new buyers entering |
| 3 | FURNITURELAND SOUTH | SIG-DECAY-01, SIG-OPP-01 | 2,859,329 | Reorder Decay (3.4x ratio, 116 days gap) | $105.9K eCat LTM, $436.9K total; NBP opportunity |
| 4 | BEYOND INC | SIG-DECAY-04 | 2,716,329 | Spending Contraction (-76.9% YoY) | $305.9K → $70.7K total; zero eCat channel |
| 5 | DESIGNSOURCE INTERNATIONAL | SIG-DECAY-04 | 2,462,566 | Spending Contraction (-70.8% YoY) | $327.4K → $95.5K total; zero eCat channel |
| 6 | ROBB & STUCKY INTERNATIONAL | SIG-ANOMALY-03 | 1,208,832 | Competitive Displacement | eCat -19.8% while total +51.7%; $94.8K eCat LTM |
| 7 | POTTERY BARN | SIG-DECAY-04 | 1,061,237 | Spending Contraction (-35.8% YoY) | $551.3K → $353.7K total; deceleration ratio 1.8x |
| 8 | TRIBUS DESIGN STUDIO | SIG-DECAY-01 | 797,950 | Reorder Decay (2.8x ratio) | $95.0K eCat LTM, 41 orders, 25 days since last |
| 9 | LAMPS.COM | SIG-DECAY-04 | 556,000 | Spending Contraction (-55.9% YoY) | $325.3K → $143.5K total; deceleration ratio 1.67x |
| 10 | YVONNE WANG DESIGNS | SIG-DECAY-04 | 512,000 | Spending Contraction (-39.7% YoY) | $324.1K → $195.4K total; zero eCat channel |

## Mini-Briefs

### 1. LILLIAN JAMES DESIGN GROUP (AZ)
- **Signal cluster**: Acceleration + Competitive Displacement
- **Total business**: $128.0K LTM (up from $572 prior year — 22,266% increase)
- **eCat activity**: Prior year $485 → current $0 (complete channel abandonment despite massive total growth)
- **Trajectory**: 4 consecutive quarters of acceleration — $2.3K → $4.6K → $10.7K → $110.4K
- **New buyers**: 2 new buyers contributed $93.0K in Q2 2026
- **Action**: This is the single largest competitive displacement account. A $128K buyer is placing zero through eCat. Assign rep coverage immediately.

### 2. BAY DESIGN
- **Signal cluster**: Acceleration
- **eCat trajectory**: $824 → $8.4K → $12.8K → $78.9K across 4 quarters (+519% latest QoQ)
- **New buyers**: 2 new buyers plus 1 existing contributed $66.6K
- **Action**: Growing rapidly through eCat channel. Ensure product catalog visibility matches their buying pattern.

### 3. FURNITURELAND SOUTH (NC)
- **Signal cluster**: Reorder Decay + Next Best Product
- **eCat LTM**: $105.9K across 10 orders; total business $436.9K
- **Decay alert**: 116 days since last eCat order vs 33.7-day average (3.4x ratio)
- **NBP opportunity**: Buys Nottaway Large Chandelier but not Nottaway Small (77 co-purchasers do both), nor Saxon Large Black (64 co-purchasers)
- **Dormant alert**: Also flagged in Q-17 as lapsing (last order Feb 20, 2026)
- **Action**: Reactivation outreach with Nottaway Small and Saxon Large as conversation starters.

### 4. BEYOND INC (UT)
- **Signal cluster**: Spending Contraction
- **Total business**: $305.9K → $70.7K (-76.9% YoY)
- **eCat activity**: Zero — never used eCat channel
- **Action**: Investigate whether this is a business decline or a channel shift. Consider direct outreach to understand if eCat onboarding could retain remaining business.

### 5. DESIGNSOURCE INTERNATIONAL (NC)
- **Signal cluster**: Spending Contraction
- **Total business**: $327.4K → $95.5K (-70.8% YoY)
- **eCat activity**: Zero
- **Deceleration**: 1.5x ratio on order interval widening
- **Action**: Major contraction with no eCat presence. Flag for territory rep review.

### 6. ROBB & STUCKY INTERNATIONAL (FL)
- **Signal cluster**: Competitive Displacement
- **Total business**: $180.3K → $273.4K (+51.7% YoY) — growing account
- **eCat**: $118.1K → $94.8K (-19.8% YoY) — declining eCat share
- **eCat velocity**: Strong quarterly trajectory ($33.7K → $96.6K → $70.9K → $72.3K)
- **Action**: Growing buyer shifting orders away from eCat. Investigate ordering friction or competitive alternative.

### 7. POTTERY BARN (MS)
- **Signal cluster**: Spending Contraction + Deceleration
- **Total business**: $551.3K → $353.7K (-35.8% YoY)
- **eCat activity**: Zero — purchases entirely through other channels
- **Deceleration ratio**: 1.8x (order interval widening)
- **Action**: Nearly $200K revenue decline. Zero eCat engagement suggests this is a supply-chain or merchandising decision, not a channel issue.

### 8. TRIBUS DESIGN STUDIO (SC)
- **Signal cluster**: Reorder Decay
- **eCat LTM**: $95.0K across 41 orders (8.1-day avg interval)
- **Decay**: 25 days since last order vs 8.9-day average (2.8x ratio)
- **Action**: Active high-frequency buyer showing early signs of slowdown. Check for recent service issues.

### 9. LAMPS.COM (PA)
- **Signal cluster**: Spending Contraction + Deceleration
- **Total business**: $325.3K → $143.5K (-55.9% YoY)
- **Deceleration ratio**: 1.67x
- **eCat activity**: Zero
- **NBP opportunity**: Listed for Nottaway Large → Saxon Large co-purchase pattern
- **Action**: Significant contraction in an e-commerce reseller. May indicate competitive product sourcing shift.

### 10. YVONNE WANG DESIGNS (WI)
- **Signal cluster**: Spending Contraction
- **Total business**: $324.1K → $195.4K (-39.7% YoY)
- **Price trajectory**: Average price declining from $1,791 to $274 — significant trade-down
- **eCat activity**: Zero
- **Action**: Contracting AND trading down to lower-priced items. Review whether product mix alignment has changed.

### Q-12_results.md

# Q-12 Results — Currey & Company (cci, org_id=161)
- **Query**: Q-12 — Customer Activation & ERP Penetration
- **Period**: LTM (2025-06-16 to 2026-06-16)
- **Row count**: 1
- **Run date**: 2026-06-16


| total_erp_customers | total_ever_ordered_via_ecat | active_12mo | active_6mo | active_3mo |
| --- | --- | --- | --- | --- |
| 38,957 | 3,924 | 1,711 | 1,055 | 687 |

### Q-14_results.md

# Q-14 Results — Currey & Company (cci, org_id=161)
- **Query**: Q-14 — Customer Reorder Frequency
- **Period**: LTM (2025-06-16 to 2026-06-16)
- **Row count**: 20
- **Run date**: 2026-06-16


| customer_num | bill_to_company_name | ecat_order_count | ecat_gmv | first_ecat_order | last_ecat_order | avg_days_between_ecat_orders |
| --- | --- | --- | --- | --- | --- | --- |
| BAER 2 | BAER' S FURNITURE COMPANY | 105 | $160,324 | 2025-07-31 23:45:25 | 2026-05-29 18:25:23 | 2.90 |
| CLIVE D | CLIVE DANIEL HOME | 52 | $70,827 | 2025-06-17 18:44:02 | 2026-06-03 19:10:18 | 6.90 |
| RS INTL | ROBB & STUCKY INTERNATIONAL | 50 | $94,796 | 2025-07-15 00:18:17 | 2026-06-12 22:32:47 | 6.80 |
| LIBUMC | LIGHTING IN STYLE | 50 | $39,988 | 2025-07-10 23:44:56 | 2026-06-16 16:18:04 | 7 |
| AWELL | A WELL DRESSED HOME | 41 | $50,689 | 2025-06-26 17:38:18 | 2026-06-05 21:34:28 | 8.60 |
| 0003564 | TRIBUS DESIGN STUDIO | 41 | $94,994 | 2025-07-02 13:45:32 | 2026-05-22 17:42:11 | 8.10 |
| VITOCH | VITOCH INTERIORS | 33 | $33,792 | 2025-06-17 03:13:41 | 2026-06-12 14:44:36 | 11.30 |
| NTDTX | NORTH TEXAS DESIGN GROUP | 31 | $50,140 | 2025-06-20 14:29:07 | 2026-06-08 20:14:26 | 11.80 |
| ST LGT | METRO LIGHTING, ST LOUIS | 30 | $35,339 | 2025-07-25 17:35:07 | 2026-06-10 16:48:18 | 11 |
| DEC UNL | THE DECORATORS UNLIMITED | 28 | $33,119 | 2025-06-25 18:35:36 | 2026-04-20 15:25:12 | 11.10 |
| DWS | DESIGN WORKS STUDIO, INC. NC | 28 | $29,292 | 2025-07-02 05:53:19 | 2026-06-09 20:49:29 | 12.70 |
| 0003330 | BUNNY WILLIAMS HOME | 26 | $37,492 | 2025-06-20 14:32:13 | 2026-06-16 18:14:24 | 14.40 |
| LYTE | LYTEWORKS | 25 | $28,724 | 2025-06-17 15:52:08 | 2026-06-09 22:11:02 | 14.90 |
| PULTE | PULTE INTERIORS | 21 | $27,514 | 2025-07-12 00:00:10 | 2026-06-01 21:26:03 | 16.20 |
| KCID | KELLY CARON DESIGNS | 21 | $31,100 | 2025-07-01 16:47:06 | 2026-05-25 16:38:02 | 16.40 |
| VOSSDES | VOSS DESIGNS | 21 | $31,988 | 2025-06-21 00:24:41 | 2026-06-15 19:55:08 | 18 |
| 0015859 | FIRST COAST LIGHTING AND FANS | 20 | $37,499 | 2025-07-01 15:01:05 | 2026-05-19 14:08:04 | 16.90 |
| CHD 3 | CUSTOM HOME DECORATING | 20 | $19,020 | 2025-06-17 19:46:24 | 2026-05-08 12:58:55 | 17.10 |
| 0014980 | NAPLES LIGHTING & FAN DEPOT | 20 | $22,736 | 2025-06-26 19:55:49 | 2026-06-12 00:10:24 | 18.40 |
| MEDER | BLACK SHEEP INTERIORS | 19 | $25,383 | 2025-06-30 15:05:03 | 2026-04-17 19:04:54 | 16.20 |

### Q-14b_results.md

# Q-14b Results — Currey & Company (cci, org_id=161)
- **Query**: Q-14b — Account Velocity Deceleration Detection
- **Period**: LTM (2025-06-16 to 2026-06-16)
- **Row count**: 15
- **Run date**: 2026-06-16


| customer_bill_to_number | customer_bill_to_name | total_intervals | historical_avg_interval | recent_avg_interval | deceleration_ratio | annual_gmv |
| --- | --- | --- | --- | --- | --- | --- |
| LIGHTOP | LIGHTOPIA | 597 | 0.80 | 1.20 | 1.50 | $362,411 |
| 0005698 | POTTERY BARN | 887 | 0.50 | 0.90 | 1.80 | $353,653 |
| GOFRAN | GOODFORM FRANCE AND SON | 278 | 1.70 | 2.70 | 1.59 | $200,141 |
| THE CAR | THE CARROLL COMPANIES | 8 | 40.70 | 77 | 1.89 | $155,686 |
| LAM CO | LAMPS.COM | 406 | 1.20 | 2 | 1.67 | $143,508 |
| AMBERIN | AMBER INTERIORS | 276 | 1.70 | 2.70 | 1.59 | $139,431 |
| 0017963 | LIV DESIGN PARTNERS | 15 | 17.60 | 30.10 | 1.71 | $133,850 |
| UNITED | DIRECTBUY OPERATIONS LLC | 119 | 3.80 | 6.20 | 1.63 | $125,075 |
| DESINTL | DESIGNSOURCE INTERNATIONAL | 44 | 11 | 16.50 | 1.50 | $95,532 |
| CORKYS | CORKY'S FOOTWEAR INC. | 11 | 7.80 | 34.50 | 4.42 | $88,403 |
| BUT ELE | BUTLERS ELECTRIC SUPPLY | 30 | 6.80 | 10.30 | 1.51 | $87,727 |
| 0001338 | FISH OUT OF WATER DESIGNS | 5 | 11.70 | 174.50 | 14.91 | $85,015 |
| 0012008 | LIGHT HOUSE CO | 157 | 3 | 4.60 | 1.53 | $82,701 |
| 0010851 | STEVEN SHELL LIVING | 28 | 14 | 26.70 | 1.91 | $82,450 |
| ANT SAN | ANTHEM | 20 | 17.10 | 41.70 | 2.44 | $80,071 |

### Q-17_results.md

# Q-17 Results — Currey & Company (cci, org_id=161)
- **Query**: Q-17 — Dormant eCat Customers — Lapsed
- **Period**: LTM (2025-06-16 to 2026-06-16)
- **Row count**: 25
- **Run date**: 2026-06-16


| customer_num | customer_name | billing_state | last_ecat_order_date | historical_ecat_orders | historical_ecat_gmv |
| --- | --- | --- | --- | --- | --- |
| FURLAND | FURNITURELAND SOUTH | NC | 2026-02-20 01:33:15 | 10 | $105,944 |
| TAL | TALAMORE AT OAK TERRACE | PA | 2026-02-09 18:06:26 | 1 | $46,696 |
| 0021471 | FONDA LANDHOLDINGS AND DESIGN | WI | 2026-01-29 22:44:09 | 2 | $30,910 |
| 0021046 | Palette and Parlor | NC | 2025-09-06 20:09:50 | 1 | $28,897 |
| 0008629 | FLOOR CO LLC | MS | 2025-09-25 00:49:18 | 1 | $28,506 |
| 0011082 | INTERIOR MARKETING GROUP | NY | 2025-08-21 21:15:45 | 2 | $28,038 |
| 0009768 | NATHAN VANAGS DESIGN | FL | 2026-03-11 00:09:34 | 5 | $27,482 |
| CRE & D | CREATIVE INTERIORS AND DESIGN | WA | 2026-02-09 17:13:24 | 1 | $24,340 |
| 0006755 | SAVANNAH COLLEGE OF ART DESIGN | GA | 2025-10-06 17:23:06 | 3 | $22,627 |
| CORKYS | CORKY'S FOOTWEAR INC. | AR | 2025-10-15 15:50:22 | 1 | $20,616 |
| GRAC NC | GRACE DESIGN | NC | 2026-02-12 18:21:51 | 5 | $20,208 |
| JST NC | JST INTERIOR DESIGN | NC | 2025-11-21 20:58:46 | 1 | $19,625 |
| 0019845 | MIRROR LAKE INNN | NY | 2025-08-11 17:00:25 | 2 | $18,855 |
| LGT 1ST | LIGHTING FIRST | FL | 2026-02-20 15:08:42 | 2 | $18,344 |
| WHIRLY | WHIRLYGIG DESIGNS | NC | 2025-08-15 16:59:53 | 3 | $17,833 |
| CFI | CAROLINA FURNITURE & INTERIORS | SC | 2025-06-25 23:13:06 | 1 | $16,944 |
| ELEKTRA | ELEKTRA LIGHTS & FANS, INC. | WI | 2026-02-25 21:52:05 | 2 | $16,682 |
| SCB | SAYBROOK HOME | CT | 2025-08-27 15:47:32 | 1 | $16,576 |
| 0005339 | BRITANY SIMON DESIGN | AZ | 2025-11-06 15:55:20 | 1 | $16,310 |
| 0005879 | REFLECTIONS L & M | NJ | 2025-09-17 13:43:17 | 5 | $16,264 |
| DCI 2 | COLLUM DESIGNS | TX | 2026-03-10 21:42:49 | 9 | $16,215 |
| WILSON3 | WILSON LIGHTING - ST. LOUIS | MO | 2026-01-20 17:53:27 | 11 | $15,462 |
| 0010671 | COTTAGE & LOFT INTERIORS | FL | 2026-03-16 16:48:50 | 2 | $15,102 |
| LIT DIR | LIGHTS DIRECT | MO | 2026-02-18 21:09:42 | 7 | $14,780 |
| 0005509 | CREATIVE TONIC | TX | 2025-11-19 20:59:43 | 4 | $14,754 |

### Q-17_atrisk_results.md

# Q-17-atrisk Results — Currey & Company (cci, org_id=161)
- **Query**: Q-17-atrisk — Dormant eCat Customers — At-Risk
- **Period**: LTM (2025-06-16 to 2026-06-16)
- **Row count**: 20
- **Run date**: 2026-06-16


| customer_num | customer_name | billing_state | ecat_gmv_12mo | last_ecat_order_date | days_since_last_ecat_order |
| --- | --- | --- | --- | --- | --- |
| FURLAND | FURNITURELAND SOUTH | NC | $105,944 | 2026-02-20 01:33:15 | 116 |
| TAL | TALAMORE AT OAK TERRACE | PA | $46,696 | 2026-02-09 18:06:26 | 127 |
| 0021471 | FONDA LANDHOLDINGS AND DESIGN | WI | $30,910 | 2026-01-29 22:44:09 | 138 |
| 0021046 | Palette and Parlor | NC | $28,897 | 2025-09-06 20:09:50 | 283 |
| 0008629 | FLOOR CO LLC | MS | $28,506 | 2025-09-25 00:49:18 | 264 |
| 0011082 | INTERIOR MARKETING GROUP | NY | $28,038 | 2025-08-21 21:15:45 | 299 |
| 0009768 | NATHAN VANAGS DESIGN | FL | $27,482 | 2026-03-11 00:09:34 | 97 |
| CRE & D | CREATIVE INTERIORS AND DESIGN | WA | $24,340 | 2026-02-09 17:13:24 | 127 |
| 0006755 | SAVANNAH COLLEGE OF ART DESIGN | GA | $22,627 | 2025-10-06 17:23:06 | 253 |
| CORKYS | CORKY'S FOOTWEAR INC. | AR | $20,616 | 2025-10-15 15:50:22 | 244 |
| GRAC NC | GRACE DESIGN | NC | $20,208 | 2026-02-12 18:21:51 | 124 |
| JST NC | JST INTERIOR DESIGN | NC | $19,625 | 2025-11-21 20:58:46 | 207 |
| 0019845 | MIRROR LAKE INNN | NY | $18,855 | 2025-08-11 17:00:25 | 309 |
| LGT 1ST | LIGHTING FIRST | FL | $18,344 | 2026-02-20 15:08:42 | 116 |
| WHIRLY | WHIRLYGIG DESIGNS | NC | $17,833 | 2025-08-15 16:59:53 | 305 |
| CFI | CAROLINA FURNITURE & INTERIORS | SC | $16,944 | 2025-06-25 23:13:06 | 356 |
| ELEKTRA | ELEKTRA LIGHTS & FANS, INC. | WI | $16,682 | 2026-02-25 21:52:05 | 111 |
| SCB | SAYBROOK HOME | CT | $16,576 | 2025-08-27 15:47:32 | 293 |
| 0005339 | BRITANY SIMON DESIGN | AZ | $16,310 | 2025-11-06 15:55:20 | 222 |
| 0005879 | REFLECTIONS L & M | NJ | $16,264 | 2025-09-17 13:43:17 | 272 |

### Q-40_results.md

# Q-40 Results — Currey & Company (cci, org_id=161)
- **Query**: Q-40 — Regional Sales Distribution
- **Period**: LTM (2025-06-16 to 2026-06-16)
- **Row count**: 20
- **Run date**: 2026-06-16


| state | customer_count | ecat_order_count | ecat_gmv |
| --- | --- | --- | --- |
| FL | 220 | 810 | $1.6M |
| NC | 136 | 294 | $758,720 |
| TX | 180 | 369 | $648,598 |
| GA | 129 | 233 | $636,889 |
| SC | 76 | 269 | $536,389 |
| NY | 109 | 268 | $514,018 |
| AL | 79 | 150 | $385,175 |
| NJ | 76 | 177 | $347,808 |
| AZ | 73 | 164 | $333,657 |
| CA | 67 | 159 | $286,097 |
| PA | 43 | 98 | $234,200 |
| IL | 45 | 84 | $208,672 |
| TN | 39 | 67 | $153,383 |
| VA | 45 | 72 | $153,152 |
| MO | 21 | 83 | $143,483 |
| CT | 24 | 56 | $137,032 |
| MS | 25 | 54 | $135,547 |
| MA | 44 | 66 | $113,878 |
| KY | 16 | 45 | $104,464 |
| MD | 32 | 60 | $93,872 |

### Q-41_results.md

# Q-41 Results — Currey & Company (cci, org_id=161)
- **Query**: Q-41 — First-Time eCat Orderers — By Channel
- **Period**: LTM (2025-06-16 to 2026-06-16)
- **Row count**: 16
- **Run date**: 2026-06-16


| month | acquisition_channel | first_time_ecat_buyers |
| --- | --- | --- |
| 2025-03-01 | Rep-Acquired (iPad) | 45 |
| 2025-04-01 | Rep-Acquired (iPad) | 75 |
| 2025-05-01 | Rep-Acquired (iPad) | 77 |
| 2025-06-01 | Rep-Acquired (iPad) | 58 |
| 2025-07-01 | Rep-Acquired (iPad) | 62 |
| 2025-08-01 | Rep-Acquired (iPad) | 84 |
| 2025-09-01 | Rep-Acquired (iPad) | 85 |
| 2025-10-01 | Rep-Acquired (iPad) | 66 |
| 2025-11-01 | Rep-Acquired (iPad) | 76 |
| 2025-12-01 | Rep-Acquired (iPad) | 63 |
| 2026-01-01 | Rep-Acquired (iPad) | 53 |
| 2026-02-01 | Rep-Acquired (iPad) | 81 |
| 2026-03-01 | Rep-Acquired (iPad) | 90 |
| 2026-04-01 | Rep-Acquired (iPad) | 75 |
| 2026-05-01 | Rep-Acquired (iPad) | 64 |
| 2026-06-01 | Rep-Acquired (iPad) | 58 |

### Q-41_rep_results.md

# Q-41-rep Results — Currey & Company (cci, org_id=161)
- **Query**: Q-41-rep — First-Time eCat Orderers — By Rep
- **Period**: LTM (2025-06-16 to 2026-06-16)
- **Row count**: 43
- **Run date**: 2026-06-16


| rep | new_ecat_buyers_acquired |
| --- | --- |
| CC Dallas Showroom | 150 |
| Stacie Baker | 105 |
| Shephalli Jain | 58 |
| Lesley Blair | 54 |
| Stacey Chiavetta | 51 |
| Stewart Haviland | 49 |
| Russ Jones | 48 |
| Joanie Martin | 47 |
| Atlanta Showroom | 46 |
| Rip Nance | 41 |
| Kinshasa Floyd | 39 |
| Jodie Veeder | 36 |
| Betty Robbins | 34 |
| Michael  Mosko | 32 |
| Mindy McEntire | 28 |
| Randy Gould | 28 |
| Margarethe Martin | 28 |
| Carrie Haymore | 27 |
| Rob Nance | 26 |
| Kristy Orison | 20 |
| Sandy Glosson | 20 |
| Nancy Hubbard | 16 |
| Tanner Gould | 15 |
| Brigette Fontenot | 14 |
| Deborah Wilson | 13 |
| Patty Miller | 12 |
| Mary Miller | 8 |
| Tim Shelton | 8 |
| Carey Yount | 7 |
| Highpoint Showroom | 6 |
| Cindy Rogers | 6 |
| Lee Kram | 6 |
| Natalie Murphy | 5 |
| Ornella Avakian | 5 |
| Kristin Ireland | 4 |
| Jess Remillard | 4 |
| Eliza Brantley | 3 |
| Penny Gould | 3 |
| Beth Cousins | 3 |
| Sandy Nakatsu | 3 |
| Alexsis Lopez | 2 |
| Nicole Casanova | 1 |
| Vivi Mira-Culmer | 1 |

### Q-52_results.md

# Q-52 Results — Currey & Company (cci, org_id=161)
- **Query**: Q-52 — Customer-Level eCat Penetration
- **Period**: LTM (2025-06-16 to 2026-06-16)
- **Row count**: 0
- **Run date**: 2026-06-16


*(No data returned)*

### Q-53_results.md

# Q-53 Results — Currey & Company (cci, org_id=161)
- **Query**: Q-53 — Unactivated High-Value ERP Accounts
- **Period**: LTM (2025-06-16 to 2026-06-16)
- **Row count**: 0
- **Run date**: 2026-06-16


*(No data returned)*

### Q-54_results.md

# Q-54 Results — Currey & Company (cci, org_id=161)
- **Query**: Q-54 — Geographic eCat Penetration
- **Period**: LTM (2025-06-16 to 2026-06-16)
- **Row count**: 0
- **Run date**: 2026-06-16


*(No data returned)*

### Q-57_results.md

# Q-57 Results — Currey & Company (cci, org_id=161)
- **Query**: Q-57 — Cross-Sell Whitespace by Category
- **Period**: LTM (2025-06-16 to 2026-06-16)
- **Row count**: 0
- **Run date**: 2026-06-16


*(No data returned)*

### Q-66_results.md

# Q-66 Results — Currey & Company (cci, org_id=161)
- **Query**: Q-66 — Buyer-Within-Account Intelligence
- **Period**: LTM (2025-06-16 to 2026-06-16)
- **Row count**: 20
- **Run date**: 2026-06-16


| customer_bill_to_name | new_buyers | existing_buyers | new_buyer_orders | new_buyer_revenue | earliest_new_buyer |
| --- | --- | --- | --- | --- | --- |
| THE TREASURE CHEST | 1 | 0 | 1 | 175,944 | 2026-4-28 |
| ALERIE GARRETT | 1 | 0 | 1 | 112,423.50 | 2026-4-28 |
| ALEM DICKEY DESIGNED INTERIORS | 2 | 1 | 2 | 103,875 | 2026-4-26 |
| LILLIAN JAMES DESIGN GROUP | 2 | 1 | 3 | 93,019.40 | 2026-4-26 |
| J PEACH INTERIORS | 2 | 0 | 2 | 92,834.70 | 2026-4-25 |
| COLEY ELECTRIC & PLUMBING SUPP | 1 | 12 | 1 | 87,606 | 2026-6-13 |
| CROMWELL AUSTRALIA PTY LTD | 1 | 0 | 2 | 87,586.55 | 2026-4-26 |
| THE CARROLL COMPANIES | 1 | 1 | 1 | 86,950 | 2026-4-27 |
| FISH OUT OF WATER DESIGNS | 1 | 0 | 2 | 85,015 | 2026-4-6 |
| BAYSIDE INTERIORS | 1 | 0 | 1 | 75,210 | 2026-4-25 |
| ROOM AT THE BEACH | 2 | 0 | 2 | 70,978 | 2026-4-27 |
| METRY INTERIORS DBA I.C. | 3 | 0 | 3 | 70,464 | 2026-4-26 |
| BAY DESIGN | 2 | 1 | 3 | 66,560 | 2026-5-27 |
| VINEYARD BUILDING | 1 | 12 | 1 | 65,856 | 2026-6-13 |
| DEFINED INTERIORS | 1 | 0 | 1 | 63,048 | 2026-4-26 |
| JOHN RUDOLPH DESIGNS | 1 | 0 | 2 | 58,516 | 2026-5-4 |
| PONTON INTERIORS | 1 | 1 | 1 | 54,315 | 2026-4-26 |
| THREAD DESIGN GROUP | 1 | 0 | 2 | 54,215 | 2026-4-26 |
| FEATHERS CUSTOM FURNITURE, INC | 1 | 2 | 2 | 53,338 | 2026-4-1 |
| ECLECTIC HOME | 3 | 0 | 4 | 48,436 | 2026-4-13 |

### Q-67_results.md

# Q-67 Results — Currey & Company (cci, org_id=161)
- **Query**: Q-67 — Geographic Revenue Displacement
- **Period**: LTM (2025-06-16 to 2026-06-16)
- **Row count**: 25
- **Run date**: 2026-06-16


| state | prior_gmv | current_gmv | gmv_change_pct | current_customers | prior_customers | customer_change | current_orders |
| --- | --- | --- | --- | --- | --- | --- | --- |
| FL | $3.1M | $4.7M | 51.30 | 653 | 613 | 40 | 2,084 |
| GA | $1.6M | $2.5M | 52.60 | 313 | 316 | -3 | 1,480 |
| TX | $1.3M | $1.9M | 49 | 405 | 378 | 27 | 1,312 |
| NC | $1.1M | $1.8M | 73.70 | 347 | 266 | 81 | 942 |
| CA | $1.4M | $1.3M | -4.30 | 318 | 341 | -23 | 1,156 |
| NY | $580,732 | $943,398 | 62.40 | 219 | 187 | 32 | 723 |
| SC | $784,455 | $940,812 | 19.90 | 231 | 224 | 7 | 614 |
| TN | $469,253 | $794,703 | 69.40 | 195 | 150 | 45 | 486 |
| VA | $361,340 | $740,047 | 104.80 | 172 | 115 | 57 | 418 |
| AL | $580,916 | $670,345 | 15.40 | 149 | 136 | 13 | 332 |
| NJ | $409,506 | $640,486 | 56.40 | 159 | 138 | 21 | 465 |
| AZ | $512,207 | $617,981 | 20.70 | 113 | 135 | -22 | 317 |
| IL | $345,618 | $557,267 | 61.20 | 137 | 108 | 29 | 446 |
| PA | $352,462 | $510,682 | 44.90 | 143 | 137 | 6 | 379 |
| MA | $386,758 | $463,097 | 19.70 | 185 | 160 | 25 | 464 |
| OH | $320,707 | $438,275 | 36.70 | 132 | 104 | 28 | 299 |
| CO | $261,848 | $419,314 | 60.10 | 106 | 105 | 1 | 275 |
| MI | $254,301 | $344,229 | 35.40 | 86 | 77 | 9 | 250 |
| LA | $219,070 | $336,339 | 53.50 | 83 | 68 | 15 | 200 |
| IN | $186,722 | $309,703 | 65.90 | 65 | 62 | 3 | 161 |
| MD | $164,689 | $296,106 | 79.80 | 114 | 78 | 36 | 239 |
| KY | $182,516 | $284,838 | 56.10 | 64 | 49 | 15 | 130 |
| CT | $207,921 | $255,836 | 23 | 99 | 96 | 3 | 225 |
| UT | $393,616 | $255,658 | -35 | 84 | 79 | 5 | 184 |
| ON | $231,657 | $231,337 | -0.10 | 56 | 49 | 7 | 126 |

### Q-68_results.md

# Q-68 Results — Currey & Company (cci, org_id=161)
- **Query**: Q-68 — Spending Contraction Detection
- **Period**: LTM (2025-06-16 to 2026-06-16)
- **Row count**: 20
- **Run date**: 2026-06-16


| customer_bill_to_name | primary_state | customer_spend | peak_spend | gap_to_peak | current_vs_peak_pct | active_months |
| --- | --- | --- | --- | --- | --- | --- |
| HG BUYING CORP | TX | $58,282 | $260,270 | $201,988 | 22.40 | 2 |
| DESIGNSOURCE INTERNATIONAL | Unknown | $137,465 | $312,994 | $175,529 | 43.90 | 10 |
| WALT DISNEY WORLD COMPANY | FL | $1,785 | $168,232 | $166,447 | 1.10 | 3 |
| HOLIDAY BEACH DECOR | PA | $14,827 | $132,412 | $117,585 | 11.20 | 5 |
| THE SHOWROOM AT FURNITURE ROW | CO | $16,008 | $131,337 | $115,329 | 12.20 | 3 |
| AMANDA OWENS DESIGN INC | GA | $7,518 | $114,044 | $106,526 | 6.60 | 4 |
| HOM FURNITURE, INC. | MN | $50,590 | $151,849 | $101,259 | 33.30 | 12 |
| SOURCE | NV | $19,542 | $118,583 | $99,041 | 16.50 | 7 |
| ROOM AT THE BEACH | CA | $96,580 | $192,027 | $95,447 | 50.30 | 10 |
| HAVERTY'S FURNITURE COMPANIES | VA | $190,898 | $279,944 | $89,046 | 68.20 | 13 |
| THE BRASS BED | AL | $26,668 | $115,297 | $88,629 | 23.10 | 2 |
| KRISTA WATTERWORTH DSGN STUDIO | FL | $37,491 | $125,876 | $88,384 | 29.80 | 9 |
| GREEN GATES MARKET | AL | $9,291 | $92,519 | $83,228 | 10 | 3 |
| CONSTRUCTION RESOURCES COMPANY | GA | $26,791 | $110,003 | $83,213 | 24.40 | 9 |
| JOSHUA G YOUNGNER INTERIORS | GA | $9,285 | $90,640 | $81,355 | 10.20 | 2 |
| A PROPER GARDEN | OH | $10,189 | $88,180 | $77,991 | 11.60 | 2 |
| TABLE AND CHAIR SHOP | FL | $17,552 | $95,219 | $77,667 | 18.40 | 7 |
| FERWERDA INTERIOR DESIGN | FL | $1,872 | $77,509 | $75,637 | 2.40 | 3 |
| CUVEE DESIGN & DEVELOPMENT | CO | $1,424 | $76,538 | $75,114 | 1.90 | 1 |
| LIFESTYLES STORES, INC. | OK | $28,687 | $102,468 | $73,781 | 28 | 11 |

### Q-ORG-DECAY_results.md

# Q-ORG-DECAY Results — Currey & Company (cci, org_id=161)
- **Query**: Q-ORG-DECAY — Account Reorder Decay Detection
- **Period**: LTM (2025-06-16 to 2026-06-16)
- **Row count**: 5
- **Run date**: 2026-06-16


| customer_num | customer_name | state | ltm_orders | ltm_gmv | last_order | days_since_last | avg_days_between | decay_ratio |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| FURLAND | FURNITURELAND SOUTH | NC | 10 | $105,944 | 2026-02-20 01:33:15 | 116 | 33.70 | 3.40 |
| 0003564 | TRIBUS DESIGN STUDIO | SC | 41 | $94,994 | 2026-05-22 17:42:11 | 25 | 8.90 | 2.80 |
| DEC UNL | THE DECORATORS UNLIMITED | FL | 28 | $33,119 | 2026-04-20 15:25:12 | 57 | 12.60 | 4.50 |
| MEDER | BLACK SHEEP INTERIORS | GA | 19 | $25,383 | 2026-04-17 19:04:54 | 60 | 16.90 | 3.60 |
| DESSPEC | DESIGN SPECIFICATIONS, INC. | FL | 17 | $31,485 | 2026-04-09 17:56:06 | 68 | 26.90 | 2.50 |

### Q-ORG-DECAY_items_results.md

# Q-ORG-DECAY-items Results — Currey & Company (cci, org_id=161)
- **Query**: Q-ORG-DECAY-items — Item-Level Reorder Decay
- **Period**: LTM (2025-06-16 to 2026-06-16)
- **Row count**: 0
- **Run date**: 2026-06-16


*(No data returned)*

### Q-ORG-NBP_results.md

# Q-ORG-NBP Results — Currey & Company (cci, org_id=161)
- **Query**: Q-ORG-NBP — Next Best Product — Collaborative Filtering
- **Period**: LTM (2025-06-16 to 2026-06-16)
- **Row count**: 50
- **Run date**: 2026-06-16


| customer_code | customer_name | customer_ltm | anchor_item | anchor_desc | suggested_item | suggested_desc | co_purchase_customers |
| --- | --- | --- | --- | --- | --- | --- | --- |
| FURLAND | FURNITURELAND SOUTH | 436,906.52 | 9000-0135 | Nottaway Large Bronze Chandelier | 9000-0143 | Nottaway Small Bronze Chandelier | 77 |
| SAFAVIE | SAFAVIEH HOME & CARPET | 210,230.06 | 9000-0143 | Nottaway Small Bronze Chandelier | 9000-0135 | Nottaway Large Bronze Chandelier | 77 |
| GOFRAN | GOODFORM FRANCE AND SON | 200,141.44 | 9000-0135 | Nottaway Large Bronze Chandelier | 9000-0143 | Nottaway Small Bronze Chandelier | 77 |
| 0003564 | TRIBUS DESIGN STUDIO | 151,892.32 | 9000-0143 | Nottaway Small Bronze Chandelier | 9000-0135 | Nottaway Large Bronze Chandelier | 77 |
| LLGA | LEGACY LIGHTING | 146,557.19 | 9000-0135 | Nottaway Large Bronze Chandelier | 9000-0143 | Nottaway Small Bronze Chandelier | 77 |
| SHADES | SHADES OF LIGHT | 142,258.40 | 9000-0135 | Nottaway Large Bronze Chandelier | 9000-0143 | Nottaway Small Bronze Chandelier | 77 |
| AMBERIN | AMBER INTERIORS | 139,431.23 | 9000-0135 | Nottaway Large Bronze Chandelier | 9000-0143 | Nottaway Small Bronze Chandelier | 77 |
| NRIIL | LUXE DECOR | 137,206 | 9000-0135 | Nottaway Large Bronze Chandelier | 9000-0143 | Nottaway Small Bronze Chandelier | 77 |
| 0004257 | HEDGEAPPLE | 131,097.31 | 9000-0135 | Nottaway Large Bronze Chandelier | 9000-0143 | Nottaway Small Bronze Chandelier | 77 |
| LAMPS + | LAMPS PLUS | 981,911.75 | 9000-0135 | Nottaway Large Bronze Chandelier | 9267 | Saxon Large Black Chandelier | 64 |
| FURLAND | FURNITURELAND SOUTH | 436,906.52 | 9000-0135 | Nottaway Large Bronze Chandelier | 9267 | Saxon Large Black Chandelier | 64 |
| CROMWEL | CROMWELL AUSTRALIA PTY LTD | 261,187.92 | 9267 | Saxon Large Black Chandelier | 9000-0135 | Nottaway Large Bronze Chandelier | 64 |
| SAFAVIE | SAFAVIEH HOME & CARPET | 210,230.06 | 9267 | Saxon Large Black Chandelier | 9000-0135 | Nottaway Large Bronze Chandelier | 64 |
| 0010221 | IVY HOME | 204,293.28 | 9267 | Saxon Large Black Chandelier | 9000-0135 | Nottaway Large Bronze Chandelier | 64 |
| GRAHAMS | GRAHAM'S LIGHTING - FRANKLIN | 172,325.80 | 9000-0135 | Nottaway Large Bronze Chandelier | 9267 | Saxon Large Black Chandelier | 64 |
| WILSON | WILSON LIGHTING - OVERLAND PRK | 170,624.61 | 9000-0135 | Nottaway Large Bronze Chandelier | 9267 | Saxon Large Black Chandelier | 64 |
| 0009327 | MCGEE & CO | 158,865.14 | 9000-0135 | Nottaway Large Bronze Chandelier | 9267 | Saxon Large Black Chandelier | 64 |
| LLGA | LEGACY LIGHTING | 146,557.19 | 9000-0135 | Nottaway Large Bronze Chandelier | 9267 | Saxon Large Black Chandelier | 64 |
| LAM CO | LAMPS.COM | 143,507.72 | 9000-0135 | Nottaway Large Bronze Chandelier | 9267 | Saxon Large Black Chandelier | 64 |
| SHADES | SHADES OF LIGHT | 142,258.40 | 9000-0135 | Nottaway Large Bronze Chandelier | 9267 | Saxon Large Black Chandelier | 64 |
| VAL LIG | VALLEY LIGHT GALLERY | 128,761.49 | 9000-0135 | Nottaway Large Bronze Chandelier | 9267 | Saxon Large Black Chandelier | 64 |
| LAMPS + | LAMPS PLUS | 981,911.75 | 9000-0135 | Nottaway Large Bronze Chandelier | 9000-0574 | Daze Medium Pendant | 53 |
| FURLAND | FURNITURELAND SOUTH | 436,906.52 | 9000-0135 | Nottaway Large Bronze Chandelier | 9000-0574 | Daze Medium Pendant | 53 |
| 0005698 | POTTERY BARN | 353,653.38 | 9000-0574 | Daze Medium Pendant | 9000-0135 | Nottaway Large Bronze Chandelier | 53 |
| 0011923 | LULU AND GEORGIA | 329,103.61 | 9000-0574 | Daze Medium Pendant | 9000-0135 | Nottaway Large Bronze Chandelier | 53 |
| SAFAVIE | SAFAVIEH HOME & CARPET | 210,230.06 | 9000-0574 | Daze Medium Pendant | 9000-0135 | Nottaway Large Bronze Chandelier | 53 |
| 0010221 | IVY HOME | 204,293.28 | 9000-0574 | Daze Medium Pendant | 9000-0135 | Nottaway Large Bronze Chandelier | 53 |
| 0009681 | DANIEL HOUSE CLUB | 203,550.14 | 9000-0135 | Nottaway Large Bronze Chandelier | 9000-0574 | Daze Medium Pendant | 53 |
| DOM EL | DOMINION ELECTRIC | 172,620.73 | 9000-0135 | Nottaway Large Bronze Chandelier | 9000-0574 | Daze Medium Pendant | 53 |
| WILSON | WILSON LIGHTING - OVERLAND PRK | 170,624.61 | 9000-0135 | Nottaway Large Bronze Chandelier | 9000-0574 | Daze Medium Pendant | 53 |
| 0009327 | MCGEE & CO | 158,865.14 | 9000-0135 | Nottaway Large Bronze Chandelier | 9000-0574 | Daze Medium Pendant | 53 |
| LLGA | LEGACY LIGHTING | 146,557.19 | 9000-0135 | Nottaway Large Bronze Chandelier | 9000-0574 | Daze Medium Pendant | 53 |
| NRIIL | LUXE DECOR | 137,206 | 9000-0135 | Nottaway Large Bronze Chandelier | 9000-0574 | Daze Medium Pendant | 53 |
| ASBURY1 | ASBURY'S | 134,409.42 | 9000-0135 | Nottaway Large Bronze Chandelier | 9000-0574 | Daze Medium Pendant | 53 |
| 0017963 | LIV DESIGN PARTNERS | 133,849.90 | 9000-0574 | Daze Medium Pendant | 9000-0135 | Nottaway Large Bronze Chandelier | 53 |
| 0004257 | HEDGEAPPLE | 131,097.31 | 9000-0135 | Nottaway Large Bronze Chandelier | 9000-0574 | Daze Medium Pendant | 53 |
| VAL LIG | VALLEY LIGHT GALLERY | 128,761.49 | 9000-0135 | Nottaway Large Bronze Chandelier | 9000-0574 | Daze Medium Pendant | 53 |
| LAMPS + | LAMPS PLUS | 981,911.75 | 9000-0750 | Daze Large Pendant | 9000-0574 | Daze Medium Pendant | 52 |
| FURLAND | FURNITURELAND SOUTH | 436,906.52 | 9000-0750 | Daze Large Pendant | 9000-0574 | Daze Medium Pendant | 52 |
| KAT KUO | KATHY KUO DESIGNS | 371,331.06 | 9000-0135 | Nottaway Large Bronze Chandelier | 9873 | Brussels Black Chandelier | 52 |
| LIGHTOP | LIGHTOPIA | 362,410.73 | 9000-0574 | Daze Medium Pendant | 9000-0750 | Daze Large Pendant | 52 |
| 0005698 | POTTERY BARN | 353,653.38 | 9873 | Brussels Black Chandelier | 9000-0135 | Nottaway Large Bronze Chandelier | 52 |
| GLOBE | GLOBE LIGHTING | 226,404.96 | 9000-0135 | Nottaway Large Bronze Chandelier | 9873 | Brussels Black Chandelier | 52 |
| 0009681 | DANIEL HOUSE CLUB | 203,550.14 | 9000-0750 | Daze Large Pendant | 9000-0574 | Daze Medium Pendant | 52 |
| LGT INC | LIGHTING INC | 182,461.76 | 9000-0750 | Daze Large Pendant | 9000-0574 | Daze Medium Pendant | 52 |
| HAV 001 | HAVERTY'S FURNITURE COMPANIES | 176,323.98 | 9000-0750 | Daze Large Pendant | 9000-0574 | Daze Medium Pendant | 52 |
| DOM EL | DOMINION ELECTRIC | 172,620.73 | 9000-0750 | Daze Large Pendant | 9000-0574 | Daze Medium Pendant | 52 |
| DOM EL | DOMINION ELECTRIC | 172,620.73 | 9000-0135 | Nottaway Large Bronze Chandelier | 9873 | Brussels Black Chandelier | 52 |
| GRAHAMS | GRAHAM'S LIGHTING - FRANKLIN | 172,325.80 | 9000-0135 | Nottaway Large Bronze Chandelier | 9873 | Brussels Black Chandelier | 52 |
| WILSON | WILSON LIGHTING - OVERLAND PRK | 170,624.61 | 9000-0135 | Nottaway Large Bronze Chandelier | 9873 | Brussels Black Chandelier | 52 |

### Q-ORG-CONTRACTION_results.md

# Q-ORG-CONTRACTION Results — Currey & Company (cci, org_id=161)
- **Query**: Q-ORG-CONTRACTION — Account Spending Contraction & Displacement
- **Period**: LTM (2025-06-16 to 2026-06-16)
- **Row count**: 25
- **Run date**: 2026-06-16


| customer_code | customer_name | state | total_ltm | total_prior | total_yoy_pct | ecat_ltm | ecat_prior | ecat_yoy_pct | signal_type |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 0014861 | BEYOND INC | UT | 70,749.44 | 305,929.11 | -76.90 | 0 | 0 | — | CONTRACTING |
| DESINTL | DESIGNSOURCE INTERNATIONAL | NC | 95,532.35 | 327,412.39 | -70.80 | 0 | 0 | — | CONTRACTING |
| 0005698 | POTTERY BARN | MS | 353,653.38 | 551,277.55 | -35.80 | 0 | 0 | — | CONTRACTING |
| LAM CO | LAMPS.COM | PA | 143,507.72 | 325,282.42 | -55.90 | 0 | 0 | — | CONTRACTING |
| ACCOM | YVONNE WANG DESIGNS | WI | 195,368.23 | 324,148.89 | -39.70 | 0 | 0 | — | CONTRACTING |
| 0018034 | LILLIAN JAMES DESIGN GROUP | AZ | 128,001.74 | 572.30 | 22,266.20 | 0 | 485 | -100 | COMPETITIVE_DISPLACEMENT |
| HAV 001 | HAVERTY'S FURNITURE COMPANIES | GA | 176,323.98 | 287,995.88 | -38.80 | 0 | 0 | — | CONTRACTING |
| SMITHE | WALTER E SMITHE | IL | 193,393.87 | 290,435.35 | -33.40 | 3,402 | 0 | — | CONTRACTING |
| RS INTL | ROBB & STUCKY INTERNATIONAL | FL | 273,428.54 | 180,285.27 | 51.70 | 94,796.40 | 118,147.93 | -19.80 | COMPETITIVE_DISPLACEMENT |
| INTL DE | INTERNATIONAL DESIGN SOURCE | FL | 118,495.50 | 202,384.73 | -41.50 | 0 | 0 | — | CONTRACTING |
| WIL | WILSON LIGHTING OF NAPLES | FL | 181,715.63 | 255,788.60 | -29 | 37,269.60 | 22,523.17 | 65.50 | CONTRACTING |
| SHADES | SHADES OF LIGHT | VA | 142,258.40 | 213,485.39 | -33.40 | 0 | 0 | — | CONTRACTING |
| 0001316 | KRISTA WATTERWORTH DSGN STUDIO | FL | 43,979.49 | 115,002.24 | -61.80 | 36,793.96 | 48,311.97 | -23.80 | CONTRACTING |
| DAVANT | DIANNE DAVANT INTERIORS | NC | 53,330.37 | 123,086.90 | -56.70 | 2,116.60 | 2,971.60 | -28.80 | CONTRACTING |
| HGB HOM | HG BUYING CORP | MA | 43,262.51 | 112,222 | -61.40 | 0 | 0 | — | CONTRACTING |
| 0019345 | LITTLE MOUNTAIN HOME | SC | 100,149.96 | 35,277.05 | 183.90 | 1,884 | 2,384 | -21 | COMPETITIVE_DISPLACEMENT |
| 0012926 | DEFINED INTERIORS | FL | 76,768.80 | 11,982.36 | 540.70 | 0 | 9,030 | -100 | COMPETITIVE_DISPLACEMENT |
| UN LITE | UNION LIGHTING | QC | 93,075.13 | 157,771.44 | -41 | 1,392 | 27,063.65 | -94.90 | CONTRACTING |
| MCLAIN | KIM MCLAIN INTERIORS | LA | 95,874.20 | 156,062.02 | -38.60 | 0 | 7,206 | -100 | CONTRACTING |
| MATTER | MATTER BROTHERS  FURNITURE | FL | 102,707.96 | 161,165.62 | -36.30 | 26,390.40 | 44,080 | -40.10 | CONTRACTING |
| 0004292 | JMT INTERIORS | FL | 59,911.39 | 1,816.56 | 3,198.10 | 0 | 1,566 | -100 | COMPETITIVE_DISPLACEMENT |
| ZZACCOM | WATTS HUMPHREY | TX | 87,333.01 | 144,821.24 | -39.70 | 5,824 | 739.97 | 687.10 | CONTRACTING |
| USA | US DEPARTMENT OF STATE*DNMS | VA | 37,510 | 94,895.99 | -60.50 | 0 | 0 | — | CONTRACTING |
| COL LGT | CONSTRUCTION RESOURCES COMPANY | GA | 29,127.34 | 85,178.78 | -65.80 | 0 | 8,733.60 | -100 | CONTRACTING |
| 0006253 | CASUAL ELEGANCE DESIGNS | NC | 102,196.22 | 46,382.41 | 120.30 | 3,220 | 13,313.94 | -75.80 | COMPETITIVE_DISPLACEMENT |

### Q-ORG-VELOCITY_results.md

# Q-ORG-VELOCITY Results — Currey & Company (cci, org_id=161)
- **Query**: Q-ORG-VELOCITY — Account Quarterly Velocity Trajectory
- **Period**: LTM (2025-06-16 to 2026-06-16)
- **Row count**: 15
- **Run date**: 2026-06-16


| customer_code | customer_name | accel_quarters | peak_quarter_revenue | max_qoq | trajectory |
| --- | --- | --- | --- | --- | --- |
| FURLAND | FURNITURELAND SOUTH | 2 | 139,458.28 | 97.80 | [{'quarter': '2025-07-01', 'revenue': 139458.28, 'qoq_pct': 70.2}, {'quarter': '2025-10-01', 'revenue': 52229.4, 'qoq_pct': -62.5}, {'quarter': '2026-01-01', 'revenue': 103300.04, 'qoq_pct': 97.8}, {'quarter': '2026-04-01', 'revenue': 126422.8, 'qoq_pct': 22.4}] |
| CAI | CAI DESIGNS | 2 | 132,167.75 | 102.90 | [{'quarter': '2025-07-01', 'revenue': 61333.09, 'qoq_pct': -44.0}, {'quarter': '2025-10-01', 'revenue': 103610.67, 'qoq_pct': 68.9}, {'quarter': '2026-01-01', 'revenue': 65149.39, 'qoq_pct': -37.1}, {'quarter': '2026-04-01', 'revenue': 132167.75, 'qoq_pct': 102.9}] |
| PARK CO | WESTEND PROPERTIES LTD | 2 | 112,800.97 | 403.70 | [{'quarter': '2025-07-01', 'revenue': 22666.97, 'qoq_pct': 184.2}, {'quarter': '2025-10-01', 'revenue': 22284.96, 'qoq_pct': -1.7}, {'quarter': '2026-01-01', 'revenue': 112245.56, 'qoq_pct': 403.7}, {'quarter': '2026-04-01', 'revenue': 112800.97, 'qoq_pct': 0.5}] |
| 0018034 | LILLIAN JAMES DESIGN GROUP | 4 | 110,380.16 | 934.30 | [{'quarter': '2025-07-01', 'revenue': 2329.32, 'qoq_pct': 307.0}, {'quarter': '2025-10-01', 'revenue': 4620.48, 'qoq_pct': 98.4}, {'quarter': '2026-01-01', 'revenue': 10671.78, 'qoq_pct': 131.0}, {'quarter': '2026-04-01', 'revenue': 110380.16, 'qoq_pct': 934.3}] |
| THE CAR | THE CARROLL COMPANIES | 2 | 107,670.30 | 43,496.50 | [{'quarter': '2025-10-01', 'revenue': 47768.25, 'qoq_pct': 1943.7}, {'quarter': '2026-01-01', 'revenue': 246.97, 'qoq_pct': -99.5}, {'quarter': '2026-04-01', 'revenue': 107670.3, 'qoq_pct': 43496.5}] |
| 0016744 | MELISSA FISCHER INTERIORS | 2 | 103,962.72 | 5,381 | [{'quarter': '2025-07-01', 'revenue': 103962.72, 'qoq_pct': 5381.0}, {'quarter': '2025-10-01', 'revenue': 1019.52, 'qoq_pct': -99.0}, {'quarter': '2026-01-01', 'revenue': 23477.28, 'qoq_pct': 2202.8}] |
| CROMWEL | CROMWELL AUSTRALIA PTY LTD | 2 | 100,867.84 | 418.20 | [{'quarter': '2025-07-01', 'revenue': 19463.64, 'qoq_pct': -79.4}, {'quarter': '2025-10-01', 'revenue': 100867.84, 'qoq_pct': 418.2}, {'quarter': '2026-01-01', 'revenue': 34355.42, 'qoq_pct': -65.9}, {'quarter': '2026-04-01', 'revenue': 96668.63, 'qoq_pct': 181.4}] |
| WYNNDES | WYNN DESIGN & DEVELOPMENT | 2 | 99,534 | 1,773.90 | [{'quarter': '2026-01-01', 'revenue': 19334.0, 'qoq_pct': 1773.9}, {'quarter': '2026-04-01', 'revenue': 99534.0, 'qoq_pct': 414.8}] |
| RS INTL | ROBB & STUCKY INTERNATIONAL | 2 | 96,623 | 187 | [{'quarter': '2025-07-01', 'revenue': 33671.0, 'qoq_pct': 109.2}, {'quarter': '2025-10-01', 'revenue': 96623.0, 'qoq_pct': 187.0}, {'quarter': '2026-01-01', 'revenue': 70869.38, 'qoq_pct': -26.7}, {'quarter': '2026-04-01', 'revenue': 72265.16, 'qoq_pct': 2.0}] |
| SAFAVIE | SAFAVIEH HOME & CARPET | 2 | 91,041.50 | 128.10 | [{'quarter': '2025-07-01', 'revenue': 19378.65, 'qoq_pct': -64.1}, {'quarter': '2025-10-01', 'revenue': 44200.87, 'qoq_pct': 128.1}, {'quarter': '2026-01-01', 'revenue': 54935.84, 'qoq_pct': 24.3}, {'quarter': '2026-04-01', 'revenue': 91041.5, 'qoq_pct': 65.7}] |
| BENWEST | RYMAN HOSPITALITY PROPERTIES, INC | 2 | 85,705.31 | 1,915.30 | [{'quarter': '2025-07-01', 'revenue': 4252.69, 'qoq_pct': 193.0}, {'quarter': '2025-10-01', 'revenue': 85705.31, 'qoq_pct': 1915.3}, {'quarter': '2026-01-01', 'revenue': 21589.98, 'qoq_pct': -74.8}, {'quarter': '2026-04-01', 'revenue': 12253.73, 'qoq_pct': -43.2}] |
| LEX FUR | LEXINGTON FURNITURE | 2 | 81,451.22 | 4,196 | [{'quarter': '2025-07-01', 'revenue': 81451.22, 'qoq_pct': 4196.0}, {'quarter': '2025-10-01', 'revenue': 1138.48, 'qoq_pct': -98.6}, {'quarter': '2026-01-01', 'revenue': 4448.0, 'qoq_pct': 290.7}] |
| HOS PUR | HOSPITALITY PURVEYORS LLC | 2 | 80,327.68 | 1,084.50 | [{'quarter': '2025-07-01', 'revenue': 14041.0, 'qoq_pct': -60.8}, {'quarter': '2025-10-01', 'revenue': 1363.0, 'qoq_pct': -90.3}, {'quarter': '2026-01-01', 'revenue': 16144.88, 'qoq_pct': 1084.5}, {'quarter': '2026-04-01', 'revenue': 80327.68, 'qoq_pct': 397.5}] |
| BAY DES | BAY DESIGN | 3 | 78,912.68 | 924.90 | [{'quarter': '2025-07-01', 'revenue': 824.0, 'qoq_pct': -72.7}, {'quarter': '2025-10-01', 'revenue': 8444.8, 'qoq_pct': 924.9}, {'quarter': '2026-01-01', 'revenue': 12753.4, 'qoq_pct': 51.0}, {'quarter': '2026-04-01', 'revenue': 78912.68, 'qoq_pct': 518.8}] |
| WILSON | WILSON LIGHTING - OVERLAND PRK | 2 | 77,581.30 | 616.10 | [{'quarter': '2025-07-01', 'revenue': 24936.53, 'qoq_pct': -11.3}, {'quarter': '2025-10-01', 'revenue': 39301.18, 'qoq_pct': 57.6}, {'quarter': '2026-01-01', 'revenue': 10833.32, 'qoq_pct': -72.4}, {'quarter': '2026-04-01', 'revenue': 77581.3, 'qoq_pct': 616.1}] |

### Q-ORG-STOCKOUT_results.md

# Q-ORG-STOCKOUT Results — Currey & Company (cci, org_id=161)
- **Query**: Q-ORG-STOCKOUT — Stock-Out Impact with Customer Mapping
- **Period**: LTM (2025-06-16 to 2026-06-16)
- **Row count**: 20
- **Run date**: 2026-06-16


| item_number | long_description | collection_code | ltm_revenue | ltm_units | qty_on_backorder | next_scheduled_receipt_date | top_customers | alternatives |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 6000-1115 | Dossier Desk Lamp | — | — | — | — | 2026-9-14 | [{'customer': "REID'S FINE FURNISHINGS", 'revenue': None}, {'customer': 'ACCOMMODATION ACCOUNT', 'revenue': None}] | — |
| 4000-0285 | Spalzato Demi-Lune Console Table | — | — | — | — | 2026-8-15 | [{'customer': 'ACP HOME INTERIORS', 'revenue': None}, {'customer': 'BRUMBAUGHS', 'revenue': None}] | — |
| 3000-0346 | Virtuosity Bar Cabinet | — | — | — | — | 2026-7-16 | [{'customer': 'HEARTH AND SOUL', 'revenue': None}, {'customer': 'KUDZU AND COMPANY', 'revenue': None}, {'customer': "O'SHEA AND CO", 'revenue': None}, {'customer': 'THE CHANDLERY', 'revenue': None}, {'customer': 'ACCESSORIES, ETC - SAVANNAH', 'revenue': None}] | — |
| 1200-0191 | Phonecian Large Blue Vase | — | — | — | — | 2026-12-13 | [{'customer': 'LUCKY LADY', 'revenue': None}, {'customer': 'ANNA HISLOP HOME', 'revenue': None}, {'customer': 'INTERIOR MOTIVES', 'revenue': None}] | — |
| 5000-0318 | Brayden Double-Light Wall Sconce | — | — | — | — | 2026-12-13 | [{'customer': 'PARKER AND PARKER DESIGN', 'revenue': None}, {'customer': 'BROOKS AND COLLIER', 'revenue': None}, {'customer': 'WILKINSON SUPPLY CO', 'revenue': None}, {'customer': 'KUDZU AND COMPANY', 'revenue': None}, {'customer': 'SOLAS LIGHTING AND DESIGN', 'revenue': None}, {'customer': 'LIDDON FURNITURE COMPANY', 'revenue': None}, {'customer': 'RED DOOR INTERIORS', 'revenue': None}, {'customer': 'MEGHAN BLUM INTERIORS', 'revenue': None}] | — |
| 6000-1089 | Betel Nut White Table Lamp | — | — | — | — | 2026-12-13 | [{'customer': 'EAST END INTERIORS', 'revenue': None}] | — |
| 9000-0824 | Denison Medium White Lantern | — | — | — | — | 2026-12-13 | [{'customer': 'CAITLIN KAH INTERIORS', 'revenue': None}, {'customer': 'BEATA BUHL INTERIORS', 'revenue': None}] | — |
| 6022 | Sailaway White Table Lamp | — | — | — | — | 2026-12-13 | [{'customer': 'MAD RIVER', 'revenue': None}, {'customer': "GMJ dba ROOSTER'S NEST", 'revenue': None}, {'customer': "BETHANY O'NEIL INTERIORS", 'revenue': None}, {'customer': 'COLLINS & DUPONT INTERIORS', 'revenue': None}] | — |
| 1200-1169 | Macchiato Vessel | — | — | — | — | 2026-8-15 | [{'customer': 'COSSART DESIGN', 'revenue': None}, {'customer': 'ANGELA NOLFI AND CO', 'revenue': None}, {'customer': 'BROOKS AND COLLIER', 'revenue': None}, {'customer': 'INTERIOR MOTIVES', 'revenue': None}, {'customer': 'ADCOCK FURNITURE', 'revenue': None}, {'customer': 'CAI DESIGNS', 'revenue': None}, {'customer': 'GREEN FRONT FURNITURE', 'revenue': None}, {'customer': 'HOUSE DRESSING', 'revenue': None}, {'customer': 'INTERIOR PHILOSOPHY', 'revenue': None}, {'customer': 'LADCO', 'revenue': None}, {'customer': 'MECOX GARDENS', 'revenue': None}, {'customer': 'PRIMITIVES FURNITURE & ACCESSORIES', 'revenue': None}, {'customer': 'SOUTHEASTERN GALLERIES', 'revenue': None}, {'customer': 'SEDLAK INTERIORS', 'revenue': None}, {'customer': 'VERDALEE', 'revenue': None}] | — |
| 9742 | Longhope Rectangular Chandelier | — | — | — | — | 2026-12-13 | [{'customer': 'LUXE HOME COMPANY', 'revenue': None}] | — |
| 6000-1120 | Blanche Table Lamp | — | — | — | — | 2026-12-13 | [{'customer': "BRAGG'S OF HUNTSVILLE", 'revenue': None}, {'customer': 'EAST END INTERIORS', 'revenue': None}, {'customer': 'MATTER BROTHERS  FURNITURE', 'revenue': None}] | — |
| 6700-0029 | Springe Ivory Cordless Table Lamp | — | — | — | — | 2026-9-14 | [{'customer': 'FIVE WEST INTERIORS', 'revenue': None}, {'customer': 'HOLIDAY BEACH DECOR', 'revenue': None}, {'customer': "O'SHEA AND CO", 'revenue': None}, {'customer': 'DECORATIVE CIRCLE', 'revenue': None}, {'customer': 'GREEN FRONT FURNITURE', 'revenue': None}, {'customer': 'UP COUNTRY HOME', 'revenue': None}] | — |
| 1200-1167 | Sylva Medium White Vase | — | — | — | — | 2026-8-15 | [{'customer': 'ACCENTS FOR LIVING', 'revenue': None}, {'customer': 'HOME OUTFITTERS', 'revenue': None}, {'customer': 'LADCO', 'revenue': None}, {'customer': 'VERDALEE', 'revenue': None}] | — |
| 6000-1095 | Uroko Table Lamp | — | — | — | — | 2026-7-16 | [{'customer': 'J F FABRICS', 'revenue': None}, {'customer': 'LOST CREEK RANCH', 'revenue': None}, {'customer': 'MATTER BROTHERS  FURNITURE', 'revenue': None}] | — |
| 9000-1483 | Brayden Chandelier | — | — | — | — | 2026-12-13 | [{'customer': 'LIDDON FURNITURE COMPANY', 'revenue': None}, {'customer': 'BAKER DESIGN GROUP', 'revenue': None}, {'customer': "GRAHAM'S LIGHTING  - MEMPHIS", 'revenue': None}, {'customer': "MAGGIE'S OF MADISON", 'revenue': None}, {'customer': "MARGUERITE'S LINENS & LUXURIES", 'revenue': None}, {'customer': 'RYSERS FLOORING', 'revenue': None}] | — |
| 9000-1484 | Faraday Chandelier | — | — | — | — | 2026-12-13 | [{'customer': 'DANA MCKENNA DESIGNS', 'revenue': None}, {'customer': 'STEVEN SHELL LIVING', 'revenue': None}, {'customer': 'INTERIOR MOTIVES', 'revenue': None}, {'customer': 'MILIEU AND YOU', 'revenue': None}, {'customer': 'TWENTY-TWO FIFTY INTERIORS', 'revenue': None}, {'customer': 'ACCENTS FOR LIVING', 'revenue': None}, {'customer': 'BELLISSIMO', 'revenue': None}, {'customer': 'CARTER & COMPANY', 'revenue': None}, {'customer': 'GADSDEN LIGHTING SHOWROOM', 'revenue': None}] | — |
| 9000-1453 | Grasmere Chandelier | — | — | — | — | 2026-7-16 | [{'customer': 'LITTLE MOUNTAIN HOME', 'revenue': None}, {'customer': 'LIGHTING INC', 'revenue': None}] | — |
| 8000-0192 | Cipher Floor Lamp | — | — | — | — | 2026-12-13 | [{'customer': 'COSSART DESIGN', 'revenue': None}, {'customer': 'IBERICA LLC', 'revenue': None}, {'customer': 'COLORADO STYLE HOME FURNISHING', 'revenue': None}] | — |
| 6700-0044 | Volley Brass Cordless Table Lamp | — | — | — | — | 2026-7-16 | [{'customer': 'PAMELA GAYLIN RYDER INTERIORS', 'revenue': None}] | — |
| 6700-0031 | Navigation Brown Cordless Table Lamp | — | — | — | — | 2026-9-14 | [{'customer': 'TIKALOVA', 'revenue': None}, {'customer': 'SWANK DESIGN', 'revenue': None}, {'customer': 'WESTON LYONS DESIGN', 'revenue': None}, {'customer': 'DISTINCTIVE IMAGE', 'revenue': None}, {'customer': 'UP COUNTRY HOME', 'revenue': None}, {'customer': 'UNIVERSAL LAMP MFG.', 'revenue': None}] | — |
