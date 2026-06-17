# Section 5 Context Bundle — Savoy House Lighting (shl)
Run date: 2026-06-17

## Gate Flags

# Gate Flags — Savoy House Lighting (shl, org_id=41)
- **Run date**: 2026-06-17
- **Report mode**: Mode 1: Standard Intelligence Report

## Primary Gates

| Flag | Value | Evidence |
| --- | --- | --- |
| HAS_CLICKY | True | has_clicky_portal=True |
| HAS_CART | False | recurring_services contains B2B Cart: False |
| HAS_PORTAL_ORDERS | True | portal_order_count=208984, portal_order_gmv=$50.2M |
| HAS_INVENTORY | True | inventory_count=3139 |
| HAS_SALES_DATA | True | sales_data_count=140690 |
| HAS_SALES_SECTION | True | qualifying_reps=19 (threshold: >=5) |
| HAS_PEER_DATA | True | segment_peer_comparison row found, segment=Platform-Embedded |
| BENCHMARK_ELIGIBLE | True |  |
| BENCHMARK_CONFIDENCE | N/A |  |
| PEER_GROUP_LEVEL | N/A |  |
| PEER_GROUP_N | 0 |  |
| PEER_GROUP_ID_EFFECTIVE | N/A |  |
| CLICKY_PREFIX | shl_ecat_online |  |

## Derived Gates

| Flag | Value | Evidence |
| --- | --- | --- |
| VM45_GATE_1 | FAIL | erp_gmv=$50.2M > ecat_gmv=$467.7M: False |
| VM45_GATE_2 | PASS | ecat_gmv >= 5% of erp_gmv: True |
| VM45_RENDER | False | Both gates fail |
| QUALIFYING_REP_COUNT | 19 | 19 |
| MIXPANEL_USER_DATA_PRESENT | True | Q-01 Step 1 returned 84 rows |
| SHOWROOM_EXCLUSIONS | 0 | 0 accounts flagged |
| MIXPANEL_ORDER_TRACKING_GAP | False | Postgres LTM orders: 671, Mixpanel total submit_order (Q-01): 543 |
| USER_GROUP_SPLIT_AVAILABLE | False | join_rate=89.3%, ambiguous_rate=6.7%, showroom_event_share=0.6% |
| USER_GROUP_JOIN_RATE | 89% | 75 of 84 Mixpanel users matched |
| USER_GROUP_SHOWROOM_EVENT_SHARE | 1% | showroom+admin share of matched events: 0.6% |
| ADMIN_REPS_IN_LEADERBOARD | True | 1 admin/showroom users in leaderboard: Jessica Romero |

## ERP Enrichment Gates

| Flag | Value | Evidence |
| --- | --- | --- |
| PORTAL_ORDERS_FRESH | False | days_since_last_erp_order=9999 (threshold: <=60) |
| PORTAL_REP_DATA_PRESENT | False | distinct_rep_names=0 |
| PORTAL_CUSTOMER_DATA_PRESENT | True | distinct_bill_to_customers=1139 |
| INVENTORY_FRESH | True | inventories last_updated 0d ago (threshold: <=30d) |
| SALES_DATA_FRESH | False | sales_data not found in Q-08 data_versions |
| CUSTOMER_DATA_FRESH | True | customers last_updated 0d ago (threshold: <=30d) |
| HAS_COMMITMENT_DATA | False | commitment_reports_count=0 |
| HAS_NEW_ITEMS | True | new_item_count=827 |
| HAS_BUYER_DATA | False | distinct_buyers_6mo=0 |

## Confidence Tiers

| Flag | Value | Formula Inputs |
| --- | --- | --- |
| SECTION_CONFIDENCE_2 | STRONG | See Derived Gate 6 §2 formula |
| SECTION_CONFIDENCE_3 | STRONG | See Derived Gate 6 §3 formula |
| SECTION_CONFIDENCE_4 | STRONG | See Derived Gate 6 §4 formula |
| SECTION_CONFIDENCE_5 | STRONG | See Derived Gate 6 §5 formula |

## Org Identity

- **Client name**: Savoy House Lighting
- **Shortname**: shl
- **Org ID**: 41
- **Bundle**: 6
- **Bundle label for report**: 6

## Validation Log

- VM-45 skipped: Gate1=FAIL, Gate2=PASS

## Section Confidence

# Section Confidence Tiers — Savoy House Lighting (shl, org_id=41)
- **Run date**: 2026-06-17

## Input Flags

| Flag | Value |
| --- | --- |
| HAS_SALES_SECTION | True |
| MIXPANEL_USER_DATA_PRESENT | True |
| PORTAL_REP_DATA_PRESENT | False |
| PORTAL_CUSTOMER_DATA_PRESENT | True |
| PORTAL_ORDERS_FRESH | False |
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
| §3 Customer | STRONG | See Derived Gate 6 §3 formula |
| §4 Product | STRONG | See Derived Gate 6 §4 formula |
| §5 Commerce | STRONG | See Derived Gate 6 §5 formula |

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

# Q-01-S1 Results — Savoy House Lighting (shl, org_id=41)
- **Query**: Q-01-S1 — Rep Behavioral Scorecard — Step 1 (Mixpanel)
- **Period**: LTM (2025-06-17 to 2026-06-17)
- **Row count**: 84
- **Run date**: 2026-06-17


| username | days_active | total_events | first_event | last_event | customer_targeting | select_a_customer | search_for_customer | product_discovery | search_products | filter_products | config_bundling | order_configured_item | view_kit | order_kit | presentation | email_item_info | create_pdf_catalog | share_my_list | information | view_library_entry | access_sales_portal | view_my_list | create_my_list | edit_my_list | view_cust_favorites | view_ipad_orders | submit_order |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| kelley | 407 | 10,375 | 2024-11-01 09:38 | 2026-06-16 13:18 | 1,594 | 549 | 1,045 | 6,321 | 6,279 | 42 | 0 | 0 | 0 | 0 | 17 | 10 | 6 | 1 | 442 | 435 | 225 | 5 | 0 | 0 | 1 | 2 | 39 |
| wfalk1 | 345 | 5,954 | 2024-11-01 09:21 | 2026-06-16 20:51 | 853 | 156 | 697 | 1,909 | 1,899 | 10 | 0 | 0 | 0 | 0 | 54 | 4 | 50 | 0 | 433 | 426 | 14 | 124 | 0 | 0 | 32 | 13 | 24 |
| shellym | 358 | 5,295 | 2024-11-04 09:15 | 2026-06-16 15:23 | 1,614 | 446 | 1,168 | 1,721 | 1,625 | 69 | 0 | 0 | 0 | 0 | 42 | 21 | 21 | 0 | 96 | 88 | 5 | 23 | 0 | 0 | 36 | 19 | 22 |
| dakotaluxeco | 244 | 4,760 | 2024-11-07 10:33 | 2026-06-16 15:43 | 603 | 177 | 426 | 2,471 | 2,446 | 25 | 0 | 0 | 0 | 0 | 77 | 1 | 76 | 0 | 189 | 187 | 31 | 7 | 0 | 0 | 9 | 14 | 21 |
| toddt | 205 | 4,316 | 2024-11-01 09:34 | 2026-06-16 10:04 | 705 | 273 | 432 | 545 | 506 | 38 | 0 | 0 | 0 | 0 | 32 | 6 | 25 | 1 | 58 | 55 | 31 | 7 | 0 | 0 | 8 | 17 | 25 |
| adams | 122 | 4,304 | 2024-11-05 12:31 | 2026-03-22 13:42 | 222 | 88 | 134 | 1,135 | 994 | 141 | 0 | 0 | 0 | 0 | 163 | 0 | 160 | 3 | 45 | 45 | 16 | 372 | 0 | 2 | 3 | 20 | 17 |
| marym | 170 | 4,246 | 2024-12-20 07:00 | 2026-05-22 11:12 | 600 | 252 | 348 | 2,719 | 2,668 | 51 | 0 | 0 | 0 | 0 | 11 | 0 | 11 | 0 | 179 | 179 | 30 | 12 | 0 | 0 | 3 | 2 | 30 |
| libbyh | 224 | 3,954 | 2024-11-01 16:13 | 2026-06-15 17:31 | 315 | 136 | 179 | 764 | 690 | 74 | 0 | 0 | 0 | 0 | 55 | 9 | 43 | 3 | 317 | 317 | 13 | 44 | 0 | 1 | 8 | 15 | 2 |
| gpassmore | 248 | 3,919 | 2024-11-04 13:19 | 2026-06-11 20:14 | 603 | 223 | 380 | 1,321 | 1,298 | 23 | 0 | 0 | 0 | 0 | 85 | 0 | 85 | 0 | 411 | 385 | 30 | 39 | 0 | 1 | 4 | 17 | 15 |
| jeffb | 304 | 3,803 | 2024-11-01 13:11 | 2026-06-16 11:47 | 44 | 43 | 1 | 953 | 920 | 33 | 0 | 0 | 0 | 0 | 71 | 41 | 30 | 0 | 717 | 685 | 19 | 110 | 0 | 0 | 2 | 4 | 15 |
| grillocs | 356 | 3,728 | 2024-11-01 08:01 | 2026-06-16 09:17 | 1,364 | 489 | 875 | 1,205 | 1,200 | 4 | 0 | 0 | 0 | 0 | 5 | 0 | 3 | 2 | 20 | 20 | 0 | 10 | 0 | 0 | 1 | 12 | 0 |
| kgrillo | 251 | 3,684 | 2024-11-01 09:13 | 2026-06-16 17:45 | 452 | 216 | 236 | 502 | 421 | 81 | 0 | 0 | 0 | 0 | 110 | 0 | 110 | 0 | 1,003 | 1,000 | 2 | 178 | 0 | 0 | 6 | 32 | 13 |
| larosa | 255 | 3,655 | 2024-11-04 10:16 | 2026-06-16 14:09 | 325 | 236 | 89 | 1,727 | 1,636 | 87 | 0 | 0 | 0 | 0 | 53 | 10 | 43 | 0 | 446 | 442 | 25 | 2 | 0 | 0 | 19 | 24 | 10 |
| starrylightssupport | 241 | 3,629 | 2024-11-01 14:19 | 2026-06-16 08:37 | 578 | 231 | 347 | 1,647 | 1,626 | 21 | 0 | 0 | 0 | 0 | 36 | 5 | 31 | 0 | 140 | 136 | 12 | 30 | 0 | 1 | 2 | 25 | 14 |
| bjferber | 169 | 3,387 | 2024-11-04 10:11 | 2025-08-28 16:04 | 193 | 177 | 16 | 1,769 | 1,764 | 5 | 0 | 0 | 0 | 0 | 1 | 0 | 0 | 1 | 479 | 441 | 7 | 5 | 0 | 0 | 0 | 1 | 15 |
| jenmccarty | 196 | 3,276 | 2025-06-16 14:40 | 2026-06-16 14:39 | 28 | 28 | 0 | 348 | 332 | 16 | 0 | 0 | 0 | 0 | 130 | 4 | 119 | 4 | 522 | 521 | 99 | 269 | 0 | 5 | 2 | 5 | 1 |
| jgannon | 215 | 2,886 | 2024-11-03 15:14 | 2026-06-16 12:06 | 341 | 111 | 230 | 748 | 724 | 24 | 0 | 0 | 0 | 0 | 14 | 7 | 3 | 4 | 1,027 | 1,017 | 7 | 19 | 0 | 0 | 10 | 26 | 12 |
| rjazimi | 164 | 2,828 | 2024-11-04 09:42 | 2026-06-10 11:37 | 233 | 123 | 110 | 1,357 | 1,288 | 66 | 0 | 0 | 0 | 0 | 27 | 1 | 26 | 0 | 159 | 150 | 22 | 21 | 0 | 0 | 9 | 67 | 12 |
| bbuntz | 137 | 2,690 | 2024-11-07 11:07 | 2026-06-15 16:06 | 91 | 91 | 0 | 785 | 775 | 10 | 0 | 0 | 0 | 0 | 10 | 0 | 4 | 6 | 91 | 90 | 8 | 14 | 0 | 1 | 3 | 23 | 13 |
| jerrysharp | 279 | 2,560 | 2024-11-08 17:01 | 2026-06-16 14:59 | 155 | 56 | 99 | 763 | 707 | 55 | 0 | 0 | 0 | 0 | 44 | 27 | 16 | 1 | 83 | 59 | 102 | 90 | 0 | 2 | 1 | 10 | 10 |
| jmckinley | 164 | 2,457 | 2024-11-11 09:17 | 2026-06-16 19:57 | 151 | 49 | 102 | 409 | 396 | 13 | 0 | 0 | 0 | 0 | 15 | 2 | 12 | 1 | 947 | 947 | 5 | 13 | 0 | 0 | 2 | 2 | 9 |
| kgannon | 198 | 2,163 | 2024-11-04 09:20 | 2026-06-16 11:25 | 102 | 82 | 20 | 501 | 490 | 11 | 0 | 0 | 0 | 0 | 29 | 27 | 1 | 1 | 707 | 641 | 11 | 11 | 0 | 0 | 0 | 7 | 11 |
| lbelesky | 209 | 2,149 | 2025-02-05 18:46 | 2026-06-16 12:35 | 353 | 125 | 228 | 494 | 477 | 13 | 0 | 0 | 0 | 0 | 32 | 6 | 26 | 0 | 144 | 140 | 41 | 73 | 0 | 0 | 6 | 16 | 16 |
| tomwright | 257 | 2,105 | 2024-11-02 10:06 | 2026-06-10 06:00 | 125 | 119 | 6 | 1,162 | 168 | 10 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 67 | 55 | 14 | 0 | 0 | 0 | 0 | 21 | 20 |
| altonm | 102 | 2,078 | 2024-11-04 13:08 | 2026-06-10 11:20 | 295 | 91 | 204 | 1,268 | 1,237 | 31 | 0 | 0 | 0 | 0 | 12 | 5 | 7 | 0 | 23 | 19 | 10 | 7 | 0 | 0 | 6 | 1 | 20 |
| charliek | 258 | 2,004 | 2024-11-04 12:05 | 2026-06-10 13:34 | 148 | 116 | 32 | 782 | 782 | 0 | 0 | 0 | 0 | 0 | 24 | 0 | 24 | 0 | 140 | 139 | 2 | 15 | 0 | 0 | 0 | 8 | 1 |
| trevl | 214 | 1,930 | 2024-11-04 12:17 | 2026-06-16 15:22 | 268 | 115 | 153 | 581 | 558 | 23 | 0 | 0 | 0 | 0 | 11 | 0 | 11 | 0 | 414 | 414 | 30 | 10 | 0 | 0 | 6 | 32 | 13 |
| bgrillo | 222 | 1,718 | 2024-11-01 14:58 | 2026-06-16 15:51 | 144 | 95 | 49 | 395 | 336 | 59 | 0 | 0 | 0 | 0 | 31 | 0 | 31 | 0 | 171 | 165 | 11 | 82 | 0 | 0 | 0 | 7 | 2 |
| martinb | 176 | 1,673 | 2024-11-01 10:47 | 2026-06-07 11:05 | 97 | 85 | 12 | 1,031 | 1,030 | 1 | 0 | 0 | 0 | 0 | 2 | 1 | 0 | 1 | 46 | 46 | 0 | 3 | 0 | 0 | 0 | 5 | 14 |
| stevens | 150 | 1,646 | 2024-11-05 06:08 | 2026-06-11 14:48 | 541 | 126 | 415 | 451 | 447 | 4 | 0 | 0 | 0 | 0 | 4 | 3 | 1 | 0 | 134 | 127 | 0 | 4 | 0 | 0 | 7 | 17 | 14 |
| hmeador | 138 | 1,333 | 2024-11-04 12:40 | 2026-06-11 15:59 | 160 | 70 | 90 | 363 | 362 | 1 | 0 | 0 | 0 | 0 | 3 | 0 | 3 | 0 | 236 | 236 | 2 | 7 | 0 | 0 | 0 | 1 | 9 |
| brittainc | 149 | 1,320 | 2024-11-05 17:08 | 2026-06-02 18:16 | 38 | 32 | 6 | 299 | 243 | 56 | 0 | 0 | 0 | 0 | 23 | 1 | 22 | 0 | 172 | 171 | 20 | 3 | 0 | 0 | 2 | 1 | 9 |
| bdobson | 100 | 1,218 | 2025-06-02 17:31 | 2026-06-02 12:30 | 126 | 51 | 75 | 326 | 326 | 0 | 0 | 0 | 0 | 0 | 26 | 2 | 24 | 0 | 232 | 198 | 24 | 1 | 0 | 0 | 0 | 0 | 8 |
| kphelps | 81 | 1,166 | 2024-11-05 11:18 | 2025-08-27 14:21 | 138 | 39 | 99 | 253 | 232 | 21 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 100 | 100 | 3 | 0 | 0 | 0 | 0 | 1 | 10 |
| kelsyej | 44 | 1,002 | 2024-12-09 15:13 | 2026-01-11 16:42 | 172 | 26 | 146 | 304 | 297 | 7 | 0 | 0 | 0 | 0 | 4 | 0 | 4 | 0 | 41 | 41 | 3 | 49 | 0 | 4 | 1 | 1 | 1 |
| matt | 49 | 985 | 2024-11-20 15:44 | 2026-06-15 17:50 | 100 | 97 | 3 | 118 | 115 | 3 | 0 | 0 | 0 | 0 | 11 | 1 | 10 | 0 | 10 | 10 | 5 | 23 | 0 | 0 | 0 | 1 | 18 |
| ccollier | 49 | 921 | 2025-01-07 10:05 | 2026-06-15 08:43 | 96 | 83 | 13 | 178 | 174 | 4 | 0 | 0 | 0 | 0 | 1 | 0 | 1 | 0 | 85 | 75 | 5 | 0 | 0 | 0 | 6 | 59 | 10 |
| tblount5 | 8 | 896 | 2025-01-30 12:31 | 2025-06-17 08:13 | 51 | 21 | 30 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 3 | 0 | 0 | 0 | 0 | 6 | 7 |
| davidwinters | 63 | 882 | 2024-12-21 22:28 | 2026-06-16 14:25 | 46 | 29 | 17 | 140 | 119 | 21 | 0 | 0 | 0 | 0 | 17 | 0 | 17 | 0 | 480 | 475 | 8 | 6 | 0 | 0 | 0 | 7 | 2 |
| jdurbin | 19 | 865 | 2025-12-30 16:21 | 2026-02-24 15:38 | 78 | 39 | 39 | 607 | 603 | 4 | 0 | 0 | 0 | 0 | 16 | 0 | 16 | 0 | 18 | 18 | 2 | 4 | 0 | 0 | 0 | 0 | 3 |
| zrapp | 52 | 817 | 2026-03-27 16:11 | 2026-06-16 16:28 | 41 | 16 | 25 | 184 | 156 | 5 | 0 | 0 | 0 | 0 | 3 | 1 | 2 | 0 | 177 | 164 | 65 | 3 | 0 | 0 | 4 | 4 | 0 |
| tridgway | 47 | 651 | 2024-11-15 11:10 | 2025-06-27 14:41 | 37 | 37 | 0 | 353 | 353 | 0 | 0 | 0 | 0 | 0 | 2 | 0 | 2 | 0 | 70 | 70 | 1 | 1 | 0 | 0 | 0 | 0 | 3 |
| krisroach | 35 | 595 | 2024-11-07 12:23 | 2026-06-15 16:55 | 30 | 21 | 9 | 47 | 45 | 0 | 0 | 0 | 0 | 0 | 3 | 0 | 0 | 3 | 23 | 23 | 5 | 21 | 0 | 0 | 2 | 1 | 2 |
| kblackley1 | 64 | 557 | 2024-11-04 16:32 | 2026-06-11 17:46 | 24 | 24 | 0 | 312 | 312 | 0 | 0 | 0 | 0 | 0 | 6 | 6 | 0 | 0 | 49 | 49 | 1 | 0 | 0 | 0 | 0 | 4 | 5 |
| katiewilliams | 34 | 517 | 2025-12-20 22:15 | 2026-06-03 15:42 | 35 | 16 | 19 | 158 | 154 | 1 | 0 | 0 | 0 | 0 | 6 | 0 | 6 | 0 | 61 | 61 | 6 | 4 | 0 | 0 | 2 | 4 | 0 |
| lbellanti | 29 | 494 | 2024-11-20 09:13 | 2026-06-15 12:30 | 12 | 12 | 0 | 10 | 10 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 408 | 408 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| aminkhan | 76 | 450 | 2024-11-04 11:25 | 2026-06-10 13:26 | 46 | 33 | 13 | 86 | 83 | 3 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 34 | 27 | 6 | 1 | 0 | 0 | 0 | 4 | 3 |
| gsharp1 | 51 | 433 | 2025-06-19 10:17 | 2026-06-16 06:29 | 122 | 28 | 94 | 17 | 9 | 8 | 0 | 0 | 0 | 0 | 2 | 2 | 0 | 0 | 141 | 139 | 2 | 0 | 0 | 0 | 4 | 5 | 0 |
| jessicar | 28 | 428 | 2024-11-03 17:01 | 2026-04-14 09:21 | 92 | 23 | 69 | 148 | 147 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 7 | 7 | 13 | 0 | 0 | 0 | 0 | 2 | 8 |
| sourceltg | 26 | 387 | 2025-04-23 19:04 | 2026-05-12 19:30 | 40 | 12 | 28 | 162 | 162 | 0 | 0 | 0 | 0 | 0 | 9 | 2 | 7 | 0 | 0 | 0 | 2 | 10 | 0 | 0 | 0 | 1 | 0 |
| jmcdowall | 50 | 362 | 2025-09-12 13:51 | 2026-06-10 18:48 | 25 | 22 | 3 | 135 | 135 | 0 | 0 | 0 | 0 | 0 | 5 | 0 | 5 | 0 | 59 | 54 | 3 | 1 | 0 | 0 | 3 | 1 | 0 |
| jessp | 5 | 342 | 2025-01-07 14:55 | 2025-02-19 12:27 | 14 | 12 | 2 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 2 | 4 |
| barbaraj | 71 | 279 | 2024-11-01 11:39 | 2025-08-25 13:55 | 10 | 7 | 3 | 45 | 44 | 1 | 0 | 0 | 0 | 0 | 6 | 6 | 0 | 0 | 12 | 12 | 3 | 0 | 0 | 0 | 0 | 0 | 2 |
| ccoxworth | 14 | 271 | 2025-06-03 14:12 | 2025-10-21 18:12 | 0 | 0 | 0 | 42 | 42 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 188 | 177 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| cimera | 7 | 241 | 2025-06-17 08:14 | 2026-01-13 15:49 | 17 | 7 | 10 | 132 | 132 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 3 |
| cgecowets | 32 | 228 | 2025-01-28 12:16 | 2026-06-16 15:08 | 50 | 26 | 24 | 25 | 22 | 3 | 0 | 0 | 0 | 0 | 6 | 0 | 6 | 0 | 63 | 63 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| mikebush | 32 | 186 | 2024-12-20 09:08 | 2026-06-11 15:28 | 4 | 1 | 3 | 16 | 15 | 1 | 0 | 0 | 0 | 0 | 35 | 0 | 35 | 0 | 0 | 0 | 8 | 0 | 0 | 0 | 0 | 0 | 0 |
| nickmansfield | 5 | 170 | 2025-03-25 09:44 | 2026-01-21 12:04 | 0 | 0 | 0 | 105 | 105 | 0 | 0 | 0 | 0 | 0 | 12 | 0 | 12 | 0 | 0 | 0 | 0 | 22 | 0 | 0 | 0 | 0 | 0 |
| cmagana | 14 | 122 | 2025-01-10 11:52 | 2026-06-15 16:11 | 12 | 11 | 1 | 43 | 43 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 26 | 26 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| jedson | 53 | 118 | 2024-11-05 10:35 | 2026-05-12 12:36 | 0 | 0 | 0 | 3 | 3 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| starrylights | 13 | 114 | 2024-12-18 20:22 | 2025-06-27 08:15 | 17 | 15 | 2 | 42 | 42 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 9 | 9 | 2 | 0 | 0 | 0 | 0 | 0 | 4 |
| rolandh | 27 | 105 | 2024-12-16 14:43 | 2026-03-19 07:35 | 0 | 0 | 0 | 21 | 20 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 20 | 20 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| brianm | 7 | 102 | 2025-01-05 10:42 | 2026-06-02 15:56 | 16 | 10 | 6 | 56 | 48 | 8 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 4 | 4 | 1 | 0 | 0 | 0 | 1 | 3 | 2 |
| peterz | 11 | 70 | 2024-11-01 08:43 | 2025-10-28 14:10 | 0 | 0 | 0 | 37 | 36 | 1 | 0 | 0 | 0 | 0 | 15 | 15 | 0 | 0 | 0 | 0 | 4 | 0 | 0 | 0 | 0 | 0 | 0 |
| khale1 | 12 | 44 | 2024-11-01 15:17 | 2025-04-13 21:58 | 1 | 0 | 1 | 10 | 10 | 0 | 0 | 0 | 0 | 0 | 7 | 7 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| brianmayer | 3 | 43 | 2026-06-02 10:30 | 2026-06-16 18:02 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 26 | 26 | 0 | 0 | 0 | 0 | 1 | 0 | 0 |
| dvaccaroiscool | 5 | 38 | 2025-05-22 14:59 | 2025-08-04 13:09 | 4 | 3 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 8 | 0 | 8 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 1 | 0 |
| oxshl | 21 | 35 | 2024-12-06 09:34 | 2026-06-08 13:27 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| ctwigg | 5 | 28 | 2025-07-21 19:00 | 2025-12-24 09:15 | 5 | 2 | 3 | 9 | 9 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| layla_c | 8 | 23 | 2025-02-17 14:56 | 2025-04-25 10:29 | 5 | 3 | 2 | 5 | 5 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| codyadler | 2 | 20 | 2025-06-12 11:02 | 2025-11-06 07:46 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 16 | 16 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| jgardnersavoy | 1 | 19 | 2025-05-22 15:38 | 2025-05-22 16:24 | 0 | 0 | 0 | 1 | 0 | 1 | 0 | 0 | 0 | 0 | 8 | 0 | 8 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| katyrumford | 3 | 15 | 2025-07-28 12:39 | 2025-10-27 14:47 | 4 | 0 | 4 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| lcarmichael | 6 | 10 | 2025-06-30 09:12 | 2026-02-07 09:11 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| dougy | 2 | 8 | 2025-01-15 13:24 | 2025-06-26 12:55 | 4 | 2 | 2 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| derich | 1 | 8 | 2025-01-24 11:39 | 2025-01-24 16:21 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| dszekely | 3 | 6 | 2026-05-28 08:59 | 2026-06-11 12:51 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| brentsanders | 1 | 6 | 2026-02-28 18:08 | 2026-02-28 18:10 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| swt | 2 | 4 | 2025-01-05 12:40 | 2025-06-18 08:28 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| kjael | 1 | 3 | 2025-06-20 09:27 | 2025-06-20 11:33 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| jstarry | 1 | 3 | 2026-01-16 16:44 | 2026-01-16 16:47 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| ttitizian2 | 1 | 3 | 2025-11-04 12:19 | 2025-11-04 12:21 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| markp | 1 | 2 | 2024-11-19 17:11 | 2024-11-19 17:14 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| chuck-user | 1 | 2 | 2025-07-31 14:23 | 2025-07-31 14:29 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |

### Q-01_step2_results.md

# Q-01-S2 Results — Savoy House Lighting (shl, org_id=41)
- **Query**: Q-01-S2 — Rep Behavioral Scorecard — Step 2 (Orders)
- **Period**: LTM (2025-06-17 to 2026-06-17)
- **Row count**: 45
- **Run date**: 2026-06-17


| rep_name | total_orders | total_gmv | avg_order_value | unique_customers |
| --- | --- | --- | --- | --- |
| Matt Rowland | 13 | $464.2M | $35.7M | 8 |
| Mary McKey | 29 | $295,531 | $10,191 | 10 |
| Alton Mckey | 12 | $186,486 | $15,540 | 7 |
| Rob Azimi | 10 | $180,002 | $18,000 | 8 |
| Tom Wright | 13 | $170,223 | $13,094 | 7 |
| Dakota Duffield | 19 | $170,197 | $8,958 | 17 |
| Keeley - Luxeco  Jackson | 15 | $159,799 | $10,653 | 10 |
| Kathy Phelps | 7 | $125,520 | $17,931 | 6 |
| Todd Tuchfarber | 23 | $121,396 | $5,278 | 17 |
| Shelly Meshwork | 13 | $116,471 | $8,959 | 11 |
| Jessica Romero | 17 | $112,381 | $6,611 | 10 |
| Jeff Brose | 11 | $104,911 | $9,537 | 10 |
| Adams Smith | 10 | $103,459 | $10,346 | 9 |
| Customer Support | 10 | $102,885 | $10,288 | 9 |
| Keeley Jackson | 10 | $102,583 | $10,258 | 5 |
| Cheryl LaRosa | 10 | $99,773 | $9,977 | 8 |
| Martin Blackley | 7 | $96,461 | $13,780 | 5 |
| Wayne Falk | 13 | $95,826 | $7,371 | 7 |
| Cimera Wilson | 6 | $84,126 | $14,021 | 5 |
| Steven Shneer | 8 | $83,265 | $10,408 | 4 |
| Brittain Cherry | 8 | $72,269 | $9,034 | 6 |
| Brad Dobson | 9 | $70,121 | $7,791 | 8 |
| Julie Gannon | 6 | $58,540 | $9,757 | 4 |
| Chris Collier | 11 | $57,884 | $5,262 | 6 |
| Trevor Lindsay | 12 | $57,864 | $4,822 | 7 |
| Jonathan McKinley | 4 | $52,688 | $13,172 | 4 |
| Lisa Belesky | 20 | $50,167 | $2,508 | 10 |
| BJ Ferber | 7 | $42,776 | $6,111 | 1 |
| Ken Grillo | 6 | $39,028 | $6,505 | 6 |
| Brad Buntz | 6 | $38,930 | $6,488 | 5 |
| Heather Meador | 3 | $38,286 | $12,762 | 3 |
| Jerry Sharp | 7 | $37,839 | $5,406 | 5 |
| Garrett Passmore | 5 | $34,506 | $6,901 | 4 |
| Jace Durbin | 3 | $28,887 | $9,629 | 3 |
| Kevin Gannon | 4 | $21,328 | $5,332 | 4 |
| Tyler Ridgeway | 2 | $18,516 | $9,258 | 2 |
| Kevin Blackley | 3 | $14,404 | $4,801 | 2 |
| James McDowall | 1 | $10,555 | $10,555 | 1 |
| Barbara Jordan | 2 | $10,266 | $5,133 | 1 |
| David Winters | 2 | $6,454 | $3,227 | 2 |
| Kris Roach | 1 | $5,512 | $5,512 | 1 |
| Jenifer McCarty | 2 | $3,227 | $1,613 | 2 |
| Grillo Customer Service | 5 | $1,841 | $368 | 1 |
| Amin Khan | 1 | $1,763 | $1,763 | 1 |
| Kelly Burton | 1 | $1,707 | $1,707 | 1 |

### Q-04_results.md

# Q-04 Results — Savoy House Lighting (shl, org_id=41)
- **Query**: Q-04 — Non-Selling User Role Classification
- **Period**: LTM (2025-06-17 to 2026-06-17)
- **Row count**: 84
- **Run date**: 2026-06-17


| username | days_active | total_events | submit_order | search_products | view_library_entry | library_emails | create_pdf_catalog | data_exports | access_sales_portal | my_list_activity | classified_role |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| kelley | 407 | 10,375 | 39 | 6,279 | 435 | 7 | 6 | 0 | 225 | 5 | Selling Rep |
| wfalk1 | 345 | 5,954 | 24 | 1,899 | 426 | 7 | 50 | 0 | 14 | 124 | Selling Rep |
| shellym | 358 | 5,295 | 22 | 1,625 | 88 | 8 | 21 | 0 | 5 | 23 | Selling Rep |
| dakotaluxeco | 244 | 4,760 | 21 | 2,446 | 187 | 2 | 76 | 0 | 31 | 7 | Selling Rep |
| toddt | 205 | 4,316 | 25 | 506 | 55 | 3 | 25 | 0 | 31 | 7 | Selling Rep |
| adams | 122 | 4,304 | 17 | 994 | 45 | 0 | 160 | 0 | 16 | 374 | Selling Rep |
| marym | 170 | 4,246 | 30 | 2,668 | 179 | 0 | 11 | 0 | 30 | 12 | Selling Rep |
| libbyh | 224 | 3,954 | 2 | 690 | 317 | 0 | 43 | 0 | 13 | 45 | Content/Library Manager |
| gpassmore | 248 | 3,919 | 15 | 1,298 | 385 | 26 | 85 | 0 | 30 | 40 | Selling Rep |
| jeffb | 304 | 3,803 | 15 | 920 | 685 | 32 | 30 | 0 | 19 | 110 | Selling Rep |
| grillocs | 356 | 3,728 | 0 | 1,200 | 20 | 0 | 3 | 0 | 0 | 10 | Sales Support/Inside Sales |
| kgrillo | 251 | 3,684 | 13 | 421 | 1,000 | 3 | 110 | 0 | 2 | 178 | Selling Rep |
| larosa | 255 | 3,655 | 10 | 1,636 | 442 | 4 | 43 | 0 | 25 | 2 | Selling Rep |
| starrylightssupport | 241 | 3,629 | 14 | 1,626 | 136 | 4 | 31 | 0 | 12 | 31 | Selling Rep |
| bjferber | 169 | 3,387 | 15 | 1,764 | 441 | 38 | 0 | 0 | 7 | 5 | Selling Rep |
| jenmccarty | 196 | 3,276 | 1 | 332 | 521 | 1 | 119 | 3 | 99 | 274 | Content/Library Manager |
| jgannon | 215 | 2,886 | 12 | 724 | 1,017 | 10 | 3 | 0 | 7 | 19 | Selling Rep |
| rjazimi | 164 | 2,828 | 12 | 1,288 | 150 | 9 | 26 | 0 | 22 | 21 | Selling Rep |
| bbuntz | 137 | 2,690 | 13 | 775 | 90 | 1 | 4 | 0 | 8 | 15 | Selling Rep |
| jerrysharp | 279 | 2,560 | 10 | 707 | 59 | 24 | 16 | 0 | 102 | 92 | Selling Rep |
| jmckinley | 164 | 2,457 | 9 | 396 | 947 | 0 | 12 | 0 | 5 | 13 | Selling Rep |
| kgannon | 198 | 2,163 | 11 | 490 | 641 | 66 | 1 | 0 | 11 | 11 | Selling Rep |
| lbelesky | 209 | 2,149 | 16 | 477 | 140 | 4 | 26 | 0 | 41 | 73 | Selling Rep |
| tomwright | 257 | 2,105 | 20 | 168 | 55 | 12 | 0 | 0 | 14 | 0 | Selling Rep |
| altonm | 102 | 2,078 | 20 | 1,237 | 19 | 4 | 7 | 0 | 10 | 7 | Selling Rep |
| charliek | 258 | 2,004 | 1 | 782 | 139 | 1 | 24 | 0 | 2 | 15 | Catalog/Data Manager |
| trevl | 214 | 1,930 | 13 | 558 | 414 | 0 | 11 | 0 | 30 | 10 | Selling Rep |
| bgrillo | 222 | 1,718 | 2 | 336 | 165 | 6 | 31 | 0 | 11 | 82 | Catalog/Data Manager |
| martinb | 176 | 1,673 | 14 | 1,030 | 46 | 0 | 0 | 0 | 0 | 3 | Selling Rep |
| stevens | 150 | 1,646 | 14 | 447 | 127 | 7 | 1 | 0 | 0 | 4 | Selling Rep |
| hmeador | 138 | 1,333 | 9 | 362 | 236 | 0 | 3 | 0 | 2 | 7 | Selling Rep |
| brittainc | 149 | 1,320 | 9 | 243 | 171 | 1 | 22 | 0 | 20 | 3 | Selling Rep |
| bdobson | 100 | 1,218 | 8 | 326 | 198 | 34 | 24 | 0 | 24 | 1 | Selling Rep |
| kphelps | 81 | 1,166 | 10 | 232 | 100 | 0 | 0 | 0 | 3 | 0 | Selling Rep |
| kelsyej | 44 | 1,002 | 1 | 297 | 41 | 0 | 4 | 0 | 3 | 53 | Merchandising/List Curator |
| matt | 49 | 985 | 18 | 115 | 10 | 0 | 10 | 0 | 5 | 23 | Selling Rep |
| ccollier | 49 | 921 | 10 | 174 | 75 | 10 | 1 | 0 | 5 | 0 | Selling Rep |
| tblount5 | 8 | 896 | 7 | 0 | 0 | 0 | 0 | 0 | 3 | 0 | Selling Rep |
| davidwinters | 63 | 882 | 2 | 119 | 475 | 5 | 17 | 0 | 8 | 6 | Content/Library Manager |
| jdurbin | 19 | 865 | 3 | 603 | 18 | 0 | 16 | 0 | 2 | 4 | Selling Rep |
| zrapp | 52 | 817 | 0 | 156 | 164 | 13 | 2 | 0 | 65 | 3 | Sales Support/Inside Sales |
| tridgway | 47 | 651 | 3 | 353 | 70 | 0 | 2 | 0 | 1 | 1 | Selling Rep |
| krisroach | 35 | 595 | 2 | 45 | 23 | 0 | 0 | 0 | 5 | 21 | Sales Support/Inside Sales |
| kblackley1 | 64 | 557 | 5 | 312 | 49 | 0 | 0 | 0 | 1 | 0 | Selling Rep |
| katiewilliams | 34 | 517 | 0 | 154 | 61 | 0 | 6 | 0 | 6 | 4 | Sales Support/Inside Sales |
| lbellanti | 29 | 494 | 0 | 10 | 408 | 0 | 0 | 0 | 1 | 0 | Content/Library Manager |
| aminkhan | 76 | 450 | 3 | 83 | 27 | 7 | 0 | 0 | 6 | 1 | Selling Rep |
| gsharp1 | 51 | 433 | 0 | 9 | 139 | 2 | 0 | 0 | 2 | 0 | Low-Activity User |
| jessicar | 28 | 428 | 8 | 147 | 7 | 0 | 0 | 0 | 13 | 0 | Selling Rep |
| sourceltg | 26 | 387 | 0 | 162 | 0 | 0 | 7 | 0 | 2 | 10 | Inactive |
| jmcdowall | 50 | 362 | 0 | 135 | 54 | 5 | 5 | 0 | 3 | 1 | Low-Activity User |
| jessp | 5 | 342 | 4 | 0 | 0 | 0 | 0 | 0 | 1 | 0 | Selling Rep |
| barbaraj | 71 | 279 | 2 | 44 | 12 | 0 | 0 | 0 | 3 | 0 | Low-Activity User |
| ccoxworth | 14 | 271 | 0 | 42 | 177 | 11 | 0 | 0 | 0 | 0 | Inactive |
| cimera | 7 | 241 | 3 | 132 | 0 | 0 | 0 | 0 | 0 | 0 | Selling Rep |
| cgecowets | 32 | 228 | 0 | 22 | 63 | 0 | 6 | 0 | 0 | 0 | Low-Activity User |
| mikebush | 32 | 186 | 0 | 15 | 0 | 0 | 35 | 0 | 8 | 0 | Catalog/Data Manager |
| nickmansfield | 5 | 170 | 0 | 105 | 0 | 0 | 12 | 0 | 0 | 22 | Inactive |
| cmagana | 14 | 122 | 0 | 43 | 26 | 0 | 0 | 0 | 1 | 0 | Inactive |
| jedson | 53 | 118 | 0 | 3 | 0 | 0 | 0 | 0 | 1 | 0 | Low-Activity User |
| starrylights | 13 | 114 | 4 | 42 | 9 | 0 | 0 | 0 | 2 | 0 | Selling Rep |
| rolandh | 27 | 105 | 0 | 20 | 20 | 0 | 0 | 0 | 1 | 0 | Inactive |
| brianm | 7 | 102 | 2 | 48 | 4 | 0 | 0 | 0 | 1 | 0 | Inactive |
| peterz | 11 | 70 | 0 | 36 | 0 | 0 | 0 | 0 | 4 | 0 | Inactive |
| khale1 | 12 | 44 | 0 | 10 | 0 | 0 | 0 | 0 | 0 | 0 | Inactive |
| brianmayer | 3 | 43 | 0 | 0 | 26 | 0 | 0 | 0 | 0 | 0 | Inactive |
| dvaccaroiscool | 5 | 38 | 0 | 0 | 0 | 0 | 8 | 0 | 0 | 0 | Inactive |
| oxshl | 21 | 35 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | Inactive |
| ctwigg | 5 | 28 | 0 | 9 | 1 | 0 | 0 | 0 | 1 | 0 | Inactive |
| layla_c | 8 | 23 | 0 | 5 | 0 | 0 | 0 | 0 | 0 | 0 | Inactive |
| codyadler | 2 | 20 | 0 | 0 | 16 | 0 | 0 | 0 | 0 | 0 | Inactive |
| jgardnersavoy | 1 | 19 | 0 | 0 | 0 | 0 | 8 | 0 | 1 | 0 | Inactive |
| katyrumford | 3 | 15 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | Inactive |
| lcarmichael | 6 | 10 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | Inactive |
| dougy | 2 | 8 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | Inactive |
| derich | 1 | 8 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | Inactive |
| brentsanders | 1 | 6 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | Inactive |
| dszekely | 3 | 6 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | Inactive |
| swt | 2 | 4 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | Inactive |
| kjael | 1 | 3 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | Inactive |
| jstarry | 1 | 3 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | Inactive |
| ttitizian2 | 1 | 3 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | Inactive |
| chuck-user | 1 | 2 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | Inactive |
| markp | 1 | 2 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | Inactive |

### Q-05_results.md

# Q-05 Results — Savoy House Lighting (shl, org_id=41)
- **Query**: Q-05 — Seat Utilization
- **Period**: LTM (2025-06-17 to 2026-06-17)
- **Row count**: 1
- **Run date**: 2026-06-17


| active_org_users | logged_in_90d | ordering_users_90d |
| --- | --- | --- |
| 251 | 51 | 45 |

### Q-06_results.md

# Q-06 Results — Savoy House Lighting (shl, org_id=41)
- **Query**: Q-06 — Rep Engagement Trajectory
- **Period**: LTM (2025-06-17 to 2026-06-17)
- **Row count**: 60
- **Run date**: 2026-06-17


| rep_name | logins_prev_90d | logins_current_90d | login_change_pct | orders_prev_90d | orders_current_90d | order_change_pct | gmv_current_90d |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Lisa Belesky | 92 | 48 | -47.80 | 6 | 4 | -33.30 | $5,059 |
| Tom Wright | 73 | 40 | -45.20 | 9 | 2 | -77.80 | $1,250 |
| Brad Dobson | 48 | 20 | -58.30 | 5 | 1 | -80 | $3,374 |
| Matt Rowland | 20 | 4 | -80 | 12 | 0 | -100 | $0 |
| David Winters | 27 | 6 | -77.80 | 2 | 0 | -100 | $0 |
| Brittain Cherry | 55 | 16 | -70.90 | 7 | 0 | -100 | $0 |
| Jonathan McKinley | 56 | 21 | -62.50 | 4 | 0 | -100 | $0 |
| Jeff Brose | 125 | 103 | -17.60 | 11 | 0 | -100 | $0 |
| Julie Gannon | 67 | 43 | -35.80 | 5 | 0 | -100 | $0 |
| Kris Roach | 8 | 6 | -25 | 1 | 0 | -100 | $0 |
| Mary McKey | 107 | 48 | -55.10 | 16 | 0 | -100 | $0 |
| Martin Blackley | 58 | 13 | -77.60 | 4 | 0 | -100 | $0 |
| Kevin Blackley | 22 | 4 | -81.80 | 3 | 0 | -100 | $0 |
| Rob Azimi | 63 | 43 | -31.70 | 7 | 0 | -100 | $0 |
| Chris Collier | 19 | 15 | -21.10 | 7 | 0 | -100 | $0 |
| Customer Support | 91 | 55 | -39.60 | 10 | 0 | -100 | $0 |
| Garrett Passmore | 74 | 19 | -74.30 | 4 | 0 | -100 | $0 |
| Wayne Falk | 153 | 189 | 23.50 | 7 | 0 | -100 | $0 |
| Jenifer McCarty | 110 | 93 | -15.50 | 1 | 0 | -100 | $0 |
| Ken Grillo | 83 | 76 | -8.40 | 6 | 0 | -100 | $0 |
| Jerry Sharp | 84 | 80 | -4.80 | 5 | 0 | -100 | $0 |
| Dakota Duffield | 66 | 82 | 24.20 | 14 | 0 | -100 | $0 |
| Todd Tuchfarber | 124 | 36 | -71 | 16 | 0 | -100 | $0 |
| Shelly Meshwork | 145 | 108 | -25.50 | 13 | 0 | -100 | $0 |
| Cimera Wilson | 5 | 0 | -100 | 3 | 0 | -100 | $0 |
| Keeley - Luxeco  Jackson | 150 | 132 | -12 | 15 | 0 | -100 | $0 |
| Adams Smith | 34 | 2 | -94.10 | 5 | 0 | -100 | $0 |
| Jessica Romero | 20 | 2 | -90 | 16 | 0 | -100 | $0 |
| Cheryl LaRosa | 115 | 86 | -25.20 | 6 | 0 | -100 | $0 |
| Kevin Gannon | 76 | 42 | -44.70 | 3 | 0 | -100 | $0 |
| Heather Meador | 45 | 25 | -44.40 | 2 | 0 | -100 | $0 |
| James McDowall | 22 | 20 | -9.10 | 1 | 0 | -100 | $0 |
| Brad Buntz | 36 | 29 | -19.40 | 3 | 0 | -100 | $0 |
| Alton Mckey | 29 | 17 | -41.40 | 8 | 0 | -100 | $0 |
| Steven Shneer | 49 | 52 | 6.10 | 8 | 0 | -100 | $0 |
| Amin Khan | 30 | 11 | -63.30 | 1 | 0 | -100 | $0 |
| Jace Durbin | 47 | 0 | -100 | 3 | 0 | -100 | $0 |
| Trevor Lindsay | 59 | 35 | -40.70 | 7 | 0 | -100 | $0 |
| Chris Twigg | 2 | 0 | -100 | — | — | — | — |
| Libby Hancock | 69 | 32 | -53.60 | — | — | — | — |
| Cynthia  Magana  | 6 | 10 | 66.70 | — | — | — | — |
| Lisa Carmichael | 2 | 0 | -100 | — | — | — | — |
| Roland Huang | 10 | 0 | -100 | — | — | — | — |
| Nick Mansfield | 4 | 0 | -100 | — | — | — | — |
| Kelsye  Jones | 13 | 0 | -100 | — | — | — | — |
| Katie Williams | 46 | 17 | -63 | — | — | — | — |
| Brent Sanders | 3 | 0 | -100 | — | — | — | — |
| John Edson | 10 | 8 | -20 | — | — | — | — |
| Grillo Customer Service | 96 | 159 | 65.60 | — | — | — | — |
| Carole Gecowets | 12 | 21 | 75 | — | — | — | — |
| Jerry Starry | 3 | 0 | -100 | — | — | — | — |
| Brian Mayer | 0 | 3 | — | — | — | — | — |
| Beto Grillo | 84 | 64 | -23.80 | — | — | — | — |
| Lina Bellanti | 2 | 11 | 450 | — | — | — | — |
| Kelly Burton | 2 | 5 | 150 | — | — | — | — |
| Mike Bush | 6 | 11 | 83.30 | — | — | — | — |
| Greg Sharp | 40 | 18 | -55 | — | — | — | — |
| Charlie Kissel | 86 | 51 | -40.70 | — | — | — | — |
| Zachary Rapp | 0 | 133 | — | — | — | — | — |
| Dana Vaccaro | 0 | 3 | — | — | — | — | — |

### Q-18_results.md

(not present — file does not exist or is empty)

### Q-43_results.md

(not present — file does not exist or is empty)

### Q-43_step2_results.md

# Q-43-S2 Results — Savoy House Lighting (shl, org_id=41)
- **Query**: Q-43-S2 — Territory — eCat Order Activity
- **Period**: LTM (2025-06-17 to 2026-06-17)
- **Row count**: 0
- **Run date**: 2026-06-17


*(No data returned)*

### Q-51_results.md

(not present — file does not exist or is empty)

### Q-62_results.md

# Q-62 Results — Savoy House Lighting (shl, org_id=41)
- **Query**: Q-62 — Product Launch Velocity by Rep
- **Period**: LTM (2025-06-17 to 2026-06-17)
- **Row count**: 0
- **Run date**: 2026-06-17


*(No data returned)*

### Q-63_results.md

# Q-63 Results — Savoy House Lighting (shl, org_id=41)
- **Query**: Q-63 — Presentation-to-Order Conversion
- **Period**: LTM (2025-06-17 to 2026-06-17)
- **Row count**: 20
- **Run date**: 2026-06-17


| rep | accounts_engaged | total_presentations | total_orders | order_rate_pct | conversion_rate_pct | total_searches | total_catalogs | total_emails |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| shellym | 12 | 310 | 0 | 0 | 0 | 304 | 5 | 1 |
| marym | 5 | 167 | 0 | 0 | 0 | 167 | 0 | 0 |
| wfalk1 | 6 | 142 | 0 | 0 | 0 | 140 | 2 | 0 |
| bbuntz | 2 | 131 | 0 | 0 | 0 | 131 | 0 | 0 |
| kelley | 11 | 130 | 0 | 0 | 0 | 130 | 0 | 0 |
| dakotaluxeco | 11 | 124 | 0 | 0 | 0 | 109 | 15 | 0 |
| larosa | 6 | 113 | 0 | 0 | 0 | 108 | 5 | 0 |
| grillocs | 12 | 110 | 0 | 0 | 0 | 110 | 0 | 0 |
| starrylightssupport | 10 | 94 | 0 | 0 | 0 | 94 | 0 | 0 |
| trevl | 5 | 54 | 0 | 0 | 0 | 54 | 0 | 0 |
| kgrillo | 6 | 46 | 0 | 0 | 0 | 38 | 8 | 0 |
| bdobson | 3 | 40 | 0 | 0 | 0 | 39 | 1 | 0 |
| rjazimi | 2 | 34 | 0 | 0 | 0 | 33 | 1 | 0 |
| lbelesky | 3 | 33 | 0 | 0 | 0 | 32 | 1 | 0 |
| stevens | 3 | 27 | 0 | 0 | 0 | 27 | 0 | 0 |
| sourceltg | 2 | 27 | 0 | 0 | 0 | 27 | 0 | 0 |
| jgannon | 3 | 25 | 0 | 0 | 0 | 24 | 0 | 1 |
| toddt | 4 | 19 | 0 | 0 | 0 | 19 | 0 | 0 |
| zrapp | 3 | 19 | 0 | 0 | 0 | 16 | 2 | 1 |
| jenmccarty | 3 | 17 | 0 | 0 | 0 | 15 | 2 | 0 |

### Q-64_results.md

# Q-64 Results — Savoy House Lighting (shl, org_id=41)
- **Query**: Q-64 — Rep Engagement vs Account Revenue
- **Period**: LTM (2025-06-17 to 2026-06-17)
- **Row count**: 20
- **Run date**: 2026-06-17


| rep | accounts_touched | avg_touches_per_account | avg_days_per_account | high_engagement_accounts | low_engagement_accounts |
| --- | --- | --- | --- | --- | --- |
| bgrillo | 3 | 46.30 | 4.30 | 1 | 0 |
| kgrillo | 13 | 42.30 | 2 | 6 | 4 |
| bbuntz | 4 | 36 | 1.80 | 1 | 2 |
| toddt | 7 | 26 | 1 | 5 | 0 |
| gsharp1 | 1 | 19 | 1 | 1 | 0 |
| dakotaluxeco | 23 | 18 | 2.50 | 15 | 3 |
| lbellanti | 5 | 15.40 | 1.80 | 2 | 3 |
| adams | 1 | 15 | 2 | 1 | 0 |
| jgannon | 9 | 15 | 1.30 | 3 | 3 |
| martinb | 1 | 15 | 1 | 1 | 0 |
| kelley | 31 | 14.80 | 2.40 | 17 | 3 |
| wfalk1 | 16 | 14.80 | 1.10 | 7 | 5 |
| shellym | 48 | 13.80 | 2.10 | 15 | 11 |
| marym | 19 | 13 | 1.40 | 6 | 9 |
| rjazimi | 15 | 12.70 | 1.50 | 6 | 6 |
| larosa | 19 | 12.60 | 2.20 | 6 | 4 |
| jerrysharp | 2 | 11 | 2.50 | 1 | 1 |
| sourceltg | 3 | 10.70 | 1 | 2 | 0 |
| trevl | 19 | 10.60 | 1.70 | 7 | 3 |
| starrylightssupport | 20 | 9.30 | 1.90 | 7 | 2 |

### Q-65_results.md

# Q-65 Results — Savoy House Lighting (shl, org_id=41)
- **Query**: Q-65 — Selling vs Admin Time Ratio
- **Period**: LTM (2025-06-17 to 2026-06-17)
- **Row count**: 20
- **Run date**: 2026-06-17


| rep | total_events | selling_events | admin_events | selling_pct | admin_pct |
| --- | --- | --- | --- | --- | --- |
| bbuntz | 340 | 280 | 60 | 82.40 | 17.60 |
| sourceltg | 45 | 37 | 8 | 82.20 | 17.80 |
| adams | 27 | 22 | 5 | 81.50 | 18.50 |
| stevens | 261 | 174 | 87 | 66.70 | 33.30 |
| grillocs | 516 | 329 | 187 | 63.80 | 36.20 |
| shellym | 968 | 612 | 356 | 63.20 | 36.80 |
| marym | 517 | 319 | 198 | 61.70 | 38.30 |
| starrylightssupport | 316 | 190 | 126 | 60.10 | 39.90 |
| dakotaluxeco | 651 | 339 | 312 | 52.10 | 47.90 |
| bdobson | 153 | 78 | 75 | 51 | 49 |
| aminkhan | 34 | 16 | 18 | 47.10 | 52.90 |
| kelley | 641 | 299 | 342 | 46.60 | 53.40 |
| wfalk1 | 1,371 | 629 | 742 | 45.90 | 54.10 |
| larosa | 665 | 296 | 369 | 44.50 | 55.50 |
| cmagana | 48 | 20 | 28 | 41.70 | 58.30 |
| lbelesky | 268 | 108 | 160 | 40.30 | 59.70 |
| trevl | 236 | 92 | 144 | 39 | 61 |
| martinb | 44 | 17 | 27 | 38.60 | 61.40 |
| charliek | 142 | 54 | 88 | 38 | 62 |
| gpassmore | 118 | 43 | 75 | 36.40 | 63.60 |

### Q-70_results.md

(not present — file does not exist or is empty)

### showroom_scan_results.md

# Showroom Scan Results — Savoy House Lighting (shl, org_id=41)
- **Run date**: 2026-06-17
- **Total flagged**: 0
- **Aggregate GMV**: $0

| Rep Name | Orders | GMV | Source | Classification |
| --- | --- | --- | --- | --- |

**Note**: Pass 1b (non-person entity scan) requires agent review — not executed.

### user_group_mapping.md

# User Group Mapping — Savoy House Lighting (shl, org_id=41)
- **Run date**: 2026-06-17
- **Total Postgres users**: 2143
- **Matched to Mixpanel (Q-01 Step 1)**: 75 of 84 (89%)
- **Classification confidence**: LOW
- **Split available**: False

## Group Classification

| User Group (Admin Console) | Bucket | User Count |
| --- | --- | --- |
| Cust - DN - Freight | other | 518 |
| Cust - DN - FFA | other | 408 |
| Cust - DN - Discounts | other | 210 |
| Cust - Ferguson | other | 186 |
| Cust - DN - L1 - Discounts | other | 142 |
| Cust - DN - L1 - FFA | other | 117 |
| Cust - NSD - Freight | other | 111 |
| Sales Reps SH/Mer/L1 | field_rep | 90 |
| Cust - Wholesale - FFA - US | other | 72 |
| Cust - CDN - Freight | other | 53 |
| Cust - CDN - FFA | other | 46 |
| Cust - CDN - Discounts | other | 44 |
| Cust - eCommerce | other | 44 |
| Employees - SH (View All) | other | 26 |
| Cust - DN - L1 - Freight | other | 18 |
| Employees - Showroom | showroom | 10 |
| ADMIN | admin_internal | 8 |
| Cust - CDN - L1 - Discounts | other | 8 |
| Cust - Wholesale - Freight - CAN | other | 8 |
| z-SuperCat | admin_internal | 7 |
| Employees - SH (View All) | admin_internal | 6 |
| Sales Reps - Wholesale - SH/Mer/L1 | field_rep | 3 |
| Cust - NSD - FFA | other | 2 |
| Cust - CDN - L1 - FFA | other | 1 |
| Cust - eCommerce | admin_internal | 1 |
| z - Liquidation of Value Guide | other | 1 |
| z-Hide Prices | other | 1 |
| z-OrderXpert - Showroom | showroom | 1 |
| z-eOL Public Site - Savoy House | admin_internal | 1 |

## Aggregate Split

| Bucket | Users | Total Events | Event Share |
| --- | --- | --- | --- |
| field_rep | 62 | 108,291 | 93.2% |
| showroom | 1 | 35 | 0.0% |
| admin_internal | 7 | 635 | 0.5% |
| other | 5 | 7,264 | 6.2% |
