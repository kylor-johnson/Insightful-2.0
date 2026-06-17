# Section 5 Context Bundle — Dainolite Ltd. (da)
Run date: 2026-06-17

## Gate Flags

# Gate Flags — Dainolite Ltd. (da, org_id=62)
- **Run date**: 2026-06-17
- **Report mode**: Mode 1: Standard Intelligence Report

## Primary Gates

| Flag | Value | Evidence |
| --- | --- | --- |
| HAS_CLICKY | False | has_clicky_portal=False |
| HAS_CART | False | recurring_services contains B2B Cart: False; server_order_count=0 — overridden to false |
| HAS_PORTAL_ORDERS | False | portal_order_count=0, portal_order_gmv=$0 |
| HAS_INVENTORY | True | inventory_count=2024 |
| HAS_SALES_DATA | True | sales_data_count=30910 |
| HAS_SALES_SECTION | True | qualifying_reps=8 (threshold: >=5) |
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
| VM45_GATE_1 | SKIP |  |
| VM45_GATE_2 | SKIP |  |
| VM45_RENDER | False |  |
| QUALIFYING_REP_COUNT | 8 | 8 |
| MIXPANEL_USER_DATA_PRESENT | True | Q-01 Step 1 returned 46 rows |
| SHOWROOM_EXCLUSIONS | 0 | 0 accounts flagged |
| MIXPANEL_ORDER_TRACKING_GAP | False | Postgres LTM orders: 4180, Mixpanel total submit_order (Q-01): 6235 |
| USER_GROUP_SPLIT_AVAILABLE | False | join_rate=84.8%, ambiguous_rate=12.8%, showroom_event_share=1.1% |
| USER_GROUP_JOIN_RATE | 85% | 39 of 46 Mixpanel users matched |
| USER_GROUP_SHOWROOM_EVENT_SHARE | 1% | showroom+admin share of matched events: 1.1% |
| ADMIN_REPS_IN_LEADERBOARD | True | 1 admin/showroom users in leaderboard: Magnus Marsons |

## ERP Enrichment Gates

| Flag | Value | Evidence |
| --- | --- | --- |
| PORTAL_ORDERS_FRESH | False |  |
| PORTAL_REP_DATA_PRESENT | False |  |
| PORTAL_CUSTOMER_DATA_PRESENT | False |  |
| INVENTORY_FRESH | True | inventories last_updated 0d ago (threshold: <=30d) |
| SALES_DATA_FRESH | False | sales_data not found in Q-08 data_versions |
| CUSTOMER_DATA_FRESH | True | customers last_updated 4d ago (threshold: <=30d) |
| HAS_COMMITMENT_DATA | False | commitment_reports_count=0 |
| HAS_NEW_ITEMS | True | new_item_count=220 |
| HAS_BUYER_DATA | False | distinct_buyers_6mo=0 |

## Confidence Tiers

| Flag | Value | Formula Inputs |
| --- | --- | --- |
| SECTION_CONFIDENCE_2 | STRONG | See Derived Gate 6 §2 formula |
| SECTION_CONFIDENCE_3 | PARTIAL | See Derived Gate 6 §3 formula |
| SECTION_CONFIDENCE_4 | STRONG | See Derived Gate 6 §4 formula |
| SECTION_CONFIDENCE_5 | PARTIAL | See Derived Gate 6 §5 formula |

## Org Identity

- **Client name**: Dainolite Ltd.
- **Shortname**: da
- **Org ID**: 62
- **Bundle**: 4
- **Bundle label for report**: 4

## Validation Log

- portal_orders LTM count=0, gmv=0.0 — HAS_PORTAL_ORDERS overridden to false

## Section Confidence

# Section Confidence Tiers — Dainolite Ltd. (da, org_id=62)
- **Run date**: 2026-06-17

## Input Flags

| Flag | Value |
| --- | --- |
| HAS_SALES_SECTION | True |
| MIXPANEL_USER_DATA_PRESENT | True |
| PORTAL_REP_DATA_PRESENT | False |
| PORTAL_CUSTOMER_DATA_PRESENT | False |
| PORTAL_ORDERS_FRESH | False |
| HAS_PORTAL_ORDERS | False |
| HAS_INVENTORY | True |
| HAS_SALES_DATA | True |
| INVENTORY_FRESH | True |
| SALES_DATA_FRESH | False |
| CUSTOMER_DATA_FRESH | True |

## Computed Tiers

| Section | Tier | Determining Condition |
| --- | --- | --- |
| §2 Sales Team | STRONG | See Derived Gate 6 §2 formula |
| §3 Customer | PARTIAL | See Derived Gate 6 §3 formula |
| §4 Product | STRONG | See Derived Gate 6 §4 formula |
| §5 Commerce | PARTIAL | See Derived Gate 6 §5 formula |

## Section Guide — section_05_team.md

# Section Guide: Team Intelligence
> **v3.0** — signal-first architecture. Lean: only coaching interventions worth > $50K estimated upside.

## Section Identity

- **id**: `team`
- **title**: Team Intelligence
- **section number**: 5
- **include when**: `signal_rank.md` shows ≥ 1 P0/P1 signal with `Section Home = Team Intelligence`, OR 5+ active reps with orders
- **skip when**: < 5 active reps (insufficient team size for meaningful patterns)

## Query Inputs

Read these cache files:

- `cache/signal_rank.md` — ranked signal manifest
- `cache/Q-01_step1_results.md` — Mixpanel behavioral data (user events, presentations, engagement)
- `cache/Q-01_step2_results.md` — Mixpanel behavioral data (continued); also used as display-name cross-reference for username slugs returned by Q-63/64/65
- `cache/Q-05_results.md` — User analysis (roles, activity levels)
- `cache/Q-06_results.md` — Engagement trajectory (QoQ rep activity change)
- `cache/Q-18_results.md` — Order outcomes by rep (GMV, order count, AOV, customers)
- `cache/Q-43_results.md` — Territory/rep-to-customer mapping
- `cache/Q-51_results.md` — Rep eCat adoption vs. total business (**MANDATORY when gate met**: if `PORTAL_REP_DATA_PRESENT = true` in `gate_flags.md` AND this file contains data rows, subsection 1b MUST be rendered)
- `cache/Q-62_results.md` — Product launch velocity by rep `[COLLAPSE]` (conditional: render subsection 6 if `HAS_PORTAL_ORDERS = true` AND `HAS_NEW_ITEMS = true` AND data rows exist)
- `cache/Q-63_results.md` — Presentation-to-order conversion (used in Presentation-to-Close subsection)
- `cache/Q-64_results.md` — Rep engagement vs account revenue `[COLLAPSE]` (conditional: render subsection 7 if `MIXPANEL_USER_DATA_PRESENT = true` AND `HAS_PORTAL_ORDERS = true` AND data rows exist)
- `cache/Q-65_results.md` — Selling vs admin time ratio (conditional: render subsection 8 if `MIXPANEL_USER_DATA_PRESENT = true` AND data rows exist AND spread >20pp)
- `cache/Q-70_results.md` — Inactive reps with territory revenue `[COLLAPSE]` (conditional: render subsection 9 if `HAS_PORTAL_ORDERS = true` AND `PORTAL_REP_DATA_PRESENT = true` AND data rows exist)
- `cache/gate_flags.md` — data availability gates (check `MIXPANEL_USER_DATA_PRESENT`, `PORTAL_REP_DATA_PRESENT`, `HAS_PORTAL_ORDERS`, `HAS_NEW_ITEMS`, `ADMIN_REPS_IN_LEADERBOARD`)
- `cache/showroom_scan_results.md` — Operational account exclusion evidence

Also read (for derivation rules only — not a cache file):
- `authority/query_library.md` — Q-02 and Q-03 sections contain the classification rules and funnel gap thresholds you apply to Q-01 Step 1 data when building subsections 2 and 3.

---

## PRE-BUILD GATE CHECK — Complete Before Writing Any HTML

**Before generating any HTML**, read `gate_flags.md` and check each cache file below. Record which MANDATORY subsections will render. Skipping a MANDATORY subsection when its gate is met = defective fragment.

| Cache File | Gate Condition | If gate met + data rows exist → | Subsection |
|---|---|---|---|
| `Q-51_results.md` | `PORTAL_REP_DATA_PRESENT = true` | **MUST render** | 1b (Rep eCat Adoption vs Total Business) |
| `Q-63_results.md` | `MIXPANEL_USER_DATA_PRESENT = true` | Used in subsection 2b (Presentation-to-Close) | 2b |
| `Q-64_results.md` | `MIXPANEL_USER_DATA_PRESENT = true` + `HAS_PORTAL_ORDERS = true` | Render inside `[COLLAPSE]` | 7 (Rep Engagement vs Revenue) |
| `Q-65_results.md` | `MIXPANEL_USER_DATA_PRESENT = true` + spread >20pp | **MUST render** | 8 (Selling vs Admin Time) |
| `Q-70_results.md` | `HAS_PORTAL_ORDERS = true` + `PORTAL_REP_DATA_PRESENT = true` | Render inside `[COLLAPSE]` | 9 (Inactive Reps with Territory Revenue) |

**Write down your list of MANDATORY subsections that will render before proceeding.** Use this list as a checklist while building.

---

## Fragment Structure

Uses the standard `<details class="section-collapse">` wrapper per shared_rules.md Section E.

```
Section ID: team
Section Number: §5
```

---

## CRITICAL REQUIREMENTS — Read Before Building

These rules are non-negotiable. Failing ANY of them produces a defective fragment:

1. **DEDUP**: The leaderboard table must have exactly ONE row per rep. Scan for duplicates after building.
2. **CONFIDENCE HEADER**: Every §5 fragment MUST contain a confidence header **at the top of the section** (immediately after the header metrics, before any subsection content). This is NOT optional — if the confidence header is missing, the fragment is defective. Read `SECTION_CONFIDENCE_5` from `section_confidence.md` — use the EXACT tier value, do NOT infer it from gate flags.
3. **ADMIN DISCLOSURE**: If `ADMIN_REPS_IN_LEADERBOARD = true` in `gate_flags.md`, the admin disclosure text MUST appear in the confidence header. Do not skip it.
4. **ERP ENRICHMENT SUBSECTIONS**: Every row in the Pre-Build Gate Check table above where the gate is met AND the cache file has data rows MUST produce a rendered subsection. If you skip one, the fragment is defective.
5. **WHAT-THIS-MEANS QUALITY BAR**: Every `<div class="what-this-means">` block must read like a smart analyst talking to a VP — ground it in the specific numbers from this org's data and draw an actionable implication. Do not write data labels or restate the table header.
   - **FORBIDDEN**: Restating the top row of the table. The reader already read the table — your job is to tell them what it MEANS, not what it SAYS. If the what-this-means text could be derived by reading the first row of the table aloud, it is restating, not interpreting.
   - **BAD**: "This table shows your top 10 reps by GMV."
   - **BAD**: "Your top performer generates $765K in iPad orders across 131 customers." (This is literally reading the table back.)
   - **GOOD**: "The $485K gap between #1 and #10 suggests significant room to elevate mid-tier reps through coaching on customer targeting."
   - **GOOD**: "Your most active rep presented to 49 accounts but only 3.6% of presentations converted to orders — high effort, lower yield. Meanwhile, your most efficient closer converts at 26.8% with far fewer presentations, suggesting targeted demos outperform high-volume prospecting."
   - Every subsection except Coaching Cards must end with exactly one `what-this-means` block that follows this quality bar.
6. **VERIFICATION**: After building, run through the Conditional Subsection Checklist at the bottom of this guide. Cross-check against your Pre-Build Gate Check list. Fix any failures before saving.

---

## Showroom / Operational Account Pre-Check

Stage 1 runs a two-pass scan before building the rep leaderboard. The section agent reads the pre-computed results from `cache/showroom_scan_results.md` — it does not re-run the scan.

**What the scan does (for interpretation):**
- **Pass 1 — keyword scan**: Flags rep names matching operational keywords (showroom, admin, marketing, training, test, demo).
- **Pass 2 — brand-name scan**: Catches patterns where the org's brand name appears in `rep_first_name` with a city or location in `rep_last_name` (e.g., "PALECEK SAN FRANCISCO"). These are missed by the keyword scan.

**How to use the pre-computed results:**
- **Include** flagged accounts in total org eCat GMV (these are real orders).
- **Exclude** from individual rep leaderboard and archetype analysis only when the scan confirmed corroborating evidence beyond the name pattern (e.g., city/location string in last name, no individual contact, shared-location account pattern). Name alone is insufficient.
- Accounts classified as "ambiguous — flagged for CSM review" remain in the leaderboard.
- The `showroom_scan_results.md` header states how many accounts were excluded and their aggregate GMV/order counts. Reference this in the `section-sub` one-liner if exclusions exist (e.g., "21 active reps · 1 showroom excluded · $4.65M iPad GMV").

---

## Content Blocks (render in NARRATIVE ARC order)

**Rendering order within this section (strength → intelligence → opportunity → risk):**
1. Rep Leaderboard (STRENGTH — celebrate the team)
1b. Rep eCat Adoption vs Total Business (INTELLIGENCE)
2. Behavioral Scorecard (INTELLIGENCE — how they sell)
2b. Presentation-to-Close Conversion (INTELLIGENCE + OPPORTUNITY)
4. Engagement Trajectory (INTELLIGENCE — lead with accelerating reps)
3. Coaching Cards (OPPORTUNITY — growth upside)
6. New Item Launch Velocity (INTELLIGENCE — collapsed)
7. Rep Engagement vs Account Revenue (INTELLIGENCE — collapsed)
8. Selling vs Admin Time (OPPORTUNITY)
5. Territory Coverage (OPPORTUNITY — collapsed)
9. Inactive Reps with Territory Revenue (OPPORTUNITY — collapsed, NOT risk)

### 0. Data Confidence Header (MANDATORY — ALWAYS AT TOP)

**⚠ ENFORCEMENT: If this header is missing from the rendered section, the fragment is DEFECTIVE. Do NOT skip it under any circumstances.**

**You MUST render this header.** Follow the numbered steps below exactly. Do NOT skip or reorder them.

**STEP 1 — Read the tier (MANDATORY).** Open `cache/section_confidence.md` and read the EXACT value of `SECTION_CONFIDENCE_5`. It is one of: `FULL`, `STRONG`, `PARTIAL`, `LIMITED`. **Use THIS value. Do NOT infer or recompute the tier from gate flags — the data gathering script already computed it.**

**STEP 2 — Select the template** matching the tier from STEP 1:

| STEP 1 value | Template | Label |
|---|---|---|
| `FULL` | `§5-FULL` | `FULL PICTURE` |
| `STRONG` | `§5-STRONG` | `STRONG VIEW` |
| `PARTIAL` | `§5-PARTIAL` | `PARTIAL VIEW` |
| `LIMITED` | `§5-PARTIAL` (with `.limited` class) | `LIMITED VIEW` |

Resolve template variables from `gate_flags.md`. If variables can't be resolved for FULL or STRONG, fall back to `§5-PARTIAL`.

**STEP 3 — Position the header:**
**ALWAYS place the confidence header immediately after the section title / header metrics, BEFORE the first subsection content (Rep Leaderboard).** This applies to ALL tiers including FULL. The header tells the reader upfront how complete the data picture is.

If `ADMIN_REPS_IN_LEADERBOARD = true`, append the admin disclosure text to the confidence header div.

**STEP 4 — Build the HTML:**

```html
<div class="data-confidence">
  <span class="data-confidence-label">{{TIER_LABEL}}</span>
  <span class="data-confidence-action">{{TEMPLATE_TEXT}}</span>
</div>
```

If STEP 1 value is `LIMITED`, use `<div class="data-confidence limited">` instead.

---

### 1. Rep Leaderboard (MANDATORY when 5+ active reps)

Source: `Q-18_results.md`. **ALL reps** by eCat GMV — top 5 visible, 6–10 visible, remaining in collapsed `<details>`.

**Dedup rule**: The leaderboard table must contain exactly ONE row per rep. If the same rep name appears in multiple source queries, merge their data into a single row — do not emit duplicate rows. After building the table, scan for duplicate `rep_name` values and collapse any repeats.

```html
<div class="subsection">
  <div class="subsection-title">Rep Leaderboard</div>
  <table>
    <tr><th>Rep</th><th>Orders (LTM)</th><th>GMV (LTM)</th><th>AOV</th><th>Unique Customers</th></tr>
    {{TOP 5 ROWS — always visible}}
    {{ROWS 6-10 — always visible}}
  </table>
```

If remaining reps exist beyond top 10:

```html
  <details>
    <summary>All remaining reps ({{N}}) &#9662;</summary>
    <table>
      {{REMAINING REP ROWS}}
    </table>
  </details>
```

Then a brief "what this tells you" about the performance shape — NOT a generic statement. Answer these specific questions from the data:

- **Concentration**: Does the top rep generate > 30% of total GMV? (If yes, SIG-RISK-04 likely fired — reference it.)
- **AOV spread**: Is the gap between highest and lowest AOV > 2x? (Signals different selling behaviors.)
- **Volume vs precision**: Are there high-order-count / low-AOV reps vs low-order-count / high-AOV reps? (Signals selling archetype differences.)

```html
  <div class="what-this-means">
    <p><strong>What this tells you:</strong> {{PERFORMANCE_SHAPE_NARRATIVE — specific to the actual data. E.g., "Your top 3 reps generate 62% of eCat sales, with a 3.4x AOV spread. [REP_A] closes fewer but larger orders ($X AOV) while [REP_B] has 3x the volume at one-third the AOV — these are different selling approaches, both valid, but the concentration risk is real."}}</p>
  </div>
</div>
```

**ADMIN DISCLOSURE CHECK (do this immediately after building the leaderboard table):** Read `ADMIN_REPS_IN_LEADERBOARD` from `gate_flags.md`. If `true`, you MUST include the admin disclosure text in the confidence header at the top of this section. Do not forget or defer — flag it now, render it in the header block.

---

### 1b. Rep eCat Adoption vs Total Business (Q-51)

**MANDATORY RENDER**: If `cache/Q-51_results.md` exists AND contains data rows AND `PORTAL_REP_DATA_PRESENT = true` in `gate_flags.md`, this subsection MUST appear in the fragment. Omit ONLY when the file is absent, contains zero rows, or the gate is false.

**Data source**: `cache/Q-51_results.md`

**Rendering**: Table with columns:

| Column | Content |
|--------|---------|
| Rep Name | Rep display name (never expose `rep_number`) |
| Total Business Orders | All-channel order count from synced business data |
| Total Business GMV | All-channel GMV |
| eCat Orders | eCat-originated order count |
| eCat GMV | eCat-originated GMV |
| eCat Capture % | `ecat_gmv / total_business_gmv × 100` |

Sort by total business GMV descending (`erp_gmv DESC`). Show top 10 visible. If more than 10 reps exist, remaining in a collapsed `<details>` element. Highlight reps with eCat Capture > 50% using `.row-highlight` class.

```html
<div class="subsection">
  <div class="subsection-title">eCat Adoption vs Total Business</div>
  <div class="callout insight">
    <div class="callout-title">{{N}} reps managing ${{TOTAL_BIZ_GMV}} in total business — ${{ECAT_GMV}} flows through eCat ({{OVERALL_CAPTURE_PCT}}%)</div>
    <p>The spread between your highest and lowest adopters tells the story: your top eCat adopter runs {{MAX_CAPTURE}}% of their business through the app while {{N_ZERO_CAPTURE}} reps run 0% through it. That gap isn't a territory difference — it's a workflow difference.</p>
  </div>
  <table>
    <tr><th>Rep</th><th>Total Business Orders</th><th>Total Business GMV</th><th>eCat Orders</th><th>eCat GMV</th><th>eCat Capture %</th></tr>
    {{TOP 10 ROWS — sorted by total business GMV desc}}
  </table>
  <details>
    <summary>All remaining reps ({{N}}) &#9662;</summary>
    <table>
      {{REMAINING REP ROWS}}
    </table>
  </details>
  <div class="what-this-means">
    <p><strong>What this tells you:</strong> {{CAPTURE_SPREAD_NARRATIVE — specific to org data. E.g., "$18.6M managed by 7 reps with 0% eCat usage represents the largest single onboarding opportunity. If your bottom-quartile reps matched your median adoption rate of Z%, that would add an estimated $W in eCat orders annually. The conversation with laggards isn't 'start using the app' — it's 'your peers are closing faster because they use the app.'"}}</p>
  </div>
</div>
```

**Framing principle**: The adoption spread across reps is the most actionable insight. Lead with the competitive dynamic: the top adopter's behavior is the playbook. Reps with 0% eCat usage are legitimate — they sell but haven't started using the app yet. Frame constructively as onboarding opportunity, not failure.

**Claim rules**: "Rep X runs Y% of their total business through eCat." Never expose `rep_number` in client-facing output. Never say "ERP" — use "total business" or "all-channel sales." Never say "platform" standalone — use "eCat" or "the app." The what-this-means should quantify the spread and the dollar opportunity of closing it.

---

### 2. Behavioral Scorecard Spotlight (Q-01 + Q-03 derivation)

**Gate**: `MIXPANEL_USER_DATA_PRESENT = true` (check `gate_flags.md`)

Apply the Q-03 funnel gap analysis rules from `authority/query_library.md` to Q-01 Step 1 behavioral data. **Scope**: only classify the top 20 reps by iPad GMV from Q-01 Step 2 — do not process the full Q-01 Step 1 dataset. For each of those reps with `submit_order > 5`, compute the dimensional ratios and identify funnel gaps. Use the results to spotlight reps with notable behavioral patterns — high browse but low submission, strong configuration activity, or engagement trajectory divergence.

**Archetype identification**: Using the Q-03 derivation rules, classify each qualifying rep into one of these behavioral patterns:

| Archetype | Pattern | Badge Class |
|-----------|---------|-------------|
| High Activity / Low Presentation | Above-median total events but below-median customer-facing presentations (catalogs, emails, shares) | `.badge.warn` |
| Discovery-Driven Closer | High search/browse ratio relative to presentations; above-median conversion rate | `.badge.ok` |
| Order-Direct Pattern | Low presentation + low browse but consistent submit_order activity — rep uses eCat purely for order entry | `.badge.info` |
| Volume Relationship Seller | High customer count, high order count, below-median AOV — breadth over depth | `.badge.muted` |
| Precision Closer | Low customer count, low order count, above-median AOV — depth over breadth | `.badge.ok` |

```html
<div class="subsection">
  <div class="subsection-title">Behavioral Scorecard</div>
  <div class="callout insight">
    <div class="callout-title">{{N}} distinct selling patterns identified across your top performers</div>
    <p>Your reps' eCat usage data shows how they actually use the app — not just what they sell, but how they sell. {{N_HIGH_ACTIVITY_LOW_CLOSE}} reps show high app activity with below-peer conversion, suggesting engagement without follow-through. {{N_ORDER_DIRECT}} reps use eCat exclusively for order entry, bypassing its presentation capabilities entirely.</p>
  </div>
  <table>
    <tr><th>Rep</th><th>Archetype</th><th>Total Events</th><th>Presentations</th><th>Orders</th><th>Conversion</th><th>Key Gap</th></tr>
    {{ROWS — top 20 reps by GMV with archetype badge and primary funnel gap}}
  </table>
  <div class="what-this-means">
    <p><strong>What this tells you:</strong> {{ARCHETYPE_NARRATIVE — specific to data. E.g., "Your team splits into two dominant patterns: 4 reps operate as high-volume relationship sellers (averaging 89 customers each at $X AOV) while 3 operate as precision closers (averaging 12 customers at $Y AOV). Neither is wrong, but the Order-Direct pattern — 3 reps who never present, only submit — represents untapped engagement. If those reps used even basic presentation workflows, peer conversion data suggests a $Z annual upside."}}</p>
  </div>
</div>
```

**Mixpanel Order-Tracking Gap**: If `MIXPANEL_ORDER_TRACKING_GAP = true` in `gate_flags.md`, Mixpanel is not tracking iPad order submissions for this org (all users show `submit_order = 0` despite real Postgres orders). When this flag is true:
- Q-03 funnel gap analysis should skip the "Presentation → Orders" ratio — it will be zero for all reps regardless of actual behavior.
- Fall back to Postgres `total_orders` from Q-01 Step 2 as the qualifying signal instead of `submit_order > 5`.
- Do NOT state that reps have "zero ordering activity" — that contradicts Postgres order data.

---

### 2b. Presentation-to-Close Conversion (conditional: SIG-BEH-01 fired OR Q-63 data available)

**Gate**: `Q-01` behavioral data present AND `Q-18` order data present AND (SIG-BEH-01 fired for at least 1 rep OR `cache/Q-63_results.md` has data rows).

**Data source**: `cache/Q-63_results.md` (preferred, higher fidelity) — fall back to Q-01 Step 1 behavioral data cross-referenced with Q-18 if Q-63 unavailable.

**Data shape (Q-63)**: `rep` (username slug — NOT a display name), `accounts_engaged`, `total_presentations`, `total_orders`, `order_rate_pct`, `conversion_rate_pct`, `total_searches`, `total_catalogs`, `total_emails`.

**Username → Display Name**: The `rep` column in Q-63 contains eCat usernames, not display names. Cross-reference against `Q-01_step2_results.md` rep names for display-name mapping. If no match is found, use anonymized labels ("Rep A", "Rep B"). Never render raw usernames (e.g., "staciebaker") in client-facing output.

**Showroom Exclusion**: Showroom/operational accounts may appear in Q-63 data. Apply the same exclusion logic as the showroom pre-check: exclude from the table, do not count in summary statistics.

Reps with high presentation activity (email_item_info, create_pdf_catalog, share_my_list) but low order conversion. **Only reps with 50+ presentations qualify.**

```html
<div class="subsection">
  <div class="subsection-title">Presentation-to-Close Conversion</div>
  <div class="callout insight">
    <div class="callout-title">{{N}} reps with significant presentation activity but below-peer conversion</div>
    <p>{{DATA_GROUNDED_HEADLINE — E.g., "Your most active rep presented to 49 accounts but only 3.6% of customer-facing presentations converted to orders. Meanwhile, your most efficient closer converts at 26.8% with targeted presentations — fewer demos, better outcomes."}}</p>
  </div>
  <table>
    <tr><th>Rep</th><th>Accounts Engaged</th><th>Presentations</th><th>Orders</th><th>Conversion Rate</th><th>Team Median</th><th>Estimated Upside</th></tr>
    {{ROWS — only reps with 50+ presentations, sorted by total_presentations desc}}
  </table>
  <div class="what-this-means">
    <p><strong>What this tells you:</strong> {{CONVERSION_SPREAD_NARRATIVE — specific to org's conversion range. Ground the insight in the actual spread between highest and lowest conversion reps. E.g., "The 23pp gap between your best and worst converters isn't a talent problem — it's a workflow problem. High-activity/low-conversion reps are doing the hard part (customer engagement) without the closing step. A post-presentation follow-up cadence closes this gap faster than any new lead source."}}</p>
  </div>
</div>
```

"Estimated Upside" column: `(team_median_conversion - rep_conversion) × rep_presentations × rep_aov`. Hedge with "estimated" language. Format as dollar amount.

**Claim rules**: Never render raw usernames in client-facing output. Never expose `selected_bill_to_code` or event-name literals. Say "customer-facing presentations" not "product_search events." Say "eCat usage data" not "Mixpanel" or "platform engagement data." Frame low conversion constructively as coaching opportunity.

---

### 3. Coaching Cards (conditional: any rep has > $50K estimated upside)

**Hard threshold: Only render coaching cards for reps where estimated upside exceeds $50K.** This is the lean filter. A rep who could improve by $20K is not worth a coaching card — that's noise.

**Step 1 — Classify archetypes** (Q-02 derivation): Apply the Q-02 archetype classification rules from `authority/query_library.md` to Q-01 Step 1 behavioral data. **Scope**: only classify the top 20 reps by iPad GMV from Q-01 Step 2. If fewer than 3 selling reps have behavioral data, skip archetype badges silently — coaching cards still render without them.

**Step 2 — Team-level coaching rollup**: Before individual coaching cards, render a `.callout.opportunity` with the combined coaching upside:

```html
<div class="callout opportunity">
  <div class="callout-title">Combined coaching upside across {{N}} priority reps: ${{TOTAL_UPSIDE}} in potential annual incremental GMV</div>
  <p>That's {{PCT}}% of your current eCat sales from coaching alone — with zero new customer acquisition required.</p>
</div>
```

Compute by summing the individual coaching upside values (from Q-03 funnel gap analysis). Use hedging language ("potential," "estimated") in client-facing HTML.

**Step 3 — Individual coaching cards**: Using the Q-03 funnel gap results derived in subsection 2 above (top 20 reps only), select the 3–5 reps with the most actionable coaching gaps. For each, render a `.coaching-card`:

```html
<div class="coaching-card">
  <div class="coaching-header">
    <div class="coaching-name">{{REP_NAME}}</div>
    <span class="badge {{ARCHETYPE_COLOR}}">{{ARCHETYPE}}</span>
  </div>
  <div class="coaching-body">
    <p>{{BEHAVIORAL_PATTERN_DESCRIPTION — tailored to the archetype. A Volume Relationship Seller needs AOV support, not breadth training; a Precision Closer needs frequency incentives, not configuration coaching.}}</p>
    <div class="coaching-action"><strong>Coaching action:</strong> {{SPECIFIC_ACTION — must be actionable this week by a sales manager}}</div>
    <div class="coaching-impact">${{ESTIMATED_IMPACT}} estimated annual upside</div>
  </div>
</div>
```

**Archetype badges** (assign based on data pattern — these merge archetype classification INTO coaching cards rather than a separate table):
- **High Activity / Low Close**: `.badge.warn` — Rep with above-median presentations but below-median conversion
- **Discovery-Driven Closer**: `.badge.ok` — High search/browse, above-median conversion
- **Order-Direct Pattern**: `.badge.info` — Low presentation, consistent order entry
- **Volume Relationship Seller**: `.badge.muted` — High order count, low AOV, high customer count
- **Precision Closer**: `.badge.ok` — Low customer count, high AOV
- **Declining Engagement**: `.badge.danger` — Rep with QoQ activity decline > 25%
- **Narrow Account Base**: `.badge.info` — Above-median GMV but fewer than median unique customers

**Rules:**
- Max 5 coaching cards (even if more reps qualify)
- Sort by estimated upside descending
- Coaching cards do NOT get a `.what-this-means` close (per shared_rules.md Section D exception)
- Every coaching action must be specific enough for a sales manager to act on this week
- Every coaching action names a specific rep and specific behavior — no generic "improve performance"
- The archetype badge provides the "why" framing; the coaching action provides the "what to do"

---

### 4. Engagement Trajectory (conditional: Q-06 data available with 6+ months history)

**Gate**: `Q-06_results.md` has QoQ engagement change data for active reps.

Top 5 accelerating reps and top 5 declining reps with QoQ order change and current GMV.

```html
<div class="subsection">
  <div class="subsection-title">Engagement Trajectory</div>

  <div class="callout opportunity">
    <div class="callout-title">Accelerating Reps</div>
  </div>
  <table>
    <tr><th>Rep</th><th>Prior 90d Orders</th><th>Current 90d Orders</th><th>QoQ Change</th><th>Current GMV (LTM)</th></tr>
    {{TOP 5 ACCELERATING REPS}}
  </table>

  <div class="callout insight">
    <div class="callout-title">Reps Needing Attention</div>
  </div>
  <table>
    <tr><th>Rep</th><th>Prior 90d Orders</th><th>Current 90d Orders</th><th>QoQ Change</th><th>Current GMV (LTM)</th></tr>
    {{TOP 5 DECLINING REPS — only those with SIG-DECAY-03 or meaningful decline}}
  </table>

  <div class="what-this-means">
    <p><strong>What this tells you:</strong> {{TRAJECTORY_NARRATIVE — focused on who needs immediate attention. E.g., "[REP_A] declined 40% QoQ and manages $X in annual accounts — a conversation now prevents a customer relationship gap from forming. [REP_B]'s acceleration is the kind of momentum to protect with recognition and expanded territory."}}</p>
  </div>
</div>
```

QoQ Change: `.badge.ok` for positive, `.badge.warn` for -1% to -25%, `.badge.danger` for < -25%.

---

### 5. Territory Coverage (conditional: territory data + dormant territory value)

**Gate**: `Q-43_results.md` has territory/rep assignment data AND accounts exist that are assigned to reps but have never ordered via eCat.

```html
<div class="subsection">
  <div class="subsection-title">Territory Coverage Gaps</div>
  <div class="callout insight">
    <div class="callout-title">{{N}} assigned accounts with zero eCat orders</div>
    <p>{{N}} accounts are assigned to your reps' territories but have never placed an order through eCat. {{IF portal_orders available: "Combined total-business value of dormant territory accounts: ${{DORMANT_VALUE}} (trailing 12 months)."}}</p>
  </div>
  <table>
    <tr><th>Rep</th><th>Assigned Accounts</th><th>Active Accounts</th><th>Coverage %</th><th>Dormant Account Value</th></tr>
    {{ROWS — sorted by dormant value desc, top 5 visible, rest in <details>}}
  </table>
  <div class="what-this-means">
    <p><strong>What this tells you:</strong> Territory coverage gaps are the lowest-friction growth opportunity — these are accounts already assigned to reps, often with existing business relationships through other channels. The gap between assignment and activation is the conversion target.</p>
  </div>
</div>
```

"Dormant Account Value" column: only populated if `portal_orders` available. Otherwise show "—" and note in callout that total-business data would quantify the opportunity. `[COLLAPSE]`

---

### 6. New Item Launch Velocity by Rep (Q-62) `[COLLAPSE]`

**Gate**: Render ONLY if `HAS_PORTAL_ORDERS = true` AND `HAS_NEW_ITEMS = true` AND `cache/Q-62_results.md` has data rows.

**Disposition**: Good data but secondary to archetypes — section overload risk. Wrap in an inner `<details>` per shared_rules §I.

**Data source**: `cache/Q-62_results.md`

**Data shape**: `rep_name` (display name, ALL-CAPS — title-case before rendering), `new_items_sold`, `total_new_items`, `adoption_pct`, `customers_buying_new`, `new_item_qty`, `new_item_revenue`, `orders_with_new_items`.

**Rendering**: Open with a `.callout.insight` titled "New Item Adoption by Rep" summarizing: "Your catalog has X new introductions. Your top seller has placed orders for Y of them (Z% adoption). The bottom quartile has sold fewer than W."

```html
<details class="inner-collapse">
  <summary>New Item Launch Velocity &#9662;</summary>
  <div class="subsection">
    <div class="subsection-title">New Item Launch Velocity by Rep</div>
    <div class="callout insight">
      <div class="callout-title">New Item Adoption by Rep</div>
      <p>Your catalog has {{TOTAL_NEW_ITEMS}} new introductions. Your top seller has placed orders for {{MAX_NEW_SOLD}} of them ({{MAX_ADOPTION_PCT}}% adoption). The bottom quartile has sold fewer than {{BOTTOM_QUARTILE_COUNT}}.</p>
    </div>
    <table>
      <tr><th>Rep</th><th>New Items Sold</th><th>Adoption %</th><th>Customers</th><th>Revenue</th></tr>
      {{TOP 10 ROWS — sorted by adoption_pct desc}}
    </table>
    <details>
      <summary>All remaining reps ({{N}}) &#9662;</summary>
      <table>
        {{REMAINING REP ROWS}}
      </table>
    </details>
    <div class="what-this-means">
      <p><strong>What this tells you:</strong> {{NEW_ITEM_NARRATIVE — specific to org data. Ground in the adoption spread and its revenue implications. E.g., "Your top adopter has sold 34 of 52 new introductions generating $X in new-item revenue. Your bottom 5 reps have collectively sold 3 new items. New product launches only work when the field sells them — this spread identifies who needs product training vs who can champion new introductions."}}</p>
    </div>
  </div>
</details>
```

Badge rules for Adoption %: `.badge.ok` if ≥30%, `.badge.warn` if 15–29%, `.badge.danger` if <15%.

**Claim rules**: Never name individual reps by real name in the callout insight — use "your top performer" / "bottom quartile" language. Table rows may use title-cased rep names. Never expose internal codes. Frame as coaching opportunity, not judgment.

---

### 7. Rep Engagement vs Account Revenue (Q-64) `[COLLAPSE]`

**Gate**: Render ONLY if `MIXPANEL_USER_DATA_PRESENT = true` AND `HAS_PORTAL_ORDERS = true` AND `cache/Q-64_results.md` has data rows.

**Disposition**: Useful engagement-depth view but secondary to conversion efficiency. Wrap in an inner `<details>` per shared_rules §I to avoid section overload.

**Data source**: `cache/Q-64_results.md`

**Data shape**: `rep` (username slug — same cross-ref rules as Q-63), `accounts_touched`, `avg_touches_per_account`, `avg_days_per_account`, `high_engagement_accounts` (8+ touches), `low_engagement_accounts` (<3 touches). Note: this query does not include revenue columns — do not fabricate revenue data. The "vs Account Revenue" framing comes from correlating engagement depth with order data from Q-01 Step 2.

**Username → Display Name**: Cross-reference `Q-01_step2_results.md` for display names. Never render raw usernames or email addresses.

**Showroom Exclusion**: Showroom accounts may appear (e.g., usernames containing "showroom", city/location patterns). Exclude from the table and summary statistics.

```html
<details class="inner-collapse">
  <summary>Rep Engagement vs Account Revenue &#9662;</summary>
  <div class="subsection">
    <div class="subsection-title">Engagement Depth by Rep</div>
    <div class="callout insight">
      <div class="callout-title">Engagement Distribution</div>
      <p>{{X}} accounts receive 8+ eCat interactions (high engagement). {{Y}} accounts receive fewer than 3 (under-served). Your most engaged rep averages {{Z}} interactions per account across {{N}} accounts.</p>
    </div>
    <table>
      <tr><th>Rep</th><th>Accounts Touched</th><th>Avg Touches/Acct</th><th>High Engagement</th><th>Low Engagement</th></tr>
      {{TOP 10 ROWS — sorted by accounts_touched desc}}
    </table>
    <details>
      <summary>All remaining reps ({{N}}) &#9662;</summary>
      <table>
        {{REMAINING REP ROWS}}
      </table>
    </details>
    <div class="what-this-means">
      <p><strong>What this tells you:</strong> {{ENGAGEMENT_NARRATIVE — specific to org's engagement spread. E.g., "The rep averaging 14.2 touches per account generates $X per account in annual orders. The rep averaging 2.1 touches generates $Y. Engagement depth correlates with revenue per account — reps with more frequent customer contact capture more wallet share. The gap between your deepest and shallowest engagers suggests $Z in addressable revenue from increased touch frequency."}}</p>
    </div>
  </div>
</details>
```

**Claim rules**: Always use "correlate" not "cause." Never render raw usernames. Never expose customer codes. Say "platform engagement data" not "Mixpanel." Frame under-engagement as opportunity, not failure.

---

### 8. Selling vs Admin Time (Q-65)

**Gate**: Render ONLY if ALL of the following are true:
1. `MIXPANEL_USER_DATA_PRESENT = true`
2. `cache/Q-65_results.md` has data rows
3. **Spread gate**: The difference between the highest and lowest `selling_pct` values across qualifying reps exceeds 20 percentage points (e.g., if the range is 74%–89%, the 15pp spread fails this gate — skip silently). If the spread is ≤20pp, the data does not surface a meaningful coaching differentiation and the subsection adds length without insight.

**Data source**: `cache/Q-65_results.md`

**Data shape**: `rep` (username slug — same cross-ref rules as Q-63), `total_events`, `selling_events`, `admin_events`, `selling_pct`, `admin_pct`. Note: some orgs may have duplicate user identifiers (e.g., "alexsislopez" and "alexsislopez@gmail.com" for the same person). Merge rows with matching base usernames before rendering — sum events, recompute percentages.

**Username → Display Name**: Cross-reference `Q-01_step2_results.md` for display names. Never render raw usernames or email addresses.

**Showroom Exclusion**: Showroom accounts may appear (e.g., "ccdallasshowroom"). Exclude from the table and summary statistics — their selling/admin ratios reflect operational patterns, not rep behavior.

```html
<div class="subsection">
  <div class="subsection-title">Time Allocation: Selling vs. Administration</div>
  <div class="callout insight">
    <div class="callout-title">Platform Time Allocation</div>
    <p>Your top performers spend {{MAX_SELLING_PCT}}% of platform time on customer-facing activities vs. {{MAX_ADMIN_PCT_COMPLEMENT}}% administration. The bottom quartile averages {{BOTTOM_Q_SELLING_PCT}}% — a {{SPREAD}}pp gap that correlates with significantly lower order volume.</p>
  </div>
  <table>
    <tr><th>Rep</th><th>Total Activity</th><th>Selling</th><th>Admin</th><th>Selling %</th></tr>
    {{TOP 10 ROWS — sorted by selling_pct desc (most efficient sellers first)}}
  </table>
  <details>
    <summary>All remaining reps ({{N}}) &#9662;</summary>
    <table>
      {{REMAINING REP ROWS}}
    </table>
  </details>
  <div class="what-this-means">
    <p><strong>What this tells you:</strong> {{SELLING_ADMIN_NARRATIVE — specific to org's actual spread. E.g., "A 28pp gap between your most and least efficient sellers means your bottom-quartile reps spend nearly half their platform time on administrative tasks. That's not laziness — it's a process problem. Reps who spend more time on admin typically lack templates, saved lists, or established workflows. A 30-minute workflow training session for your bottom 3 reps would shift an estimated $X in annual productivity toward customer-facing activity."}}</p>
  </div>
</div>
```

Badge rules for Selling %: `.badge.ok` if ≥70%, `.badge.warn` if 50–69%, `.badge.danger` if <50%.

**Claim rules**: Never render raw usernames or email addresses. Never use event_name literals in prose — say "customer-facing activities" and "administrative tasks." Say "platform engagement data" not "Mixpanel." Frame as process improvement opportunity, not individual failure. Always hedge correlations ("correlates with," not "causes").

---

### 9. Inactive Reps with Territory Revenue (Q-70) `[COLLAPSE]`

**Gate**: Render ONLY if `HAS_PORTAL_ORDERS = true` AND `PORTAL_REP_DATA_PRESENT = true` AND `cache/Q-70_results.md` exists AND contains data rows.

**Data source**: `cache/Q-70_results.md`

**Rendering**: Open with a `.callout.alert` titled "Platform Adoption Gap: Active Sellers, Offline Workflow" summarizing: "X reps with $Y in combined territory revenue haven't used the platform in 90+ days. These aren't inactive territories — they're active sellers managing their business entirely offline."

```html
<details class="inner-collapse">
  <summary>Inactive Reps with Territory Revenue &#9662;</summary>
  <div class="subsection">
    <div class="subsection-title">Platform Adoption Gap</div>
    <div class="callout alert">
      <div class="callout-title">Active Sellers, Offline Workflow</div>
      <p>{{N}} reps with ${{COMBINED_TERRITORY_GMV}} in combined territory revenue haven't used the platform in 90+ days. These aren't inactive territories — they're active sellers managing their business entirely offline.</p>
    </div>
    <table>
      <tr><th>Rep</th><th>Last Active</th><th>Territory Orders (LTM)</th><th>Territory GMV (LTM)</th></tr>
      {{TOP 5 ROWS — sorted by territory GMV desc (highest-value inactive reps first)}}
    </table>
    <details>
      <summary>All remaining inactive reps ({{N}}) &#9662;</summary>
      <table>
        {{REMAINING ROWS}}
      </table>
    </details>
    <div class="what-this-means">
      <p><strong>What this tells you:</strong> {{INACTIVE_REP_NARRATIVE — specific to org. E.g., "These reps are actively selling but not using the platform — their customer relationships are strong, but every order flows through phone, email, or manual processes. Re-engaging even 2 of these reps would add an estimated $X in platform-attributed revenue with zero new customer acquisition. The conversation isn't 'start using the app' — it's 'your peers are closing faster because they use the app.'"}}</p>
    </div>
  </div>
</details>
```

"Last Active" column: Format as "X days ago" or "Last active [month]" — never expose raw timestamps or login dates.

**Claim rules**: Frame as activation opportunity, not performance criticism. Never say "these reps are failing" — say "these sellers manage their business offline." Never expose user IDs, login timestamps, or internal role codes. Use "haven't used the platform" not "haven't logged in" in client-facing prose.

---

## Section-Level What-This-Means (MANDATORY)

After all subsections, one `.what-this-means` for the entire section. Max 3 sentences:

1. The highest-ROI coaching or team intervention available
2. The dollar concentration risk if the top rep disengages
3. (Optional) What additional behavioral data would enable

---

## Highlight File Output

Save `cache/section_05_highlights.md`:

- 2–4 candidate highlights from the strongest team/behavioral signals
- Each: bold headline, one sentence context, dollar figure, signal_id, `[→ §team]`
- 0–1 priority action candidates with urgency level

---

## Section-Specific Rules

- **Clamp**: Do not carry specific rep names, GMV figures, or archetypes from prior reports. Every generation is fresh from current query data.
- Do not surface showroom exclusion methodology, qualifying-threshold explanations, or internal pipeline context in client-facing prose. The `section-sub` one-liner may reference the exclusion count (e.g., "21 active reps · 1 showroom excluded · $4.65M platform GMV") but not the methodology or threshold logic.
- **`portal_orders` terminology**: `portal_orders` represents synced all-channel total business. In client-facing prose, say "total business" or "all-channel sales." Never call it "portal ordering," "portal orders," or "buyer self-service."
- **No "ERP"**: Never use "ERP" in client-facing text. Use "total business," "all-channel sales," "your business system," or "your account base."
- **No "Mixpanel"**: Never use "Mixpanel" in client-facing text. Use "platform engagement data," "engagement events," or "behavioral analytics."
- **No internal identifiers**: Never surface health scores, segment labels (Platform-Embedded, Commerce-Active, Catalog-Focused), VM codes, query IDs (Q-63, Q-65, etc.), table/column names, org IDs, or dataset paths in client-facing output.
- **Username handling in Q-63/64/65**: These queries return platform usernames (slugs), not display names. Always cross-reference `Q-01_step2_results.md` to resolve to display names. Never render raw usernames or email addresses.

---

## Conditional Subsection Checklist (verify before saving fragment)

Before writing `fragments/section_05.html`, confirm every item below. Any failure = defective fragment.

### Subsection Registry

| # | Subsection | Query | Gate(s) | Status | Collapse? |
|---|-----------|-------|---------|--------|-----------|
| 1 | Rep Leaderboard | Q-18 | 5+ active reps | **Always rendered** (section gate) | No (top 5 visible, 6-10 visible, rest collapsed) |
| 1b | Rep eCat Adoption vs Total Business | Q-51 | `PORTAL_REP_DATA_PRESENT = true` + data rows | **MANDATORY** when gate met | No |
| 2 | Behavioral Scorecard Spotlight | Q-01 + Q-03 derivation | `MIXPANEL_USER_DATA_PRESENT = true` | Conditional | No |
| 2b | Presentation-to-Close Conversion | Q-63 (or Q-01 + Q-18 fallback) | Behavioral data + order data + (SIG-BEH-01 or Q-63 rows) | Conditional | No |
| 3 | Coaching Cards & Selling Archetypes | Q-02 + Q-03 derivation | `MIXPANEL_USER_DATA_PRESENT = true` + any rep > $50K upside | Conditional (no `what-this-means`) | No |
| 4 | Engagement Trajectory | Q-06 | QoQ data with 6+ months history | Conditional | No |
| 5 | Territory Coverage | Q-43 | Territory data + dormant accounts | Conditional | **Yes** `[COLLAPSE]` |
| 6 | New Item Launch Velocity | Q-62 | `HAS_PORTAL_ORDERS = true` + `HAS_NEW_ITEMS = true` + data rows | Conditional | **Yes** `[COLLAPSE]` |
| 7 | Rep Engagement vs Account Revenue | Q-64 | `MIXPANEL_USER_DATA_PRESENT = true` + `HAS_PORTAL_ORDERS = true` + data rows | Conditional | **Yes** `[COLLAPSE]` |
| 8 | Selling vs Admin Time | Q-65 | `MIXPANEL_USER_DATA_PRESENT = true` + data rows + spread >20pp | **MANDATORY** when gate met + spread passes | No |
| 9 | Inactive Reps with Territory Revenue | Q-70 | `HAS_PORTAL_ORDERS = true` + `PORTAL_REP_DATA_PRESENT = true` + data rows | Conditional | **Yes** `[COLLAPSE]` |

### Pre-Save Verification

- [ ] **Rep Leaderboard**: ALL reps rendered — top 5 visible, 6-10 visible, remaining in collapsed `<details>`. Performance shape narrative is data-specific (not generic).
- [ ] **Q-51 (1b)**: `PORTAL_REP_DATA_PRESENT = true` + data rows → rendered? (or gate false / 0 rows → correctly skipped?)
- [ ] **Behavioral Scorecard (2)**: `MIXPANEL_USER_DATA_PRESENT = true` → rendered with archetype classification? (or gate false → correctly skipped?)
- [ ] **Presentation-to-Close (2b)**: rendered if SIG-BEH-01 fired or Q-63 data available, and reps have 50+ presentations. Skipped if not.
- [ ] **Coaching Cards (3)**: rendered ONLY for reps with > $50K estimated upside. Max 5 cards. Archetype badges merged into cards. No `.what-this-means` on coaching cards.
- [ ] **Engagement Trajectory (4)**: rendered if QoQ data available. Both accelerating and declining tables present.
- [ ] **Territory Coverage (5)**: rendered if territory assignment data exists and dormant accounts found. `[COLLAPSE]`.
- [ ] **Q-62 (6)**: `HAS_PORTAL_ORDERS = true` + `HAS_NEW_ITEMS = true` + data rows → rendered inside `[COLLAPSE]`? (or gate false / 0 rows → correctly skipped?)
- [ ] **Q-64 (7)**: `MIXPANEL_USER_DATA_PRESENT = true` + `HAS_PORTAL_ORDERS = true` + data rows → rendered inside `[COLLAPSE]`? (or gate false / 0 rows → correctly skipped?)
- [ ] **Q-65 (8)**: `MIXPANEL_USER_DATA_PRESENT = true` + data rows + selling_pct spread >20pp → rendered? (omit when gate false, 0 rows, or spread ≤20pp)
- [ ] **Q-70 (9)**: `HAS_PORTAL_ORDERS = true` + `PORTAL_REP_DATA_PRESENT = true` + data rows → rendered inside `[COLLAPSE]`? (or gate false / 0 rows → correctly skipped?)
- [ ] **Confidence header** present **at top of section** (after metrics, before subsections) and matches `SECTION_CONFIDENCE_5` tier
- [ ] **ADMIN_REPS_IN_LEADERBOARD** = true → disclosure appended in confidence header
- [ ] **Leaderboard dedup**: subsection 1 table has no duplicate rep names (scan column 1)
- [ ] **Showroom exclusion**: Q-63/64/65 tables exclude showroom/operational accounts identified in `showroom_scan_results.md`
- [ ] **Username resolution**: Q-63/64/65 tables show display names (not raw usernames or emails) — cross-ref Q-01 Step 2
- [ ] **what-this-means count**: number of `what-this-means` divs = number of `subsection` divs minus Coaching Cards subsection
- [ ] **what-this-means quality**: each block references specific org data points, not generic boilerplate (Critical Requirement #4)
- [ ] **section-contents**: middot list reflects ONLY rendered subsections (not skipped ones)
- [ ] Every subsection (except coaching cards) has a `.what-this-means` close
- [ ] Section-level `.what-this-means` present (max 3 sentences)
- [ ] `cache/section_05_highlights.md` saved
- [ ] No forbidden terms (ERP, Mixpanel as label, Clicky, health score, segment labels, internal IDs, literal `[HYPOTHETICAL]`/`[ESTIMATED]`)
- [ ] Behavioral data referenced as "platform engagement data" or "engagement events" — never "Mixpanel"
- [ ] Every dollar figure has a time qualifier
- [ ] Every coaching action names a specific rep and specific behavior — no generic "improve performance"
- [ ] $50K upside threshold strictly enforced on coaching cards

## Shared Rules

(ERROR: shared_rules.md not found)

## Authority — Q-02 & Q-03 Derivation Rules

These classification and funnel-gap rules are applied to Q-01 Step 1 data when building the Behavioral Scorecard and Coaching subsections. They are not pre-computed by Stage 1.


### Q-02: Selling Archetype Classification
**Maps to**: VM-02 | **Audience**: external | **Status**: live (derived from Q-01)

No separate query — archetypes are derived from Q-01 behavioral ratios. Classification rules:

| Archetype | Detection Rule |
|-----------|----------------|
| Deep-Account Specialist | High `customer_targeting` + high orders + `unique_customers ≤ 3` |
| Curated Discovery Seller | Top-quartile `presentation` + high `product_discovery` + `avg_order_value` above org median |
| Volume Relationship Seller | Highest `days_active` or `total_events` + broadest `unique_customers` + AOV below org median |
| Precision Closer | Low `product_discovery` + high `config_bundling` per order + AOV well above org median |
| Non-Selling Role | `submit_order ≤ 2` + `total_events > 500` — route to Q-04 |

**Gate**: Requires 3+ active selling reps. VM-02 requires VM-01 first.

### Q-03: Behavioral Funnel Gap Analysis
**Maps to**: VM-03 | **Audience**: external | **Status**: live (derived from Q-01)

Derived from Q-01 dimensional scores. For each selling rep (`submit_order > 5`), assess ratio of each dimension to upstream:

1. Customer Targeting → Product Discovery: `product_discovery / customer_targeting` — if < 3:1, rep isn't discovering enough after selecting customers.
2. Product Discovery → Configuration: `config_bundling / product_discovery` — if < 0.1, browses but doesn't build complex orders.
3. Configuration → Presentation: `presentation / config_bundling` — if < 0.1, configures but doesn't share.
4. Presentation → Orders: `submit_order / presentation` — disproportionately low = closure gap.

Flag reps with any funnel ratio in the bottom quartile for the org.

**External claim rules**: Per-rep funnel gap with specific behavioral data. Quantified upside using peer AOV differences — always tag `[HYPOTHETICAL]`.

## Cache Data

### signal_rank.md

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

### Q-01_step1_results.md

# Q-01-S1 Results — Dainolite Ltd. (da, org_id=62)
- **Query**: Q-01-S1 — Rep Behavioral Scorecard — Step 1 (Mixpanel)
- **Period**: LTM (2025-06-17 to 2026-06-17)
- **Row count**: 46
- **Run date**: 2026-06-17


| username | days_active | total_events | first_event | last_event | customer_targeting | select_a_customer | search_for_customer | product_discovery | search_products | filter_products | config_bundling | order_configured_item | view_kit | order_kit | presentation | email_item_info | create_pdf_catalog | share_my_list | information | view_library_entry | access_sales_portal | view_my_list | create_my_list | edit_my_list | view_cust_favorites | view_ipad_orders | submit_order |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| stepheni | 401 | 19,414 | 2024-11-01 07:34 | 2026-06-16 17:19 | 2,315 | 477 | 1,838 | 13,749 | 13,640 | 98 | 0 | 0 | 0 | 0 | 683 | 5 | 641 | 2 | 45 | 27 | 0 | 10 | 0 | 0 | 164 | 15 | 17 |
| pscalia | 336 | 15,251 | 2024-11-01 09:12 | 2026-06-16 15:54 | 1,722 | 1,692 | 30 | 10,596 | 10,593 | 1 | 0 | 0 | 0 | 0 | 71 | 41 | 16 | 0 | 28 | 22 | 0 | 12 | 0 | 1 | 3 | 2 | 1,500 |
| smeshwork | 449 | 13,908 | 2024-11-01 08:54 | 2026-06-16 13:35 | 3,745 | 1,225 | 2,520 | 5,662 | 5,658 | 4 | 0 | 0 | 0 | 0 | 213 | 2 | 211 | 0 | 55 | 32 | 0 | 0 | 0 | 0 | 25 | 41 | 1,158 |
| cmeshwork | 388 | 12,601 | 2024-11-01 08:03 | 2026-06-16 13:06 | 3,725 | 1,235 | 2,490 | 5,694 | 5,689 | 3 | 0 | 0 | 0 | 0 | 36 | 21 | 15 | 0 | 19 | 10 | 0 | 2 | 0 | 0 | 1 | 47 | 1,473 |
| hspringate | 488 | 10,169 | 2024-11-01 00:20 | 2026-06-16 17:35 | 1,071 | 995 | 76 | 6,454 | 6,453 | 0 | 0 | 0 | 0 | 0 | 49 | 17 | 24 | 0 | 27 | 21 | 0 | 4 | 0 | 0 | 35 | 5 | 782 |
| mcohen | 210 | 8,571 | 2024-11-01 08:34 | 2026-01-09 09:30 | 991 | 973 | 18 | 5,852 | 5,851 | 1 | 0 | 0 | 0 | 0 | 30 | 29 | 0 | 0 | 9 | 9 | 0 | 0 | 0 | 0 | 1 | 2 | 913 |
| dainism | 421 | 7,334 | 2024-11-01 09:11 | 2026-06-16 15:23 | 864 | 170 | 694 | 4,808 | 4,772 | 11 | 0 | 0 | 0 | 0 | 273 | 254 | 19 | 0 | 54 | 26 | 0 | 7 | 0 | 0 | 56 | 5 | 7 |
| kimq | 345 | 6,170 | 2024-11-01 11:59 | 2026-06-15 14:00 | 1,031 | 247 | 784 | 3,032 | 3,025 | 3 | 0 | 0 | 0 | 0 | 139 | 1 | 93 | 1 | 7 | 5 | 0 | 243 | 0 | 29 | 148 | 21 | 1 |
| aatkinson | 288 | 5,796 | 2024-11-01 10:23 | 2026-01-16 15:55 | 570 | 569 | 1 | 2,616 | 2,589 | 27 | 0 | 0 | 0 | 0 | 127 | 9 | 112 | 0 | 9 | 8 | 0 | 160 | 0 | 0 | 55 | 212 | 263 |
| ryana | 368 | 4,616 | 2024-11-01 08:31 | 2026-06-16 16:31 | 1 | 1 | 0 | 3,428 | 3,419 | 9 | 0 | 0 | 0 | 0 | 30 | 19 | 11 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| trudeau-enterprises | 94 | 1,757 | 2026-01-06 13:59 | 2026-06-16 20:04 | 404 | 171 | 233 | 821 | 816 | 5 | 0 | 0 | 0 | 0 | 10 | 2 | 8 | 0 | 0 | 0 | 0 | 1 | 0 | 0 | 3 | 23 | 100 |
| craigo | 128 | 1,224 | 2024-11-01 10:29 | 2025-06-10 16:23 | 0 | 0 | 0 | 765 | 763 | 2 | 0 | 0 | 0 | 0 | 15 | 10 | 0 | 5 | 59 | 4 | 0 | 16 | 0 | 0 | 0 | 0 | 0 |
| mmarsons | 181 | 1,160 | 2024-11-01 13:32 | 2026-06-16 20:42 | 112 | 34 | 78 | 229 | 228 | 1 | 0 | 0 | 0 | 0 | 42 | 3 | 31 | 0 | 9 | 8 | 0 | 88 | 0 | 0 | 18 | 5 | 2 |
| mitchellk | 353 | 990 | 2024-11-01 08:56 | 2026-06-16 11:40 | 4 | 4 | 0 | 273 | 257 | 16 | 0 | 0 | 0 | 0 | 2 | 2 | 0 | 0 | 9 | 7 | 0 | 0 | 0 | 0 | 0 | 0 | 1 |
| joseg | 65 | 374 | 2024-11-06 12:42 | 2025-11-18 16:23 | 46 | 37 | 9 | 189 | 189 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 2 | 2 | 0 | 0 | 0 | 0 | 0 | 4 | 0 |
| jkohler | 75 | 360 | 2024-11-04 14:27 | 2026-06-04 12:15 | 19 | 19 | 0 | 165 | 163 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 2 | 2 | 0 | 0 | 0 | 0 | 0 | 0 | 15 |
| schaefer | 105 | 341 | 2024-11-01 10:28 | 2026-06-16 17:20 | 2 | 2 | 0 | 108 | 106 | 2 | 0 | 0 | 0 | 0 | 2 | 0 | 2 | 0 | 9 | 9 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| mpawlak | 101 | 315 | 2024-11-07 16:18 | 2026-06-05 13:54 | 3 | 3 | 0 | 120 | 120 | 0 | 0 | 0 | 0 | 0 | 3 | 0 | 0 | 0 | 3 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 1 |
| albert | 73 | 302 | 2024-11-06 09:33 | 2026-06-15 12:09 | 10 | 10 | 0 | 113 | 113 | 0 | 0 | 0 | 0 | 0 | 46 | 46 | 0 | 0 | 4 | 2 | 0 | 0 | 0 | 0 | 0 | 0 | 2 |
| bnorthway | 76 | 241 | 2024-11-01 13:48 | 2026-02-19 16:43 | 5 | 5 | 0 | 86 | 86 | 0 | 0 | 0 | 0 | 0 | 1 | 1 | 0 | 0 | 4 | 3 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| lynnw | 52 | 228 | 2024-11-01 13:43 | 2026-05-18 14:14 | 21 | 12 | 9 | 83 | 72 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 13 | 12 | 0 | 0 | 0 | 0 | 0 | 1 | 0 |
| tamerakss | 29 | 178 | 2024-11-11 19:00 | 2026-06-10 15:15 | 0 | 0 | 0 | 108 | 99 | 9 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| ekorn | 92 | 159 | 2024-12-27 16:59 | 2026-05-24 22:57 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| eduardoa | 37 | 119 | 2025-02-27 10:09 | 2026-06-16 15:07 | 3 | 1 | 2 | 42 | 42 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 4 | 3 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| slundstrom | 52 | 117 | 2024-12-21 17:43 | 2026-06-16 12:35 | 3 | 3 | 0 | 9 | 7 | 2 | 0 | 0 | 0 | 0 | 2 | 1 | 1 | 0 | 1 | 1 | 0 | 3 | 0 | 0 | 0 | 0 | 0 |
| jeffw | 44 | 104 | 2024-11-05 10:00 | 2026-06-12 09:32 | 5 | 0 | 5 | 25 | 24 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 2 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| doltmann | 11 | 87 | 2024-11-26 13:55 | 2025-07-23 17:25 | 3 | 3 | 0 | 38 | 34 | 3 | 0 | 0 | 0 | 0 | 2 | 0 | 0 | 2 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 1 | 0 |
| nicole | 55 | 85 | 2024-11-01 10:42 | 2024-12-25 10:44 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| mikej | 24 | 84 | 2024-12-12 11:56 | 2026-04-09 14:57 | 4 | 4 | 0 | 17 | 17 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 7 | 7 | 0 | 2 | 0 | 0 | 5 | 4 | 0 |
| mitchellw | 23 | 84 | 2024-11-27 17:31 | 2026-06-12 09:19 | 2 | 2 | 0 | 22 | 21 | 0 | 0 | 0 | 0 | 0 | 2 | 2 | 0 | 0 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| danapoe | 3 | 38 | 2024-11-06 14:56 | 2024-12-19 15:34 | 0 | 0 | 0 | 3 | 0 | 3 | 0 | 0 | 0 | 0 | 4 | 0 | 2 | 2 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 |
| ballgroup | 12 | 37 | 2025-01-17 14:11 | 2025-09-09 12:03 | 0 | 0 | 0 | 15 | 15 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| mattd | 9 | 37 | 2025-03-11 14:42 | 2026-06-09 11:56 | 3 | 1 | 2 | 11 | 10 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| aland | 3 | 31 | 2026-01-02 12:26 | 2026-06-15 13:43 | 1 | 1 | 0 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 18 | 18 | 0 | 0 | 2 | 2 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| jillwenzel | 1 | 19 | 2026-01-10 01:10 | 2026-01-10 01:23 | 6 | 0 | 6 | 6 | 6 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| milbslater | 4 | 12 | 2025-01-29 21:06 | 2026-01-10 09:43 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| nydia.v@padmalighting.com | 3 | 12 | 2026-05-18 19:41 | 2026-06-04 13:25 | 0 | 0 | 0 | 8 | 8 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| swt | 4 | 10 | 2025-01-05 16:03 | 2025-01-10 08:11 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| dunnlighting | 3 | 9 | 2024-11-04 12:29 | 2025-01-02 11:44 | 1 | 1 | 0 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| andyrals | 2 | 8 | 2025-01-08 13:37 | 2025-01-10 10:13 | 0 | 0 | 0 | 5 | 5 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| natem | 2 | 5 | 2025-08-15 12:38 | 2026-01-19 15:10 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| calebr | 2 | 3 | 2026-01-23 09:29 | 2026-04-06 17:37 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| mkraus | 1 | 3 | 2025-01-05 13:47 | 2025-01-05 13:49 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| mzumbrun | 1 | 3 | 2025-03-26 16:13 | 2025-03-26 21:34 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| nydiavargas | 2 | 2 | 2026-05-18 19:41 | 2026-06-04 13:17 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| nydia-vargas | 1 | 1 | 2026-05-19 13:23 | 2026-05-19 13:23 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |

### Q-01_step2_results.md

# Q-01-S2 Results — Dainolite Ltd. (da, org_id=62)
- **Query**: Q-01-S2 — Rep Behavioral Scorecard — Step 2 (Orders)
- **Period**: LTM (2025-06-17 to 2026-06-17)
- **Row count**: 14
- **Run date**: 2026-06-17


| rep_name | total_orders | total_gmv | avg_order_value | unique_customers |
| --- | --- | --- | --- | --- |
| Peter Scalia | 1,131 | $1.5M | $1,358 | 68 |
| Hilary  Springate | 533 | $944,422 | $1,772 | 34 |
| Charles Meshwork | 1,071 | $835,695 | $780 | 20 |
| Shawna Meshwork | 738 | $551,779 | $748 | 60 |
| Maurice Cohen | 455 | $501,371 | $1,102 | 54 |
| Avril Atkinson | 120 | $155,593 | $1,297 | 26 |
| Russel Trudeau | 100 | $146,243 | $1,462 | 24 |
| Stephen Inglehart | 13 | $42,124 | $3,240 | 6 |
| Kim Quelch | 1 | $26,123 | $26,123 | 1 |
| Magnus Marsons | 2 | $22,171 | $11,086 | 1 |
| Dainis Marsons | 5 | $11,996 | $2,399 | 1 |
| Jerry Kohler | 8 | $5,744 | $718 | 1 |
| Mike Pawlak | 1 | $2,571 | $2,571 | 1 |
| Albert Maldonado | 2 | $2,304 | $1,152 | 1 |

### Q-04_results.md

# Q-04 Results — Dainolite Ltd. (da, org_id=62)
- **Query**: Q-04 — Non-Selling User Role Classification
- **Period**: LTM (2025-06-17 to 2026-06-17)
- **Row count**: 46
- **Run date**: 2026-06-17


| username | days_active | total_events | submit_order | search_products | view_library_entry | library_emails | create_pdf_catalog | data_exports | access_sales_portal | my_list_activity | classified_role |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| stepheni | 401 | 19,414 | 17 | 13,640 | 27 | 18 | 641 | 35 | 0 | 10 | Selling Rep |
| pscalia | 336 | 15,251 | 1,500 | 10,593 | 22 | 6 | 16 | 14 | 0 | 13 | Selling Rep |
| smeshwork | 449 | 13,908 | 1,158 | 5,658 | 32 | 23 | 211 | 0 | 0 | 0 | Selling Rep |
| cmeshwork | 388 | 12,601 | 1,473 | 5,689 | 10 | 9 | 15 | 0 | 0 | 2 | Selling Rep |
| hspringate | 488 | 10,169 | 782 | 6,453 | 21 | 6 | 24 | 8 | 0 | 4 | Selling Rep |
| mcohen | 210 | 8,571 | 913 | 5,851 | 9 | 0 | 0 | 1 | 0 | 0 | Selling Rep |
| dainism | 421 | 7,334 | 7 | 4,772 | 26 | 28 | 19 | 0 | 0 | 7 | Selling Rep |
| kimq | 345 | 6,170 | 1 | 3,025 | 5 | 2 | 93 | 44 | 0 | 272 | Catalog/Data Manager |
| aatkinson | 288 | 5,796 | 263 | 2,589 | 8 | 1 | 112 | 6 | 0 | 160 | Selling Rep |
| ryana | 368 | 4,616 | 0 | 3,419 | 0 | 2 | 11 | 0 | 0 | 0 | Sales Support/Inside Sales |
| trudeau-enterprises | 94 | 1,757 | 100 | 816 | 0 | 0 | 8 | 0 | 0 | 1 | Selling Rep |
| craigo | 128 | 1,224 | 0 | 763 | 4 | 55 | 0 | 0 | 0 | 16 | Content/Library Manager |
| mmarsons | 181 | 1,160 | 2 | 228 | 8 | 1 | 31 | 8 | 0 | 88 | Catalog/Data Manager |
| mitchellk | 353 | 990 | 1 | 257 | 7 | 2 | 0 | 0 | 0 | 0 | Sales Support/Inside Sales |
| joseg | 65 | 374 | 0 | 189 | 2 | 0 | 0 | 0 | 0 | 0 | Low-Activity User |
| jkohler | 75 | 360 | 15 | 163 | 2 | 0 | 0 | 0 | 0 | 0 | Selling Rep |
| schaefer | 105 | 341 | 0 | 106 | 9 | 0 | 2 | 0 | 0 | 0 | Low-Activity User |
| mpawlak | 101 | 315 | 1 | 120 | 0 | 3 | 0 | 3 | 0 | 0 | Low-Activity User |
| albert | 73 | 302 | 2 | 113 | 2 | 2 | 0 | 0 | 0 | 0 | Low-Activity User |
| bnorthway | 76 | 241 | 0 | 86 | 3 | 1 | 0 | 0 | 0 | 0 | Low-Activity User |
| lynnw | 52 | 228 | 0 | 72 | 12 | 1 | 0 | 0 | 0 | 0 | Low-Activity User |
| tamerakss | 29 | 178 | 0 | 99 | 0 | 0 | 0 | 0 | 0 | 0 | Inactive |
| ekorn | 92 | 159 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | Low-Activity User |
| eduardoa | 37 | 119 | 0 | 42 | 3 | 1 | 0 | 0 | 0 | 0 | Low-Activity User |
| slundstrom | 52 | 117 | 0 | 7 | 1 | 0 | 1 | 0 | 0 | 3 | Low-Activity User |
| jeffw | 44 | 104 | 0 | 24 | 1 | 1 | 0 | 0 | 0 | 0 | Low-Activity User |
| doltmann | 11 | 87 | 0 | 34 | 0 | 0 | 0 | 0 | 0 | 2 | Inactive |
| nicole | 55 | 85 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | Low-Activity User |
| mikej | 24 | 84 | 0 | 17 | 7 | 0 | 0 | 0 | 0 | 2 | Inactive |
| mitchellw | 23 | 84 | 0 | 21 | 1 | 0 | 0 | 0 | 0 | 0 | Inactive |
| danapoe | 3 | 38 | 0 | 0 | 0 | 0 | 2 | 0 | 0 | 1 | Inactive |
| ballgroup | 12 | 37 | 0 | 15 | 0 | 0 | 0 | 0 | 0 | 0 | Inactive |
| mattd | 9 | 37 | 0 | 10 | 0 | 0 | 0 | 0 | 0 | 0 | Inactive |
| aland | 3 | 31 | 0 | 1 | 2 | 0 | 0 | 0 | 0 | 0 | Inactive |
| jillwenzel | 1 | 19 | 0 | 6 | 1 | 0 | 0 | 0 | 0 | 0 | Inactive |
| nydia.v@padmalighting.com | 3 | 12 | 0 | 8 | 0 | 0 | 0 | 0 | 0 | 0 | Inactive |
| milbslater | 4 | 12 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | Inactive |
| swt | 4 | 10 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | Inactive |
| dunnlighting | 3 | 9 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | Inactive |
| andyrals | 2 | 8 | 0 | 5 | 0 | 0 | 0 | 0 | 0 | 0 | Inactive |
| natem | 2 | 5 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | Inactive |
| calebr | 2 | 3 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | Inactive |
| mzumbrun | 1 | 3 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | Inactive |
| mkraus | 1 | 3 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | Inactive |
| nydiavargas | 2 | 2 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | Inactive |
| nydia-vargas | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | Inactive |

### Q-05_results.md

# Q-05 Results — Dainolite Ltd. (da, org_id=62)
- **Query**: Q-05 — Seat Utilization
- **Period**: LTM (2025-06-17 to 2026-06-17)
- **Row count**: 1
- **Run date**: 2026-06-17


| active_org_users | logged_in_90d | ordering_users_90d |
| --- | --- | --- |
| 22 | 27 | 7 |

### Q-06_results.md

# Q-06 Results — Dainolite Ltd. (da, org_id=62)
- **Query**: Q-06 — Rep Engagement Trajectory
- **Period**: LTM (2025-06-17 to 2026-06-17)
- **Row count**: 33
- **Run date**: 2026-06-17


| rep_name | logins_prev_90d | logins_current_90d | login_change_pct | orders_prev_90d | orders_current_90d | order_change_pct | gmv_current_90d |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Peter Scalia | 269 | 238 | -11.50 | 377 | 415 | 10.10 | $397,563 |
| Charles Meshwork | 143 | 122 | -14.70 | 230 | 383 | 66.50 | $264,435 |
| Shawna Meshwork | 213 | 235 | 10.30 | 163 | 187 | 14.70 | $128,568 |
| Hilary  Springate | 261 | 222 | -14.90 | 115 | 138 | 20 | $230,826 |
| Russel Trudeau | 101 | 85 | -15.80 | 35 | 65 | 85.70 | $71,939 |
| Jerry Kohler | 7 | 13 | 85.70 | 0 | 7 | — | $5,635 |
| Stephen Inglehart | 161 | 129 | -19.90 | 3 | 1 | -66.70 | $144 |
| Maurice Cohen | 15 | 0 | -100 | 26 | 0 | -100 | $0 |
| Mike Pawlak | 19 | 19 | 0 | 1 | 0 | -100 | $0 |
| Avril Atkinson | 20 | 0 | -100 | 6 | 0 | -100 | $0 |
| Magnus Marsons | 93 | 75 | -19.40 | 2 | 0 | -100 | $0 |
| Kim Quelch | 38 | 54 | 42.10 | 1 | 0 | -100 | $0 |
| Caleb Reiss | 2 | 1 | -50 | — | — | — | — |
| Mike Jeffcoat | 6 | 1 | -83.30 | — | — | — | — |
| Nydia Vargas | 0 | 3 | — | — | — | — | — |
| Steve Lundstrom | 15 | 7 | -53.30 | — | — | — | — |
| Brian Slater | 3 | 0 | -100 | — | — | — | — |
| Angie Schaefer | 21 | 11 | -47.60 | — | — | — | — |
| Bill Northway | 12 | 0 | -100 | — | — | — | — |
| Dainis Marsons | 98 | 120 | 22.40 | — | — | — | — |
| Albert Maldonado | 8 | 5 | -37.50 | — | — | — | — |
| Eric Korn | 6 | 10 | 66.70 | — | — | — | — |
| Lynn Weissberg-Merrill | 10 | 6 | -40 | — | — | — | — |
| Eduardo Armenta | 6 | 8 | 33.30 | — | — | — | — |
| Jill  Wenzel | 2 | 0 | -100 | — | — | — | — |
| Alan Dubrow | 4 | 4 | 0 | — | — | — | — |
| Nate Mailloux | 2 | 0 | -100 | — | — | — | — |
| Jeff Wirrick | 6 | 8 | 33.30 | — | — | — | — |
| Tamera KSS | 9 | 11 | 22.20 | — | — | — | — |
| Matt Dennis | 3 | 1 | -66.70 | — | — | — | — |
| Mitchell Kraus | 82 | 49 | -40.20 | — | — | — | — |
| Mitchell Winston | 13 | 2 | -84.60 | — | — | — | — |
| Ryan Aguilera | 90 | 86 | -4.40 | — | — | — | — |

### Q-18_results.md

(not present — file does not exist or is empty)

### Q-43_results.md

(not present — file does not exist or is empty)

### Q-43_step2_results.md

# Q-43-S2 Results — Dainolite Ltd. (da, org_id=62)
- **Query**: Q-43-S2 — Territory — eCat Order Activity
- **Period**: LTM (2025-06-17 to 2026-06-17)
- **Row count**: 0
- **Run date**: 2026-06-17


*(No data returned)*

### Q-51_results.md

(not present — file does not exist or is empty)

### Q-62_results.md

(not present — file does not exist or is empty)

### Q-63_results.md

# Q-63 Results — Dainolite Ltd. (da, org_id=62)
- **Query**: Q-63 — Presentation-to-Order Conversion
- **Period**: LTM (2025-06-17 to 2026-06-17)
- **Row count**: 12
- **Run date**: 2026-06-17


| rep | accounts_engaged | total_presentations | total_orders | order_rate_pct | conversion_rate_pct | total_searches | total_catalogs | total_emails |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| pscalia | 51 | 2,196 | 403 | 790.20 | 18.40 | 2,195 | 0 | 1 |
| cmeshwork | 14 | 873 | 378 | 2,700 | 43.30 | 872 | 0 | 1 |
| hspringate | 25 | 863 | 136 | 544 | 15.80 | 860 | 2 | 1 |
| smeshwork | 41 | 836 | 177 | 431.70 | 21.20 | 825 | 11 | 0 |
| trudeau-enterprises | 17 | 301 | 57 | 335.30 | 18.90 | 301 | 0 | 0 |
| stepheni | 16 | 183 | 0 | 0 | 0 | 183 | 0 | 0 |
| kimq | 6 | 137 | 0 | 0 | 0 | 134 | 3 | 0 |
| jkohler | 4 | 43 | 7 | 175 | 16.30 | 43 | 0 | 0 |
| dainism | 3 | 34 | 0 | 0 | 0 | 34 | 0 | 0 |
| mmarsons | 1 | 17 | 0 | 0 | 0 | 16 | 1 | 0 |
| eduardoa | 1 | 6 | 0 | 0 | 0 | 6 | 0 | 0 |
| mikej | 1 | 4 | 0 | 0 | 0 | 4 | 0 | 0 |

### Q-64_results.md

(not present — file does not exist or is empty)

### Q-65_results.md

# Q-65 Results — Dainolite Ltd. (da, org_id=62)
- **Query**: Q-65 — Selling vs Admin Time Ratio
- **Period**: LTM (2025-06-17 to 2026-06-17)
- **Row count**: 18
- **Run date**: 2026-06-17


| rep | total_events | selling_events | admin_events | selling_pct | admin_pct |
| --- | --- | --- | --- | --- | --- |
| pscalia | 3,766 | 3,463 | 303 | 92 | 8 |
| cmeshwork | 2,344 | 2,096 | 248 | 89.40 | 10.60 |
| stepheni | 2,584 | 2,274 | 310 | 88 | 12 |
| hspringate | 1,638 | 1,358 | 280 | 82.90 | 17.10 |
| dainism | 1,274 | 1,050 | 224 | 82.40 | 17.60 |
| smeshwork | 2,355 | 1,846 | 509 | 78.40 | 21.60 |
| kimq | 917 | 703 | 214 | 76.70 | 23.30 |
| trudeau-enterprises | 887 | 678 | 209 | 76.40 | 23.60 |
| ryana | 758 | 527 | 231 | 69.50 | 30.50 |
| jkohler | 97 | 61 | 36 | 62.90 | 37.10 |
| lynnw | 22 | 10 | 12 | 45.50 | 54.50 |
| tamerakss | 36 | 15 | 21 | 41.70 | 58.30 |
| eduardoa | 28 | 11 | 17 | 39.30 | 60.70 |
| schaefer | 32 | 12 | 20 | 37.50 | 62.50 |
| mpawlak | 43 | 15 | 28 | 34.90 | 65.10 |
| mmarsons | 233 | 81 | 152 | 34.80 | 65.20 |
| jeffw | 23 | 8 | 15 | 34.80 | 65.20 |
| mitchellk | 85 | 24 | 61 | 28.20 | 71.80 |

### Q-70_results.md

(not present — file does not exist or is empty)

### showroom_scan_results.md

# Showroom Scan Results — Dainolite Ltd. (da, org_id=62)
- **Run date**: 2026-06-17
- **Total flagged**: 0
- **Aggregate GMV**: $0

| Rep Name | Orders | GMV | Source | Classification |
| --- | --- | --- | --- | --- |

**Note**: Pass 1b (non-person entity scan) requires agent review — not executed.

### user_group_mapping.md

# User Group Mapping — Dainolite Ltd. (da, org_id=62)
- **Run date**: 2026-06-17
- **Total Postgres users**: 51
- **Matched to Mixpanel (Q-01 Step 1)**: 39 of 46 (85%)
- **Classification confidence**: LOW
- **Split available**: False

## Group Classification

| User Group (Admin Console) | Bucket | User Count |
| --- | --- | --- |
| US Reps | field_rep | 23 |
| Canadian Reps | field_rep | 10 |
| z-SuperCat | admin_internal | 5 |
| Mgmt | other | 4 |
| CDN Com | other | 3 |
| Canadian Reps | admin_internal | 3 |
| Mgmt | admin_internal | 2 |
| eCat Online Public Site | admin_internal | 1 |

## Aggregate Split

| Bucket | Users | Total Events | Event Share |
| --- | --- | --- | --- |
| field_rep | 32 | 72,283 | 65.1% |
| admin_internal | 2 | 1,170 | 1.1% |
| other | 5 | 37,539 | 33.8% |
