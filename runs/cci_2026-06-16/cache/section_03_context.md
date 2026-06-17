# Section 3 Context Bundle — Currey & Company (cci)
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

## Section Guide — section_03_product.md

# Section Guide: Product Intelligence
> **v3.0** — signal-first architecture. Item-level intelligence, not category summaries.

## Section Identity

- **id**: `product`
- **title**: Product Intelligence
- **section number**: 3
- **include when**: `signal_rank.md` shows ≥ 1 P0/P1 signal with `Section Home = Product Intelligence` OR alternate data gate passes (`HAS_INVENTORY = true` AND `HAS_SALES_DATA = true`)
- **skip when**: < 1 P0/P1 product-level signal fired AND alternate data gate fails (neither `HAS_INVENTORY` nor `HAS_SALES_DATA` is true)

## Query Inputs

Read these cache files:

- `cache/signal_rank.md` — ranked signal manifest
- `cache/Q-07_results.md` — Catalog completeness
- `cache/Q-37_results.md` — Top items by revenue with inventory position
- `cache/Q-38a_results.md` — Item velocity trends
- `cache/Q-39_results.md` — Collection/category mix and YoY change
- `cache/Q-42_results.md` — New introduction performance (also provides total new-item count consumed by subsection 6)
- `cache/Q-59_results.md` — Fill rate & backorder revenue impact (**MANDATORY when gate met**)
- `cache/Q-61_results.md` — New introduction adoption gap — returns ONLY items with ≥1 buyer
- `cache/Q-ORG-GHOST_results.md` — Ghost SKU detection
- `cache/Q-ORG-STOCKOUT_results.md` — Stock-out impact with customer cross-reference
- `cache/Q-ORG-NEWITEM_results.md` — New item adoption gaps
- `cache/gate_flags.md` — for `HAS_SALES_DATA`, `HAS_INVENTORY`, `HAS_CART`, `HAS_PORTAL_ORDERS`, `HAS_NEW_ITEMS`
- `cache/section_confidence.md` — for `SECTION_CONFIDENCE_3` tier

---

## Fragment Structure

Uses the standard `<details class="section-collapse">` wrapper per shared_rules.md Section E.

```
Section ID: product
Section Number: §3
```

---

## PRE-BUILD GATE CHECK

Before rendering any subsection, evaluate these mandatory gates. If a MANDATORY subsection's gate is met, it **must** appear in the fragment — omission is a build defect.

| Subsection | Mandatory? | Gate | Action if gate met |
|---|---|---|---|
| 1. Fill Rate & Revenue Impact (Q-59) | **MANDATORY** | `HAS_PORTAL_ORDERS = true` AND `Q-59_results.md` has data rows | MUST render — omission is a defect |
| 6. New Introduction Performance + Adoption Gap (Q-42/Q-61) | **MANDATORY** when Q-61 gate met | `HAS_PORTAL_ORDERS = true` AND `HAS_NEW_ITEMS = true` AND `Q-61_results.md` has data rows | MUST render full arc (Q-42 metrics + Q-61 table) |
| 8. Catalog Completeness (Q-07) | **MANDATORY** | Always | MUST render |

All other subsections render conditionally based on their individual gates.

**CONFIDENCE HEADER**: Every §3 fragment MUST contain a confidence header **at the top of the section** (immediately after the header metrics, before any subsection content). This is NOT optional — if the confidence header is missing, the fragment is defective. Read `SECTION_CONFIDENCE_3` from `section_confidence.md` — use the EXACT tier value, do NOT infer it from gate flags.

---

## Content Blocks (render in NARRATIVE ARC order)

**Rendering order within this section (strength → intelligence → opportunity → risk):**
3. Top Sellers & Inventory Position (STRENGTH — what's selling well)
7. What's Selling — Category & Collection (INTELLIGENCE — the full picture)
8. Catalog Completeness (INTELLIGENCE — operational health)
6. New Introduction Performance + Adoption Gap (INTELLIGENCE + OPPORTUNITY)
5. Velocity Signals (INTELLIGENCE — accelerating leads, decelerating follows)
1. Fill Rate & Revenue Impact (RISK — operational, render after positive context)
2. Ghost SKU Registry (RISK — catalog gap)
4. Stock-Out Impact Board (RISK — render late)

### 1. Fill Rate & Revenue Impact (Q-59)

**MANDATORY RENDER**: If `cache/Q-59_results.md` exists AND contains data rows AND `HAS_PORTAL_ORDERS = true` in `gate_flags.md`, this subsection MUST appear in the fragment. Omit ONLY when the file is absent, contains zero rows, or the gate is false.

This is a P0-level insight. When fill rate is below 85%, it leads the section as the most urgent product signal.

**Data source**: `cache/Q-59_results.md`

**Rendering**:

**Part A — Org Fill Rate (from the `ORG_SUMMARY` row):**

Render a `.metrics-grid` with 2–3 metric cards:
- **Fill Rate**: `fill_rate_pct` displayed as `XX.X%` with badge:
  - `.badge.ok` if ≥ 95%
  - `.badge.warn` if 85–94.9%
  - `.badge.danger` if < 85%
- **Units Unfilled**: `total_unfilled` with label "Units not shipped (trailing 12 months)"

If fill rate < 85%, add a `.callout.alert`:

```html
<div class="subsection">
  <div class="subsection-title">Fill Rate & Revenue Impact</div>
  <div class="metrics-grid">
    <div class="metric-card">
      <div class="metric-value">{{FILL_RATE_PCT}}% <span class="badge {{BADGE_CLASS}}">{{BADGE_LABEL}}</span></div>
      <div class="metric-label">Order Fulfillment Rate</div>
    </div>
    <div class="metric-card">
      <div class="metric-value">{{UNITS_UNFILLED}}</div>
      <div class="metric-label">Units not shipped (trailing 12 months)</div>
    </div>
  </div>

  {{IF fill_rate < 85%:}}
  <div class="callout alert">
    <div class="callout-title">Fulfillment Below Target</div>
    <p>Your fill rate is {{GAP}} points below the 95% benchmark. At this level, roughly 1 in {{1/(1 - fill_rate)}} ordered units is not being shipped — that's a customer retention risk when buyers learn they can't rely on consistent fulfillment.</p>
  </div>
```

**Part B — Top Backordered Items (from `ITEM` rows):**

Render a table with these exact columns:

| Column | Content |
|--------|---------|
| Item | Item number + description (e.g., "AS41G — CopperSmith Adam Street Lantern") |
| Category | Product category |
| Qty Backordered | Units currently on backorder |
| Customers Affected | Distinct customers waiting |
| Avg Unit Price | Average unit price |
| Exposure | `backorder_exposure` formatted as dollars — units × price |
| Annual Revenue | Trailing 12-month revenue for this item |

Sort by exposure descending (already sorted in cache). Show top 5 visible; remaining in collapsed `<details>`.

```html
  <table>
    <tr>
      <th>Item</th><th>Category</th><th>Qty Backordered</th>
      <th>Customers Affected</th><th>Avg Unit Price</th>
      <th>Exposure</th><th>Annual Revenue</th>
    </tr>
    {{ROWS — sorted by exposure desc, top 5 visible, rest in <details>}}
  </table>

  <div class="callout alert">
    <div class="callout-title">Revenue at Risk from Fulfillment Gaps</div>
    <p>These {{N}} items represent ${{SUM_ANNUAL_REVENUE}} in annualized revenue across {{TOTAL_CUSTOMERS}} customers. Persistent backorders correlate with longer reorder intervals — addressing these stockouts could protect an estimated ${{PROJECTED_AT_RISK}} in annual business.</p>
  </div>

  <div class="what-this-means">
    <p><strong>What this tells you:</strong> An {{FILL_RATE_PCT}}% fill rate means roughly 1 in {{RATIO}} ordered units is not being shipped. Persistent stockouts train buyers to look elsewhere — each unfulfilled order is an opportunity for a competitor to earn the next one. The items above represent your highest-exposure gaps; resolving the top 3 addresses the majority of at-risk revenue.</p>
  </div>
</div>
```

**Claim rules**: "Your order fulfillment rate is X%." Use "fulfillment rate" or "fill rate" interchangeably. The causal link between backorders and reorder decay is always hedged. Never claim "you are losing $X" — say "projected at-risk revenue is estimated at $X if backorder patterns persist." Never use internal table names. Reference items by description, not bare item numbers.

### 2. Ghost SKU Registry (conditional: SIG-ANOMALY-01 fired)

**Gate**: `Q-ORG-GHOST_results.md` has data rows AND any ghost SKU with > $5K LTM revenue.

Every item invoiced with no catalog record. This is a P0 signal — if it fired, it leads after fill rate.

```html
<div class="subsection">
  <div class="subsection-title">Ghost SKU Registry</div>
  <div class="callout alert">
    <div class="callout-title">{{N}} items invoiced with no catalog record</div>
    <p>These items generated ${{TOTAL_REVENUE}} in the trailing 12 months but don't exist in your product catalog. Without a catalog record, reps can't verify stock, customers can't see images, and the item is invisible to your digital ordering tools.</p>
  </div>
  <table>
    <tr><th>Item Code</th><th>LTM Revenue</th><th>Units Sold</th><th>Customers Ordering</th></tr>
    {{ROWS — sorted by LTM revenue desc, top 5 visible, rest in <details>}}
  </table>
  <div class="what-this-means">
    <p><strong>What this tells you:</strong> Each ghost SKU is a catalog gap — revenue is flowing for items your platform can't present, price, or track inventory for. Adding these items to your catalog takes minutes and immediately makes them orderable, searchable, and reportable. Start with the highest-revenue items.</p>
  </div>
</div>
```

"Customers Ordering" column: list customer names (up to 3), with "+N more" if > 3.

### 3. Top Sellers & Inventory Position (Q-37)

**Gate**: `HAS_SALES_DATA = true` AND `HAS_INVENTORY = true` (both required)

**Data source**: `cache/Q-37_results.md`

Top-selling products with their current inventory status — the intersection of demand and supply. Surface proven sellers and flag inventory gaps before they become stockouts.

```html
<div class="subsection">
  <div class="subsection-title">Top Sellers & Inventory Position</div>
  <table>
    <tr>
      <th>Item</th><th>Category</th><th>LTM Revenue</th><th>Units Sold</th>
      <th>Qty Available</th><th>On Hand</th><th>Backorder</th><th>Next Receipt</th>
    </tr>
    {{ROWS — sorted by LTM revenue desc, top 10 visible, rest in <details>}}
  </table>
  <div class="what-this-means">
    <p><strong>What this tells you:</strong> These are your highest-revenue products and their current supply position. Items with strong sales and zero or low available inventory are your most urgent replenishment priorities — they have proven demand and an empty shelf. Items with healthy stock represent revenue you can reliably fulfill. Focus on any top seller where Qty Available is zero and Next Receipt is blank or more than 30 days out.</p>
  </div>
</div>
```

**Column details:**
- "Item": Description with item code in parentheses (e.g., "CopperSmith Adam Street Lantern (AS41G)")
- "Qty Available": Render `0` with `.badge.danger`
- "Backorder": Render values > 0 with `.badge.warn`
- "Next Receipt": Date if available, "Unknown" with `.badge.warn` if not
- Top 10 visible, remaining in collapsed `<details>`

**`what-this-means` close**: Frame around revenue protection. These are proven sellers — quantify the cumulative LTM revenue of the top items shown. Call out any item with zero availability and no scheduled receipt date as the highest-risk gap. Tone: "Your best-sellers are generating demand you can't fill right now. The [item with no receipt date] has no restock scheduled — that's the most urgent gap."

### 4. Stock-Out Impact Board (conditional: SIG-ANOMALY-02 fired)

**Gate**: `Q-ORG-STOCKOUT_results.md` has data rows AND top-selling items at zero inventory.

Top items at zero stock cross-referenced with who buys them and what alternatives exist.

```html
<div class="subsection">
  <div class="subsection-title">Stock-Out Impact Board</div>
  <table>
    <tr>
      <th>Item</th><th>Description</th><th>Collection</th>
      <th>LTM Revenue</th><th>Units Sold</th><th>Qty Available</th>
      <th>Next Receipt</th><th>Top Customers Impacted</th><th>Alternatives (in-stock)</th>
    </tr>
    {{ROWS — sorted by LTM revenue desc, top 5 visible, rest in <details>}}
  </table>
  <div class="what-this-means">
    <p><strong>What this tells you:</strong> These items are generating demand you can't fulfill. Each stocked-out SKU is an active revenue leak — customers who reorder these items regularly will either wait (losing urgency), substitute (losing margin control), or go elsewhere. Prioritize items where the next receipt date is blank or > 30 days out.</p>
  </div>
</div>
```

**Column details:**
- "Qty Available": Render `0` with `.badge.danger`
- "Next Receipt": Date if available, "Unknown" with `.badge.warn` if not
- "Top Customers Impacted": Up to 3 customer names by LTM revenue for that item, with their individual LTM spend on the item
- "Alternatives (in-stock)": Up to 3 items from the same collection with qty_available > 0. Show item code, description, qty available. If no alternatives exist, show "None in collection" with `.badge.warn`

### 5. Velocity Signals (conditional: Q-38a has acceleration/deceleration data)

**Gate**: `Q-38a_results.md` has item-level velocity trends showing meaningful acceleration or deceleration. Proxy: `HAS_PORTAL_ORDERS = true` and ≥ 3 real products with velocity data after filtering fee items and freight charges.

Items with growing demand vs. fading demand, with customer attribution showing WHO is driving the change.

```html
<div class="subsection">
  <div class="subsection-title">Item Velocity Signals</div>

  <div class="callout opportunity">
    <div class="callout-title">Accelerating Items</div>
  </div>
  <table>
    <tr><th>Item</th><th>Description</th><th>Collection</th><th>QoQ Revenue Change</th><th>LTM Revenue</th><th>Top Customers Driving Growth</th></tr>
    {{TOP 5 ACCELERATING ITEMS}}
  </table>

  <div class="callout alert">
    <div class="callout-title">Decelerating Items</div>
  </div>
  <table>
    <tr><th>Item</th><th>Description</th><th>Collection</th><th>QoQ Revenue Change</th><th>LTM Revenue</th><th>Customers Pulling Back</th></tr>
    {{TOP 5 DECELERATING ITEMS}}
  </table>

  <div class="what-this-means">
    <p><strong>What this tells you:</strong> Accelerating items represent demand to protect — ensure inventory and rep awareness. Decelerating items may signal product lifecycle maturity, competitive substitution, or changing customer preferences. The customer attribution tells you whether the shift is broad-based or driven by one or two accounts changing behavior.</p>
  </div>
</div>
```

**Customer attribution columns:**
- "Top Customers Driving Growth": Up to 3 customers with the largest positive revenue change for that item, with dollar delta
- "Customers Pulling Back": Up to 3 customers with the largest negative revenue change, with dollar delta

QoQ Revenue Change: use `.badge.ok` for growth, `.badge.danger` for decline. Show as percentage and absolute dollars.

**Omission rule**: If after filtering fee items fewer than 3 real products remain with meaningful velocity data, omit this subsection silently.

### 6. New Introduction Performance (Q-42) + Adoption Gap (Q-61/Q-ORG-NEWITEM)

**Gate (Part A — Q-42)**: `HAS_SALES_DATA = true`
**Gate (Part B — Q-61)**: `HAS_PORTAL_ORDERS = true` AND `HAS_NEW_ITEMS = true` AND `cache/Q-61_results.md` has data rows. **MANDATORY when gate met.**

**Data sources**:
- `cache/Q-42_results.md` — new introduction performance and total new-item count
- `cache/Q-61_results.md` — contains ONLY items with ≥1 buyer (the adopted items)
- `cache/Q-ORG-NEWITEM_results.md` — new item adoption gaps with customer cross-reference

**Narrative arc**: This subsection tells a complete story: how many new items launched → what revenue they generated → how broadly accounts adopted them → where the traction gap is → what to do about it.

**Part A — Launch Metrics (Q-42):**

Render a `.metrics-grid` with:
- **New Items**: total count of new introductions
- **Revenue Generated**: total revenue from new items (with time qualifier)

Follow with a brief prose note identifying any notable collection or category trends among new items. If any collection has multiple new items with zero sales, flag it as warranting attention.

**Part B — Adoption Gap (Q-61 + Q-ORG-NEWITEM):**

When Q-61 gate is met, derive key metrics (Q-61 returns only adopted items, so totals must be cross-referenced with Q-42):
- `total_new_items` = total new item count from Q-42
- `adopted_items` = row count of Q-61
- `adoption_rate` = `adopted_items / total_new_items` as percentage
- `zero_traction_count` = `total_new_items - adopted_items`
- `adopted_revenue` = sum of `revenue` column in Q-61

Open Part B with a `.callout.insight` titled "New Introduction Adoption" summarizing all five derived metrics in a single narrative sentence:

Example: "You launched 369 new items. 30 have been ordered by at least one account (8% adoption), generating $911K in trailing-12-month revenue. 339 items have zero traction."

Then render:

**(i) Top Performers** — from Q-61 rows, sorted by revenue descending (show top 5–8 visible; remaining in collapsed `<details>`):

| Column | Content |
|--------|---------|
| Item | `description` (fall back to `item_number` only if description is blank — never expose raw item codes as the primary identifier) |
| Category | `category` |
| Buyers | `buyers` |
| Qty Sold | `qty_ordered` |
| Revenue | `revenue` formatted as currency |
| List Price | `list_price` formatted as currency |

**(ii) Zero-Traction Callout** — Q-61 returns only adopted items, so individual zero-traction items are **not available** in the data. Render a `.callout.warn` (NOT a table) with:
- Title: "Zero-Traction New Items"
- Body: "`zero_traction_count` new items have zero orders in the trailing 12 months. These may need rep attention, merchandising updates, or pricing review. High-list-price items with no traction represent the largest opportunity cost."

**IMPORTANT**: Do NOT render an empty zero-traction `<table>` with an empty `<tbody>`. The count-based callout is the correct treatment when individual zero-traction rows are not in the query results.

**(iii) Customer Cross-Reference (Q-ORG-NEWITEM):**

When `Q-ORG-NEWITEM_results.md` has data rows, cross-reference new introductions with customers who buy heavily from the same collection but haven't tried the new items.

```html
  {{FOR EACH COLLECTION WITH UNADOPTED NEW ITEMS:}}
  <p class="prose"><strong>{{COLLECTION_NAME}}:</strong> {{M}} new items, $0 platform revenue. Customers who buy deeply in {{COLLECTION_NAME}} but haven't tried the new items:</p>
  <table>
    <tr><th>Customer</th><th>Collection Spend (LTM)</th><th>New Items Purchased</th></tr>
    {{ROWS — customers with high collection spend and 0 new item purchases}}
  </table>
```

Group by collection. Show up to 3 collections with the highest gap (most new items × most collection-active customers). Customers in each collection table: top 5 by collection spend, rest in `<details>`.

```html
<div class="subsection">
  <div class="subsection-title">New Introduction Performance & Adoption</div>

  <div class="metrics-grid">
    <div class="metric-card">
      <div class="metric-value">{{TOTAL_NEW_ITEMS}}</div>
      <div class="metric-label">New Items Launched</div>
    </div>
    <div class="metric-card">
      <div class="metric-value">${{NEW_ITEM_REVENUE}}</div>
      <div class="metric-label">Revenue from new items (trailing 12 months)</div>
    </div>
  </div>

  {{IF Q-61 gate met:}}
  <div class="callout insight">
    <div class="callout-title">New Introduction Adoption</div>
    <p>You launched {{TOTAL_NEW_ITEMS}} new items. {{ADOPTED_ITEMS}} have been ordered by at least one account ({{ADOPTION_RATE}}% adoption), generating ${{ADOPTED_REVENUE}} in trailing-12-month revenue. {{ZERO_TRACTION_COUNT}} items have zero traction.</p>
  </div>

  {{TOP PERFORMERS TABLE}}

  <div class="callout warn">
    <div class="callout-title">Zero-Traction New Items</div>
    <p>{{ZERO_TRACTION_COUNT}} new items have zero orders in the trailing 12 months. These may need rep attention, merchandising updates, or pricing review. High-list-price items with no traction represent the largest opportunity cost.</p>
  </div>

  {{COLLECTION CROSS-REFERENCE TABLES from Q-ORG-NEWITEM}}

  <div class="what-this-means">
    <p><strong>What this tells you:</strong> An {{ADOPTION_RATE}}% adoption rate means {{ZERO_TRACTION_COUNT}} new items haven't reached a single buyer yet. The top performers prove the line has appeal — the gap is in awareness and rep activation. Focused training on new introductions and featured placement in rep-facing lists can close this gap. The customer cross-reference above shows your warmest leads — accounts already buying from the same collections who simply haven't been shown the new additions.</p>
  </div>
</div>
```

**When Q-61 gate is NOT met** (Part A only renders): Make the `what-this-means` close self-contained — focus on revenue per new item, which collections are gaining traction, and whether launch velocity meets expectations.

**Claim rules**: "You launched X new items. Y have been purchased by at least one account." Never expose item_number if it contains internal codes — use description. Frame zero-traction items as opportunity, not failure: "may need attention" not "are failing."

### 7. What's Selling — Category & Collection Breakdown (Q-39)

**Gate**: `HAS_SALES_DATA = true`

**Data source**: `cache/Q-39_results.md` (which may produce separate category and collection result files)

The full category and collection performance view. Render as a **single subsection** — do not split into separate subsections for category and collection.

**Part A — Category Breakdown:**

Lead with a `.callout.insight` identifying the dominant category by sales share and any collections with outsized per-item performance.

Table columns:
- Category
- Qty Sold
- Sales
- Items
- Sales/Item

**Part B — Collection Breakdown (in collapsed `<details>`):**

Table columns:
- Collection
- Items
- Qty Sold
- Sales

**Part C — Significant Mix Shifts (conditional callout within this subsection):**

If `Q-39_results.md` shows categories or collections gaining or losing > 3 share points YoY, include a `.callout.insight` with the significant movers. This replaces the previous standalone Collection Mix Evolution subsection.

```html
<div class="subsection">
  <div class="subsection-title">What's Selling — Category & Collection Breakdown</div>

  <div class="callout insight">
    <div class="callout-title">{{DOMINANT_CATEGORY}} drives {{SHARE}}% of sales</div>
    <p>{{DOMINANT_CATEGORY}} accounts for {{SHARE}}% of total revenue across {{ITEM_COUNT}} items. {{COLLECTION_NOTE — e.g., "The Artisan collection stands out with $X per item, 2× the category average."}}</p>
  </div>

  <table>
    <tr><th>Category</th><th>Qty Sold</th><th>Sales</th><th>Items</th><th>Sales/Item</th></tr>
    {{CATEGORY ROWS — all categories, sorted by sales desc}}
  </table>

  <details class="table-collapse">
    <summary>Collection Breakdown ({{N}} collections)</summary>
    <table>
      <tr><th>Collection</th><th>Items</th><th>Qty Sold</th><th>Sales</th></tr>
      {{COLLECTION ROWS — sorted by sales desc}}
    </table>
  </details>

  {{IF any collection shifted > 3 share points YoY:}}
  <div class="callout insight">
    <div class="callout-title">Significant Category Movement</div>
    <p>{{N}} collections shifted more than 3 share points year-over-year:</p>
  </div>
  <table>
    <tr><th>Collection</th><th>Prior Share</th><th>Current Share</th><th>Change</th><th>Top Item Driving Change</th><th>Top Customer Driving Change</th></tr>
    {{ROWS — only collections with > 3pt shift, sorted by absolute change desc}}
  </table>

  <div class="what-this-means">
    <p><strong>What this tells you:</strong> {{DOMINANT_CATEGORY}}'s concentration means your revenue is heavily dependent on one product category — that's both a strength (clear market fit) and a risk (limited diversification). Collections with high sales-per-item signal strong rep confidence and customer pull. Categories with low sales per item may need merchandising support or rep training. {{IF SHIFTS EXIST: "The year-over-year shifts aren't random — they reflect changing customer preferences, successful product introductions, or competitive pressure."}}</p>
  </div>
</div>
```

"Change" column (if shifts rendered): `.badge.ok` for positive shifts, `.badge.danger` for negative. Show as "+X.Xpp" or "-X.Xpp" (percentage points).

### 8. Catalog Completeness (Q-07)

**Gate**: Always (all accounts with a product catalog)

**Data source**: `cache/Q-07_results.md`

```html
<div class="subsection">
  <div class="subsection-title">Catalog Completeness</div>
  <table>
    <tr><th>Visibility</th><th>Products</th><th>Missing Images</th><th>Missing Price</th><th>Complete %</th></tr>
    {{ROWS — Visible / Hidden}}
  </table>

  {{IF completeness < 90%:}}
  <div class="callout alert">
    <div class="callout-title">Catalog Below 90% Complete</div>
    <p>{{COUNT}} visible products are missing images or pricing. Incomplete products are products reps can't confidently present — that's potential revenue left on the table from items your team can't effectively sell.</p>
  </div>

  <div class="what-this-means">
    <p><strong>What this tells you:</strong> {{IF completeness >= 95%: "Your catalog is in strong shape — reps have the images and pricing they need to sell confidently. Maintaining this standard protects your digital selling effectiveness."}} {{IF completeness < 95%: "{{COUNT}} visible items are missing images or pricing, which means reps may skip them in presentations — that's potential revenue left on the table from products your team can't effectively sell. Completing these records is the lowest-effort improvement available."}}</p>
  </div>
</div>
```

**Cross-reference to other sections**: For operational catalog completeness recommendations (upload images, refresh pricing, close configuration gaps), reference the Platform section if it exists: "See Platform Health Check for specific catalog remediation actions." Do NOT include operational "upload X images" or "refresh Y price levels" recommendations in this subsection — those belong in platform-level operational guidance.

---

## Section-Level What-This-Means (MANDATORY)

After all subsections, one `.what-this-means` for the entire section. Max 3 sentences:

1. The most urgent product-level action (restock, catalog update, new item push, fill rate remediation)
2. The revenue at risk if nothing changes
3. (Optional) What additional data would enable (e.g., item-level time-series for demand prediction)

---

## Data Confidence Header (MANDATORY — ALWAYS AT TOP)

**⚠ ENFORCEMENT: If this header is missing from the rendered section, the fragment is DEFECTIVE. Do NOT skip it under any circumstances.**

**You MUST render this header.** Follow the numbered steps below exactly. Do NOT skip or reorder them.

**STEP 1 — Read the tier (MANDATORY).** Open `cache/section_confidence.md` and read the EXACT value of `SECTION_CONFIDENCE_3`. It is one of: `FULL`, `STRONG`, `PARTIAL`, `LIMITED`. **Use THIS value. Do NOT infer or recompute the tier from gate flags — the data gathering script already computed it.**

**STEP 2 — Select the template** matching the tier from STEP 1:

| STEP 1 value | Template | Label |
|---|---|---|
| `FULL` | `§3-FULL` | `FULL PICTURE` |
| `STRONG` | `§3-STRONG` | `STRONG VIEW` |
| `PARTIAL` | `§3-PARTIAL` | `PARTIAL VIEW` |
| `LIMITED` | `§3-STRONG` (with `.limited` class) | `LIMITED VIEW` |

Resolve template variables: `{{PRODUCT_COUNT}}` from `gate_flags.md` (omit parenthetical if unavailable). For STRONG: resolve `{{SOURCES_PRESENT}}`, `{{STALE_SOURCE}}`, `{{STALE_DATE}}` from Q-08 if available. If STRONG variables can't be resolved, fall back to `§3-PARTIAL`.

**STEP 3 — Position the header:**
**ALWAYS place the confidence header immediately after the header metrics, BEFORE the first subsection content.** This applies to ALL tiers including FULL. The header tells the reader upfront how complete the data picture is.

**STEP 4 — Build the HTML:**

```html
<div class="data-confidence">
  <span class="data-confidence-label">{{TIER_LABEL}}</span>
  <span class="data-confidence-action">{{TEMPLATE_TEXT}}</span>
</div>
```

If STEP 1 value is `LIMITED`, use:

```html
<div class="data-confidence limited">
  <span class="data-confidence-label">LIMITED VIEW</span>
  <span class="data-confidence-action">{{TEMPLATE_TEXT}}</span>
</div>
```

---

## Highlight File Output

Save `cache/section_03_highlights.md`:

- 2–4 candidate highlights from the strongest product signals
- Each: bold headline, one sentence context, dollar figure, signal_id, `[→ §product]`
- 0–1 priority action candidates with urgency level

---

## Conditional Subsection Checklist (verify before saving fragment)

| # | Subsection | Gate | Mandatory? | Verify |
|---|-----------|------|------------|--------|
| 1 | Fill Rate & Revenue Impact (Q-59) | `HAS_PORTAL_ORDERS = true` + Q-59 has data rows | **YES** | rendered / correctly skipped |
| 2 | Ghost SKU Registry (Q-ORG-GHOST) | SIG-ANOMALY-01 fired + ghost SKU with > $5K LTM revenue | No | rendered / correctly skipped |
| 3 | Top Sellers & Inventory Position (Q-37) | `HAS_SALES_DATA` AND `HAS_INVENTORY` both true | No | rendered / correctly skipped |
| 4 | Stock-Out Impact Board (Q-ORG-STOCKOUT) | SIG-ANOMALY-02 fired + top-selling items at zero inventory | No | rendered / correctly skipped |
| 5 | Velocity Signals (Q-38a) | `HAS_PORTAL_ORDERS = true` + ≥ 3 real products with velocity data | No | rendered / correctly skipped |
| 6 | New Introduction Performance + Adoption Gap (Q-42/Q-61/Q-ORG-NEWITEM) | Part A: `HAS_SALES_DATA = true`. Part B: `HAS_PORTAL_ORDERS` AND `HAS_NEW_ITEMS` both true + Q-61 has data rows | **Part B: YES** when gate met | rendered / correctly skipped |
| 7 | What's Selling — Category & Collection (Q-39) | `HAS_SALES_DATA = true` | No | rendered / correctly skipped |
| 8 | Catalog Completeness (Q-07) | Always | **YES** | rendered |

**Structural checks (also verify before saving):**

| Check | Rule | Pass? |
|-------|------|-------|
| `what-this-means` count | Equals rendered subsection count | ☐ |
| Section-level `what-this-means` | Present, max 3 sentences | ☐ |
| Fill Rate rendering | Q-59 uses `.metrics-grid` + table + `.callout.alert` for revenue at risk | ☐ |
| Zero-traction rendering | Q-61 uses `.callout.warn` count — no empty `<table><tbody></tbody></table>` | ☐ |
| Q-42 → Q-61 narrative arc | Subsection 6 Part A tees up Part B when both render | ☐ |
| Mix shift callout | >3pt shifts rendered as callout within subsection 7, not as standalone subsection | ☐ |
| Catalog cross-reference | Q-07 does NOT include operational "upload X images" recommendations | ☐ |
| Forbidden phrases | No "ERP," no raw item codes as primary identifiers, no "Mixpanel," no segment labels, no internal table names | ☐ |
| Confidence header | Present **at top of section** (after metrics, before subsections), matches `SECTION_CONFIDENCE_3` tier, template variables resolved | ☐ |
| Adoption metrics | `total_new_items` from Q-42, `adopted_items` from Q-61 row count, math correct | ☐ |
| `cache/section_03_highlights.md` | Saved with 2–4 highlights | ☐ |
| Every dollar figure has a time qualifier | ☐ | |
| Every finding names specific items and customers | No "your products are stocking out" | ☐ |
| Tables: top N visible, remainder in `<details>` collapse | Per subsection spec | ☐ |
| Mandatory subsections rendered when gate met | Fill Rate, Catalog Completeness, Q-61 adoption gap | ☐ |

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

### Q-07_results.md

# Q-07 Results — Currey & Company (cci, org_id=161)
- **Query**: Q-07 — Catalog Completeness Score
- **Period**: LTM (2025-06-16 to 2026-06-16)
- **Row count**: 2
- **Run date**: 2026-06-16


| visibility | total_products | missing_images | missing_price | completeness_pct |
| --- | --- | --- | --- | --- |
| hidden | 2,745 | 277 | 2 | 89.90 |
| visible | 3,385 | 144 | 17 | 95.70 |

### Q-37_results.md

# Q-37 Results — Currey & Company (cci, org_id=161)
- **Query**: Q-37 — Inventory × Sales Intelligence (OOS Top Sellers)
- **Period**: LTM (2025-06-16 to 2026-06-16)
- **Row count**: 0
- **Run date**: 2026-06-16


*(No data returned)*

### Q-38a_results.md

# Q-38a Results — Currey & Company (cci, org_id=161)
- **Query**: Q-38a — Product Velocity Trend
- **Period**: LTM (2025-06-16 to 2026-06-16)
- **Row count**: 0
- **Run date**: 2026-06-16


*(No data returned)*

### Q-39_category_results.md

# Q-39-cat Results — Currey & Company (cci, org_id=161)
- **Query**: Q-39-cat — Line Analysis by Category
- **Period**: LTM (2025-06-16 to 2026-06-16)
- **Row count**: 0
- **Run date**: 2026-06-16


*(No data returned)*

### Q-39_collection_results.md

# Q-39-col Results — Currey & Company (cci, org_id=161)
- **Query**: Q-39-col — Line Analysis by Collection
- **Period**: LTM (2025-06-16 to 2026-06-16)
- **Row count**: 0
- **Run date**: 2026-06-16


*(No data returned)*

### Q-42_results.md

# Q-42 Results — Currey & Company (cci, org_id=161)
- **Query**: Q-42 — New Item Performance
- **Period**: LTM (2025-06-16 to 2026-06-16)
- **Row count**: 0
- **Run date**: 2026-06-16


*(No data returned)*

### Q-59_results.md

# Q-59 Results — Currey & Company (cci, org_id=161)
- **Query**: Q-59 — Fill Rate & Backorder Revenue Impact
- **Period**: LTM (2025-06-16 to 2026-06-16)
- **Row count**: 1
- **Run date**: 2026-06-16


| row_type | item_number | item_description | category | fill_rate_pct | total_unfilled | qty_backordered | affected_customers | avg_unit_price | backorder_exposure | annual_revenue | annual_buyers |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| ORG_SUMMARY | — | — | — | 81.50 | 27,996 | — | — | — | — | — | — |

### Q-61_results.md

# Q-61 Results — Currey & Company (cci, org_id=161)
- **Query**: Q-61 — New Introduction Adoption Gap
- **Period**: LTM (2025-06-16 to 2026-06-16)
- **Row count**: 30
- **Run date**: 2026-06-16


| item_number | description | category | buyers | qty_ordered | revenue | orders | list_price |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 9000-1439 | Magnum Opus Medium Chandelier | LIGCHANDELIER | 23 | 25 | 83,326.25 | 25 | 7,490 |
| 9000-1426 | Winterberry Chandelier | LIGCHANDELIER | 25 | 29 | 79,560 | 29 | 6,240 |
| 9000-1430 | Oblivion Chandelier | LIGCHANDELIER | 48 | 49 | 76,237.20 | 48 | 3,240 |
| 9000-1475 | Glazen Tulpen Chandelier | LIGCHANDELIER | 23 | 25 | 56,586.60 | 24 | 4,990 |
| 9000-1440 | Crystal Bud Large Ring Chandelier | LIGCHANDELIER | 12 | 13 | 45,303.30 | 13 | 7,990 |
| 9000-1432 | Weston Oval Chandelier | LIGCHANDELIER | 23 | 25 | 41,700.80 | 25 | 3,890 |
| 9000-1438 | Leda Chandelier | LIGCHANDELIER | 14 | 14 | 40,688.80 | 14 | 7,240 |
| 9000-1437 | Odile Chandelier | LIGCHANDELIER | 11 | 13 | 40,402.20 | 12 | 6,990 |
| 3000-0339 | Evie Large Burl Credenza | FURCABINETS&C | 12 | 12 | 35,806.20 | 13 | 7,190 |
| 9000-1443 | Seaward Extra Large Chandelier | LIGCHANDELIER | 9 | 10 | 31,458 | 9 | 7,490 |
| 9000-1454 | Electra Oval Chandelier | LIGCHANDELIER | 9 | 9 | 30,259.60 | 9 | 7,490 |
| 3000-0346 | Virtuosity Bar Cabinet | FURACCENTPIEC | 11 | 11 | 28,527.80 | 11 | 5,740 |
| 9000-1479 | Volterra Three-Tier Chandelier | LIGCHANDELIER | 11 | 12 | 26,420.80 | 12 | 6,740 |
| 3000-0341 | Evie Burl Chest | FURCHESTS&NIG | 8 | 14 | 26,404 | 10 | 4,600 |
| 3000-0343 | Evie Burl Writing Desk | FURDESKS&VANI | 12 | 14 | 23,438.40 | 15 | 4,560 |
| 3000-0345 | Virtuosity Credenza | FURCABINETS&C | 5 | 5 | 22,906 | 5 | 8,810 |
| 6000-1108 | Kora Large Blue Table Lamp | LIGTABLELAMPS | 16 | 23 | 21,696 | 16 | 1,920 |
| 2000-0052 | Dunmore Medium Bench | OUTSEATING | 6 | 7 | 20,784.75 | 7 | 7,490 |
| 9000-1463 | Woodcroft Chandelier | LIGCHANDELIER | 17 | 18 | 20,644.80 | 17 | 2,640 |
| 8000-0187 | Galuchat Green Hourglass Floor Lamp | LIGFLOORLAMPS | 27 | 34 | 20,427.90 | 30 | 1,490 |
| 9000-1431 | Capheira Chandelier | LIGCHANDELIER | 7 | 12 | 20,384.60 | 12 | 4,490 |
| 9000-1469 | Mallow Empire Chandelier | LIGCHANDELIER | 11 | 13 | 19,672.40 | 13 | 3,740 |
| 4000-0269 | Toth C Table | FURTABLES | 35 | 49 | 19,507.95 | 43 | 990 |
| 6700-0037 | Daphne Green Cordless Table Lamp | LIGTABLELAMPS | 25 | 76 | 19,129.60 | 26 | 610 |
| 9000-1433 | Lunaria Gold Oval Chandelier | LIGCHANDELIER | 19 | 20 | 19,060.80 | 20 | 2,280 |
| 1000-0183 | Jericho Mirror | ACCMIRRORS | 19 | 29 | 18,385.98 | 28 | 1,590 |
| 9000-1467 | Mallow Medium Chandelier | LIGCHANDELIER | 14 | 14 | 18,204.40 | 14 | 2,840 |
| 9000-1459 | Whirlwind Medium Pink Chandelier | LIGCHANDELIER | 17 | 19 | 18,188.60 | 19 | 1,990 |
| 9500-0031 | Cabo Medium Outdoor Pendant | LIGPENDANTS | 10 | 15 | 16,264 | 10 | 2,140 |
| 6000-1096 | Tribute Table Lamp | LIGTABLELAMPS | 13 | 28 | 16,023 | 13 | 1,470 |

### Q-ORG-GHOST_results.md

# Q-ORG-GHOST Results — Currey & Company (cci, org_id=161)
- **Query**: Q-ORG-GHOST — Ghost SKU Detection
- **Period**: LTM (2025-06-16 to 2026-06-16)
- **Row count**: 0
- **Run date**: 2026-06-16


*(No data returned)*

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

### Q-ORG-NEWITEM_results.md

# Q-ORG-NEWITEM Results — Currey & Company (cci, org_id=161)
- **Query**: Q-ORG-NEWITEM — New Item Adoption Gap Detection
- **Period**: LTM (2025-06-16 to 2026-06-16)
- **Row count**: 30
- **Run date**: 2026-06-16


| item_number | long_description | collection_code | customers_purchased | total_revenue | should_buy_customers |
| --- | --- | --- | --- | --- | --- |
| 6700-0039 | Wander Antique Brass Cordless Table Lamp | BUNNY WILLIAMS | 1 | 0 | [{'customer_code': 'WAYFAIR', 'customer_name': 'WAYFAIR', 'collection_revenue': 210891.36}, {'customer_code': 'NY LITE', 'customer_name': 'LIGHTING NEW YORK', 'collection_revenue': 73557.4}, {'customer_code': 'CL BOCA', 'customer_name': 'CAPITOL LIGHTING - BOCA RATON', 'collection_revenue': 59972.0}, {'customer_code': '0003330', 'customer_name': 'BUNNY WILLIAMS HOME', 'collection_revenue': 52492.0}, {'customer_code': 'LAMPS +', 'customer_name': 'LAMPS PLUS', 'collection_revenue': 51940.96}, {'customer_code': 'BENNING', 'customer_name': 'LUMENS', 'collection_revenue': 50884.8}, {'customer_code': 'IMPROV', 'customer_name': 'FERGUSON HOME', 'collection_revenue': 50473.61}, {'customer_code': 'FOUNDRY', 'customer_name': 'FOUNDRY LIGHTING', 'collection_revenue': 37224.0}, {'customer_code': 'FER ENT', 'customer_name': 'FERGUSON ENTERPRISES', 'collection_revenue': 37145.0}, {'customer_code': '0019677', 'customer_name': 'DYKES FOOD SERVICE', 'collection_revenue': 36855.0}, {'customer_code': 'LGTOLGY', 'customer_name': 'LIGHTOLOGY', 'collection_revenue': 24032.0}, {'customer_code': 'PBHLITE', 'customer_name': 'PACIFIC BUILDERS HARDWARE LIGHTING', 'collection_revenue': 23952.0}, {'customer_code': 'GOFRAN', 'customer_name': 'GOODFORM FRANCE AND SON', 'collection_revenue': 17300.0}, {'customer_code': 'VAL LIG', 'customer_name': 'VALLEY LIGHT GALLERY', 'collection_revenue': 16999.2}, {'customer_code': 'LIGHTOP', 'customer_name': 'LIGHTOPIA', 'collection_revenue': 16177.2}, {'customer_code': '0018961', 'customer_name': 'TAP 42', 'collection_revenue': 15708.0}, {'customer_code': 'CAI', 'customer_name': 'CAI DESIGNS', 'collection_revenue': 14806.8}, {'customer_code': 'SHADES', 'customer_name': 'SHADES OF LIGHT', 'collection_revenue': 12319.2}, {'customer_code': 'CLD SC', 'customer_name': 'CLASSIC LIGHTING & DESIGN', 'collection_revenue': 11124.5}, {'customer_code': 'GATEVA', 'customer_name': 'GATES INTERIORS, LLC', 'collection_revenue': 10976.0}, {'customer_code': 'PACE GA', 'customer_name': 'PACE LIGHTING', 'collection_revenue': 10867.24}, {'customer_code': 'PLUMDIS', 'customer_name': 'PDI', 'collection_revenue': 10750.2}, {'customer_code': 'BWINC', 'customer_name': 'WILLIAMS LAWRENCE', 'collection_revenue': 10350.0}, {'customer_code': 'HOANHA', 'customer_name': 'HOUSE OF ANTIQUE HARDWARE', 'collection_revenue': 10332.0}] |
| 6700-0040 | Wander Antique Silver Cordless Table Lamp | BUNNY WILLIAMS | 2 | 0 | [{'customer_code': 'WAYFAIR', 'customer_name': 'WAYFAIR', 'collection_revenue': 210891.36}, {'customer_code': 'NY LITE', 'customer_name': 'LIGHTING NEW YORK', 'collection_revenue': 73557.4}, {'customer_code': 'CL BOCA', 'customer_name': 'CAPITOL LIGHTING - BOCA RATON', 'collection_revenue': 59972.0}, {'customer_code': '0003330', 'customer_name': 'BUNNY WILLIAMS HOME', 'collection_revenue': 52492.0}, {'customer_code': 'LAMPS +', 'customer_name': 'LAMPS PLUS', 'collection_revenue': 51940.96}, {'customer_code': 'BENNING', 'customer_name': 'LUMENS', 'collection_revenue': 50884.8}, {'customer_code': 'IMPROV', 'customer_name': 'FERGUSON HOME', 'collection_revenue': 50473.61}, {'customer_code': 'FOUNDRY', 'customer_name': 'FOUNDRY LIGHTING', 'collection_revenue': 37224.0}, {'customer_code': 'FER ENT', 'customer_name': 'FERGUSON ENTERPRISES', 'collection_revenue': 37145.0}, {'customer_code': '0019677', 'customer_name': 'DYKES FOOD SERVICE', 'collection_revenue': 36855.0}, {'customer_code': 'LGTOLGY', 'customer_name': 'LIGHTOLOGY', 'collection_revenue': 24032.0}, {'customer_code': 'PBHLITE', 'customer_name': 'PACIFIC BUILDERS HARDWARE LIGHTING', 'collection_revenue': 23952.0}, {'customer_code': 'GOFRAN', 'customer_name': 'GOODFORM FRANCE AND SON', 'collection_revenue': 17300.0}, {'customer_code': 'VAL LIG', 'customer_name': 'VALLEY LIGHT GALLERY', 'collection_revenue': 16999.2}, {'customer_code': 'LIGHTOP', 'customer_name': 'LIGHTOPIA', 'collection_revenue': 16177.2}, {'customer_code': '0018961', 'customer_name': 'TAP 42', 'collection_revenue': 15708.0}, {'customer_code': 'CAI', 'customer_name': 'CAI DESIGNS', 'collection_revenue': 14806.8}, {'customer_code': 'SHADES', 'customer_name': 'SHADES OF LIGHT', 'collection_revenue': 12319.2}, {'customer_code': 'CLD SC', 'customer_name': 'CLASSIC LIGHTING & DESIGN', 'collection_revenue': 11124.5}, {'customer_code': 'GATEVA', 'customer_name': 'GATES INTERIORS, LLC', 'collection_revenue': 10976.0}, {'customer_code': 'PACE GA', 'customer_name': 'PACE LIGHTING', 'collection_revenue': 10867.24}, {'customer_code': 'PLUMDIS', 'customer_name': 'PDI', 'collection_revenue': 10750.2}, {'customer_code': 'BWINC', 'customer_name': 'WILLIAMS LAWRENCE', 'collection_revenue': 10350.0}, {'customer_code': 'HOANHA', 'customer_name': 'HOUSE OF ANTIQUE HARDWARE', 'collection_revenue': 10332.0}] |
| 6700-0041 | Wander Brass Cordless Table Lamp | BUNNY WILLIAMS | 2 | 0 | [{'customer_code': 'WAYFAIR', 'customer_name': 'WAYFAIR', 'collection_revenue': 210891.36}, {'customer_code': 'NY LITE', 'customer_name': 'LIGHTING NEW YORK', 'collection_revenue': 73557.4}, {'customer_code': 'CL BOCA', 'customer_name': 'CAPITOL LIGHTING - BOCA RATON', 'collection_revenue': 59972.0}, {'customer_code': '0003330', 'customer_name': 'BUNNY WILLIAMS HOME', 'collection_revenue': 52492.0}, {'customer_code': 'LAMPS +', 'customer_name': 'LAMPS PLUS', 'collection_revenue': 51940.96}, {'customer_code': 'BENNING', 'customer_name': 'LUMENS', 'collection_revenue': 50884.8}, {'customer_code': 'IMPROV', 'customer_name': 'FERGUSON HOME', 'collection_revenue': 50473.61}, {'customer_code': 'FOUNDRY', 'customer_name': 'FOUNDRY LIGHTING', 'collection_revenue': 37224.0}, {'customer_code': 'FER ENT', 'customer_name': 'FERGUSON ENTERPRISES', 'collection_revenue': 37145.0}, {'customer_code': '0019677', 'customer_name': 'DYKES FOOD SERVICE', 'collection_revenue': 36855.0}, {'customer_code': 'LGTOLGY', 'customer_name': 'LIGHTOLOGY', 'collection_revenue': 24032.0}, {'customer_code': 'PBHLITE', 'customer_name': 'PACIFIC BUILDERS HARDWARE LIGHTING', 'collection_revenue': 23952.0}, {'customer_code': 'GOFRAN', 'customer_name': 'GOODFORM FRANCE AND SON', 'collection_revenue': 17300.0}, {'customer_code': 'VAL LIG', 'customer_name': 'VALLEY LIGHT GALLERY', 'collection_revenue': 16999.2}, {'customer_code': 'LIGHTOP', 'customer_name': 'LIGHTOPIA', 'collection_revenue': 16177.2}, {'customer_code': '0018961', 'customer_name': 'TAP 42', 'collection_revenue': 15708.0}, {'customer_code': 'CAI', 'customer_name': 'CAI DESIGNS', 'collection_revenue': 14806.8}, {'customer_code': 'SHADES', 'customer_name': 'SHADES OF LIGHT', 'collection_revenue': 12319.2}, {'customer_code': 'CLD SC', 'customer_name': 'CLASSIC LIGHTING & DESIGN', 'collection_revenue': 11124.5}, {'customer_code': 'GATEVA', 'customer_name': 'GATES INTERIORS, LLC', 'collection_revenue': 10976.0}, {'customer_code': 'PACE GA', 'customer_name': 'PACE LIGHTING', 'collection_revenue': 10867.24}, {'customer_code': 'PLUMDIS', 'customer_name': 'PDI', 'collection_revenue': 10750.2}, {'customer_code': 'BWINC', 'customer_name': 'WILLIAMS LAWRENCE', 'collection_revenue': 10350.0}, {'customer_code': 'HOANHA', 'customer_name': 'HOUSE OF ANTIQUE HARDWARE', 'collection_revenue': 10332.0}] |
| 1000-0174 | Tessellate Mirror | — | 1 | 687.80 | — |
| 1000-0177 | Cobbler Whitewash Mirror | — | 1 | 296 | — |
| 1000-0180 | Sentimental Mirror | — | 1 | 0 | — |
| 1000-0181 | Aegis Gold Mirror | — | 0 | 0 | — |
| 1000-0185 | Wolcott Mirror | — | 0 | 0 | — |
| 1000-0187 | Dunmore Arch Mirror | — | 1 | 0 | — |
| 1000-0188 | Deanna Ivory Raffia Rectangular Floor Mirror | — | 1 | 1,116 | — |
| 1000-0189 | Deanna Ivory Raffia Oval Mirror | — | 1 | 908.20 | — |
| 1000-0190 | Tessera Round Mirror | — | 0 | 0 | — |
| 1200-1084 | Hercules Head on Metal Stand | — | 1 | 1,096 | — |
| 1200-1085 | Delos Torso on Metal Stand | — | 1 | 1,421.20 | — |
| 1200-1086 | Cyprus Torso on Metal Stand | — | 0 | 0 | — |
| 1200-1087 | Phoenician Pillar with Capital | — | 0 | 0 | — |
| 1200-1088 | Phoenician Pillar | — | 0 | 0 | — |
| 1200-1090 | Ishtar Fragment on Metal Stand | — | 2 | 1,584 | — |
| 1200-1101 | Le Danseur Bronze | — | 0 | 0 | — |
| 1200-1103 | Hypnos Head on Metal Plinth | — | 0 | 0 | — |
| 1200-1104 | Ashanti Fertility Bronze | — | 0 | 0 | — |
| 1200-1107 | Sunken Boat Barnacle Object | — | 0 | 0 | — |
| 1200-1108 | Seadrift Medium White Vase | — | 2 | 592 | — |
| 1200-1109 | Seadrift Small White Vase | — | 2 | 392 | — |
| 1200-1110 | Bulwark the Bulldog Bronze | — | 0 | 0 | — |
| 1200-1112 | Daisy Blue Small Vase | — | 1 | 268 | — |
| 1200-1113 | Daisy Blue Large Vase | — | 1 | 344 | — |
| 1200-1114 | Anasi Yellow Box Set of 2 | — | 1 | 0 | — |
| 1200-1122 | Orin Green Box Set of 2 | — | 2 | 1,368 | — |
| 1200-1127 | Alba Vase Set of 3 | — | 2 | 717.80 | — |
