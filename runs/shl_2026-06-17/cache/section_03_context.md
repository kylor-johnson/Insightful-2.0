# Section 3 Context Bundle — Savoy House Lighting (shl)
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

(not present — file does not exist or is empty)

### Q-07_results.md

# Q-07 Results — Savoy House Lighting (shl, org_id=41)
- **Query**: Q-07 — Catalog Completeness Score
- **Period**: LTM (2025-06-17 to 2026-06-17)
- **Row count**: 1
- **Run date**: 2026-06-17


| visibility | total_products | missing_images | missing_price | completeness_pct |
| --- | --- | --- | --- | --- |
| visible | 4,984 | 56 | 5 | 98.90 |

### Q-37_results.md

# Q-37 Results — Savoy House Lighting (shl, org_id=41)
- **Query**: Q-37 — Inventory × Sales Intelligence (OOS Top Sellers)
- **Period**: LTM (2025-06-17 to 2026-06-17)
- **Row count**: 20
- **Run date**: 2026-06-17


| item_code | category_code | collection_code | item_description | total_erp_invoiced | total_qty_sold | qty_available | qty_on_hand | qty_on_backorder | next_scheduled_receipt_date |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 9-302-1-322 | SCONC | MONRO | Monroe 1-Light Wall Sconce in Warm Brass | $513,847 | 11,956 | 0 | 0 | 0 | 2026-07-03 |
| 1-2221-6-322 | CHAND | SALER | Salerno 6-Light Chandelier in Warm Brass | $307,800 | 1,674 | 0 | 0 | 0 | 2026-06-21 |
| 7-1804-4-322 | PENDA | CRAWF | Crawford 4-Light Pendant in Warm Brass | $287,622 | 1,366 | 0 | 0 | 0 | 2026-07-11 |
| 7-1774-6-320 | PENDA | ASHBU | Ashburn 6-Light Pendant in Warm Brass and Rope | $234,942 | 559 | 0 | 0 | 0 | 2026-07-16 |
| 1-312-15-322 | CHAND | MIDDL | Middleton 15-Light Chandelier in Warm Brass | $190,193 | 220 | 0 | 0 | 0 | 2026-07-03 |
| 9-303-1-322 | SCONC | MONRO | Monroe 1-Light Wall Sconce in Warm Brass | $188,021 | 3,130 | 0 | 0 | 0 | 2026-07-03 |
| 1-1852-10-89 | DISCO | DISCO | Hudson 10-Light Oval Chandelier in Matte Black | $170,084 | 226 | 0 | 0 | 0 | — |
| 8-4030-3-11 | BATH | OCTAV | Octave 3-Light Bathroom Vanity Light in Polished Chrome | $165,577 | 2,246 | 0 | 0 | 0 | 2026-06-21 |
| 9-7144-1-322 | SCONC | MONRO | Monroe 1-Light Wall Sconce in Warm Brass | $162,751 | 2,784 | 0 | 0 | 0 | 2026-06-17 |
| 7-2918-1-156 | PENDA | ALTA | Alta 1-Light Pendant in Concrete and Brass | $154,966 | 514 | 0 | 0 | 0 | 2026-06-17 |
| 6-133-16-322 | FLUSH | WATKI | Watkins 3-Light Ceiling Light in Warm Brass | $151,094 | 1,741 | 0 | 0 | 0 | 2026-07-03 |
| 9-302-1-109 | SCONC | MONRO | Monroe 1-Light Wall Sconce in Polished Nickel | $133,262 | 1,995 | 0 | 0 | 0 | 2026-08-04 |
| 8-2988-3-322 | BATH | BLAIR | Blair 3-Light Bathroom Vanity Light in Warm Brass | $131,159 | 1,801 | 0 | 0 | 0 | 2026-07-24 |
| 1-1846-4-127 | CHAND | LIVOR | Livorno 4-Light Chandelier in Noble Brass | $129,066 | 406 | 0 | 0 | 0 | 2026-07-10 |
| 7-1850-8-89 | DISCO | DISCO | Hudson 8-Light Pendant in Matte Black | $127,487 | 217 | 0 | 0 | 0 | — |
| 7-1851-12-89 | DISCO | DISCO | Hudson 12-Light Pendant in Matte Black | $122,510 | 184 | 0 | 0 | 0 | — |
| 8-4030-4-322 | BATH | OCTAV | Octave 4-Light Bathroom Vanity Light in Warm Brass | $117,838 | 1,385 | 0 | 0 | 0 | 2026-06-21 |
| 28-FD-690-322 | DISCO | DISCO | Gideon 4-Light LED Fan D'Lier in Warm Brass | $115,154 | 146 | 0 | 0 | 0 | — |
| 26-FD-7806-143 | FANDL | SHEFF | Sheffield 6-Light LED Fan D'Lier in Matte Black with Warm Brass Accents | $113,439 | 303 | 0 | 0 | 0 | — |
| 1-9084-12-13 | CHAND | SHIEL | Shields 12-Light Chandelier in English Bronze | $109,793 | 121 | 0 | 0 | 0 | — |

### Q-38a_results.md

# Q-38a Results — Savoy House Lighting (shl, org_id=41)
- **Query**: Q-38a — Product Velocity Trend
- **Period**: LTM (2025-06-17 to 2026-06-17)
- **Row count**: 0
- **Run date**: 2026-06-17


*(No data returned)*

### Q-39_category_results.md

# Q-39-cat Results — Savoy House Lighting (shl, org_id=41)
- **Query**: Q-39-cat — Line Analysis by Category
- **Period**: LTM (2025-06-17 to 2026-06-17)
- **Row count**: 33
- **Run date**: 2026-06-17


| category_code | total_erp_sales | total_qty | item_count | sales_per_item |
| --- | --- | --- | --- | --- |
| PENDA | $18.3M | 123,582 | 483 | $37,898 |
| CHAND | $15.5M | 62,278 | 411 | $37,807 |
| BATH | $14.0M | 178,100 | 532 | $26,285 |
| SCONC | $9.0M | 151,654 | 462 | $19,485 |
| SEMI | $6.1M | 72,469 | 159 | $38,265 |
| LINEA | $5.0M | 13,997 | 89 | $55,868 |
| FANDL | $4.1M | 11,106 | 52 | $79,499 |
| DISCO | $4.0M | 29,913 | 628 | $6,352 |
| LACEI | $3.6M | 642,137 | 28 | $129,200 |
| OUTWA | $3.0M | 40,094 | 139 | $21,592 |
| FLUSH | $2.5M | 50,829 | 64 | $39,431 |
| LAUND | $1.5M | 59,882 | 23 | $66,777 |
| FAN | $1.5M | 10,503 | 43 | $33,988 |
| LAEXT | $1.0M | 52,175 | 22 | $46,003 |
| MIRRO | $589,391 | 2,519 | 21 | $28,066 |
| MINIP | $452,490 | 7,079 | 28 | $16,160 |
| OUTCH | $320,405 | 1,153 | 5 | $64,081 |
| CONVE | $296,568 | 1,900 | 25 | $11,863 |
| OUTPE | $274,494 | 1,714 | 26 | $10,557 |
| LAMPS | $209,767 | 1,435 | 33 | $6,357 |
| RECHA | $200,308 | 2,743 | 10 | $20,031 |
| OUTCE | $157,399 | 2,966 | 6 | $26,233 |
| OUTPO | $146,086 | 925 | 24 | $6,087 |
| DOWNR | $91,544 | 5,046 | 141 | $649 |
| MINIC | $61,794 | 210 | 1 | $61,794 |
| EXTEN | $54,054 | 5,758 | 50 | $1,081 |
| BULBS | $42,944 | 29,256 | 8 | $5,368 |
| GLASS | $40,049 | 9,402 | 4 | $10,012 |
| CONTR | $35,733 | 1,530 | 13 | $2,749 |
| PARTS | $31,862 | 3,976 | 63 | $506 |
| LABAT | $22,774 | 468 | 25 | $911 |
| LIGHT | $19,512 | 388 | 7 | $2,787 |
| SLOPE | $3,416 | 229 | 13 | $263 |

### Q-39_collection_results.md

# Q-39-col Results — Savoy House Lighting (shl, org_id=41)
- **Query**: Q-39-col — Line Analysis by Collection
- **Period**: LTM (2025-06-17 to 2026-06-17)
- **Row count**: 25
- **Run date**: 2026-06-17


| collection_code | total_erp_sales | total_qty | item_count | sales_per_item |
| --- | --- | --- | --- | --- |
| MCHAN | $4.1M | 34,274 | 131 | $31,537 |
| DISCO | $4.0M | 29,913 | 628 | $6,352 |
| MPEND | $3.7M | 40,554 | 135 | $27,497 |
| MBATH | $3.3M | 51,478 | 121 | $27,671 |
| OCTAV | $3.1M | 42,570 | 64 | $48,120 |
| LADIS | $3.0M | 525,415 | 22 | $136,848 |
| CALHO | $2.8M | 36,472 | 27 | $102,979 |
| MSEMI | $2.6M | 43,935 | 81 | $32,036 |
| MSCON | $2.4M | 49,815 | 162 | $14,932 |
| TOWNS | $2.0M | 10,024 | 24 | $82,814 |
| ORLEA | $2.0M | 1,867 | 6 | $325,038 |
| MCEIL | $1.5M | 11,762 | 49 | $30,716 |
| MONRO | $1.4M | 26,587 | 15 | $95,703 |
| MFLUS | $1.3M | 32,657 | 23 | $58,643 |
| LAUN5 | $1.2M | 41,124 | 9 | $133,524 |
| BOA | $1.2M | 2,013 | 5 | $237,602 |
| MIDDL | $909,077 | 1,923 | 10 | $90,908 |
| SANTIA | $888,053 | 1,405 | 4 | $222,013 |
| LAFLO | $861,848 | 45,854 | 9 | $95,761 |
| GENRY | $857,575 | 4,106 | 21 | $40,837 |
| ALDEN | $772,753 | 7,389 | 8 | $96,594 |
| STOC1 | $766,087 | 2,108 | 2 | $383,044 |
| SALER | $733,038 | 4,344 | 4 | $183,259 |
| ASHE | $697,874 | 5,070 | 4 | $174,469 |
| CAMER | $684,225 | 12,030 | 9 | $76,025 |

### Q-42_results.md

# Q-42 Results — Savoy House Lighting (shl, org_id=41)
- **Query**: Q-42 — New Item Performance
- **Period**: LTM (2025-06-17 to 2026-06-17)
- **Row count**: 199
- **Run date**: 2026-06-17


| collection_code | new_item_count | total_erp_sales | total_qty_sold | sales_per_new_item |
| --- | --- | --- | --- | --- |
| MATIS | 342 | $273,727 | 588 | $800 |
| DARIE | 968 | $267,992 | 1,915 | $277 |
| ORLEA | 146 | $220,849 | 233 | $1,513 |
| MRXBE | 334 | $196,766 | 1,083 | $589 |
| ALTA | 196 | $183,542 | 665 | $936 |
| BLAIR | 817 | $166,062 | 1,931 | $203 |
| MAYNA | 309 | $129,511 | 938 | $419 |
| LAFL3 | 237 | $124,876 | 5,433 | $527 |
| HOLTO | 673 | $119,320 | 1,811 | $177 |
| EDGEM | 436 | $118,247 | 1,301 | $271 |
| MARBE | 73 | $109,765 | 117 | $1,504 |
| MRXON | 243 | $105,060 | 594 | $432 |
| MRXPA | 313 | $100,373 | 709 | $321 |
| RIVAG | 170 | $94,446 | 575 | $556 |
| ORIAN | 188 | $87,048 | 313 | $463 |
| SHERR | 211 | $85,042 | 750 | $403 |
| AQUIT | 96 | $84,600 | 165 | $881 |
| ONCE | 73 | $81,147 | 99 | $1,112 |
| THAYE | 212 | $76,625 | 596 | $361 |
| RYDER | 396 | $72,621 | 2,183 | $183 |
| ANTOL | 117 | $72,372 | 155 | $619 |
| REILI | 136 | $69,220 | 275 | $509 |
| MRXCO | 176 | $63,162 | 353 | $359 |
| MANSE | 217 | $59,448 | 283 | $274 |
| ELSIE | 271 | $58,200 | 404 | $215 |
| OCTAV | 358 | $58,082 | 623 | $162 |
| CHAUN | 203 | $53,342 | 509 | $263 |
| WILLO | 167 | $53,317 | 367 | $319 |
| MOLLY | 209 | $47,386 | 849 | $227 |
| CHAML | 137 | $46,695 | 248 | $341 |
| BALFO | 202 | $46,353 | 315 | $229 |
| EMERY | 206 | $45,482 | 531 | $221 |
| LANCA | 203 | $45,310 | 350 | $223 |
| IRINA | 60 | $43,993 | 96 | $733 |
| LABUL | 55 | $42,381 | 29,349 | $771 |
| SANCT | 111 | $42,339 | 178 | $381 |
| LOMBA | 130 | $41,966 | 223 | $323 |
| SILAS | 124 | $41,549 | 606 | $335 |
| PALMA | 52 | $39,719 | 126 | $764 |
| BARRO | 356 | $38,683 | 762 | $109 |
| LINCO | 86 | $38,230 | 146 | $445 |
| ASHLA | 172 | $36,045 | 297 | $210 |
| PASTI | 85 | $35,651 | 163 | $419 |
| MELIA | 53 | $35,365 | 69 | $667 |
| CORA | 100 | $34,946 | 577 | $349 |
| CATAL | 51 | $34,487 | 104 | $676 |
| MELSA | 132 | $31,793 | 301 | $241 |
| DOVER | 210 | $31,762 | 452 | $151 |
| MAE | 84 | $30,588 | 624 | $364 |
| ARAGO | 79 | $30,039 | 104 | $380 |
| HILLB | 172 | $28,579 | 263 | $166 |
| LOTO | 42 | $27,755 | 53 | $661 |
| MONTR | 94 | $26,663 | 184 | $284 |
| TARTI | 74 | $26,421 | 257 | $357 |
| CONRA | 102 | $25,432 | 170 | $249 |
| ALLST | 75 | $24,284 | 111 | $324 |
| CABOT | 67 | $24,250 | 134 | $362 |
| GROTT | 139 | $24,083 | 299 | $173 |
| ASHBY | 56 | $23,585 | 128 | $421 |
| SILEN | 81 | $23,283 | 122 | $287 |
| PROTE | 37 | $23,051 | 94 | $623 |
| HARDI | 66 | $22,801 | 121 | $345 |
| LEANN | 52 | $22,323 | 53 | $429 |
| BARTL | 82 | $21,555 | 163 | $263 |
| PIERC | 156 | $21,125 | 315 | $135 |
| MARIQ | 91 | $20,642 | 177 | $227 |
| EMMA | 36 | $19,525 | 238 | $542 |
| BAILE | 55 | $19,057 | 76 | $346 |
| BALTH | 56 | $18,758 | 215 | $335 |
| HADLE | 66 | $18,215 | 141 | $276 |
| ABBOT | 39 | $18,054 | 72 | $463 |
| JENNI | 82 | $17,650 | 118 | $215 |
| JUDI | 34 | $17,486 | 38 | $514 |
| DISCO | 81 | $16,923 | 104 | $209 |
| HARPE | 92 | $16,509 | 148 | $179 |
| HERRO | 115 | $16,480 | 173 | $143 |
| LAKEL | 74 | $16,296 | 363 | $220 |
| PARSO | 41 | $16,101 | 156 | $393 |
| BRUMF | 70 | $16,096 | 145 | $230 |
| LILLY | 33 | $15,604 | 29 | $473 |
| REDFI | 243 | $15,602 | 546 | $64 |
| FARRE | 57 | $15,544 | 64 | $273 |
| TREMO | 65 | $15,515 | 86 | $239 |
| ABELI | 54 | $15,304 | 99 | $283 |
| NOAH | 58 | $15,197 | 109 | $262 |
| SANGE | 23 | $14,893 | 25 | $648 |
| PALIS | 57 | $14,751 | 97 | $259 |
| LINEL | 55 | $14,610 | 132 | $266 |
| HEARS | 31 | $14,584 | 42 | $470 |
| MARSE | 58 | $13,584 | 123 | $234 |
| DUFFI | 23 | $13,269 | 61 | $577 |
| JAMSE | 70 | $12,942 | 169 | $185 |
| GARDN | 56 | $11,636 | 90 | $208 |
| BEALE | 120 | $11,607 | 242 | $97 |
| KOHLM | 43 | $11,566 | 55 | $269 |
| BANCR | 82 | $11,518 | 137 | $140 |
| COVEN | 126 | $10,725 | 111 | $85 |
| MINET | 46 | $10,159 | 60 | $221 |
| MCKEY | 35 | $9,803 | 95 | $280 |
| PAYNE | 68 | $9,172 | 126 | $135 |
| AGAVE | 77 | $9,073 | 119 | $118 |
| BALSA | 70 | $8,683 | 138 | $124 |
| ANDOV | 13 | $8,382 | 25 | $645 |
| DANA | 47 | $8,363 | 75 | $178 |
| DAKOA | 33 | $7,906 | 74 | $240 |
| CONSU | 159 | $7,652 | 279 | $48 |
| DUNHA | 36 | $7,436 | 65 | $207 |
| MERCE | 56 | $7,120 | 89 | $127 |
| BRENT | 73 | $6,527 | 80 | $89 |
| BELLE | 32 | $6,162 | 44 | $193 |
| LEEDS | 33 | $6,115 | 44 | $185 |
| WEHUN | 56 | $5,856 | 92 | $105 |
| LIVIN | 37 | $5,786 | 37 | $156 |
| COLLI | 37 | $5,284 | 39 | $143 |
| MIRAM | 21 | $5,250 | 39 | $250 |
| CRESC | 38 | $5,095 | 11 | $134 |
| HADDI | 11 | $4,862 | 24 | $442 |
| JEANE | 22 | $4,844 | 9 | $220 |
| JADE | 58 | $4,746 | 136 | $82 |
| CHEST | 27 | $4,570 | 16 | $169 |
| LEHIG | 17 | $4,540 | 22 | $267 |
| TRTON | 20 | $4,484 | 40 | $224 |
| NORWI | 26 | $4,462 | 34 | $172 |
| JAMES | 22 | $4,174 | 50 | $190 |
| AMAND | 8 | $4,002 | 31 | $500 |
| KIRKW | 21 | $3,921 | 36 | $187 |
| CINDY | 25 | $3,668 | 60 | $147 |
| PREST | 49 | $3,648 | 73 | $74 |
| MELBO | 63 | $3,519 | 87 | $56 |
| CORAL | 21 | $3,344 | 26 | $159 |
| HEARN | 83 | $3,025 | 40 | $36 |
| CASTE | 116 | $2,641 | 136 | $23 |
| ETERE | 3 | $2,604 | 4 | $868 |
| ERIE | 30 | $2,485 | 43 | $83 |
| DOTHA | 14 | $2,365 | 19 | $169 |
| BEAUM | 38 | $1,854 | 58 | $49 |
| BARTO | 15 | $1,830 | 26 | $122 |
| WESTO | 17 | $1,647 | 4 | $97 |
| MALIN | 5 | $1,630 | 3 | $326 |
| LEIDE | 10 | $1,537 | 10 | $154 |
| PENNY | 12 | $1,465 | 18 | $122 |
| ASHTO | 87 | $1,437 | 40 | $17 |
| LANET | 7 | $1,176 | 12 | $168 |
| JEAN | 32 | $1,003 | 93 | $31 |
| ADRIA | 5 | $892 | 6 | $178 |
| PARKE | 29 | $845 | 14 | $29 |
| DENIS | 3 | $746 | 6 | $249 |
| LADIS | 9 | $683 | 58 | $76 |
| FIXTU | 41 | $653 | 54 | $16 |
| KEMP | 35 | $454 | 43 | $13 |
| SENTE | 6 | $136 | 1 | $23 |
| CDUNREL | 22 | $0 | 0 | $0 |
| ESPAC | 13 | $0 | 0 | $0 |
| JASPE | 13 | $0 | 0 | $0 |
| MUNREL | 19 | $0 | 0 | $0 |
| CONST | 9 | $0 | 0 | $0 |
| CELIN | 15 | $0 | 0 | $0 |
| LINDE | 24 | $0 | 0 | $0 |
| BRADF | 37 | $0 | 0 | $0 |
| SOFIA | 7 | $0 | 0 | $0 |
| SOMBR | 25 | $0 | 0 | $0 |
| SUNREL | 95 | $0 | 0 | $0 |
| TIEBR | 3 | $0 | 0 | $0 |
| LADI5 | 9 | $-46 | 126 | $-5 |
| PHARR | 20 | $-64 | 0 | $-3 |
| JACOB | 41 | $-133 | 0 | $-3 |
| PELHA | 25 | $-154 | 0 | $-6 |
| LASKA | 29 | $-277 | 29 | $-10 |
| AMIEN | 42 | $-316 | 0 | $-8 |
| FLORS | 19 | $-481 | 0 | $-25 |
| REDDI | 25 | $-628 | 0 | $-25 |
| KELLE | 42 | $-888 | 0 | $-21 |
| DAVEN | 116 | $-897 | 40 | $-8 |
| CANTE | 13 | $-1,984 | 0 | $-153 |
| HUTCH | 8 | $-2,109 | 15 | $-264 |
| CORIN | 27 | $-2,140 | 0 | $-79 |
| SALFO | 34 | $-2,164 | 0 | $-64 |
| DERBY | 27 | $-2,200 | 39 | $-81 |
| CASTR | 43 | $-2,660 | 0 | $-62 |
| PIERS | 18 | $-2,972 | 0 | $-165 |
| TURIN | 50 | $-3,972 | 0 | $-79 |
| BUTLE | 77 | $-4,505 | 0 | $-59 |
| BALDW | 399 | $-4,569 | 262 | $-11 |
| LACON | 184 | $-5,676 | 365 | $-31 |
| PHARO | 53 | $-6,106 | 0 | $-115 |
| ARCHE | 23 | $-6,152 | 0 | $-267 |
| ROSA | 168 | $-6,579 | 249 | $-39 |
| JARRE | 161 | $-7,326 | 221 | $-46 |
| LUNAR | 28 | $-7,339 | 12 | $-262 |
| RORY | 27 | $-8,320 | 59 | $-308 |
| LACOL | 96 | $-8,803 | 158 | $-92 |
| LELAN | 32 | $-10,713 | 18 | $-335 |
| COLOG | 18 | $-11,394 | 0 | $-633 |
| WILKE | 150 | $-14,469 | 0 | $-96 |
| COPPE | 60 | $-15,444 | 0 | $-257 |
| SEBRI | 44 | $-19,028 | 65 | $-432 |
| HANLE | 54 | $-19,267 | 83 | $-357 |
| GAIA | 88 | $-21,686 | 0 | $-246 |
| FLORE | 145 | $-40,931 | 138 | $-282 |

### Q-59_results.md

# Q-59 Results — Savoy House Lighting (shl, org_id=41)
- **Query**: Q-59 — Fill Rate & Backorder Revenue Impact
- **Period**: LTM (2025-06-17 to 2026-06-17)
- **Row count**: 1
- **Run date**: 2026-06-17


| row_type | item_number | item_description | category | fill_rate_pct | total_unfilled | qty_backordered | affected_customers | avg_unit_price | backorder_exposure | annual_revenue | annual_buyers |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| ORG_SUMMARY | — | — | — | 96.50 | 29,912 | — | — | — | — | — | — |

### Q-61_results.md

# Q-61 Results — Savoy House Lighting (shl, org_id=41)
- **Query**: Q-61 — New Introduction Adoption Gap
- **Period**: LTM (2025-06-17 to 2026-06-17)
- **Row count**: 30
- **Run date**: 2026-06-17


| item_number | description | category | buyers | qty_ordered | revenue | orders | list_price |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 7-2918-1-156 | Alta 1-Light Pendant in Concrete and Brass | PENDA | 88 | 274 | 106,583.36 | 253 | 407 |
| 7-2333-6-60 | Orleans 6-Light Pendant in Distressed Gold | PENDA | 41 | 60 | 74,302.90 | 58 | 1,253 |
| 6-9311-4-322 | Maynard 4-Light Ceiling Light in Warm Brass | FLUSH | 103 | 361 | 64,526.43 | 340 | 191 |
| 7-3091-6-339 | Davenport 6-Light Pendant in Antique Patina | PENDA | 67 | 95 | 63,676.62 | 83 | 679 |
| 2-1225-30X36 | Beckett LED Rectangle Frontlit and Backlit Mirror | MIRRO | 62 | 318 | 57,751.56 | 137 | 219 |
| 40-FD-8302-322 | Gaia 4-Light Fan D'Lier in Warm Brass by Breegan Jane | FANDL | 48 | 75 | 57,084.39 | 65 | 759 |
| 2-1226-48X32 | Beckett LED Rectangle Frontlit and Backlit Mirror | MIRRO | 57 | 262 | 56,520.30 | 120 | 255 |
| 6-4187-4-322 | Edgemont 4-Light Ceiling Light in Warm Brass | FLUSH | 111 | 325 | 53,925.97 | 241 | 170 |
| 1-7935-18-322 | Matisse 18-Light Chandelier in Warm Brass | CHAND | 61 | 77 | 51,927.96 | 89 | 682 |
| 6-7163-6-322 | Elsie 6-Light Convertible Semi-Flush or Pendant in Warm Brass by Breegan Jane | CONVE | 86 | 155 | 49,403.53 | 143 | 319 |
| 2-1224-24X32 | Beckett LED Rectangle Frontlit and Backlit Mirror | MIRRO | 63 | 297 | 49,311.10 | 147 | 185 |
| 7-7162-6-322 | Elsie 6-Light Pendant in Warm Brass by Breegan Jane | PENDA | 83 | 156 | 48,017.44 | 158 | 323 |
| 1-9855-8-328 | Once 8-Light Chandelier in Spun Gold by Breegan Jane | CHAND | 34 | 39 | 45,729.48 | 46 | 1,219 |
| 26-FD-775-322 | Mansell 4-Light Fan D'Lier in Warm Brass | FANDL | 59 | 157 | 43,889.66 | 161 | 299 |
| 7-2333-6-50 | Orleans 6-Light Pendant in Black Cashmere | PENDA | 31 | 36 | 43,788.44 | 40 | 1,253 |
| 2-1228-24X36 | Beckett Led Oval Frontlit and Backlit Mirror | MIRRO | 44 | 113 | 40,849.37 | 81 | 399 |
| 6-4187-4-89 | Edgemont 4-Light Ceiling Light in Matte Black | FLUSH | 100 | 240 | 39,641.35 | 212 | 170 |
| 1-7935-18-89 | Matisse 18-Light Chandelier in Matte Black | CHAND | 46 | 58 | 38,758.06 | 62 | 682 |
| 5-806-DS-273 | Ryder 1-Light Outdoor Wall Lantern in Atlas Bronze | OUTWA | 67 | 476 | 37,003.40 | 181 | 83 |
| 1-1487-9-15 | Salford 9-Light Chandelier in Mediterranean Bronze by Dann Foley | CHAND | 34 | 45 | 36,699.83 | 41 | 829 |
| 1-4528-14-221 | Marbella 14-Light Chandelier in Gold Shimmer by Breegan Jane | CHAND | 22 | 27 | 36,303.59 | 29 | 1,481 |
| 4-FLOOD-A2-3CCT-BK | LED 3CCT Double Flood Light in Black | LAEXT | 48 | 1,562 | 35,093.11 | 142 | 26 |
| 1-7934-16-322 | Matisse 16-Light Chandelier in Warm Brass | CHAND | 44 | 57 | 33,889.79 | 58 | 609 |
| 7-3092-8-339 | Davenport 8-Light Pendant in Antique Patina | PENDA | 30 | 38 | 33,496.74 | 35 | 899 |
| 1-1456-9-340 | Phong 9-Light Chandelier in Blanco | DISCO | 38 | 46 | 32,377.68 | 46 | 699 |
| 7-2747-4-322 | Aquitane 4-Light Pendant in Warm Brass | PENDA | 25 | 42 | 31,831.44 | 45 | 803 |
| 6-5564-1-322 | Sherrer 1-Light Ceiling Light in Warm Brass | SEMI | 55 | 213 | 31,830.12 | 182 | 157 |
| 3-1018-4-322 | Darien 4-Light Pendant in Warm Brass | PENDA | 51 | 102 | 31,681.32 | 91 | 316 |
| 1-1488-10-15 | Sanger 10-Light Chandelier in Mediterranean Bronze by Dann Foley | CHAND | 23 | 35 | 31,465 | 35 | 899 |
| 5-221-273 | Lancaster 2-Light Outdoor Wall Lantern in Atlas Bronze | OUTWA | 73 | 153 | 30,186.31 | 104 | 199 |

### Q-ORG-GHOST_results.md

# Q-ORG-GHOST Results — Savoy House Lighting (shl, org_id=41)
- **Query**: Q-ORG-GHOST — Ghost SKU Detection
- **Period**: LTM (2025-06-17 to 2026-06-17)
- **Row count**: 0
- **Run date**: 2026-06-17


*(No data returned)*

### Q-ORG-STOCKOUT_results.md

# Q-ORG-STOCKOUT Results — Savoy House Lighting (shl, org_id=41)
- **Query**: Q-ORG-STOCKOUT — Stock-Out Impact with Customer Mapping
- **Period**: LTM (2025-06-17 to 2026-06-17)
- **Row count**: 8
- **Run date**: 2026-06-17


| item_number | long_description | collection_code | ltm_revenue | ltm_units | qty_on_backorder | next_scheduled_receipt_date | top_customers | alternatives |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 9-302-1-322 | Monroe 1-Light Wall Sconce in Warm Brass | MONRO | 507,202.80 | 11,983 | — | 2026-07-03 | [{'customer': 'WAYFAIR LLC', 'revenue': 246050.73}, {'customer': 'FERGUSON', 'revenue': 32228.05}, {'customer': 'BUILD.COM', 'revenue': 28720.8}, {'customer': 'LAMPS PLUS INC', 'revenue': 15786.27}, {'customer': 'Inline Electric Supply', 'revenue': 9731.0}, {'customer': 'The Home Depot', 'revenue': 9556.22}, {'customer': 'Magnolia Lighting, Inc', 'revenue': 7998.0}, {'customer': 'CAPITOL LTG 1800LIGHTING.COM', 'revenue': 7932.75}, {'customer': 'Lighting World', 'revenue': 5065.81}, {'customer': '2641426 Ont Inc dba Lighthouse Cabinetry', 'revenue': 4941.87}, {'customer': 'LUMENS LIGHT & LIVING (Y DESIGN)', 'revenue': 4602.0}, {'customer': 'DULLES ELECTRIC AND SUPPLY', 'revenue': 3323.84}, {'customer': 'LIGHTING BY JARED', 'revenue': 3305.95}, {'customer': 'The Home Depot : Home Depot - Canada', 'revenue': 3145.57}, {'customer': 'Nova Lighting fka Hansen Lighting', 'revenue': 3114.5}, {'customer': 'Sunbelt / Louisiana', 'revenue': 3040.6}, {'customer': 'Lighting Design Company', 'revenue': 2996.0}, {'customer': 'Lifestyles Store Inc', 'revenue': 2966.59}, {'customer': 'Lighting World : Lighting World - FBA', 'revenue': 2817.0}, {'customer': 'Sunbelt / Louisiana : Sunbelt / Mississippi', 'revenue': 2709.7}, {'customer': "Richard's Lighting", 'revenue': 2252.7}, {'customer': 'Pine Grove Electric Supply Co', 'revenue': 2109.0}, {'customer': 'Masterpiece Lighting (GA)', 'revenue': 2009.0}, {'customer': 'BELAMI ECommerce', 'revenue': 1955.93}, {'customer': 'Light N Leisure Inc', 'revenue': 1932.0}, {'customer': "Seth's Lighting & Assoc. Inc", 'revenue': 1758.0}, {'customer': 'CED dba Consolidated Electrical Dist : CED DBA: Notoco Indus', 'revenue': 1731.96}, {'customer': 'Rexel USA, Inc. : Rexel USA, Inc. dba Mayer Electric', 'revenue': 1695.0}, {'customer': "Joseph's Electrical Center", 'revenue': 1690.64}, {'customer': 'M & M Lighting, L.P.', 'revenue': 1642.0}, {'customer': "LOWE'S", 'revenue': 1536.7}, {'customer': 'Colonial Lighting LLC dba Georgia Lighting', 'revenue': 1528.0}, {'customer': 'Butler Lighting of High Point', 'revenue': 1503.14}, {'customer': 'Mechanical-Electrical-Whole', 'revenue': 1500.0}, {'customer': 'The Brecher Co, Inc', 'revenue': 1454.69}, {'customer': 'Lightology', 'revenue': 1404.16}, {'customer': '!! Maison Olive Inc.', 'revenue': 1350.94}, {'customer': 'The Electrical & Plumbing Store', 'revenue': 1320.0}, {'customer': 'Cregger Co LLC', 'revenue': 1313.64}, {'customer': 'Dolan NW / Seattle / Globe', 'revenue': 1284.0}, {'customer': 'HOUZZ SHOP', 'revenue': 1261.52}, {'customer': 'Sonepar dba Capital Electric : Echo Electric Supply dba Echo', 'revenue': 1260.0}, {'customer': 'Northside Lighting & Fan dba Premier Lighting', 'revenue': 1224.23}, {'customer': 'Montreal Lighting & Hardware', 'revenue': 1171.37}, {'customer': 'Pace Lighting Inc', 'revenue': 1147.95}, {'customer': 'Southern Lighting Gallery (Augusta)', 'revenue': 1120.44}, {'customer': 'Lights Unlimited', 'revenue': 1115.24}, {'customer': 'Elektra Lights & Fans Inc', 'revenue': 1080.0}, {'customer': "Graham's Lighting Fixtures Inc (Memphis)", 'revenue': 1063.77}, {'customer': 'Stokes Electric Company', 'revenue': 1020.0}, {'customer': 'Lighting Emporium Inc', 'revenue': 994.5}, {'customer': 'Rensen House of Lights', 'revenue': 955.63}, {'customer': "Hinkley's Lighting Factory", 'revenue': 934.3}, {'customer': 'Greer Lighting Center LLC', 'revenue': 906.7}, {'customer': 'Cleveland Lighting Center', 'revenue': 900.0}, {'customer': 'The Light House Gallery (MO)', 'revenue': 886.7}, {'customer': 'Sisters Lighting DBA Anthology Lighting', 'revenue': 870.0}, {'customer': 'CES Acquisition dba Cardello Lighting & Electric Supply', 'revenue': 860.0}, {'customer': 'Plumbing Distributors Inc dba PDI', 'revenue': 840.0}, {'customer': 'Universal Lighting Corp (Ont)', 'revenue': 836.0}, {'customer': 'Bright Side Ptnrs dba Tallahassee Lighting', 'revenue': 830.0}, {'customer': 'Denney Electric Supply (Ambler, PA)', 'revenue': 825.0}, {'customer': 'Dominion Electric Supply Co, a Division of Border States', 'revenue': 824.85}, {'customer': 'Wilson Lighting', 'revenue': 817.0}, {'customer': 'K B L Design Center', 'revenue': 809.8}, {'customer': 'Bayside Electric Supply Co', 'revenue': 789.0}, {'customer': 'Lamps.com, Inc', 'revenue': 777.24}, {'customer': 'Capitol Lighting Gallery', 'revenue': 767.2}, {'customer': 'Hagens Lighting', 'revenue': 765.0}, {'customer': "Graham's Lighting Inc (Franklin)", 'revenue': 720.0}, {'customer': 'Deco Luminaire Quebec', 'revenue': 709.5}, {'customer': 'Dealers Electrical Sys. Co (Bryan)', 'revenue': 690.0}, {'customer': 'Hunzicker Lighting Gallery', 'revenue': 684.0}, {'customer': 'Gallery of Lighting (Holder Electric)', 'revenue': 684.0}, {'customer': 'Union Lighting (Montreal)', 'revenue': 663.3}, {'customer': 'LIGHT SOURCE LIGHTING [EDI] dba Styles of Lighting : Light S', 'revenue': 661.1}, {'customer': 'Wiseway Supply', 'revenue': 652.0}, {'customer': 'Mathes of Alabama Elec. Supply', 'revenue': 652.0}, {'customer': 'BELAMI ECommerce : BELAMI CANADA', 'revenue': 644.52}, {'customer': '!! Applico, LLC', 'revenue': 644.0}, {'customer': 'CAPITOL LTG 1800LIGHTING.COM : CAPITOL LIGHTING (PARAMUS)', 'revenue': 641.25}, {'customer': "Victor's Lighting", 'revenue': 623.92}, {'customer': 'Fort Worth Lighting', 'revenue': 596.0}, {'customer': 'Dement Lighting', 'revenue': 592.35}, {'customer': 'Design Superstore / Designco', 'revenue': 585.0}, {'customer': 'St Louis Metro Electric', 'revenue': 577.63}, {'customer': 'Parrish Family Enterprises dba American Lighting and Design', 'revenue': 574.38}, {'customer': 'Net Retailers, LLC', 'revenue': 562.77}, {'customer': 'LIGHTING CONCEPTS, LLC (GA)', 'revenue': 540.0}, {'customer': 'ULTRA DESIGN CENTER, LLC', 'revenue': 530.25}, {'customer': 'Bee Ridge Lighting & Design', 'revenue': 522.09}, {'customer': 'Asburys Design', 'revenue': 518.14}, {'customer': 'Gorman Brothers Appliance', 'revenue': 510.0}, {'customer': 'Lighting by Design (Exton, PA)', 'revenue': 509.0}, {'customer': 'OSMOND DESIGNS INC.', 'revenue': 507.29}, {'customer': 'Robinson Lighting Ltd (ROB) : B.A. Robinson  (ROB)', 'revenue': 503.8}, {'customer': 'King Electric Company Inc', 'revenue': 499.86}, {'customer': 'Distinctive Lighting Concepts', 'revenue': 495.0}, {'customer': 'Wilson Lighting of Naples Inc : R. Wilson Lighting Company I', 'revenue': 495.0}, {'customer': 'Union Lighting & Furnishings (Toronto)', 'revenue': 495.0}, {'customer': 'Crescent Lighting Supply Inc (WA)', 'revenue': 450.0}, {'customer': 'Elan Studio Lighting', 'revenue': 450.0}, {'customer': 'Northern Lighting, Inc', 'revenue': 450.0}, {'customer': 'Southern Electric & Plumbing Supply', 'revenue': 441.71}, {'customer': 'Wilson Lighting of Naples Inc', 'revenue': 432.0}, {'customer': 'Del Mar Designs dba Del Mar Fans & Lighting', 'revenue': 427.5}, {'customer': 'Idlewood Electric Supply', 'revenue': 427.2}, {'customer': 'VP Supply', 'revenue': 426.0}, {'customer': "Armstrong's Supply Co Inc", 'revenue': 412.0}, {'customer': 'Anzalone Electric', 'revenue': 405.0}, {'customer': 'F.W. Webb Company', 'revenue': 401.49}, {'customer': 'Robinson Lighting Ltd (ROB) : Norburn Lighting & Bath Centre', 'revenue': 396.0}, {'customer': 'Multi-Luminaire (Granby)', 'revenue': 396.0}, {'customer': 'Lighting Connection LLC (TX) : Lighting Connection DFW', 'revenue': 387.25}, {'customer': 'Lighting Etc dba Lighting Unlimited (FL)', 'revenue': 385.76}, {'customer': 'Echelon Interiors', 'revenue': 384.7}, {'customer': "Scottie's Interiors", 'revenue': 382.82}, {'customer': 'Raymond Desteiger Inc dba Design Direct Lighting', 'revenue': 378.75}, {'customer': 'ABC Lighting', 'revenue': 375.0}, {'customer': 'CAPITOL LTG 1800LIGHTING.COM : CAPITOL LIGHTING (HANOVER)', 'revenue': 363.0}, {'customer': 'Living Lighting # 28 (Ottawa)', 'revenue': 363.0}, {'customer': 'Coley Electric & Plumbing Supply (Jesup)', 'revenue': 360.0}, {'customer': 'Sweet Home Design Company', 'revenue': 360.0}, {'customer': 'Schaedler Yesco Dist', 'revenue': 360.0}, {'customer': 'Hajoca dba The Plumbing Warehouse (Lafayette, LA) : Hajoca d', 'revenue': 360.0}, {'customer': 'Hajoca dba The Plumbing Warehouse (Lafayette, LA) : Hajoca d', 'revenue': 360.0}, {'customer': 'Coley Electric & Plumbing (Douglas)', 'revenue': 360.0}, {'customer': '1-800-MY-LAMPS', 'revenue': 360.0}, {'customer': 'Colonial Electric Supply Co', 'revenue': 360.0}, {'customer': 'Flinz Holdings LLC', 'revenue': 355.0}, {'customer': 'Lumen Nation LLC', 'revenue': 355.0}, {'customer': 'Elements', 'revenue': 354.57}, {'customer': "Wilkinson's House of Lighting", 'revenue': 342.0}, {'customer': 'Gross Lighting & Home : Indiana Lighting Center', 'revenue': 322.0}, {'customer': 'Homestyles', 'revenue': 322.0}, {'customer': 'Coffman Home Decor, LLC', 'revenue': 322.0}, {'customer': 'Denali Lighting LLC', 'revenue': 300.0}, {'customer': 'The Salt Box Lighting Inc.', 'revenue': 300.0}, {'customer': 'Milliken Investments dba Shallotte Electric Stores', 'revenue': 300.0}, {'customer': 'Elaine Everetts Lighting', 'revenue': 300.0}, {'customer': 'Austell Lighting', 'revenue': 300.0}, {'customer': 'Lights of Oconee', 'revenue': 300.0}, {'customer': "Coburn Supply Company dba Coburn's : Spring Hill Lighting db", 'revenue': 300.0}, {'customer': 'Royaume Luminaire', 'revenue': 297.0}, {'customer': 'Multi-Luminaire (Pointe Claire)', 'revenue': 297.0}, {'customer': 'Concept Luminaire M.B. Inc', 'revenue': 297.0}, {'customer': 'P&F Lites Etc, LLC / LITES ETCETERA, INC', 'revenue': 294.0}, {'customer': '!! Starlight Lighting', 'revenue': 291.89}, {'customer': 'Uncommon Living fka Lighting Unlimited (MS)', 'revenue': 286.46}, {'customer': 'Cape Electrical Supply', 'revenue': 283.48}, {'customer': 'House of Carpets', 'revenue': 272.35}, {'customer': 'Mainland Lighting Warehouse', 'revenue': 272.05}, {'customer': 'Locke Supply', 'revenue': 270.0}, {'customer': 'Light and Day', 'revenue': 270.0}, {'customer': 'Wage Lighting & Design', 'revenue': 270.0}, {'customer': 'Southern Lights', 'revenue': 270.0}, {'customer': 'WOLFE LIGHTING & ACCENTS', 'revenue': 270.0}, {'customer': 'Wiseway Supply : Wiseway Supply Loveland', 'revenue': 270.0}, {'customer': 'LIGHTOPIA  LLC', 'revenue': 267.75}, {'customer': 'Chateau Lighting', 'revenue': 263.23}, {'customer': 'First Coast Lighting & Fans', 'revenue': 254.2}, {'customer': 'Deco Luminaire Terrebonne', 'revenue': 247.5}, {'customer': 'Richardson Lighting', 'revenue': 247.5}, {'customer': 'Coco & Dash', 'revenue': 241.54}, {'customer': 'DISCOUNT PLUMBING & ELECTRIC', 'revenue': 240.0}, {'customer': '2641426 Ont Inc dba Lighthouse Cabinetry : Lighthouse Cabine', 'revenue': 237.6}, {'customer': 'Beautiful Things, Inc', 'revenue': 227.2}, {'customer': '!! Bluetree Corporation', 'revenue': 227.09}, {'customer': 'Northwest Electrical Supply', 'revenue': 225.0}, {'customer': 'Robinson Lighting Ltd (ROB) : Norburn Lighting & Bath Centre', 'revenue': 222.75}, {'customer': 'CAPITOL LTG 1800LIGHTING.COM : CAPITOL LIGHTING (BOCA RATON)', 'revenue': 219.0}, {'customer': 'Southern Pipe & Supply (LA)', 'revenue': 217.0}, {'customer': 'Statewide Lighting (NV)', 'revenue': 213.0}, {'customer': 'Bright Ideas Lighting & More (Bridgeport)', 'revenue': 211.4}, {'customer': 'Brite Electric Supply Inc', 'revenue': 205.66}, {'customer': 'Hardwood Floors & More', 'revenue': 202.82}, {'customer': 'City Lightz London', 'revenue': 198.0}, {'customer': 'Paradise Lighting', 'revenue': 198.0}, {'customer': 'Signature Lighting & Fans dba Whitfield Lighting and Furnitu', 'revenue': 198.0}, {'customer': 'McLaren Electric', 'revenue': 198.0}, {'customer': 'John Ward Ace Hardware', 'revenue': 192.58}, {'customer': 'Illuminating Expressions (Evansville)', 'revenue': 191.71}, {'customer': 'Cajun Electric & Lighting', 'revenue': 191.41}, {'customer': 'Haus Appeal dba Bliss Modern', 'revenue': 189.57}, {'customer': 'Lighting Connection LLC (TX) : Lighting Connection (Dropship', 'revenue': 186.62}, {'customer': 'James Ashjian Lighting', 'revenue': 180.0}, {'customer': 'Palmer Electric Co dba Showcase Lighting (FL)', 'revenue': 180.0}, {'customer': 'Gem Electric Supply', 'revenue': 180.0}, {'customer': 'LDB Holdings LLC dba CW Floors and Lighting', 'revenue': 180.0}, {'customer': 'Winsupply Elizabethtown : Winsupply Hendersonville TN', 'revenue': 180.0}, {'customer': "Designer's Mart", 'revenue': 180.0}, {'customer': 'United Electric Supply (NE)', 'revenue': 180.0}, {'customer': 'Bright Ideas (Rochester)', 'revenue': 180.0}, {'customer': 'Mancini Fine Lighting, Inc dba Fine Lighting and Lighting De', 'revenue': 180.0}, {'customer': 'B.E.S. Lighting Center', 'revenue': 180.0}, {'customer': 'Decorative Lighting, Inc', 'revenue': 180.0}, {'customer': 'House of Lights of Sanford Inc', 'revenue': 180.0}, {'customer': 'Ray Mart Inc dba Tri-Supply', 'revenue': 180.0}, {'customer': 'Your Lighting Source, LLC', 'revenue': 180.0}, {'customer': 'American Lighting Inc', 'revenue': 180.0}, {'customer': 'GW Keeter Lighting', 'revenue': 180.0}, {'customer': 'Hubbard Supplyhouse', 'revenue': 180.0}, {'customer': 'CED dba Consolidated Electrical Dist : CED dba E.D Supply Co', 'revenue': 180.0}, {'customer': 'Prima Lighting Inc', 'revenue': 178.2}, {'customer': 'Pine Lighting', 'revenue': 174.8}, {'customer': 'Multi-Luminaire Gatineau', 'revenue': 165.0}, {'customer': 'Carrington Lighting dba Can-Kor', 'revenue': 165.0}, {'customer': 'Muskoka Lighting & Electric', 'revenue': 165.0}, {'customer': 'J.D. Lighting', 'revenue': 165.0}, {'customer': 'Scout & Nimble', 'revenue': 164.12}, {'customer': 'Chester Lighting : Doylestown Electric', 'revenue': 161.21}, {'customer': 'SBS Electric & Lighting', 'revenue': 160.89}, {'customer': 'Robinson Lighting Ltd (ROB) : B.A. Robinson  (ROB) (BRANDON,', 'revenue': 158.4}, {'customer': 'Lighting Instyle', 'revenue': 154.08}, {'customer': 'Wolberg Electrical Supply Co', 'revenue': 150.0}, {'customer': 'Premier Bath, Lighting (MI)', 'revenue': 150.0}, {'customer': 'Kendall Electric Inc', 'revenue': 150.0}, {'customer': 'Dickman Supply', 'revenue': 150.0}, {'customer': 'Hall Electric Co Inc', 'revenue': 150.0}, {'customer': '!! Duncan Corporation dba Better Living', 'revenue': 150.0}, {'customer': 'Flambeaux Gas & Electric Lights', 'revenue': 150.0}, {'customer': 'Gadsden Lighting Showroom Inc', 'revenue': 150.0}, {'customer': 'The Jarrell Company', 'revenue': 150.0}, {'customer': 'White Star Supply LLC', 'revenue': 150.0}, {'customer': 'Fixture This', 'revenue': 150.0}, {'customer': 'Coast Lighting', 'revenue': 150.0}, {'customer': "Garbe's Lighting & Hardware LLC", 'revenue': 150.0}, {'customer': 'Team Electric Supply, LLC', 'revenue': 150.0}, {'customer': 'ALLOWAY LIGHTING, LLC', 'revenue': 150.0}, {'customer': 'Fusion Light and Design', 'revenue': 150.0}, {'customer': 'Lighting EFX', 'revenue': 143.74}, {'customer': 'Menards, Inc', 'revenue': 142.5}, {'customer': 'Chester Lighting', 'revenue': 142.0}, {'customer': 'Sonepar dba Capital Electric : Sonepar dba QED Galleria Ligh', 'revenue': 131.48}, {'customer': 'Lamp Warehouse dba Lighting Expo', 'revenue': 116.2}, {'customer': 'Lonestar Lighting & Technology', 'revenue': 105.66}, {'customer': 'Vermont Lighting', 'revenue': 90.7}, {'customer': 'DuPage Lighting', 'revenue': 90.0}, {'customer': 'Konstantin Gut dba Elegant Lighting (MA)', 'revenue': 90.0}, {'customer': 'The Focal Point SWLA LLC', 'revenue': 75.0}, {'customer': '!! Premier Industries dba Premier Lighting & Hardware (KC-MO', 'revenue': 71.0}, {'customer': 'Fashion Light Center', 'revenue': 71.0}, {'customer': "Carol's Lighting & Fan Shop", 'revenue': 63.8}, {'customer': 'Hortons of LaGrange', 'revenue': 55.92}, {'customer': "Isabelle's Lighting", 'revenue': 41.65}, {'customer': 'The Lighting Corner', 'revenue': 9.9}, {'customer': 'Candlelight Light & Log', 'revenue': 0.0}, {'customer': 'J & B Supply Inc / JBS', 'revenue': 0.0}, {'customer': '!! Pelleco Home Design', 'revenue': 0.0}, {'customer': 'Littman Bros Energy Supplies', 'revenue': -58.09}, {'customer': 'LIGHT SOURCE LIGHTING [EDI] dba Styles of Lighting', 'revenue': -90.48}, {'customer': 'Muska Lighting', 'revenue': -91.4}, {'customer': 'Lighting Incorporated', 'revenue': -199.4}, {'customer': 'Lyteout dba Lightstyle of Orlando', 'revenue': -671.13}, {'customer': 'The Electric Connection ( TEC Electric)', 'revenue': -1072.9}, {'customer': 'William L Hart Designs LLC DBA Hart Designs LLC', 'revenue': -4460.5}] | [{'item': '9-302-1-89', 'desc': 'Monroe 1-Light Wall Sconce in Matte Black', 'available': 150}, {'item': '9-303-1-89', 'desc': 'Monroe 1-Light Wall Sconce in Matte Black', 'available': 139}, {'item': '9-7144-1-SN', 'desc': 'Monroe 1-Light Wall Sconce in Satin Nickel', 'available': 119}, {'item': '9-303-1-SN', 'desc': 'Monroe 1-Light Wall Sconce in Satin Nickel', 'available': 101}, {'item': '9-7144-1-44', 'desc': 'Monroe 1-Light Wall Sconce in Classic Bronze', 'available': 68}, {'item': '9-7144-1-109', 'desc': 'Monroe 1-Light Wall Sconce in Polished Nickel', 'available': 66}, {'item': '9-302-1-44', 'desc': 'Monroe 1-Light Wall Sconce in Classic Bronze', 'available': 8}] |
| 1-2221-6-322 | Salerno 6-Light Chandelier in Warm Brass | SALER | 305,116.87 | 1,677 | — | 2026-06-21 | [{'customer': 'WAYFAIR LLC', 'revenue': 89605.31}, {'customer': 'Shades of Light', 'revenue': 49183.39}, {'customer': 'FERGUSON', 'revenue': 23793.49}, {'customer': 'Magnolia Lighting, Inc', 'revenue': 11128.5}, {'customer': "Graham's Lighting Inc (Franklin)", 'revenue': 7085.0}, {'customer': 'CAPITOL LTG 1800LIGHTING.COM', 'revenue': 6939.75}, {'customer': 'BUILD.COM', 'revenue': 6487.3}, {'customer': 'BELAMI ECommerce', 'revenue': 5561.89}, {'customer': 'DULLES ELECTRIC AND SUPPLY', 'revenue': 5176.46}, {'customer': '2641426 Ont Inc dba Lighthouse Cabinetry', 'revenue': 4657.77}, {'customer': 'LAMPS PLUS INC', 'revenue': 4652.0}, {'customer': 'Wilson Lighting of Naples Inc : R. Wilson Lighting Company I', 'revenue': 3645.68}, {'customer': 'Sonepar dba Capital Electric : Echo Electric Supply dba Echo', 'revenue': 3514.9}, {'customer': 'Hunzicker Lighting Gallery', 'revenue': 3491.5}, {'customer': 'Sunbelt / Louisiana : Sunbelt / Mississippi', 'revenue': 3142.88}, {'customer': 'Dolan NW / Seattle / Globe', 'revenue': 3133.25}, {'customer': 'Lighting World : Lighting World - FBA', 'revenue': 2750.0}, {'customer': 'Lighting World', 'revenue': 2716.74}, {'customer': 'Inline Electric Supply', 'revenue': 2687.0}, {'customer': 'Pine Grove Electric Supply Co', 'revenue': 2511.0}, {'customer': 'The Home Depot', 'revenue': 2486.81}, {'customer': 'LIGHTING BY JARED', 'revenue': 2425.33}, {'customer': 'Nova Lighting fka Hansen Lighting', 'revenue': 2364.05}, {'customer': 'LUMENS LIGHT & LIVING (Y DESIGN)', 'revenue': 2058.7}, {'customer': 'St Louis Metro Electric', 'revenue': 2025.88}, {'customer': 'Sunbelt / Louisiana', 'revenue': 1945.62}, {'customer': 'Southern Lighting Gallery (Augusta)', 'revenue': 1809.9}, {'customer': 'Lighting Design Company', 'revenue': 1651.4}, {'customer': 'LIGHTOPIA  LLC', 'revenue': 1594.0}, {'customer': 'Lyteout dba Lightstyle of Orlando', 'revenue': 1439.0}, {'customer': 'Plumbing Distributors Inc dba PDI', 'revenue': 1375.0}, {'customer': '!! Reflections L&M', 'revenue': 1374.0}, {'customer': 'Dhillon Lighting (Calgary - Gurpreet)', 'revenue': 1274.9}, {'customer': 'CED dba Consolidated Electrical Dist : CED DBA: Notoco Indus', 'revenue': 1221.0}, {'customer': 'The Home Depot : Home Depot - Canada', 'revenue': 1166.84}, {'customer': 'Lightology', 'revenue': 1155.21}, {'customer': 'Montreal Lighting & Hardware', 'revenue': 1131.05}, {'customer': "Wilkinson's House of Lighting", 'revenue': 891.0}, {'customer': 'Del Mar Designs dba Del Mar Fans & Lighting', 'revenue': 890.23}, {'customer': 'HOUZZ SHOP', 'revenue': 874.49}, {'customer': "LOWE'S", 'revenue': 832.88}, {'customer': 'Dealers Electrical Sys. Co (Bryan)', 'revenue': 825.0}, {'customer': 'Lights Unlimited', 'revenue': 805.6}, {'customer': "Richard's Lighting", 'revenue': 803.7}, {'customer': 'Lighting Emporium Inc', 'revenue': 785.5}, {'customer': 'Pine Tree Lighting dba Pine Tree Furniture', 'revenue': 779.0}, {'customer': 'P&F Lites Etc, LLC / LITES ETCETERA, INC', 'revenue': 687.0}, {'customer': 'Hajoca dba The Plumbing Warehouse (Lafayette, LA) : Hajoca d', 'revenue': 618.75}, {'customer': 'LJP Enterprises, Inc. dba Southside Lighting Gallery', 'revenue': 618.3}, {'customer': 'House of Carpets', 'revenue': 563.6}, {'customer': 'All About Lights Inc', 'revenue': 559.4}, {'customer': 'Village 1, LLC dba Village Home Stores', 'revenue': 550.0}, {'customer': 'Austell Lighting', 'revenue': 550.0}, {'customer': 'Lighting Design Center (Las Vegas)', 'revenue': 550.0}, {'customer': 'AT HOME LLC dba HOME LIGHTING', 'revenue': 548.95}, {'customer': 'Accent Lighting (OR)', 'revenue': 504.0}, {'customer': 'Team Electric Supply, LLC', 'revenue': 504.0}, {'customer': 'Crescent Lighting Supply Inc (WA)', 'revenue': 495.0}, {'customer': 'Rexel USA, Inc. : Rexel USA, Inc. dba Mayer Electric', 'revenue': 488.0}, {'customer': 'Re-Lighting Inc', 'revenue': 486.2}, {'customer': 'Union Lighting (Montreal)', 'revenue': 468.6}, {'customer': 'IBS Lighting LLC', 'revenue': 458.0}, {'customer': 'Uncommon Living fka Lighting Unlimited (MS)', 'revenue': 458.0}, {'customer': "Graham's Lighting Fixtures Inc (Memphis)", 'revenue': 458.0}, {'customer': 'Haus Appeal dba Bliss Modern', 'revenue': 450.01}, {'customer': 'LIGHT SOURCE LIGHTING [EDI] dba Styles of Lighting', 'revenue': 439.68}, {'customer': 'Ocean Pacific Lighting Inc', 'revenue': 428.24}, {'customer': 'BELAMI ECommerce : BELAMI CANADA', 'revenue': 406.7}, {'customer': 'Connecticut Lighting Center', 'revenue': 403.2}, {'customer': 'Nova Lighting fka Hansen Lighting : LIGHTING SPECIALISTS', 'revenue': 385.83}, {'customer': 'Urban Rustic Living', 'revenue': 375.62}, {'customer': 'Rexel USA, Inc. : Mayer Electric Gulfport MS', 'revenue': 343.75}, {'customer': 'Royaume Luminaire', 'revenue': 302.5}, {'customer': 'Signature Lighting & Fans dba Whitfield Lighting and Furnitu', 'revenue': 302.5}, {'customer': 'Pine Lighting', 'revenue': 302.5}, {'customer': 'Net Retailers, LLC', 'revenue': 297.45}, {'customer': '!! Premier Industries dba Premier Lighting & Hardware (KC-MO', 'revenue': 296.46}, {'customer': 'Asburys Design', 'revenue': 295.0}, {'customer': 'Winsupply Elizabethtown : Winsupply Owensboro KY', 'revenue': 275.0}, {'customer': 'First Coast Lighting & Fans', 'revenue': 275.0}, {'customer': 'GW Keeter Lighting', 'revenue': 275.0}, {'customer': 'US Electrical Services, Inc DBA Yale Electric Supply', 'revenue': 275.0}, {'customer': 'Stokes Electric Company', 'revenue': 275.0}, {'customer': 'Carolina Lanterns (Pelican Equip)', 'revenue': 275.0}, {'customer': 'Pace Lighting Inc', 'revenue': 275.0}, {'customer': 'The Jarrell Company', 'revenue': 275.0}, {'customer': 'Winsupply Elizabethtown : Winsupply Hendersonville TN', 'revenue': 275.0}, {'customer': "Carol's Lighting & Fan Shop", 'revenue': 275.0}, {'customer': '1-800-MY-LAMPS', 'revenue': 275.0}, {'customer': 'Gallery of Lighting (Holder Electric)', 'revenue': 275.0}, {'customer': 'Home Front Design', 'revenue': 275.0}, {'customer': 'WOLFE LIGHTING & ACCENTS', 'revenue': 275.0}, {'customer': 'Bright Side Ptnrs dba Tallahassee Lighting', 'revenue': 275.0}, {'customer': "Randolph's Door & Lighting dba RDHS Inc", 'revenue': 275.0}, {'customer': 'Plyler Supply Co. Inc DBA The Lighting Loft', 'revenue': 275.0}, {'customer': "Coburn Supply Company dba Coburn's", 'revenue': 275.0}, {'customer': 'Elaine Everetts Lighting', 'revenue': 275.0}, {'customer': '!! Source & Co.', 'revenue': 265.07}, {'customer': 'Cape Electrical Supply', 'revenue': 258.5}, {'customer': 'Veradyne Unlimited', 'revenue': 258.46}, {'customer': 'Melody Lighting, Inc', 'revenue': 257.06}, {'customer': 'City Lightz London', 'revenue': 251.9}, {'customer': 'King Electric Company Inc', 'revenue': 246.73}, {'customer': 'Lyteworks', 'revenue': 235.76}, {'customer': 'ZenSupply Inc', 'revenue': 233.87}, {'customer': 'Van Stavern Interiors Inc', 'revenue': 233.5}, {'customer': 'SOUTHWEST PLUMBING SUPPLY', 'revenue': 229.0}, {'customer': 'Lampworks dba Lamp & Shadework', 'revenue': 229.0}, {'customer': 'Kendall Electric Inc', 'revenue': 229.0}, {'customer': 'Bright Ideas Lighting & More (Bridgeport)', 'revenue': 229.0}, {'customer': '!! WT Lighting', 'revenue': 229.0}, {'customer': 'Endacott Lighting DBA S&S Edison', 'revenue': 229.0}, {'customer': 'North Coast Lighting, LLC (SE)', 'revenue': 229.0}, {'customer': 'Design Superstore / Designco', 'revenue': 229.0}, {'customer': 'LBU Lighting DBA Boca Bulb Inc : LBU Lighting DBA Central Bu', 'revenue': 229.0}, {'customer': 'LIGHTING CONCEPTS, LLC (GA)', 'revenue': 229.0}, {'customer': 'Flinz Holdings LLC', 'revenue': 229.0}, {'customer': 'White Star Supply LLC', 'revenue': 229.0}, {'customer': 'Capitol Lighting Gallery', 'revenue': 229.0}, {'customer': 'Cayce Mill Supply Co', 'revenue': 229.0}, {'customer': 'Illuminating Expressions (Evansville)', 'revenue': 229.0}, {'customer': '!! Davis Lighting', 'revenue': 226.65}, {'customer': 'Enterprise Wholesale, Inc', 'revenue': 225.24}, {'customer': 'Menards, Inc', 'revenue': 217.55}, {'customer': 'Winsupply Elizabethtown : Winsupply Cookeville TN', 'revenue': 213.0}, {'customer': 'Coffman Home Decor, LLC', 'revenue': 213.0}, {'customer': 'The Broadway Showroom dba Bliss Lighting', 'revenue': 213.0}, {'customer': 'Grand Rapids Lighting', 'revenue': 213.0}, {'customer': 'Lowcountry Lighting Studio LLC', 'revenue': 213.0}, {'customer': '!! Applico, LLC', 'revenue': 213.0}, {'customer': 'Lumen Nation LLC', 'revenue': 213.0}, {'customer': 'WOLFE LIGHTING & ACCENTS : WOLFE LIGHTING & ACCENTS (TWIN FA', 'revenue': 213.0}, {'customer': 'Fort Worth Lighting', 'revenue': 213.0}, {'customer': 'Bright City Lights', 'revenue': 213.0}, {'customer': 'Butler Lighting of High Point', 'revenue': 213.0}, {'customer': 'Rexel USA, Inc. : Rexel USA, Inc. dba Teche Electric Supply', 'revenue': 213.0}, {'customer': 'Lighting Incorporated', 'revenue': 213.0}, {'customer': 'Lifestyles Store Inc', 'revenue': 194.65}, {'customer': 'Hagens Lighting', 'revenue': 191.8}, {'customer': 'Lighting Instyle', 'revenue': 187.45}, {'customer': 'Raymond Desteiger Inc dba Design Direct Lighting', 'revenue': 183.2}, {'customer': 'LIGHT SOURCE LIGHTING [EDI] dba Styles of Lighting : Light S', 'revenue': 176.0}, {'customer': 'Galleria Lighting Inc.', 'revenue': 82.5}, {'customer': 'The Lighting Corner', 'revenue': 0.0}, {'customer': 'Light Gallery Plus', 'revenue': 0.0}, {'customer': 'Carrington Lighting dba Can-Kor', 'revenue': 0.0}, {'customer': 'Robinson Lighting Ltd (ROB) : B.A. Robinson  (ROB)', 'revenue': -229.16}, {'customer': 'Rensen House of Lights', 'revenue': -2454.0}] | [{'item': '1-2221-6-109', 'desc': 'Salerno 6-Light Chandelier in Polished Nickel', 'available': 110}, {'item': '1-2221-6-83', 'desc': 'Salerno 6-Light Chandelier in Bisque White', 'available': 46}, {'item': '1-2221-6-89', 'desc': 'Salerno 6-Light Chandelier in Matte Black', 'available': 26}] |
| 7-1804-4-322 | Crawford 4-Light Pendant in Warm Brass | CRAWF | 286,396.60 | 1,373 | — | 2026-07-11 | [{'customer': 'FERGUSON', 'revenue': 73131.19}, {'customer': 'BUILD.COM', 'revenue': 42115.97}, {'customer': 'CAPITOL LTG 1800LIGHTING.COM', 'revenue': 15666.75}, {'customer': 'BELAMI ECommerce', 'revenue': 10221.02}, {'customer': 'WAYFAIR LLC', 'revenue': 8312.05}, {'customer': 'First Coast Lighting & Fans', 'revenue': 6403.7}, {'customer': 'Lighting World : Lighting World - FBA', 'revenue': 5824.1}, {'customer': 'Sunbelt / Louisiana', 'revenue': 5583.0}, {'customer': 'Lighting World', 'revenue': 5556.75}, {'customer': 'Nova Lighting fka Hansen Lighting', 'revenue': 5501.95}, {'customer': 'The Home Depot', 'revenue': 5473.69}, {'customer': 'LIGHTING BY JARED', 'revenue': 4535.94}, {'customer': 'St Louis Metro Electric', 'revenue': 4250.0}, {'customer': 'LAMPS PLUS INC', 'revenue': 4223.74}, {'customer': "Richard's Lighting", 'revenue': 3865.62}, {'customer': 'Lifestyles Store Inc', 'revenue': 3028.92}, {'customer': 'Haus Appeal dba Bliss Modern', 'revenue': 3019.62}, {'customer': 'Del Mar Designs dba Del Mar Fans & Lighting', 'revenue': 2681.4}, {'customer': 'Muska Lighting', 'revenue': 2540.1}, {'customer': 'Union Lighting (Montreal)', 'revenue': 2124.4}, {'customer': 'Lighting Incorporated', 'revenue': 1986.0}, {'customer': 'P&F Lites Etc, LLC / LITES ETCETERA, INC', 'revenue': 1948.56}, {'customer': 'LIGHTOPIA  LLC', 'revenue': 1834.44}, {'customer': 'Lamps.com, Inc', 'revenue': 1785.54}, {'customer': "LOWE'S", 'revenue': 1730.21}, {'customer': 'Wiseway Supply', 'revenue': 1576.0}, {'customer': 'Lighting Design Company', 'revenue': 1564.5}, {'customer': 'Raymond Desteiger Inc dba Design Direct Lighting : DesignDir', 'revenue': 1391.6}, {'customer': 'Inline Electric Supply', 'revenue': 1390.0}, {'customer': 'Hudson Parc Lighting & Design', 'revenue': 1272.0}, {'customer': 'Cambridge Interiors dba Inspired Interiors', 'revenue': 1232.8}, {'customer': 'Dolan NW / Seattle / Globe', 'revenue': 1206.3}, {'customer': "Wilkinson's House of Lighting", 'revenue': 1206.0}, {'customer': 'Flambeaux Gas & Electric Lights', 'revenue': 1206.0}, {'customer': 'Coffman Home Decor, LLC', 'revenue': 1160.0}, {'customer': 'Denali Lighting LLC', 'revenue': 1147.34}, {'customer': 'IB Lighting Supply', 'revenue': 1112.0}, {'customer': 'Lights Unlimited', 'revenue': 1112.0}, {'customer': 'Bayside Electric Supply Co', 'revenue': 1020.0}, {'customer': 'Wilson Lighting of Naples Inc : R. Wilson Lighting Company I', 'revenue': 1020.0}, {'customer': 'Wilson Lighting of Naples Inc', 'revenue': 1017.25}, {'customer': 'LBU Lighting DBA Boca Bulb Inc : LBU Lighting DBA Central Bu', 'revenue': 994.0}, {'customer': 'Illuminations', 'revenue': 992.2}, {'customer': 'Menards, Inc', 'revenue': 969.0}, {'customer': "Carol's Lighting & Fan Shop", 'revenue': 950.4}, {'customer': 'VALENCIA LIGHTING & DESIGN', 'revenue': 928.0}, {'customer': 'Raymond Desteiger Inc dba Design Direct Lighting', 'revenue': 928.0}, {'customer': 'Elektra Lights & Fans Inc', 'revenue': 834.0}, {'customer': 'American Lighting Inc', 'revenue': 834.0}, {'customer': "Graham's Lighting Fixtures Inc (Memphis)", 'revenue': 834.0}, {'customer': 'The Light House (AL)', 'revenue': 834.0}, {'customer': 'Liza Joyner Designs Ryser', 'revenue': 834.0}, {'customer': 'Timberlake Lighting of Lynchburg', 'revenue': 834.0}, {'customer': 'Lightology', 'revenue': 832.64}, {'customer': 'Wholesale Lighting Inc (FL)', 'revenue': 750.6}, {'customer': 'New Age Interiors', 'revenue': 745.98}, {'customer': 'Passion Lighting DBA Cannon & Crossbow', 'revenue': 742.0}, {'customer': 'Legend Lighting', 'revenue': 696.0}, {'customer': 'Winsupply Elizabethtown : Winsupply Daphne AL', 'revenue': 696.0}, {'customer': 'Sonepar dba Capital Electric : Sonepar dba Billows Electric', 'revenue': 657.0}, {'customer': "Isabelle's Lighting", 'revenue': 643.86}, {'customer': 'CAPITOL LTG 1800LIGHTING.COM : CAPITOL LIGHTING (BOCA RATON)', 'revenue': 625.5}, {'customer': 'Rainbow Lighting (NY)', 'revenue': 624.15}, {'customer': 'Unique Lighting Inc', 'revenue': 611.6}, {'customer': 'Nova Lighting fka Hansen Lighting : LIGHTING SPECIALISTS', 'revenue': 600.23}, {'customer': 'Southern Pipe & Supply (GA)', 'revenue': 598.46}, {'customer': 'Caminiti Associates Inc dba CAI Designs', 'revenue': 595.08}, {'customer': 'Net Retailers, LLC', 'revenue': 594.72}, {'customer': 'The Lighting Gallery (Huntington Station)', 'revenue': 591.3}, {'customer': 'ShellKat LLC dba Aldridge Appliance', 'revenue': 580.0}, {'customer': "Butler's Electric (Myrtle Beach)", 'revenue': 576.55}, {'customer': 'Hagens Lighting', 'revenue': 556.0}, {'customer': 'Torrington Supply dba Torrco', 'revenue': 556.0}, {'customer': 'Home & Light Valdosta', 'revenue': 556.0}, {'customer': 'Magnolia Lighting, Inc', 'revenue': 556.0}, {'customer': 'F.W. Webb Company', 'revenue': 556.0}, {'customer': 'Queen City Stone dba Queen City Studio', 'revenue': 556.0}, {'customer': 'Winsupply Elizabethtown : Winsupply dba Bowling Green WLC 14', 'revenue': 556.0}, {'customer': 'CED dba Consolidated Electrical Dist : CED DBA: Notoco Indus', 'revenue': 556.0}, {'customer': 'Fort Worth Lighting', 'revenue': 556.0}, {'customer': 'Dealers Electrical Sys. Co (Bryan)', 'revenue': 556.0}, {'customer': 'Lighting Resource Studio', 'revenue': 556.0}, {'customer': 'Lighting Emporium Inc', 'revenue': 556.0}, {'customer': 'Lightstyles by Light Bulbs Etc (Orange) (BMD)', 'revenue': 556.0}, {'customer': 'Sonepar dba Capital Electric : Sonepar dba QED Galleria Ligh', 'revenue': 545.0}, {'customer': 'Cregger Co LLC', 'revenue': 527.76}, {'customer': 'CAPITOL LTG 1800LIGHTING.COM : CAPITOL LIGHTING (PARAMUS)', 'revenue': 522.0}, {'customer': 'Northern Lighting, Inc', 'revenue': 510.0}, {'customer': 'LIGHT SOURCE LIGHTING [EDI] dba Styles of Lighting : Light S', 'revenue': 510.0}, {'customer': 'Lyteout dba Lightstyle of Orlando', 'revenue': 500.6}, {'customer': '!! Premier Industries dba Premier Lighting & Hardware (KC-MO', 'revenue': 493.74}, {'customer': 'The Lamp and Lighthouse (TN)', 'revenue': 470.69}, {'customer': 'Locke Supply', 'revenue': 464.0}, {'customer': 'Sisters Lighting DBA Anthology Lighting', 'revenue': 464.0}, {'customer': "Garbe's Lighting & Hardware LLC", 'revenue': 464.0}, {'customer': 'The Light House Gallery (MO)', 'revenue': 464.0}, {'customer': 'BEAUTIFUL LIGHTS LLC', 'revenue': 461.56}, {'customer': 'Capitol Lighting Gallery', 'revenue': 444.8}, {'customer': 'White Star Supply LLC', 'revenue': 438.0}, {'customer': "!! Amber's Lighting", 'revenue': 438.0}, {'customer': 'BBC Lighting & Supply', 'revenue': 438.0}, {'customer': 'Dominion Electric Supply Co, a Division of Border States', 'revenue': 432.5}, {'customer': 'Cleveland Lighting Center', 'revenue': 372.3}, {'customer': 'LIGHT SOURCE LIGHTING [EDI] dba Styles of Lighting', 'revenue': 359.16}, {'customer': 'Dhillon Lighting Inc (Edmonton) : Dhillon Lighting Manitoba', 'revenue': 350.71}, {'customer': 'Dhillon Lighting Inc (Edmonton)', 'revenue': 340.23}, {'customer': 'CAPITOL LTG 1800LIGHTING.COM : CAPITOL LIGHTING (HANOVER)', 'revenue': 328.5}, {'customer': 'Cardinal Lights Corp DBA Manasquan Lighting', 'revenue': 296.34}, {'customer': 'The Lighting Marketplace DBA FixtureFarm', 'revenue': 293.04}, {'customer': 'Hortons of LaGrange', 'revenue': 278.0}, {'customer': 'Construction Resources Co LLC dba CR Lighting', 'revenue': 278.0}, {'customer': 'Home Lighting Inc. (PA)', 'revenue': 278.0}, {'customer': 'Asburys Design', 'revenue': 246.21}, {'customer': 'Stewart Lighting, Inc.', 'revenue': 245.0}, {'customer': 'SBS Electric & Lighting', 'revenue': 243.17}, {'customer': '!! Savoy House Cash Sales', 'revenue': 242.0}, {'customer': 'Morrison Supply Co (Lubbock) : Morrison Supply Co (Abilene)', 'revenue': 232.0}, {'customer': 'House of Lights of Sanford Inc', 'revenue': 232.0}, {'customer': 'Sanders Supply Inc', 'revenue': 232.0}, {'customer': '1-800-MY-LAMPS', 'revenue': 219.0}, {'customer': 'Denney Electric Supply (Ambler, PA)', 'revenue': 219.0}, {'customer': 'Hunzicker Lighting Gallery', 'revenue': 199.2}, {'customer': 'Gallery of Lighting (Holder Electric)', 'revenue': 197.1}, {'customer': 'Kendall Electric Inc', 'revenue': 195.88}, {'customer': 'BELAMI ECommerce : BELAMI CANADA', 'revenue': 181.19}, {'customer': 'Sonepar dba Capital Electric', 'revenue': 109.5}, {'customer': 'Kay Electric Supply Co. Inc', 'revenue': 93.2}, {'customer': 'Fixture This', 'revenue': 38.5}, {'customer': 'CED dba Consolidated Electrical Dist : CED dba All Phase Pet', 'revenue': 0.0}, {'customer': 'Stokes Electric Company', 'revenue': 0.0}, {'customer': 'Pine Grove Electric Supply Co', 'revenue': 0.0}, {'customer': 'Plumbing Distributors Inc dba PDI', 'revenue': 0.0}, {'customer': 'Gross Lighting & Home', 'revenue': 0.0}, {'customer': 'Elliott Electric Supply Inc', 'revenue': 0.0}, {'customer': 'Mechanical-Electrical-Whole', 'revenue': 0.0}, {'customer': 'State Electric Supply', 'revenue': 0.0}, {'customer': 'Winsupply Elizabethtown : Winsupply Hendersonville TN', 'revenue': 0.0}, {'customer': "Coburn Supply Company dba Coburn's", 'revenue': 0.0}, {'customer': 'William L Hart Designs LLC DBA Hart Designs LLC', 'revenue': 0.0}, {'customer': 'Lighting and Design by J & K Electric', 'revenue': 0.0}, {'customer': "Graham's Lighting Inc (Franklin)", 'revenue': 0.0}, {'customer': 'Lamp Shop of Naples Co', 'revenue': 0.0}, {'customer': 'Valley Supply Co', 'revenue': 0.0}, {'customer': '!! Lando Lighting', 'revenue': -90.42}, {'customer': 'The Lamp Outlet : Quinn Wholesale LLC dba Quintessential Lig', 'revenue': -113.1}, {'customer': 'Lighting EFX', 'revenue': -1021.48}] | [{'item': '6-1802-3-SN', 'desc': 'Crawford 3-Light Ceiling Light in Satin Nickel', 'available': 87}, {'item': '7-1803-3-SN', 'desc': 'Crawford 3-Light Pendant in Satin Nickel', 'available': 85}, {'item': '9-1801-1-89', 'desc': 'Crawford 1-Light Wall Sconce in Matte Black', 'available': 66}, {'item': '7-1803-3-89', 'desc': 'Crawford 3-Light Pendant in Matte Black', 'available': 62}, {'item': '7-1804-4-89', 'desc': 'Crawford 4-Light Pendant in Matte Black', 'available': 54}, {'item': '9-1801-1-SN', 'desc': 'Crawford 1-Light Wall Sconce in Satin Nickel', 'available': 53}, {'item': '6-1802-3-322', 'desc': 'Crawford 3-Light Ceiling Light in Warm Brass', 'available': 44}, {'item': '7-1804-4-SN', 'desc': 'Crawford 4-Light Pendant in Satin Nickel', 'available': 37}, {'item': '7-1803-3-322', 'desc': 'Crawford 3-Light Pendant in Warm Brass', 'available': 31}, {'item': '9-1801-1-322', 'desc': 'Crawford 1-Light Wall Sconce in Warm Brass', 'available': 17}] |
| 7-1774-6-320 | Ashburn 6-Light Pendant in Warm Brass and Rope | ASHBU | 233,394.02 | 560 | — | 2026-07-16 | [{'customer': 'WAYFAIR LLC', 'revenue': 44777.92}, {'customer': 'BUILD.COM', 'revenue': 19259.91}, {'customer': 'FERGUSON', 'revenue': 12385.36}, {'customer': 'LAMPS PLUS INC', 'revenue': 11522.02}, {'customer': 'LUMENS LIGHT & LIVING (Y DESIGN)', 'revenue': 11159.65}, {'customer': 'First Coast Lighting & Fans', 'revenue': 8348.7}, {'customer': 'Muska Lighting', 'revenue': 7390.4}, {'customer': 'BELAMI ECommerce', 'revenue': 5428.55}, {'customer': 'Lighting World', 'revenue': 4508.2}, {'customer': '!! U.S. Electrical Services Inc. dba Wiedenbach Brown', 'revenue': 3992.0}, {'customer': 'M & M Lighting, L.P.', 'revenue': 3326.0}, {'customer': 'The Lighting Corner', 'revenue': 3069.0}, {'customer': 'CAPITOL LTG 1800LIGHTING.COM', 'revenue': 2913.75}, {'customer': 'Lightology', 'revenue': 2872.96}, {'customer': 'Lighting Design Company', 'revenue': 2762.1}, {'customer': 'Nova Lighting fka Hansen Lighting', 'revenue': 2387.6}, {'customer': 'Lyteout dba Lightstyle of Orlando', 'revenue': 2283.78}, {'customer': 'Montreal Lighting & Hardware', 'revenue': 1944.58}, {'customer': 'LIGHTING BY JARED', 'revenue': 1906.62}, {'customer': 'Hye Lighting Co', 'revenue': 1804.37}, {'customer': 'Destin Lighting', 'revenue': 1696.95}, {'customer': '!! Lando Lighting', 'revenue': 1686.52}, {'customer': 'Florida Lighting dba Lighting Depot dba Fla Lighting Inc', 'revenue': 1672.51}, {'customer': 'Carolina Lanterns (Pelican Equip)', 'revenue': 1587.0}, {'customer': '!! Modern Komfort Furnishings Inc.', 'revenue': 1560.4}, {'customer': 'CED dba Consolidated Electrical Dist : CED DBA: Notoco Indus', 'revenue': 1557.0}, {'customer': 'The Lamp Outlet : Quinn Wholesale LLC dba Quintessential Lig', 'revenue': 1419.8}, {'customer': 'Lamps.com, Inc', 'revenue': 1392.08}, {'customer': 'Inline Electric Supply', 'revenue': 1270.0}, {'customer': 'The Salt Box Lighting Inc.', 'revenue': 1270.0}, {'customer': 'Southern Lights', 'revenue': 1270.0}, {'customer': 'Dhillon Lighting (Calgary - Gurpreet)', 'revenue': 1247.4}, {'customer': 'Capitol Lighting Gallery', 'revenue': 1233.0}, {'customer': 'Echelon Interiors', 'revenue': 1204.15}, {'customer': 'Southern Interiors & Lighting (Warner Robins)', 'revenue': 1164.0}, {'customer': 'Walnut Creek Lighting', 'revenue': 1164.0}, {'customer': 'Rainbow Lighting (NY)', 'revenue': 1143.0}, {'customer': 'Light N Leisure Inc', 'revenue': 1058.0}, {'customer': 'LJP Enterprises, Inc. dba Southside Lighting Gallery', 'revenue': 1058.0}, {'customer': 'Design Superstore / Designco', 'revenue': 1058.0}, {'customer': 'Haus Appeal dba Bliss Modern', 'revenue': 1047.75}, {'customer': 'Winsupply Elizabethtown : Winsupply Hendersonville TN', 'revenue': 1028.0}, {'customer': 'Lighting Incorporated', 'revenue': 1009.25}, {'customer': 'Hubbard Supplyhouse', 'revenue': 1007.0}, {'customer': 'St Louis Metro Electric', 'revenue': 1006.36}, {'customer': 'Southern Lighting Gallery (Augusta) : Southern Lighting Gall', 'revenue': 948.1}, {'customer': 'Dement Lighting', 'revenue': 928.4}, {'customer': 'Lifestyles Store Inc', 'revenue': 899.3}, {'customer': 'Light and Day', 'revenue': 843.7}, {'customer': 'CAPITOL LTG 1800LIGHTING.COM : CAPITOL LIGHTING (HANOVER)', 'revenue': 793.5}, {'customer': 'CAPITOL LTG 1800LIGHTING.COM : CAPITOL LIGHTING (BOCA RATON)', 'revenue': 793.5}, {'customer': 'Royaume Luminaire', 'revenue': 698.5}, {'customer': 'LIGHTSHINE INC DBA URBAN LIGHTS', 'revenue': 694.18}, {'customer': 'The Lighting Showroom, Inc (CA)', 'revenue': 689.06}, {'customer': "Hinkley's Lighting Factory", 'revenue': 678.6}, {'customer': 'Eagle Lighting', 'revenue': 675.65}, {'customer': 'Lighting by Lavonne, LLC', 'revenue': 635.0}, {'customer': 'Chloe Winston Lighting Design', 'revenue': 635.0}, {'customer': 'Gross Lighting & Home', 'revenue': 635.0}, {'customer': 'Greer Lighting Center LLC', 'revenue': 635.0}, {'customer': 'VP Supply', 'revenue': 635.0}, {'customer': 'Home & Light Valdosta', 'revenue': 635.0}, {'customer': 'Passion Lighting DBA Cannon & Crossbow', 'revenue': 635.0}, {'customer': 'Plumbing Distributors Inc dba PDI', 'revenue': 635.0}, {'customer': 'Lighting Palace Design Center', 'revenue': 635.0}, {'customer': 'Paramont- EO, Inc', 'revenue': 635.0}, {'customer': "Wilkinson's House of Lighting", 'revenue': 635.0}, {'customer': 'Coley Electric & Plumbing (Douglas)', 'revenue': 635.0}, {'customer': 'Lighting by Design LLC (Maryland)', 'revenue': 635.0}, {'customer': 'Aztec Lighting', 'revenue': 635.0}, {'customer': 'CES Acquisition dba Cardello Lighting & Electric Supply', 'revenue': 635.0}, {'customer': 'Bright Side Ptnrs dba Tallahassee Lighting', 'revenue': 635.0}, {'customer': "Graham's Lighting Inc (Franklin)", 'revenue': 635.0}, {'customer': "Butler's Electric (Myrtle Beach)", 'revenue': 635.0}, {'customer': 'Mayson Enterprises dba Aura Lighting', 'revenue': 635.0}, {'customer': 'Rexel USA, Inc. : Rexel USA, Inc. dba Teche Electric Supply', 'revenue': 635.0}, {'customer': 'Sun Lighting (Tempe)', 'revenue': 635.0}, {'customer': 'Milliken Investments dba Shallotte Electric Stores', 'revenue': 635.0}, {'customer': 'Hermitage Lighting Gallery', 'revenue': 614.0}, {'customer': 'City Lights (San Francisco)', 'revenue': 595.73}, {'customer': 'Richardson Lighting', 'revenue': 581.9}, {'customer': "Don's Light House LTD", 'revenue': 581.9}, {'customer': 'Consumers Lighting and Lamps', 'revenue': 574.95}, {'customer': 'Expressions Home Lighting', 'revenue': 571.5}, {'customer': 'Robinson Lighting Ltd (ROB) : Norburn Lighting & Bath Centre', 'revenue': 558.8}, {'customer': 'Paradise Lighting', 'revenue': 548.9}, {'customer': 'Litemode Limited', 'revenue': 548.9}, {'customer': 'Queen City Stone dba Queen City Studio', 'revenue': 529.0}, {'customer': 'Magnolia Lighting, Inc', 'revenue': 529.0}, {'customer': 'Gallery of Lighting (Holder Electric)', 'revenue': 529.0}, {'customer': 'Sonepar dba Capital Electric : Sonepar dba Billows Electric', 'revenue': 529.0}, {'customer': 'Lighting by Design (Exton, PA)', 'revenue': 529.0}, {'customer': 'Lamp Shop of Naples Co', 'revenue': 529.0}, {'customer': 'Accent Lighting (OR)', 'revenue': 529.0}, {'customer': "Christie's Lighting Gallery", 'revenue': 529.0}, {'customer': 'Front Street Lighting', 'revenue': 529.0}, {'customer': 'RDIC LLC dba Russell Home Decor / Russell Lands', 'revenue': 529.0}, {'customer': 'Fort Worth Lighting', 'revenue': 529.0}, {'customer': 'Legacy Lighting, LLC', 'revenue': 529.0}, {'customer': 'Timberlake Lighting of Lynchburg', 'revenue': 529.0}, {'customer': 'ALLOWAY LIGHTING, LLC', 'revenue': 529.0}, {'customer': 'Bayside Electric Supply Co', 'revenue': 529.0}, {'customer': 'Lumber One Home Center', 'revenue': 529.0}, {'customer': 'Alice Stillabower Design', 'revenue': 529.0}, {'customer': 'LBU Lighting DBA Boca Bulb Inc : LBU Lighting DBA Central Bu', 'revenue': 529.0}, {'customer': 'Lighting Solutions Design (Owensboro)', 'revenue': 529.0}, {'customer': 'Cardinal Lights Corp DBA Manasquan Lighting', 'revenue': 529.0}, {'customer': "Richard's Lighting", 'revenue': 512.5}, {'customer': 'Lights Unlimited', 'revenue': 508.0}, {'customer': 'Idlewood Electric Supply', 'revenue': 508.0}, {'customer': 'Wilson Lighting of Naples Inc', 'revenue': 508.0}, {'customer': 'Raymond Desteiger Inc dba Design Direct Lighting', 'revenue': 508.0}, {'customer': 'F.W. Webb Company', 'revenue': 507.84}, {'customer': 'Sisters Lighting DBA Anthology Lighting', 'revenue': 499.0}, {'customer': 'Rite Rug DBA Capital Lighting', 'revenue': 499.0}, {'customer': 'Home Lighting Inc. (PA)', 'revenue': 499.0}, {'customer': 'IM Lighting', 'revenue': 499.0}, {'customer': 'Ellen Lighting and Hardware', 'revenue': 499.0}, {'customer': 'The Lighting Gallery (Huntington Station)', 'revenue': 476.1}, {'customer': 'LIGHTOPIA  LLC', 'revenue': 465.58}, {'customer': 'Lyteworks', 'revenue': 460.35}, {'customer': 'Sonepar dba Capital Electric : Sonepar dba QED Galleria Ligh', 'revenue': 449.1}, {'customer': 'Park Lighting and Furniture Ltd dba Cartwright Lighting & Fu', 'revenue': 439.12}, {'customer': "LOWE'S", 'revenue': 424.15}, {'customer': "Carol's Lighting & Fan Shop", 'revenue': 423.2}, {'customer': 'Connecticut Lighting Center', 'revenue': 423.2}, {'customer': 'Lighting Instyle', 'revenue': 416.8}, {'customer': 'Lighting World : Lighting World - FBA', 'revenue': 412.74}, {'customer': 'Sunbelt / Louisiana : Sunbelt / Mississippi', 'revenue': 342.8}, {'customer': 'Euroluce dba Home Lighting', 'revenue': 326.42}, {'customer': 'The Electric Connection ( TEC Electric)', 'revenue': 99.9}, {'customer': 'Dolan NW / Seattle / Globe', 'revenue': 12.7}, {'customer': 'Wilson Lighting of Naples Inc : R. Wilson Lighting Company I', 'revenue': 0.0}, {'customer': 'LIGHT SOURCE LIGHTING [EDI] dba Styles of Lighting', 'revenue': -95.22}, {'customer': 'DULLES ELECTRIC AND SUPPLY', 'revenue': -102.97}, {'customer': 'Lighting Zone, Inc', 'revenue': -1350.0}] | [{'item': '3-1773-6-320', 'desc': 'Ashburn 6-Light Pendant in Warm Brass and Rope', 'available': 23}] |
| 1-312-15-322 | Middleton 15-Light Chandelier in Warm Brass | MIDDL | 189,184.96 | 220 | — | 2026-07-03 | [{'customer': 'WAYFAIR LLC', 'revenue': 19878.56}, {'customer': 'FERGUSON', 'revenue': 13821.8}, {'customer': 'Inline Electric Supply', 'revenue': 9599.0}, {'customer': 'Lights Unlimited', 'revenue': 6408.0}, {'customer': 'LAMPS PLUS INC', 'revenue': 5464.05}, {'customer': 'BELAMI ECommerce', 'revenue': 4723.35}, {'customer': 'Lighting Design Company', 'revenue': 4411.0}, {'customer': "LOWE'S", 'revenue': 4150.04}, {'customer': 'The Factory', 'revenue': 3968.0}, {'customer': 'First Coast Lighting & Fans', 'revenue': 3884.0}, {'customer': 'BUILD.COM', 'revenue': 3858.01}, {'customer': 'Lyteout dba Lightstyle of Orlando', 'revenue': 3802.2}, {'customer': 'The Electric Connection ( TEC Electric)', 'revenue': 3728.0}, {'customer': 'Nova Lighting fka Hansen Lighting', 'revenue': 3591.24}, {'customer': 'CAPITOL LTG 1800LIGHTING.COM', 'revenue': 3435.0}, {'customer': 'Palmer Electric Co dba Showcase Lighting (FL)', 'revenue': 3373.18}, {'customer': 'Sunbelt / Louisiana : Sunbelt / Mississippi', 'revenue': 3301.0}, {'customer': 'The Brecher Co, Inc', 'revenue': 3154.4}, {'customer': 'IM Lighting', 'revenue': 3136.1}, {'customer': 'Galleria Lighting Inc.', 'revenue': 3004.7}, {'customer': 'Home & Light Valdosta', 'revenue': 2913.0}, {'customer': 'Connecticut Lighting Center', 'revenue': 2796.0}, {'customer': 'Lighting World', 'revenue': 2485.6}, {'customer': 'Farvahar Inc Dba Posh Lighting', 'revenue': 2389.59}, {'customer': 'Lighting Incorporated', 'revenue': 2378.75}, {'customer': 'F.W. Webb Company', 'revenue': 2352.31}, {'customer': 'Colonial Lighting LLC dba Georgia Lighting', 'revenue': 2136.0}, {'customer': 'CES Acquisition dba Cardello Lighting & Electric Supply', 'revenue': 2136.0}, {'customer': 'Paulus Enterprises dba James & Co Lighting', 'revenue': 2136.0}, {'customer': 'Pine Grove Electric Supply Co', 'revenue': 2081.0}, {'customer': 'Hortons of LaGrange', 'revenue': 1902.96}, {'customer': 'OSMOND DESIGNS INC.', 'revenue': 1747.5}, {'customer': 'Lamp Warehouse dba Lighting Expo', 'revenue': 1708.8}, {'customer': 'Aggieland Lighting', 'revenue': 1695.5}, {'customer': 'Lamps.com, Inc', 'revenue': 1670.12}, {'customer': 'Echelon Interiors', 'revenue': 1350.78}, {'customer': 'Southern Pipe & Supply (GA)', 'revenue': 1296.31}, {'customer': 'Robinson Lighting Ltd (ROB) : B.A. Robinson  (ROB) (BRANDON,', 'revenue': 1281.5}, {'customer': '!! Gagnun Interior Concept Studio Inc DBA Boutique Intempore', 'revenue': 1281.5}, {'customer': 'The Electrical & Plumbing Store : Electrical & Plumbing Stor', 'revenue': 1281.5}, {'customer': 'Royal Lighting (Canada) dba Royal Lighting Limited Partnersh', 'revenue': 1281.5}, {'customer': 'Park Lighting and Furniture Ltd dba Cartwright Lighting & Fu', 'revenue': 1281.5}, {'customer': 'Sonepar dba Capital Electric : Sonepar dba Billows Electric', 'revenue': 1165.0}, {'customer': 'Raymond Desteiger Inc dba Design Direct Lighting', 'revenue': 1165.0}, {'customer': 'Stokes Electric Company', 'revenue': 1165.0}, {'customer': 'Muska Lighting', 'revenue': 1165.0}, {'customer': 'Paramont- EO, Inc', 'revenue': 1165.0}, {'customer': 'Dealers Electrical Sys. Co (Bryan)', 'revenue': 1165.0}, {'customer': 'Hagens Lighting', 'revenue': 1165.0}, {'customer': "Graham's Lighting Inc (Franklin)", 'revenue': 1165.0}, {'customer': 'Bright Ideas (Rochester)', 'revenue': 1165.0}, {'customer': 'Scott Electric Co', 'revenue': 1165.0}, {'customer': 'VALENCIA LIGHTING & DESIGN', 'revenue': 1165.0}, {'customer': "Seth's Lighting & Assoc. Inc", 'revenue': 1165.0}, {'customer': 'Design Superstore / Designco', 'revenue': 1165.0}, {'customer': 'Home Lighting Inc. (PA)', 'revenue': 1165.0}, {'customer': '!! Lighting Connections LLC', 'revenue': 1165.0}, {'customer': 'Dhillon Lighting Inc (Edmonton)', 'revenue': 1132.45}, {'customer': 'Elm Ridge Lighting & Interior', 'revenue': 1068.1}, {'customer': 'Carrington Lighting dba Can-Kor', 'revenue': 1068.1}, {'customer': 'St Louis Metro Electric', 'revenue': 1025.2}, {'customer': '!! CFSI Interiors Limited DBA Taylor Flooring', 'revenue': 1007.6}, {'customer': 'Asburys Design', 'revenue': 971.0}, {'customer': 'Magnolia Lighting, Inc', 'revenue': 971.0}, {'customer': 'Ray Mart Inc dba Tri-Supply', 'revenue': 971.0}, {'customer': 'Crescent Lighting Supply Inc (WA)', 'revenue': 971.0}, {'customer': 'Dhillon Lighting (Calgary - Gurpreet)', 'revenue': 961.29}, {'customer': "Isabelle's Lighting", 'revenue': 932.16}, {'customer': 'Nova Lighting fka Hansen Lighting : LIGHTING SPECIALISTS', 'revenue': 916.62}, {'customer': "Designer's Mart", 'revenue': 916.0}, {'customer': 'Hi-Light Decorating', 'revenue': 916.0}, {'customer': 'Legend Lighting', 'revenue': 916.0}, {'customer': 'Timberlake Lighting of Lynchburg', 'revenue': 916.0}, {'customer': 'Northern Lighting, Inc', 'revenue': 873.75}, {'customer': 'Mainland Lighting Warehouse', 'revenue': 753.41}, {'customer': 'LIGHT SOURCE LIGHTING [EDI] dba Styles of Lighting', 'revenue': 745.6}, {'customer': 'CAPITOL LTG 1800LIGHTING.COM : CAPITOL LIGHTING (HANOVER)', 'revenue': 687.0}, {'customer': 'BELAMI ECommerce : BELAMI CANADA', 'revenue': 627.33}, {'customer': 'Sonepar dba Capital Electric : Echo Electric Supply dba Echo', 'revenue': 545.0}, {'customer': 'Wilson 6 Enterprises Inc. DBA: Mountain Lighting & Design', 'revenue': 458.0}, {'customer': 'LIGHTING BY JARED', 'revenue': 93.2}, {'customer': 'Winsupply Elizabethtown : Winsupply dba Bowling Green WLC 14', 'revenue': 0.0}, {'customer': 'Southern Lighting Gallery (Augusta)', 'revenue': -373.7}, {'customer': 'Accent Lighting (KS)', 'revenue': -634.5}] | [{'item': '1-308-8-44', 'desc': 'Middleton 8-Light Chandelier in Classic Bronze', 'available': 66}, {'item': '1-308-8-322', 'desc': 'Middleton 8-Light Chandelier in Warm Brass', 'available': 62}, {'item': '1-308-8-89', 'desc': 'Middleton 8-Light Chandelier in Matte Black', 'available': 62}, {'item': '1-307-6-322', 'desc': 'Middleton 6-Light Chandelier in Warm Brass', 'available': 49}, {'item': '1-307-6-89', 'desc': 'Middleton 6-Light Chandelier in Matte Black', 'available': 43}, {'item': '1-308-8-SN', 'desc': 'Middleton 8-Light Chandelier in Satin Nickel', 'available': 42}, {'item': '1-312-15-89', 'desc': 'Middleton 15-Light Chandelier in Matte Black', 'available': 32}, {'item': '1-310-10-322', 'desc': 'Middleton 10-Light Chandelier in Warm Brass', 'available': 31}, {'item': '1-310-10-89', 'desc': 'Middleton 10-Light Chandelier in Matte Black', 'available': 29}] |
| 9-303-1-322 | Monroe 1-Light Wall Sconce in Warm Brass | MONRO | 186,271 | 3,150 | — | 2026-07-03 | [{'customer': 'WAYFAIR LLC', 'revenue': 38103.98}, {'customer': 'BUILD.COM', 'revenue': 17884.75}, {'customer': 'FERGUSON', 'revenue': 14022.57}, {'customer': 'Lighting World : Lighting World - FBA', 'revenue': 10339.0}, {'customer': 'Gadsden Lighting Showroom Inc', 'revenue': 6027.24}, {'customer': 'LUMENS LIGHT & LIVING (Y DESIGN)', 'revenue': 5788.58}, {'customer': 'CAPITOL LTG 1800LIGHTING.COM', 'revenue': 4748.25}, {'customer': 'Inline Electric Supply', 'revenue': 4490.0}, {'customer': 'LAMPS PLUS INC', 'revenue': 4126.3}, {'customer': 'Shades of Light', 'revenue': 3441.69}, {'customer': 'Sunbelt / Louisiana', 'revenue': 3208.5}, {'customer': "Richard's Lighting", 'revenue': 2877.57}, {'customer': 'Lifestyles Store Inc', 'revenue': 2796.0}, {'customer': 'Sunbelt / Louisiana : Sunbelt / Mississippi', 'revenue': 2733.0}, {'customer': '2641426 Ont Inc dba Lighthouse Cabinetry', 'revenue': 2544.1}, {'customer': 'BELAMI ECommerce', 'revenue': 1953.28}, {'customer': "Graham's Lighting Inc (Franklin)", 'revenue': 1886.0}, {'customer': 'Rexel USA, Inc. : Rexel USA, Inc. dba Mayer Electric', 'revenue': 1841.0}, {'customer': 'Dealers Electrical Sys. Co (Bryan)', 'revenue': 1748.0}, {'customer': 'Nova Lighting fka Hansen Lighting', 'revenue': 1629.06}, {'customer': 'LIGHTING BY JARED', 'revenue': 1499.54}, {'customer': 'The Home Depot : Home Depot - Canada', 'revenue': 1432.44}, {'customer': "Wilkinson's House of Lighting", 'revenue': 1386.4}, {'customer': 'Dominion Electric Supply Co, a Division of Border States', 'revenue': 1185.0}, {'customer': 'Mechanical-Electrical-Whole', 'revenue': 1114.0}, {'customer': 'The Lighting Gallery (Huntington Station)', 'revenue': 1066.0}, {'customer': 'Del Mar Designs dba Del Mar Fans & Lighting', 'revenue': 1056.3}, {'customer': 'Lighting World', 'revenue': 948.8}, {'customer': 'Colonial Lighting LLC dba Georgia Lighting', 'revenue': 945.0}, {'customer': 'ALLOWAY LIGHTING, LLC', 'revenue': 884.0}, {'customer': 'Hermitage Lighting Gallery', 'revenue': 882.0}, {'customer': 'CED dba Consolidated Electrical Dist : CED DBA: Notoco Indus', 'revenue': 859.12}, {'customer': 'Gross Lighting & Home : Indiana Lighting Center', 'revenue': 857.0}, {'customer': 'Illuminate Lighting', 'revenue': 834.0}, {'customer': 'Lights Unlimited', 'revenue': 819.4}, {'customer': 'Western Chandelier Co', 'revenue': 793.45}, {'customer': 'Kendall Electric Inc', 'revenue': 784.0}, {'customer': 'Parrish Family Enterprises dba American Lighting and Design', 'revenue': 780.81}, {'customer': 'Lighting Design Company', 'revenue': 717.3}, {'customer': 'Net Retailers, LLC', 'revenue': 709.35}, {'customer': 'Ocean Pacific Lighting Inc', 'revenue': 705.54}, {'customer': 'WOLFE LIGHTING & ACCENTS', 'revenue': 622.0}, {'customer': 'Richardson Lighting', 'revenue': 616.39}, {'customer': 'Stokes Electric Company', 'revenue': 616.0}, {'customer': 'Chester Lighting : Doylestown Electric', 'revenue': 592.97}, {'customer': 'The Brecher Co, Inc', 'revenue': 588.31}, {'customer': 'Coffman Home Decor, LLC', 'revenue': 588.0}, {'customer': 'IBS Lighting LLC', 'revenue': 588.0}, {'customer': 'Montreal Lighting & Hardware', 'revenue': 576.4}, {'customer': 'DULLES ELECTRIC AND SUPPLY', 'revenue': 575.0}, {'customer': 'Carolina Lanterns (Pelican Equip)', 'revenue': 574.0}, {'customer': 'Design Superstore / Designco', 'revenue': 574.0}, {'customer': 'House of Carpets', 'revenue': 563.05}, {'customer': 'Hudson Parc Lighting & Design', 'revenue': 556.0}, {'customer': 'Capitol Lighting Gallery', 'revenue': 530.6}, {'customer': 'J.D. Lighting', 'revenue': 503.8}, {'customer': 'St Louis Metro Electric', 'revenue': 482.24}, {'customer': 'McManus Company', 'revenue': 474.0}, {'customer': 'Dement Lighting', 'revenue': 469.2}, {'customer': 'LDB Holdings LLC dba CW Floors and Lighting', 'revenue': 458.0}, {'customer': 'Lightology', 'revenue': 453.36}, {'customer': 'Lighting Emporium Inc', 'revenue': 445.6}, {'customer': 'Southern Pipe & Supply (GA)', 'revenue': 435.62}, {'customer': 'Robinson Lighting Ltd (ROB) : Norburn Lighting & Bath Centre', 'revenue': 431.2}, {'customer': 'The Electrical & Plumbing Store : Electrical & Plumbing Stor', 'revenue': 431.2}, {'customer': 'Robinson Lighting Ltd (ROB) : B.A. Robinson  (ROB) (BRANDON,', 'revenue': 431.2}, {'customer': 'Laura of Pembroke', 'revenue': 416.74}, {'customer': 'HOUZZ SHOP', 'revenue': 416.22}, {'customer': 'Multi-Luminaire Gatineau : Multi-Luminaire (Ottawa)', 'revenue': 411.4}, {'customer': 'Flinz Holdings LLC', 'revenue': 410.0}, {'customer': 'Elan Studio Lighting', 'revenue': 410.0}, {'customer': 'Denali Lighting LLC', 'revenue': 404.83}, {'customer': "Graham's Lighting Fixtures Inc (Memphis)", 'revenue': 392.0}, {'customer': 'Virginia-Carolina Lighting Inc dba Coastal Lighting & Supply', 'revenue': 392.0}, {'customer': 'Locke Supply', 'revenue': 392.0}, {'customer': 'Construction Resources Co LLC dba CR Lighting', 'revenue': 392.0}, {'customer': "Coburn Supply Company dba Coburn's", 'revenue': 385.0}, {'customer': '!! U.S. Electrical Services Inc. dba Wiedenbach Brown', 'revenue': 385.0}, {'customer': 'The Salt Box Lighting Inc.', 'revenue': 375.08}, {'customer': 'F.W. Webb Company', 'revenue': 360.6}, {'customer': 'American Lighting Inc', 'revenue': 360.0}, {'customer': 'CES Acquisition dba Cardello Lighting & Electric Supply', 'revenue': 360.0}, {'customer': 'KLS LLC dba Spectrum Lighting', 'revenue': 360.0}, {'customer': "Isabelle's Lighting", 'revenue': 353.44}, {'customer': '2641426 Ont Inc dba Lighthouse Cabinetry : Lighthouse Cabine', 'revenue': 352.88}, {'customer': 'Queen City Stone dba Queen City Studio', 'revenue': 345.31}, {'customer': 'Lighting Instyle', 'revenue': 344.56}, {'customer': 'LIGHTOPIA  LLC', 'revenue': 344.4}, {'customer': 'The Lighting Corner', 'revenue': 328.0}, {'customer': 'Sisters Lighting DBA Anthology Lighting', 'revenue': 328.0}, {'customer': 'Denney Electric Supply (Ambler, PA)', 'revenue': 328.0}, {'customer': 'Meuth Wallpaper dba Sugar Bakers', 'revenue': 323.4}, {'customer': 'Paulus Enterprises dba James & Co Lighting', 'revenue': 318.0}, {'customer': 'Lights of Oconee', 'revenue': 318.0}, {'customer': 'Accent Lighting (KS)', 'revenue': 313.6}, {'customer': '!! Carly Blalock Interiors', 'revenue': 311.85}, {'customer': 'Rexel USA, Inc. : Rexel USA, Inc. dba Teche Electric Supply', 'revenue': 308.0}, {'customer': 'Dolan NW / Seattle / Globe', 'revenue': 296.8}, {'customer': 'Team Electric Supply, LLC', 'revenue': 294.0}, {'customer': "LOWE'S", 'revenue': 289.94}, {'customer': "Christie's Lighting Gallery", 'revenue': 289.51}, {'customer': 'Gateway Lighting & Design Inc', 'revenue': 280.5}, {'customer': 'The Finishing Touch', 'revenue': 269.37}, {'customer': 'Haus Appeal dba Bliss Modern', 'revenue': 264.55}, {'customer': 'Gallery of Lighting (Holder Electric)', 'revenue': 262.3}, {'customer': 'Home & Light Valdosta', 'revenue': 256.67}, {'customer': 'LIGHT SOURCE LIGHTING [EDI] dba Styles of Lighting', 'revenue': 246.65}, {'customer': 'Sonepar dba Capital Electric : Sonepar dba North Coast Light', 'revenue': 246.0}, {'customer': '!! Ana Cole Interiors Ltd', 'revenue': 245.0}, {'customer': 'Hortons of LaGrange', 'revenue': 231.0}, {'customer': 'Lighting Incorporated', 'revenue': 231.0}, {'customer': 'Rite Rug DBA Capital Lighting', 'revenue': 231.0}, {'customer': 'Pineridge Hollow/Corp 3641015', 'revenue': 215.6}, {'customer': 'Royal Lighting (Canada) dba Royal Lighting Limited Partnersh', 'revenue': 215.6}, {'customer': 'Cregger Co LLC', 'revenue': 212.43}, {'customer': 'The Lighthouse (ME)', 'revenue': 208.32}, {'customer': 'Southern Pipe & Supply (LA)', 'revenue': 207.89}, {'customer': 'Southern Interiors & Lighting (Warner Robins)', 'revenue': 196.0}, {'customer': 'Lowcountry Lighting Studio LLC', 'revenue': 196.0}, {'customer': 'William L Hart Designs LLC DBA Hart Designs LLC', 'revenue': 196.0}, {'customer': 'Crescent Lighting Supply Inc (WA)', 'revenue': 196.0}, {'customer': 'The Jarrell Company', 'revenue': 196.0}, {'customer': 'Anzalone Electric', 'revenue': 196.0}, {'customer': 'Dhillon Lighting (Calgary - Gurpreet)', 'revenue': 194.04}, {'customer': 'CAPITOL LTG 1800LIGHTING.COM : CAPITOL LIGHTING (HANOVER)', 'revenue': 184.5}, {'customer': 'Aiken Lighting', 'revenue': 183.25}, {'customer': 'Carrington Lighting dba Can-Kor', 'revenue': 180.4}, {'customer': 'Cayce Mill Supply Co', 'revenue': 177.62}, {'customer': 'Wilson 6 Enterprises Inc. DBA: Mountain Lighting & Design', 'revenue': 176.4}, {'customer': 'Pine Lighting', 'revenue': 175.48}, {'customer': 'Lamps.com, Inc', 'revenue': 167.69}, {'customer': 'The Home Depot', 'revenue': 166.76}, {'customer': 'Premier Bath, Lighting (MI)', 'revenue': 164.0}, {'customer': 'Sonepar dba Capital Electric : Echo Electric Supply dba Echo', 'revenue': 164.0}, {'customer': 'Mathes of Alabama Elec. Supply', 'revenue': 164.0}, {'customer': 'Sun Lighting (Tempe)', 'revenue': 164.0}, {'customer': 'White Star Supply LLC', 'revenue': 164.0}, {'customer': 'Southern Lighting Gallery (Augusta)', 'revenue': 164.0}, {'customer': 'P&F Lites Etc, LLC / LITES ETCETERA, INC', 'revenue': 164.0}, {'customer': 'Ellen Lighting and Hardware', 'revenue': 154.0}, {'customer': 'Colonial Electric Supply Co', 'revenue': 154.0}, {'customer': 'Lighting EFX', 'revenue': 152.19}, {'customer': 'IM Lighting', 'revenue': 146.8}, {'customer': 'Butler Lighting of High Point', 'revenue': 146.3}, {'customer': 'Nova Lighting fka Hansen Lighting : LIGHTING SPECIALISTS', 'revenue': 144.32}, {'customer': 'First Coast Lighting & Fans', 'revenue': 138.6}, {'customer': 'Raymond Desteiger Inc dba Design Direct Lighting', 'revenue': 131.2}, {'customer': 'Idlewood Electric Supply', 'revenue': 131.2}, {'customer': 'Pine Tree Lighting dba Pine Tree Furniture', 'revenue': 98.0}, {'customer': 'Light Gallery Plus', 'revenue': 98.0}, {'customer': 'Lighting South LLC', 'revenue': 92.0}, {'customer': 'BGZA, INC. dba BG Design Center', 'revenue': 89.57}, {'customer': 'Coco & Dash', 'revenue': 82.0}, {'customer': 'Southern Lighting (Chattanooga)', 'revenue': 82.0}, {'customer': "Victor's Lighting", 'revenue': 80.0}, {'customer': 'Raymond Desteiger Inc dba Design Direct Lighting : DesignDir', 'revenue': 78.4}, {'customer': 'DISCOUNT PLUMBING & ELECTRIC', 'revenue': 77.0}, {'customer': '!! Gagnun Interior Concept Studio Inc DBA Boutique Intempore', 'revenue': 75.79}, {'customer': 'BELAMI ECommerce : BELAMI CANADA', 'revenue': 73.29}, {'customer': 'Light Brite Distributing Inc.', 'revenue': 7.33}, {'customer': 'Danielhouse Studios, Inc', 'revenue': 0.0}, {'customer': 'Wiseway Supply', 'revenue': 0.0}, {'customer': 'Littman Bros Energy Supplies', 'revenue': 0.0}, {'customer': 'LIGHT SOURCE LIGHTING [EDI] dba Styles of Lighting : Light S', 'revenue': -115.9}, {'customer': 'J & B Supply Inc / JBS', 'revenue': -154.0}, {'customer': 'M & M Lighting, L.P.', 'revenue': -366.93}, {'customer': 'Lyteout dba Lightstyle of Orlando', 'revenue': -1113.2}] | [{'item': '9-302-1-89', 'desc': 'Monroe 1-Light Wall Sconce in Matte Black', 'available': 150}, {'item': '9-303-1-89', 'desc': 'Monroe 1-Light Wall Sconce in Matte Black', 'available': 139}, {'item': '9-7144-1-SN', 'desc': 'Monroe 1-Light Wall Sconce in Satin Nickel', 'available': 119}, {'item': '9-303-1-SN', 'desc': 'Monroe 1-Light Wall Sconce in Satin Nickel', 'available': 101}, {'item': '9-7144-1-44', 'desc': 'Monroe 1-Light Wall Sconce in Classic Bronze', 'available': 68}, {'item': '9-7144-1-109', 'desc': 'Monroe 1-Light Wall Sconce in Polished Nickel', 'available': 66}, {'item': '9-302-1-44', 'desc': 'Monroe 1-Light Wall Sconce in Classic Bronze', 'available': 8}] |
| 9-7144-1-322 | Monroe 1-Light Wall Sconce in Warm Brass | MONRO | 162,609.70 | 2,783 | — | 2026-06-17 | [{'customer': 'WAYFAIR LLC', 'revenue': 78986.48}, {'customer': 'LAMPS PLUS INC', 'revenue': 6747.17}, {'customer': 'BUILD.COM', 'revenue': 5788.63}, {'customer': 'FERGUSON', 'revenue': 5625.68}, {'customer': 'Lighting World : Lighting World - FBA', 'revenue': 4955.5}, {'customer': 'The Home Depot', 'revenue': 4659.83}, {'customer': 'CAPITOL LTG 1800LIGHTING.COM', 'revenue': 4186.5}, {'customer': 'Shades of Light', 'revenue': 3851.0}, {'customer': 'Inline Electric Supply', 'revenue': 3030.0}, {'customer': 'LUMENS LIGHT & LIVING (Y DESIGN)', 'revenue': 1868.3}, {'customer': 'Lighting World', 'revenue': 1775.73}, {'customer': 'Multi-Luminaire Gatineau : Multi-Luminaire (Ottawa)', 'revenue': 1754.5}, {'customer': 'Nova Lighting fka Hansen Lighting', 'revenue': 1613.65}, {'customer': 'Mechanical-Electrical-Whole', 'revenue': 1430.0}, {'customer': '2641426 Ont Inc dba Lighthouse Cabinetry', 'revenue': 1374.64}, {'customer': 'Aggieland Lighting', 'revenue': 1281.75}, {'customer': "Graham's Lighting Inc (Franklin)", 'revenue': 1248.0}, {'customer': 'Haus Appeal dba Bliss Modern', 'revenue': 1201.76}, {'customer': 'Lamps.com, Inc', 'revenue': 1170.47}, {'customer': 'DULLES ELECTRIC AND SUPPLY', 'revenue': 1098.73}, {'customer': 'Del Mar Designs dba Del Mar Fans & Lighting', 'revenue': 1083.03}, {'customer': 'BELAMI ECommerce', 'revenue': 1070.53}, {'customer': 'LIGHTING BY JARED', 'revenue': 1068.79}, {'customer': 'Rexel USA, Inc. : Rexel USA, Inc. dba Mayer Electric', 'revenue': 816.0}, {'customer': 'Lighting Design Company', 'revenue': 785.7}, {'customer': 'American Lighting Inc', 'revenue': 770.0}, {'customer': 'Sunbelt / Louisiana', 'revenue': 714.4}, {'customer': 'Lightology', 'revenue': 707.44}, {'customer': 'Lifestyles Store Inc', 'revenue': 707.27}, {'customer': 'Lighting Superstore', 'revenue': 702.93}, {'customer': 'The Home Depot : Home Depot - Canada', 'revenue': 659.5}, {'customer': 'Fusion Light and Design', 'revenue': 587.5}, {'customer': 'Lampworks dba Lamp & Shadework', 'revenue': 552.0}, {'customer': 'Rite Rug DBA Capital Lighting', 'revenue': 552.0}, {'customer': 'Lighting Incorporated', 'revenue': 550.0}, {'customer': 'CED dba Consolidated Electrical Dist : CED DBA: Notoco Indus', 'revenue': 542.0}, {'customer': 'Cape Electrical Supply', 'revenue': 540.96}, {'customer': 'Capitol Lighting Gallery', 'revenue': 536.0}, {'customer': 'Gateway Lighting & Design Inc', 'revenue': 472.61}, {'customer': 'Menards, Inc', 'revenue': 471.2}, {'customer': 'Lyteout dba Lightstyle of Orlando', 'revenue': 440.0}, {'customer': 'Sonepar dba Capital Electric : Echo Electric Supply dba Echo', 'revenue': 440.0}, {'customer': 'Bright Side Ptnrs dba Tallahassee Lighting', 'revenue': 440.0}, {'customer': "Hinkley's Lighting Factory", 'revenue': 420.2}, {'customer': 'The Lighting Studio of 30A (Santa Rosa Beach)', 'revenue': 419.8}, {'customer': 'Carrington Lighting dba Can-Kor', 'revenue': 404.8}, {'customer': 'Union Lighting & Furnishings (Toronto)', 'revenue': 397.71}, {'customer': 'Wilson 6 Enterprises Inc. DBA: Mountain Lighting & Design', 'revenue': 396.0}, {'customer': 'Wilson Lighting of Naples Inc : R. Wilson Lighting Company I', 'revenue': 385.6}, {'customer': 'Wiseway Supply', 'revenue': 385.0}, {'customer': 'Dolan NW / Seattle / Globe', 'revenue': 385.0}, {'customer': 'Elaine Everetts Lighting', 'revenue': 368.0}, {'customer': 'Plumbing Distributors Inc dba PDI', 'revenue': 368.0}, {'customer': 'Nova Lighting fka Hansen Lighting : LIGHTING SPECIALISTS', 'revenue': 339.68}, {'customer': 'CAPITOL LTG 1800LIGHTING.COM : CAPITOL LIGHTING (PARAMUS)', 'revenue': 303.0}, {'customer': 'The Light Source', 'revenue': 276.0}, {'customer': 'City Lights (San Francisco)', 'revenue': 276.0}, {'customer': 'Lights Unlimited', 'revenue': 264.0}, {'customer': 'Pine Grove Electric Supply Co', 'revenue': 261.0}, {'customer': 'King Electric Company Inc', 'revenue': 244.7}, {'customer': 'Valley Supply Co', 'revenue': 237.89}, {'customer': 'LIGHTOPIA  LLC', 'revenue': 231.0}, {'customer': 'Flinz Holdings LLC', 'revenue': 230.0}, {'customer': 'Sonepar dba Capital Electric', 'revenue': 220.0}, {'customer': 'Illuminations, Inc. (NE)', 'revenue': 220.0}, {'customer': 'Chester Lighting', 'revenue': 220.0}, {'customer': 'IBS Lighting LLC', 'revenue': 220.0}, {'customer': 'Sweet Home Design Company', 'revenue': 220.0}, {'customer': 'The Salt Box Lighting Inc.', 'revenue': 220.0}, {'customer': 'Coley Electric & Plumbing (Douglas)', 'revenue': 220.0}, {'customer': 'Kansas Lighting', 'revenue': 220.0}, {'customer': 'Central Plumbing & Electric', 'revenue': 220.0}, {'customer': 'James Ashjian Lighting', 'revenue': 220.0}, {'customer': 'Muska Lighting', 'revenue': 220.0}, {'customer': 'Front Street Lighting', 'revenue': 206.4}, {'customer': 'Hye Lighting Co', 'revenue': 198.0}, {'customer': 'Union Lighting (Montreal)', 'revenue': 191.4}, {'customer': 'J.D. Lighting', 'revenue': 191.4}, {'customer': 'Guildwood', 'revenue': 191.4}, {'customer': 'SOUTHWEST PLUMBING SUPPLY', 'revenue': 184.0}, {'customer': 'Kendall Electric Inc', 'revenue': 184.0}, {'customer': 'Sunbelt / Louisiana : Sunbelt / Mississippi', 'revenue': 184.0}, {'customer': 'Hill Country Lighting Center', 'revenue': 184.0}, {'customer': 'Lights of Oconee', 'revenue': 184.0}, {'customer': 'Drew Designs, LLC dba Western Montana Lighting', 'revenue': 184.0}, {'customer': 'ALLOWAY LIGHTING, LLC', 'revenue': 184.0}, {'customer': 'LIGHT SOURCE LIGHTING [EDI] dba Styles of Lighting', 'revenue': 176.64}, {'customer': 'Illuminate Lighting', 'revenue': 174.0}, {'customer': 'United Electric Supply (NE)', 'revenue': 174.0}, {'customer': 'First Coast Lighting & Fans', 'revenue': 174.0}, {'customer': 'Beautiful Things, Inc', 'revenue': 170.4}, {'customer': 'Southern Lighting Gallery (Augusta)', 'revenue': 156.4}, {'customer': 'Idlewood Electric Supply', 'revenue': 154.0}, {'customer': 'Pace Lighting Inc', 'revenue': 146.45}, {'customer': '!! Lando Lighting', 'revenue': 145.2}, {'customer': 'BELAMI ECommerce : BELAMI CANADA', 'revenue': 139.82}, {'customer': '!! Source & Co.', 'revenue': 139.52}, {'customer': 'CAPITOL LTG 1800LIGHTING.COM : CAPITOL LIGHTING (STUART)', 'revenue': 138.0}, {'customer': 'Home & Light Valdosta', 'revenue': 123.3}, {'customer': 'Southern Electric & Plumbing Supply', 'revenue': 122.11}, {'customer': 'Montreal Lighting & Hardware', 'revenue': 101.2}, {'customer': "Coburn Supply Company dba Coburn's", 'revenue': 92.0}, {'customer': "Graham's Lighting Fixtures Inc (Memphis)", 'revenue': 87.0}, {'customer': 'Hermitage Lighting Gallery', 'revenue': 87.0}, {'customer': 'Beals Lighting Gallery', 'revenue': 74.5}, {'customer': 'The Brecher Co, Inc', 'revenue': 36.9}, {'customer': 'Dement Lighting', 'revenue': 0.0}, {'customer': "LOWE'S", 'revenue': 0.0}, {'customer': 'Small Town Home Decor LLC', 'revenue': 0.0}, {'customer': 'Electric Outlet (LIGHTING BY FRAN)', 'revenue': 0.0}, {'customer': 'Western Chandelier Co', 'revenue': -69.9}, {'customer': 'Stokes Electric Company', 'revenue': -71.0}] | [{'item': '9-302-1-89', 'desc': 'Monroe 1-Light Wall Sconce in Matte Black', 'available': 150}, {'item': '9-303-1-89', 'desc': 'Monroe 1-Light Wall Sconce in Matte Black', 'available': 139}, {'item': '9-7144-1-SN', 'desc': 'Monroe 1-Light Wall Sconce in Satin Nickel', 'available': 119}, {'item': '9-303-1-SN', 'desc': 'Monroe 1-Light Wall Sconce in Satin Nickel', 'available': 101}, {'item': '9-7144-1-44', 'desc': 'Monroe 1-Light Wall Sconce in Classic Bronze', 'available': 68}, {'item': '9-7144-1-109', 'desc': 'Monroe 1-Light Wall Sconce in Polished Nickel', 'available': 66}, {'item': '9-302-1-44', 'desc': 'Monroe 1-Light Wall Sconce in Classic Bronze', 'available': 8}] |
| 7-2918-1-156 | Alta 1-Light Pendant in Concrete and Brass | ALTA | 147,597.58 | 537 | — | 2026-06-17 | [{'customer': 'FERGUSON', 'revenue': 12341.14}, {'customer': 'LUMENS LIGHT & LIVING (Y DESIGN)', 'revenue': 8575.49}, {'customer': 'CAPITOL LTG 1800LIGHTING.COM', 'revenue': 8444.25}, {'customer': "Graham's Lighting Inc (Franklin)", 'revenue': 7733.0}, {'customer': 'BUILD.COM', 'revenue': 7081.8}, {'customer': 'Nova Lighting fka Hansen Lighting', 'revenue': 5456.19}, {'customer': 'Lighting Design Company', 'revenue': 4511.3}, {'customer': '2641426 Ont Inc dba Lighthouse Cabinetry', 'revenue': 3939.76}, {'customer': 'WAYFAIR LLC', 'revenue': 3824.25}, {'customer': 'LIGHTOPIA  LLC', 'revenue': 3589.69}, {'customer': 'Hunzicker Lighting Gallery', 'revenue': 3198.61}, {'customer': 'Nebraska Furniture Mart, Inc', 'revenue': 3174.1}, {'customer': 'Pine Grove Electric Supply Co', 'revenue': 2739.9}, {'customer': 'Dhillon Lighting (Calgary - Gurpreet)', 'revenue': 2606.45}, {'customer': 'Lyteout dba Lightstyle of Orlando', 'revenue': 2468.8}, {'customer': 'Lighting Incorporated', 'revenue': 2387.5}, {'customer': '!! The Lifestyled Company LLC', 'revenue': 2360.73}, {'customer': 'LIGHTING BY JARED', 'revenue': 2262.92}, {'customer': 'Fort Worth Lighting', 'revenue': 2224.6}, {'customer': 'Inline Electric Supply', 'revenue': 2000.5}, {'customer': "Wilkinson's House of Lighting", 'revenue': 1855.9}, {'customer': 'Lighting World', 'revenue': 1790.82}, {'customer': 'Small Town Home Decor LLC', 'revenue': 1718.0}, {'customer': 'Sunbelt / Louisiana', 'revenue': 1694.6}, {'customer': 'Lumen Nation LLC', 'revenue': 1628.0}, {'customer': 'Lifestyles Store Inc', 'revenue': 1536.18}, {'customer': '!! Gagnun Interior Concept Studio Inc DBA Boutique Intempore', 'revenue': 1471.91}, {'customer': 'The Lighting Corner', 'revenue': 1447.0}, {'customer': 'Hagens Lighting', 'revenue': 1390.5}, {'customer': 'The Brecher Co, Inc', 'revenue': 1281.3}, {'customer': 'Illuminations', 'revenue': 1254.7}, {'customer': 'Lightology', 'revenue': 1204.72}, {'customer': 'Passion Lighting DBA Cannon & Crossbow', 'revenue': 1186.5}, {'customer': 'Hall Electric Co Inc', 'revenue': 1153.0}, {'customer': 'Village 1, LLC dba Village Home Stores', 'revenue': 1153.0}, {'customer': 'Union Lighting (Montreal)', 'revenue': 1119.25}, {'customer': "Garbe's Lighting & Hardware LLC", 'revenue': 1085.0}, {'customer': 'BELAMI ECommerce', 'revenue': 1059.37}, {'customer': 'Colonial Lighting LLC dba Georgia Lighting', 'revenue': 983.5}, {'customer': 'LAMPS PLUS INC', 'revenue': 977.29}, {'customer': 'Park Lighting and Furniture Ltd dba Cartwright Lighting & Fu', 'revenue': 973.67}, {'customer': 'Carrington Lighting dba Can-Kor', 'revenue': 917.4}, {'customer': 'Muskoka Lighting & Electric', 'revenue': 895.4}, {'customer': 'Urban Rustic Living', 'revenue': 895.4}, {'customer': 'Team Electric Supply, LLC', 'revenue': 847.5}, {'customer': 'Lowcountry Lighting Studio LLC', 'revenue': 814.0}, {'customer': 'Plumbing Distributors Inc dba PDI', 'revenue': 814.0}, {'customer': 'WASATCH LIGHTING INC', 'revenue': 814.0}, {'customer': 'Uncommon Living fka Lighting Unlimited (MS)', 'revenue': 814.0}, {'customer': 'ALLOWAY LIGHTING, LLC', 'revenue': 814.0}, {'customer': 'LIGHTSHINE INC DBA URBAN LIGHTS', 'revenue': 814.0}, {'customer': 'Bright Side Ptnrs dba Tallahassee Lighting', 'revenue': 814.0}, {'customer': 'Kendall Electric Inc', 'revenue': 814.0}, {'customer': 'Aggieland Lighting', 'revenue': 802.25}, {'customer': 'The Light House Gallery (MO)', 'revenue': 773.3}, {'customer': "Carol's Lighting & Fan Shop", 'revenue': 746.0}, {'customer': 'Gorman Brothers Appliance', 'revenue': 746.0}, {'customer': '!! Simply Floors and Lights dba Fielden Ventures LLC', 'revenue': 745.8}, {'customer': 'Janbar Electric Ltd', 'revenue': 745.8}, {'customer': 'Muska Lighting', 'revenue': 678.0}, {'customer': 'Home & Light Valdosta', 'revenue': 678.0}, {'customer': 'The Finishing Touch', 'revenue': 678.0}, {'customer': 'Magnolia Lighting, Inc', 'revenue': 678.0}, {'customer': 'Elan Studio Lighting', 'revenue': 678.0}, {'customer': 'Hudson Parc Lighting & Design', 'revenue': 634.13}, {'customer': 'Robinson Lighting Ltd (ROB) : Norburn Lighting & Bath Centre', 'revenue': 621.61}, {'customer': 'Wiseway Supply', 'revenue': 576.5}, {'customer': 'TURN ON LIGHTING, INC.', 'revenue': 576.5}, {'customer': 'Royaume Luminaire', 'revenue': 563.2}, {'customer': 'J.D. Lighting', 'revenue': 447.7}, {'customer': 'Dhillon Lighting Inc (Edmonton) : Dhillon Lighting Manitoba', 'revenue': 447.7}, {'customer': 'JW Bird and Company Ltd DBA Bird Stairs', 'revenue': 447.7}, {'customer': '!! Lando Lighting', 'revenue': 447.7}, {'customer': '17-90 Lighting dba Illuminate Maine', 'revenue': 407.0}, {'customer': 'Winsupply Elizabethtown : Winsupply Owensboro KY', 'revenue': 407.0}, {'customer': 'BIGGINS LIGHTING', 'revenue': 407.0}, {'customer': 'CED dba Consolidated Electrical Dist : CED dba All Phase Tra', 'revenue': 407.0}, {'customer': 'Sun Lighting (Tempe)', 'revenue': 407.0}, {'customer': 'Lighting South LLC', 'revenue': 407.0}, {'customer': 'IMAGINE MORE SERVICE CORP.', 'revenue': 407.0}, {'customer': 'IBS Lighting LLC', 'revenue': 407.0}, {'customer': "Graham's Lighting Fixtures Inc (Memphis)", 'revenue': 407.0}, {'customer': 'Hajoca dba The Plumbing Warehouse (Lafayette, LA) : Hajoca d', 'revenue': 407.0}, {'customer': 'Fusion Light and Design', 'revenue': 407.0}, {'customer': 'Cleveland Lighting Center', 'revenue': 407.0}, {'customer': 'Lighting EFX', 'revenue': 378.51}, {'customer': 'Dement Lighting', 'revenue': 376.6}, {'customer': 'Maple Ridge Lighting Inc', 'revenue': 372.9}, {'customer': 'Essence Lighting and Design', 'revenue': 372.9}, {'customer': 'Idlewood Electric Supply', 'revenue': 366.3}, {'customer': 'First Coast Lighting & Fans', 'revenue': 366.3}, {'customer': 'Dolan NW / Seattle / Globe', 'revenue': 345.95}, {'customer': 'Hill Country Lighting Center', 'revenue': 339.0}, {'customer': 'Showcase Lighting by 3-G LTD (TX)', 'revenue': 339.0}, {'customer': 'Lights of Oconee', 'revenue': 339.0}, {'customer': 'Hajoca dba The Plumbing Warehouse (Lafayette, LA) : Hajoca d', 'revenue': 339.0}, {'customer': 'LBU Lighting DBA Boca Bulb Inc : LBU Lighting DBA Central Bu', 'revenue': 339.0}, {'customer': 'N S Electric Supply', 'revenue': 339.0}, {'customer': 'Royaume Luminaire Sherbrooke', 'revenue': 326.7}, {'customer': 'Lighting Reflects Design', 'revenue': 309.24}, {'customer': 'The Home Depot', 'revenue': 297.8}, {'customer': 'Deco Luminaire Brossard Dix 30', 'revenue': 261.25}, {'customer': 'Pine Lighting', 'revenue': 255.42}, {'customer': 'Young & Co', 'revenue': 254.25}, {'customer': 'Lighting World : Lighting World - FBA', 'revenue': 244.24}, {'customer': 'Nestie Inc. fka Grand Lighting (CAN)', 'revenue': 223.85}, {'customer': 'Luminous Trends Inc DBA Modern Luxury by LT', 'revenue': 203.5}, {'customer': 'Royaume Luminaire-J.D. Inc', 'revenue': 186.45}, {'customer': 'Plank and Tile', 'revenue': 169.5}, {'customer': 'CED dba Consolidated Electrical Dist : CED dba All Phase Pet', 'revenue': 169.5}, {'customer': 'KIE SUPPLY INC', 'revenue': 169.5}, {'customer': 'Lighting World Inc (Omaha)', 'revenue': 166.2}, {'customer': 'Mainland Lighting Warehouse', 'revenue': 140.8}, {'customer': 'James Ashjian Lighting', 'revenue': 135.6}, {'customer': 'Montreal Lighting & Hardware', 'revenue': 124.79}, {'customer': 'Sweet Home Design Company', 'revenue': 83.4}, {'customer': 'The Lamp and Lighthouse (TN)', 'revenue': 50.99}, {'customer': "Hinkley's Lighting Factory", 'revenue': 30.45}, {'customer': 'Nova Lighting fka Hansen Lighting : LIGHTING SPECIALISTS', 'revenue': 0.0}, {'customer': 'Net Retailers, LLC', 'revenue': 0.0}, {'customer': 'SOUTHWEST PLUMBING SUPPLY', 'revenue': 0.0}, {'customer': 'Feldman Brothers Electrical Supply Co.', 'revenue': 0.0}, {'customer': 'Southern Lights', 'revenue': 0.0}, {'customer': 'Wilson Lighting of Naples Inc : R. Wilson Lighting Company I', 'revenue': 0.0}, {'customer': 'Winsupply Elizabethtown : Winsupply dba Bowling Green WLC 14', 'revenue': 0.0}, {'customer': 'Lighting Emporium Inc', 'revenue': 0.0}, {'customer': "LOWE'S", 'revenue': 0.0}, {'customer': 'The Electric Connection ( TEC Electric)', 'revenue': 0.0}, {'customer': '2641426 Ont Inc dba Lighthouse Cabinetry : Lighthouse Cabine', 'revenue': 0.0}, {'customer': 'U.S.31 Supply Inc', 'revenue': 0.0}, {'customer': 'Haus Appeal dba Bliss Modern', 'revenue': -81.4}, {'customer': 'BELAMI ECommerce : BELAMI CANADA', 'revenue': -120.07}, {'customer': 'Lighting by Lavonne, LLC', 'revenue': -165.0}, {'customer': 'Lumenco Inc (CIMPEXCO)', 'revenue': -179.08}, {'customer': 'Rexel USA, Inc. : Rexel USA, Inc. dba Mayer Electric', 'revenue': -210.0}, {'customer': 'Multi-Luminaire Gatineau', 'revenue': -223.3}, {'customer': 'Illuminate Lighting', 'revenue': -324.5}, {'customer': 'Sunbelt / Louisiana : Sunbelt / Mississippi', 'revenue': -366.4}, {'customer': 'The Broadway Showroom dba Bliss Lighting', 'revenue': -423.0}, {'customer': 'Mahlanders, Inc', 'revenue': -488.64}, {'customer': 'The Salt Box Lighting Inc.', 'revenue': -544.5}, {'customer': 'The Focal Point SWLA LLC', 'revenue': -623.5}, {'customer': 'Lights Unlimited', 'revenue': -716.4}, {'customer': 'Hajoca dba The Plumbing Warehouse (Lafayette, LA)', 'revenue': -1265.5}, {'customer': 'The Lighting Shoppe Inc.', 'revenue': -1636.8}] | — |

### Q-ORG-NEWITEM_results.md

# Q-ORG-NEWITEM Results — Savoy House Lighting (shl, org_id=41)
- **Query**: Q-ORG-NEWITEM — New Item Adoption Gap Detection
- **Period**: LTM (2025-06-17 to 2026-06-17)
- **Row count**: 30
- **Run date**: 2026-06-17


| item_number | long_description | collection_code | customers_purchased | total_revenue | should_buy_customers |
| --- | --- | --- | --- | --- | --- |
| 28-FD-485-109 | Archer LED Fan D'Lier in Polished Nickel | ARCHE | 1 | 0 | — |
| 1-3606-5-89 | Bancroft 5-Light Chandelier in Matte Black | BANCR | 2 | 1,288.50 | — |
| 11-CD04RC-BK | Molly 1-Light Rechargeable Table Lamp in Black | CDUNREL | 0 | 0 | — |
| 11-CD04RC-LBL | Molly 1-Light Rechargeable Table Lamp in Light Blue | CDUNREL | 0 | 0 | — |
| 11-CD04RC-PK | Molly 1-Light Rechargeable Table Lamp in Pink | CDUNREL | 0 | 0 | — |
| 11-CD22RC | Conrad 1-Light Rechargeable Table Lamp | CDUNREL | 0 | 0 | — |
| 11-CD23RC-BK | Sally 1-Light Rechargeable Table Lamp in Black | CDUNREL | 0 | 0 | — |
| 11-CD23RC-BL | Sally 1-Light Rechargeable Table Lamp in Blue | CDUNREL | 0 | 0 | — |
| 11-CD24RC | Shelly 1-Light Rechargeable Table Lamp | CDUNREL | 0 | 0 | — |
| 11-CD25RC | Hazel 1-Light Rechargeable Table Lamp | CDUNREL | 0 | 0 | — |
| 11-CD26RC | Posey 1-Light Rechargeable Table Lamp | CDUNREL | 0 | 0 | — |
| 11-CD27 | Eleanor 1-Light Table Lamp | CDUNREL | 0 | 0 | — |
| 11-CD28 | Amelia 1-Light Table Lamp | CDUNREL | 0 | 0 | — |
| 11-CD29 | Penelope 1-Light Table Lamp | CDUNREL | 0 | 0 | — |
| 11-CD30 | Josephine 1-Light Table Lamp | CDUNREL | 0 | 0 | — |
| 11-CD31-BK | Albert 1-Light Table Lamp in Black | CDUNREL | 0 | 0 | — |
| 11-CD31-HB | Albert 1-Light Table Lamp in Honey Brown | CDUNREL | 0 | 0 | — |
| 11-CD32-BK | Max 1-Light Table Lamp in Black | CDUNREL | 0 | 0 | — |
| 11-CD32-HB | Max 1-Light Table Lamp in Honey Brown | CDUNREL | 0 | 0 | — |
| 11-CD33-HBBK | Oliver 1-Light Table Lamp in Honey Brown and Black | CDUNREL | 0 | 0 | — |
| 11-CD33-HBBR | Oliver 1-Light Table Lamp in Honey Brown and Brown | CDUNREL | 0 | 0 | — |
| 11-CD34-BL | Viola 1-Light Table Lamp in Blue | CDUNREL | 0 | 0 | — |
| 11-CD34-WH | Viola 1-Light Table Lamp in White | CDUNREL | 0 | 0 | — |
| 11-CD36 | Betty 1-Light Table Lamp | CDUNREL | 0 | 0 | — |
| 6-3364-4-11 | Coral 4-Light Semi-Flush in Chrome | CORAL | 2 | 383.76 | — |
| 1-3198-6-322 | Denison 6-Light Chandelier in Warm Brass by Dann Foley | DENIS | 1 | 359 | — |
| 9-3199-2-322 | Denison 2-Light Wall Sconce in Warm Brass by Dann Foley | DENIS | 2 | 387 | — |
| 7-EXT-105 | 9.5" Extension Rod in Bark | FIXTU | 1 | 21.12 | — |
| 7-EXT-220 | 12" Extension Rod in Riviera Brass | FIXTU | 1 | 0 | — |
| 7-EXT-26 | 9.5" Extension Rod in Champagne Mist | FIXTU | 0 | 0 | — |
