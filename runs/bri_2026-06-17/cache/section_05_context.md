# Section 5 Context Bundle — Bulbrite (bri)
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

# Q-01-S1 Results — Bulbrite (bri, org_id=222)
- **Query**: Q-01-S1 — Rep Behavioral Scorecard — Step 1 (Mixpanel)
- **Period**: LTM (2025-06-17 to 2026-06-17)
- **Row count**: 107
- **Run date**: 2026-06-17


| username | days_active | total_events | first_event | last_event | customer_targeting | select_a_customer | search_for_customer | product_discovery | search_products | filter_products | config_bundling | order_configured_item | view_kit | order_kit | presentation | email_item_info | create_pdf_catalog | share_my_list | information | view_library_entry | access_sales_portal | view_my_list | create_my_list | edit_my_list | view_cust_favorites | view_ipad_orders | submit_order |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| jasonburns | 292 | 4,641 | 2024-11-02 10:41 | 2026-06-12 19:04 | 1,713 | 453 | 1,260 | 1,439 | 1,397 | 41 | 0 | 0 | 0 | 0 | 5 | 3 | 2 | 0 | 109 | 102 | 11 | 11 | 0 | 0 | 3 | 67 | 272 |
| bkrieger | 370 | 2,163 | 2024-11-01 08:42 | 2026-06-16 11:08 | 317 | 111 | 206 | 169 | 168 | 0 | 0 | 0 | 0 | 0 | 4 | 4 | 0 | 0 | 109 | 104 | 32 | 2 | 0 | 0 | 0 | 1 | 0 |
| nickc | 251 | 1,599 | 2024-11-06 14:17 | 2026-06-16 09:04 | 13 | 13 | 0 | 504 | 502 | 2 | 0 | 0 | 0 | 0 | 1 | 0 | 1 | 0 | 244 | 236 | 57 | 3 | 0 | 0 | 0 | 0 | 0 |
| tstauffacher | 124 | 1,489 | 2024-11-06 14:20 | 2026-05-20 13:58 | 182 | 161 | 21 | 669 | 669 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 138 | 134 | 16 | 0 | 0 | 0 | 2 | 11 | 33 |
| kgregory5 | 146 | 1,219 | 2024-11-01 10:34 | 2026-06-12 12:34 | 103 | 36 | 67 | 219 | 169 | 49 | 0 | 0 | 0 | 0 | 16 | 0 | 16 | 0 | 101 | 97 | 70 | 28 | 0 | 0 | 4 | 5 | 0 |
| jeffw | 227 | 1,177 | 2024-11-01 12:30 | 2026-06-16 10:18 | 36 | 18 | 18 | 387 | 373 | 14 | 0 | 0 | 0 | 0 | 5 | 1 | 4 | 0 | 42 | 38 | 108 | 0 | 0 | 0 | 5 | 9 | 0 |
| bbondy | 162 | 1,167 | 2024-11-07 08:06 | 2026-06-15 09:18 | 196 | 193 | 3 | 322 | 320 | 2 | 0 | 0 | 0 | 0 | 10 | 3 | 3 | 4 | 88 | 73 | 108 | 0 | 0 | 0 | 0 | 0 | 1 |
| rjohnson1 | 87 | 1,155 | 2025-08-20 21:18 | 2026-06-11 15:48 | 155 | 155 | 0 | 580 | 579 | 1 | 0 | 0 | 0 | 0 | 16 | 0 | 15 | 0 | 41 | 41 | 0 | 25 | 0 | 0 | 10 | 1 | 0 |
| pdebarber | 59 | 1,102 | 2024-11-02 09:25 | 2026-06-09 07:41 | 58 | 58 | 0 | 661 | 661 | 0 | 0 | 0 | 0 | 0 | 5 | 0 | 3 | 0 | 133 | 132 | 19 | 18 | 0 | 7 | 0 | 0 | 9 |
| greent | 147 | 1,046 | 2024-11-05 11:35 | 2026-05-11 15:39 | 55 | 55 | 0 | 489 | 487 | 2 | 0 | 0 | 0 | 0 | 37 | 1 | 36 | 0 | 7 | 6 | 28 | 0 | 0 | 0 | 10 | 8 | 0 |
| alaid | 153 | 1,005 | 2024-11-07 11:26 | 2026-06-16 13:20 | 151 | 135 | 16 | 473 | 472 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 2 | 2 | 8 | 0 | 0 | 0 | 3 | 7 | 0 |
| mgoffice | 59 | 951 | 2025-12-22 10:41 | 2026-06-16 08:33 | 415 | 109 | 306 | 326 | 288 | 37 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 3 | 3 | 12 | 0 | 0 | 0 | 0 | 9 | 0 |
| rubenv | 121 | 873 | 2024-11-07 14:04 | 2026-06-16 16:07 | 51 | 40 | 11 | 495 | 494 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 26 | 25 | 3 | 0 | 0 | 0 | 0 | 0 | 10 |
| jcgonzalez | 134 | 783 | 2024-12-11 11:28 | 2026-06-15 13:18 | 15 | 5 | 10 | 205 | 205 | 0 | 0 | 0 | 0 | 0 | 13 | 12 | 1 | 0 | 150 | 148 | 22 | 8 | 0 | 0 | 1 | 1 | 0 |
| rickys | 88 | 713 | 2024-11-04 10:33 | 2026-06-05 10:54 | 116 | 15 | 101 | 204 | 191 | 13 | 0 | 0 | 0 | 0 | 18 | 2 | 16 | 0 | 24 | 24 | 2 | 35 | 0 | 0 | 1 | 3 | 0 |
| jgannon | 77 | 680 | 2024-11-04 15:06 | 2026-06-12 09:00 | 89 | 36 | 53 | 163 | 160 | 3 | 0 | 0 | 0 | 0 | 3 | 1 | 2 | 0 | 198 | 197 | 20 | 0 | 0 | 0 | 1 | 2 | 1 |
| bpeel | 115 | 665 | 2024-11-01 14:38 | 2026-06-16 14:49 | 88 | 88 | 0 | 193 | 193 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 30 | 26 | 63 | 0 | 0 | 0 | 1 | 1 | 1 |
| melissaschultheis | 159 | 646 | 2025-01-07 13:13 | 2026-06-16 17:29 | 37 | 27 | 10 | 177 | 173 | 4 | 0 | 0 | 0 | 0 | 3 | 2 | 1 | 0 | 4 | 4 | 1 | 0 | 0 | 0 | 1 | 13 | 2 |
| mike_wright | 106 | 615 | 2024-11-01 15:54 | 2026-06-15 12:35 | 53 | 14 | 39 | 262 | 255 | 7 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 16 | 8 | 0 |
| kgannon | 71 | 588 | 2024-11-08 08:49 | 2026-06-16 20:47 | 64 | 63 | 1 | 181 | 181 | 0 | 0 | 0 | 0 | 0 | 17 | 16 | 1 | 0 | 126 | 111 | 4 | 0 | 0 | 0 | 0 | 1 | 15 |
| daveb | 147 | 580 | 2024-11-04 09:47 | 2026-06-16 07:39 | 21 | 21 | 0 | 128 | 128 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 32 | 32 | 82 | 0 | 0 | 0 | 0 | 0 | 0 |
| vingato | 82 | 579 | 2024-11-08 11:27 | 2026-06-09 11:35 | 61 | 61 | 0 | 266 | 263 | 2 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 22 | 21 | 5 | 0 | 0 | 0 | 1 | 3 | 5 |
| brittainc | 95 | 555 | 2024-11-14 10:14 | 2026-06-04 12:48 | 13 | 13 | 0 | 115 | 111 | 4 | 0 | 0 | 0 | 0 | 8 | 3 | 5 | 0 | 139 | 133 | 23 | 3 | 0 | 0 | 0 | 1 | 2 |
| astauffacher | 59 | 513 | 2024-12-30 16:30 | 2026-05-12 15:36 | 65 | 54 | 11 | 137 | 137 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 97 | 89 | 12 | 0 | 0 | 0 | 3 | 1 | 32 |
| pcarlson | 87 | 494 | 2024-11-12 14:08 | 2026-06-10 11:29 | 83 | 55 | 28 | 97 | 91 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 1 | 14 | 0 | 0 | 0 | 5 | 37 | 26 |
| howell | 88 | 489 | 2024-11-11 12:58 | 2026-06-12 10:32 | 39 | 9 | 30 | 127 | 118 | 9 | 0 | 0 | 0 | 0 | 2 | 1 | 1 | 0 | 54 | 47 | 3 | 2 | 0 | 0 | 7 | 3 | 0 |
| jsoto | 71 | 419 | 2024-11-05 18:58 | 2026-06-03 13:22 | 36 | 16 | 20 | 80 | 75 | 5 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 102 | 100 | 14 | 0 | 0 | 0 | 8 | 6 | 0 |
| tbarnes1 | 26 | 411 | 2024-12-12 19:52 | 2025-06-26 10:22 | 214 | 52 | 162 | 33 | 33 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 13 | 0 | 0 | 0 | 26 | 14 | 0 |
| trinitybrad | 58 | 373 | 2024-11-01 10:37 | 2026-06-09 12:55 | 72 | 66 | 6 | 166 | 144 | 22 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| mcarlton | 91 | 350 | 2024-11-08 11:58 | 2026-06-16 17:59 | 37 | 37 | 0 | 112 | 110 | 2 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| trinitymichelle | 60 | 334 | 2024-11-01 11:43 | 2026-06-09 10:55 | 55 | 40 | 15 | 116 | 115 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 11 | 0 | 0 | 0 | 0 | 0 | 0 |
| troyk | 47 | 320 | 2024-11-06 13:26 | 2026-06-16 09:26 | 93 | 35 | 58 | 37 | 37 | 0 | 0 | 0 | 0 | 0 | 1 | 1 | 0 | 0 | 72 | 54 | 3 | 0 | 0 | 0 | 0 | 0 | 0 |
| dalebrown | 24 | 297 | 2024-11-08 11:37 | 2026-05-07 11:50 | 18 | 4 | 14 | 135 | 130 | 5 | 0 | 0 | 0 | 0 | 2 | 0 | 2 | 0 | 45 | 45 | 1 | 4 | 0 | 0 | 1 | 1 | 0 |
| shelly | 47 | 293 | 2024-11-02 12:54 | 2026-05-26 16:31 | 11 | 3 | 8 | 59 | 59 | 0 | 0 | 0 | 0 | 0 | 2 | 1 | 1 | 0 | 87 | 76 | 1 | 4 | 0 | 0 | 0 | 0 | 2 |
| jackiemorgan | 27 | 292 | 2024-11-22 09:26 | 2025-06-23 14:21 | 37 | 13 | 24 | 84 | 52 | 32 | 0 | 0 | 0 | 0 | 6 | 1 | 5 | 0 | 45 | 44 | 5 | 0 | 0 | 0 | 2 | 1 | 3 |
| dkapalka | 41 | 292 | 2024-11-04 10:53 | 2025-12-26 13:36 | 40 | 33 | 7 | 141 | 141 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 3 | 0 | 0 | 0 | 0 | 0 | 19 |
| kirk_johnson | 50 | 282 | 2025-08-22 12:31 | 2026-06-12 10:41 | 30 | 30 | 0 | 107 | 107 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 16 | 16 | 0 | 1 | 0 | 0 | 2 | 1 | 0 |
| ekorn | 90 | 278 | 2025-02-21 21:52 | 2026-06-15 13:48 | 5 | 4 | 1 | 53 | 53 | 0 | 0 | 0 | 0 | 0 | 1 | 1 | 0 | 0 | 1 | 1 | 7 | 0 | 0 | 0 | 0 | 0 | 0 |
| trinityjim | 54 | 278 | 2024-12-03 19:45 | 2026-05-26 12:49 | 6 | 6 | 0 | 79 | 79 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 70 | 70 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| joslynnw | 27 | 253 | 2024-12-06 09:03 | 2026-06-08 14:00 | 16 | 12 | 4 | 158 | 158 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 2 | 2 | 11 | 0 | 0 | 0 | 0 | 0 | 0 |
| kdretzka | 4 | 245 | 2025-03-04 12:49 | 2025-04-09 21:21 | 0 | 0 | 0 | 233 | 232 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| nnisbet1 | 47 | 242 | 2025-09-29 16:36 | 2026-06-14 15:34 | 44 | 9 | 35 | 22 | 18 | 4 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 15 | 15 | 4 | 0 | 0 | 0 | 0 | 0 | 0 |
| dpatruno | 45 | 242 | 2024-11-05 16:06 | 2026-05-28 09:42 | 49 | 22 | 27 | 58 | 55 | 3 | 0 | 0 | 0 | 0 | 3 | 0 | 3 | 0 | 7 | 6 | 4 | 3 | 0 | 0 | 1 | 0 | 0 |
| dorothyp | 47 | 231 | 2024-11-01 13:24 | 2026-06-12 16:53 | 72 | 15 | 57 | 72 | 72 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| terrencet | 36 | 226 | 2024-11-07 14:29 | 2026-06-15 08:42 | 12 | 3 | 9 | 8 | 8 | 0 | 0 | 0 | 0 | 0 | 4 | 4 | 0 | 0 | 121 | 118 | 0 | 0 | 0 | 0 | 0 | 1 | 0 |
| jonmcmahan | 36 | 223 | 2024-11-05 13:12 | 2026-02-09 12:04 | 49 | 19 | 30 | 14 | 14 | 0 | 0 | 0 | 0 | 0 | 6 | 1 | 5 | 0 | 12 | 11 | 6 | 1 | 0 | 0 | 1 | 1 | 1 |
| jameskeen | 46 | 215 | 2025-06-30 15:32 | 2026-06-05 09:40 | 43 | 5 | 38 | 47 | 47 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 19 | 19 | 4 | 0 | 0 | 0 | 0 | 0 | 0 |
| laurengalindo | 25 | 208 | 2024-11-05 20:10 | 2026-01-09 15:22 | 25 | 10 | 15 | 72 | 72 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 52 | 52 | 1 | 0 | 0 | 0 | 2 | 0 | 0 |
| bcreeley | 27 | 198 | 2025-01-06 18:08 | 2026-04-21 09:50 | 59 | 21 | 38 | 46 | 46 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 13 | 13 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| tbierowski | 37 | 175 | 2024-11-30 11:29 | 2026-04-30 11:14 | 8 | 8 | 0 | 25 | 25 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 44 | 36 | 8 | 0 | 0 | 0 | 0 | 0 | 0 |
| lbelesky | 32 | 164 | 2025-04-09 07:24 | 2026-05-15 13:57 | 33 | 7 | 26 | 45 | 43 | 2 | 0 | 0 | 0 | 0 | 4 | 2 | 2 | 0 | 7 | 7 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| timiek | 29 | 140 | 2025-01-30 16:00 | 2026-05-18 15:41 | 7 | 3 | 4 | 39 | 39 | 0 | 0 | 0 | 0 | 0 | 1 | 1 | 0 | 0 | 19 | 19 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| amoscowicz | 17 | 128 | 2024-12-17 15:21 | 2026-05-19 13:58 | 14 | 12 | 2 | 56 | 56 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 7 | 0 | 0 | 0 | 7 | 7 | 1 |
| ktaylor | 41 | 121 | 2024-11-04 17:19 | 2026-05-24 09:24 | 2 | 2 | 0 | 22 | 22 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 8 | 8 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| lvanderbent | 19 | 121 | 2025-04-29 22:34 | 2026-03-24 12:45 | 12 | 0 | 12 | 2 | 2 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 62 | 62 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| etibbetts | 17 | 101 | 2025-12-22 10:42 | 2026-05-20 11:37 | 7 | 4 | 3 | 29 | 29 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 16 | 15 | 4 | 0 | 0 | 0 | 0 | 0 | 0 |
| jschneidewind | 21 | 99 | 2024-12-16 13:40 | 2025-12-18 21:54 | 5 | 1 | 4 | 24 | 24 | 0 | 0 | 0 | 0 | 0 | 1 | 1 | 0 | 0 | 13 | 11 | 0 | 2 | 0 | 0 | 0 | 0 | 0 |
| gellis | 27 | 99 | 2024-11-18 12:52 | 2026-04-21 08:05 | 5 | 2 | 3 | 24 | 22 | 2 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 15 | 15 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| rcarlton | 17 | 95 | 2024-12-17 13:34 | 2026-03-12 01:10 | 38 | 38 | 0 | 19 | 19 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| mkahn | 6 | 86 | 2025-01-06 22:01 | 2025-01-11 18:56 | 0 | 0 | 0 | 30 | 25 | 5 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 23 | 23 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| jpiscitelli | 7 | 72 | 2024-11-06 08:48 | 2026-05-21 11:58 | 34 | 4 | 30 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 3 | 3 | 1 | 1 | 0 | 0 | 0 | 0 | 0 |
| kevinl | 28 | 71 | 2025-06-25 20:31 | 2026-06-08 07:07 | 9 | 2 | 7 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| kathys | 19 | 69 | 2024-11-06 09:23 | 2025-01-08 15:24 | 3 | 3 | 0 | 12 | 12 | 0 | 0 | 0 | 0 | 0 | 1 | 1 | 0 | 0 | 3 | 2 | 4 | 0 | 0 | 0 | 0 | 0 | 0 |
| eduardoa | 18 | 66 | 2025-02-26 08:54 | 2026-05-05 08:55 | 11 | 5 | 6 | 7 | 7 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 8 | 8 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| lizzyk | 13 | 63 | 2025-01-21 14:09 | 2026-06-05 12:04 | 2 | 0 | 2 | 27 | 20 | 7 | 0 | 0 | 0 | 0 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 |
| chrisw | 12 | 62 | 2024-11-06 16:33 | 2025-11-11 12:48 | 0 | 0 | 0 | 15 | 15 | 0 | 0 | 0 | 0 | 0 | 2 | 0 | 2 | 0 | 0 | 0 | 1 | 4 | 0 | 0 | 0 | 0 | 0 |
| abarri | 12 | 55 | 2025-01-08 14:38 | 2026-02-06 01:16 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 26 | 26 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| cs_trinity | 8 | 47 | 2025-05-01 09:25 | 2025-11-07 12:50 | 11 | 3 | 8 | 15 | 15 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 2 | 2 | 0 | 0 | 0 | 0 | 3 | 0 | 0 |
| tanyarose | 7 | 45 | 2025-08-07 18:49 | 2026-02-11 16:39 | 1 | 1 | 0 | 4 | 3 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 18 | 15 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| swt | 7 | 28 | 2024-11-07 12:50 | 2025-04-17 14:36 | 9 | 2 | 7 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 |
| lightingrep | 3 | 28 | 2025-12-22 11:17 | 2026-03-03 15:52 | 7 | 1 | 6 | 13 | 13 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 0 |
| alugo | 2 | 25 | 2025-01-29 18:04 | 2025-01-30 16:17 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 18 | 13 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| sammueller | 2 | 24 | 2025-01-24 12:54 | 2025-12-11 12:49 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 20 | 20 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| alli_b | 4 | 24 | 2025-05-02 11:26 | 2025-09-24 11:49 | 14 | 0 | 14 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| kyla | 2 | 23 | 2026-02-17 15:28 | 2026-02-20 10:29 | 16 | 3 | 13 | 2 | 2 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| mgraham | 9 | 23 | 2025-12-22 10:38 | 2026-05-13 20:52 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 6 | 4 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| rogerh | 4 | 23 | 2025-05-02 10:07 | 2025-05-29 11:47 | 4 | 4 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 1 | 2 | 0 | 0 | 0 | 1 | 4 | 0 |
| joeyg | 5 | 22 | 2026-01-10 10:22 | 2026-06-02 14:23 | 0 | 0 | 0 | 5 | 5 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 9 | 7 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| patty | 5 | 22 | 2024-11-01 11:27 | 2026-01-09 22:38 | 3 | 0 | 3 | 8 | 8 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| jfischer3 | 6 | 21 | 2025-06-24 13:09 | 2025-10-23 14:32 | 0 | 0 | 0 | 10 | 10 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| jonv | 7 | 17 | 2025-01-06 14:45 | 2026-01-06 13:53 | 0 | 0 | 0 | 1 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| mattsullivan | 7 | 16 | 2024-11-12 14:10 | 2026-02-10 16:49 | 0 | 0 | 0 | 5 | 5 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| normanddrapeau | 2 | 14 | 2025-03-06 12:39 | 2026-02-23 12:23 | 0 | 0 | 0 | 8 | 8 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| tridgway | 4 | 13 | 2025-01-16 12:58 | 2026-02-03 10:28 | 0 | 0 | 0 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 2 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| dwood1 | 5 | 11 | 2026-05-15 21:19 | 2026-06-04 13:30 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| rboyd1 | 2 | 8 | 2025-06-19 14:21 | 2026-01-09 22:08 | 3 | 1 | 2 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| oren | 4 | 8 | 2025-07-09 12:54 | 2025-11-05 13:23 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| brentsanders | 1 | 6 | 2026-02-28 12:06 | 2026-02-28 12:06 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| michaelhammond | 2 | 6 | 2025-04-29 16:32 | 2025-04-30 18:14 | 0 | 0 | 0 | 3 | 3 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| cwiebe | 2 | 6 | 2025-07-11 13:35 | 2025-10-29 17:52 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| kblackley1 | 4 | 6 | 2024-11-08 11:45 | 2025-01-04 12:36 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| cmoscowicz | 2 | 6 | 2025-02-15 08:42 | 2026-05-18 17:07 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| chuck-user | 3 | 5 | 2025-07-02 12:08 | 2025-11-19 17:29 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| jthrasherna | 2 | 5 | 2024-11-07 13:58 | 2024-11-25 13:41 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| mattd | 1 | 5 | 2025-12-15 12:37 | 2025-12-15 12:40 | 2 | 0 | 2 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| etownsend | 1 | 3 | 2025-12-11 16:17 | 2025-12-11 16:23 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| nnisbet | 1 | 3 | 2025-09-29 12:14 | 2025-09-29 16:35 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| dave@innovativeltg.com | 2 | 3 | 2026-05-15 21:18 | 2026-05-20 13:06 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| cgrady | 3 | 3 | 2025-08-05 14:37 | 2026-02-09 12:00 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| nickmansfield | 1 | 3 | 2026-01-20 10:36 | 2026-01-20 10:45 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| ntiwari | 2 | 2 | 2025-07-14 08:19 | 2025-07-16 07:38 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| justine | 1 | 2 | 2024-12-12 15:05 | 2024-12-12 15:05 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| perezdorothy77 | 2 | 2 | 2026-03-19 12:59 | 2026-06-05 17:06 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| maggiem | 1 | 2 | 2026-03-05 07:56 | 2026-03-05 07:56 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| cindycl | 1 | 2 | 2025-08-14 15:23 | 2025-08-14 15:24 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| support@trinitysalesgroup.com | 1 | 1 | 2026-06-11 20:13 | 2026-06-11 20:13 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| jcicack2 | 1 | 1 | 2026-06-11 20:13 | 2026-06-11 20:13 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |

### Q-01_step2_results.md

# Q-01-S2 Results — Bulbrite (bri, org_id=222)
- **Query**: Q-01-S2 — Rep Behavioral Scorecard — Step 2 (Orders)
- **Period**: LTM (2025-06-17 to 2026-06-17)
- **Row count**: 15
- **Run date**: 2026-06-17


| rep_name | total_orders | total_gmv | avg_order_value | unique_customers |
| --- | --- | --- | --- | --- |
| Jason Burns | 195 | $420,246 | $2,155 | 15 |
| Dave Kapalka | 12 | $23,016 | $1,918 | 3 |
| Ruben Vargas | 8 | $18,083 | $2,260 | 2 |
| Tami Stauffacher | 18 | $6,023 | $335 | 2 |
| Pat Debarber | 6 | $3,369 | $562 | 3 |
| Kevin Gannon | 12 | $3,182 | $265 | 3 |
| Melissa Schultheis | 2 | $1,706 | $853 | 1 |
| Pepper Carlson | 13 | $1,610 | $124 | 3 |
| Aaron Moscowicz | 1 | $1,168 | $1,168 | 1 |
| Allison Stauffacher | 7 | $813 | $116 | 2 |
| Jon McMahan | 1 | $739 | $739 | 1 |
| Vincent Ingato | 1 | $591 | $591 | 1 |
| Bill Bondy | 1 | $257 | $257 | 1 |
| Brittain Cherry | 2 | $110 | $55 | 0 |
| Beth Peel | 1 | $36 | $36 | 1 |

### Q-04_results.md

# Q-04 Results — Bulbrite (bri, org_id=222)
- **Query**: Q-04 — Non-Selling User Role Classification
- **Period**: LTM (2025-06-17 to 2026-06-17)
- **Row count**: 107
- **Run date**: 2026-06-17


| username | days_active | total_events | submit_order | search_products | view_library_entry | library_emails | create_pdf_catalog | data_exports | access_sales_portal | my_list_activity | classified_role |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| jasonburns | 292 | 4,641 | 272 | 1,397 | 102 | 7 | 2 | 0 | 11 | 11 | Selling Rep |
| bkrieger | 370 | 2,163 | 0 | 168 | 104 | 5 | 0 | 0 | 32 | 2 | Sales Support/Inside Sales |
| nickc | 251 | 1,599 | 0 | 502 | 236 | 8 | 1 | 0 | 57 | 3 | Content/Library Manager |
| tstauffacher | 124 | 1,489 | 33 | 669 | 134 | 4 | 0 | 0 | 16 | 0 | Selling Rep |
| kgregory5 | 146 | 1,219 | 0 | 169 | 97 | 4 | 16 | 0 | 70 | 28 | Sales Support/Inside Sales |
| jeffw | 227 | 1,177 | 0 | 373 | 38 | 4 | 4 | 0 | 108 | 0 | Analytics/Portal User |
| bbondy | 162 | 1,167 | 1 | 320 | 73 | 15 | 3 | 0 | 108 | 0 | Analytics/Portal User |
| rjohnson1 | 87 | 1,155 | 0 | 579 | 41 | 0 | 15 | 1 | 0 | 25 | Sales Support/Inside Sales |
| pdebarber | 59 | 1,102 | 9 | 661 | 132 | 1 | 3 | 2 | 19 | 25 | Selling Rep |
| greent | 147 | 1,046 | 0 | 487 | 6 | 1 | 36 | 0 | 28 | 0 | Catalog/Data Manager |
| alaid | 153 | 1,005 | 0 | 472 | 2 | 0 | 0 | 0 | 8 | 0 | Sales Support/Inside Sales |
| mgoffice | 59 | 951 | 0 | 288 | 3 | 0 | 0 | 0 | 12 | 0 | Sales Support/Inside Sales |
| rubenv | 121 | 873 | 10 | 494 | 25 | 1 | 0 | 0 | 3 | 0 | Selling Rep |
| jcgonzalez | 134 | 783 | 0 | 205 | 148 | 2 | 1 | 0 | 22 | 8 | Sales Support/Inside Sales |
| rickys | 88 | 713 | 0 | 191 | 24 | 0 | 16 | 0 | 2 | 35 | Sales Support/Inside Sales |
| jgannon | 77 | 680 | 1 | 160 | 197 | 1 | 2 | 0 | 20 | 0 | Sales Support/Inside Sales |
| bpeel | 115 | 665 | 1 | 193 | 26 | 4 | 0 | 0 | 63 | 0 | Sales Support/Inside Sales |
| melissaschultheis | 159 | 646 | 2 | 173 | 4 | 0 | 1 | 0 | 1 | 0 | Sales Support/Inside Sales |
| mike_wright | 106 | 615 | 0 | 255 | 0 | 0 | 0 | 0 | 0 | 0 | Sales Support/Inside Sales |
| kgannon | 71 | 588 | 15 | 181 | 111 | 15 | 1 | 0 | 4 | 0 | Selling Rep |
| daveb | 147 | 580 | 0 | 128 | 32 | 0 | 0 | 0 | 82 | 0 | Sales Support/Inside Sales |
| vingato | 82 | 579 | 5 | 263 | 21 | 1 | 0 | 0 | 5 | 0 | Selling Rep |
| brittainc | 95 | 555 | 2 | 111 | 133 | 6 | 5 | 0 | 23 | 3 | Sales Support/Inside Sales |
| astauffacher | 59 | 513 | 32 | 137 | 89 | 8 | 0 | 0 | 12 | 0 | Selling Rep |
| pcarlson | 87 | 494 | 26 | 91 | 1 | 0 | 0 | 0 | 14 | 0 | Selling Rep |
| howell | 88 | 489 | 0 | 118 | 47 | 7 | 1 | 0 | 3 | 2 | Low-Activity User |
| jsoto | 71 | 419 | 0 | 75 | 100 | 2 | 0 | 0 | 14 | 0 | Low-Activity User |
| tbarnes1 | 26 | 411 | 0 | 33 | 0 | 0 | 0 | 0 | 13 | 0 | Inactive |
| trinitybrad | 58 | 373 | 0 | 144 | 0 | 0 | 0 | 0 | 2 | 0 | Low-Activity User |
| mcarlton | 91 | 350 | 0 | 110 | 0 | 0 | 0 | 0 | 0 | 0 | Low-Activity User |
| trinitymichelle | 60 | 334 | 0 | 115 | 0 | 0 | 0 | 0 | 11 | 0 | Low-Activity User |
| troyk | 47 | 320 | 0 | 37 | 54 | 18 | 0 | 0 | 3 | 0 | Low-Activity User |
| dalebrown | 24 | 297 | 0 | 130 | 45 | 0 | 2 | 0 | 1 | 4 | Inactive |
| shelly | 47 | 293 | 2 | 59 | 76 | 11 | 1 | 0 | 1 | 4 | Low-Activity User |
| jackiemorgan | 27 | 292 | 3 | 52 | 44 | 1 | 5 | 0 | 5 | 0 | Selling Rep |
| dkapalka | 41 | 292 | 19 | 141 | 0 | 0 | 0 | 0 | 3 | 0 | Selling Rep |
| kirk_johnson | 50 | 282 | 0 | 107 | 16 | 0 | 0 | 0 | 0 | 1 | Low-Activity User |
| ekorn | 90 | 278 | 0 | 53 | 1 | 0 | 0 | 0 | 7 | 0 | Low-Activity User |
| trinityjim | 54 | 278 | 0 | 79 | 70 | 0 | 0 | 0 | 1 | 0 | Low-Activity User |
| joslynnw | 27 | 253 | 0 | 158 | 2 | 0 | 0 | 0 | 11 | 0 | Inactive |
| kdretzka | 4 | 245 | 0 | 232 | 0 | 0 | 0 | 0 | 2 | 0 | Inactive |
| dpatruno | 45 | 242 | 0 | 55 | 6 | 1 | 3 | 0 | 4 | 3 | Low-Activity User |
| nnisbet1 | 47 | 242 | 0 | 18 | 15 | 0 | 0 | 0 | 4 | 0 | Low-Activity User |
| dorothyp | 47 | 231 | 0 | 72 | 0 | 0 | 0 | 0 | 0 | 0 | Low-Activity User |
| terrencet | 36 | 226 | 0 | 8 | 118 | 3 | 0 | 0 | 0 | 0 | Low-Activity User |
| jonmcmahan | 36 | 223 | 1 | 14 | 11 | 1 | 5 | 0 | 6 | 1 | Low-Activity User |
| jameskeen | 46 | 215 | 0 | 47 | 19 | 0 | 0 | 0 | 4 | 0 | Low-Activity User |
| laurengalindo | 25 | 208 | 0 | 72 | 52 | 0 | 0 | 0 | 1 | 0 | Inactive |
| bcreeley | 27 | 198 | 0 | 46 | 13 | 0 | 0 | 0 | 1 | 0 | Inactive |
| tbierowski | 37 | 175 | 0 | 25 | 36 | 8 | 0 | 0 | 8 | 0 | Low-Activity User |
| lbelesky | 32 | 164 | 0 | 43 | 7 | 0 | 2 | 0 | 1 | 0 | Low-Activity User |
| timiek | 29 | 140 | 0 | 39 | 19 | 0 | 0 | 0 | 0 | 0 | Inactive |
| amoscowicz | 17 | 128 | 1 | 56 | 0 | 0 | 0 | 0 | 7 | 0 | Inactive |
| ktaylor | 41 | 121 | 0 | 22 | 8 | 0 | 0 | 0 | 2 | 0 | Low-Activity User |
| lvanderbent | 19 | 121 | 0 | 2 | 62 | 0 | 0 | 0 | 0 | 0 | Inactive |
| etibbetts | 17 | 101 | 0 | 29 | 15 | 1 | 0 | 0 | 4 | 0 | Inactive |
| gellis | 27 | 99 | 0 | 22 | 15 | 0 | 0 | 0 | 0 | 0 | Inactive |
| jschneidewind | 21 | 99 | 0 | 24 | 11 | 2 | 0 | 0 | 0 | 2 | Inactive |
| rcarlton | 17 | 95 | 0 | 19 | 0 | 0 | 0 | 0 | 0 | 0 | Inactive |
| mkahn | 6 | 86 | 0 | 25 | 23 | 0 | 0 | 0 | 1 | 0 | Inactive |
| jpiscitelli | 7 | 72 | 0 | 1 | 3 | 0 | 0 | 0 | 1 | 1 | Inactive |
| kevinl | 28 | 71 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | Inactive |
| kathys | 19 | 69 | 0 | 12 | 2 | 1 | 0 | 0 | 4 | 0 | Inactive |
| eduardoa | 18 | 66 | 0 | 7 | 8 | 0 | 0 | 0 | 0 | 0 | Inactive |
| lizzyk | 13 | 63 | 0 | 20 | 0 | 0 | 0 | 0 | 0 | 2 | Inactive |
| chrisw | 12 | 62 | 0 | 15 | 0 | 0 | 2 | 0 | 1 | 4 | Inactive |
| abarri | 12 | 55 | 0 | 0 | 26 | 0 | 0 | 0 | 1 | 0 | Inactive |
| cs_trinity | 8 | 47 | 0 | 15 | 2 | 0 | 0 | 0 | 0 | 0 | Inactive |
| tanyarose | 7 | 45 | 0 | 3 | 15 | 3 | 0 | 0 | 2 | 0 | Inactive |
| lightingrep | 3 | 28 | 0 | 13 | 0 | 0 | 0 | 0 | 0 | 0 | Inactive |
| swt | 7 | 28 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 1 | Inactive |
| alugo | 2 | 25 | 0 | 0 | 13 | 5 | 0 | 0 | 0 | 0 | Inactive |
| alli_b | 4 | 24 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | Inactive |
| sammueller | 2 | 24 | 0 | 0 | 20 | 0 | 0 | 0 | 0 | 0 | Inactive |
| mgraham | 9 | 23 | 0 | 0 | 4 | 2 | 0 | 0 | 0 | 0 | Inactive |
| kyla | 2 | 23 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 | Inactive |
| rogerh | 4 | 23 | 0 | 0 | 1 | 0 | 0 | 0 | 2 | 0 | Inactive |
| joeyg | 5 | 22 | 0 | 5 | 7 | 2 | 0 | 0 | 0 | 0 | Inactive |
| patty | 5 | 22 | 0 | 8 | 0 | 0 | 0 | 0 | 0 | 0 | Inactive |
| jfischer3 | 6 | 21 | 0 | 10 | 0 | 0 | 0 | 0 | 1 | 0 | Inactive |
| jonv | 7 | 17 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | Inactive |
| mattsullivan | 7 | 16 | 0 | 5 | 0 | 0 | 0 | 0 | 0 | 0 | Inactive |
| normanddrapeau | 2 | 14 | 0 | 8 | 1 | 0 | 0 | 0 | 0 | 0 | Inactive |
| tridgway | 4 | 13 | 0 | 1 | 0 | 0 | 1 | 0 | 0 | 0 | Inactive |
| dwood1 | 5 | 11 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | Inactive |
| rboyd1 | 2 | 8 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 0 | Inactive |
| oren | 4 | 8 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | Inactive |
| michaelhammond | 2 | 6 | 0 | 3 | 0 | 0 | 0 | 0 | 0 | 0 | Inactive |
| brentsanders | 1 | 6 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | Inactive |
| kblackley1 | 4 | 6 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | Inactive |
| cwiebe | 2 | 6 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | Inactive |
| cmoscowicz | 2 | 6 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | Inactive |
| mattd | 1 | 5 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | Inactive |
| jthrasherna | 2 | 5 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | Inactive |
| chuck-user | 3 | 5 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | Inactive |
| cgrady | 3 | 3 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | Inactive |
| nnisbet | 1 | 3 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | Inactive |
| dave@innovativeltg.com | 2 | 3 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | Inactive |
| etownsend | 1 | 3 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | Inactive |
| nickmansfield | 1 | 3 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | Inactive |
| perezdorothy77 | 2 | 2 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | Inactive |
| cindycl | 1 | 2 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | Inactive |
| maggiem | 1 | 2 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | Inactive |
| justine | 1 | 2 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | Inactive |
| ntiwari | 2 | 2 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | Inactive |
| jcicack2 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | Inactive |
| support@trinitysalesgroup.com | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | Inactive |

### Q-05_results.md

# Q-05 Results — Bulbrite (bri, org_id=222)
- **Query**: Q-05 — Seat Utilization
- **Period**: LTM (2025-06-17 to 2026-06-17)
- **Row count**: 1
- **Run date**: 2026-06-17


| active_org_users | logged_in_90d | ordering_users_90d |
| --- | --- | --- |
| 204 | 59 | 202 |

### Q-06_results.md

# Q-06 Results — Bulbrite (bri, org_id=222)
- **Query**: Q-06 — Rep Engagement Trajectory
- **Period**: LTM (2025-06-17 to 2026-06-17)
- **Row count**: 78
- **Run date**: 2026-06-17


| rep_name | logins_prev_90d | logins_current_90d | login_change_pct | orders_prev_90d | orders_current_90d | order_change_pct | gmv_current_90d |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Jason Burns | 55 | 60 | 9.10 | 33 | 61 | 84.80 | $112,832 |
| Tami Stauffacher | 22 | 25 | 13.60 | 3 | 5 | 66.70 | $2,949 |
| Allison Stauffacher | 9 | 14 | 55.60 | 2 | 4 | 100 | $714 |
| Ruben Vargas | 25 | 28 | 12 | 4 | 3 | -25 | $5,383 |
| Kevin Gannon | 26 | 19 | -26.90 | 2 | 3 | 50 | $1,080 |
| Brittain Cherry | 11 | 12 | 9.10 | 0 | 2 | — | $110 |
| Aaron Moscowicz | 2 | 3 | 50 | 0 | 1 | — | $1,168 |
| Pepper Carlson | 9 | 10 | 11.10 | 1 | 1 | 0 | $149 |
| Melissa Schultheis | 33 | 35 | 6.10 | 1 | 0 | -100 | $0 |
| Pat Debarber | 13 | 4 | -69.20 | 1 | 0 | -100 | $0 |
| Beth Peel | 34 | 18 | -47.10 | 1 | 0 | -100 | $0 |
| Jon McMahan | 13 | 0 | -100 | 1 | 0 | -100 | $0 |
| Dave Kapalka | 3 | 0 | -100 | 2 | 0 | -100 | $0 |
| Dave Bock | 36 | 37 | 2.80 | — | — | — | — |
| Jeff Wirrick | 44 | 46 | 4.50 | — | — | — | — |
| Julia Soto | 5 | 2 | -60 | — | — | — | — |
| Howell Turner | 33 | 6 | -81.80 | — | — | — | — |
| Kevin Liu | 7 | 4 | -42.90 | — | — | — | — |
| Nick Mansfield | 3 | 0 | -100 | — | — | — | — |
| Joey Guy | 3 | 0 | -100 | — | — | — | — |
| Ryan Carlton | 5 | 0 | -100 | — | — | — | — |
| Nick Curtis | 59 | 57 | -3.40 | — | — | — | — |
| Lisa Belesky | 9 | 9 | 0 | — | — | — | — |
| Anita Laidlaw | 41 | 40 | -2.40 | — | — | — | — |
| Eric Tibbetts | 16 | 5 | -68.80 | — | — | — | — |
| James Keenley | 8 | 12 | 50 | — | — | — | — |
| Maggie McCrary | 1 | 0 | -100 | — | — | — | — |
| Tyler Ridgeway | 2 | 0 | -100 | — | — | — | — |
| Jim Hoopaugh | 3 | 2 | -33.30 | — | — | — | — |
| Brad Hoy | 2 | 1 | -50 | — | — | — | — |
| Chris Grady | 2 | 0 | -100 | — | — | — | — |
| Tim Green | 2 | 6 | 200 | — | — | — | — |
| Joslynn Wylie | 6 | 5 | -16.70 | — | — | — | — |
| Robin  Boyd | 2 | 0 | -100 | — | — | — | — |
| Patty Lingwall | 3 | 0 | -100 | — | — | — | — |
| Nancy Tester | 21 | 15 | -28.60 | — | — | — | — |
| Martha Graham | 2 | 2 | 0 | — | — | — | — |
| Jon Vanderberg | 1 | 0 | -100 | — | — | — | — |
| Adam Barri | 2 | 0 | -100 | — | — | — | — |
| Brad Krieger | 113 | 67 | -40.70 | — | — | — | — |
| Matt Carlton | 23 | 14 | -39.10 | — | — | — | — |
| Brian  Creeley | 13 | 1 | -92.30 | — | — | — | — |
| Rita Johnson | 25 | 17 | -32 | — | — | — | — |
| Dave Wood | 0 | 8 | — | — | — | — | — |
| Kyra Gregory | 35 | 26 | -25.70 | — | — | — | — |
| Chris Saars | 3 | 0 | -100 | — | — | — | — |
| Dorothy Perez | 5 | 8 | 60 | — | — | — | — |
| Johnny Cicack | 0 | 2 | — | — | — | — | — |
| Laura Robertie | 8 | 1 | -87.50 | — | — | — | — |
| Kirk Johnson | 10 | 14 | 40 | — | — | — | — |
| Lauren Galindo | 3 | 0 | -100 | — | — | — | — |
| Lizzy Keenan | 2 | 4 | 100 | — | — | — | — |
| Dale Brown | 2 | 1 | -50 | — | — | — | — |
| Mike Wright | 20 | 24 | 20 | — | — | — | — |
| Terence Timlin | 8 | 3 | -62.50 | — | — | — | — |
| Ricky  Soriano | 7 | 3 | -57.10 | — | — | — | — |
| Matt Sullivan | 4 | 0 | -100 | — | — | — | — |
| Gary Ellis | 2 | 4 | 100 | — | — | — | — |
| Normand Drapeau | 2 | 0 | -100 | — | — | — | — |
| Brent Sanders | 3 | 0 | -100 | — | — | — | — |
| Dino Patruno | 8 | 5 | -37.50 | — | — | — | — |
| Michelle Gross | 2 | 2 | 0 | — | — | — | — |
| Eric Korn | 11 | 18 | 63.60 | — | — | — | — |
| Kyla Bosch | 4 | 0 | -100 | — | — | — | — |
| Timie Kozaryn | 8 | 2 | -75 | — | — | — | — |
| Troy  Kaup | 6 | 6 | 0 | — | — | — | — |
| Todd Bierowski | 7 | 6 | -14.30 | — | — | — | — |
| Tanya  Rose | 3 | 0 | -100 | — | — | — | — |
| Kevin  Taylor | 6 | 4 | -33.30 | — | — | — | — |
| Jerry Piscitelli | 2 | 1 | -50 | — | — | — | — |
| Julie Gannon | 14 | 12 | -14.30 | — | — | — | — |
| Vincent Ingato | 26 | 12 | -53.80 | — | — | — | — |
| Eduardo Armenta | 3 | 2 | -33.30 | — | — | — | — |
| JC Gonzalez | 24 | 39 | 62.50 | — | — | — | — |
| Martha Graham & Associates Office | 60 | 34 | -43.30 | — | — | — | — |
| Corrin Moscowicz | 0 | 2 | — | — | — | — | — |
| Shelly Orban | 4 | 3 | -25 | — | — | — | — |
| Bill Bondy | 30 | 36 | 20 | — | — | — | — |

### Q-18_results.md

(not present — file does not exist or is empty)

### Q-43_results.md

(not present — file does not exist or is empty)

### Q-43_step2_results.md

# Q-43-S2 Results — Bulbrite (bri, org_id=222)
- **Query**: Q-43-S2 — Territory — eCat Order Activity
- **Period**: LTM (2025-06-17 to 2026-06-17)
- **Row count**: 0
- **Run date**: 2026-06-17


*(No data returned)*

### Q-51_results.md

(not present — file does not exist or is empty)

### Q-62_results.md

# Q-62 Results — Bulbrite (bri, org_id=222)
- **Query**: Q-62 — Product Launch Velocity by Rep
- **Period**: LTM (2025-06-17 to 2026-06-17)
- **Row count**: 0
- **Run date**: 2026-06-17


*(No data returned)*

### Q-63_results.md

# Q-63 Results — Bulbrite (bri, org_id=222)
- **Query**: Q-63 — Presentation-to-Order Conversion
- **Period**: LTM (2025-06-17 to 2026-06-17)
- **Row count**: 20
- **Run date**: 2026-06-17


| rep | accounts_engaged | total_presentations | total_orders | order_rate_pct | conversion_rate_pct | total_searches | total_catalogs | total_emails |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| jasonburns | 9 | 209 | 58 | 644.40 | 27.80 | 209 | 0 | 0 |
| alaid | 8 | 133 | 0 | 0 | 0 | 133 | 0 | 0 |
| tstauffacher | 1 | 98 | 5 | 500 | 5.10 | 98 | 0 | 0 |
| bbondy | 4 | 97 | 0 | 0 | 0 | 97 | 0 | 0 |
| kirk_johnson | 4 | 81 | 0 | 0 | 0 | 81 | 0 | 0 |
| mgoffice | 7 | 48 | 0 | 0 | 0 | 48 | 0 | 0 |
| rubenv | 4 | 37 | 3 | 75 | 8.10 | 37 | 0 | 0 |
| astauffacher | 2 | 35 | 4 | 200 | 11.40 | 35 | 0 | 0 |
| rjohnson1 | 4 | 27 | 0 | 0 | 0 | 22 | 5 | 0 |
| lbelesky | 1 | 26 | 0 | 0 | 0 | 26 | 0 | 0 |
| jeffw | 3 | 24 | 0 | 0 | 0 | 24 | 0 | 0 |
| kgannon | 2 | 18 | 3 | 150 | 16.70 | 18 | 0 | 0 |
| mike_wright | 1 | 15 | 0 | 0 | 0 | 15 | 0 | 0 |
| jgannon | 3 | 15 | 0 | 0 | 0 | 15 | 0 | 0 |
| kgregory5 | 2 | 12 | 0 | 0 | 0 | 9 | 3 | 0 |
| vingato | 2 | 11 | 0 | 0 | 0 | 11 | 0 | 0 |
| amoscowicz | 1 | 10 | 1 | 100 | 10 | 10 | 0 | 0 |
| nnisbet1 | 1 | 8 | 0 | 0 | 0 | 8 | 0 | 0 |
| joslynnw | 1 | 7 | 0 | 0 | 0 | 7 | 0 | 0 |
| brittainc | 1 | 6 | 2 | 200 | 33.30 | 6 | 0 | 0 |

### Q-64_results.md

# Q-64 Results — Bulbrite (bri, org_id=222)
- **Query**: Q-64 — Rep Engagement vs Account Revenue
- **Period**: LTM (2025-06-17 to 2026-06-17)
- **Row count**: 20
- **Run date**: 2026-06-17


| rep | accounts_touched | avg_touches_per_account | avg_days_per_account | high_engagement_accounts | low_engagement_accounts |
| --- | --- | --- | --- | --- | --- |
| astauffacher | 2 | 31 | 4 | 2 | 0 |
| mike_wright | 1 | 28 | 5 | 1 | 0 |
| jasonburns | 22 | 26.40 | 4 | 12 | 2 |
| tstauffacher | 6 | 24.30 | 3 | 1 | 5 |
| mgraham | 1 | 15 | 5 | 1 | 0 |
| alaid | 17 | 12.20 | 3.10 | 5 | 7 |
| joslynnw | 1 | 11 | 2 | 1 | 0 |
| nnisbet1 | 2 | 11 | 3.50 | 2 | 0 |
| lbelesky | 4 | 10.80 | 1.30 | 1 | 2 |
| bbondy | 23 | 9.50 | 2.20 | 5 | 9 |
| troyk | 1 | 9 | 2 | 1 | 0 |
| kirk_johnson | 13 | 8.80 | 1.50 | 2 | 6 |
| kgregory5 | 8 | 8.10 | 1.60 | 3 | 2 |
| jcgonzalez | 1 | 8 | 1 | 1 | 0 |
| jeffw | 7 | 8 | 2.10 | 3 | 2 |
| rubenv | 9 | 7.40 | 2 | 3 | 4 |
| rjohnson1 | 11 | 6.50 | 2 | 2 | 5 |
| amoscowicz | 3 | 6.30 | 1 | 1 | 0 |
| jgannon | 7 | 6.30 | 1.10 | 2 | 1 |
| kgannon | 4 | 6 | 1.80 | 1 | 2 |

### Q-65_results.md

# Q-65 Results — Bulbrite (bri, org_id=222)
- **Query**: Q-65 — Selling vs Admin Time Ratio
- **Period**: LTM (2025-06-17 to 2026-06-17)
- **Row count**: 20
- **Run date**: 2026-06-17


| rep | total_events | selling_events | admin_events | selling_pct | admin_pct |
| --- | --- | --- | --- | --- | --- |
| jasonburns | 851 | 654 | 197 | 76.90 | 23.10 |
| amoscowicz | 33 | 24 | 9 | 72.70 | 27.30 |
| kirk_johnson | 132 | 94 | 38 | 71.20 | 28.80 |
| mgoffice | 239 | 166 | 73 | 69.50 | 30.50 |
| etibbetts | 29 | 20 | 9 | 69 | 31 |
| alaid | 278 | 184 | 94 | 66.20 | 33.80 |
| jameskeen | 73 | 48 | 25 | 65.80 | 34.20 |
| lbelesky | 54 | 35 | 19 | 64.80 | 35.20 |
| astauffacher | 89 | 55 | 34 | 61.80 | 38.20 |
| rubenv | 133 | 82 | 51 | 61.70 | 38.30 |
| pdebarber | 52 | 31 | 21 | 59.60 | 40.40 |
| tstauffacher | 226 | 126 | 100 | 55.80 | 44.20 |
| kgannon | 97 | 54 | 43 | 55.70 | 44.30 |
| bbondy | 253 | 141 | 112 | 55.70 | 44.30 |
| rjohnson1 | 124 | 67 | 57 | 54 | 46 |
| mike_wright | 104 | 56 | 48 | 53.80 | 46.20 |
| joslynnw | 27 | 11 | 16 | 40.70 | 59.30 |
| jgannon | 123 | 44 | 79 | 35.80 | 64.20 |
| vingato | 57 | 20 | 37 | 35.10 | 64.90 |
| jeffw | 174 | 61 | 113 | 35.10 | 64.90 |

### Q-70_results.md

(not present — file does not exist or is empty)

### showroom_scan_results.md

# Showroom Scan Results — Bulbrite (bri, org_id=222)
- **Run date**: 2026-06-17
- **Total flagged**: 0
- **Aggregate GMV**: $0

| Rep Name | Orders | GMV | Source | Classification |
| --- | --- | --- | --- | --- |

**Note**: Pass 1b (non-person entity scan) requires agent review — not executed.

### user_group_mapping.md

# User Group Mapping — Bulbrite (bri, org_id=222)
- **Run date**: 2026-06-17
- **Total Postgres users**: 1354
- **Matched to Mixpanel (Q-01 Step 1)**: 104 of 107 (97%)
- **Classification confidence**: LOW
- **Split available**: False

## Group Classification

| User Group (Admin Console) | Bucket | User Count |
| --- | --- | --- |
| eOL Customers | field_rep | 1170 |
| Primary_External_Sales_Reps | field_rep | 101 |
| DefaultUserGroup | admin_internal | 26 |
| Secondary_External Sales Reps | field_rep | 22 |
| DefaultUserGroup | other | 10 |
| z-SuperCat | admin_internal | 7 |
| 1-Default eOL User Group | other | 5 |
| 1-Default eOL User Group | admin_internal | 5 |
| eOL Customers | admin_internal | 3 |
| Customers_Pricing Adjustable | other | 2 |
| Dallas Market | other | 1 |
| eOL Public Site | admin_internal | 1 |
| trade_partner | other | 1 |

## Aggregate Split

| Bucket | Users | Total Events | Event Share |
| --- | --- | --- | --- |
| field_rep | 91 | 35,135 | 96.8% |
| admin_internal | 12 | 738 | 2.0% |
| other | 1 | 411 | 1.1% |
