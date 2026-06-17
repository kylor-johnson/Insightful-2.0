# Section 5 Context Bundle — Kalco Lighting / Allegri Crystal (kal)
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

(not present — file does not exist or is empty)

### Q-01_step1_results.md

# Q-01-S1 Results — Kalco Lighting / Allegri Crystal (kal, org_id=146)
- **Query**: Q-01-S1 — Rep Behavioral Scorecard — Step 1 (Mixpanel)
- **Period**: LTM (2025-06-17 to 2026-06-17)
- **Row count**: 79
- **Run date**: 2026-06-17


| username | days_active | total_events | first_event | last_event | customer_targeting | select_a_customer | search_for_customer | product_discovery | search_products | filter_products | config_bundling | order_configured_item | view_kit | order_kit | presentation | email_item_info | create_pdf_catalog | share_my_list | information | view_library_entry | access_sales_portal | view_my_list | create_my_list | edit_my_list | view_cust_favorites | view_ipad_orders | submit_order |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| larosa | 333 | 5,184 | 2024-11-01 14:47 | 2026-06-16 13:32 | 467 | 354 | 113 | 2,751 | 2,598 | 114 | 0 | 0 | 0 | 0 | 91 | 16 | 69 | 1 | 331 | 322 | 61 | 8 | 0 | 0 | 8 | 28 | 9 |
| bob_ross | 360 | 4,634 | 2024-11-01 14:05 | 2026-06-16 11:40 | 702 | 102 | 600 | 1,086 | 1,057 | 29 | 0 | 0 | 0 | 0 | 17 | 11 | 6 | 0 | 292 | 275 | 140 | 37 | 0 | 0 | 5 | 11 | 6 |
| jenmccarty | 241 | 2,932 | 2025-03-13 10:10 | 2026-06-16 10:47 | 111 | 106 | 5 | 435 | 421 | 6 | 0 | 0 | 0 | 0 | 48 | 6 | 38 | 4 | 853 | 845 | 188 | 130 | 0 | 4 | 11 | 38 | 10 |
| rparker2 | 250 | 2,345 | 2024-11-01 15:18 | 2026-06-12 09:33 | 437 | 200 | 237 | 705 | 683 | 15 | 0 | 0 | 0 | 0 | 24 | 1 | 23 | 0 | 286 | 270 | 31 | 0 | 0 | 0 | 10 | 46 | 25 |
| gpassmore | 176 | 2,242 | 2024-11-04 13:19 | 2026-06-16 20:04 | 235 | 94 | 141 | 704 | 656 | 48 | 0 | 0 | 0 | 0 | 36 | 0 | 36 | 0 | 316 | 307 | 127 | 36 | 0 | 0 | 0 | 5 | 0 |
| zrapp | 239 | 2,014 | 2024-11-04 17:02 | 2026-06-16 09:23 | 291 | 126 | 165 | 526 | 397 | 31 | 0 | 0 | 0 | 0 | 25 | 4 | 21 | 0 | 185 | 166 | 162 | 8 | 0 | 0 | 7 | 63 | 6 |
| ccarrillo | 104 | 1,961 | 2025-01-07 08:44 | 2026-04-28 17:55 | 396 | 120 | 276 | 1,062 | 1,027 | 7 | 0 | 0 | 0 | 0 | 42 | 4 | 38 | 0 | 49 | 42 | 6 | 3 | 0 | 0 | 0 | 3 | 72 |
| rjohnson1 | 159 | 1,502 | 2024-11-07 08:28 | 2026-06-09 18:44 | 139 | 139 | 0 | 594 | 592 | 2 | 0 | 0 | 0 | 0 | 18 | 1 | 17 | 0 | 87 | 87 | 18 | 103 | 0 | 2 | 5 | 2 | 0 |
| sfellner | 154 | 1,475 | 2024-11-01 09:25 | 2026-06-15 11:49 | 179 | 126 | 53 | 499 | 469 | 2 | 0 | 0 | 0 | 0 | 5 | 5 | 0 | 0 | 159 | 142 | 32 | 0 | 0 | 0 | 27 | 48 | 23 |
| kgrillo | 155 | 1,429 | 2025-03-19 10:26 | 2026-06-16 16:43 | 216 | 96 | 120 | 352 | 338 | 7 | 0 | 0 | 0 | 0 | 45 | 0 | 45 | 0 | 191 | 187 | 14 | 48 | 0 | 0 | 0 | 12 | 0 |
| jsteele1 | 80 | 1,401 | 2025-03-22 21:07 | 2026-06-06 20:21 | 60 | 60 | 0 | 511 | 508 | 3 | 0 | 0 | 0 | 0 | 18 | 4 | 7 | 3 | 121 | 112 | 37 | 94 | 0 | 0 | 6 | 16 | 1 |
| dbassociates | 195 | 1,375 | 2024-11-01 17:27 | 2026-06-16 18:26 | 132 | 62 | 70 | 469 | 468 | 1 | 0 | 0 | 0 | 0 | 5 | 5 | 0 | 0 | 141 | 118 | 171 | 12 | 0 | 1 | 0 | 1 | 22 |
| bnorthway | 175 | 1,298 | 2024-11-01 13:48 | 2026-06-08 13:31 | 96 | 81 | 15 | 581 | 559 | 22 | 0 | 0 | 0 | 0 | 12 | 12 | 0 | 0 | 55 | 53 | 50 | 22 | 0 | 0 | 2 | 14 | 4 |
| rlent | 68 | 1,284 | 2024-11-19 17:36 | 2025-08-01 12:52 | 64 | 22 | 42 | 315 | 315 | 0 | 0 | 0 | 0 | 0 | 8 | 0 | 1 | 0 | 95 | 94 | 6 | 0 | 0 | 0 | 1 | 3 | 7 |
| grillocs | 275 | 1,162 | 2025-03-14 09:04 | 2026-06-16 12:02 | 357 | 110 | 247 | 232 | 231 | 0 | 0 | 0 | 0 | 0 | 1 | 0 | 0 | 1 | 1 | 1 | 2 | 1 | 0 | 0 | 2 | 6 | 0 |
| doerenc | 144 | 1,157 | 2024-11-01 16:11 | 2026-06-15 16:11 | 147 | 104 | 43 | 384 | 349 | 35 | 0 | 0 | 0 | 0 | 33 | 0 | 33 | 0 | 117 | 117 | 9 | 0 | 0 | 0 | 6 | 13 | 3 |
| kirk_marshall | 222 | 1,147 | 2024-11-04 13:32 | 2026-06-16 08:11 | 84 | 81 | 3 | 260 | 233 | 0 | 0 | 0 | 0 | 0 | 5 | 4 | 1 | 0 | 149 | 104 | 36 | 19 | 0 | 0 | 10 | 26 | 26 |
| dparkin | 378 | 1,104 | 2024-11-01 12:47 | 2026-06-16 11:57 | 65 | 65 | 0 | 167 | 167 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 84 | 69 | 1 | 0 | 0 | 0 | 1 | 11 | 0 |
| bgrillo | 152 | 1,062 | 2025-03-19 10:29 | 2026-06-16 15:44 | 66 | 35 | 31 | 280 | 265 | 11 | 0 | 0 | 0 | 0 | 6 | 0 | 6 | 0 | 213 | 212 | 16 | 24 | 0 | 0 | 0 | 0 | 0 |
| keya | 78 | 882 | 2025-03-19 09:55 | 2026-04-28 15:48 | 94 | 90 | 4 | 390 | 390 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 75 | 75 | 14 | 3 | 0 | 0 | 23 | 28 | 2 |
| jackh | 207 | 869 | 2024-11-01 17:10 | 2026-06-03 08:09 | 10 | 10 | 0 | 231 | 228 | 3 | 0 | 0 | 0 | 0 | 15 | 11 | 4 | 0 | 162 | 126 | 2 | 1 | 0 | 0 | 0 | 0 | 0 |
| trevl | 111 | 812 | 2024-11-01 17:07 | 2026-06-15 12:42 | 145 | 55 | 90 | 243 | 222 | 21 | 0 | 0 | 0 | 0 | 3 | 0 | 3 | 0 | 124 | 121 | 9 | 13 | 0 | 0 | 0 | 7 | 2 |
| broche | 116 | 771 | 2024-11-05 13:57 | 2026-06-15 13:08 | 100 | 96 | 4 | 194 | 183 | 11 | 0 | 0 | 0 | 0 | 8 | 0 | 8 | 0 | 110 | 104 | 0 | 1 | 0 | 0 | 0 | 0 | 4 |
| kirk_johnson | 93 | 741 | 2024-11-08 14:17 | 2026-06-07 22:48 | 82 | 82 | 0 | 291 | 289 | 2 | 0 | 0 | 0 | 0 | 11 | 5 | 6 | 0 | 22 | 22 | 18 | 16 | 0 | 0 | 9 | 16 | 2 |
| cgecowets | 104 | 657 | 2024-11-01 12:56 | 2026-06-16 15:09 | 211 | 123 | 88 | 155 | 149 | 5 | 0 | 0 | 0 | 0 | 11 | 0 | 11 | 0 | 20 | 20 | 6 | 3 | 0 | 0 | 2 | 6 | 0 |
| tomwright | 80 | 620 | 2024-11-08 20:25 | 2026-05-27 15:48 | 55 | 51 | 4 | 397 | 84 | 16 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 9 | 9 | 0 | 0 | 0 | 0 | 0 | 2 | 5 |
| jessicak | 54 | 588 | 2024-11-09 08:22 | 2025-06-12 16:02 | 53 | 29 | 24 | 350 | 339 | 7 | 0 | 0 | 0 | 0 | 8 | 0 | 8 | 0 | 58 | 58 | 3 | 0 | 0 | 0 | 0 | 1 | 0 |
| williamsl | 122 | 575 | 2024-11-18 14:47 | 2026-06-10 10:59 | 143 | 143 | 0 | 102 | 102 | 0 | 0 | 0 | 0 | 0 | 5 | 4 | 0 | 1 | 34 | 29 | 24 | 0 | 0 | 0 | 0 | 2 | 1 |
| charliek | 115 | 550 | 2024-11-13 23:39 | 2026-06-11 10:44 | 31 | 9 | 22 | 63 | 63 | 0 | 0 | 0 | 0 | 0 | 3 | 0 | 3 | 0 | 135 | 109 | 0 | 6 | 0 | 0 | 0 | 0 | 1 |
| schaefer | 116 | 541 | 2024-11-01 09:51 | 2026-06-16 16:56 | 60 | 38 | 22 | 159 | 159 | 0 | 0 | 0 | 0 | 0 | 7 | 2 | 5 | 0 | 20 | 20 | 2 | 2 | 0 | 0 | 0 | 5 | 3 |
| smeshwork | 110 | 485 | 2024-11-11 13:36 | 2026-06-15 11:46 | 37 | 18 | 19 | 110 | 107 | 3 | 0 | 0 | 0 | 0 | 19 | 0 | 19 | 0 | 78 | 54 | 0 | 0 | 0 | 0 | 1 | 1 | 5 |
| davidwinters | 34 | 455 | 2024-11-20 17:59 | 2026-06-12 14:14 | 7 | 5 | 2 | 57 | 54 | 3 | 0 | 0 | 0 | 0 | 1 | 0 | 1 | 0 | 302 | 302 | 11 | 0 | 0 | 0 | 0 | 0 | 0 |
| marymckey | 50 | 438 | 2025-10-08 09:55 | 2026-05-22 17:03 | 118 | 59 | 59 | 161 | 138 | 23 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 28 | 27 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| altonm | 56 | 430 | 2024-11-13 19:06 | 2026-06-03 17:02 | 45 | 23 | 22 | 178 | 163 | 6 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 51 | 43 | 0 | 0 | 0 | 0 | 0 | 1 | 5 |
| rjazimi | 66 | 416 | 2024-11-05 15:49 | 2026-05-28 12:41 | 55 | 45 | 10 | 140 | 115 | 25 | 0 | 0 | 0 | 0 | 7 | 0 | 7 | 0 | 7 | 7 | 4 | 4 | 0 | 0 | 1 | 7 | 2 |
| rocher | 48 | 366 | 2024-11-11 10:15 | 2026-04-25 09:22 | 20 | 10 | 10 | 127 | 120 | 7 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 129 | 129 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| stansimmons | 52 | 347 | 2024-11-08 09:19 | 2025-07-31 10:45 | 26 | 26 | 0 | 111 | 108 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 105 | 97 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| lbellanti | 43 | 335 | 2024-11-01 14:09 | 2026-04-03 15:12 | 44 | 43 | 1 | 52 | 52 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 140 | 140 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| cmagana | 56 | 320 | 2024-11-18 17:00 | 2026-05-01 14:13 | 51 | 33 | 18 | 83 | 70 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 64 | 61 | 12 | 0 | 0 | 0 | 0 | 0 | 0 |
| duaner1 | 40 | 311 | 2024-11-01 11:58 | 2025-02-19 10:08 | 31 | 5 | 26 | 55 | 48 | 7 | 0 | 0 | 0 | 0 | 7 | 7 | 0 | 0 | 42 | 36 | 21 | 0 | 0 | 0 | 0 | 2 | 3 |
| vingato | 56 | 308 | 2025-03-18 08:24 | 2026-06-02 13:41 | 35 | 35 | 0 | 68 | 62 | 1 | 0 | 0 | 0 | 0 | 1 | 1 | 0 | 0 | 78 | 77 | 2 | 0 | 0 | 0 | 0 | 2 | 3 |
| kelley | 73 | 303 | 2025-10-07 22:37 | 2026-06-05 11:34 | 22 | 15 | 7 | 60 | 60 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 55 | 55 | 20 | 0 | 0 | 0 | 0 | 0 | 0 |
| albert | 57 | 295 | 2024-11-13 14:00 | 2026-06-11 16:42 | 33 | 33 | 0 | 86 | 86 | 0 | 0 | 0 | 0 | 0 | 25 | 25 | 0 | 0 | 24 | 5 | 0 | 1 | 0 | 0 | 0 | 0 | 4 |
| cmeshwork | 49 | 286 | 2024-11-11 14:58 | 2026-05-24 13:50 | 3 | 1 | 2 | 70 | 68 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 95 | 84 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| kaceywilliams | 35 | 281 | 2024-11-07 13:14 | 2026-06-16 13:52 | 61 | 34 | 27 | 55 | 55 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 75 | 74 | 2 | 2 | 0 | 0 | 5 | 6 | 0 |
| bpeel | 55 | 274 | 2025-08-13 14:30 | 2026-06-15 13:54 | 35 | 35 | 0 | 37 | 37 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 51 | 44 | 39 | 0 | 0 | 0 | 5 | 1 | 0 |
| lindsey | 25 | 262 | 2025-01-05 22:07 | 2026-05-06 12:38 | 20 | 20 | 0 | 17 | 17 | 0 | 0 | 0 | 0 | 0 | 3 | 1 | 2 | 0 | 0 | 0 | 1 | 7 | 0 | 0 | 0 | 0 | 7 |
| snehal_shah | 29 | 260 | 2024-11-11 17:51 | 2026-05-29 10:58 | 4 | 3 | 1 | 50 | 33 | 10 | 0 | 0 | 0 | 0 | 3 | 3 | 0 | 0 | 90 | 89 | 4 | 0 | 0 | 0 | 0 | 0 | 0 |
| aminkhan | 45 | 210 | 2025-05-20 09:38 | 2026-06-10 13:28 | 35 | 17 | 18 | 26 | 21 | 3 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 21 | 13 | 4 | 0 | 0 | 0 | 0 | 4 | 1 |
| timiek | 26 | 209 | 2024-11-01 12:16 | 2025-02-04 17:41 | 76 | 36 | 40 | 65 | 62 | 3 | 0 | 0 | 0 | 0 | 5 | 5 | 0 | 0 | 10 | 9 | 1 | 0 | 0 | 0 | 0 | 1 | 1 |
| juliej | 31 | 183 | 2025-01-03 00:27 | 2026-05-20 09:55 | 17 | 16 | 1 | 73 | 73 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 30 | 30 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| mitchc | 19 | 139 | 2025-01-08 09:24 | 2026-03-17 16:18 | 11 | 11 | 0 | 33 | 33 | 0 | 0 | 0 | 0 | 0 | 2 | 1 | 1 | 0 | 20 | 18 | 1 | 11 | 0 | 0 | 1 | 3 | 0 |
| carterl | 29 | 134 | 2024-11-08 11:07 | 2026-06-06 22:59 | 22 | 22 | 0 | 40 | 34 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 8 | 8 | 2 | 0 | 0 | 0 | 0 | 4 | 1 |
| daveb | 33 | 129 | 2024-11-04 09:33 | 2025-02-03 17:52 | 11 | 11 | 0 | 33 | 33 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 29 | 0 | 0 | 0 | 0 | 0 | 0 |
| jonmcmahan | 18 | 90 | 2024-11-05 11:45 | 2025-02-05 08:59 | 20 | 12 | 8 | 17 | 15 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 1 | 0 | 0 |
| dpatruno | 13 | 85 | 2024-11-05 16:08 | 2025-01-29 16:15 | 5 | 5 | 0 | 56 | 56 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 3 | 0 | 0 | 0 | 0 | 0 | 0 |
| wmorch | 19 | 70 | 2024-12-03 21:49 | 2026-05-14 10:13 | 5 | 5 | 0 | 22 | 22 | 0 | 0 | 0 | 0 | 0 | 7 | 7 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 1 | 0 |
| cgrady | 7 | 59 | 2024-11-19 11:33 | 2025-01-27 17:21 | 0 | 0 | 0 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 1 | 0 | 1 | 0 | 8 | 8 | 0 | 1 | 0 | 0 | 0 | 0 | 0 |
| jbuzar | 12 | 49 | 2024-11-06 16:22 | 2025-01-03 09:50 | 0 | 0 | 0 | 27 | 27 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| frank-rep | 8 | 48 | 2025-10-08 12:24 | 2026-05-19 17:50 | 2 | 2 | 0 | 5 | 5 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 15 | 15 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| rubenv | 12 | 45 | 2024-11-08 09:29 | 2025-01-31 13:10 | 10 | 10 | 0 | 15 | 15 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 2 | 2 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| ricktaylor | 11 | 43 | 2026-03-02 16:38 | 2026-06-03 13:31 | 15 | 2 | 13 | 9 | 9 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| jmcdowall | 6 | 33 | 2026-04-29 14:48 | 2026-06-04 13:04 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 20 | 15 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| chcarrillo | 1 | 26 | 2025-07-10 00:03 | 2025-07-10 00:32 | 0 | 0 | 0 | 5 | 5 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 15 | 15 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| derich | 5 | 17 | 2025-01-24 16:00 | 2026-01-27 13:41 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 4 | 4 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| light | 3 | 17 | 2025-06-16 16:14 | 2026-06-15 20:21 | 6 | 0 | 6 | 2 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| terrencet | 7 | 17 | 2024-11-07 14:23 | 2025-02-04 09:39 | 0 | 0 | 0 | 2 | 2 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 4 | 3 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| khendrix | 5 | 9 | 2024-11-05 13:21 | 2025-01-14 09:22 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| dwhaley | 5 | 9 | 2024-11-08 16:11 | 2025-03-17 10:51 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| jonv | 6 | 9 | 2025-07-15 09:43 | 2026-02-04 11:09 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| jedson | 5 | 8 | 2024-12-11 11:43 | 2025-01-30 11:52 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| alugo | 2 | 6 | 2025-01-29 16:19 | 2025-01-30 15:57 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| kyla | 1 | 6 | 2026-04-21 10:17 | 2026-04-21 10:26 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| katyrumford | 1 | 5 | 2025-07-28 12:13 | 2025-07-28 16:25 | 0 | 0 | 0 | 2 | 2 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| crodriguez3 | 1 | 3 | 2025-09-25 15:28 | 2025-09-25 15:31 | 0 | 0 | 0 | 1 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| jason_jsna | 1 | 3 | 2024-11-01 12:20 | 2024-11-01 12:22 | 0 | 0 | 0 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| swt | 2 | 3 | 2024-11-11 15:23 | 2025-01-05 15:28 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| joefisher | 1 | 2 | 2025-01-08 10:11 | 2025-01-08 10:11 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| benestrin | 1 | 1 | 2025-05-09 10:18 | 2025-05-09 10:18 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |

### Q-01_step2_results.md

# Q-01-S2 Results — Kalco Lighting / Allegri Crystal (kal, org_id=146)
- **Query**: Q-01-S2 — Rep Behavioral Scorecard — Step 2 (Orders)
- **Period**: LTM (2025-06-17 to 2026-06-17)
- **Row count**: 25
- **Run date**: 2026-06-17


| rep_name | total_orders | total_gmv | avg_order_value | unique_customers |
| --- | --- | --- | --- | --- |
| Claudia Carrillo | 37 | $597,511 | $16,149 | 4 |
| Bob Ross | 4 | $595,484 | $148,871 | 2 |
| Robert Parker | 23 | $355,916 | $15,475 | 8 |
| Scott Fellner | 19 | $195,737 | $10,302 | 5 |
| DBA Associates | 11 | $194,108 | $17,646 | 7 |
| Kirk Marshall | 16 | $139,263 | $8,704 | 9 |
| Cheryl LaRosa | 9 | $134,587 | $14,954 | 6 |
| Tom Wright | 4 | $106,122 | $26,530 | 4 |
| Jenifer McCarty | 10 | $57,919 | $5,792 | 6 |
| Zachary Rapp | 5 | $41,772 | $8,354 | 2 |
| Lindsey Olsen | 6 | $36,447 | $6,074 | 5 |
| Alton Mckey | 3 | $24,520 | $8,173 | 3 |
| Amin Khan | 1 | $23,495 | $23,495 | 1 |
| Rob Azimi | 1 | $18,911 | $18,911 | 1 |
| Vincent Ingato | 1 | $16,832 | $16,832 | 1 |
| Jason Steele | 1 | $8,848 | $8,848 | 1 |
| Albert Maldonado | 3 | $6,348 | $2,116 | 1 |
| Angie Schaefer | 2 | $5,720 | $2,860 | 2 |
| Keya Mistry | 1 | $5,588 | $5,588 | 1 |
| Charlie Kissel | 1 | $4,439 | $4,439 | 1 |
| Brian Roche | 1 | $4,120 | $4,120 | 0 |
| Doeren Sales | 1 | $3,242 | $3,242 | 1 |
| Snehal Shah | 2 | $2,064 | $1,032 | 1 |
| Doeren Carsten | 1 | $1,495 | $1,495 | 1 |
| Shawna Meshwork | 1 | $1,099 | $1,099 | 1 |

### Q-04_results.md

# Q-04 Results — Kalco Lighting / Allegri Crystal (kal, org_id=146)
- **Query**: Q-04 — Non-Selling User Role Classification
- **Period**: LTM (2025-06-17 to 2026-06-17)
- **Row count**: 79
- **Run date**: 2026-06-17


| username | days_active | total_events | submit_order | search_products | view_library_entry | library_emails | create_pdf_catalog | data_exports | access_sales_portal | my_list_activity | classified_role |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| larosa | 333 | 5,184 | 9 | 2,598 | 322 | 9 | 69 | 5 | 61 | 8 | Selling Rep |
| bob_ross | 360 | 4,634 | 6 | 1,057 | 275 | 17 | 6 | 0 | 140 | 37 | Selling Rep |
| jenmccarty | 241 | 2,932 | 10 | 421 | 845 | 8 | 38 | 0 | 188 | 134 | Selling Rep |
| rparker2 | 250 | 2,345 | 25 | 683 | 270 | 16 | 23 | 0 | 31 | 0 | Selling Rep |
| gpassmore | 176 | 2,242 | 0 | 656 | 307 | 9 | 36 | 0 | 127 | 36 | Content/Library Manager |
| zrapp | 239 | 2,014 | 6 | 397 | 166 | 19 | 21 | 0 | 162 | 8 | Selling Rep |
| ccarrillo | 104 | 1,961 | 72 | 1,027 | 42 | 7 | 38 | 0 | 6 | 3 | Selling Rep |
| rjohnson1 | 159 | 1,502 | 0 | 592 | 87 | 0 | 17 | 0 | 18 | 105 | Merchandising/List Curator |
| sfellner | 154 | 1,475 | 23 | 469 | 142 | 17 | 0 | 0 | 32 | 0 | Selling Rep |
| kgrillo | 155 | 1,429 | 0 | 338 | 187 | 4 | 45 | 0 | 14 | 48 | Catalog/Data Manager |
| jsteele1 | 80 | 1,401 | 1 | 508 | 112 | 9 | 7 | 4 | 37 | 94 | Merchandising/List Curator |
| dbassociates | 195 | 1,375 | 22 | 468 | 118 | 23 | 0 | 0 | 171 | 13 | Selling Rep |
| bnorthway | 175 | 1,298 | 4 | 559 | 53 | 2 | 0 | 0 | 50 | 22 | Selling Rep |
| rlent | 68 | 1,284 | 7 | 315 | 94 | 1 | 1 | 7 | 6 | 0 | Selling Rep |
| grillocs | 275 | 1,162 | 0 | 231 | 1 | 0 | 0 | 0 | 2 | 1 | Sales Support/Inside Sales |
| doerenc | 144 | 1,157 | 3 | 349 | 117 | 0 | 33 | 0 | 9 | 0 | Selling Rep |
| kirk_marshall | 222 | 1,147 | 26 | 233 | 104 | 45 | 1 | 0 | 36 | 19 | Selling Rep |
| dparkin | 378 | 1,104 | 0 | 167 | 69 | 15 | 0 | 0 | 1 | 0 | Sales Support/Inside Sales |
| bgrillo | 152 | 1,062 | 0 | 265 | 212 | 1 | 6 | 0 | 16 | 24 | Content/Library Manager |
| keya | 78 | 882 | 2 | 390 | 75 | 0 | 0 | 0 | 14 | 3 | Sales Support/Inside Sales |
| jackh | 207 | 869 | 0 | 228 | 126 | 36 | 4 | 0 | 2 | 1 | Content/Library Manager |
| trevl | 111 | 812 | 2 | 222 | 121 | 3 | 3 | 0 | 9 | 13 | Sales Support/Inside Sales |
| broche | 116 | 771 | 4 | 183 | 104 | 6 | 8 | 0 | 0 | 1 | Selling Rep |
| kirk_johnson | 93 | 741 | 2 | 289 | 22 | 0 | 6 | 0 | 18 | 16 | Sales Support/Inside Sales |
| cgecowets | 104 | 657 | 0 | 149 | 20 | 0 | 11 | 0 | 6 | 3 | Sales Support/Inside Sales |
| tomwright | 80 | 620 | 5 | 84 | 9 | 0 | 0 | 0 | 0 | 0 | Selling Rep |
| jessicak | 54 | 588 | 0 | 339 | 58 | 0 | 8 | 0 | 3 | 0 | Sales Support/Inside Sales |
| williamsl | 122 | 575 | 1 | 102 | 29 | 5 | 0 | 0 | 24 | 0 | Sales Support/Inside Sales |
| charliek | 115 | 550 | 1 | 63 | 109 | 26 | 3 | 0 | 0 | 6 | Content/Library Manager |
| schaefer | 116 | 541 | 3 | 159 | 20 | 0 | 5 | 0 | 2 | 2 | Selling Rep |
| smeshwork | 110 | 485 | 5 | 107 | 54 | 24 | 19 | 0 | 0 | 0 | Selling Rep |
| davidwinters | 34 | 455 | 0 | 54 | 302 | 0 | 1 | 0 | 11 | 0 | Content/Library Manager |
| marymckey | 50 | 438 | 0 | 138 | 27 | 1 | 0 | 0 | 0 | 0 | Low-Activity User |
| altonm | 56 | 430 | 5 | 163 | 43 | 8 | 0 | 0 | 0 | 0 | Selling Rep |
| rjazimi | 66 | 416 | 2 | 115 | 7 | 0 | 7 | 0 | 4 | 4 | Low-Activity User |
| rocher | 48 | 366 | 0 | 120 | 129 | 0 | 0 | 0 | 0 | 0 | Low-Activity User |
| stansimmons | 52 | 347 | 0 | 108 | 97 | 8 | 0 | 0 | 0 | 0 | Low-Activity User |
| lbellanti | 43 | 335 | 0 | 52 | 140 | 0 | 0 | 0 | 0 | 0 | Low-Activity User |
| cmagana | 56 | 320 | 0 | 70 | 61 | 3 | 0 | 0 | 12 | 0 | Low-Activity User |
| duaner1 | 40 | 311 | 3 | 48 | 36 | 6 | 0 | 0 | 21 | 0 | Selling Rep |
| vingato | 56 | 308 | 3 | 62 | 77 | 1 | 0 | 0 | 2 | 0 | Selling Rep |
| kelley | 73 | 303 | 0 | 60 | 55 | 0 | 0 | 0 | 20 | 0 | Low-Activity User |
| albert | 57 | 295 | 4 | 86 | 5 | 19 | 0 | 0 | 0 | 1 | Selling Rep |
| cmeshwork | 49 | 286 | 0 | 68 | 84 | 11 | 0 | 0 | 1 | 0 | Low-Activity User |
| kaceywilliams | 35 | 281 | 0 | 55 | 74 | 1 | 0 | 0 | 2 | 2 | Low-Activity User |
| bpeel | 55 | 274 | 0 | 37 | 44 | 7 | 0 | 0 | 39 | 0 | Low-Activity User |
| lindsey | 25 | 262 | 7 | 17 | 0 | 0 | 2 | 0 | 1 | 7 | Selling Rep |
| snehal_shah | 29 | 260 | 0 | 33 | 89 | 1 | 0 | 0 | 4 | 0 | Inactive |
| aminkhan | 45 | 210 | 1 | 21 | 13 | 8 | 0 | 0 | 4 | 0 | Low-Activity User |
| timiek | 26 | 209 | 1 | 62 | 9 | 1 | 0 | 0 | 1 | 0 | Inactive |
| juliej | 31 | 183 | 0 | 73 | 30 | 0 | 0 | 0 | 0 | 0 | Low-Activity User |
| mitchc | 19 | 139 | 0 | 33 | 18 | 2 | 1 | 0 | 1 | 11 | Inactive |
| carterl | 29 | 134 | 1 | 34 | 8 | 0 | 0 | 0 | 2 | 0 | Inactive |
| daveb | 33 | 129 | 0 | 33 | 0 | 0 | 0 | 0 | 29 | 0 | Low-Activity User |
| jonmcmahan | 18 | 90 | 0 | 15 | 0 | 2 | 0 | 0 | 0 | 0 | Inactive |
| dpatruno | 13 | 85 | 0 | 56 | 0 | 0 | 0 | 0 | 3 | 0 | Inactive |
| wmorch | 19 | 70 | 0 | 22 | 0 | 0 | 0 | 0 | 0 | 0 | Inactive |
| cgrady | 7 | 59 | 0 | 1 | 8 | 0 | 1 | 0 | 0 | 1 | Inactive |
| jbuzar | 12 | 49 | 0 | 27 | 0 | 0 | 0 | 0 | 0 | 0 | Inactive |
| frank-rep | 8 | 48 | 0 | 5 | 15 | 0 | 0 | 0 | 0 | 0 | Inactive |
| rubenv | 12 | 45 | 0 | 15 | 2 | 0 | 0 | 0 | 1 | 0 | Inactive |
| ricktaylor | 11 | 43 | 0 | 9 | 0 | 0 | 0 | 0 | 0 | 0 | Inactive |
| jmcdowall | 6 | 33 | 0 | 0 | 15 | 5 | 0 | 0 | 0 | 0 | Inactive |
| chcarrillo | 1 | 26 | 0 | 5 | 15 | 0 | 0 | 0 | 1 | 0 | Inactive |
| light | 3 | 17 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | Inactive |
| terrencet | 7 | 17 | 0 | 2 | 3 | 1 | 0 | 0 | 0 | 0 | Inactive |
| derich | 5 | 17 | 0 | 0 | 4 | 0 | 0 | 0 | 0 | 0 | Inactive |
| khendrix | 5 | 9 | 0 | 0 | 0 | 0 | 0 | 0 | 2 | 0 | Inactive |
| jonv | 6 | 9 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | Inactive |
| dwhaley | 5 | 9 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | Inactive |
| jedson | 5 | 8 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | Inactive |
| kyla | 1 | 6 | 0 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | Inactive |
| alugo | 2 | 6 | 0 | 0 | 0 | 0 | 0 | 0 | 2 | 0 | Inactive |
| katyrumford | 1 | 5 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 | Inactive |
| jason_jsna | 1 | 3 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | Inactive |
| swt | 2 | 3 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | Inactive |
| crodriguez3 | 1 | 3 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | Inactive |
| joefisher | 1 | 2 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 0 | Inactive |
| benestrin | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | Inactive |

### Q-05_results.md

# Q-05 Results — Kalco Lighting / Allegri Crystal (kal, org_id=146)
- **Query**: Q-05 — Seat Utilization
- **Period**: LTM (2025-06-17 to 2026-06-17)
- **Row count**: 1
- **Run date**: 2026-06-17


| active_org_users | logged_in_90d | ordering_users_90d |
| --- | --- | --- |
| 119 | 53 | 11 |

### Q-06_results.md

# Q-06 Results — Kalco Lighting / Allegri Crystal (kal, org_id=146)
- **Query**: Q-06 — Rep Engagement Trajectory
- **Period**: LTM (2025-06-17 to 2026-06-17)
- **Row count**: 56
- **Run date**: 2026-06-17


| rep_name | logins_prev_90d | logins_current_90d | login_change_pct | orders_prev_90d | orders_current_90d | order_change_pct | gmv_current_90d |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Kirk Marshall | 52 | 38 | -26.90 | 4 | 2 | -50 | $4,372 |
| Bob Ross | 95 | 94 | -1.10 | 1 | 2 | 100 | $563,723 |
| Albert Maldonado | 6 | 9 | 50 | 2 | 1 | -50 | $1,131 |
| Jenifer McCarty | 93 | 75 | -19.40 | 4 | 1 | -75 | $3,680 |
| Charlie Kissel | 31 | 10 | -67.70 | 0 | 1 | — | $4,439 |
| Rob Azimi | 23 | 16 | -30.40 | 1 | 0 | -100 | $0 |
| Jason Steele | 8 | 7 | -12.50 | 1 | 0 | -100 | $0 |
| Claudia Carrillo | 23 | 4 | -82.60 | 15 | 0 | -100 | $0 |
| Robert Parker | 65 | 33 | -49.20 | 13 | 0 | -100 | $0 |
| Amin Khan | 17 | 4 | -76.50 | 1 | 0 | -100 | $0 |
| Angie Schaefer | 23 | 8 | -65.20 | 1 | 0 | -100 | $0 |
| Keya Mistry | 13 | 4 | -69.20 | 1 | 0 | -100 | $0 |
| DBA Associates | 37 | 38 | 2.70 | 8 | 0 | -100 | $0 |
| Tom Wright | 20 | 13 | -35 | 3 | 0 | -100 | $0 |
| Doeren Carsten | 44 | 20 | -54.50 | 1 | 0 | -100 | $0 |
| Cheryl LaRosa | 136 | 92 | -32.40 | 3 | 0 | -100 | $0 |
| Alton Mckey | 13 | 13 | 0 | 3 | 0 | -100 | $0 |
| Scott Fellner | 45 | 34 | -24.40 | 10 | 0 | -100 | $0 |
| Lindsey Olsen | 12 | 4 | -66.70 | 3 | 0 | -100 | $0 |
| Jon Vanderberg | 1 | 0 | -100 | — | — | — | — |
| Zachary Rapp | 68 | 56 | -17.60 | — | — | — | — |
| Mitch Colker | 7 | 0 | -100 | — | — | — | — |
| William  Morch | 0 | 4 | — | — | — | — | — |
| Cynthia  Magana  | 6 | 10 | 66.70 | — | — | — | — |
| Deric Hansen | 2 | 0 | -100 | — | — | — | — |
| Charles Meshwork | 18 | 5 | -72.20 | — | — | — | — |
| Garrett Passmore | 56 | 20 | -64.30 | — | — | — | — |
| Shawna Meshwork | 16 | 15 | -6.30 | — | — | — | — |
| Ken Grillo | 61 | 27 | -55.70 | — | — | — | — |
| Rita Johnson | 32 | 11 | -65.60 | — | — | — | — |
| Kirk Johnson | 34 | 18 | -47.10 | — | — | — | — |
| Jack Helbert | 21 | 18 | -14.30 | — | — | — | — |
| Keeley - Luxeco  Jackson | 46 | 19 | -58.70 | — | — | — | — |
| Carole Gecowets | 13 | 29 | 123.10 | — | — | — | — |
| Beto Grillo | 50 | 39 | -22 | — | — | — | — |
| Bill Northway | 36 | 18 | -50 | — | — | — | — |
| Snehal Shah | 8 | 3 | -62.50 | — | — | — | — |
| Kyla Bosch | 0 | 3 | — | — | — | — | — |
| Julie - Elite Lights  Jenkins | 8 | 10 | 25 | — | — | — | — |
| Vincent Ingato | 21 | 5 | -76.20 | — | — | — | — |
| David Winters | 14 | 3 | -78.60 | — | — | — | — |
| Renee Roche | 4 | 3 | -25 | — | — | — | — |
| James McDowall | 0 | 6 | — | — | — | — | — |
| Carter Likes | 3 | 3 | 0 | — | — | — | — |
| Beth Peel | 30 | 14 | -53.30 | — | — | — | — |
| Kacey Williams | 5 | 2 | -60 | — | — | — | — |
| Dennis  Parkin | 61 | 64 | 4.90 | — | — | — | — |
| Frank Sanchez | 4 | 5 | 25 | — | — | — | — |
| Mary Mckey | 29 | 13 | -55.20 | — | — | — | — |
| Brian Roche | 24 | 13 | -45.80 | — | — | — | — |
| Light Service | 1 | 1 | 0 | — | — | — | — |
| Trevor Lindsay | 13 | 10 | -23.10 | — | — | — | — |
| Grillo Customer Service | 59 | 99 | 67.80 | — | — | — | — |
| Lina Bellanti | 4 | 2 | -50 | — | — | — | — |
| Rick  Taylor | 4 | 6 | 50 | — | — | — | — |
| Larry Williams | 22 | 13 | -40.90 | — | — | — | — |

### Q-18_results.md

(not present — file does not exist or is empty)

### Q-43_results.md

(not present — file does not exist or is empty)

### Q-43_step2_results.md

# Q-43-S2 Results — Kalco Lighting / Allegri Crystal (kal, org_id=146)
- **Query**: Q-43-S2 — Territory — eCat Order Activity
- **Period**: LTM (2025-06-17 to 2026-06-17)
- **Row count**: 0
- **Run date**: 2026-06-17


*(No data returned)*

### Q-51_results.md

# Q-51 Results — Kalco Lighting / Allegri Crystal (kal, org_id=146)
- **Query**: Q-51 — Rep-Level eCat Capture
- **Period**: LTM (2025-06-17 to 2026-06-17)
- **Row count**: 25
- **Run date**: 2026-06-17


| rep_name | rep_number | erp_orders | erp_gmv | erp_customers | ecat_orders | ecat_gmv | ecat_customers | ecat_capture_pct |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| House Account | 0999 | 2,740 | $1.8M | 67 | 0 | $0 | 0 | 0 |
| Pacific Liteforce Sales LLC | 0033 | 1,147 | $1.3M | 87 | 0 | $0 | 0 | 0 |
| CHERYL LA ROSA & ASSOCIATES LL | 0028 | 651 | $1.3M | 75 | 0 | $0 | 0 | 0 |
| GRILLO GROUP | 0061 | 729 | $1.1M | 58 | 0 | $0 | 0 | 0 |
| PACIFIC LTFRCE SALES - NORTH | 0034 | 941 | $790,391 | 25 | 0 | $0 | 0 | 0 |
| RICHARD ALAN & ASSOCIATES S TX | 0307 | 297 | $451,161 | 42 | 0 | $0 | 0 | 0 |
| KRJ SALES, INC. | 0035 | 404 | $426,165 | 23 | 0 | $0 | 0 | 0 |
| A-Z LIGHTING ASSOCIATES | 0029 | 302 | $411,444 | 32 | 0 | $0 | 0 | 0 |
| SPACIAL EFX LLC | 0053 | 302 | $364,723 | 34 | 0 | $0 | 0 | 0 |
| RICHARD ALAN & ASSOCIATES N.TX | 0308 | 184 | $313,044 | 33 | 0 | $0 | 0 | 0 |
| Kirk Marshall Sales | 0011 | 222 | $310,117 | 28 | 0 | $0 | 0 | 0 |
| ELITE SALES GROUP | 0039 | 194 | $257,999 | 18 | 0 | $0 | 0 | 0 |
| Doeren Sales & Associates Inc. | 0019 | 156 | $232,094 | 16 | 0 | $0 | 0 | 0 |
| Alco Lighting Sales | 0037 | 107 | $221,351 | 6 | 0 | $0 | 0 | 0 |
| Northway Lighting  LLC | 0220 | 146 | $211,905 | 18 | 0 | $0 | 0 | 0 |
| ELITE SALES GROUP LA, MS | 0080 | 69 | $211,392 | 15 | 0 | $0 | 0 | 0 |
| BRAND AMBASSADOR | 8888 | 43 | $205,116 | 26 | 0 | $0 | 0 | 0 |
| PACIFIC LITEFORCE NW CK | 0032 | 181 | $174,539 | 23 | 0 | $0 | 0 | 0 |
| WILLIAMS LIGHTING SOURCE | 0300 | 139 | $170,482 | 23 | 0 | $0 | 0 | 0 |
| VINCENT INGTAO SALES | 0062 | 116 | $151,679 | 19 | 0 | $0 | 0 | 0 |
| DBA Associates | 0059 | 114 | $143,761 | 21 | 11 | $194,108 | 7 | 135 |
| ELITE LIGHTING INC | 0057 | 115 | $141,490 | 16 | 0 | $0 | 0 | 0 |
| ELYSIAN STUDIOS LLC | 0063 | 70 | $127,365 | 17 | 0 | $0 | 0 | 0 |
| Kirk Marshall Sales - TN | 0012 | 86 | $120,964 | 10 | 0 | $0 | 0 | 0 |
| MCCARTY SALES & ASSOCIATES | 0060 | 134 | $118,263 | 27 | 0 | $0 | 0 | 0 |

### Q-62_results.md

# Q-62 Results — Kalco Lighting / Allegri Crystal (kal, org_id=146)
- **Query**: Q-62 — Product Launch Velocity by Rep
- **Period**: LTM (2025-06-17 to 2026-06-17)
- **Row count**: 20
- **Run date**: 2026-06-17


| rep_name | new_items_sold | total_new_items | adoption_pct | customers_buying_new | new_item_qty | new_item_revenue | orders_with_new_items |
| --- | --- | --- | --- | --- | --- | --- | --- |
| CHERYL LA ROSA & ASSOCIATES LL | 100 | 400 | 25 | 30 | 212 | 193,105.35 | 82 |
| Pacific Liteforce Sales LLC | 73 | 400 | 18.30 | 22 | 172 | 161,096.20 | 62 |
| GRILLO GROUP | 67 | 400 | 16.80 | 17 | 145 | 146,293.70 | 62 |
| PACIFIC LTFRCE SALES - NORTH | 59 | 400 | 14.80 | 9 | 179 | 95,130.90 | 94 |
| RICHARD ALAN & ASSOCIATES S TX | 51 | 400 | 12.80 | 13 | 92 | 85,656.75 | 37 |
| ELITE SALES GROUP | 55 | 400 | 13.80 | 9 | 90 | 83,873 | 25 |
| Kirk Marshall Sales | 38 | 400 | 9.50 | 14 | 70 | 63,371 | 40 |
| ELITE SALES GROUP LA, MS | 27 | 400 | 6.80 | 6 | 45 | 54,916 | 17 |
| KRJ SALES, INC. | 40 | 400 | 10 | 9 | 62 | 48,089.50 | 33 |
| RICHARD ALAN & ASSOCIATES N.TX | 28 | 400 | 7 | 10 | 52 | 47,295.90 | 24 |
| Doeren Sales & Associates Inc. | 35 | 400 | 8.80 | 5 | 60 | 47,107.05 | 27 |
| DBA Associates | 19 | 400 | 4.80 | 6 | 40 | 39,556 | 10 |
| BRAND AMBASSADOR | 14 | 400 | 3.50 | 8 | 28 | 37,808 | 9 |
| SPACIAL EFX LLC | 27 | 400 | 6.80 | 11 | 48 | 33,886.90 | 24 |
| A-Z LIGHTING ASSOCIATES | 29 | 400 | 7.30 | 12 | 41 | 33,727.20 | 25 |
| WILLIAMS LIGHTING SOURCE | 20 | 400 | 5 | 8 | 45 | 33,492.40 | 23 |
| ELYSIAN STUDIOS LLC | 22 | 400 | 5.50 | 6 | 29 | 25,921 | 7 |
| Northway Lighting  LLC | 18 | 400 | 4.50 | 7 | 22 | 19,424 | 10 |
| PACIFIC LITEFORCE NW CK | 11 | 400 | 2.80 | 7 | 17 | 18,015.35 | 8 |
| CHARLES MESHWORK | 10 | 400 | 2.50 | 5 | 59 | 17,623 | 9 |

### Q-63_results.md

# Q-63 Results — Kalco Lighting / Allegri Crystal (kal, org_id=146)
- **Query**: Q-63 — Presentation-to-Order Conversion
- **Period**: LTM (2025-06-17 to 2026-06-17)
- **Row count**: 20
- **Run date**: 2026-06-17


| rep | accounts_engaged | total_presentations | total_orders | order_rate_pct | conversion_rate_pct | total_searches | total_catalogs | total_emails |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| larosa | 10 | 95 | 0 | 0 | 0 | 93 | 2 | 0 |
| bob_ross | 7 | 85 | 1 | 14.30 | 1.20 | 84 | 1 | 0 |
| kirk_johnson | 1 | 62 | 0 | 0 | 0 | 59 | 3 | 0 |
| rparker2 | 6 | 54 | 0 | 0 | 0 | 51 | 3 | 0 |
| rjazimi | 5 | 37 | 0 | 0 | 0 | 33 | 4 | 0 |
| cgecowets | 4 | 25 | 0 | 0 | 0 | 25 | 0 | 0 |
| grillocs | 3 | 23 | 0 | 0 | 0 | 23 | 0 | 0 |
| kgrillo | 3 | 20 | 0 | 0 | 0 | 18 | 2 | 0 |
| doerenc | 2 | 16 | 0 | 0 | 0 | 10 | 6 | 0 |
| jsteele1 | 2 | 16 | 0 | 0 | 0 | 16 | 0 | 0 |
| tomwright | 2 | 15 | 0 | 0 | 0 | 15 | 0 | 0 |
| zrapp | 1 | 15 | 0 | 0 | 0 | 15 | 0 | 0 |
| bnorthway | 2 | 12 | 0 | 0 | 0 | 12 | 0 | 0 |
| juliej | 1 | 10 | 0 | 0 | 0 | 10 | 0 | 0 |
| gpassmore | 2 | 10 | 0 | 0 | 0 | 9 | 1 | 0 |
| bgrillo | 1 | 9 | 0 | 0 | 0 | 8 | 1 | 0 |
| jenmccarty | 2 | 7 | 1 | 50 | 14.30 | 5 | 0 | 2 |
| marymckey | 1 | 4 | 0 | 0 | 0 | 4 | 0 | 0 |
| vingato | 1 | 4 | 0 | 0 | 0 | 4 | 0 | 0 |
| kelley | 1 | 4 | 0 | 0 | 0 | 4 | 0 | 0 |

### Q-64_results.md

# Q-64 Results — Kalco Lighting / Allegri Crystal (kal, org_id=146)
- **Query**: Q-64 — Rep Engagement vs Account Revenue
- **Period**: LTM (2025-06-17 to 2026-06-17)
- **Row count**: 20
- **Run date**: 2026-06-17


| rep | accounts_touched | avg_touches_per_account | avg_days_per_account | high_engagement_accounts | low_engagement_accounts |
| --- | --- | --- | --- | --- | --- |
| bob_ross | 11 | 78.50 | 2.10 | 6 | 3 |
| jsteele1 | 2 | 28 | 3.50 | 2 | 0 |
| bgrillo | 2 | 21 | 5.50 | 2 | 0 |
| jmcdowall | 1 | 16 | 1 | 1 | 0 |
| kirk_johnson | 12 | 10.90 | 1.80 | 2 | 7 |
| larosa | 24 | 9 | 1.90 | 9 | 9 |
| rjazimi | 9 | 8.60 | 1 | 4 | 3 |
| altonm | 2 | 8.50 | 1.50 | 2 | 0 |
| lbellanti | 1 | 8 | 1 | 1 | 0 |
| rparker2 | 12 | 7.20 | 1.30 | 4 | 5 |
| frank-rep | 1 | 7 | 1 | 0 | 0 |
| grillocs | 28 | 6.60 | 1.30 | 6 | 12 |
| marymckey | 2 | 6.50 | 1.50 | 1 | 0 |
| kgrillo | 8 | 6.50 | 1.50 | 3 | 2 |
| juliej | 3 | 6 | 1.30 | 1 | 1 |
| bnorthway | 7 | 5.60 | 1.40 | 1 | 1 |
| gpassmore | 7 | 5.60 | 1.40 | 2 | 3 |
| cmagana | 10 | 5.30 | 1.20 | 3 | 2 |
| jenmccarty | 6 | 5.20 | 1.70 | 2 | 1 |
| albert | 2 | 5 | 2 | 0 | 0 |

### Q-65_results.md

# Q-65 Results — Kalco Lighting / Allegri Crystal (kal, org_id=146)
- **Query**: Q-65 — Selling vs Admin Time Ratio
- **Period**: LTM (2025-06-17 to 2026-06-17)
- **Row count**: 20
- **Run date**: 2026-06-17


| rep | total_events | selling_events | admin_events | selling_pct | admin_pct |
| --- | --- | --- | --- | --- | --- |
| bob_ross | 1,312 | 1,027 | 285 | 78.30 | 21.70 |
| grillocs | 340 | 203 | 137 | 59.70 | 40.30 |
| ccarrillo | 25 | 14 | 11 | 56 | 44 |
| rparker2 | 179 | 98 | 81 | 54.70 | 45.30 |
| kirk_johnson | 144 | 78 | 66 | 54.20 | 45.80 |
| larosa | 591 | 319 | 272 | 54 | 46 |
| cgecowets | 130 | 69 | 61 | 53.10 | 46.90 |
| jsteele1 | 120 | 63 | 57 | 52.50 | 47.50 |
| ricktaylor | 23 | 12 | 11 | 52.20 | 47.80 |
| doerenc | 106 | 55 | 51 | 51.90 | 48.10 |
| kgrillo | 114 | 58 | 56 | 50.90 | 49.10 |
| albert | 59 | 29 | 30 | 49.20 | 50.80 |
| zrapp | 228 | 106 | 122 | 46.50 | 53.50 |
| rjazimi | 157 | 71 | 86 | 45.20 | 54.80 |
| trevl | 40 | 17 | 23 | 42.50 | 57.50 |
| bnorthway | 80 | 32 | 48 | 40 | 60 |
| rjohnson1 | 35 | 14 | 21 | 40 | 60 |
| gpassmore | 114 | 43 | 71 | 37.70 | 62.30 |
| charliek | 43 | 16 | 27 | 37.20 | 62.80 |
| jackh | 55 | 20 | 35 | 36.40 | 63.60 |

### Q-70_results.md

# Q-70 Results — Kalco Lighting / Allegri Crystal (kal, org_id=146)
- **Query**: Q-70 — Inactive Reps with Territory Revenue
- **Period**: LTM (2025-06-17 to 2026-06-17)
- **Row count**: 0
- **Run date**: 2026-06-17


*(No data returned)*

### showroom_scan_results.md

# Showroom Scan Results — Kalco Lighting / Allegri Crystal (kal, org_id=146)
- **Run date**: 2026-06-17
- **Total flagged**: 0
- **Aggregate GMV**: $0

| Rep Name | Orders | GMV | Source | Classification |
| --- | --- | --- | --- | --- |

**Note**: Pass 1b (non-person entity scan) requires agent review — not executed.

### user_group_mapping.md

# User Group Mapping — Kalco Lighting / Allegri Crystal (kal, org_id=146)
- **Run date**: 2026-06-17
- **Total Postgres users**: 1696
- **Matched to Mixpanel (Q-01 Step 1)**: 63 of 79 (80%)
- **Classification confidence**: LOW
- **Split available**: False

## Group Classification

| User Group (Admin Console) | Bucket | User Count |
| --- | --- | --- |
| Customer Level 3 -  IMAP | other | 643 |
| Customer Level 1 - DN | field_rep | 509 |
| Premier Trade | other | 146 |
| Customer Level 2 - DN | other | 102 |
| Sales Rep | field_rep | 79 |
| Customer Level 3 - MSRP | other | 73 |
| Customer Level 1 - DA | field_rep | 56 |
| Customer Level 3 - QA | other | 23 |
| Admin | admin_internal | 18 |
| IMAP User | other | 18 |
| Customer Level 1 - DE | field_rep | 14 |
| Hospitality Reps | field_rep | 5 |
| Customer Service | admin_internal | 4 |
| Clearance Group | other | 1 |
| Customer Level 1 - DN | admin_internal | 1 |
| Dallas Market | other | 1 |
| Kalco Kiosk | other | 1 |
| Premier Trade Limited Access | other | 1 |
| eCat Online | admin_internal | 1 |

## Aggregate Split

| Bucket | Users | Total Events | Event Share |
| --- | --- | --- | --- |
| field_rep | 57 | 42,945 | 86.2% |
| admin_internal | 6 | 6,893 | 13.8% |
