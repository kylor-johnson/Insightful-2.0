# Section 5 Context Bundle — Hubbardton Forge (hfg)
Run date: 2026-06-17

## Gate Flags

# Gate Flags — Hubbardton Forge (hfg, org_id=165)
- **Run date**: 2026-06-17
- **Report mode**: Mode 1: Standard Intelligence Report

## Primary Gates

| Flag | Value | Evidence |
| --- | --- | --- |
| HAS_CLICKY | True | has_clicky_portal=True |
| HAS_CART | False | recurring_services contains B2B Cart: False; server_order_count=0 — overridden to false |
| HAS_PORTAL_ORDERS | True | portal_order_count=22024, portal_order_gmv=$42.0M |
| HAS_INVENTORY | False | inventory_count=0 |
| HAS_SALES_DATA | True | sales_data_count=44934 |
| HAS_SALES_SECTION | True | qualifying_reps=17 (threshold: >=5) |
| HAS_PEER_DATA | True | segment_peer_comparison row found, segment=Platform-Embedded |
| BENCHMARK_ELIGIBLE | True |  |
| BENCHMARK_CONFIDENCE | N/A |  |
| PEER_GROUP_LEVEL | N/A |  |
| PEER_GROUP_N | 0 |  |
| PEER_GROUP_ID_EFFECTIVE | N/A |  |
| CLICKY_PREFIX | hubbardton_forge_hfg_eol_portal |  |

## Derived Gates

| Flag | Value | Evidence |
| --- | --- | --- |
| VM45_GATE_1 | PASS | erp_gmv=$42.0M > ecat_gmv=$16.7M: True |
| VM45_GATE_2 | PASS | ecat_gmv >= 5% of erp_gmv: True |
| VM45_RENDER | True | Both gates pass |
| QUALIFYING_REP_COUNT | 17 | 17 |
| MIXPANEL_USER_DATA_PRESENT | True | Q-01 Step 1 returned 137 rows |
| SHOWROOM_EXCLUSIONS | 1 | 1 accounts flagged |
| MIXPANEL_ORDER_TRACKING_GAP | False | Postgres LTM orders: 1870, Mixpanel total submit_order (Q-01): 3123 |
| USER_GROUP_SPLIT_AVAILABLE | False | join_rate=86.1%, ambiguous_rate=88.1%, showroom_event_share=3.5% |
| USER_GROUP_JOIN_RATE | 86% | 118 of 137 Mixpanel users matched |
| USER_GROUP_SHOWROOM_EVENT_SHARE | 3% | showroom+admin share of matched events: 3.5% |
| ADMIN_REPS_IN_LEADERBOARD | True | 2 admin/showroom users in leaderboard: Shannon Rose, Retha Boles |

## ERP Enrichment Gates

| Flag | Value | Evidence |
| --- | --- | --- |
| PORTAL_ORDERS_FRESH | True | days_since_last_erp_order=2 (threshold: <=60) |
| PORTAL_REP_DATA_PRESENT | True | distinct_rep_names=47 |
| PORTAL_CUSTOMER_DATA_PRESENT | True | distinct_bill_to_customers=2584 |
| INVENTORY_FRESH | False | inventories last_updated 300d ago (threshold: <=30d) |
| SALES_DATA_FRESH | False | sales_data not found in Q-08 data_versions |
| CUSTOMER_DATA_FRESH | True | customers last_updated 0d ago (threshold: <=30d) |
| HAS_COMMITMENT_DATA | False | commitment_reports_count=0 |
| HAS_NEW_ITEMS | True | new_item_count=57 |
| HAS_BUYER_DATA | False | distinct_buyers_6mo=0 |

## Confidence Tiers

| Flag | Value | Formula Inputs |
| --- | --- | --- |
| SECTION_CONFIDENCE_2 | FULL | See Derived Gate 6 §2 formula |
| SECTION_CONFIDENCE_3 | FULL | See Derived Gate 6 §3 formula |
| SECTION_CONFIDENCE_4 | STRONG | See Derived Gate 6 §4 formula |
| SECTION_CONFIDENCE_5 | FULL | See Derived Gate 6 §5 formula |

## Org Identity

- **Client name**: Hubbardton Forge
- **Shortname**: hfg
- **Org ID**: 165
- **Bundle**: 7
- **Bundle label for report**: 7

## Validation Log

- (none)

## Section Confidence

# Section Confidence Tiers — Hubbardton Forge (hfg, org_id=165)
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
| HAS_INVENTORY | False |
| HAS_SALES_DATA | True |
| INVENTORY_FRESH | False |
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

# Q-01-S1 Results — Hubbardton Forge (hfg, org_id=165)
- **Query**: Q-01-S1 — Rep Behavioral Scorecard — Step 1 (Mixpanel)
- **Period**: LTM (2025-06-17 to 2026-06-17)
- **Row count**: 137
- **Run date**: 2026-06-17


| username | days_active | total_events | first_event | last_event | customer_targeting | select_a_customer | search_for_customer | product_discovery | search_products | filter_products | config_bundling | order_configured_item | view_kit | order_kit | presentation | email_item_info | create_pdf_catalog | share_my_list | information | view_library_entry | access_sales_portal | view_my_list | create_my_list | edit_my_list | view_cust_favorites | view_ipad_orders | submit_order |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| bkrieger | 449 | 15,943 | 2024-12-10 14:35 | 2026-06-16 14:00 | 6,183 | 1,456 | 4,727 | 2,076 | 2,032 | 31 | 1,137 | 1,137 | 0 | 0 | 45 | 11 | 34 | 0 | 1,147 | 1,115 | 690 | 22 | 0 | 0 | 48 | 104 | 31 |
| jgannon | 526 | 12,740 | 2024-11-01 07:05 | 2026-06-16 15:50 | 2,490 | 837 | 1,653 | 2,424 | 2,400 | 18 | 986 | 986 | 0 | 0 | 14 | 10 | 3 | 1 | 2,911 | 2,895 | 1,010 | 18 | 0 | 0 | 68 | 185 | 179 |
| mgoffice | 363 | 12,700 | 2024-11-01 09:52 | 2026-06-16 16:54 | 6,525 | 1,714 | 4,811 | 2,200 | 2,199 | 1 | 1,438 | 1,438 | 0 | 0 | 0 | 0 | 0 | 0 | 94 | 94 | 74 | 0 | 0 | 0 | 4 | 757 | 8 |
| steven | 409 | 11,932 | 2024-11-01 09:21 | 2026-06-16 14:39 | 5,118 | 912 | 4,206 | 1,530 | 1,348 | 2 | 123 | 123 | 0 | 0 | 10 | 2 | 7 | 1 | 2,351 | 2,340 | 164 | 8 | 0 | 0 | 14 | 22 | 0 |
| dunnlighting | 426 | 9,570 | 2024-11-01 13:53 | 2026-06-16 17:58 | 2,761 | 959 | 1,802 | 1,517 | 1,351 | 0 | 968 | 968 | 0 | 0 | 24 | 1 | 23 | 0 | 1,414 | 1,383 | 244 | 17 | 0 | 0 | 15 | 45 | 120 |
| amymatteson | 433 | 7,891 | 2024-11-01 10:11 | 2026-06-16 14:57 | 3,393 | 1,025 | 2,368 | 1,421 | 1,416 | 5 | 821 | 821 | 0 | 0 | 5 | 0 | 5 | 0 | 470 | 456 | 4 | 0 | 0 | 0 | 0 | 10 | 50 |
| rgould | 474 | 7,011 | 2024-11-01 13:08 | 2026-06-16 19:26 | 1,725 | 717 | 1,008 | 1,300 | 1,297 | 3 | 672 | 672 | 0 | 0 | 76 | 34 | 42 | 0 | 1,101 | 1,037 | 95 | 3 | 0 | 0 | 37 | 118 | 77 |
| wguthrie | 305 | 5,920 | 2024-11-01 09:31 | 2026-06-16 15:49 | 2,963 | 602 | 2,361 | 1,024 | 1,022 | 2 | 759 | 759 | 0 | 0 | 0 | 0 | 0 | 0 | 135 | 113 | 2 | 0 | 0 | 0 | 0 | 64 | 531 |
| kgannon | 397 | 4,622 | 2024-11-02 13:19 | 2026-06-16 18:52 | 690 | 317 | 373 | 935 | 932 | 3 | 565 | 565 | 0 | 0 | 18 | 18 | 0 | 0 | 715 | 671 | 461 | 15 | 0 | 0 | 2 | 16 | 91 |
| gduguid | 255 | 3,953 | 2024-11-04 14:32 | 2026-06-16 13:15 | 1,430 | 351 | 1,079 | 779 | 767 | 1 | 616 | 616 | 0 | 0 | 2 | 0 | 2 | 0 | 285 | 285 | 9 | 0 | 0 | 0 | 17 | 35 | 23 |
| sherrij | 308 | 3,741 | 2024-11-01 13:20 | 2026-06-09 12:45 | 1,430 | 438 | 992 | 654 | 654 | 0 | 436 | 436 | 0 | 0 | 1 | 1 | 0 | 0 | 36 | 34 | 1 | 0 | 0 | 0 | 2 | 83 | 306 |
| kclegg | 314 | 3,551 | 2024-11-01 08:22 | 2026-06-12 11:07 | 498 | 283 | 215 | 550 | 533 | 11 | 316 | 316 | 0 | 0 | 0 | 0 | 0 | 0 | 774 | 721 | 191 | 1 | 0 | 0 | 1 | 7 | 217 |
| tannerg | 307 | 3,519 | 2024-11-01 14:28 | 2026-06-16 13:08 | 940 | 324 | 616 | 930 | 916 | 14 | 500 | 500 | 0 | 0 | 22 | 6 | 15 | 0 | 131 | 129 | 69 | 6 | 0 | 0 | 15 | 14 | 72 |
| robantonecchia | 287 | 3,485 | 2024-11-04 07:25 | 2026-06-16 17:33 | 690 | 256 | 434 | 654 | 629 | 7 | 394 | 394 | 0 | 0 | 28 | 0 | 27 | 0 | 758 | 755 | 70 | 4 | 0 | 0 | 5 | 17 | 1 |
| tminutelli | 253 | 3,387 | 2024-11-01 12:54 | 2026-06-15 17:54 | 1,488 | 502 | 986 | 408 | 405 | 1 | 322 | 322 | 0 | 0 | 3 | 0 | 3 | 0 | 11 | 11 | 1 | 0 | 0 | 0 | 0 | 16 | 382 |
| lbelesky | 280 | 3,375 | 2025-02-05 17:17 | 2026-06-16 12:15 | 824 | 232 | 592 | 620 | 456 | 3 | 389 | 389 | 0 | 0 | 15 | 4 | 11 | 0 | 350 | 329 | 199 | 4 | 0 | 0 | 14 | 36 | 87 |
| jenmccarty | 221 | 3,221 | 2025-06-13 16:19 | 2026-06-16 20:17 | 159 | 149 | 10 | 416 | 413 | 2 | 210 | 210 | 0 | 0 | 88 | 2 | 74 | 6 | 827 | 808 | 276 | 138 | 0 | 7 | 12 | 41 | 17 |
| lynnr1 | 202 | 3,202 | 2024-11-02 15:02 | 2026-06-16 14:11 | 1,307 | 384 | 923 | 494 | 494 | 0 | 441 | 441 | 0 | 0 | 0 | 0 | 0 | 0 | 10 | 9 | 0 | 0 | 0 | 0 | 0 | 48 | 320 |
| codyadler | 270 | 3,155 | 2024-11-01 12:12 | 2026-06-12 13:03 | 450 | 112 | 338 | 532 | 526 | 3 | 14 | 14 | 0 | 0 | 32 | 1 | 31 | 0 | 1,178 | 1,154 | 19 | 51 | 0 | 0 | 4 | 4 | 0 |
| gschwartz1 | 150 | 2,968 | 2024-12-10 14:40 | 2025-07-22 17:59 | 778 | 199 | 579 | 466 | 422 | 15 | 149 | 149 | 0 | 0 | 31 | 5 | 20 | 4 | 428 | 402 | 135 | 38 | 0 | 2 | 34 | 50 | 6 |
| jfs | 289 | 2,721 | 2024-11-05 10:47 | 2026-06-16 13:37 | 868 | 139 | 729 | 534 | 526 | 3 | 71 | 71 | 0 | 0 | 5 | 0 | 5 | 0 | 426 | 421 | 4 | 4 | 0 | 0 | 1 | 7 | 4 |
| jimhickey | 326 | 2,704 | 2024-11-06 07:54 | 2026-06-15 09:11 | 345 | 211 | 134 | 221 | 221 | 0 | 148 | 148 | 0 | 0 | 0 | 0 | 0 | 0 | 778 | 676 | 315 | 0 | 0 | 0 | 3 | 15 | 9 |
| aknapp | 169 | 2,594 | 2024-11-06 16:26 | 2026-05-18 09:10 | 274 | 56 | 218 | 333 | 254 | 52 | 112 | 112 | 0 | 0 | 62 | 4 | 56 | 0 | 1,036 | 1,033 | 22 | 45 | 0 | 0 | 45 | 32 | 0 |
| broche | 231 | 2,587 | 2024-11-06 11:07 | 2026-06-14 14:08 | 261 | 256 | 5 | 637 | 634 | 3 | 544 | 544 | 0 | 0 | 23 | 0 | 23 | 0 | 496 | 468 | 11 | 0 | 0 | 0 | 9 | 15 | 3 |
| etibbetts | 168 | 2,408 | 2024-11-01 13:06 | 2026-06-03 11:20 | 435 | 139 | 296 | 293 | 271 | 11 | 133 | 133 | 0 | 0 | 25 | 2 | 23 | 0 | 762 | 753 | 53 | 23 | 0 | 0 | 9 | 27 | 0 |
| mberesford | 196 | 2,270 | 2024-11-01 09:16 | 2025-11-12 12:12 | 788 | 139 | 649 | 313 | 310 | 1 | 56 | 56 | 0 | 0 | 3 | 3 | 0 | 0 | 497 | 481 | 66 | 0 | 0 | 0 | 5 | 15 | 6 |
| jreibel | 503 | 2,190 | 2024-11-01 09:40 | 2026-06-16 11:21 | 458 | 117 | 341 | 458 | 451 | 0 | 97 | 97 | 0 | 0 | 21 | 19 | 2 | 0 | 86 | 72 | 107 | 1 | 0 | 0 | 0 | 0 | 1 |
| dpritchard | 320 | 2,187 | 2024-11-04 13:06 | 2026-06-16 21:23 | 580 | 101 | 479 | 284 | 281 | 1 | 79 | 79 | 0 | 0 | 7 | 5 | 2 | 0 | 203 | 181 | 213 | 3 | 0 | 0 | 1 | 3 | 0 |
| jchon | 200 | 2,134 | 2024-11-01 18:14 | 2026-02-11 15:25 | 1,022 | 260 | 762 | 306 | 305 | 0 | 216 | 216 | 0 | 0 | 0 | 0 | 0 | 0 | 45 | 45 | 1 | 3 | 0 | 0 | 1 | 50 | 5 |
| tstauffacher | 195 | 2,045 | 2024-11-01 15:47 | 2026-06-12 13:45 | 271 | 155 | 116 | 334 | 322 | 9 | 216 | 216 | 0 | 0 | 8 | 4 | 4 | 0 | 602 | 570 | 78 | 10 | 0 | 0 | 3 | 7 | 9 |
| apoindexter | 301 | 2,042 | 2024-11-01 14:38 | 2026-06-16 10:36 | 530 | 145 | 385 | 375 | 372 | 3 | 124 | 124 | 0 | 0 | 64 | 60 | 4 | 0 | 142 | 138 | 62 | 2 | 0 | 0 | 9 | 24 | 4 |
| amcguire | 180 | 1,829 | 2024-11-01 09:58 | 2026-06-16 16:18 | 180 | 38 | 142 | 238 | 237 | 0 | 62 | 62 | 0 | 0 | 19 | 0 | 19 | 0 | 733 | 725 | 7 | 0 | 0 | 0 | 5 | 5 | 1 |
| kimartin | 162 | 1,638 | 2024-11-12 09:58 | 2025-12-26 15:40 | 301 | 91 | 210 | 258 | 256 | 1 | 230 | 230 | 0 | 0 | 12 | 0 | 12 | 0 | 389 | 382 | 0 | 2 | 0 | 0 | 0 | 0 | 14 |
| kgrillo | 155 | 1,630 | 2024-11-01 13:24 | 2026-06-07 17:32 | 236 | 82 | 154 | 227 | 219 | 1 | 86 | 86 | 0 | 0 | 34 | 1 | 33 | 0 | 559 | 557 | 2 | 51 | 0 | 0 | 0 | 6 | 0 |
| starrylightssupport | 126 | 1,613 | 2024-11-04 11:27 | 2025-06-26 13:02 | 322 | 99 | 223 | 477 | 462 | 0 | 160 | 160 | 0 | 0 | 17 | 2 | 15 | 0 | 229 | 228 | 3 | 5 | 0 | 0 | 0 | 3 | 1 |
| ctwigg | 168 | 1,593 | 2024-11-01 12:59 | 2026-06-12 10:42 | 270 | 250 | 20 | 357 | 357 | 0 | 304 | 304 | 0 | 0 | 0 | 0 | 0 | 0 | 4 | 3 | 0 | 0 | 0 | 0 | 1 | 65 | 205 |
| lross | 137 | 1,567 | 2024-11-01 12:19 | 2026-06-11 12:02 | 527 | 187 | 340 | 281 | 280 | 1 | 243 | 243 | 0 | 0 | 0 | 0 | 0 | 0 | 12 | 11 | 2 | 0 | 0 | 0 | 0 | 30 | 171 |
| smicheal | 153 | 1,538 | 2024-11-07 11:34 | 2026-06-16 10:44 | 688 | 139 | 549 | 298 | 298 | 0 | 204 | 204 | 0 | 0 | 0 | 0 | 0 | 0 | 26 | 26 | 0 | 0 | 0 | 0 | 2 | 6 | 3 |
| jeffizower | 117 | 1,486 | 2024-11-01 09:46 | 2026-06-16 16:34 | 306 | 67 | 239 | 216 | 212 | 4 | 161 | 161 | 0 | 0 | 17 | 0 | 17 | 0 | 466 | 465 | 18 | 12 | 0 | 3 | 2 | 5 | 6 |
| pgould | 85 | 1,433 | 2024-12-09 16:32 | 2026-05-18 13:08 | 195 | 54 | 141 | 162 | 162 | 0 | 84 | 84 | 0 | 0 | 8 | 8 | 0 | 0 | 742 | 741 | 3 | 6 | 0 | 0 | 8 | 6 | 17 |
| lightingrep | 90 | 1,424 | 2024-11-04 10:24 | 2026-03-04 20:53 | 234 | 83 | 151 | 353 | 353 | 0 | 195 | 195 | 0 | 0 | 28 | 11 | 16 | 0 | 55 | 48 | 0 | 56 | 0 | 0 | 0 | 183 | 0 |
| vingato | 199 | 1,400 | 2024-11-01 09:25 | 2026-06-12 10:10 | 229 | 229 | 0 | 324 | 311 | 2 | 342 | 342 | 0 | 0 | 1 | 1 | 0 | 0 | 31 | 30 | 6 | 0 | 0 | 0 | 0 | 5 | 14 |
| astauffacher | 77 | 1,347 | 2024-12-30 16:17 | 2026-06-15 10:46 | 73 | 43 | 30 | 124 | 124 | 0 | 74 | 74 | 0 | 0 | 0 | 0 | 0 | 0 | 884 | 872 | 28 | 0 | 0 | 0 | 0 | 0 | 3 |
| jessicam | 121 | 1,194 | 2024-11-01 13:56 | 2026-06-16 12:20 | 374 | 104 | 270 | 139 | 135 | 0 | 115 | 115 | 0 | 0 | 2 | 0 | 2 | 0 | 266 | 265 | 3 | 3 | 0 | 0 | 0 | 2 | 7 |
| sschwartz1 | 94 | 1,145 | 2024-11-01 14:13 | 2026-06-16 09:53 | 196 | 57 | 139 | 153 | 144 | 9 | 185 | 185 | 0 | 0 | 6 | 0 | 6 | 0 | 375 | 336 | 8 | 0 | 0 | 0 | 0 | 0 | 2 |
| ccoxworth | 151 | 1,137 | 2024-11-05 13:41 | 2026-06-15 12:46 | 89 | 59 | 30 | 215 | 215 | 0 | 0 | 0 | 0 | 0 | 4 | 4 | 0 | 0 | 475 | 459 | 1 | 1 | 0 | 0 | 0 | 0 | 0 |
| grillocs | 336 | 1,034 | 2024-11-01 08:57 | 2026-06-16 09:13 | 232 | 87 | 145 | 132 | 132 | 0 | 78 | 78 | 0 | 0 | 1 | 0 | 1 | 0 | 43 | 43 | 1 | 1 | 0 | 0 | 0 | 0 | 0 |
| tripm | 78 | 1,016 | 2024-11-17 10:41 | 2026-05-29 10:21 | 305 | 66 | 239 | 161 | 159 | 1 | 188 | 188 | 0 | 0 | 14 | 2 | 10 | 0 | 94 | 93 | 2 | 3 | 0 | 0 | 0 | 1 | 5 |
| bpeel | 224 | 952 | 2024-11-04 11:36 | 2026-06-16 12:08 | 171 | 165 | 6 | 167 | 167 | 0 | 3 | 3 | 0 | 0 | 0 | 0 | 0 | 0 | 24 | 24 | 147 | 0 | 0 | 0 | 1 | 0 | 0 |
| nstory | 54 | 937 | 2024-11-06 18:20 | 2025-05-28 18:17 | 183 | 34 | 149 | 85 | 85 | 0 | 61 | 61 | 0 | 0 | 0 | 0 | 0 | 0 | 458 | 455 | 12 | 0 | 0 | 0 | 0 | 8 | 0 |
| lightingvision | 38 | 838 | 2024-11-06 22:59 | 2026-02-13 11:18 | 28 | 28 | 0 | 76 | 76 | 0 | 145 | 145 | 0 | 0 | 0 | 0 | 0 | 0 | 417 | 413 | 3 | 0 | 0 | 0 | 0 | 1 | 3 |
| dougg | 59 | 817 | 2024-12-08 15:05 | 2026-06-04 14:40 | 169 | 53 | 116 | 109 | 96 | 9 | 203 | 203 | 0 | 0 | 6 | 0 | 6 | 0 | 112 | 109 | 0 | 0 | 0 | 0 | 2 | 9 | 9 |
| rocher | 71 | 811 | 2024-11-11 09:36 | 2026-04-25 09:18 | 47 | 25 | 22 | 102 | 102 | 0 | 28 | 28 | 0 | 0 | 1 | 0 | 1 | 0 | 436 | 422 | 0 | 0 | 0 | 0 | 0 | 0 | 1 |
| kaceywilliams | 65 | 810 | 2024-11-07 12:35 | 2026-06-16 15:09 | 74 | 33 | 41 | 208 | 208 | 0 | 45 | 45 | 0 | 0 | 1 | 0 | 1 | 0 | 262 | 261 | 22 | 4 | 0 | 0 | 8 | 3 | 0 |
| williamsl | 159 | 800 | 2024-11-11 10:11 | 2026-06-12 14:18 | 186 | 161 | 25 | 190 | 187 | 0 | 25 | 25 | 0 | 0 | 2 | 1 | 1 | 0 | 55 | 47 | 16 | 0 | 0 | 0 | 0 | 0 | 5 |
| lmalchus | 62 | 787 | 2024-11-04 11:09 | 2025-11-21 11:49 | 149 | 54 | 95 | 114 | 111 | 1 | 19 | 19 | 0 | 0 | 14 | 4 | 9 | 1 | 287 | 287 | 2 | 15 | 0 | 0 | 0 | 3 | 0 |
| todd_m | 59 | 715 | 2024-11-01 10:27 | 2026-06-11 13:54 | 22 | 10 | 12 | 30 | 29 | 1 | 10 | 10 | 0 | 0 | 1 | 0 | 1 | 0 | 500 | 497 | 0 | 0 | 0 | 0 | 0 | 1 | 0 |
| dsouthwickdrew | 63 | 712 | 2024-11-15 09:38 | 2026-04-27 14:02 | 49 | 11 | 38 | 37 | 35 | 2 | 25 | 25 | 0 | 0 | 0 | 0 | 0 | 0 | 396 | 396 | 9 | 1 | 0 | 0 | 7 | 12 | 2 |
| nickc | 213 | 709 | 2024-11-06 14:13 | 2026-06-16 11:07 | 19 | 19 | 0 | 95 | 93 | 2 | 11 | 11 | 0 | 0 | 5 | 0 | 5 | 0 | 103 | 101 | 35 | 1 | 0 | 0 | 0 | 3 | 0 |
| czaya | 72 | 683 | 2024-11-03 18:30 | 2025-04-01 18:56 | 132 | 132 | 0 | 99 | 99 | 0 | 58 | 58 | 0 | 0 | 0 | 0 | 0 | 0 | 159 | 159 | 0 | 0 | 0 | 0 | 0 | 0 | 16 |
| rhailpern | 89 | 674 | 2024-11-05 17:02 | 2026-05-18 16:24 | 49 | 47 | 2 | 106 | 106 | 0 | 52 | 52 | 0 | 0 | 0 | 0 | 0 | 0 | 246 | 214 | 1 | 0 | 0 | 0 | 1 | 14 | 2 |
| agautzsch | 19 | 643 | 2024-11-07 22:27 | 2026-04-24 08:44 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 591 | 588 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| vwalker1 | 48 | 582 | 2024-11-19 15:19 | 2025-03-14 16:25 | 265 | 67 | 198 | 73 | 70 | 3 | 18 | 18 | 0 | 0 | 0 | 0 | 0 | 0 | 38 | 38 | 0 | 0 | 0 | 0 | 3 | 38 | 3 |
| srose1 | 64 | 554 | 2024-11-07 12:13 | 2026-06-10 13:04 | 7 | 6 | 1 | 151 | 138 | 13 | 4 | 4 | 0 | 0 | 65 | 0 | 65 | 0 | 84 | 84 | 5 | 2 | 0 | 0 | 0 | 0 | 1 |
| ptodoroff | 115 | 547 | 2024-11-01 16:17 | 2026-06-09 10:12 | 0 | 0 | 0 | 156 | 155 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 175 | 173 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| carterl | 63 | 508 | 2024-11-08 16:32 | 2026-06-15 10:57 | 51 | 51 | 0 | 138 | 136 | 0 | 55 | 55 | 0 | 0 | 2 | 0 | 2 | 0 | 87 | 78 | 14 | 0 | 0 | 0 | 0 | 0 | 5 |
| cframburg | 10 | 466 | 2024-11-05 13:59 | 2024-11-27 11:07 | 0 | 0 | 0 | 177 | 177 | 0 | 0 | 0 | 0 | 0 | 10 | 10 | 0 | 0 | 14 | 11 | 2 | 79 | 0 | 2 | 0 | 0 | 0 |
| jewet4924 | 47 | 452 | 2025-01-10 08:23 | 2026-04-07 20:01 | 49 | 34 | 15 | 105 | 99 | 5 | 39 | 39 | 0 | 0 | 6 | 0 | 6 | 0 | 132 | 127 | 0 | 0 | 0 | 0 | 0 | 0 | 1 |
| rhiggins | 45 | 426 | 2024-11-01 11:11 | 2025-06-06 15:45 | 38 | 14 | 24 | 61 | 39 | 14 | 26 | 26 | 0 | 0 | 5 | 1 | 4 | 0 | 188 | 185 | 4 | 1 | 0 | 0 | 0 | 0 | 1 |
| jfangman | 38 | 388 | 2024-11-13 13:27 | 2026-05-18 18:39 | 129 | 31 | 98 | 81 | 81 | 0 | 79 | 79 | 0 | 0 | 0 | 0 | 0 | 0 | 3 | 2 | 0 | 0 | 0 | 0 | 0 | 0 | 23 |
| maggiem | 36 | 372 | 2024-11-04 11:31 | 2026-03-26 09:48 | 76 | 26 | 50 | 52 | 48 | 0 | 24 | 24 | 0 | 0 | 14 | 0 | 14 | 0 | 31 | 29 | 19 | 15 | 0 | 0 | 0 | 0 | 0 |
| tammymartindsg | 20 | 371 | 2024-11-04 11:54 | 2025-08-26 16:45 | 25 | 11 | 14 | 70 | 70 | 0 | 12 | 12 | 0 | 0 | 0 | 0 | 0 | 0 | 214 | 214 | 0 | 0 | 0 | 0 | 1 | 2 | 0 |
| clscott | 37 | 361 | 2024-11-04 10:16 | 2026-06-06 15:31 | 11 | 0 | 11 | 27 | 16 | 0 | 0 | 0 | 0 | 0 | 2 | 2 | 0 | 0 | 237 | 237 | 0 | 2 | 0 | 0 | 0 | 0 | 0 |
| khastings | 39 | 307 | 2024-11-11 12:02 | 2026-04-16 09:46 | 1 | 1 | 0 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 213 | 213 | 0 | 0 | 0 | 0 | 1 | 1 | 0 |
| nickbrown | 9 | 303 | 2024-11-01 11:47 | 2024-11-26 14:56 | 37 | 1 | 36 | 93 | 93 | 0 | 0 | 0 | 0 | 0 | 5 | 0 | 5 | 0 | 82 | 81 | 1 | 10 | 0 | 0 | 0 | 0 | 0 |
| calberg | 27 | 271 | 2024-11-01 11:27 | 2026-01-27 15:55 | 50 | 26 | 24 | 49 | 43 | 6 | 46 | 46 | 0 | 0 | 0 | 0 | 0 | 0 | 26 | 25 | 7 | 0 | 0 | 0 | 0 | 7 | 10 |
| rboles | 27 | 270 | 2024-11-14 11:05 | 2026-04-30 14:12 | 15 | 6 | 9 | 17 | 15 | 2 | 10 | 10 | 0 | 0 | 5 | 0 | 5 | 0 | 116 | 116 | 10 | 1 | 0 | 0 | 0 | 1 | 4 |
| donna_s | 48 | 268 | 2024-11-07 13:53 | 2025-11-06 16:21 | 9 | 9 | 0 | 44 | 44 | 0 | 101 | 101 | 0 | 0 | 3 | 0 | 3 | 0 | 3 | 3 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| bgrillo | 121 | 258 | 2024-12-02 19:35 | 2026-06-16 14:18 | 13 | 3 | 10 | 2 | 2 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 32 | 32 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| lcarmichael | 27 | 250 | 2025-06-19 15:38 | 2026-06-15 15:51 | 32 | 9 | 23 | 37 | 36 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 92 | 85 | 8 | 0 | 0 | 0 | 9 | 4 | 0 |
| matt | 25 | 239 | 2024-11-18 16:49 | 2026-04-28 12:35 | 10 | 10 | 0 | 31 | 31 | 0 | 34 | 34 | 0 | 0 | 3 | 0 | 3 | 0 | 64 | 64 | 0 | 2 | 0 | 0 | 0 | 0 | 0 |
| vcollins | 42 | 237 | 2025-02-17 18:21 | 2026-06-16 11:56 | 67 | 22 | 45 | 58 | 47 | 1 | 8 | 8 | 0 | 0 | 0 | 0 | 0 | 0 | 12 | 12 | 3 | 1 | 0 | 0 | 0 | 0 | 0 |
| mgraham | 35 | 237 | 2024-11-01 12:08 | 2026-05-08 14:02 | 89 | 19 | 70 | 22 | 20 | 2 | 16 | 16 | 0 | 0 | 0 | 0 | 0 | 0 | 25 | 23 | 3 | 0 | 0 | 0 | 1 | 1 | 3 |
| kellyk | 19 | 230 | 2024-11-01 12:22 | 2024-11-26 15:23 | 62 | 12 | 50 | 15 | 15 | 0 | 7 | 7 | 0 | 0 | 3 | 3 | 0 | 0 | 60 | 56 | 9 | 0 | 0 | 0 | 0 | 0 | 0 |
| kathys | 20 | 205 | 2024-11-04 11:10 | 2025-01-06 21:53 | 5 | 5 | 0 | 127 | 127 | 0 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 17 | 15 | 10 | 0 | 0 | 0 | 0 | 0 | 0 |
| pres81224 | 21 | 178 | 2025-01-08 08:08 | 2026-06-11 12:47 | 28 | 6 | 22 | 25 | 23 | 2 | 16 | 16 | 0 | 0 | 0 | 0 | 0 | 0 | 61 | 59 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| troyk | 30 | 177 | 2024-11-04 10:56 | 2026-06-12 17:42 | 14 | 4 | 10 | 61 | 61 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 13 | 9 | 18 | 0 | 0 | 0 | 0 | 0 | 0 |
| liz_n | 75 | 177 | 2024-11-03 11:09 | 2025-12-09 19:33 | 10 | 7 | 3 | 21 | 21 | 0 | 13 | 13 | 0 | 0 | 2 | 0 | 2 | 0 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| starrylights | 9 | 173 | 2024-12-09 11:19 | 2025-01-22 19:56 | 8 | 7 | 1 | 45 | 45 | 0 | 39 | 39 | 0 | 0 | 0 | 0 | 0 | 0 | 44 | 41 | 4 | 0 | 0 | 0 | 0 | 0 | 2 |
| mmccarthy1 | 24 | 164 | 2024-11-01 10:08 | 2025-04-21 15:59 | 30 | 30 | 0 | 34 | 34 | 0 | 18 | 18 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 18 |
| sorourke | 12 | 150 | 2024-11-01 14:27 | 2026-05-05 16:55 | 6 | 2 | 4 | 43 | 23 | 20 | 8 | 8 | 0 | 0 | 24 | 0 | 24 | 0 | 13 | 13 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| pjames1 | 16 | 130 | 2025-02-07 09:59 | 2026-06-03 15:09 | 30 | 10 | 20 | 32 | 31 | 0 | 23 | 23 | 0 | 0 | 0 | 0 | 0 | 0 | 7 | 7 | 1 | 0 | 0 | 0 | 2 | 2 | 0 |
| jose | 28 | 115 | 2024-11-26 12:26 | 2026-06-16 08:17 | 10 | 3 | 7 | 1 | 1 | 0 | 5 | 5 | 0 | 0 | 0 | 0 | 0 | 0 | 41 | 40 | 0 | 0 | 0 | 0 | 0 | 0 | 1 |
| monicam | 11 | 108 | 2024-11-04 14:33 | 2025-06-17 15:46 | 2 | 2 | 0 | 6 | 5 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 75 | 71 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| kmurphy4 | 18 | 100 | 2024-11-12 09:21 | 2026-04-22 23:36 | 2 | 2 | 0 | 30 | 30 | 0 | 0 | 0 | 0 | 0 | 3 | 1 | 2 | 0 | 0 | 0 | 2 | 1 | 0 | 0 | 0 | 0 | 0 |
| eddiev | 18 | 95 | 2024-11-05 23:03 | 2025-01-28 23:35 | 10 | 10 | 0 | 41 | 41 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 6 | 6 | 0 | 0 | 0 | 0 | 1 | 2 | 0 |
| aminkhan | 53 | 93 | 2024-11-04 11:23 | 2026-06-10 13:06 | 0 | 0 | 0 | 3 | 3 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| rschwartz1 | 4 | 88 | 2024-11-04 14:14 | 2026-06-11 09:23 | 8 | 2 | 6 | 34 | 34 | 0 | 34 | 34 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 1 | 3 | 0 | 0 | 0 | 0 | 1 | 0 |
| zcarranta | 12 | 82 | 2025-11-14 12:50 | 2026-05-29 14:01 | 5 | 3 | 2 | 3 | 3 | 0 | 15 | 15 | 0 | 0 | 0 | 0 | 0 | 0 | 25 | 25 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| jlindquist | 8 | 79 | 2024-11-13 10:47 | 2025-01-15 12:12 | 13 | 3 | 10 | 21 | 21 | 0 | 17 | 17 | 0 | 0 | 0 | 0 | 0 | 0 | 6 | 6 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| hschwartz1 | 37 | 76 | 2024-11-12 07:30 | 2026-06-16 10:40 | 0 | 0 | 0 | 3 | 2 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 2 | 2 | 0 | 1 | 0 | 0 | 0 | 0 | 0 |
| stevelinder | 28 | 72 | 2025-01-02 15:43 | 2026-06-15 18:04 | 2 | 2 | 0 | 5 | 5 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 8 | 8 | 0 | 0 | 0 | 0 | 1 | 1 | 0 |
| pcarlson | 30 | 72 | 2024-11-12 14:44 | 2026-05-22 19:01 | 14 | 4 | 10 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| aframburg | 9 | 70 | 2024-11-05 10:54 | 2024-12-05 15:53 | 11 | 5 | 6 | 21 | 19 | 0 | 3 | 3 | 0 | 0 | 2 | 0 | 1 | 1 | 1 | 1 | 0 | 3 | 0 | 0 | 0 | 0 | 0 |
| terry | 11 | 64 | 2024-11-28 23:05 | 2025-09-05 12:29 | 6 | 6 | 0 | 10 | 7 | 3 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 2 | 2 | 0 | 0 | 0 | 0 | 2 | 2 | 0 |
| rluttrell1 | 7 | 64 | 2025-01-07 09:49 | 2026-01-15 12:01 | 11 | 3 | 8 | 12 | 12 | 0 | 7 | 7 | 0 | 0 | 0 | 0 | 0 | 0 | 12 | 12 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| sarahp | 8 | 64 | 2026-04-09 12:13 | 2026-06-10 10:37 | 17 | 4 | 13 | 9 | 9 | 0 | 2 | 2 | 0 | 0 | 1 | 0 | 1 | 0 | 5 | 5 | 0 | 4 | 0 | 0 | 1 | 2 | 0 |
| bstout | 7 | 53 | 2024-11-27 11:05 | 2025-01-30 11:36 | 20 | 15 | 5 | 8 | 8 | 0 | 10 | 10 | 0 | 0 | 1 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| layla_c | 15 | 52 | 2024-11-05 15:12 | 2024-12-19 11:54 | 6 | 2 | 4 | 18 | 18 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| tbierowski | 17 | 48 | 2024-12-30 12:31 | 2026-06-16 15:50 | 3 | 3 | 0 | 6 | 6 | 0 | 4 | 4 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| nandrus1 | 7 | 45 | 2026-04-25 16:35 | 2026-05-12 18:28 | 17 | 3 | 14 | 2 | 2 | 0 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 2 | 3 | 0 |
| alarrick | 8 | 43 | 2025-01-06 18:18 | 2025-03-31 14:20 | 14 | 4 | 10 | 7 | 7 | 0 | 6 | 6 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 3 |
| zachscar | 1 | 34 | 2026-02-02 18:51 | 2026-02-02 20:07 | 1 | 1 | 0 | 12 | 12 | 0 | 18 | 18 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| martinb | 10 | 34 | 2024-11-08 14:11 | 2025-01-04 20:42 | 4 | 4 | 0 | 7 | 7 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 2 | 2 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| earp727 | 13 | 32 | 2025-01-15 14:57 | 2026-04-17 14:35 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 1 | 0 | 0 | 10 | 10 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| dkapalka | 6 | 28 | 2024-11-04 10:53 | 2025-01-10 14:33 | 3 | 3 | 0 | 2 | 2 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| jwilson | 3 | 25 | 2025-06-16 14:08 | 2026-01-28 15:06 | 2 | 1 | 1 | 9 | 9 | 0 | 9 | 9 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| philcook | 15 | 25 | 2025-01-23 12:18 | 2026-02-02 22:05 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| jarnoldenlight | 9 | 22 | 2025-01-07 21:01 | 2026-04-02 15:26 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 9 | 9 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| mote1 | 8 | 22 | 2025-02-04 11:12 | 2026-03-05 22:55 | 6 | 3 | 3 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 1 | 0 | 0 | 1 | 1 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| ptheos | 3 | 21 | 2025-10-16 09:24 | 2026-04-20 16:35 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 13 | 13 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| jskula | 5 | 17 | 2025-01-02 12:33 | 2026-04-07 15:01 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 7 | 4 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| jonv | 9 | 15 | 2025-01-06 15:01 | 2026-01-24 12:09 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| swt | 7 | 15 | 2024-11-04 08:52 | 2025-06-18 06:23 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| brittainc | 3 | 14 | 2024-11-12 09:24 | 2024-12-10 13:57 | 1 | 1 | 0 | 5 | 5 | 0 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| brentsanders | 3 | 13 | 2025-09-22 11:58 | 2026-02-28 14:18 | 0 | 0 | 0 | 2 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| tess | 5 | 13 | 2026-01-20 10:22 | 2026-04-17 10:20 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| mmullen1 | 2 | 12 | 2024-12-04 20:21 | 2024-12-09 08:47 | 0 | 0 | 0 | 5 | 5 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| bodonnell | 3 | 11 | 2025-01-16 16:02 | 2026-04-14 15:59 | 0 | 0 | 0 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 3 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| mrose1 | 2 | 10 | 2025-11-18 17:36 | 2026-03-03 13:56 | 3 | 1 | 2 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| djorge | 2 | 10 | 2026-06-09 12:24 | 2026-06-16 15:17 | 1 | 1 | 0 | 2 | 2 | 0 | 3 | 3 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 1 |
| aheald | 1 | 8 | 2026-06-12 10:43 | 2026-06-12 10:45 | 1 | 1 | 0 | 2 | 2 | 0 | 2 | 2 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 1 |
| pmarr | 2 | 6 | 2025-08-12 10:17 | 2025-08-14 10:37 | 0 | 0 | 0 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| tburgess | 3 | 6 | 2024-11-06 09:52 | 2025-09-21 21:39 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| rphillips1 | 2 | 4 | 2025-08-25 11:52 | 2026-04-20 12:49 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| thel84 | 1 | 2 | 2025-12-30 14:52 | 2025-12-30 14:53 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| dougy | 1 | 1 | 2025-01-15 13:24 | 2025-01-15 13:24 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |

### Q-01_step2_results.md

# Q-01-S2 Results — Hubbardton Forge (hfg, org_id=165)
- **Query**: Q-01-S2 — Rep Behavioral Scorecard — Step 2 (Orders)
- **Period**: LTM (2025-06-17 to 2026-06-17)
- **Row count**: 41
- **Run date**: 2026-06-17


| rep_name | total_orders | total_gmv | avg_order_value | unique_customers |
| --- | --- | --- | --- | --- |
| Wayne Guthrie | 337 | $7.0M | $20,662 | 40 |
| Tony Minutelli | 207 | $2.1M | $10,114 | 38 |
| Lynn  Ross | 226 | $1.4M | $6,220 | 47 |
| Karen Clegg | 148 | $1.3M | $9,117 | 41 |
| Sherri Juhl | 174 | $1.0M | $5,847 | 25 |
| Chris Twigg | 131 | $745,256 | $5,689 | 1 |
| Lynn Ross | 98 | $717,701 | $7,323 | 24 |
| Julie Gannon | 110 | $437,231 | $3,975 | 56 |
| Dunn Lighting | 76 | $294,335 | $3,873 | 50 |
| Brad Krieger | 28 | $255,773 | $9,135 | 21 |
| Randy Gould | 47 | $210,827 | $4,486 | 29 |
| Kevin Gannon | 66 | $188,322 | $2,853 | 27 |
| Lisa Belesky | 49 | $164,271 | $3,352 | 19 |
| Tanner Gould | 41 | $153,331 | $3,740 | 22 |
| John Fangman | 16 | $131,317 | $8,207 | 7 |
| Amy Matteson | 25 | $102,589 | $4,104 | 21 |
| Jenifer McCarty | 15 | $78,084 | $5,206 | 9 |
| Jessica - Ricci sales Mason | 4 | $64,445 | $16,111 | 1 |
| Geno Schwartz | 2 | $53,330 | $26,665 | 1 |
| Doug Glassman | 6 | $48,184 | $8,031 | 6 |
| Tami Stauffacher | 5 | $44,197 | $8,839 | 5 |
| Penny Gould | 8 | $34,810 | $4,351 | 6 |
| Jim Hickey | 7 | $26,798 | $3,828 | 3 |
| Grant Duguid | 5 | $24,419 | $4,884 | 3 |
| Trip McKenzie | 4 | $23,168 | $5,792 | 4 |
| Martha Graham & Associates Office | 5 | $20,656 | $4,131 | 4 |
| Carter Likes | 3 | $18,945 | $6,315 | 3 |
| Larry Williams | 2 | $14,466 | $7,233 | 1 |
| Sam  Schwartz | 1 | $11,140 | $11,140 | 0 |
| Christine Alberg | 2 | $9,146 | $4,573 | 1 |
| Vincent Ingato | 6 | $8,919 | $1,486 | 5 |
| Amy  Poindexter | 1 | $5,508 | $5,508 | 0 |
| Jose Echarte | 1 | $5,340 | $5,340 | 1 |
| Shannon Rose | 1 | $4,876 | $4,876 | 1 |
| Jeff Izower | 5 | $4,843 | $968 | 4 |
| Retha Boles | 1 | $4,303 | $4,303 | 1 |
| Alyssa  Heald | 1 | $3,840 | $3,840 | 1 |
| Jeff Stander | 2 | $2,478 | $1,239 | 2 |
| Stacey  Micheal | 1 | $2,299 | $2,299 | 1 |
| Jessica Mason | 2 | $2,093 | $1,046 | 1 |
| Denise Jorge | 1 | $1,104 | $1,104 | 1 |

### Q-04_results.md

# Q-04 Results — Hubbardton Forge (hfg, org_id=165)
- **Query**: Q-04 — Non-Selling User Role Classification
- **Period**: LTM (2025-06-17 to 2026-06-17)
- **Row count**: 137
- **Run date**: 2026-06-17


| username | days_active | total_events | submit_order | search_products | view_library_entry | library_emails | create_pdf_catalog | data_exports | access_sales_portal | my_list_activity | classified_role |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| bkrieger | 449 | 15,943 | 31 | 2,032 | 1,115 | 32 | 34 | 0 | 690 | 22 | Selling Rep |
| jgannon | 526 | 12,740 | 179 | 2,400 | 2,895 | 16 | 3 | 0 | 1,010 | 18 | Selling Rep |
| mgoffice | 363 | 12,700 | 8 | 2,199 | 94 | 0 | 0 | 0 | 74 | 0 | Selling Rep |
| steven | 409 | 11,932 | 0 | 1,348 | 2,340 | 11 | 7 | 0 | 164 | 8 | Content/Library Manager |
| dunnlighting | 426 | 9,570 | 120 | 1,351 | 1,383 | 31 | 23 | 0 | 244 | 17 | Selling Rep |
| amymatteson | 433 | 7,891 | 50 | 1,416 | 456 | 14 | 5 | 0 | 4 | 0 | Selling Rep |
| rgould | 474 | 7,011 | 77 | 1,297 | 1,037 | 64 | 42 | 0 | 95 | 3 | Selling Rep |
| wguthrie | 305 | 5,920 | 531 | 1,022 | 113 | 22 | 0 | 0 | 2 | 0 | Selling Rep |
| kgannon | 397 | 4,622 | 91 | 932 | 671 | 44 | 0 | 0 | 461 | 15 | Selling Rep |
| gduguid | 255 | 3,953 | 23 | 767 | 285 | 0 | 2 | 0 | 9 | 0 | Selling Rep |
| sherrij | 308 | 3,741 | 306 | 654 | 34 | 2 | 0 | 0 | 1 | 0 | Selling Rep |
| kclegg | 314 | 3,551 | 217 | 533 | 721 | 53 | 0 | 0 | 191 | 1 | Selling Rep |
| tannerg | 307 | 3,519 | 72 | 916 | 129 | 2 | 15 | 1 | 69 | 6 | Selling Rep |
| robantonecchia | 287 | 3,485 | 1 | 629 | 755 | 3 | 27 | 1 | 70 | 4 | Content/Library Manager |
| tminutelli | 253 | 3,387 | 382 | 405 | 11 | 0 | 3 | 0 | 1 | 0 | Selling Rep |
| lbelesky | 280 | 3,375 | 87 | 456 | 329 | 21 | 11 | 0 | 199 | 4 | Selling Rep |
| jenmccarty | 221 | 3,221 | 17 | 413 | 808 | 19 | 74 | 6 | 276 | 145 | Selling Rep |
| lynnr1 | 202 | 3,202 | 320 | 494 | 9 | 1 | 0 | 0 | 0 | 0 | Selling Rep |
| codyadler | 270 | 3,155 | 0 | 526 | 1,154 | 24 | 31 | 0 | 19 | 51 | Content/Library Manager |
| gschwartz1 | 150 | 2,968 | 6 | 422 | 402 | 26 | 20 | 2 | 135 | 40 | Selling Rep |
| jfs | 289 | 2,721 | 4 | 526 | 421 | 5 | 5 | 0 | 4 | 4 | Selling Rep |
| jimhickey | 326 | 2,704 | 9 | 221 | 676 | 102 | 0 | 0 | 315 | 0 | Selling Rep |
| aknapp | 169 | 2,594 | 0 | 254 | 1,033 | 3 | 56 | 2 | 22 | 45 | Content/Library Manager |
| broche | 231 | 2,587 | 3 | 634 | 468 | 28 | 23 | 0 | 11 | 0 | Selling Rep |
| etibbetts | 168 | 2,408 | 0 | 271 | 753 | 9 | 23 | 0 | 53 | 23 | Content/Library Manager |
| mberesford | 196 | 2,270 | 6 | 310 | 481 | 16 | 0 | 0 | 66 | 0 | Selling Rep |
| jreibel | 503 | 2,190 | 1 | 451 | 72 | 14 | 2 | 0 | 107 | 1 | Analytics/Portal User |
| dpritchard | 320 | 2,187 | 0 | 281 | 181 | 22 | 2 | 0 | 213 | 3 | Content/Library Manager |
| jchon | 200 | 2,134 | 5 | 305 | 45 | 0 | 0 | 0 | 1 | 3 | Selling Rep |
| tstauffacher | 195 | 2,045 | 9 | 322 | 570 | 32 | 4 | 0 | 78 | 10 | Selling Rep |
| apoindexter | 301 | 2,042 | 4 | 372 | 138 | 4 | 4 | 0 | 62 | 2 | Selling Rep |
| amcguire | 180 | 1,829 | 1 | 237 | 725 | 8 | 19 | 0 | 7 | 0 | Content/Library Manager |
| kimartin | 162 | 1,638 | 14 | 256 | 382 | 7 | 12 | 0 | 0 | 2 | Selling Rep |
| kgrillo | 155 | 1,630 | 0 | 219 | 557 | 2 | 33 | 0 | 2 | 51 | Content/Library Manager |
| starrylightssupport | 126 | 1,613 | 1 | 462 | 228 | 1 | 15 | 0 | 3 | 5 | Content/Library Manager |
| ctwigg | 168 | 1,593 | 205 | 357 | 3 | 1 | 0 | 0 | 0 | 0 | Selling Rep |
| lross | 137 | 1,567 | 171 | 280 | 11 | 1 | 0 | 0 | 2 | 0 | Selling Rep |
| smicheal | 153 | 1,538 | 3 | 298 | 26 | 0 | 0 | 0 | 0 | 0 | Selling Rep |
| jeffizower | 117 | 1,486 | 6 | 212 | 465 | 1 | 17 | 0 | 18 | 15 | Selling Rep |
| pgould | 85 | 1,433 | 17 | 162 | 741 | 1 | 0 | 0 | 3 | 6 | Selling Rep |
| lightingrep | 90 | 1,424 | 0 | 353 | 48 | 7 | 16 | 1 | 0 | 56 | Merchandising/List Curator |
| vingato | 199 | 1,400 | 14 | 311 | 30 | 1 | 0 | 0 | 6 | 0 | Selling Rep |
| astauffacher | 77 | 1,347 | 3 | 124 | 872 | 12 | 0 | 0 | 28 | 0 | Selling Rep |
| jessicam | 121 | 1,194 | 7 | 135 | 265 | 1 | 2 | 0 | 3 | 3 | Selling Rep |
| sschwartz1 | 94 | 1,145 | 2 | 144 | 336 | 39 | 6 | 0 | 8 | 0 | Content/Library Manager |
| ccoxworth | 151 | 1,137 | 0 | 215 | 459 | 16 | 0 | 0 | 1 | 1 | Content/Library Manager |
| grillocs | 336 | 1,034 | 0 | 132 | 43 | 0 | 1 | 0 | 1 | 1 | Sales Support/Inside Sales |
| tripm | 78 | 1,016 | 5 | 159 | 93 | 1 | 10 | 2 | 2 | 3 | Selling Rep |
| bpeel | 224 | 952 | 0 | 167 | 24 | 0 | 0 | 0 | 147 | 0 | Analytics/Portal User |
| nstory | 54 | 937 | 0 | 85 | 455 | 3 | 0 | 0 | 12 | 0 | Content/Library Manager |
| lightingvision | 38 | 838 | 3 | 76 | 413 | 4 | 0 | 0 | 3 | 0 | Selling Rep |
| dougg | 59 | 817 | 9 | 96 | 109 | 3 | 6 | 0 | 0 | 0 | Selling Rep |
| rocher | 71 | 811 | 1 | 102 | 422 | 14 | 1 | 0 | 0 | 0 | Content/Library Manager |
| kaceywilliams | 65 | 810 | 0 | 208 | 261 | 1 | 1 | 0 | 22 | 4 | Content/Library Manager |
| williamsl | 159 | 800 | 5 | 187 | 47 | 8 | 1 | 0 | 16 | 0 | Selling Rep |
| lmalchus | 62 | 787 | 0 | 111 | 287 | 0 | 9 | 0 | 2 | 15 | Content/Library Manager |
| todd_m | 59 | 715 | 0 | 29 | 497 | 3 | 1 | 0 | 0 | 0 | Content/Library Manager |
| dsouthwickdrew | 63 | 712 | 2 | 35 | 396 | 0 | 0 | 0 | 9 | 1 | Content/Library Manager |
| nickc | 213 | 709 | 0 | 93 | 101 | 2 | 5 | 0 | 35 | 1 | Sales Support/Inside Sales |
| czaya | 72 | 683 | 16 | 99 | 159 | 0 | 0 | 0 | 0 | 0 | Selling Rep |
| rhailpern | 89 | 674 | 2 | 106 | 214 | 32 | 0 | 0 | 1 | 0 | Content/Library Manager |
| agautzsch | 19 | 643 | 0 | 0 | 588 | 3 | 0 | 0 | 0 | 0 | Content/Library Manager |
| vwalker1 | 48 | 582 | 3 | 70 | 38 | 0 | 0 | 0 | 0 | 0 | Selling Rep |
| srose1 | 64 | 554 | 1 | 138 | 84 | 0 | 65 | 0 | 5 | 2 | Catalog/Data Manager |
| ptodoroff | 115 | 547 | 0 | 155 | 173 | 2 | 0 | 0 | 1 | 0 | Sales Support/Inside Sales |
| carterl | 63 | 508 | 5 | 136 | 78 | 9 | 2 | 0 | 14 | 0 | Selling Rep |
| cframburg | 10 | 466 | 0 | 177 | 11 | 3 | 0 | 0 | 2 | 81 | Merchandising/List Curator |
| jewet4924 | 47 | 452 | 1 | 99 | 127 | 5 | 6 | 0 | 0 | 0 | Low-Activity User |
| rhiggins | 45 | 426 | 1 | 39 | 185 | 3 | 4 | 0 | 4 | 1 | Low-Activity User |
| jfangman | 38 | 388 | 23 | 81 | 2 | 1 | 0 | 0 | 0 | 0 | Selling Rep |
| maggiem | 36 | 372 | 0 | 48 | 29 | 2 | 14 | 0 | 19 | 15 | Low-Activity User |
| tammymartindsg | 20 | 371 | 0 | 70 | 214 | 0 | 0 | 0 | 0 | 0 | Content/Library Manager |
| clscott | 37 | 361 | 0 | 16 | 237 | 0 | 0 | 0 | 0 | 2 | Content/Library Manager |
| khastings | 39 | 307 | 0 | 1 | 213 | 0 | 0 | 0 | 0 | 0 | Content/Library Manager |
| nickbrown | 9 | 303 | 0 | 93 | 81 | 1 | 5 | 0 | 1 | 10 | Inactive |
| calberg | 27 | 271 | 10 | 43 | 25 | 1 | 0 | 0 | 7 | 0 | Selling Rep |
| rboles | 27 | 270 | 4 | 15 | 116 | 0 | 5 | 0 | 10 | 1 | Selling Rep |
| donna_s | 48 | 268 | 0 | 44 | 3 | 0 | 3 | 0 | 0 | 0 | Low-Activity User |
| bgrillo | 121 | 258 | 0 | 2 | 32 | 0 | 0 | 0 | 2 | 0 | Low-Activity User |
| lcarmichael | 27 | 250 | 0 | 36 | 85 | 7 | 0 | 0 | 8 | 0 | Inactive |
| matt | 25 | 239 | 0 | 31 | 64 | 0 | 3 | 0 | 0 | 2 | Inactive |
| mgraham | 35 | 237 | 3 | 20 | 23 | 2 | 0 | 0 | 3 | 0 | Selling Rep |
| vcollins | 42 | 237 | 0 | 47 | 12 | 0 | 0 | 0 | 3 | 1 | Low-Activity User |
| kellyk | 19 | 230 | 0 | 15 | 56 | 4 | 0 | 0 | 9 | 0 | Inactive |
| kathys | 20 | 205 | 0 | 127 | 15 | 2 | 0 | 0 | 10 | 0 | Inactive |
| pres81224 | 21 | 178 | 0 | 23 | 59 | 2 | 0 | 0 | 0 | 0 | Inactive |
| troyk | 30 | 177 | 0 | 61 | 9 | 4 | 0 | 0 | 18 | 0 | Inactive |
| liz_n | 75 | 177 | 0 | 21 | 1 | 0 | 2 | 0 | 0 | 0 | Low-Activity User |
| starrylights | 9 | 173 | 2 | 45 | 41 | 3 | 0 | 0 | 4 | 0 | Inactive |
| mmccarthy1 | 24 | 164 | 18 | 34 | 0 | 0 | 0 | 0 | 0 | 0 | Selling Rep |
| sorourke | 12 | 150 | 0 | 23 | 13 | 0 | 24 | 0 | 0 | 0 | Catalog/Data Manager |
| pjames1 | 16 | 130 | 0 | 31 | 7 | 0 | 0 | 0 | 1 | 0 | Inactive |
| jose | 28 | 115 | 1 | 1 | 40 | 1 | 0 | 0 | 0 | 0 | Inactive |
| monicam | 11 | 108 | 0 | 5 | 71 | 4 | 0 | 0 | 0 | 0 | Inactive |
| kmurphy4 | 18 | 100 | 0 | 30 | 0 | 0 | 2 | 0 | 2 | 1 | Inactive |
| eddiev | 18 | 95 | 0 | 41 | 6 | 0 | 0 | 0 | 0 | 0 | Inactive |
| aminkhan | 53 | 93 | 0 | 3 | 0 | 0 | 0 | 0 | 1 | 0 | Low-Activity User |
| rschwartz1 | 4 | 88 | 0 | 34 | 1 | 0 | 0 | 0 | 3 | 0 | Inactive |
| zcarranta | 12 | 82 | 0 | 3 | 25 | 0 | 0 | 0 | 0 | 0 | Inactive |
| jlindquist | 8 | 79 | 0 | 21 | 6 | 0 | 0 | 0 | 0 | 0 | Inactive |
| hschwartz1 | 37 | 76 | 0 | 2 | 2 | 0 | 0 | 0 | 0 | 1 | Low-Activity User |
| stevelinder | 28 | 72 | 0 | 5 | 8 | 0 | 0 | 0 | 0 | 0 | Inactive |
| pcarlson | 30 | 72 | 0 | 1 | 0 | 0 | 0 | 0 | 2 | 0 | Inactive |
| aframburg | 9 | 70 | 0 | 19 | 1 | 0 | 1 | 0 | 0 | 3 | Inactive |
| terry | 11 | 64 | 0 | 7 | 2 | 0 | 0 | 0 | 0 | 0 | Inactive |
| sarahp | 8 | 64 | 0 | 9 | 5 | 0 | 1 | 0 | 0 | 4 | Inactive |
| rluttrell1 | 7 | 64 | 0 | 12 | 12 | 0 | 0 | 0 | 1 | 0 | Inactive |
| bstout | 7 | 53 | 0 | 8 | 0 | 0 | 1 | 0 | 0 | 0 | Inactive |
| layla_c | 15 | 52 | 0 | 18 | 0 | 0 | 0 | 0 | 0 | 0 | Inactive |
| tbierowski | 17 | 48 | 0 | 6 | 1 | 0 | 0 | 0 | 1 | 0 | Inactive |
| nandrus1 | 7 | 45 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 | Inactive |
| alarrick | 8 | 43 | 3 | 7 | 0 | 0 | 0 | 0 | 0 | 0 | Selling Rep |
| martinb | 10 | 34 | 0 | 7 | 2 | 0 | 0 | 0 | 0 | 0 | Inactive |
| zachscar | 1 | 34 | 0 | 12 | 0 | 0 | 0 | 0 | 1 | 0 | Inactive |
| earp727 | 13 | 32 | 0 | 0 | 10 | 0 | 0 | 0 | 0 | 0 | Inactive |
| dkapalka | 6 | 28 | 0 | 2 | 1 | 0 | 0 | 0 | 0 | 0 | Inactive |
| philcook | 15 | 25 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | Inactive |
| jwilson | 3 | 25 | 0 | 9 | 0 | 0 | 0 | 0 | 0 | 0 | Inactive |
| mote1 | 8 | 22 | 0 | 0 | 1 | 0 | 0 | 0 | 2 | 0 | Inactive |
| jarnoldenlight | 9 | 22 | 0 | 0 | 9 | 0 | 0 | 0 | 0 | 0 | Inactive |
| ptheos | 3 | 21 | 0 | 0 | 13 | 0 | 0 | 0 | 0 | 0 | Inactive |
| jskula | 5 | 17 | 0 | 0 | 4 | 3 | 0 | 0 | 0 | 0 | Inactive |
| jonv | 9 | 15 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | Inactive |
| swt | 7 | 15 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | Inactive |
| brittainc | 3 | 14 | 0 | 5 | 0 | 0 | 0 | 0 | 0 | 0 | Inactive |
| tess | 5 | 13 | 0 | 0 | 1 | 0 | 0 | 0 | 1 | 0 | Inactive |
| brentsanders | 3 | 13 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | Inactive |
| mmullen1 | 2 | 12 | 0 | 5 | 0 | 0 | 0 | 0 | 1 | 0 | Inactive |
| bodonnell | 3 | 11 | 0 | 1 | 1 | 2 | 0 | 0 | 0 | 0 | Inactive |
| djorge | 2 | 10 | 1 | 2 | 0 | 0 | 0 | 0 | 0 | 0 | Inactive |
| mrose1 | 2 | 10 | 0 | 0 | 1 | 0 | 0 | 0 | 1 | 0 | Inactive |
| aheald | 1 | 8 | 1 | 2 | 0 | 0 | 0 | 0 | 0 | 0 | Inactive |
| pmarr | 2 | 6 | 0 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | Inactive |
| tburgess | 3 | 6 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | Inactive |
| rphillips1 | 2 | 4 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | Inactive |
| thel84 | 1 | 2 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | Inactive |
| dougy | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | Inactive |

### Q-05_results.md

# Q-05 Results — Hubbardton Forge (hfg, org_id=165)
- **Query**: Q-05 — Seat Utilization
- **Period**: LTM (2025-06-17 to 2026-06-17)
- **Row count**: 1
- **Run date**: 2026-06-17


| active_org_users | logged_in_90d | ordering_users_90d |
| --- | --- | --- |
| 57 | 88 | 26 |

### Q-06_results.md

# Q-06 Results — Hubbardton Forge (hfg, org_id=165)
- **Query**: Q-06 — Rep Engagement Trajectory
- **Period**: LTM (2025-06-17 to 2026-06-17)
- **Row count**: 104
- **Run date**: 2026-06-17


| rep_name | logins_prev_90d | logins_current_90d | login_change_pct | orders_prev_90d | orders_current_90d | order_change_pct | gmv_current_90d |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Wayne Guthrie | 53 | 60 | 13.20 | 70 | 95 | 35.70 | $4.0M |
| Lynn  Ross | 44 | 35 | -20.50 | 64 | 52 | -18.80 | $361,368 |
| Sherri Juhl | 63 | 52 | -17.50 | 53 | 37 | -30.20 | $190,903 |
| Karen Clegg | 72 | 56 | -22.20 | 52 | 35 | -32.70 | $280,300 |
| Tony Minutelli | 75 | 38 | -49.30 | 70 | 32 | -54.30 | $514,283 |
| Chris Twigg | 34 | 38 | 11.80 | 28 | 28 | 0 | $244,086 |
| Dunn Lighting | 268 | 183 | -31.70 | 19 | 26 | 36.80 | $65,614 |
| Julie Gannon | 316 | 297 | -6 | 23 | 23 | 0 | $84,126 |
| Lynn Ross | 27 | 12 | -55.60 | 32 | 21 | -34.40 | $97,928 |
| Kevin Gannon | 209 | 189 | -9.60 | 23 | 20 | -13 | $46,410 |
| Tanner Gould | 86 | 72 | -16.30 | 8 | 14 | 75 | $58,536 |
| Brad Krieger | 618 | 487 | -21.20 | 10 | 12 | 20 | $142,844 |
| Lisa Belesky | 106 | 75 | -29.20 | 20 | 10 | -50 | $47,178 |
| Randy Gould | 210 | 220 | 4.80 | 13 | 9 | -30.80 | $30,345 |
| Jenifer McCarty | 142 | 172 | 21.10 | 5 | 6 | 20 | $8,832 |
| Amy Matteson | 162 | 133 | -17.90 | 4 | 6 | 50 | $23,767 |
| Martha Graham & Associates Office | 129 | 116 | -10.10 | 1 | 3 | 200 | $14,942 |
| John Fangman | 0 | 5 | — | 0 | 2 | — | $2,844 |
| Doug Glassman | 27 | 6 | -77.80 | 4 | 2 | -50 | $16,887 |
| Grant Duguid | 77 | 47 | -39 | 0 | 2 | — | $15,604 |
| Tami Stauffacher | 41 | 32 | -22 | 3 | 2 | -33.30 | $10,141 |
| Jeff Izower | 32 | 14 | -56.30 | 1 | 2 | 100 | $1,857 |
| Alyssa  Heald | 0 | 1 | — | 0 | 1 | — | $3,840 |
| Jeff Stander | 70 | 62 | -11.40 | 0 | 1 | — | $1,692 |
| Denise Jorge | 0 | 2 | — | 0 | 1 | — | $1,104 |
| Penny Gould | 21 | 7 | -66.70 | 2 | 1 | -50 | $460 |
| Jim Hickey | 81 | 59 | -27.20 | 4 | 0 | -100 | $0 |
| Trip McKenzie | 30 | 18 | -40 | 4 | 0 | -100 | $0 |
| Carter Likes | 28 | 11 | -60.70 | 3 | 0 | -100 | $0 |
| Shannon Rose | 29 | 13 | -55.20 | 1 | 0 | -100 | $0 |
| Larry Williams | 52 | 19 | -63.50 | 2 | 0 | -100 | $0 |
| Jose Echarte | 11 | 4 | -63.60 | 1 | 0 | -100 | $0 |
| Paula James | 12 | 1 | -91.70 | — | — | — | — |
| Amy McGuire | 20 | 26 | 30 | — | — | — | — |
| Kelly Murphy | 4 | 6 | 50 | — | — | — | — |
| Renee Schwartz | 2 | 0 | -100 | — | — | — | — |
| Virginia Collins | 0 | 26 | — | — | — | — | — |
| James Arnold | 0 | 2 | — | — | — | — | — |
| Pepper Carlson | 4 | 7 | 75 | — | — | — | — |
| Donny Durant | 2 | 0 | -100 | — | — | — | — |
| Josh Skula | 4 | 1 | -75 | — | — | — | — |
| Eric Tibbetts | 44 | 22 | -50 | — | — | — | — |
| Hal  Schwartz | 10 | 9 | -10 | — | — | — | — |
| Alex Gautzsch | 7 | 1 | -85.70 | — | — | — | — |
| Cody Adler | 54 | 39 | -27.80 | — | — | — | — |
| Roberta Phillips | 0 | 1 | — | — | — | — | — |
| Shelley Aldridge | 14 | 0 | -100 | — | — | — | — |
| Pauline Theos | 0 | 3 | — | — | — | — | — |
| Steve Linder | 14 | 3 | -78.60 | — | — | — | — |
| Troy  Kaup | 2 | 5 | 150 | — | — | — | — |
| Retha Boles | 2 | 4 | 100 | — | — | — | — |
| Vincent Ingato | 76 | 30 | -60.50 | — | — | — | — |
| Matt Rowland | 2 | 4 | 100 | — | — | — | — |
| Beth O'Donnell | 0 | 2 | — | — | — | — | — |
| Beth Peel | 76 | 55 | -27.60 | — | — | — | — |
| Kacey Williams | 18 | 15 | -16.70 | — | — | — | — |
| Jessica - Ricci sales Mason | 41 | 24 | -41.50 | — | — | — | — |
| Brian Roche | 71 | 35 | -50.70 | — | — | — | — |
| Zach Scarborough | 2 | 0 | -100 | — | — | — | — |
| Nick Curtis | 67 | 59 | -11.90 | — | — | — | — |
| Maggie McCrary | 17 | 1 | -94.10 | — | — | — | — |
| Natalie Andrus | 0 | 7 | — | — | — | — | — |
| Christine Alberg | 2 | 0 | -100 | — | — | — | — |
| Darla Pritchard | 86 | 48 | -44.20 | — | — | — | — |
| Andrew Knapp | 18 | 18 | 0 | — | — | — | — |
| Chris Saars | 30 | 0 | -100 | — | — | — | — |
| Philip Todoroff | 17 | 12 | -29.40 | — | — | — | — |
| Todd Martin | 12 | 5 | -58.30 | — | — | — | — |
| Cameron Adler | 31 | 11 | -64.50 | — | — | — | — |
| Stacey ORourke | 2 | 1 | -50 | — | — | — | — |
| Beto Grillo | 35 | 25 | -28.60 | — | — | — | — |
| Jordan Chon | 36 | 0 | -100 | — | — | — | — |
| Presley  Lynch | 0 | 6 | — | — | — | — | — |
| Amy  Poindexter | 61 | 78 | 27.90 | — | — | — | — |
| Stacey  Micheal | 26 | 23 | -11.50 | — | — | — | — |
| TESS MARTIN | 7 | 1 | -85.70 | — | — | — | — |
| Patrick Brockamp | 20 | 0 | -100 | — | — | — | — |
| Amin Khan | 13 | 4 | -69.20 | — | — | — | — |
| Grillo Customer Service | 53 | 85 | 60.40 | — | — | — | — |
| Rob Hailpern | 41 | 3 | -92.70 | — | — | — | — |
| Derrick Southwick-Drew | 0 | 4 | — | — | — | — | — |
| Jon Vanderberg | 1 | 0 | -100 | — | — | — | — |
| Sam  Schwartz | 18 | 4 | -77.80 | — | — | — | — |
| Jon Reibel | 145 | 119 | -17.90 | — | — | — | — |
| Lisa Carmichael | 10 | 3 | -70 | — | — | — | — |
| Claire Scott | 17 | 7 | -58.80 | — | — | — | — |
| Rachel  Luttrell | 4 | 0 | -100 | — | — | — | — |
| Brent Sanders | 3 | 0 | -100 | — | — | — | — |
| Charlie Mote | 8 | 0 | -100 | — | — | — | — |
| Renee Roche | 2 | 5 | 150 | — | — | — | — |
| Phil Cook | 2 | 0 | -100 | — | — | — | — |
| Steve Ricci | 293 | 293 | 0 | — | — | — | — |
| Allison Stauffacher | 23 | 8 | -65.20 | — | — | — | — |
| Jordan  Jewett | 6 | 1 | -83.30 | — | — | — | — |
| Martha Graham | 6 | 3 | -50 | — | — | — | — |
| Kit Hastings | 4 | 1 | -75 | — | — | — | — |
| Zander Carranta | 17 | 2 | -88.20 | — | — | — | — |
| Sarah Pocock | 0 | 8 | — | — | — | — | — |
| Ken Grillo | 21 | 22 | 4.80 | — | — | — | — |
| Rob Antonecchia | 93 | 74 | -20.40 | — | — | — | — |
| Jimmy Wilson | 2 | 0 | -100 | — | — | — | — |
| Kirk Martin | 2 | 0 | -100 | — | — | — | — |
| Melanie Rose | 2 | 0 | -100 | — | — | — | — |
| Todd Bierowski | 5 | 3 | -40 | — | — | — | — |

### Q-18_results.md

(not present — file does not exist or is empty)

### Q-43_results.md

(not present — file does not exist or is empty)

### Q-43_step2_results.md

# Q-43-S2 Results — Hubbardton Forge (hfg, org_id=165)
- **Query**: Q-43-S2 — Territory — eCat Order Activity
- **Period**: LTM (2025-06-17 to 2026-06-17)
- **Row count**: 0
- **Run date**: 2026-06-17


*(No data returned)*

### Q-51_results.md

# Q-51 Results — Hubbardton Forge (hfg, org_id=165)
- **Query**: Q-51 — Rep-Level eCat Capture
- **Period**: LTM (2025-06-17 to 2026-06-17)
- **Row count**: 25
- **Run date**: 2026-06-17


| rep_name | rep_number | erp_orders | erp_gmv | erp_customers | ecat_orders | ecat_gmv | ecat_customers | ecat_capture_pct |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| BrandJump, LLC | 42586 | 5,308 | $5.5M | 11 | 0 | $0 | 0 | 0 |
| Martha Graham & Assoc: Martha | 12328 | 1,547 | $3.8M | 173 | 0 | $0 | 0 | 0 |
| Grillo Group | 42333 | 212 | $3.3M | 40 | 0 | $0 | 0 | 0 |
| Speckk Brands | 45123 | 1,732 | $3.2M | 190 | 0 | $0 | 0 | 0 |
| Glassman Brands | 11998 | 1,468 | $3.0M | 224 | 0 | $0 | 0 | 0 |
| Lighting Vision, Inc | 44079 | 980 | $2.6M | 145 | 0 | $0 | 0 | 0 |
| Gannon Sales Agency | 42332 | 1,551 | $2.4M | 202 | 0 | $0 | 0 | 0 |
| Dunn Lighting | 41168 | 1,109 | $2.2M | 188 | 76 | $294,335 | 50 | 13.60 |
| Ricci Sales Agency | 11871 | 967 | $1.8M | 211 | 0 | $0 | 0 | 0 |
| Stander Associates, Inc. | 40550 | 909 | $1.6M | 79 | 0 | $0 | 0 | 0 |
| Gould Associates | 12225 | 560 | $1.6M | 117 | 0 | $0 | 0 | 0 |
| Carolina Fixture Sales | 37184 | 529 | $1.0M | 117 | 0 | $0 | 0 | 0 |
| Enlightening Sales | 41451 | 427 | $1.0M | 136 | 0 | $0 | 0 | 0 |
| Adler Lighting Sales, LLC. | 43090 | 406 | $783,654 | 101 | 0 | $0 | 0 | 0 |
| Vincent Ingato Sales | 12868 | 386 | $694,801 | 62 | 0 | $0 | 0 | 0 |
| Guthrie & Associates | 12367 | 170 | $640,494 | 64 | 0 | $0 | 0 | 0 |
| Decor Lighting Sales | 42067 | 279 | $617,380 | 47 | 0 | $0 | 0 | 0 |
| Williams Lighting Source | 41148 | 185 | $451,550 | 36 | 0 | $0 | 0 | 0 |
| Larrick Design Resources | 16998 | 98 | $313,760 | 38 | 0 | $0 | 0 | 0 |
| Apex Lighting Solutions | 13794 | 103 | $302,164 | 36 | 0 | $0 | 0 | 0 |
| Exclusively Lighting Inc. | 37385 | 33 | $266,241 | 13 | 0 | $0 | 0 | 0 |
| WE Hospitality | 12185 | 82 | $244,164 | 35 | 0 | $0 | 0 | 0 |
| Lighting Environments | 42952 | 35 | $207,265 | 14 | 0 | $0 | 0 | 0 |
| Enterprise Lighting Sales Corp | 43184 | 59 | $203,319 | 25 | 0 | $0 | 0 | 0 |
| SJ Concepts | 12457 | 76 | $196,074 | 30 | 0 | $0 | 0 | 0 |

### Q-62_results.md

# Q-62 Results — Hubbardton Forge (hfg, org_id=165)
- **Query**: Q-62 — Product Launch Velocity by Rep
- **Period**: LTM (2025-06-17 to 2026-06-17)
- **Row count**: 0
- **Run date**: 2026-06-17


*(No data returned)*

### Q-63_results.md

# Q-63 Results — Hubbardton Forge (hfg, org_id=165)
- **Query**: Q-63 — Presentation-to-Order Conversion
- **Period**: LTM (2025-06-17 to 2026-06-17)
- **Row count**: 20
- **Run date**: 2026-06-17


| rep | accounts_engaged | total_presentations | total_orders | order_rate_pct | conversion_rate_pct | total_searches | total_catalogs | total_emails |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| bkrieger | 40 | 326 | 11 | 27.50 | 3.40 | 325 | 1 | 0 |
| mgoffice | 38 | 218 | 2 | 5.30 | 0.90 | 218 | 0 | 0 |
| dunnlighting | 21 | 168 | 13 | 61.90 | 7.70 | 168 | 0 | 0 |
| steven | 30 | 164 | 0 | 0 | 0 | 164 | 0 | 0 |
| amymatteson | 15 | 151 | 3 | 20 | 2 | 151 | 0 | 0 |
| rgould | 25 | 145 | 5 | 20 | 3.40 | 138 | 0 | 7 |
| wguthrie | 17 | 129 | 75 | 441.20 | 58.10 | 129 | 0 | 0 |
| jenmccarty | 7 | 124 | 8 | 114.30 | 6.50 | 111 | 13 | 0 |
| jgannon | 12 | 106 | 7 | 58.30 | 6.60 | 106 | 0 | 0 |
| robantonecchia | 9 | 99 | 0 | 0 | 0 | 97 | 2 | 0 |
| tannerg | 12 | 94 | 10 | 83.30 | 10.60 | 90 | 2 | 2 |
| kgannon | 15 | 90 | 15 | 100 | 16.70 | 90 | 0 | 0 |
| ctwigg | 1 | 65 | 27 | 2,700 | 41.50 | 65 | 0 | 0 |
| sherrij | 8 | 64 | 30 | 375 | 46.90 | 64 | 0 | 0 |
| jeffizower | 3 | 52 | 1 | 33.30 | 1.90 | 50 | 2 | 0 |
| lbelesky | 4 | 51 | 7 | 175 | 13.70 | 51 | 0 | 0 |
| gduguid | 5 | 48 | 2 | 40 | 4.20 | 48 | 0 | 0 |
| kclegg | 7 | 45 | 25 | 357.10 | 55.60 | 45 | 0 | 0 |
| etibbetts | 1 | 38 | 0 | 0 | 0 | 37 | 1 | 0 |
| lynnr1 | 5 | 37 | 36 | 720 | 97.30 | 37 | 0 | 0 |

### Q-64_results.md

# Q-64 Results — Hubbardton Forge (hfg, org_id=165)
- **Query**: Q-64 — Rep Engagement vs Account Revenue
- **Period**: LTM (2025-06-17 to 2026-06-17)
- **Row count**: 20
- **Run date**: 2026-06-17


| rep | accounts_touched | avg_touches_per_account | avg_days_per_account | high_engagement_accounts | low_engagement_accounts |
| --- | --- | --- | --- | --- | --- |
| ctwigg | 1 | 189 | 25 | 1 | 0 |
| sorourke | 1 | 37 | 1 | 1 | 0 |
| jenmccarty | 14 | 27.20 | 2.60 | 6 | 2 |
| dougg | 3 | 25 | 1 | 2 | 0 |
| kaceywilliams | 3 | 23.30 | 2 | 2 | 0 |
| kclegg | 19 | 16.90 | 3.40 | 10 | 4 |
| lynnr1 | 21 | 16.90 | 3.10 | 11 | 1 |
| sherrij | 20 | 16.30 | 3 | 12 | 2 |
| wguthrie | 36 | 15.90 | 2.60 | 19 | 2 |
| lbelesky | 20 | 15.90 | 2.40 | 10 | 3 |
| jessicam | 14 | 14.30 | 1.80 | 3 | 2 |
| jeffizower | 15 | 13.10 | 1.10 | 4 | 6 |
| lross | 12 | 12.40 | 2.20 | 8 | 0 |
| pgould | 6 | 11.80 | 1.70 | 1 | 1 |
| robantonecchia | 40 | 11.40 | 1.50 | 12 | 8 |
| bkrieger | 164 | 11.20 | 2.10 | 74 | 26 |
| gduguid | 21 | 10.80 | 1.70 | 8 | 2 |
| etibbetts | 8 | 10.80 | 1.60 | 2 | 2 |
| mgoffice | 106 | 10.80 | 2.50 | 53 | 13 |
| amymatteson | 86 | 10.60 | 2.20 | 30 | 17 |

### Q-65_results.md

# Q-65 Results — Hubbardton Forge (hfg, org_id=165)
- **Query**: Q-65 — Selling vs Admin Time Ratio
- **Period**: LTM (2025-06-17 to 2026-06-17)
- **Row count**: 20
- **Run date**: 2026-06-17


| rep | total_events | selling_events | admin_events | selling_pct | admin_pct |
| --- | --- | --- | --- | --- | --- |
| wguthrie | 1,011 | 929 | 82 | 91.90 | 8.10 |
| dougg | 99 | 87 | 12 | 87.90 | 12.10 |
| mgoffice | 1,922 | 1,685 | 237 | 87.70 | 12.30 |
| lross | 179 | 148 | 31 | 82.70 | 17.30 |
| tminutelli | 287 | 236 | 51 | 82.20 | 17.80 |
| lynnr1 | 410 | 334 | 76 | 81.50 | 18.50 |
| gduguid | 415 | 330 | 85 | 79.50 | 20.50 |
| sherrij | 420 | 330 | 90 | 78.60 | 21.40 |
| tripm | 154 | 117 | 37 | 76 | 24 |
| lcarmichael | 37 | 28 | 9 | 75.70 | 24.30 |
| ctwigg | 248 | 187 | 61 | 75.40 | 24.60 |
| rhailpern | 24 | 18 | 6 | 75 | 25 |
| smicheal | 195 | 146 | 49 | 74.90 | 25.10 |
| sorourke | 42 | 31 | 11 | 73.80 | 26.20 |
| amymatteson | 1,023 | 739 | 284 | 72.20 | 27.80 |
| tannerg | 483 | 344 | 139 | 71.20 | 28.80 |
| nandrus1 | 45 | 31 | 14 | 68.90 | 31.10 |
| jfs | 537 | 363 | 174 | 67.60 | 32.40 |
| steven | 1,841 | 1,189 | 652 | 64.60 | 35.40 |
| vcollins | 146 | 94 | 52 | 64.40 | 35.60 |

### Q-70_results.md

# Q-70 Results — Hubbardton Forge (hfg, org_id=165)
- **Query**: Q-70 — Inactive Reps with Territory Revenue
- **Period**: LTM (2025-06-17 to 2026-06-17)
- **Row count**: 0
- **Run date**: 2026-06-17


*(No data returned)*

### showroom_scan_results.md

# Showroom Scan Results — Hubbardton Forge (hfg, org_id=165)
- **Run date**: 2026-06-17
- **Total flagged**: 1
- **Aggregate GMV**: $20,656

| Rep Name | Orders | GMV | Source | Classification |
| --- | --- | --- | --- | --- |
| Martha Graham & Associates Office | 5 | $20,656 | keyword | confirmed_operational |

**Note**: Pass 1b (non-person entity scan) requires agent review — not executed.

### user_group_mapping.md

# User Group Mapping — Hubbardton Forge (hfg, org_id=165)
- **Run date**: 2026-06-17
- **Total Postgres users**: 206
- **Matched to Mixpanel (Q-01 Step 1)**: 118 of 137 (86%)
- **Classification confidence**: LOW
- **Split available**: False

## Group Classification

| User Group (Admin Console) | Bucket | User Count |
| --- | --- | --- |
| ResTradeGroup | other | 76 |
| ComGroup | other | 74 |
| ResTradeCom | other | 16 |
| AdminDefaultUserGroup | admin_internal | 11 |
| CanadaRes | other | 9 |
| InternalHFSales | admin_internal | 9 |
| 1 - Default eOL User Group | admin_internal | 4 |
| z-SuperCat | admin_internal | 4 |
| Decorating Den Group | admin_internal | 1 |
| Decorating Den Group | other | 1 |
| eCat Online Public Site | admin_internal | 1 |

## Aggregate Split

| Bucket | Users | Total Events | Event Share |
| --- | --- | --- | --- |
| admin_internal | 14 | 6,581 | 3.5% |
| other | 104 | 182,467 | 96.5% |
