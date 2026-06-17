# Section 5 Context Bundle — Currey & Company (cci)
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

### Q-01_step1_results.md

# Q-01-S1 Results — Currey & Company (cci, org_id=161)
- **Query**: Q-01-S1 — Rep Behavioral Scorecard — Step 1 (Mixpanel)
- **Period**: LTM (2025-06-16 to 2026-06-16)
- **Row count**: 76
- **Run date**: 2026-06-16


| username | days_active | total_events | first_event | last_event | customer_targeting | select_a_customer | search_for_customer | product_discovery | search_products | filter_products | config_bundling | order_configured_item | view_kit | order_kit | presentation | email_item_info | create_pdf_catalog | share_my_list | information | view_library_entry | access_sales_portal | view_my_list | create_my_list | edit_my_list | view_cust_favorites | view_ipad_orders | submit_order |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| staciebaker | 394 | 15,536 | 2024-11-01 00:06 | 2026-06-14 23:39 | 3,782 | 964 | 2,818 | 4,083 | 4,022 | 61 | 0 | 0 | 0 | 0 | 239 | 64 | 175 | 0 | 299 | 289 | 7 | 142 | 0 | 0 | 32 | 78 | 439 |
| ripnance | 394 | 12,358 | 2024-11-04 09:17 | 2026-06-15 19:21 | 4,073 | 1,148 | 2,925 | 3,282 | 3,246 | 36 | 0 | 0 | 0 | 0 | 57 | 5 | 52 | 0 | 76 | 69 | 17 | 107 | 0 | 2 | 23 | 48 | 525 |
| sglosson | 330 | 9,190 | 2024-11-01 07:58 | 2026-05-27 16:43 | 5,092 | 954 | 4,138 | 2,025 | 2,014 | 11 | 0 | 0 | 0 | 0 | 6 | 5 | 1 | 0 | 110 | 71 | 37 | 4 | 0 | 0 | 6 | 13 | 422 |
| mindymcentire | 417 | 7,958 | 2024-11-01 15:13 | 2026-06-15 15:43 | 2,460 | 867 | 1,593 | 2,479 | 2,390 | 89 | 0 | 0 | 0 | 0 | 68 | 68 | 0 | 0 | 47 | 45 | 13 | 0 | 0 | 0 | 10 | 71 | 251 |
| carriehaymore | 357 | 7,669 | 2024-11-04 07:27 | 2026-06-15 10:04 | 2,950 | 739 | 2,211 | 2,214 | 2,212 | 2 | 0 | 0 | 0 | 0 | 25 | 0 | 25 | 0 | 183 | 183 | 4 | 43 | 0 | 0 | 1 | 13 | 332 |
| lesleyblair | 359 | 7,514 | 2024-11-01 12:48 | 2026-06-15 17:32 | 2,574 | 748 | 1,826 | 2,745 | 2,683 | 62 | 0 | 0 | 0 | 0 | 79 | 1 | 78 | 0 | 145 | 134 | 13 | 1 | 0 | 0 | 6 | 30 | 254 |
| vivimiraculmer | 227 | 6,865 | 2024-11-01 10:39 | 2026-06-13 10:35 | 1,486 | 388 | 1,098 | 2,214 | 2,158 | 56 | 0 | 0 | 0 | 0 | 77 | 2 | 73 | 2 | 7 | 6 | 11 | 207 | 0 | 0 | 15 | 39 | 26 |
| ccdallasshowroom | 315 | 6,617 | 2025-02-11 12:45 | 2026-06-15 13:57 | 2,929 | 677 | 2,252 | 1,442 | 1,434 | 8 | 0 | 0 | 0 | 0 | 35 | 15 | 20 | 0 | 117 | 108 | 9 | 1 | 0 | 0 | 5 | 11 | 540 |
| stewhaviland | 335 | 6,563 | 2024-11-01 10:18 | 2026-06-15 10:18 | 2,459 | 659 | 1,800 | 1,589 | 1,576 | 13 | 0 | 0 | 0 | 0 | 55 | 40 | 14 | 1 | 164 | 114 | 10 | 139 | 0 | 0 | 6 | 10 | 241 |
| rgould | 390 | 6,321 | 2024-11-01 16:36 | 2026-06-15 14:46 | 2,216 | 664 | 1,552 | 1,971 | 1,944 | 27 | 0 | 0 | 0 | 0 | 174 | 104 | 69 | 1 | 142 | 125 | 2 | 13 | 0 | 0 | 132 | 54 | 207 |
| kinshasafloyd | 369 | 5,883 | 2024-11-02 13:50 | 2026-06-12 14:30 | 1,947 | 698 | 1,249 | 1,667 | 1,648 | 19 | 0 | 0 | 0 | 0 | 47 | 2 | 45 | 0 | 95 | 93 | 8 | 61 | 0 | 1 | 66 | 26 | 197 |
| pattymiller | 304 | 5,288 | 2024-11-01 16:48 | 2026-06-15 16:09 | 2,649 | 513 | 2,136 | 851 | 732 | 119 | 0 | 0 | 0 | 0 | 36 | 0 | 36 | 0 | 9 | 9 | 7 | 0 | 0 | 0 | 2 | 5 | 158 |
| timshelton | 401 | 5,211 | 2024-11-01 06:32 | 2026-06-15 13:52 | 2,678 | 787 | 1,891 | 739 | 700 | 39 | 0 | 0 | 0 | 0 | 14 | 9 | 5 | 0 | 18 | 14 | 7 | 0 | 0 | 0 | 70 | 6 | 24 |
| russjones | 401 | 4,967 | 2024-11-01 07:29 | 2026-06-15 16:08 | 1,979 | 763 | 1,216 | 1,054 | 1,053 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 6 | 229 |
| margarethemartin | 264 | 4,706 | 2024-11-01 09:28 | 2026-06-10 09:03 | 1,745 | 401 | 1,344 | 1,663 | 1,660 | 3 | 0 | 0 | 0 | 0 | 6 | 3 | 3 | 0 | 67 | 51 | 16 | 5 | 0 | 1 | 8 | 9 | 235 |
| ccatlantashowroom | 198 | 4,110 | 2025-05-30 11:04 | 2026-06-15 14:10 | 2,016 | 308 | 1,708 | 737 | 735 | 2 | 0 | 0 | 0 | 0 | 45 | 10 | 31 | 4 | 173 | 126 | 37 | 67 | 0 | 0 | 5 | 26 | 132 |
| sandynakatsu | 74 | 3,704 | 2024-11-01 12:54 | 2026-04-23 10:16 | 957 | 266 | 691 | 1,852 | 1,780 | 72 | 0 | 0 | 0 | 0 | 23 | 0 | 21 | 2 | 14 | 14 | 5 | 49 | 0 | 0 | 7 | 27 | 5 |
| korison | 309 | 3,569 | 2024-11-01 14:38 | 2026-06-15 12:44 | 1,158 | 362 | 796 | 1,067 | 1,061 | 6 | 0 | 0 | 0 | 0 | 2 | 2 | 0 | 0 | 13 | 13 | 0 | 52 | 0 | 0 | 3 | 8 | 201 |
| jodieveeder | 260 | 3,568 | 2024-11-01 10:10 | 2026-06-15 17:12 | 1,438 | 311 | 1,127 | 864 | 850 | 14 | 0 | 0 | 0 | 0 | 13 | 5 | 7 | 1 | 145 | 136 | 19 | 42 | 0 | 1 | 2 | 11 | 121 |
| bettyrobbins | 189 | 3,385 | 2024-11-01 07:42 | 2026-06-14 10:55 | 1,762 | 257 | 1,505 | 695 | 631 | 64 | 0 | 0 | 0 | 0 | 5 | 3 | 2 | 0 | 76 | 72 | 16 | 0 | 0 | 0 | 0 | 3 | 131 |
| staceychiavetta | 229 | 3,213 | 2024-11-01 12:58 | 2026-06-15 20:28 | 1,366 | 434 | 932 | 859 | 859 | 0 | 0 | 0 | 0 | 0 | 1 | 1 | 0 | 0 | 35 | 35 | 3 | 1 | 0 | 0 | 0 | 11 | 283 |
| tannerg | 278 | 3,063 | 2024-11-01 11:56 | 2026-06-15 15:38 | 761 | 263 | 498 | 918 | 901 | 17 | 0 | 0 | 0 | 0 | 60 | 22 | 38 | 0 | 67 | 66 | 0 | 33 | 0 | 3 | 35 | 9 | 106 |
| joaniemartin | 198 | 3,036 | 2024-11-01 10:42 | 2026-06-08 14:54 | 1,302 | 339 | 963 | 740 | 731 | 9 | 0 | 0 | 0 | 0 | 4 | 2 | 0 | 2 | 12 | 12 | 5 | 2 | 0 | 0 | 10 | 21 | 225 |
| michaelmosko | 198 | 2,726 | 2024-11-01 11:43 | 2026-06-15 15:48 | 1,197 | 270 | 927 | 680 | 680 | 0 | 0 | 0 | 0 | 0 | 1 | 1 | 0 | 0 | 49 | 46 | 4 | 4 | 0 | 0 | 0 | 4 | 220 |
| shephallijain | 180 | 2,653 | 2024-11-01 09:50 | 2026-06-15 16:45 | 874 | 282 | 592 | 862 | 825 | 37 | 0 | 0 | 0 | 0 | 39 | 1 | 35 | 3 | 1 | 1 | 8 | 12 | 0 | 0 | 0 | 2 | 222 |
| marymiller | 163 | 2,640 | 2024-11-01 10:33 | 2026-06-15 17:03 | 1,454 | 276 | 1,178 | 390 | 389 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 7 | 7 | 5 | 0 | 0 | 0 | 7 | 58 | 201 |
| cindyr | 299 | 2,556 | 2024-11-01 09:42 | 2026-06-12 12:11 | 386 | 327 | 59 | 808 | 805 | 3 | 0 | 0 | 0 | 0 | 107 | 84 | 22 | 1 | 103 | 57 | 4 | 28 | 0 | 0 | 3 | 5 | 24 |
| robnance | 198 | 2,300 | 2024-11-11 12:53 | 2026-06-15 15:47 | 811 | 250 | 561 | 734 | 693 | 41 | 0 | 0 | 0 | 0 | 7 | 7 | 0 | 0 | 27 | 20 | 8 | 0 | 0 | 0 | 7 | 18 | 116 |
| nicolecasanova | 83 | 1,701 | 2024-11-04 13:34 | 2026-06-11 12:07 | 252 | 113 | 139 | 1,076 | 1,050 | 26 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 19 | 18 | 1 | 0 | 0 | 0 | 5 | 1 | 1 |
| leekram | 206 | 1,621 | 2024-11-01 12:24 | 2026-06-15 18:38 | 307 | 107 | 200 | 466 | 449 | 17 | 0 | 0 | 0 | 0 | 28 | 3 | 24 | 1 | 3 | 3 | 3 | 24 | 0 | 0 | 1 | 3 | 55 |
| nancyhubbard | 203 | 1,613 | 2024-11-01 10:28 | 2026-06-15 16:32 | 331 | 88 | 243 | 111 | 111 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 475 | 226 | 0 | 0 | 0 | 0 | 2 | 1 | 49 |
| brigettefontenot | 138 | 1,560 | 2024-11-02 16:24 | 2026-06-10 10:13 | 413 | 116 | 297 | 501 | 491 | 5 | 0 | 0 | 0 | 0 | 20 | 12 | 7 | 1 | 32 | 31 | 12 | 9 | 0 | 0 | 3 | 15 | 19 |
| kristinireland | 67 | 1,436 | 2024-11-14 13:48 | 2026-06-04 21:23 | 212 | 84 | 128 | 151 | 122 | 29 | 0 | 0 | 0 | 0 | 42 | 30 | 12 | 0 | 0 | 0 | 0 | 80 | 0 | 0 | 35 | 6 | 18 |
| cchighpointshowroom | 61 | 1,309 | 2025-07-21 10:46 | 2026-06-11 11:28 | 153 | 36 | 117 | 715 | 708 | 7 | 0 | 0 | 0 | 0 | 9 | 0 | 9 | 0 | 51 | 49 | 1 | 21 | 0 | 0 | 0 | 8 | 13 |
| lorimccarver | 62 | 1,257 | 2024-11-01 09:59 | 2025-02-07 11:09 | 664 | 133 | 531 | 220 | 220 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 1 | 113 |
| allanotto | 80 | 1,188 | 2025-01-07 13:59 | 2026-06-05 16:35 | 439 | 114 | 325 | 104 | 55 | 49 | 0 | 0 | 0 | 0 | 50 | 44 | 5 | 1 | 21 | 19 | 8 | 3 | 0 | 0 | 17 | 43 | 3 |
| deborahwilson | 95 | 1,134 | 2025-06-02 15:14 | 2026-06-10 19:06 | 530 | 139 | 391 | 224 | 214 | 10 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 8 | 8 | 11 | 0 | 0 | 0 | 1 | 9 | 25 |
| ornellaavakian | 55 | 977 | 2024-12-05 23:13 | 2026-06-04 13:59 | 200 | 73 | 127 | 453 | 442 | 11 | 0 | 0 | 0 | 0 | 15 | 5 | 10 | 0 | 5 | 5 | 0 | 0 | 0 | 0 | 7 | 3 | 33 |
| bobulrich | 34 | 961 | 2024-12-02 15:32 | 2026-04-17 16:07 | 379 | 37 | 342 | 224 | 172 | 52 | 0 | 0 | 0 | 0 | 20 | 11 | 6 | 3 | 6 | 6 | 16 | 11 | 0 | 1 | 7 | 13 | 0 |
| remillardjess | 70 | 833 | 2025-10-09 13:25 | 2026-06-15 17:41 | 244 | 63 | 181 | 232 | 219 | 13 | 0 | 0 | 0 | 0 | 7 | 5 | 1 | 1 | 1 | 1 | 6 | 15 | 0 | 0 | 18 | 15 | 22 |
| pgould | 103 | 832 | 2024-11-11 16:10 | 2026-06-11 10:57 | 268 | 91 | 177 | 222 | 219 | 3 | 0 | 0 | 0 | 0 | 7 | 7 | 0 | 0 | 11 | 10 | 1 | 2 | 0 | 0 | 9 | 2 | 51 |
| nataliemurphy | 40 | 827 | 2026-01-07 16:35 | 2026-06-05 13:50 | 312 | 85 | 227 | 256 | 247 | 9 | 0 | 0 | 0 | 0 | 26 | 1 | 25 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 1 | 2 | 21 |
| careyyount | 69 | 772 | 2024-11-01 14:28 | 2025-05-29 15:39 | 344 | 90 | 254 | 175 | 174 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 23 | 22 | 1 | 0 | 0 | 0 | 0 | 11 | 21 |
| bethcousins | 26 | 726 | 2024-11-04 17:16 | 2026-06-08 17:25 | 122 | 24 | 98 | 190 | 184 | 6 | 0 | 0 | 0 | 0 | 7 | 5 | 2 | 0 | 17 | 11 | 8 | 5 | 0 | 0 | 1 | 9 | 6 |
| meenabowser | 66 | 716 | 2024-11-04 16:54 | 2026-03-21 07:11 | 212 | 58 | 154 | 119 | 118 | 1 | 0 | 0 | 0 | 0 | 33 | 22 | 11 | 0 | 23 | 23 | 2 | 48 | 0 | 0 | 4 | 7 | 0 |
| elizabrantley | 67 | 619 | 2024-11-05 09:37 | 2025-07-15 18:51 | 323 | 87 | 236 | 108 | 108 | 0 | 0 | 0 | 0 | 0 | 3 | 3 | 0 | 0 | 1 | 1 | 0 | 2 | 0 | 0 | 0 | 0 | 37 |
| chloelester | 50 | 310 | 2024-11-11 11:57 | 2025-07-10 13:42 | 15 | 3 | 12 | 58 | 45 | 13 | 0 | 0 | 0 | 0 | 5 | 1 | 4 | 0 | 62 | 61 | 0 | 7 | 0 | 1 | 0 | 0 | 0 |
| lisamcwilliams | 41 | 257 | 2025-01-09 12:33 | 2026-01-07 15:50 | 100 | 18 | 82 | 55 | 54 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 2 | 2 | 3 | 0 | 0 | 0 | 1 | 3 | 0 |
| alexsislopez | 12 | 250 | 2026-06-01 14:41 | 2026-06-15 19:37 | 148 | 28 | 120 | 45 | 45 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 20 |
| andreacombet | 35 | 236 | 2024-11-13 10:15 | 2026-04-15 17:25 | 21 | 6 | 15 | 56 | 42 | 13 | 0 | 0 | 0 | 0 | 7 | 6 | 1 | 0 | 29 | 28 | 0 | 4 | 0 | 0 | 0 | 0 | 0 |
| sherrij | 31 | 164 | 2024-11-09 11:32 | 2026-04-16 10:20 | 45 | 17 | 28 | 58 | 58 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| leighjanko | 32 | 162 | 2024-11-13 20:45 | 2026-03-09 08:02 | 27 | 11 | 16 | 48 | 48 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 8 | 5 | 5 | 0 | 0 | 0 | 0 | 1 | 0 |
| richardpenna | 24 | 138 | 2025-03-05 13:21 | 2026-06-02 18:06 | 14 | 3 | 11 | 22 | 22 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 40 | 30 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| kyla | 12 | 117 | 2025-09-23 15:48 | 2026-05-22 12:19 | 50 | 11 | 39 | 10 | 10 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| kerrishay | 12 | 116 | 2024-11-05 08:40 | 2025-09-17 12:52 | 14 | 5 | 9 | 9 | 9 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 50 | 50 | 2 | 1 | 0 | 0 | 0 | 1 | 0 |
| tracyleskauskas | 20 | 102 | 2025-01-17 19:37 | 2026-01-07 00:35 | 5 | 5 | 0 | 9 | 8 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 28 | 27 | 10 | 0 | 0 | 0 | 0 | 1 | 2 |
| royhinze | 30 | 94 | 2024-12-13 14:35 | 2026-02-11 15:11 | 17 | 14 | 3 | 6 | 6 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 1 | 0 |
| davidbartucci | 9 | 91 | 2024-11-04 16:28 | 2024-12-20 13:31 | 41 | 7 | 34 | 18 | 17 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 6 |
| mgamboa1 | 2 | 84 | 2025-10-08 17:30 | 2025-10-15 01:55 | 19 | 7 | 12 | 48 | 48 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 0 |
| kristasonnier | 1 | 79 | 2025-05-21 09:26 | 2025-05-21 15:31 | 30 | 5 | 25 | 4 | 1 | 3 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 23 | 23 | 1 | 2 | 0 | 0 | 0 | 2 | 0 |
| juliapeterson | 5 | 46 | 2025-08-15 13:29 | 2026-04-18 14:14 | 1 | 1 | 0 | 4 | 1 | 3 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| annahudson | 5 | 44 | 2025-03-06 11:05 | 2026-02-25 09:55 | 10 | 3 | 7 | 3 | 3 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 13 | 13 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| kellyfox | 6 | 43 | 2024-11-08 13:50 | 2025-03-05 16:18 | 14 | 5 | 9 | 15 | 15 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 3 |
| swt | 8 | 38 | 2024-11-13 09:02 | 2025-06-18 06:27 | 0 | 0 | 0 | 10 | 0 | 10 | 0 | 0 | 0 | 0 | 2 | 1 | 1 | 0 | 5 | 4 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| lujahfontaine | 5 | 32 | 2026-04-14 10:44 | 2026-05-21 13:07 | 7 | 3 | 4 | 1 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 3 | 0 |
| alexsislopez@gmail.com | 1 | 26 | 2026-06-01 14:33 | 2026-06-01 15:50 | 18 | 3 | 15 | 3 | 3 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 2 |
| troyhewett | 5 | 26 | 2024-11-06 13:23 | 2024-12-11 15:10 | 0 | 0 | 0 | 5 | 3 | 2 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| janciecampbell | 3 | 21 | 2024-12-06 15:17 | 2025-11-10 00:53 | 1 | 1 | 0 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 11 | 9 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| jonv | 7 | 16 | 2025-01-06 14:47 | 2026-01-06 14:55 | 0 | 0 | 0 | 1 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| brentsanders | 2 | 8 | 2026-02-26 16:45 | 2026-02-28 12:25 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| mridge | 1 | 6 | 2024-11-12 11:21 | 2024-11-12 12:54 | 0 | 0 | 0 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| brucew | 1 | 5 | 2026-05-22 12:05 | 2026-05-22 12:10 | 0 | 0 | 0 | 3 | 3 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| chuck-user | 2 | 4 | 2024-11-13 12:57 | 2025-06-27 22:26 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| shelbykramlich | 1 | 2 | 2024-11-05 16:06 | 2024-11-05 16:09 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| kylor_johnson | 1 | 2 | 2025-12-23 22:12 | 2025-12-23 22:14 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| cariegorkos | 1 | 1 | 2025-03-07 15:20 | 2025-03-07 15:20 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |

### Q-01_step2_results.md

# Q-01-S2 Results — Currey & Company (cci, org_id=161)
- **Query**: Q-01-S2 — Rep Behavioral Scorecard — Step 2 (Orders)
- **Period**: LTM (2025-06-16 to 2026-06-16)
- **Row count**: 43
- **Run date**: 2026-06-16


| rep_name | total_orders | total_gmv | avg_order_value | unique_customers |
| --- | --- | --- | --- | --- |
| Stacie Baker | 284 | $761,261 | $2,680 | 130 |
| CC Dallas Showroom | 407 | $725,284 | $1,782 | 206 |
| Rip Nance | 328 | $558,907 | $1,704 | 88 |
| Lesley Blair | 179 | $471,030 | $2,631 | 95 |
| Sandy Glosson | 235 | $433,574 | $1,845 | 67 |
| Carrie Haymore | 187 | $403,973 | $2,160 | 68 |
| Atlanta Showroom | 119 | $403,695 | $3,392 | 70 |
| Margarethe Martin | 159 | $365,244 | $2,297 | 63 |
| Stacey Chiavetta | 175 | $317,861 | $1,816 | 79 |
| Shephalli Jain | 104 | $307,042 | $2,952 | 76 |
| Kinshasa Floyd | 111 | $294,091 | $2,649 | 65 |
| Russ Jones | 131 | $280,757 | $2,143 | 64 |
| Michael  Mosko | 133 | $279,647 | $2,103 | 56 |
| Joanie Martin | 146 | $275,393 | $1,886 | 84 |
| Randy Gould | 121 | $264,577 | $2,187 | 53 |
| Mindy McEntire | 142 | $264,256 | $1,861 | 48 |
| Stewart Haviland | 130 | $249,771 | $1,921 | 73 |
| Betty Robbins | 82 | $225,963 | $2,756 | 57 |
| Rob Nance | 83 | $209,532 | $2,524 | 48 |
| Kristy Orison | 118 | $188,118 | $1,594 | 40 |
| Mary Miller | 108 | $160,572 | $1,487 | 37 |
| Patty Miller | 92 | $158,494 | $1,723 | 22 |
| Tanner Gould | 57 | $137,780 | $2,417 | 36 |
| Jodie Veeder | 66 | $135,271 | $2,050 | 42 |
| Highpoint Showroom | 13 | $83,644 | $6,434 | 10 |
| Nancy Hubbard | 31 | $60,789 | $1,961 | 23 |
| Lee Kram | 32 | $54,711 | $1,710 | 19 |
| Natalie Murphy | 22 | $45,466 | $2,067 | 16 |
| Penny Gould | 31 | $45,226 | $1,459 | 18 |
| Ornella Avakian | 18 | $44,828 | $2,490 | 12 |
| Deborah Wilson | 25 | $43,161 | $1,726 | 21 |
| Vivi Mira-Culmer | 11 | $42,599 | $3,873 | 10 |
| Kristin Ireland | 12 | $40,756 | $3,396 | 10 |
| Brigette Fontenot | 8 | $38,854 | $4,857 | 8 |
| Jess Remillard | 25 | $38,098 | $1,524 | 9 |
| Alexsis Lopez | 20 | $36,480 | $1,824 | 18 |
| Sandy Nakatsu | 4 | $33,186 | $8,296 | 4 |
| Beth Cousins | 4 | $24,824 | $6,206 | 4 |
| Tim Shelton | 12 | $23,287 | $1,941 | 10 |
| Cindy Rogers | 15 | $22,701 | $1,513 | 8 |
| Nicole Casanova | 1 | $2,039 | $2,039 | 1 |
| Eliza Brantley | 1 | $890 | $890 | 1 |
| Allan Otto | 1 | $594 | $594 | 1 |

### Q-04_results.md

# Q-04 Results — Currey & Company (cci, org_id=161)
- **Query**: Q-04 — Non-Selling User Role Classification
- **Period**: LTM (2025-06-16 to 2026-06-16)
- **Row count**: 76
- **Run date**: 2026-06-16


| username | days_active | total_events | submit_order | search_products | view_library_entry | library_emails | create_pdf_catalog | data_exports | access_sales_portal | my_list_activity | classified_role |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| staciebaker | 394 | 15,536 | 439 | 4,022 | 289 | 10 | 175 | 0 | 7 | 142 | Selling Rep |
| ripnance | 394 | 12,358 | 525 | 3,246 | 69 | 7 | 52 | 0 | 17 | 109 | Selling Rep |
| sglosson | 330 | 9,190 | 422 | 2,014 | 71 | 39 | 1 | 0 | 37 | 4 | Selling Rep |
| mindymcentire | 417 | 7,958 | 251 | 2,390 | 45 | 2 | 0 | 0 | 13 | 0 | Selling Rep |
| carriehaymore | 357 | 7,669 | 332 | 2,212 | 183 | 0 | 25 | 0 | 4 | 43 | Selling Rep |
| lesleyblair | 359 | 7,514 | 254 | 2,683 | 134 | 11 | 78 | 0 | 13 | 1 | Selling Rep |
| vivimiraculmer | 227 | 6,865 | 26 | 2,158 | 6 | 1 | 73 | 0 | 11 | 207 | Selling Rep |
| ccdallasshowroom | 315 | 6,617 | 540 | 1,434 | 108 | 9 | 20 | 0 | 9 | 1 | Selling Rep |
| stewhaviland | 335 | 6,563 | 241 | 1,576 | 114 | 50 | 14 | 0 | 10 | 139 | Selling Rep |
| rgould | 390 | 6,321 | 207 | 1,944 | 125 | 17 | 69 | 0 | 2 | 13 | Selling Rep |
| kinshasafloyd | 369 | 5,883 | 197 | 1,648 | 93 | 2 | 45 | 0 | 8 | 62 | Selling Rep |
| pattymiller | 304 | 5,288 | 158 | 732 | 9 | 0 | 36 | 0 | 7 | 0 | Selling Rep |
| timshelton | 401 | 5,211 | 24 | 700 | 14 | 4 | 5 | 0 | 7 | 0 | Selling Rep |
| russjones | 401 | 4,967 | 229 | 1,053 | 0 | 0 | 0 | 0 | 0 | 0 | Selling Rep |
| margarethemartin | 264 | 4,706 | 235 | 1,660 | 51 | 16 | 3 | 0 | 16 | 6 | Selling Rep |
| ccatlantashowroom | 198 | 4,110 | 132 | 735 | 126 | 47 | 31 | 0 | 37 | 67 | Selling Rep |
| sandynakatsu | 74 | 3,704 | 5 | 1,780 | 14 | 0 | 21 | 0 | 5 | 49 | Selling Rep |
| korison | 309 | 3,569 | 201 | 1,061 | 13 | 0 | 0 | 0 | 0 | 52 | Selling Rep |
| jodieveeder | 260 | 3,568 | 121 | 850 | 136 | 9 | 7 | 0 | 19 | 43 | Selling Rep |
| bettyrobbins | 189 | 3,385 | 131 | 631 | 72 | 4 | 2 | 0 | 16 | 0 | Selling Rep |
| staceychiavetta | 229 | 3,213 | 283 | 859 | 35 | 0 | 0 | 0 | 3 | 1 | Selling Rep |
| tannerg | 278 | 3,063 | 106 | 901 | 66 | 1 | 38 | 0 | 0 | 36 | Selling Rep |
| joaniemartin | 198 | 3,036 | 225 | 731 | 12 | 0 | 0 | 0 | 5 | 2 | Selling Rep |
| michaelmosko | 198 | 2,726 | 220 | 680 | 46 | 3 | 0 | 0 | 4 | 4 | Selling Rep |
| shephallijain | 180 | 2,653 | 222 | 825 | 1 | 0 | 35 | 0 | 8 | 12 | Selling Rep |
| marymiller | 163 | 2,640 | 201 | 389 | 7 | 0 | 0 | 0 | 5 | 0 | Selling Rep |
| cindyr | 299 | 2,556 | 24 | 805 | 57 | 46 | 22 | 0 | 4 | 28 | Selling Rep |
| robnance | 198 | 2,300 | 116 | 693 | 20 | 7 | 0 | 0 | 8 | 0 | Selling Rep |
| nicolecasanova | 83 | 1,701 | 1 | 1,050 | 18 | 1 | 0 | 0 | 1 | 0 | Sales Support/Inside Sales |
| leekram | 206 | 1,621 | 55 | 449 | 3 | 0 | 24 | 0 | 3 | 24 | Selling Rep |
| nancyhubbard | 203 | 1,613 | 49 | 111 | 226 | 249 | 0 | 0 | 0 | 0 | Selling Rep |
| brigettefontenot | 138 | 1,560 | 19 | 491 | 31 | 1 | 7 | 0 | 12 | 9 | Selling Rep |
| kristinireland | 67 | 1,436 | 18 | 122 | 0 | 0 | 12 | 0 | 0 | 80 | Selling Rep |
| cchighpointshowroom | 61 | 1,309 | 13 | 708 | 49 | 2 | 9 | 0 | 1 | 21 | Selling Rep |
| lorimccarver | 62 | 1,257 | 113 | 220 | 0 | 0 | 0 | 0 | 1 | 0 | Selling Rep |
| allanotto | 80 | 1,188 | 3 | 55 | 19 | 2 | 5 | 0 | 8 | 3 | Selling Rep |
| deborahwilson | 95 | 1,134 | 25 | 214 | 8 | 0 | 0 | 0 | 11 | 0 | Selling Rep |
| ornellaavakian | 55 | 977 | 33 | 442 | 5 | 0 | 10 | 0 | 0 | 0 | Selling Rep |
| bobulrich | 34 | 961 | 0 | 172 | 6 | 0 | 6 | 0 | 16 | 12 | Sales Support/Inside Sales |
| remillardjess | 70 | 833 | 22 | 219 | 1 | 0 | 1 | 0 | 6 | 15 | Selling Rep |
| pgould | 103 | 832 | 51 | 219 | 10 | 1 | 0 | 0 | 1 | 2 | Selling Rep |
| nataliemurphy | 40 | 827 | 21 | 247 | 0 | 0 | 25 | 0 | 1 | 0 | Selling Rep |
| careyyount | 69 | 772 | 21 | 174 | 22 | 1 | 0 | 0 | 1 | 0 | Selling Rep |
| bethcousins | 26 | 726 | 6 | 184 | 11 | 6 | 2 | 0 | 8 | 5 | Selling Rep |
| meenabowser | 66 | 716 | 0 | 118 | 23 | 0 | 11 | 0 | 2 | 48 | Sales Support/Inside Sales |
| elizabrantley | 67 | 619 | 37 | 108 | 1 | 0 | 0 | 0 | 0 | 2 | Selling Rep |
| chloelester | 50 | 310 | 0 | 45 | 61 | 1 | 4 | 0 | 0 | 8 | Low-Activity User |
| lisamcwilliams | 41 | 257 | 0 | 54 | 2 | 0 | 0 | 0 | 3 | 0 | Low-Activity User |
| alexsislopez | 12 | 250 | 20 | 45 | 0 | 0 | 0 | 0 | 0 | 0 | Selling Rep |
| andreacombet | 35 | 236 | 0 | 42 | 28 | 1 | 1 | 0 | 0 | 4 | Low-Activity User |
| sherrij | 31 | 164 | 0 | 58 | 0 | 0 | 0 | 0 | 0 | 0 | Low-Activity User |
| leighjanko | 32 | 162 | 0 | 48 | 5 | 3 | 0 | 0 | 5 | 0 | Low-Activity User |
| richardpenna | 24 | 138 | 0 | 22 | 30 | 10 | 0 | 0 | 0 | 0 | Inactive |
| kyla | 12 | 117 | 0 | 10 | 0 | 0 | 0 | 0 | 0 | 0 | Inactive |
| kerrishay | 12 | 116 | 0 | 9 | 50 | 0 | 0 | 0 | 2 | 1 | Inactive |
| tracyleskauskas | 20 | 102 | 2 | 8 | 27 | 1 | 0 | 0 | 10 | 0 | Inactive |
| royhinze | 30 | 94 | 0 | 6 | 0 | 0 | 0 | 0 | 2 | 0 | Inactive |
| davidbartucci | 9 | 91 | 6 | 17 | 0 | 0 | 0 | 0 | 0 | 0 | Selling Rep |
| mgamboa1 | 2 | 84 | 0 | 48 | 0 | 0 | 0 | 0 | 0 | 0 | Inactive |
| kristasonnier | 1 | 79 | 0 | 1 | 23 | 0 | 0 | 0 | 1 | 2 | Inactive |
| juliapeterson | 5 | 46 | 0 | 1 | 0 | 0 | 0 | 0 | 1 | 0 | Inactive |
| annahudson | 5 | 44 | 0 | 3 | 13 | 0 | 0 | 0 | 2 | 0 | Inactive |
| kellyfox | 6 | 43 | 3 | 15 | 0 | 0 | 0 | 0 | 0 | 0 | Selling Rep |
| swt | 8 | 38 | 0 | 0 | 4 | 1 | 1 | 0 | 1 | 0 | Inactive |
| lujahfontaine | 5 | 32 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | Inactive |
| troyhewett | 5 | 26 | 0 | 3 | 1 | 0 | 0 | 0 | 0 | 0 | Inactive |
| alexsislopez@gmail.com | 1 | 26 | 2 | 3 | 0 | 0 | 0 | 0 | 0 | 0 | Inactive |
| janciecampbell | 3 | 21 | 0 | 1 | 9 | 2 | 0 | 0 | 0 | 0 | Inactive |
| jonv | 7 | 16 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 0 | Inactive |
| brentsanders | 2 | 8 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | Inactive |
| mridge | 1 | 6 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | Inactive |
| brucew | 1 | 5 | 0 | 3 | 0 | 0 | 0 | 0 | 0 | 0 | Inactive |
| chuck-user | 2 | 4 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | Inactive |
| kylor_johnson | 1 | 2 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | Inactive |
| shelbykramlich | 1 | 2 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | Inactive |
| cariegorkos | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | Inactive |

### Q-05_results.md

# Q-05 Results — Currey & Company (cci, org_id=161)
- **Query**: Q-05 — Seat Utilization
- **Period**: LTM (2025-06-16 to 2026-06-16)
- **Row count**: 1
- **Run date**: 2026-06-16


| active_org_users | logged_in_90d | ordering_users_90d |
| --- | --- | --- |
| 72 | 51 | 37 |

### Q-06_results.md

# Q-06 Results — Currey & Company (cci, org_id=161)
- **Query**: Q-06 — Rep Engagement Trajectory
- **Period**: LTM (2025-06-16 to 2026-06-16)
- **Row count**: 58
- **Run date**: 2026-06-16


| rep_name | logins_prev_90d | logins_current_90d | login_change_pct | orders_prev_90d | orders_current_90d | order_change_pct | gmv_current_90d |
| --- | --- | --- | --- | --- | --- | --- | --- |
| CC Dallas Showroom | 110 | 89 | -19.10 | 81 | 106 | 30.90 | $199,791 |
| Stacie Baker | 80 | 116 | 45 | 65 | 77 | 18.50 | $158,715 |
| Stacey Chiavetta | 37 | 74 | 100 | 26 | 63 | 142.30 | $123,785 |
| Lesley Blair | 73 | 113 | 54.80 | 32 | 57 | 78.10 | $199,015 |
| Rip Nance | 122 | 146 | 19.70 | 84 | 56 | -33.30 | $107,908 |
| Sandy Glosson | 107 | 85 | -20.60 | 72 | 48 | -33.30 | $69,002 |
| Russ Jones | 103 | 109 | 5.80 | 27 | 43 | 59.30 | $134,030 |
| Joanie Martin | 24 | 46 | 91.70 | 23 | 38 | 65.20 | $72,448 |
| Shephalli Jain | 19 | 39 | 105.30 | 15 | 36 | 140 | $196,317 |
| Mindy McEntire | 139 | 126 | -9.40 | 26 | 36 | 38.50 | $58,088 |
| Kinshasa Floyd | 83 | 88 | 6 | 24 | 34 | 41.70 | $95,243 |
| Margarethe Martin | 58 | 38 | -34.50 | 48 | 33 | -31.30 | $66,627 |
| Stewart Haviland | 85 | 100 | 17.60 | 28 | 32 | 14.30 | $63,156 |
| Randy Gould | 132 | 137 | 3.80 | 25 | 32 | 28 | $61,785 |
| Michael  Mosko | 33 | 35 | 6.10 | 30 | 31 | 3.30 | $66,233 |
| Kristy Orison | 55 | 37 | -32.70 | 29 | 29 | 0 | $50,367 |
| Mary Miller | 21 | 25 | 19 | 27 | 29 | 7.40 | $40,132 |
| Carrie Haymore | 80 | 77 | -3.80 | 50 | 29 | -42 | $87,684 |
| Patty Miller | 43 | 58 | 34.90 | 13 | 28 | 115.40 | $60,892 |
| Atlanta Showroom | 72 | 71 | -1.40 | 36 | 23 | -36.10 | $93,804 |
| Rob Nance | 33 | 29 | -12.10 | 18 | 22 | 22.20 | $47,595 |
| Alexsis Lopez | 0 | 19 | — | 0 | 20 | — | $36,480 |
| Betty Robbins | 47 | 34 | -27.70 | 26 | 19 | -26.90 | $75,169 |
| Tanner Gould | 95 | 40 | -57.90 | 15 | 14 | -6.70 | $50,159 |
| Jess Remillard | 27 | 38 | 40.70 | 10 | 12 | 20 | $20,332 |
| Natalie Murphy | 28 | 16 | -42.90 | 11 | 11 | 0 | $27,952 |
| Lee Kram | 16 | 36 | 125 | 2 | 10 | 400 | $11,845 |
| Ornella Avakian | 6 | 10 | 66.70 | 0 | 10 | — | $20,524 |
| Jodie Veeder | 17 | 12 | -29.40 | 20 | 8 | -60 | $29,590 |
| Nancy Hubbard | 57 | 42 | -26.30 | 10 | 7 | -30 | $16,188 |
| Highpoint Showroom | 18 | 16 | -11.10 | 3 | 7 | 133.30 | $9,909 |
| Penny Gould | 17 | 10 | -41.20 | 5 | 5 | 0 | $2,900 |
| Brigette Fontenot | 15 | 36 | 140 | 1 | 5 | 400 | $20,672 |
| Deborah Wilson | 29 | 23 | -20.70 | 1 | 5 | 400 | $9,186 |
| Vivi Mira-Culmer | 37 | 56 | 51.40 | 1 | 5 | 400 | $10,980 |
| Tim Shelton | 115 | 106 | -7.80 | 5 | 2 | -60 | $980 |
| Beth Cousins | 9 | 5 | -44.40 | 2 | 2 | 0 | $14,406 |
| Kristin Ireland | 8 | 7 | -12.50 | 2 | 0 | -100 | $0 |
| Nicole Casanova | 11 | 11 | 0 | 1 | 0 | -100 | $0 |
| Sandy Nakatsu | 29 | 12 | -58.60 | 1 | 0 | -100 | $0 |
| Cindy Rogers | 83 | 53 | -36.10 | 6 | 0 | -100 | $0 |
| Bruce White | 0 | 1 | — | — | — | — | — |
| Brent Sanders | 3 | 0 | -100 | — | — | — | — |
| Kyla Bosch | 1 | 12 | 1,100 | — | — | — | — |
| Lujah Fontaine | 0 | 5 | — | — | — | — | — |
| Sherri Juhl | 2 | 1 | -50 | — | — | — | — |
| Meena Bowser | 7 | 1 | -85.70 | — | — | — | — |
| Allan Otto | 17 | 15 | -11.80 | — | — | — | — |
| Tracy Leskauskas | 1 | 0 | -100 | — | — | — | — |
| Anna Hudson | 2 | 0 | -100 | — | — | — | — |
| Bob Ulrich | 3 | 1 | -66.70 | — | — | — | — |
| Lisa McWilliams | 3 | 0 | -100 | — | — | — | — |
| Kylor  Johnson | 1 | 0 | -100 | — | — | — | — |
| Roy Hinze | 4 | 0 | -100 | — | — | — | — |
| Julia Peterson | 0 | 2 | — | — | — | — | — |
| Jon Vanderberg | 1 | 0 | -100 | — | — | — | — |
| Richard Pena | 4 | 5 | 25 | — | — | — | — |
| Andrea Combet | 6 | 1 | -83.30 | — | — | — | — |

### Q-18_results.md

(not present — file does not exist or is empty)

### Q-43_results.md

(not present — file does not exist or is empty)

### Q-43_step2_results.md

# Q-43-S2 Results — Currey & Company (cci, org_id=161)
- **Query**: Q-43-S2 — Territory — eCat Order Activity
- **Period**: LTM (2025-06-16 to 2026-06-16)
- **Row count**: 0
- **Run date**: 2026-06-16


*(No data returned)*

### Q-51_results.md

# Q-51 Results — Currey & Company (cci, org_id=161)
- **Query**: Q-51 — Rep-Level eCat Capture
- **Period**: LTM (2025-06-16 to 2026-06-16)
- **Row count**: 0
- **Run date**: 2026-06-16


*(No data returned)*

### Q-62_results.md

# Q-62 Results — Currey & Company (cci, org_id=161)
- **Query**: Q-62 — Product Launch Velocity by Rep
- **Period**: LTM (2025-06-16 to 2026-06-16)
- **Row count**: 20
- **Run date**: 2026-06-16


| rep_name | new_items_sold | total_new_items | adoption_pct | customers_buying_new | new_item_qty | new_item_revenue | orders_with_new_items |
| --- | --- | --- | --- | --- | --- | --- | --- |
| VIVI MIRA-CULMER | 175 | 369 | 47.40 | 48 | 398 | 257,050.30 | 71 |
| STACIE BAKER | 155 | 369 | 42 | 46 | 278 | 226,944.10 | 61 |
| RIP NANCE JR | 97 | 369 | 26.30 | 25 | 337 | 200,257.70 | 61 |
| BETTY ROBBINS | 100 | 369 | 27.10 | 45 | 170 | 135,327.84 | 54 |
| BRIGETTE FONTENOT | 71 | 369 | 19.20 | 29 | 184 | 114,974 | 39 |
| MARGARETHE MARTIN | 80 | 369 | 21.70 | 37 | 126 | 90,601.20 | 46 |
| JOANIE MARTIN | 90 | 369 | 24.40 | 35 | 144 | 82,114.40 | 37 |
| LESLEY BLAIR | 73 | 369 | 19.80 | 35 | 127 | 80,379.65 | 47 |
| ROB NANCE | 73 | 369 | 19.80 | 37 | 136 | 79,765.90 | 44 |
| RANDY GOULD | 92 | 369 | 24.90 | 18 | 170 | 79,510.98 | 26 |
| RICHARD PENA | 66 | 369 | 17.90 | 32 | 104 | 76,162.90 | 38 |
| STACEY CHIAVETTA | 51 | 369 | 13.80 | 24 | 77 | 63,818.20 | 29 |
| TIMOTHY K SHELTON | 79 | 369 | 21.40 | 29 | 125 | 61,796.56 | 37 |
| MELISSA DENTON | 42 | 369 | 11.40 | 13 | 54 | 60,685.20 | 16 |
| KINSHASA FLOYD | 80 | 369 | 21.70 | 23 | 121 | 60,593.59 | 30 |
| KRISTY ORISON | 67 | 369 | 18.20 | 12 | 83 | 51,529.55 | 14 |
| JODIE VEEDER | 63 | 369 | 17.10 | 18 | 92 | 51,041.83 | 20 |
| KRISTIN IRELAND-SAVA | 58 | 369 | 15.70 | 17 | 82 | 45,827.45 | 18 |
| RUSS JONES | 45 | 369 | 12.20 | 7 | 55 | 42,735 | 9 |
| CINDY ROGERS | 56 | 369 | 15.20 | 11 | 70 | 39,226.46 | 16 |

### Q-63_results.md

# Q-63 Results — Currey & Company (cci, org_id=161)
- **Query**: Q-63 — Presentation-to-Order Conversion
- **Period**: LTM (2025-06-16 to 2026-06-16)
- **Row count**: 20
- **Run date**: 2026-06-16


| rep | accounts_engaged | total_presentations | total_orders | order_rate_pct | conversion_rate_pct | total_searches | total_catalogs | total_emails |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| staciebaker | 49 | 1,247 | 45 | 91.80 | 3.60 | 1,170 | 74 | 3 |
| vivimiraculmer | 17 | 646 | 3 | 17.60 | 0.50 | 634 | 12 | 0 |
| rgould | 23 | 511 | 22 | 95.70 | 4.30 | 484 | 21 | 6 |
| lesleyblair | 40 | 505 | 42 | 105 | 8.30 | 475 | 30 | 0 |
| ripnance | 31 | 399 | 33 | 106.50 | 8.30 | 388 | 8 | 3 |
| carriehaymore | 16 | 264 | 15 | 93.80 | 5.70 | 264 | 0 | 0 |
| kinshasafloyd | 19 | 236 | 25 | 131.60 | 10.60 | 226 | 10 | 0 |
| mindymcentire | 15 | 196 | 21 | 140 | 10.70 | 190 | 0 | 6 |
| stewhaviland | 12 | 189 | 7 | 58.30 | 3.70 | 175 | 12 | 2 |
| timshelton | 10 | 160 | 1 | 10 | 0.60 | 160 | 0 | 0 |
| russjones | 16 | 157 | 25 | 156.30 | 15.90 | 157 | 0 | 0 |
| shephallijain | 18 | 144 | 20 | 111.10 | 13.90 | 142 | 2 | 0 |
| staceychiavetta | 19 | 142 | 38 | 200 | 26.80 | 142 | 0 | 0 |
| ccdallasshowroom | 21 | 124 | 53 | 252.40 | 42.70 | 124 | 0 | 0 |
| sglosson | 15 | 124 | 32 | 213.30 | 25.80 | 121 | 0 | 3 |
| joaniemartin | 17 | 110 | 10 | 58.80 | 9.10 | 110 | 0 | 0 |
| michaelmosko | 11 | 106 | 17 | 154.50 | 16 | 105 | 0 | 1 |
| pattymiller | 14 | 103 | 25 | 178.60 | 24.30 | 98 | 5 | 0 |
| korison | 12 | 96 | 21 | 175 | 21.90 | 96 | 0 | 0 |
| tannerg | 6 | 93 | 6 | 100 | 6.50 | 92 | 1 | 0 |

### Q-64_results.md

# Q-64 Results — Currey & Company (cci, org_id=161)
- **Query**: Q-64 — Rep Engagement vs Account Revenue
- **Period**: LTM (2025-06-16 to 2026-06-16)
- **Row count**: 20
- **Run date**: 2026-06-16


| rep | accounts_touched | avg_touches_per_account | avg_days_per_account | high_engagement_accounts | low_engagement_accounts |
| --- | --- | --- | --- | --- | --- |
| bethcousins | 3 | 61.70 | 1 | 3 | 0 |
| kristinireland | 4 | 39.30 | 1 | 2 | 0 |
| allanotto | 3 | 35.70 | 3.30 | 2 | 0 |
| staciebaker | 83 | 35.70 | 2 | 49 | 13 |
| vivimiraculmer | 38 | 32.30 | 1.40 | 15 | 12 |
| sandynakatsu | 4 | 30 | 2.50 | 2 | 2 |
| ripnance | 85 | 19.90 | 2.10 | 51 | 6 |
| meenabowser | 1 | 19 | 2 | 1 | 0 |
| kyla | 2 | 17.50 | 2.50 | 1 | 0 |
| brigettefontenot | 11 | 17 | 1.50 | 4 | 3 |
| cchighpointshowroom | 7 | 14.10 | 2.70 | 4 | 0 |
| carriehaymore | 44 | 13.60 | 1.70 | 22 | 8 |
| pattymiller | 25 | 13.10 | 2.90 | 12 | 7 |
| kinshasafloyd | 40 | 12.70 | 2 | 18 | 11 |
| marymiller | 21 | 12.70 | 2 | 16 | 1 |
| mindymcentire | 48 | 12.30 | 2.30 | 14 | 14 |
| lesleyblair | 75 | 12.20 | 1.80 | 34 | 8 |
| stewhaviland | 42 | 12.10 | 1.50 | 13 | 10 |
| korison | 23 | 12.10 | 2.40 | 11 | 3 |
| ccatlantashowroom | 21 | 11.20 | 1.70 | 5 | 7 |

### Q-65_results.md

# Q-65 Results — Currey & Company (cci, org_id=161)
- **Query**: Q-65 — Selling vs Admin Time Ratio
- **Period**: LTM (2025-06-16 to 2026-06-16)
- **Row count**: 20
- **Run date**: 2026-06-16


| rep | total_events | selling_events | admin_events | selling_pct | admin_pct |
| --- | --- | --- | --- | --- | --- |
| bobulrich | 50 | 46 | 4 | 92 | 8 |
| jodieveeder | 302 | 268 | 34 | 88.70 | 11.30 |
| alexsislopez@gmail.com | 26 | 23 | 3 | 88.50 | 11.50 |
| alexsislopez | 250 | 213 | 37 | 85.20 | 14.80 |
| sandynakatsu | 182 | 155 | 27 | 85.20 | 14.80 |
| joaniemartin | 588 | 479 | 109 | 81.50 | 18.50 |
| rgould | 1,198 | 973 | 225 | 81.20 | 18.80 |
| staceychiavetta | 675 | 545 | 130 | 80.70 | 19.30 |
| ccdallasshowroom | 1,055 | 846 | 209 | 80.20 | 19.80 |
| allanotto | 196 | 157 | 39 | 80.10 | 19.90 |
| lesleyblair | 1,843 | 1,467 | 376 | 79.60 | 20.40 |
| margarethemartin | 476 | 376 | 100 | 79 | 21 |
| marymiller | 316 | 249 | 67 | 78.80 | 21.20 |
| sglosson | 867 | 671 | 196 | 77.40 | 22.60 |
| nataliemurphy | 188 | 144 | 44 | 76.60 | 23.40 |
| carriehaymore | 897 | 685 | 212 | 76.40 | 23.60 |
| shephallijain | 598 | 453 | 145 | 75.80 | 24.20 |
| timshelton | 766 | 580 | 186 | 75.70 | 24.30 |
| kyla | 83 | 62 | 21 | 74.70 | 25.30 |
| tannerg | 328 | 242 | 86 | 73.80 | 26.20 |

### Q-70_results.md

# Q-70 Results — Currey & Company (cci, org_id=161)
- **Query**: Q-70 — Inactive Reps with Territory Revenue
- **Period**: LTM (2025-06-16 to 2026-06-16)
- **Row count**: 0
- **Run date**: 2026-06-16


*(No data returned)*

### showroom_scan_results.md

# Showroom Scan Results — Currey & Company (cci, org_id=161)
- **Run date**: 2026-06-16
- **Total flagged**: 3
- **Aggregate GMV**: $1.2M

| Rep Name | Orders | GMV | Source | Classification |
| --- | --- | --- | --- | --- |
| CC Dallas Showroom | 407 | $725,284 | keyword | confirmed_operational |
| Atlanta Showroom | 119 | $403,695 | keyword | confirmed_operational |
| Highpoint Showroom | 13 | $83,644 | keyword | confirmed_operational |

**Note**: Pass 1b (non-person entity scan) requires agent review — not executed.

### user_group_mapping.md

# User Group Mapping — Currey & Company (cci, org_id=161)
- **Run date**: 2026-06-16
- **Total Postgres users**: 108
- **Matched to Mixpanel (Q-01 Step 1)**: 74 of 76 (97%)
- **Classification confidence**: LOW
- **Split available**: False

## Group Classification

| User Group (Admin Console) | Bucket | User Count |
| --- | --- | --- |
| Sales Reps | field_rep | 47 |
| Sales Reps - Contract | field_rep | 17 |
| System Administrators | admin_internal | 14 |
| Showroom Managers | showroom | 10 |
| Account Executives | admin_internal | 6 |
| Order Entry Team | admin_internal | 5 |
| Account Executives | field_rep | 3 |
| Product Development & Design | admin_internal | 3 |
| Marketing Team | admin_internal | 1 |
| eOL Public Site | admin_internal | 1 |
| z-SuperCat | admin_internal | 1 |

## Aggregate Split

| Bucket | Users | Total Events | Event Share |
| --- | --- | --- | --- |
| field_rep | 55 | 159,602 | 91.5% |
| showroom | 8 | 12,589 | 7.2% |
| admin_internal | 11 | 2,297 | 1.3% |
