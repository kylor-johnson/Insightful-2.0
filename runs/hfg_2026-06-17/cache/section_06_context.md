# Section 6 Context Bundle — Hubbardton Forge (hfg)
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

## Section Guide — section_06_platform.md

# Section Guide: Platform Context
> **v3.1** — signal-first architecture + 2.0 health-check depth. Collapsed by default. Actionable staleness, peer gaps, AND operational health.

## Section Identity

- **id**: `platform`
- **title**: Platform Context
- **section number**: 6
- **include when**: Any signal fired with `Section Home = Platform Context`, OR data freshness issues exist (any entity > 90 days stale), OR alternate gate passes (feature utilization or config data available)
- **skip when**: All entities are fresh AND no signals fired AND no feature/config gaps — nothing worth showing
- **render mode**: Always collapsed (`<details class="section-collapse">` — the user must click to expand)

## Query Inputs

Read these cache files:

- `cache/signal_rank.md` — ranked signal manifest
- `cache/Q-07_results.md` — Catalog completeness (products, missing images, missing price)
- `cache/Q-08_results.md` — Data freshness / last import timestamps per entity
- `cache/Q-09_results.md` — Import pipeline health (monthly import cadence)
- `cache/Q-09_recent_results.md` — Recent import activity detail
- `cache/Q-10_results.md` — Platform configuration state (smart stacks, options, etc.)
- `cache/Q-11_results.md` — User/role summary and configuration alerts
- `cache/Q-22_results.md` — Feature utilization summary (Mixpanel feature usage depth)
- `cache/Q-CI-02_results.md` — Peer benchmarking raw data (if available)
- `cache/Q-CI-03_results.md` — Peer benchmark comparison metrics
- `cache/Q-CI-03_benchmarks_results.md` — Peer benchmark details
- `cache/Q-CI-05_results.md` — Additional peer data
- `cache/peer_benchmark_extract.md` — Peer benchmark comparison (if available)
- `cache/gate_flags.md` — data availability gates, `MIXPANEL_ORDER_TRACKING_GAP`, `USER_GROUP_SPLIT_AVAILABLE`
- `cache/user_group_mapping.md` — conditional: only if `USER_GROUP_SPLIT_AVAILABLE = true`

---

## Guiding Principle

**Don't waste space on things that are fine.** This section exists to surface actionable staleness, missed capabilities, operational health, and peer gaps. If everything is fresh and well-configured, this section is minimal. But when there ARE gaps, this section should be dense and specific — a VP reading it should know exactly what to fix and why.

**This section owns operational catalog completeness recommendations.** §3 (Product Intelligence) references catalog completeness for sales performance framing but defers operational "upload X images" actions here.

---

## Rendering Model: Health-Check Card + Peer Intelligence

The section renders in two parts:
1. **Health Check** (subsections 1–4): A dense operational status card — "Is there a problem, and how do I fix it?"
2. **Peer Intelligence** (subsections 5–6): How this org compares to similar companies — "Am I doing this well compared to others?"

---

## Content Blocks (render in this order — each is independently gated)

### 1. Platform Health Status Dashboard (MANDATORY when any data available)

**Gate**: Q-08 OR Q-09 OR Q-07 OR Q-22 has data. (At least one of these will always be present.)

Build a `.metrics-grid` with 4–5 status indicator cards using traffic-light badge semantics:

| Indicator | Source | Badge logic |
|-----------|--------|-------------|
| Core Pipeline | Q-09 avg monthly imports | `.badge.ok` "Healthy" if ≥50/mo avg; `.badge.warn` "Low Volume" if <50/mo; `.badge.danger` "Stalled" if <10/mo or recent month = 0 |
| Data Freshness | Q-08 entity counts | `.badge.ok` if 0 Stale entities (>90d); `.badge.warn` if 1–3 Stale; `.badge.danger` if >3 Stale |
| Catalog | Q-07 completeness % | `.badge.ok` if ≥95%; `.badge.warn` if 80–94%; `.badge.danger` if <80% |
| Feature Adoption | Q-22 distinct active features | `.badge.ok` if ≥5 active features; `.badge.warn` if 3–4; `.badge.danger` if ≤2 |
| Smart Stacks | Q-10 smart stack count | `.badge.ok` if >0 published; `.badge.muted` "Not configured" if 0. Omit card entirely if org has zero smart stacks and never configured any. |

```html
<div class="subsection">
  <div class="subsection-title">Platform Health Status</div>
  <div class="metrics-grid">
    <div class="metric-card">
      <div class="metric-val"><span class="badge {{BADGE_CLASS}}">{{STATUS}}</span></div>
      <div class="metric-label">{{INDICATOR_NAME}}</div>
      <div class="metric-note">{{ONE_LINE_EXPLANATION}}</div>
    </div>
    {{REPEAT FOR EACH INDICATOR}}
  </div>
```

After the metrics grid, one `.prose` paragraph (2–3 sentences) synthesizing the health picture: lead with what's working, then note what needs attention. Frame for a VP, not a sysadmin.

```html
  <div class="what-this-means">
    <p><strong>What this tells you:</strong> {{HEALTH_SYNTHESIS — e.g., "Your import pipeline is healthy with consistent monthly activity, but 3 entity types haven't been refreshed in over 6 months — every section of this report that depends on inventory, options, or pricing is working with stale data. A single round of imports would immediately improve platform reliability."}}</p>
  </div>
</div>
```

### 2. Operational Alerts (conditional: any entity stale OR configuration drift detected)

**Gate**: Q-08 shows any entity > 90 days stale OR Q-11 surfaces configuration drift.

**CRITICAL: Only show problems.** Do not render if everything is fresh and configured. Do not render "no issues found."

```html
<div class="subsection">
  <div class="subsection-title">Action Required</div>
  <div class="callout alert">
    <div class="callout-title">{{N}} items need attention</div>
  </div>
  <table>
    <tr><th>Entity / Feature</th><th>Status</th><th>Last Updated</th><th>Impact</th><th>Fix</th></tr>
    {{ROWS — one per stale entity or configuration issue, sorted by impact severity}}
  </table>
```

**Column details:**
- "Entity / Feature": Human-friendly names (e.g., "Price Levels", "Option Groups", "All-Channel Orders"). Never raw snake_case identifiers.
- "Status": `.badge.warn` for Stale (91–180d), `.badge.danger` for Critical (181+)
- "Last Updated": Date and days since
- "Impact": One sentence explaining what this staleness causes (e.g., "Inventory shows quantities from 6 months ago — reps can't trust stock availability.")
- "Fix": Specific action (e.g., "Upload current inventory.csv via FTP")

Group related entities where possible (e.g., "Options, Option Groups & Matrix Options" as one row).

```html
  <div class="what-this-means">
    <p><strong>What this tells you:</strong> Stale data degrades every section of this report. {{MOST_IMPACTFUL_STALENESS — e.g., "Your inventory data is 147 days old — every stock-out finding in this report may be inaccurate. A single inventory import would immediately improve the reliability of product intelligence."}} Enabled-but-stale features create a worse experience than not having the feature at all — reps see outdated information and lose trust in the platform.</p>
  </div>
</div>
```

**Freshness labels** — use ONLY these:
- Fresh (≤30d) — DO NOT RENDER
- Monitor (31–90d) — DO NOT RENDER
- Stale (91–180d) — `.badge.warn`
- Critical (181+) — `.badge.danger`

### 3. Feature Utilization (conditional: Q-22 data available)

**Gate**: `Q-22_results.md` has feature usage data with at least 3 distinct features tracked.

Shows which platform capabilities are being actively used and which are dormant.

```html
<div class="subsection">
  <div class="subsection-title">Feature Utilization</div>
  <div class="callout insight">
    <div class="callout-title">{{ACTIVE_COUNT}} of {{TOTAL_COUNT}} tracked features show active usage</div>
    <p>{{DOMINANT_FEATURE_PATTERN — e.g., "Product Search dominates at X events, accounting for Y% of all feature activity. Catalog creation and email sharing are strong secondary features. SmartPicks and Saved Lists show minimal adoption despite being available."}}</p>
  </div>
  <table>
    <tr><th>Feature</th><th>Events (LTM)</th><th>% of Activity</th><th>Intensity</th></tr>
    {{ROWS — sorted by event count desc}}
  </table>
```

**Intensity column badges:**
- Heavy (>10% of total): `.badge.ok`
- Moderate (2–10%): `.badge.muted`
- Light (<2%): `.badge.warn`
- Zero: `.badge.danger`

If an underutilized high-value feature is detected (e.g., SmartPicks at <1% while Product Search is heavy), add a `.callout.opportunity`:

```html
  <div class="callout opportunity">
    <div class="callout-title">{{FEATURE}} Coaching Opportunity</div>
    <p>{{GAP_NARRATIVE — e.g., "Your reps search for products 8,000+ times per month but use SmartPicks only 12 times. SmartPicks surfaces personalized recommendations based on customer purchase history — it's the difference between browsing and being guided to the right product."}}</p>
  </div>
```

**Mixpanel Order-Tracking Gap handling**: If `MIXPANEL_ORDER_TRACKING_GAP = true` in gate_flags:
- Remove "Order Submission" from the table entirely (the zero is a tracking artifact)
- Do not characterize the platform as non-transactional
- Use neutral replacement if needed: "Order submission tracking is handled outside the behavioral analytics layer for this organization."

```html
  <div class="what-this-means">
    <p><strong>What this tells you:</strong> {{FEATURE_UTILIZATION_IMPLICATION — e.g., "Heavy product search with low SmartPicks adoption means your reps are doing the work that the algorithm could do for them. Activating SmartPicks across your team would reduce browsing time and increase the relevance of product suggestions during customer presentations."}}</p>
  </div>
</div>
```

`[COLLAPSE]` — wrap in inner `<details>` to keep the health card scannable.

### 4. Catalog Operational Recommendations (conditional: catalog completeness < 95% OR > 50 items missing assets)

**Gate**: Q-07 shows catalog completeness < 95% OR more than 50 items need images or pricing.

This subsection owns the operational remediation actions that §3 (Product) references but defers.

```html
<div class="subsection">
  <div class="subsection-title">Catalog Remediation</div>
  <table>
    <tr><th>Visibility</th><th>Products</th><th>Missing Images</th><th>Missing Price</th><th>Complete %</th></tr>
    {{ROWS — from Q-07}}
  </table>
```

If price-level pricing detected (all products missing per-product price), note as valid configuration — not a gap.

```html
  <div class="what-this-means">
    <p><strong>What this tells you:</strong> {{CATALOG_IMPLICATION — e.g., "X visible items are missing images or pricing. Every missing image is a product your reps skip in presentations — that's revenue left on the table. Upload product photos to FTP /images and they'll be available on the iPad within 30–45 minutes of processing."}}</p>
  </div>
</div>
```

`[COLLAPSE]`

### 5. Feature Adoption vs Peers (conditional: peer data available AND meaningful gaps exist)

**Gate**: `peer_benchmark_extract.md` exists with feature adoption data AND this client is dramatically below peer median on at least one feature.

**SKIP if client is at or above peer median on all features.** Only show features where the gap represents a tangible missed capability.

```html
<div class="subsection">
  <div class="subsection-title">Feature Adoption Gaps</div>
  <div class="callout insight">
    <div class="callout-title">Capabilities your peers are using that you aren't</div>
  </div>
  <table>
    <tr><th>Feature</th><th>Your Usage</th><th>Peer Median</th><th>Gap</th></tr>
    {{ROWS — only features where client is significantly below peer median}}
  </table>
  <div class="what-this-means">
    <p><strong>What this tells you:</strong> These aren't vanity features — {{SPECIFIC_GAP_NARRATIVE — e.g., "68% of manufacturers on your plan use SmartLists to drive seasonal promotions. You have the feature available but haven't created any. SmartLists are the primary tool for curated product merchandising on the iPad."}} Each gap represents a capability you're paying for but not leveraging.</p>
  </div>
</div>
```

**"Significantly below"** = client usage < 50% of peer median, OR client usage is zero where peer median is non-zero. Use judgment to exclude features that are genuinely optional.

Use plain-language cohort framing for peer references: "manufacturers on your plan," "companies in your category," etc. Never expose raw `peer_group_id_effective` or segment labels.

### 6. Peer Benchmarking Summary (conditional: peer data available)

**Gate**: `peer_benchmark_extract.md` exists with at least 3 comparable metrics.

3–4 key metrics vs peer median with quartile positioning. Compact and focused.

```html
<div class="subsection">
  <div class="subsection-title">Peer Benchmarking</div>
  <div class="metrics-grid">
    <div class="metric-card">
      <div class="metric-val">${{CLIENT_VALUE}}</div>
      <div class="metric-label">{{METRIC_NAME}}</div>
      <div class="metric-note">Peer median: ${{PEER_MEDIAN}} <span class="quartile-pill {{Q_CLASS}}">{{QUARTILE}}</span></div>
    </div>
    {{UP TO 4 METRIC CARDS}}
  </div>
```

Quartile pills: `.q4` (green, top quartile), `.q3` (blue), `.q2` (amber), `.q1` (red, bottom quartile).

```html
  <div class="what-this-means">
    <p><strong>What this tells you:</strong> {{BENCHMARK_NARRATIVE — focus on the 1-2 metrics where the client is most notably above or below peers. E.g., "Your average order value is in the top quartile among lighting manufacturers — your reps are selling large, which is a competitive advantage to protect. Your active account count is in the bottom quartile, which suggests the platform isn't reaching enough of your customer base."}}</p>
  </div>
</div>
```

**Rules:**
- Never use raw peer_group_id, benchmark_confidence, or peer_group_n as visible labels
- Always use plain-language cohort framing
- If `peer_group_n < 5`, add a caveat: "Based on a small comparison group — directional, not definitive."
- Max 4 metrics — choose the most actionable, not the most flattering

### 7. Import Pipeline Detail (conditional: pipeline data shows interesting patterns)

**Gate**: Q-09 has monthly import data AND either pipeline is stalled (recent month = 0) OR cadence is notably irregular.

**SKIP if pipeline is healthy and consistent.** Only render when there's a story worth telling.

```html
<div class="subsection">
  <div class="subsection-title">Import Pipeline</div>
  <table>
    <tr><th>Month</th><th>Imports</th></tr>
    {{5 MOST RECENT MONTHS}}
  </table>
  <div class="what-this-means">
    <p><strong>What this tells you:</strong> {{PIPELINE_NARRATIVE — e.g., "Your import volume dropped from 85/month to 12/month over the last quarter. This correlates with the staleness in your inventory and pricing data — the pipeline slowdown is the root cause of the freshness alerts above."}}</p>
  </div>
</div>
```

`[COLLAPSE]`

---

## Section-Level What-This-Means

**Not required for Platform Context.** Each subsection has its own `.what-this-means` close, and a section-level close would be redundant for an operational reference section.

---

## Highlight File Output

Save `cache/section_06_highlights.md`:

- 1–2 candidate highlights (only if staleness or gaps are severe enough to warrant Signal Summary inclusion)
- Each: bold headline, one sentence context, `[→ §platform]`
- Typically 0 priority action candidates — platform context is rarely urgent enough for the top-level priority list
- Exception: If core entities (products, inventory, customers) are > 180 days stale, this IS priority-action-worthy — data staleness at that level undermines every other section

---

## Section-Specific Rules

**Data freshness labels** — use ONLY these three in client-facing output:
- **Fresh**: last updated ≤30 days ago
- **Monitor**: last updated 31–90 days ago
- **Stale**: last updated >90 days ago (91–180d = `.badge.warn`, 181+ = `.badge.danger`)

**Entity names in client-facing HTML**: Use human-friendly names (e.g., "Price Levels", "Option Groups", "All-Channel Orders"), not raw identifiers (`price_levels`, `option_groups`, `portal_orders`).

**Feature gaps prohibition**: Do not list CPQ, Online Ordering, or other products as "gaps" if the client doesn't have that product. Only surface utilization data for features the client has access to.

**No "ERP"**: Never use "ERP" in client-facing text. Use "total business," "all-channel sales," "your business system."

**No "Mixpanel"**: Never use "Mixpanel" in client-facing text. Use "platform engagement data," "engagement events," or "behavioral analytics."

---

## Conditional Subsection Checklist (verify before saving fragment)

- [ ] Health Status Dashboard: rendered with 4-5 status indicator cards (traffic-light badges). Prose synthesis present.
- [ ] Operational Alerts: rendered ONLY if stale entities or config drift exist. No "everything is fine" filler.
- [ ] Feature Utilization: rendered if Q-22 has data. Mixpanel Order-Tracking Gap handled correctly. `[COLLAPSE]`.
- [ ] Catalog Remediation: rendered ONLY if completeness < 95% or > 50 items missing assets. `[COLLAPSE]`.
- [ ] Feature Adoption vs Peers: rendered ONLY if peer data exists AND client is significantly below peer median. Skipped if at/above peer median on all features.
- [ ] Peer Benchmarking: rendered ONLY if peer data with 3+ comparable metrics exists. Plain-language cohort framing used.
- [ ] Import Pipeline Detail: rendered ONLY if pipeline is stalled or irregular. `[COLLAPSE]`.
- [ ] Section rendered as collapsed `<details>` (user must click to expand)
- [ ] Every rendered subsection has a `.what-this-means` close
- [ ] No section-level `.what-this-means` (not required for this section)
- [ ] `cache/section_06_highlights.md` saved
- [ ] No forbidden terms (ERP, health score, Mixpanel, Clicky, segment labels, benchmark_confidence, peer_group_level, peer_group_n as labels, internal IDs, literal `[HYPOTHETICAL]`/`[ESTIMATED]`)
- [ ] Peer references use plain-language cohort framing only
- [ ] Every metric has a time qualifier
- [ ] No "everything is fine" filler — if nothing is wrong, the subsection doesn't render
- [ ] Status indicator badges match the defined thresholds (no custom badge logic)

## Shared Rules

(ERROR: shared_rules.md not found)

## Cache Data

### signal_rank.md

(not present — file does not exist or is empty)

### Q-08_results.md

# Q-08 Results — Hubbardton Forge (hfg, org_id=165)
- **Query**: Q-08 — Data Freshness Monitor
- **Period**: LTM (2025-06-17 to 2026-06-17)
- **Row count**: 22
- **Run date**: 2026-06-17


| entity_type | last_updated | days_since_update | status |
| --- | --- | --- | --- |
| sales_quotas | 2025-08-20 19:47:14 | 300 | Stale |
| customer_payment_informations | 2025-08-20 19:47:14 | 300 | Stale |
| riser_prices | 2025-08-20 19:47:14 | 300 | Stale |
| placement_reports | 2025-08-20 19:47:14 | 300 | Stale |
| commitment_reports | 2025-08-20 19:47:14 | 300 | Stale |
| kit_items | 2025-08-20 19:47:14 | 300 | Stale |
| inventories | 2025-08-20 19:47:14 | 300 | Stale |
| contract_prices | 2025-08-20 19:47:14 | 300 | Stale |
| price_levels | 2025-08-20 19:47:14 | 300 | Stale |
| options | 2026-04-23 03:33:13 | 55 | Monitor |
| option_groups | 2026-04-23 03:33:17 | 55 | Monitor |
| products | 2026-04-23 03:33:36 | 55 | Monitor |
| smart_stacks | 2026-04-23 03:33:36 | 55 | Monitor |
| categories | 2026-04-23 03:33:37 | 55 | Monitor |
| collections | 2026-04-23 03:33:37 | 55 | Monitor |
| groups | 2026-04-23 03:33:37 | 55 | Monitor |
| trade_names | 2026-04-23 03:33:37 | 55 | Monitor |
| matrix_options | 2026-04-23 03:33:40 | 55 | Monitor |
| customers | 2026-06-16 10:03:38 | 0 | Fresh |
| portal_orders | 2026-06-16 10:04:08 | 0 | Fresh |
| portal_invoices | 2026-06-16 10:04:43 | 0 | Fresh |
| customer_favorites | 2026-06-16 12:16:19 | 0 | Fresh |

### Q-09_results.md

# Q-09 Results — Hubbardton Forge (hfg, org_id=165)
- **Query**: Q-09 — Import Health — Monthly Trend
- **Period**: LTM (2025-06-17 to 2026-06-17)
- **Row count**: 7
- **Run date**: 2026-06-17


| month | import_count |
| --- | --- |
| 2026-06-01 | 33 |
| 2026-05-01 | 62 |
| 2026-04-01 | 74 |
| 2026-03-01 | 70 |
| 2026-02-01 | 92 |
| 2026-01-01 | 104 |
| 2025-12-01 | 72 |

### Q-09_recent_results.md

# Q-09-recent Results — Hubbardton Forge (hfg, org_id=165)
- **Query**: Q-09-recent — Import Health — Recent Errors
- **Period**: LTM (2025-06-17 to 2026-06-17)
- **Row count**: 10
- **Run date**: 2026-06-17


| created_at | data |
| --- | --- |
| 2026-06-16T12:16:19.183339 | ---
- - Sales Data
  - []
 |
| 2026-06-16T10:08:08.977573 | ---
- - Customers
  - - - :warning
      - 'Error running cleancsv: 2026/06/16 10:01:10 parse error on line 11770, column
        39: extraneous or missing " in quoted-field

        '
    - - :error
      - 'Line 1724: Default price code ''t'' must be a valid price level code'
    - - :error
      - 'Line 1725: Default price code ''t'' must be a valid price level code'
    - - :error
      - 'Line 1726: Default price code ''t'' must be a valid price level code'
    - - :error
      - 'Line 1727: Default price code ''t'' must be a valid price level code'
    - - :warning
      - 'Line 11770: Any value after quoted field isn''t allowed in line 1.'
- - Portal Orders
  - - - :warning
      - 'Error running cleancsv: 2026/06/16 10:03:39 parse error on line 57521, column
        554: extraneous or missing " in quoted-field

        '
    - - :warning
      - 'Line 57521: Any value after quoted field isn''t allowed in line 1.'
- - Portal Invoices
  - - - :warning
      - 'Error running cleancsv: 2026/06/16 10:04:09 record on line 11002; parse error
        on line 11003, column 10: extraneous or missing " in quoted-field

        '
    - - :warning
      - 'Line 11002: Unclosed quoted field in line 1.'
- - Portal Invoice Tracking Data
  - - - :warning
      - 'Error running cleancsv: 2026/06/16 10:04:43 parse error on line 141697, column
        14: extraneous or missing " in quoted-field

        '
    - - :warning
      - 'Line 141697: Any value after quoted field isn''t allowed in line 1.'
- - Territories
  - []
 |
| 2026-06-15T12:16:21.928811 | ---
- - Sales Data
  - []
 |
| 2026-06-15T10:06:47.664578 | ---
- - Customers
  - - - :warning
      - 'Error running cleancsv: 2026/06/15 10:01:08 parse error on line 11770, column
        39: extraneous or missing " in quoted-field

        '
    - - :error
      - 'Line 1724: Default price code ''t'' must be a valid price level code'
    - - :error
      - 'Line 1725: Default price code ''t'' must be a valid price level code'
    - - :error
      - 'Line 1726: Default price code ''t'' must be a valid price level code'
    - - :error
      - 'Line 1727: Default price code ''t'' must be a valid price level code'
    - - :warning
      - 'Line 11770: Any value after quoted field isn''t allowed in line 1.'
- - Portal Orders
  - - - :warning
      - 'Error running cleancsv: 2026/06/15 10:03:05 parse error on line 57521, column
        554: extraneous or missing " in quoted-field

        '
    - - :warning
      - 'Line 57521: Any value after quoted field isn''t allowed in line 1.'
- - Portal Invoices
  - - - :warning
      - 'Error running cleancsv: 2026/06/15 10:03:37 record on line 11002; parse error
        on line 11003, column 10: extraneous or missing " in quoted-field

        '
    - - :warning
      - 'Line 11002: Unclosed quoted field in line 1.'
- - Portal Invoice Tracking Data
  - - - :warning
      - 'Error running cleancsv: 2026/06/15 10:04:09 parse error on line 141510, column
        14: extraneous or missing " in quoted-field

        '
    - - :warning
      - 'Line 141510: Any value after quoted field isn''t allowed in line 1.'
- - Territories
  - []
 |
| 2026-06-14T12:16:19.725475 | ---
- - Sales Data
  - []
 |
| 2026-06-14T10:06:31.851207 | ---
- - Customers
  - - - :warning
      - 'Error running cleancsv: 2026/06/14 10:01:08 parse error on line 11770, column
        39: extraneous or missing " in quoted-field

        '
    - - :error
      - 'Line 1724: Default price code ''t'' must be a valid price level code'
    - - :error
      - 'Line 1725: Default price code ''t'' must be a valid price level code'
    - - :error
      - 'Line 1726: Default price code ''t'' must be a valid price level code'
    - - :error
      - 'Line 1727: Default price code ''t'' must be a valid price level code'
    - - :warning
      - 'Line 11770: Any value after quoted field isn''t allowed in line 1.'
- - Portal Orders
  - - - :warning
      - 'Error running cleancsv: 2026/06/14 10:03:07 parse error on line 57521, column
        554: extraneous or missing " in quoted-field

        '
    - - :warning
      - 'Line 57521: Any value after quoted field isn''t allowed in line 1.'
- - Portal Invoices
  - - - :warning
      - 'Error running cleancsv: 2026/06/14 10:03:35 record on line 11002; parse error
        on line 11003, column 10: extraneous or missing " in quoted-field

        '
    - - :warning
      - 'Line 11002: Unclosed quoted field in line 1.'
- - Portal Invoice Tracking Data
  - - - :warning
      - 'Error running cleancsv: 2026/06/14 10:04:03 parse error on line 141510, column
        14: extraneous or missing " in quoted-field

        '
    - - :warning
      - 'Line 141510: Any value after quoted field isn''t allowed in line 1.'
- - Territories
  - []
 |
| 2026-06-13T12:15:19.065086 | ---
- - Sales Data
  - []
 |
| 2026-06-13T10:06:48.110417 | ---
- - Customers
  - - - :warning
      - 'Error running cleancsv: 2026/06/13 10:01:09 parse error on line 11770, column
        39: extraneous or missing " in quoted-field

        '
    - - :error
      - 'Line 1724: Default price code ''t'' must be a valid price level code'
    - - :error
      - 'Line 1725: Default price code ''t'' must be a valid price level code'
    - - :error
      - 'Line 1726: Default price code ''t'' must be a valid price level code'
    - - :error
      - 'Line 1727: Default price code ''t'' must be a valid price level code'
    - - :warning
      - 'Line 11770: Any value after quoted field isn''t allowed in line 1.'
- - Portal Orders
  - - - :warning
      - 'Error running cleancsv: 2026/06/13 10:03:07 parse error on line 57521, column
        554: extraneous or missing " in quoted-field

        '
    - - :warning
      - 'Line 57521: Any value after quoted field isn''t allowed in line 1.'
- - Portal Invoices
  - - - :warning
      - 'Error running cleancsv: 2026/06/13 10:03:39 record on line 11002; parse error
        on line 11003, column 10: extraneous or missing " in quoted-field

        '
    - - :warning
      - 'Line 11002: Unclosed quoted field in line 1.'
- - Portal Invoice Tracking Data
  - - - :warning
      - 'Error running cleancsv: 2026/06/13 10:04:09 parse error on line 141510, column
        14: extraneous or missing " in quoted-field

        '
    - - :warning
      - 'Line 141510: Any value after quoted field isn''t allowed in line 1.'
- - Territories
  - []
 |
| 2026-06-12T12:16:20.244710 | ---
- - Sales Data
  - []
 |
| 2026-06-12T10:08:13.105700 | ---
- - Customers
  - - - :warning
      - 'Error running cleancsv: 2026/06/12 10:01:08 parse error on line 11770, column
        39: extraneous or missing " in quoted-field

        '
    - - :error
      - 'Line 1724: Default price code ''t'' must be a valid price level code'
    - - :error
      - 'Line 1725: Default price code ''t'' must be a valid price level code'
    - - :error
      - 'Line 1726: Default price code ''t'' must be a valid price level code'
    - - :error
      - 'Line 1727: Default price code ''t'' must be a valid price level code'
    - - :warning
      - 'Line 11770: Any value after quoted field isn''t allowed in line 1.'
- - Portal Orders
  - - - :warning
      - 'Error running cleancsv: 2026/06/12 10:03:39 parse error on line 57521, column
        554: extraneous or missing " in quoted-field

        '
    - - :warning
      - 'Line 57521: Any value after quoted field isn''t allowed in line 1.'
- - Portal Invoices
  - - - :warning
      - 'Error running cleancsv: 2026/06/12 10:04:09 record on line 11002; parse error
        on line 11003, column 10: extraneous or missing " in quoted-field

        '
    - - :warning
      - 'Line 11002: Unclosed quoted field in line 1.'
- - Portal Invoice Tracking Data
  - - - :warning
      - 'Error running cleancsv: 2026/06/12 10:04:45 parse error on line 141324, column
        14: extraneous or missing " in quoted-field

        '
    - - :warning
      - 'Line 141324: Any value after quoted field isn''t allowed in line 1.'
- - Territories
  - []
 |

### Q-10_results.md

# Q-10 Results — Hubbardton Forge (hfg, org_id=165)
- **Query**: Q-10 — Feature Enablement Gap Analysis
- **Period**: LTM (2025-06-17 to 2026-06-17)
- **Row count**: 1
- **Run date**: 2026-06-17


| enable_sales_portal | enable_online_catalog | enable_online_ordering | kit_item_count | contract_price_count | enrollment_count | smart_stack_count | shared_resource_count | portal_order_count |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | 1 | 0 | 0 | 0 | 2 | 7 | 412 | 56,414 |

### Q-11_results.md

# Q-11 Results — Hubbardton Forge (hfg, org_id=165)
- **Query**: Q-11 — Configuration Completeness
- **Period**: LTM (2025-06-17 to 2026-06-17)
- **Row count**: 18
- **Run date**: 2026-06-17


| entity_type | last_updated | days_stale | related_record_count |
| --- | --- | --- | --- |
| sales_quotas | 2025-08-20 19:47:14 | 300 | 0 |
| customer_payment_informations | 2025-08-20 19:47:14 | 300 | — |
| riser_prices | 2025-08-20 19:47:14 | 300 | — |
| placement_reports | 2025-08-20 19:47:14 | 300 | — |
| commitment_reports | 2025-08-20 19:47:14 | 300 | — |
| kit_items | 2025-08-20 19:47:14 | 300 | 0 |
| inventories | 2025-08-20 19:47:14 | 300 | — |
| contract_prices | 2025-08-20 19:47:14 | 300 | 0 |
| price_levels | 2025-08-20 19:47:14 | 300 | — |
| options | 2026-04-23 03:33:13 | 55 | — |
| option_groups | 2026-04-23 03:33:17 | 55 | — |
| products | 2026-04-23 03:33:36 | 55 | — |
| smart_stacks | 2026-04-23 03:33:36 | 55 | — |
| categories | 2026-04-23 03:33:37 | 55 | — |
| collections | 2026-04-23 03:33:37 | 55 | — |
| groups | 2026-04-23 03:33:37 | 55 | — |
| trade_names | 2026-04-23 03:33:37 | 55 | — |
| matrix_options | 2026-04-23 03:33:40 | 55 | — |

### Q-22_results.md

# Q-22 Results — Hubbardton Forge (hfg, org_id=165)
- **Query**: Q-22 — Feature Usage Depth
- **Period**: LTM (2025-06-17 to 2026-06-17)
- **Row count**: 1
- **Run date**: 2026-06-17


| org_shortname | org_name | submit_order | select_a_customer | search_for_customer | email_item_info | create_pdf_catalog | view_library_entry | view_smartpicks | access_sales_portal | filter_products | search_products | search_collections | order_configured_item | view_kit | order_kit | share_my_list | export_data_to_csv | export_data_to_excel | total_events | total_users |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| hfg | Hubbardton Forge | 3,123 | 16,515 | 38,554 | 245 | 709 | 31,094 | 226 | 5,114 | 311 | 31,631 | 746 | 17,182 | 0 | 0 | 14 | 11 | 4 | 197,814 | 137 |

### Q-CI-02_results.md

# Q-CI-02 Results — Hubbardton Forge (hfg, org_id=165)
- **Query**: Q-CI-02 — Peer Comparison
- **Period**: LTM (2025-06-17 to 2026-06-17)
- **Row count**: 1
- **Run date**: 2026-06-17


| org_shortname | org_name | segment | peer_standing | orders_vs_peer_pct | logins_vs_peer_pct | mrr_vs_peer_pct | peer_orders_median | peer_logins_median | peer_mrr_median |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| hfg | Hubbardton Forge | Platform-Embedded | On Track | 13 | 114.70 | 78.30 | 2,764 | 6,896 | 1,685 |

### Q-CI-03_results.md

# Q-CI-03 Results — Hubbardton Forge (hfg, org_id=165)
- **Query**: Q-CI-03 — Feature Adoption Benchmarking
- **Period**: LTM (2025-06-17 to 2026-06-17)
- **Row count**: 1
- **Run date**: 2026-06-17


| org_shortname | org_name | segment | feature_depth | has_clicky_portal | arr |
| --- | --- | --- | --- | --- | --- |
| hfg | Hubbardton Forge | Platform-Embedded | 7 | 1 | 35,540 |

### Q-CI-03_benchmarks_results.md

# Q-CI-03-bench Results — Hubbardton Forge (hfg, org_id=165)
- **Query**: Q-CI-03-bench — Segment Benchmarks Monthly
- **Period**: LTM (2025-06-17 to 2026-06-17)
- **Row count**: 3
- **Run date**: 2026-06-17


| segment | benchmark_month | org_count | submit_order_p10 | submit_order_p25 | submit_order_median | submit_order_p75 | submit_order_p90 | total_logins_p25 | total_logins_median | total_logins_p75 | search_products_p25 | search_products_median | search_products_p75 | mrr_p25 | mrr_median | mrr_p75 | arr_p25 | arr_median | arr_p75 | feature_kit_items_pct | feature_portal_orders_pct | feature_sales_portal_pct | feature_library_pct | feature_pdf_catalog_pct | feature_cpq_pct | created_at |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Platform-Embedded | 2026-06-01 | 48 | 561 | 992 | 2,764 | 4,600 | 7,927 | 4,922 | 6,896 | 9,296 | 20,725 | 36,666 | 45,385 | 0 | 1,685 | 2,030 | 0 | 16,980 | 25,555 | 0.29 | 0.67 | 0.67 | 1 | 1 | 0.40 | 2026-06-01 10:00 |
| Platform-Embedded | 2026-05-01 | 47 | 578 | 1,045 | 2,891 | 5,553 | 7,484 | 4,757 | 6,848 | 9,186 | 19,425 | 35,124 | 44,759 | 0 | 1,685 | 2,030 | 0 | 16,980 | 25,555 | 0.30 | 0.66 | 0.66 | 1 | 1 | 0.40 | 2026-05-01 10:00 |
| Platform-Embedded | 2026-04-01 | 47 | 543 | 935 | 2,748 | 5,196 | 7,092 | 4,681 | 6,458 | 8,730 | 18,101 | 33,085 | 44,759 | 0 | 1,685 | 2,030 | 0 | 16,980 | 25,555 | 0.28 | 0.66 | 0.66 | 1 | 1 | 0.40 | 2026-04-01 10:00 |

### Q-CI-05_results.md

(not present — file does not exist or is empty)

### peer_benchmark_extract.md

(not present — file does not exist or is empty)
