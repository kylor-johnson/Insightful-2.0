# Section 3 Context Bundle — Kalco Lighting / Allegri Crystal (kal)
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

# Q-07 Results — Kalco Lighting / Allegri Crystal (kal, org_id=146)
- **Query**: Q-07 — Catalog Completeness Score
- **Period**: LTM (2025-06-17 to 2026-06-17)
- **Row count**: 2
- **Run date**: 2026-06-17


| visibility | total_products | missing_images | missing_price | completeness_pct |
| --- | --- | --- | --- | --- |
| hidden | 265 | 14 | 0 | 94.70 |
| visible | 2,268 | 179 | 0 | 92.10 |

### Q-37_results.md

# Q-37 Results — Kalco Lighting / Allegri Crystal (kal, org_id=146)
- **Query**: Q-37 — Inventory × Sales Intelligence (OOS Top Sellers)
- **Period**: LTM (2025-06-17 to 2026-06-17)
- **Row count**: 20
- **Run date**: 2026-06-17


| item_code | category_code | collection_code | item_description | total_erp_invoiced | total_qty_sold | qty_available | qty_on_hand | qty_on_backorder | next_scheduled_receipt_date |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 519275WB | CAT1 | FLINT | Flint 5 Light Multi-Drop Pendant | $584,896 | 459 | 0 | 0 | 0 | 2026-06-12 |
| 515155OL | CAT1 | SAMAL | Samal 21 Inch Pendant | $124,925 | 252 | 0 | 0 | 0 | 2026-06-28 |
| 030257-038 | CAT1 | COL185 | Glacier 60 Inch LED Round Pendant | $90,966 | 24 | 0 | 0 | 0 | 2026-07-07 |
| 519221WB | CAT7 | FLINT | Flint 1 Light Led  Convertible Wall Sconce/Mini Pendant | $86,699 | 342 | 0 | 0 | 0 | 2026-06-12 |
| 505820OL | CAT12 | ROXY | Roxy 2 Light ADA Sconce | $63,294 | 563 | 0 | 0 | 0 | 2026-06-28 |
| 519276WB | CAT1 | COL429 | Flint 3 Light Full Canopy Pendant | $61,716 | 88 | 0 | 0 | 0 | 2026-06-12 |
| 520555OL | CAT1 | COL435 | Crescent 6 Light Pendant | $45,103 | 96 | 0 | 0 | 0 | 2026-06-28 |
| 509952WB | CAT1 | LAVO | Lavo 39 Inch Round LED Pendant | $43,930 | 47 | 0 | 0 | 0 | 2026-07-12 |
| 519277WB | CAT1 | COL429 | Flint 5 Light Full Canopy Pendant | $36,445 | 30 | 0 | 0 | 0 | 2026-06-12 |
| 041961-062-FR001 | CAT9 | TUBO | Tubo CCT LED Island Light | $35,784 | 38 | 0 | 0 | 0 | — |
| 523531TRB | CAT7 | COL448 | Gypsum Tubular LED Wall Sconce | $30,059 | 61 | 0 | 0 | 0 | 2026-07-12 |
| 030234-038 | CAT29 | COL185 | Glacier 38 Inch LED ADA Bath | $28,729 | 33 | 0 | 0 | 0 | 2026-07-07 |
| 525361MG | CAT9 | FLORA | Flora Island Light | $28,487 | 49 | 0 | 0 | 0 | 2026-06-28 |
| 512511WB | CAT5 | COL409 | Canterbury 10 Inch LED Mini Pendant | $23,664 | 36 | 0 | 0 | 0 | 2026-07-12 |
| 033970-044-FR001 | CAT2 | TAVO | Tavo 6 Light Chandelier | $19,529 | 20 | 0 | 0 | 0 | 2026-07-12 |
| 525321MG | CAT7 | FLORA | Flora Tall Wall Sconce | $18,945 | 121 | 0 | 0 | 0 | 2026-08-03 |
| 099021-063-FR001 | CAT7 | COL6 | Tappata 24" LED Outdoor Wall Sconce | $15,254 | 42 | 0 | 0 | 0 | 2026-07-12 |
| 040221-010-FR001 | CAT7 | COL456 | Piovere LED CCT Wall Sconce | $14,692 | 38 | 0 | 0 | 0 | — |
| 090321-052-FR001 | CAT7 | COL6 | Tenuta Esterno 20" Outdoor Wall Sconce | $14,337 | 25 | 0 | 0 | 0 | 2026-06-12 |
| 030256-010 | CAT1 | COL185 | Glacier 25 + 32 Inch 2 Tier LED Round Pendant | $14,025 | 5 | 0 | 0 | 0 | — |

### Q-38a_results.md

# Q-38a Results — Kalco Lighting / Allegri Crystal (kal, org_id=146)
- **Query**: Q-38a — Product Velocity Trend
- **Period**: LTM (2025-06-17 to 2026-06-17)
- **Row count**: 3792
- **Run date**: 2026-06-17


| item_code | item_description | category_code | collection_code | month | quantity_ordered | order_count |
| --- | --- | --- | --- | --- | --- | --- |
| /C | — | — | — | 2025-12-01 | 0 | 3 |
| /C | — | — | — | 2026-01-01 | 0 | 16 |
| /C | — | — | — | 2026-02-01 | 0 | 8 |
| /C | — | — | — | 2026-03-01 | 0 | 10 |
| /C | — | — | — | 2026-04-01 | 0 | 13 |
| /C | — | — | — | 2026-05-01 | 0 | 13 |
| /C | — | — | — | 2026-06-01 | 0 | 1 |
| 012121-010-FR001 | Floridia 1 Light Wall Bracket | CAT7 | COL154 | 2026-02-01 | 2 | 1 |
| 012121-010-FR001 | Floridia 1 Light Wall Bracket | CAT7 | COL154 | 2026-03-01 | 4 | 1 |
| 012121-045-FR001 | Floridia 1 Light Wall Bracket | CAT7 | COL154 | 2026-01-01 | 2 | 1 |
| 012121-045-FR001 | Floridia 1 Light Wall Bracket | CAT7 | COL154 | 2026-03-01 | 2 | 1 |
| 012121-045-FR001 | Floridia 1 Light Wall Bracket | CAT7 | COL154 | 2026-05-01 | 2 | 1 |
| 012121-045-FR001 | Floridia 1 Light Wall Bracket | CAT7 | COL154 | 2026-06-01 | 6 | 1 |
| 012122-010-FR001 | Floridia 2 Light Wall Bracket | CAT7 | COL154 | 2026-01-01 | 2 | 1 |
| 012122-045-FR001 | Floridia 2 Light Wall Bracket | CAT7 | COL154 | 2025-12-01 | 3 | 1 |
| 012122-045-FR001 | Floridia 2 Light Wall Bracket | CAT7 | COL154 | 2026-01-01 | 5 | 2 |
| 012122-045-FR001 | Floridia 2 Light Wall Bracket | CAT7 | COL154 | 2026-02-01 | 1 | 1 |
| 012122-045-FR001 | Floridia 2 Light Wall Bracket | CAT7 | COL154 | 2026-03-01 | 2 | 1 |
| 012122-045-FR001 | Floridia 2 Light Wall Bracket | CAT7 | COL154 | 2026-04-01 | 2 | 1 |
| 012170-010-FR001 | Floridia 5 Light Chandelier | CAT2 | COL154 | 2026-04-01 | 1 | 1 |
| 012170-045-FR001 | Floridia 5 Light Chandelier | CAT2 | COL154 | 2025-12-01 | 1 | 1 |
| 012170-045-FR001 | Floridia 5 Light Chandelier | CAT2 | COL154 | 2026-01-01 | 5 | 5 |
| 012170-045-FR001 | Floridia 5 Light Chandelier | CAT2 | COL154 | 2026-02-01 | 5 | 3 |
| 012170-045-FR001 | Floridia 5 Light Chandelier | CAT2 | COL154 | 2026-03-01 | 6 | 5 |
| 012170-045-FR001 | Floridia 5 Light Chandelier | CAT2 | COL154 | 2026-04-01 | 3 | 3 |
| 012170-045-FR001 | Floridia 5 Light Chandelier | CAT2 | COL154 | 2026-05-01 | 1 | 1 |
| 012170-045-FR001 | Floridia 5 Light Chandelier | CAT2 | COL154 | 2026-06-01 | 1 | 1 |
| 012171-010-FR001 | Floridia 6 Light Chandelier | CAT2 | COL154 | 2026-02-01 | 1 | 1 |
| 012171-045-FR001 | Floridia 6 Light Chandelier | CAT2 | COL154 | 2025-12-01 | 4 | 4 |
| 012171-045-FR001 | Floridia 6 Light Chandelier | CAT2 | COL154 | 2026-01-01 | 8 | 7 |
| 012171-045-FR001 | Floridia 6 Light Chandelier | CAT2 | COL154 | 2026-02-01 | 6 | 6 |
| 012171-045-FR001 | Floridia 6 Light Chandelier | CAT2 | COL154 | 2026-03-01 | 6 | 6 |
| 012171-045-FR001 | Floridia 6 Light Chandelier | CAT2 | COL154 | 2026-04-01 | 4 | 4 |
| 012171-045-FR001 | Floridia 6 Light Chandelier | CAT2 | COL154 | 2026-05-01 | 4 | 4 |
| 012171-045-FR001 | Floridia 6 Light Chandelier | CAT2 | COL154 | 2026-06-01 | 6 | 5 |
| 012172-010-FR001 | Floridia (6+3) Light 2 Tier Chandelier | CAT2 | COL154 | 2026-01-01 | 1 | 1 |
| 012172-010-FR001 | Floridia (6+3) Light 2 Tier Chandelier | CAT2 | COL154 | 2026-03-01 | 3 | 2 |
| 012172-045-FR001 | Floridia (6+3) Light 2 Tier Chandelier | CAT2 | COL154 | 2025-12-01 | 1 | 1 |
| 012172-045-FR001 | Floridia (6+3) Light 2 Tier Chandelier | CAT2 | COL154 | 2026-01-01 | 2 | 2 |
| 012172-045-FR001 | Floridia (6+3) Light 2 Tier Chandelier | CAT2 | COL154 | 2026-02-01 | 1 | 1 |
| 012172-045-FR001 | Floridia (6+3) Light 2 Tier Chandelier | CAT2 | COL154 | 2026-03-01 | 2 | 2 |
| 012172-045-FR001 | Floridia (6+3) Light 2 Tier Chandelier | CAT2 | COL154 | 2026-04-01 | 5 | 5 |
| 012172-045-FR001 | Floridia (6+3) Light 2 Tier Chandelier | CAT2 | COL154 | 2026-05-01 | 2 | 2 |
| 012173-010-FR001 | Floridia (10+5) Light 2 Tier Chandelier | CAT2 | COL154 | 2026-05-01 | 1 | 1 |
| 012173-045-FR001 | Floridia (10+5) Light 2 Tier Chandelier | CAT2 | COL154 | 2025-12-01 | 1 | 1 |
| 012173-045-FR001 | Floridia (10+5) Light 2 Tier Chandelier | CAT2 | COL154 | 2026-01-01 | 2 | 1 |
| 012173-045-FR001 | Floridia (10+5) Light 2 Tier Chandelier | CAT2 | COL154 | 2026-02-01 | 1 | 1 |
| 012173-045-FR001 | Floridia (10+5) Light 2 Tier Chandelier | CAT2 | COL154 | 2026-03-01 | 1 | 1 |
| 012173-045-FR001 | Floridia (10+5) Light 2 Tier Chandelier | CAT2 | COL154 | 2026-04-01 | 3 | 3 |
| 012173-045-FR001 | Floridia (10+5) Light 2 Tier Chandelier | CAT2 | COL154 | 2026-05-01 | 2 | 2 |
| 012173-045-FR001 | Floridia (10+5) Light 2 Tier Chandelier | CAT2 | COL154 | 2026-06-01 | 2 | 2 |
| 012174-045-FR001 | Floridia (12+6+3) Light 3 Tier Chandelier | CAT2 | COL154 | 2026-01-01 | 2 | 1 |
| 012174-045-FR001 | Floridia (12+6+3) Light 3 Tier Chandelier | CAT2 | COL154 | 2026-02-01 | 1 | 1 |
| 012174-045-FR001 | Floridia (12+6+3) Light 3 Tier Chandelier | CAT2 | COL154 | 2026-06-01 | 1 | 1 |
| 020243-010-FR001 | Betti 4 Light Flush Mount | CAT11 | BETTI | 2026-01-01 | 1 | 1 |
| 020243-010-FR001 | Betti 4 Light Flush Mount | CAT11 | BETTI | 2026-05-01 | 1 | 1 |
| 020243-010-FR001 | Betti 4 Light Flush Mount | CAT11 | BETTI | 2026-06-01 | 3 | 3 |
| 020244-010-FR001 | Betti 6 Light Flush Mount | CAT11 | BETTI | 2026-05-01 | 1 | 1 |
| 020244-010-FR001 | Betti 6 Light Flush Mount | CAT11 | BETTI | 2026-06-01 | 1 | 1 |
| 020246-010-FR001 | Betti 16 Light Flush Mount | CAT11 | BETTI | 2025-12-01 | 1 | 1 |
| 020246-010-FR001 | Betti 16 Light Flush Mount | CAT11 | BETTI | 2026-01-01 | 2 | 2 |
| 020246-010-FR001 | Betti 16 Light Flush Mount | CAT11 | BETTI | 2026-02-01 | 1 | 1 |
| 020246-010-FR001 | Betti 16 Light Flush Mount | CAT11 | BETTI | 2026-05-01 | 1 | 1 |
| 020270-010-FR001 | Betti 25 Inch Pendant | CAT1 | BETTI | 2026-02-01 | 1 | 1 |
| 020270-010-FR001 | Betti 25 Inch Pendant | CAT1 | BETTI | 2026-03-01 | 1 | 1 |
| 020270-010-FR001 | Betti 25 Inch Pendant | CAT1 | BETTI | 2026-04-01 | 1 | 1 |
| 020271-010-FR001 | Betti 36 Inch Pendant | CAT1 | BETTI | 2026-03-01 | 2 | 1 |
| 020272-010-FR001 | Betti 48 Inch Pendant | CAT1 | BETTI | 2026-04-01 | 1 | 1 |
| 020272-010-FR001 | Betti 48 Inch Pendant | CAT1 | BETTI | 2026-05-01 | 1 | 1 |
| 020370-010-FR001 | Capri 18 Inch Pendant | CAT14 | COL507 | 2026-06-01 | 1 | 1 |
| 020422-003-FR001 | Marseille 2 Light Wall Bracket | CAT7 | COL156 | 2026-02-01 | 2 | 1 |
| 020422-003-FR001 | Marseille 2 Light Wall Bracket | CAT7 | COL156 | 2026-03-01 | 10 | 1 |
| 020450-003-FR001 | Marseille 6 Arm Chandelier | CAT2 | COL156 | 2026-04-01 | 1 | 1 |
| 020451-003-FR001 | Marseille (10+5) Arm 2 Tier Chandelier | CAT2 | COL156 | 2026-02-01 | 2 | 2 |
| 020920-010-FR001 | Napoli 2 Light Wall Bracket | CAT14 | COL158 | 2026-01-01 | 3 | 1 |
| 020970-010-FR001 | Napoli 18 Inch Pendant | CAT1 | COL158 | 2026-05-01 | 1 | 1 |
| 020972-010-FR001 | Napoli 34 Inch Pendant | CAT1 | COL158 | 2025-12-01 | 1 | 1 |
| 020972-010-FR001 | Napoli 34 Inch Pendant | CAT1 | COL158 | 2026-02-01 | 1 | 1 |
| 020972-010-FR001 | Napoli 34 Inch Pendant | CAT1 | COL158 | 2026-04-01 | 1 | 1 |
| 020973-010-FR001 | Napoli 42 Inch Pendant | CAT1 | COL158 | 2026-03-01 | 1 | 1 |
| 020973-010-FR001 | Napoli 42 Inch Pendant | CAT1 | COL158 | 2026-06-01 | 1 | 1 |
| 021720-017-FR001 | Jolivet 1 Light Wall Bracket | CAT14 | COL160 | 2026-03-01 | 2 | 1 |
| 021720-032-FR001 | Jolivet 1 Light Wall Bracket | CAT14 | COL160 | 2026-05-01 | 2 | 1 |
| 021721-032-FR001 | Jolivet 2 Light Wall Bracket | CAT14 | COL160 | 2026-05-01 | 1 | 1 |
| 021773-032-FR001 | Jolivet 18 Light Chandelier | CAT2 | COL160 | 2026-03-01 | 1 | 1 |
| 023851-010-FR001 | Catalani 3 Light Flush Mount | CAT14 | COL513 | 2026-02-01 | 1 | 1 |
| 025720-010-FR001 | Julien Small Wall Sconce | CAT7 | COL169 | 2026-05-01 | 2 | 1 |
| 025720-018-FR001 | Julien Small Wall Sconce | CAT7 | COL169 | 2026-01-01 | 6 | 4 |
| 025720-018-FR001 | Julien Small Wall Sconce | CAT7 | COL169 | 2026-02-01 | 11 | 4 |
| 025720-018-FR001 | Julien Small Wall Sconce | CAT7 | COL169 | 2026-04-01 | 1 | 1 |
| 025720-018-FR001 | Julien Small Wall Sconce | CAT7 | COL169 | 2026-05-01 | 3 | 2 |
| 025720-018-FR001 | Julien Small Wall Sconce | CAT7 | COL169 | 2026-06-01 | 4 | 1 |
| 025721-010-FR001 | Julien Medium Wall Sconce | CAT7 | COL169 | 2025-12-01 | 1 | 1 |
| 025721-010-FR001 | Julien Medium Wall Sconce | CAT7 | COL169 | 2026-02-01 | 4 | 1 |
| 025721-010-FR001 | Julien Medium Wall Sconce | CAT7 | COL169 | 2026-04-01 | 2 | 1 |
| 025721-010-FR001 | Julien Medium Wall Sconce | CAT7 | COL169 | 2026-05-01 | 6 | 2 |
| 025721-018-FR001 | Julien Medium Wall Sconce | CAT7 | COL169 | 2025-12-01 | 11 | 5 |
| 025721-018-FR001 | Julien Medium Wall Sconce | CAT7 | COL169 | 2026-01-01 | 10 | 6 |
| 025721-018-FR001 | Julien Medium Wall Sconce | CAT7 | COL169 | 2026-02-01 | 10 | 3 |
| 025721-018-FR001 | Julien Medium Wall Sconce | CAT7 | COL169 | 2026-03-01 | 12 | 4 |
| 025721-018-FR001 | Julien Medium Wall Sconce | CAT7 | COL169 | 2026-04-01 | 9 | 5 |
| 025721-018-FR001 | Julien Medium Wall Sconce | CAT7 | COL169 | 2026-05-01 | 6 | 3 |
| 025721-018-FR001 | Julien Medium Wall Sconce | CAT7 | COL169 | 2026-06-01 | 10 | 2 |
| 025740-010-FR001 | Julien 2 Light Flush Mount | CAT11 | COL169 | 2026-02-01 | 2 | 1 |
| 025740-010-FR001 | Julien 2 Light Flush Mount | CAT11 | COL169 | 2026-06-01 | 1 | 1 |
| 025740-018-FR001 | Julien 2 Light Flush Mount | CAT11 | COL169 | 2026-01-01 | 5 | 1 |
| 025740-018-FR001 | Julien 2 Light Flush Mount | CAT11 | COL169 | 2026-05-01 | 2 | 2 |
| 025741-010-FR001 | Julien 4 Light Flush Mount | CAT11 | COL169 | 2026-01-01 | 4 | 2 |
| 025741-010-FR001 | Julien 4 Light Flush Mount | CAT11 | COL169 | 2026-02-01 | 8 | 4 |
| 025741-010-FR001 | Julien 4 Light Flush Mount | CAT11 | COL169 | 2026-03-01 | 7 | 7 |
| 025741-010-FR001 | Julien 4 Light Flush Mount | CAT11 | COL169 | 2026-04-01 | 1 | 1 |
| 025741-010-FR001 | Julien 4 Light Flush Mount | CAT11 | COL169 | 2026-05-01 | 5 | 5 |
| 025741-010-FR001 | Julien 4 Light Flush Mount | CAT11 | COL169 | 2026-06-01 | 4 | 3 |
| 025741-018-FR001 | Julien 4 Light Flush Mount | CAT11 | COL169 | 2026-02-01 | 2 | 2 |
| 025741-018-FR001 | Julien 4 Light Flush Mount | CAT11 | COL169 | 2026-03-01 | 1 | 1 |
| 025741-018-FR001 | Julien 4 Light Flush Mount | CAT11 | COL169 | 2026-04-01 | 5 | 4 |
| 025741-018-FR001 | Julien 4 Light Flush Mount | CAT11 | COL169 | 2026-06-01 | 1 | 1 |
| 025742-010-FR001 | Julien 22 Inch Flush Mount | CAT11 | COL169 | 2026-02-01 | 1 | 1 |
| 025742-010-FR001 | Julien 22 Inch Flush Mount | CAT11 | COL169 | 2026-03-01 | 1 | 1 |
| 025742-010-FR001 | Julien 22 Inch Flush Mount | CAT11 | COL169 | 2026-04-01 | 2 | 1 |
| 025742-010-FR001 | Julien 22 Inch Flush Mount | CAT11 | COL169 | 2026-05-01 | 2 | 2 |
| 025742-018-FR001 | Julien 22 Inch Flush Mount | CAT11 | COL169 | 2026-01-01 | 1 | 1 |
| 025742-018-FR001 | Julien 22 Inch Flush Mount | CAT11 | COL169 | 2026-02-01 | 2 | 2 |
| 025742-018-FR001 | Julien 22 Inch Flush Mount | CAT11 | COL169 | 2026-03-01 | 2 | 2 |
| 025742-018-FR001 | Julien 22 Inch Flush Mount | CAT11 | COL169 | 2026-04-01 | 1 | 1 |
| 025742-018-FR001 | Julien 22 Inch Flush Mount | CAT11 | COL169 | 2026-05-01 | 1 | 1 |
| 025742-018-FR001 | Julien 22 Inch Flush Mount | CAT11 | COL169 | 2026-06-01 | 1 | 1 |
| 025941-031-FR001 | Lemire 4 Light Flush Mount | CAT11 | COL170 | 2026-03-01 | 2 | 1 |
| 025941-031-FR001 | Lemire 4 Light Flush Mount | CAT11 | COL170 | 2026-06-01 | 1 | 1 |
| 026220-010-FR001 | Vanita 24 Inch Bath Light | CAT7 | COL171 | 2026-02-01 | 2 | 2 |
| 026220-010-FR001 | Vanita 24 Inch Bath Light | CAT7 | COL171 | 2026-03-01 | 3 | 2 |
| 026220-010-FR001 | Vanita 24 Inch Bath Light | CAT7 | COL171 | 2026-06-01 | 1 | 1 |
| 026221-010-FR001 | Vanita 34 Inch Bath Light | CAT14 | COL171 | 2026-02-01 | 1 | 1 |
| 026221-010-FR001 | Vanita 34 Inch Bath Light | CAT14 | COL171 | 2026-04-01 | 1 | 1 |
| 026221-018-FR001 | Vanita 34 Inch Bath Light | CAT7 | COL171 | 2026-01-01 | 2 | 1 |
| 026221-018-FR001 | Vanita 34 Inch Bath Light | CAT7 | COL171 | 2026-02-01 | 2 | 1 |
| 026221-018-FR001 | Vanita 34 Inch Bath Light | CAT7 | COL171 | 2026-03-01 | 2 | 2 |
| 026221-018-FR001 | Vanita 34 Inch Bath Light | CAT7 | COL171 | 2026-04-01 | 1 | 1 |
| 026222-010-FR001 | Vanita 46 Inch Bath Light | CAT14 | COL171 | 2026-02-01 | 1 | 1 |
| 026222-010-FR001 | Vanita 46 Inch Bath Light | CAT14 | COL171 | 2026-03-01 | 4 | 3 |
| 026222-010-FR001 | Vanita 46 Inch Bath Light | CAT14 | COL171 | 2026-04-01 | 2 | 1 |
| 026222-018-FR001 | Vanita 46 Inch Bath Light | CAT14 | COL171 | 2026-01-01 | 2 | 1 |
| 026222-018-FR001 | Vanita 46 Inch Bath Light | CAT14 | COL171 | 2026-02-01 | 1 | 1 |
| 026222-018-FR001 | Vanita 46 Inch Bath Light | CAT14 | COL171 | 2026-04-01 | 2 | 1 |
| 026222-018-FR001 | Vanita 46 Inch Bath Light | CAT14 | COL171 | 2026-05-01 | 1 | 1 |
| 026351-010-FR000 | Gehry 18 Inch Pendant | CAT1 | GEHRY | 2026-01-01 | 1 | 1 |
| 026353-010-FR000 | Gehry 39 Inch Pendant | CAT1 | GEHRY | 2026-03-01 | 1 | 1 |
| 026353-010-FR000 | Gehry 39 Inch Pendant | CAT1 | GEHRY | 2026-04-01 | 1 | 1 |
| 026940-010-FR001 | Chauvet 10 Inch Flush Mount | CAT11 | COL172 | 2026-01-01 | 2 | 2 |
| 026940-010-FR001 | Chauvet 10 Inch Flush Mount | CAT11 | COL172 | 2026-03-01 | 1 | 1 |
| 026940-010-FR001 | Chauvet 10 Inch Flush Mount | CAT11 | COL172 | 2026-05-01 | 1 | 1 |
| 026941-010-FR001 | Chauvet 13 Inch Flush Mount | CAT11 | COL172 | 2026-03-01 | 1 | 1 |
| 026941-010-FR001 | Chauvet 13 Inch Flush Mount | CAT11 | COL172 | 2026-04-01 | 1 | 1 |
| 026942-010-FR001 | Chauvet 16 Inch Flush Mount | CAT11 | COL172 | 2026-05-01 | 1 | 1 |
| 027320-010-FR001 | Cascata 2 Light Wall Bracket | CAT14 | COL173 | 2026-03-01 | 1 | 1 |
| 027340-010-FR001 | Cascata 18 Inch Flush Mount | CAT11 | COL173 | 2026-01-01 | 1 | 1 |
| 027340-010-FR001 | Cascata 18 Inch Flush Mount | CAT11 | COL173 | 2026-02-01 | 1 | 1 |
| 027340-010-FR001 | Cascata 18 Inch Flush Mount | CAT11 | COL173 | 2026-04-01 | 1 | 1 |
| 027351-010-FR001 | Cascata 24 Inch Convertible Pendant - Flush Mount | CAT1 | COL173 | 2026-02-01 | 1 | 1 |
| 027470-047-FR001 | Elise 6 Light Chandelier | CAT14 | COL526 | 2026-04-01 | 1 | 1 |
| 027471-047-FR001 | Elise 8 Light Chandelier | CAT14 | COL526 | 2026-03-01 | 1 | 1 |
| 027471-047-FR001 | Elise 8 Light Chandelier | CAT14 | COL526 | 2026-04-01 | 1 | 1 |
| 027471-047-FR001 | Elise 8 Light Chandelier | CAT14 | COL526 | 2026-05-01 | 2 | 2 |
| 027473-047-FR001 | Elise (10+5) Light 2 Tier Chan | CAT14 | COL526 | 2026-05-01 | 1 | 1 |
| 027620-010-FR001 | Vermeer 6 Light Wall Bracket | CAT7 | COL174 | 2026-02-01 | 1 | 1 |
| 027621-010-FR001 | Vermeer 30 Inch Bath Light | CAT3 | COL174 | 2026-01-01 | 2 | 1 |
| 027621-038-FR001 | Vermeer 30 Inch Bath Light | CAT3 | COL174 | 2026-02-01 | 1 | 1 |
| 027621-038-FR001 | Vermeer 30 Inch Bath Light | CAT3 | COL174 | 2026-03-01 | 1 | 1 |
| 027621-038-FR001 | Vermeer 30 Inch Bath Light | CAT3 | COL174 | 2026-05-01 | 2 | 1 |
| 027622-010-FR001 | Vermeer 38 Inch Bath Light | CAT3 | COL174 | 2026-03-01 | 2 | 1 |
| 027622-038-FR001 | Vermeer 38 Inch Bath Light | CAT3 | COL174 | 2026-05-01 | 2 | 2 |
| 027920-038-FR001 | Impero 2 Light Wall Sconce | CAT7 | COL176 | 2026-04-01 | 4 | 1 |
| 028095-044-FR001 | Apollo Floor Lamp | CAT8 | COL206 | 2026-01-01 | 2 | 2 |
| 028095-044-FR001 | Apollo Floor Lamp | CAT8 | COL206 | 2026-02-01 | 1 | 1 |
| 028095-044-FR001 | Apollo Floor Lamp | CAT8 | COL206 | 2026-03-01 | 2 | 2 |
| 028195-010-FR001 | Catena Floor Lamp | CAT8 | COL203 | 2026-02-01 | 1 | 1 |
| 028195-010-FR001 | Catena Floor Lamp | CAT8 | COL203 | 2026-06-01 | 1 | 1 |
| 028210-010-FR001 | Tenuta 10 Inch Convertible Mini Pendant - Flush Mount | CAT5 | COL177 | 2026-02-01 | 7 | 2 |
| 028210-010-FR001 | Tenuta 10 Inch Convertible Mini Pendant - Flush Mount | CAT5 | COL177 | 2026-04-01 | 2 | 1 |
| 028251-010-FR001 | Tenuta 24 Inch Convertible Pendant - Flush Mount | CAT1 | COL177 | 2026-02-01 | 2 | 1 |
| 028254-010-FR001 | Tenuta 36 Inch Island Light | CAT9 | COL177 | 2026-01-01 | 1 | 1 |
| 028254-010-FR001 | Tenuta 36 Inch Island Light | CAT9 | COL177 | 2026-02-01 | 1 | 1 |
| 028256-010-FR001 | Tenuta 24 Inch Convertible Pendant | CAT1 | COL177 | 2025-12-01 | 2 | 1 |
| 028256-010-FR001 | Tenuta 24 Inch Convertible Pendant | CAT1 | COL177 | 2026-01-01 | 1 | 1 |
| 028256-010-FR001 | Tenuta 24 Inch Convertible Pendant | CAT1 | COL177 | 2026-02-01 | 1 | 1 |
| 028257-010-FR001 | Tenuta 32 Inch Convertible Pendant | CAT1 | COL177 | 2026-02-01 | 3 | 1 |
| 028258-010-FR001 | Tenuta 36 Inch Convertible Pendant | CAT1 | COL177 | 2026-01-01 | 1 | 1 |
| 028258-010-FR001 | Tenuta 36 Inch Convertible Pendant | CAT1 | COL177 | 2026-02-01 | 1 | 1 |
| 028258-010-FR001 | Tenuta 36 Inch Convertible Pendant | CAT1 | COL177 | 2026-03-01 | 1 | 1 |
| 028258-010-FR001 | Tenuta 36 Inch Convertible Pendant | CAT1 | COL177 | 2026-05-01 | 1 | 1 |
| 028259-010-FR001 | Tenuta 36 Inch Oval Convertible Pendant | CAT9 | COL177 | 2025-12-01 | 1 | 1 |
| 028259-010-FR001 | Tenuta 36 Inch Oval Convertible Pendant | CAT9 | COL177 | 2026-03-01 | 1 | 1 |
| 028391-010-FR001 | Lina Buffet Lamp | CAT24 | LINA | 2026-05-01 | 1 | 1 |
| 028395-010-FR001 | Lina 68" Floor Lamp | CAT8 | LINA | 2026-02-01 | 2 | 2 |
| 028395-010-FR001 | Lina 68" Floor Lamp | CAT8 | LINA | 2026-05-01 | 1 | 1 |
| 028495-010-FR001 | Cerchio Floor Lamp | CAT8 | COL67 | 2026-04-01 | 1 | 1 |
| 028540-017-FR001 | Orecchini 13 Inch Flush Mount | CAT11 | COL178 | 2026-01-01 | 1 | 1 |
| 028540-017-FR001 | Orecchini 13 Inch Flush Mount | CAT11 | COL178 | 2026-02-01 | 1 | 1 |
| 028540-017-FR001 | Orecchini 13 Inch Flush Mount | CAT11 | COL178 | 2026-04-01 | 1 | 1 |
| 028551-017-FR001 | Orecchini 22 Inch Pendant | CAT14 | COL178 | 2026-06-01 | 1 | 1 |
| 028720-014-FR001 | Prive 4 Light Wall Bracket (Ve | CAT14 | PRIVE | 2026-04-01 | 2 | 1 |
| 028751-017-FR001 | Prive Small Foyer | CAT1 | PRIVE | 2026-01-01 | 2 | 1 |
| 028751-017-FR001 | Prive Small Foyer | CAT1 | PRIVE | 2026-06-01 | 3 | 1 |
| 028752-53-54-HNGSTR | — | — | — | 2026-01-01 | 3 | 2 |
| 028753-017-FR001 | Prive 26 Inch Pendant | CAT1 | PRIVE | 2026-04-01 | 1 | 1 |
| 028753-017-FR001 | Prive 26 Inch Pendant | CAT1 | PRIVE | 2026-05-01 | 1 | 1 |
| 028753-017-FR001 | Prive 26 Inch Pendant | CAT1 | PRIVE | 2026-06-01 | 1 | 1 |
| 028950-010-FR001 | Dolo 1 Light Mini Pendant | CAT14 | COL529 | 2026-04-01 | 3 | 1 |
| 029052-010-FR001 | Voltare 32 Inch Pendant | CAT14 | COL530 | 2026-01-01 | 1 | 1 |
| 029440-010-FR001 | Cesano 18 Inch Semi Flush Mount | CAT6 | COL181 | 2026-01-01 | 3 | 3 |
| 029440-010-FR001 | Cesano 18 Inch Semi Flush Mount | CAT6 | COL181 | 2026-05-01 | 1 | 1 |
| 029441-010-FR001 | Cesano 24 Inch Semi Flush Mount | CAT6 | COL181 | 2025-12-01 | 1 | 1 |
| 029441-010-FR001 | Cesano 24 Inch Semi Flush Mount | CAT6 | COL181 | 2026-01-01 | 2 | 2 |
| 029441-010-FR001 | Cesano 24 Inch Semi Flush Mount | CAT6 | COL181 | 2026-03-01 | 1 | 1 |
| 029441-010-FR001 | Cesano 24 Inch Semi Flush Mount | CAT6 | COL181 | 2026-04-01 | 2 | 2 |
| 029442-010-FR001 | Cesano 32 Inch Semi Flush Mount | CAT6 | COL181 | 2026-01-01 | 1 | 1 |
| 029442-010-FR001 | Cesano 32 Inch Semi Flush Mount | CAT6 | COL181 | 2026-03-01 | 1 | 1 |
| 029850-038-FR001 | Espirali 20 Inch Convertible Pendant - Semi Flush Mount | CAT1 | COL184 | 2026-01-01 | 5 | 1 |
| 029851-038-FR001 | Espirali 27 Inch Pendant | CAT1 | COL184 | 2026-01-01 | 1 | 1 |
| 029851-038-FR001 | Espirali 27 Inch Pendant | CAT1 | COL184 | 2026-03-01 | 1 | 1 |
| 029851-038-FR001 | Espirali 27 Inch Pendant | CAT1 | COL184 | 2026-05-01 | 1 | 1 |
| 029851-038-FR001 | Espirali 27 Inch Pendant | CAT1 | COL184 | 2026-06-01 | 1 | 1 |
| 029852-038-FR001 | Espirali Large Foyer | CAT4 | COL184 | 2026-01-01 | 1 | 1 |
| 029852-038-FR001 | Espirali Large Foyer | CAT4 | COL184 | 2026-02-01 | 3 | 3 |
| 029852-038-FR001 | Espirali Large Foyer | CAT4 | COL184 | 2026-03-01 | 4 | 2 |
| 029953-042 | Lucia 32 Inch Pendant | CAT14 | COL535 | 2026-05-01 | 1 | 1 |
| 030210-010 | Glacier 10 Inch LED Mini Pendant | CAT5 | COL185 | 2026-02-01 | 2 | 1 |
| 030210-010 | Glacier 10 Inch LED Mini Pendant | CAT5 | COL185 | 2026-03-01 | 3 | 1 |
| 030210-010 | Glacier 10 Inch LED Mini Pendant | CAT5 | COL185 | 2026-05-01 | 1 | 1 |
| 030210-038 | Glacier 10 Inch LED Mini Pendant | CAT5 | COL185 | 2025-12-01 | 3 | 2 |
| 030210-038 | Glacier 10 Inch LED Mini Pendant | CAT5 | COL185 | 2026-01-01 | 7 | 5 |
| 030210-038 | Glacier 10 Inch LED Mini Pendant | CAT5 | COL185 | 2026-02-01 | 2 | 2 |
| 030210-038 | Glacier 10 Inch LED Mini Pendant | CAT5 | COL185 | 2026-03-01 | 7 | 4 |
| 030210-038 | Glacier 10 Inch LED Mini Pendant | CAT5 | COL185 | 2026-04-01 | 6 | 4 |
| 030210-038 | Glacier 10 Inch LED Mini Pendant | CAT5 | COL185 | 2026-05-01 | 1 | 1 |
| 030210-038 | Glacier 10 Inch LED Mini Pendant | CAT5 | COL185 | 2026-06-01 | 2 | 1 |
| 030210-184 | Glacier 10-in (26-watt) LED Black Nickel Chandelier | CAT2 | COL185 | 2026-02-01 | 1 | 1 |
| 030220-010 | Glacier LED ADA Wall Sconce | CAT7 | COL185 | 2025-12-01 | 2 | 1 |
| 030220-010 | Glacier LED ADA Wall Sconce | CAT7 | COL185 | 2026-01-01 | 3 | 1 |
| 030220-010 | Glacier LED ADA Wall Sconce | CAT7 | COL185 | 2026-06-01 | 1 | 1 |
| 030220-038 | Glacier LED ADA Wall Sconce | CAT12 | COL185 | 2025-12-01 | 4 | 1 |
| 030220-038 | Glacier LED ADA Wall Sconce | CAT12 | COL185 | 2026-02-01 | 5 | 3 |
| 030220-038 | Glacier LED ADA Wall Sconce | CAT12 | COL185 | 2026-06-01 | 1 | 1 |
| 030220-052 | Glacier LED ADA Wall Sconce | CAT7 | COL185 | 2026-03-01 | 6 | 1 |
| 030220-184 | Glacier 12-in (8-watt) LED Black Nickel Wall Sconce | CAT7 | COL185 | 2026-02-01 | 2 | 2 |
| 030220-184 | Glacier 12-in (8-watt) LED Black Nickel Wall Sconce | CAT7 | COL185 | 2026-03-01 | 1 | 1 |
| 030220-184 | Glacier 12-in (8-watt) LED Black Nickel Wall Sconce | CAT7 | COL185 | 2026-05-01 | 1 | 1 |
| 030230-010 | Glacier 12 Inch LED ADA Bath | CAT3 | COL185 | 2026-03-01 | 2 | 1 |
| 030230-038 | Glacier 12 Inch LED ADA Bath | CAT29 | COL185 | 2026-02-01 | 2 | 2 |
| 030231-010 | Glacier 18 Inch LED ADA Bath | CAT3 | COL185 | 2026-01-01 | 1 | 1 |
| 030231-010 | Glacier 18 Inch LED ADA Bath | CAT3 | COL185 | 2026-03-01 | 2 | 1 |
| 030231-052 | Glacier 18" LED ADA Bath Bar | CAT3 | COL185 | 2026-03-01 | 1 | 1 |
| 030232-010 | Glacier 24 Inch LED ADA Bath | CAT3 | COL185 | 2025-12-01 | 1 | 1 |
| 030232-010 | Glacier 24 Inch LED ADA Bath | CAT3 | COL185 | 2026-01-01 | 1 | 1 |
| 030232-010 | Glacier 24 Inch LED ADA Bath | CAT3 | COL185 | 2026-02-01 | 1 | 1 |
| 030232-010 | Glacier 24 Inch LED ADA Bath | CAT3 | COL185 | 2026-03-01 | 6 | 3 |
| 030232-010 | Glacier 24 Inch LED ADA Bath | CAT3 | COL185 | 2026-05-01 | 1 | 1 |
| 030232-010 | Glacier 24 Inch LED ADA Bath | CAT3 | COL185 | 2026-06-01 | 1 | 1 |
| 030232-038 | Glacier 24 Inch LED ADA Bath | CAT29 | COL185 | 2026-01-01 | 4 | 4 |
| 030232-038 | Glacier 24 Inch LED ADA Bath | CAT29 | COL185 | 2026-02-01 | 3 | 2 |
| 030232-038 | Glacier 24 Inch LED ADA Bath | CAT29 | COL185 | 2026-03-01 | 1 | 1 |
| 030232-038 | Glacier 24 Inch LED ADA Bath | CAT29 | COL185 | 2026-04-01 | 2 | 2 |
| 030232-038 | Glacier 24 Inch LED ADA Bath | CAT29 | COL185 | 2026-06-01 | 2 | 2 |
| 030232-052 | Glacier 24" LED ADA Bath Bar | CAT3 | COL185 | 2025-12-01 | 1 | 1 |
| 030232-052 | Glacier 24" LED ADA Bath Bar | CAT3 | COL185 | 2026-02-01 | 1 | 1 |
| 030233-010 | Glacier 32 Inch LED ADA Bath | CAT3 | COL185 | 2026-01-01 | 1 | 1 |
| 030233-010 | Glacier 32 Inch LED ADA Bath | CAT3 | COL185 | 2026-02-01 | 1 | 1 |
| 030233-010 | Glacier 32 Inch LED ADA Bath | CAT3 | COL185 | 2026-03-01 | 1 | 1 |
| 030233-038 | Glacier 32 Inch LED ADA Bath | CAT29 | COL185 | 2026-01-01 | 1 | 1 |
| 030233-038 | Glacier 32 Inch LED ADA Bath | CAT29 | COL185 | 2026-02-01 | 3 | 2 |
| 030233-038 | Glacier 32 Inch LED ADA Bath | CAT29 | COL185 | 2026-04-01 | 1 | 1 |
| 030233-052 | Glacier 32" LED ADA Bath Bar | CAT3 | COL185 | 2025-12-01 | 1 | 1 |
| 030233-052 | Glacier 32" LED ADA Bath Bar | CAT3 | COL185 | 2026-02-01 | 2 | 1 |
| 030233-052 | Glacier 32" LED ADA Bath Bar | CAT3 | COL185 | 2026-05-01 | 2 | 1 |
| 030234-010 | Glacier 38 Inch LED ADA Bath | CAT3 | COL185 | 2026-03-01 | 1 | 1 |
| 030234-038 | Glacier 38 Inch LED ADA Bath | CAT29 | COL185 | 2026-01-01 | 1 | 1 |
| 030234-038 | Glacier 38 Inch LED ADA Bath | CAT29 | COL185 | 2026-02-01 | 4 | 3 |
| 030234-038 | Glacier 38 Inch LED ADA Bath | CAT29 | COL185 | 2026-03-01 | 4 | 3 |
| 030234-038 | Glacier 38 Inch LED ADA Bath | CAT29 | COL185 | 2026-06-01 | 1 | 1 |
| 030234-052 | Glacier 38" LED ADA Bath Bar | CAT3 | COL185 | 2026-04-01 | 1 | 1 |
| 030250-010 | Glacier 42 Inch LED Wave Island | CAT9 | COL185 | 2026-02-01 | 1 | 1 |
| 030250-010 | Glacier 42 Inch LED Wave Island | CAT9 | COL185 | 2026-04-01 | 2 | 2 |
| 030250-038 | Glacier 42 Inch LED Wave Island | CAT9 | COL185 | 2025-12-01 | 2 | 2 |
| 030250-038 | Glacier 42 Inch LED Wave Island | CAT9 | COL185 | 2026-01-01 | 3 | 3 |
| 030250-038 | Glacier 42 Inch LED Wave Island | CAT9 | COL185 | 2026-02-01 | 1 | 1 |
| 030250-038 | Glacier 42 Inch LED Wave Island | CAT9 | COL185 | 2026-05-01 | 1 | 1 |
| 030250-038 | Glacier 42 Inch LED Wave Island | CAT9 | COL185 | 2026-06-01 | 3 | 3 |
| 030250-184 | Glacier 42-in (40-watt) LED Black Nickel Wave Linear Chandelier | CAT25 | COL185 | 2026-01-01 | 1 | 1 |
| 030252-010 | Glacier 36 Inch LED Rectangular Island | CAT9 | COL185 | 2026-04-01 | 1 | 1 |
| 030252-010 | Glacier 36 Inch LED Rectangular Island | CAT9 | COL185 | 2026-06-01 | 1 | 1 |
| 030252-038 | Glacier 36 Inch LED Rectangular Island | CAT9 | COL185 | 2026-06-01 | 1 | 1 |
| 030252-052 | Glacier 36" Rectangular LED Pendant | CAT9 | COL185 | 2026-03-01 | 1 | 1 |
| 030253-010 | Glacier 20 Inch LED Round Pendant | CAT1 | COL185 | 2025-12-01 | 1 | 1 |
| 030253-010 | Glacier 20 Inch LED Round Pendant | CAT1 | COL185 | 2026-06-01 | 1 | 1 |
| 030253-038 | Glacier 20 Inch LED Round Pendant | CAT1 | COL185 | 2026-02-01 | 1 | 1 |
| 030253-038 | Glacier 20 Inch LED Round Pendant | CAT1 | COL185 | 2026-03-01 | 1 | 1 |
| 030253-038 | Glacier 20 Inch LED Round Pendant | CAT1 | COL185 | 2026-04-01 | 2 | 2 |
| 030253-038 | Glacier 20 Inch LED Round Pendant | CAT1 | COL185 | 2026-06-01 | 1 | 1 |
| 030253-184 | Glacier 20-in (58-watt) LED Black Nickel Chandelier | CAT2 | COL185 | 2026-01-01 | 1 | 1 |
| 030253-184 | Glacier 20-in (58-watt) LED Black Nickel Chandelier | CAT2 | COL185 | 2026-02-01 | 1 | 1 |
| 030253-184 | Glacier 20-in (58-watt) LED Black Nickel Chandelier | CAT2 | COL185 | 2026-03-01 | 1 | 1 |
| 030254-010 | Glacier 25 Inch LED Round Pendant | CAT1 | COL185 | 2026-02-01 | 3 | 2 |
| 030254-010 | Glacier 25 Inch LED Round Pendant | CAT1 | COL185 | 2026-03-01 | 3 | 3 |
| 030254-010 | Glacier 25 Inch LED Round Pendant | CAT1 | COL185 | 2026-04-01 | 1 | 1 |
| 030254-010 | Glacier 25 Inch LED Round Pendant | CAT1 | COL185 | 2026-05-01 | 1 | 1 |
| 030254-010 | Glacier 25 Inch LED Round Pendant | CAT1 | COL185 | 2026-06-01 | 1 | 1 |
| 030254-038 | Glacier 25 Inch LED Round Pendant | CAT1 | COL185 | 2026-01-01 | 1 | 1 |
| 030254-038 | Glacier 25 Inch LED Round Pendant | CAT1 | COL185 | 2026-02-01 | 4 | 4 |
| 030254-038 | Glacier 25 Inch LED Round Pendant | CAT1 | COL185 | 2026-03-01 | 2 | 2 |
| 030254-052 | Glacier 25" LED Pendant | CAT1 | COL185 | 2025-12-01 | 1 | 1 |
| 030254-052 | Glacier 25" LED Pendant | CAT1 | COL185 | 2026-04-01 | 1 | 1 |
| 030254-052 | Glacier 25" LED Pendant | CAT1 | COL185 | 2026-05-01 | 1 | 1 |
| 030255-010 | Glacier 32 Inch Round LED Pendant | CAT1 | COL185 | 2026-01-01 | 2 | 2 |
| 030255-010 | Glacier 32 Inch Round LED Pendant | CAT1 | COL185 | 2026-03-01 | 1 | 1 |
| 030255-010 | Glacier 32 Inch Round LED Pendant | CAT1 | COL185 | 2026-04-01 | 2 | 2 |
| 030255-010 | Glacier 32 Inch Round LED Pendant | CAT1 | COL185 | 2026-06-01 | 1 | 1 |
| 030255-038 | Glacier 32 Inch Round LED Pendant | CAT1 | COL185 | 2025-12-01 | 1 | 1 |
| 030255-038 | Glacier 32 Inch Round LED Pendant | CAT1 | COL185 | 2026-01-01 | 1 | 1 |
| 030255-038 | Glacier 32 Inch Round LED Pendant | CAT1 | COL185 | 2026-02-01 | 3 | 1 |
| 030255-038 | Glacier 32 Inch Round LED Pendant | CAT1 | COL185 | 2026-03-01 | 1 | 1 |
| 030255-038 | Glacier 32 Inch Round LED Pendant | CAT1 | COL185 | 2026-04-01 | 4 | 4 |
| 030255-038 | Glacier 32 Inch Round LED Pendant | CAT1 | COL185 | 2026-06-01 | 3 | 3 |
| 030255-184 | Glacier 32-in (94-watt) LED Black Nickel Chandelier | CAT2 | COL185 | 2026-02-01 | 2 | 1 |
| 030255-184 | Glacier 32-in (94-watt) LED Black Nickel Chandelier | CAT2 | COL185 | 2026-03-01 | 1 | 1 |
| 030256-010 | Glacier 25 + 32 Inch 2 Tier LED Round Pendant | CAT1 | COL185 | 2026-03-01 | 1 | 1 |
| 030256-010 | Glacier 25 + 32 Inch 2 Tier LED Round Pendant | CAT1 | COL185 | 2026-05-01 | 1 | 1 |
| 030256-038 | Glacier 25 + 32 Inch 2 Tier LED Round Pendant | CAT1 | COL185 | 2026-03-01 | 1 | 1 |
| 030256-038 | Glacier 25 + 32 Inch 2 Tier LED Round Pendant | CAT1 | COL185 | 2026-06-01 | 1 | 1 |
| 030256-052 | Glacier 2 Tier LED Pendant | CAT1 | COL185 | 2026-05-01 | 1 | 1 |
| 030257-010 | Glacier 60 Inch LED Round Pendant | CAT1 | COL185 | 2026-05-01 | 1 | 1 |
| 030257-038 | Glacier 60 Inch LED Round Pendant | CAT1 | COL185 | 2026-01-01 | 1 | 1 |
| 030257-038 | Glacier 60 Inch LED Round Pendant | CAT1 | COL185 | 2026-02-01 | 4 | 4 |
| 030257-038 | Glacier 60 Inch LED Round Pendant | CAT1 | COL185 | 2026-06-01 | 4 | 1 |
| 030257-052 | Glacier 60" LED Pendant | CAT1 | COL185 | 2026-06-01 | 1 | 1 |
| 030258-010 | Glacier 60 Inch LED Wave Island | CAT9 | COL185 | 2026-01-01 | 3 | 2 |
| 030258-010 | Glacier 60 Inch LED Wave Island | CAT9 | COL185 | 2026-02-01 | 1 | 1 |
| 030258-010 | Glacier 60 Inch LED Wave Island | CAT9 | COL185 | 2026-03-01 | 1 | 1 |
| 030258-010 | Glacier 60 Inch LED Wave Island | CAT9 | COL185 | 2026-04-01 | 2 | 2 |
| 030258-010 | Glacier 60 Inch LED Wave Island | CAT9 | COL185 | 2026-06-01 | 2 | 2 |
| 030258-038 | Glacier 60 Inch LED Wave Island | CAT9 | COL185 | 2026-01-01 | 1 | 1 |
| 030258-038 | Glacier 60 Inch LED Wave Island | CAT9 | COL185 | 2026-02-01 | 3 | 3 |
| 030258-038 | Glacier 60 Inch LED Wave Island | CAT9 | COL185 | 2026-03-01 | 1 | 1 |
| 030258-038 | Glacier 60 Inch LED Wave Island | CAT9 | COL185 | 2026-04-01 | 1 | 1 |
| 030258-038 | Glacier 60 Inch LED Wave Island | CAT9 | COL185 | 2026-05-01 | 1 | 1 |
| 030258-038 | Glacier 60 Inch LED Wave Island | CAT9 | COL185 | 2026-06-01 | 1 | 1 |
| 030258-052 | Glacier 60" LED Wave Island | CAT9 | COL185 | 2026-01-01 | 1 | 1 |
| 030258-052 | Glacier 60" LED Wave Island | CAT9 | COL185 | 2026-02-01 | 1 | 1 |
| 030258-052 | Glacier 60" LED Wave Island | CAT9 | COL185 | 2026-06-01 | 1 | 1 |
| 030258-184 | Glacier 60-in (60-watt) LED Black Nickel Wave Linear Chandelier | CAT25 | COL185 | 2026-04-01 | 4 | 3 |
| 030260-010 | Glacier 48 Inch LED Island | CAT9 | COL185 | 2026-02-01 | 1 | 1 |
| 030260-010 | Glacier 48 Inch LED Island | CAT9 | COL185 | 2026-03-01 | 1 | 1 |
| 030260-010 | Glacier 48 Inch LED Island | CAT9 | COL185 | 2026-05-01 | 1 | 1 |
| 030260-038 | Glacier 48 Inch LED Island | CAT9 | COL185 | 2026-01-01 | 1 | 1 |
| 030260-038 | Glacier 48 Inch LED Island | CAT9 | COL185 | 2026-03-01 | 1 | 1 |
| 030260-038 | Glacier 48 Inch LED Island | CAT9 | COL185 | 2026-04-01 | 1 | 1 |
| 030260-038 | Glacier 48 Inch LED Island | CAT9 | COL185 | 2026-06-01 | 2 | 2 |
| 030260-052 | Glacier 48" LED Island | CAT9 | COL185 | 2026-02-01 | 2 | 2 |
| 030260-184 | Glacier 48-in (108-watt) LED Black Nickel Linear Chandelier | CAT25 | COL185 | 2026-02-01 | 1 | 1 |
| 030260-184 | Glacier 48-in (108-watt) LED Black Nickel Linear Chandelier | CAT25 | COL185 | 2026-06-01 | 1 | 1 |
| 030621-010-FR001 | Cielo 19 Inch Bath | CAT14 | CIELO | 2026-01-01 | 5 | 2 |
| 030622-010-FR001 | Cielo 26 Inch Bath | CAT14 | CIELO | 2026-01-01 | 4 | 1 |
| 030650-010-FR001 | Cielo 24 Inch Pendant | CAT1 | CIELO | 2026-04-01 | 1 | 1 |
| 030851-010-FR001 | Massimo 23 Inch Pendant | CAT1 | COL187 | 2026-01-01 | 5 | 3 |
| 030851-010-FR001 | Massimo 23 Inch Pendant | CAT1 | COL187 | 2026-02-01 | 1 | 1 |
| 030852-010-FR001 | Massimo 29 Inch Pendant | CAT1 | COL187 | 2026-01-01 | 1 | 1 |
| 030852-010-FR001 | Massimo 29 Inch Pendant | CAT1 | COL187 | 2026-04-01 | 1 | 1 |
| 031250-041-FR001 | Bolivar 6 Light Chandelier | CAT2 | COL188 | 2026-01-01 | 1 | 1 |
| 031250-041-FR001 | Bolivar 6 Light Chandelier | CAT2 | COL188 | 2026-02-01 | 3 | 3 |
| 031250-041-FR001 | Bolivar 6 Light Chandelier | CAT2 | COL188 | 2026-03-01 | 1 | 1 |
| 031251-041-FR001 | Bolivar 8 Light Chandelier | CAT2 | COL188 | 2025-12-01 | 1 | 1 |
| 031251-041-FR001 | Bolivar 8 Light Chandelier | CAT2 | COL188 | 2026-01-01 | 2 | 2 |
| 031251-041-FR001 | Bolivar 8 Light Chandelier | CAT2 | COL188 | 2026-02-01 | 2 | 2 |
| 031251-041-FR001 | Bolivar 8 Light Chandelier | CAT2 | COL188 | 2026-03-01 | 1 | 1 |
| 031251-041-FR001 | Bolivar 8 Light Chandelier | CAT2 | COL188 | 2026-04-01 | 1 | 1 |
| 031252-041-FR001 | Bolivar (10+5) Light 2 Tier Ch | CAT14 | COL188 | 2026-02-01 | 1 | 1 |
| 031352-010-FR001 | Palermo (6+3) Light 2 Tier Cha | CAT14 | COL189 | 2026-02-01 | 1 | 1 |
| 031550-039 | Piedra 6 Light Chandelier | CAT2 | COL191 | 2025-12-01 | 1 | 1 |
| 031550-039 | Piedra 6 Light Chandelier | CAT2 | COL191 | 2026-04-01 | 2 | 2 |
| 031551-039 | Piedra 8 Light Chandelier | CAT2 | COL191 | 2026-03-01 | 1 | 1 |
| 031551-039 | Piedra 8 Light Chandelier | CAT2 | COL191 | 2026-04-01 | 1 | 1 |
| 031552-039 | Piedra (10+5) Light 2 Tier Chandelier | CAT2 | COL191 | 2026-01-01 | 1 | 1 |
| 031552-039 | Piedra (10+5) Light 2 Tier Chandelier | CAT2 | COL191 | 2026-03-01 | 1 | 1 |
| 031552-039 | Piedra (10+5) Light 2 Tier Chandelier | CAT2 | COL191 | 2026-06-01 | 1 | 1 |
| 031621-038-FR001 | Valencia 2 Light Wall Bracket | CAT7 | COL192 | 2026-04-01 | 2 | 1 |
| 031651-038-FR001 | Valencia 8 Light Chandelier | CAT2 | COL192 | 2025-12-01 | 1 | 1 |
| 031651-038-FR001 | Valencia 8 Light Chandelier | CAT2 | COL192 | 2026-01-01 | 1 | 1 |
| 031651-038-FR001 | Valencia 8 Light Chandelier | CAT2 | COL192 | 2026-02-01 | 2 | 2 |
| 031651-038-FR001 | Valencia 8 Light Chandelier | CAT2 | COL192 | 2026-03-01 | 3 | 3 |
| 031651-038-FR001 | Valencia 8 Light Chandelier | CAT2 | COL192 | 2026-04-01 | 2 | 2 |
| 031651-038-FR001 | Valencia 8 Light Chandelier | CAT2 | COL192 | 2026-06-01 | 1 | 1 |
| 031652-038-FR001 | Valencia 12 Light Chandelier | CAT2 | COL192 | 2025-12-01 | 1 | 1 |
| 031652-038-FR001 | Valencia 12 Light Chandelier | CAT2 | COL192 | 2026-02-01 | 1 | 1 |
| 031652-038-FR001 | Valencia 12 Light Chandelier | CAT2 | COL192 | 2026-04-01 | 1 | 1 |
| 031721-010-FR000 | Modello 13 Inch Bath Light | CAT3 | COL193 | 2026-04-01 | 1 | 1 |
| 031723-010-FR000 | Modello 26 Inch Bath Light | CAT3 | COL193 | 2026-01-01 | 1 | 1 |
| 031723-010-FR000 | Modello 26 Inch Bath Light | CAT3 | COL193 | 2026-04-01 | 1 | 1 |
| 031724-010-FR000 | Modello 32 Inch Bath Light | CAT3 | COL193 | 2026-06-01 | 1 | 1 |
| 031752-010-FR000 | Modello (6+6+6) Light 3 Tier L | CAT14 | COL193 | 2026-03-01 | 1 | 1 |
| 031950-010-FR001 | Carmella 14 Inch Adjustable Pendant | CAT1 | COL194 | 2026-03-01 | 1 | 1 |
| 031950-039-FR001 | Carmella 14 Inch Adjustable Pendant | CAT1 | COL194 | 2026-01-01 | 2 | 2 |
| 031950-039-FR001 | Carmella 14 Inch Adjustable Pendant | CAT1 | COL194 | 2026-02-01 | 1 | 1 |
| 031950-039-FR001 | Carmella 14 Inch Adjustable Pendant | CAT1 | COL194 | 2026-04-01 | 2 | 1 |
| 031951-039-FR001 | Carmella 27 Inch Adjustable Pendant | CAT1 | COL194 | 2026-01-01 | 3 | 3 |
| 031951-039-FR001 | Carmella 27 Inch Adjustable Pendant | CAT1 | COL194 | 2026-03-01 | 1 | 1 |
| 031951-039-FR001 | Carmella 27 Inch Adjustable Pendant | CAT1 | COL194 | 2026-04-01 | 2 | 2 |
| 031953-039-FR001 | Carmella 36 Inch Adjustable Pendant | CAT1 | COL194 | 2026-01-01 | 3 | 2 |
| 031953-039-FR001 | Carmella 36 Inch Adjustable Pendant | CAT1 | COL194 | 2026-05-01 | 1 | 1 |
| 031954-010-FR001 | Carmella 36 Inch Foyer | CAT1 | COL194 | 2026-05-01 | 1 | 1 |
| 031954-039-FR001 | Carmella 36 Inch Foyer | CAT1 | COL194 | 2026-04-01 | 1 | 1 |
| 032152-043-FR001 | Verona 36 Inch Pendant | CAT1 | COL195 | 2026-01-01 | 1 | 1 |
| 032152-043-FR001 | Verona 36 Inch Pendant | CAT1 | COL195 | 2026-05-01 | 1 | 1 |
| 033650-014-FR001 | Angelo 23 Inch Pendant | CAT1 | COL200 | 2026-01-01 | 1 | 1 |
| 033650-050-FR001 | Angelo 23 Inch Pendant | CAT1 | COL200 | 2026-04-01 | 1 | 1 |
| 033651-014-FR001 | Angelo 26 Inch Pendant | CAT1 | COL200 | 2026-04-01 | 1 | 1 |
| 033920-044-FR001 | Tavo 2 Light Wall Sconce | CAT7 | TAVO | 2026-01-01 | 2 | 1 |
| 033920-044-FR001 | Tavo 2 Light Wall Sconce | CAT7 | TAVO | 2026-02-01 | 3 | 2 |
| 033970-044-FR001 | Tavo 6 Light Chandelier | CAT2 | TAVO | 2026-01-01 | 2 | 2 |
| 033970-044-FR001 | Tavo 6 Light Chandelier | CAT2 | TAVO | 2026-02-01 | 1 | 1 |
| 033970-044-FR001 | Tavo 6 Light Chandelier | CAT2 | TAVO | 2026-03-01 | 1 | 1 |
| 033970-044-FR001 | Tavo 6 Light Chandelier | CAT2 | TAVO | 2026-04-01 | 1 | 1 |
| 033970-044-FR001 | Tavo 6 Light Chandelier | CAT2 | TAVO | 2026-05-01 | 1 | 1 |
| 033971-044-FR001 | Tavo 8 Light Chandelier | CAT2 | TAVO | 2026-02-01 | 2 | 2 |
| 033971-044-FR001 | Tavo 8 Light Chandelier | CAT2 | TAVO | 2026-04-01 | 1 | 1 |
| 033971-044-FR001 | Tavo 8 Light Chandelier | CAT2 | TAVO | 2026-05-01 | 1 | 1 |
| 033972-044-FR001 | Tavo 10 Light Chandelier | CAT2 | TAVO | 2026-01-01 | 5 | 1 |
| 033972-044-FR001 | Tavo 10 Light Chandelier | CAT2 | TAVO | 2026-04-01 | 2 | 2 |
| 034221-038-FR001 | Ciotolo 8 Inch Wall Sconce | CAT7 | COL202 | 2025-12-01 | 2 | 1 |
| 034221-038-FR001 | Ciotolo 8 Inch Wall Sconce | CAT7 | COL202 | 2026-02-01 | 2 | 1 |
| 034221-038-FR001 | Ciotolo 8 Inch Wall Sconce | CAT7 | COL202 | 2026-04-01 | 2 | 1 |
| 034250-038-FR001 | Ciotolo 24 Inch Pendant | CAT1 | COL202 | 2026-05-01 | 1 | 1 |
| 034720-010-FR001 | Pandoro 2 Light Wall Sconce | CAT7 | COL204 | 2026-01-01 | 3 | 2 |
| 034720-010-FR001 | Pandoro 2 Light Wall Sconce | CAT7 | COL204 | 2026-02-01 | 1 | 1 |
| 034740-010-FR001 | Pandoro 21 Inch Convertible Pendant - Flush Mount | CAT13 | COL204 | 2026-01-01 | 1 | 1 |
| 034740-010-FR001 | Pandoro 21 Inch Convertible Pendant - Flush Mount | CAT13 | COL204 | 2026-02-01 | 1 | 1 |
| 034740-010-FR001 | Pandoro 21 Inch Convertible Pendant - Flush Mount | CAT13 | COL204 | 2026-03-01 | 2 | 2 |
| 034740-010-FR001 | Pandoro 21 Inch Convertible Pendant - Flush Mount | CAT13 | COL204 | 2026-04-01 | 2 | 1 |
| 034740-010-FR001 | Pandoro 21 Inch Convertible Pendant - Flush Mount | CAT13 | COL204 | 2026-05-01 | 3 | 3 |
| 034750-010-FR001 | Pandoro 33 Inch Foyer | CAT4 | COL204 | 2026-02-01 | 1 | 1 |
| 034750-010-FR001 | Pandoro 33 Inch Foyer | CAT4 | COL204 | 2026-04-01 | 1 | 1 |
| 034750-010-FR001 | Pandoro 33 Inch Foyer | CAT4 | COL204 | 2026-05-01 | 1 | 1 |
| 034751-010-FR001 | Pandoro 27 Inch Pendant | CAT1 | COL204 | 2026-05-01 | 1 | 1 |
| 034752-010-FR001 | Pandoro 33 Inch Pendant | CAT1 | COL204 | 2026-02-01 | 1 | 1 |
| 034752-010-FR001 | Pandoro 33 Inch Pendant | CAT1 | COL204 | 2026-03-01 | 1 | 1 |
| 034752-010-FR001 | Pandoro 33 Inch Pendant | CAT1 | COL204 | 2026-05-01 | 1 | 1 |
| 034760-010-FR001 | Pandoro 44 Inch Island Light | CAT9 | COL204 | 2026-02-01 | 2 | 2 |
| 034760-010-FR001 | Pandoro 44 Inch Island Light | CAT9 | COL204 | 2026-03-01 | 1 | 1 |
| 034760-010-FR001 | Pandoro 44 Inch Island Light | CAT9 | COL204 | 2026-05-01 | 2 | 2 |
| 034820-046-FR001 | Athena LED Wall Sconce | CAT7 | COL205 | 2026-01-01 | 1 | 1 |
| 034820-046-FR001 | Athena LED Wall Sconce | CAT7 | COL205 | 2026-04-01 | 3 | 2 |
| 034820-051-FR001 | Athena LED Wall Bracket | CAT7 | COL205 | 2026-06-01 | 1 | 1 |
| 034860-046-FR001 | Athena 40 Inch LED Island | CAT9 | COL205 | 2026-02-01 | 1 | 1 |
| 034860-051-FR001 | Athena 40 Inch LED Island | CAT9 | COL205 | 2026-05-01 | 1 | 1 |
| 034860-051-FR001 | Athena 40 Inch LED Island | CAT9 | COL205 | 2026-06-01 | 1 | 1 |
| 034920-038-FR001 | Apollo 1 Light ADA Wall Sconce | CAT12 | COL206 | 2025-12-01 | 4 | 2 |
| 034920-038-FR001 | Apollo 1 Light ADA Wall Sconce | CAT12 | COL206 | 2026-01-01 | 2 | 1 |
| 034921-010-FR001 | Apollo 2 Light LED ADA Wall Bracket | CAT12 | COL206 | 2026-02-01 | 2 | 1 |
| 034921-010-FR001 | Apollo 2 Light LED ADA Wall Bracket | CAT12 | COL206 | 2026-03-01 | 6 | 2 |
| 034921-010-FR001 | Apollo 2 Light LED ADA Wall Bracket | CAT12 | COL206 | 2026-04-01 | 4 | 1 |
| 034921-010-FR001 | Apollo 2 Light LED ADA Wall Bracket | CAT12 | COL206 | 2026-05-01 | 4 | 2 |
| 034921-038-FR001 | Apollo 2 Light ADA Wall Sconce | CAT12 | COL206 | 2025-12-01 | 2 | 1 |
| 034921-038-FR001 | Apollo 2 Light ADA Wall Sconce | CAT12 | COL206 | 2026-01-01 | 4 | 2 |
| 034921-038-FR001 | Apollo 2 Light ADA Wall Sconce | CAT12 | COL206 | 2026-02-01 | 6 | 2 |
| 034921-038-FR001 | Apollo 2 Light ADA Wall Sconce | CAT12 | COL206 | 2026-03-01 | 9 | 2 |
| 034921-038-FR001 | Apollo 2 Light ADA Wall Sconce | CAT12 | COL206 | 2026-04-01 | 6 | 2 |
| 034921-038-FR001 | Apollo 2 Light ADA Wall Sconce | CAT12 | COL206 | 2026-05-01 | 4 | 2 |
| 034921-038-FR001 | Apollo 2 Light ADA Wall Sconce | CAT12 | COL206 | 2026-06-01 | 2 | 1 |
| 034922-010-FR001 | Apollo 4 Light LED Wall Bracket | CAT7 | COL206 | 2026-01-01 | 2 | 1 |
| 034922-010-FR001 | Apollo 4 Light LED Wall Bracket | CAT7 | COL206 | 2026-04-01 | 2 | 1 |
| 034940-010-FR001 | Apollo 8 Light LED Flush Mount | CAT6 | COL206 | 2026-03-01 | 1 | 1 |
| 034940-010-FR001 | Apollo 8 Light LED Flush Mount | CAT6 | COL206 | 2026-05-01 | 1 | 1 |
| 034940-010-FR001 | Apollo 8 Light LED Flush Mount | CAT6 | COL206 | 2026-06-01 | 2 | 2 |
| 034940-038-FR001 | Apollo 8 Light Flush Mount | CAT11 | COL206 | 2026-05-01 | 2 | 1 |
| 034940-038-FR001 | Apollo 8 Light Flush Mount | CAT11 | COL206 | 2026-06-01 | 1 | 1 |
| 034970-010-FR001 | Apollo 16 Light LED Convergent Chandelier | CAT2 | COL206 | 2026-01-01 | 1 | 1 |
| 034971-010-FR001 | Apollo 10 Light LED Chandelier | CAT2 | COL206 | 2026-05-01 | 2 | 1 |
| 034971-038-FR001 | Apollo 10 Light LED Chandelier | CAT2 | COL206 | 2026-01-01 | 1 | 1 |
| 035060-010-FR001 | Rettangolo 50 Inch Island | CAT9 | COL207 | 2026-02-01 | 1 | 1 |
| 035060-010-FR001 | Rettangolo 50 Inch Island | CAT9 | COL207 | 2026-03-01 | 2 | 2 |
| 035060-010-FR001 | Rettangolo 50 Inch Island | CAT9 | COL207 | 2026-05-01 | 2 | 2 |
| 035061-010-FR001 | Rettangolo 60 Inch Island | CAT9 | COL207 | 2026-04-01 | 1 | 1 |
| 035062-010-FR001 | Rettangolo 72 Inch Island | CAT9 | COL207 | 2026-05-01 | 1 | 1 |
| 035160-010-FR001 | Gocce 42 Inch Island | CAT14 | COL545 | 2026-01-01 | 1 | 1 |
| 035231-046-FR001 | Marazzi 6 Inch Bath Light | CAT14 | COL208 | 2026-05-01 | 1 | 1 |
| 035320-010-FR001 | Mira 1 Light Wall Sconce | CAT7 | MIRA | 2026-05-01 | 1 | 1 |
| 035350-010-FR001 | Mira 21 Inch Foyer | CAT4 | MIRA | 2026-06-01 | 1 | 1 |
| 035511-010-FR001 | Lina 14 Inch LED Mini Pendant | CAT5 | LINA | 2025-12-01 | 3 | 1 |
| 035511-010-FR001 | Lina 14 Inch LED Mini Pendant | CAT5 | LINA | 2026-04-01 | 1 | 1 |
| 035511-010-FR001 | Lina 14 Inch LED Mini Pendant | CAT5 | LINA | 2026-05-01 | 1 | 1 |
| 035511-010-FR001 | Lina 14 Inch LED Mini Pendant | CAT5 | LINA | 2026-06-01 | 2 | 1 |
| 035512-010-FR001 | Lina 22 Inch LED Mini Pendant | CAT5 | LINA | 2026-02-01 | 4 | 2 |
| 035512-010-FR001 | Lina 22 Inch LED Mini Pendant | CAT5 | LINA | 2026-03-01 | 3 | 1 |
| 035512-010-FR001 | Lina 22 Inch LED Mini Pendant | CAT5 | LINA | 2026-04-01 | 6 | 3 |
| 035520-010-FR001 | Lina LED Wall Sconce | CAT7 | LINA | 2025-12-01 | 2 | 1 |
| 035520-010-FR001 | Lina LED Wall Sconce | CAT7 | LINA | 2026-01-01 | 9 | 5 |
| 035520-010-FR001 | Lina LED Wall Sconce | CAT7 | LINA | 2026-02-01 | 3 | 2 |
| 035520-010-FR001 | Lina LED Wall Sconce | CAT7 | LINA | 2026-03-01 | 8 | 4 |
| 035520-010-FR001 | Lina LED Wall Sconce | CAT7 | LINA | 2026-04-01 | 12 | 5 |
| 035520-010-FR001 | Lina LED Wall Sconce | CAT7 | LINA | 2026-05-01 | 14 | 5 |
| 035520-010-FR001 | Lina LED Wall Sconce | CAT7 | LINA | 2026-06-01 | 2 | 1 |
| 035521-010-FR001 | Lina Short LED Wall Sconce | CAT7 | LINA | 2026-01-01 | 4 | 2 |
| 035531-010-FR001 | Lina 38 Inch LED Bath | CAT3 | LINA | 2026-02-01 | 2 | 1 |
| 035531-010-FR001 | Lina 38 Inch LED Bath | CAT3 | LINA | 2026-05-01 | 1 | 1 |
| 035532-010-FR001 | Lina 46 Inch LED Bath | CAT3 | LINA | 2026-02-01 | 4 | 2 |
| 035533-010-FR001 | Lina 62 Inch LED Bath | CAT3 | LINA | 2026-03-01 | 1 | 1 |
| 035550-010-FR001 | Lina 1 Column LED Foyer | CAT4 | LINA | 2026-02-01 | 4 | 2 |
| 035550-010-FR001 | Lina 1 Column LED Foyer | CAT4 | LINA | 2026-03-01 | 6 | 2 |
| 035551-010-FR001 | Lina 3 Column LED Foyer | CAT4 | LINA | 2026-01-01 | 3 | 3 |
| 035551-010-FR001 | Lina 3 Column LED Foyer | CAT4 | LINA | 2026-03-01 | 1 | 1 |
| 035552-010-FR001 | Lina 26 Inch LED Pendant | CAT1 | LINA | 2026-03-01 | 2 | 2 |
| 035552-010-FR001 | Lina 26 Inch LED Pendant | CAT1 | LINA | 2026-04-01 | 1 | 1 |
| 035553-010-FR001 | Lina 32 Inch LED Pendant | CAT1 | LINA | 2026-03-01 | 3 | 3 |
| 035554-010-FR001 | Lina 38 Inch LED Pendant | CAT1 | LINA | 2026-02-01 | 1 | 1 |
| 035554-010-FR001 | Lina 38 Inch LED Pendant | CAT1 | LINA | 2026-03-01 | 1 | 1 |
| 035555-010-FR001 | Lina 48 Inch LED Pendant | CAT1 | LINA | 2026-03-01 | 1 | 1 |
| 035556-010-FR001 | Lina 60 Inch LED Pendant | CAT1 | LINA | 2026-01-01 | 1 | 1 |
| 035556-010-FR001 | Lina 60 Inch LED Pendant | CAT1 | LINA | 2026-02-01 | 1 | 1 |
| 035561-010-FR001 | Lina 46 Inch LED Island | CAT9 | LINA | 2026-03-01 | 1 | 1 |
| 035562-010-FR001 | Lina 62 Inch LED Island | CAT9 | LINA | 2026-02-01 | 1 | 1 |
| 035562-010-FR001 | Lina 62 Inch LED Island | CAT9 | LINA | 2026-04-01 | 4 | 2 |
| 035564-010-FR001 | Lina 60 Inch Multi LED Island | CAT9 | LINA | 2026-01-01 | 1 | 1 |
| 035564-010-FR001 | Lina 60 Inch Multi LED Island | CAT9 | LINA | 2026-03-01 | 1 | 1 |
| 035720-010-FR001 | Aries 21 Inch LED Wall Sconce | CAT7 | ARIES | 2026-05-01 | 1 | 1 |
| 035720-010-FR001 | Aries 21 Inch LED Wall Sconce | CAT7 | ARIES | 2026-06-01 | 1 | 1 |
| 035721-010-FR001 | Aries 32 Inch LED Wall Sconce | CAT7 | ARIES | 2025-12-01 | 2 | 1 |
| 035761-010-FR001 | Aries 60 Inch LED Island | CAT9 | ARIES | 2026-05-01 | 1 | 1 |
| 035831-010-FR001 | Campodoro 18 Inch ADA LED Bath | CAT29 | COL209 | 2026-02-01 | 1 | 1 |
| 035831-010-FR001 | Campodoro 18 Inch ADA LED Bath | CAT29 | COL209 | 2026-04-01 | 2 | 1 |
| 035832-010-FR001 | Campodoro 24 in ADA LED Bath | CAT14 | COL209 | 2026-03-01 | 2 | 1 |
| 035951-003-FR001 | Caretta 27 Inch Pendant | CAT1 | COL210 | 2025-12-01 | 1 | 1 |
| 036150-052-FR001 | Joni 16 Inch Foyer | CAT4 | JONI | 2025-12-01 | 3 | 1 |
| 036150-052-FR001 | Joni 16 Inch Foyer | CAT4 | JONI | 2026-04-01 | 3 | 1 |
| 036151-052-FR001 | Joni 21 Inch Foyer | CAT4 | JONI | 2026-01-01 | 1 | 1 |
| 036151-052-FR001 | Joni 21 Inch Foyer | CAT4 | JONI | 2026-02-01 | 1 | 1 |
| 036153-052-FR001 | Joni 24 Inch Pendant | CAT1 | JONI | 2025-12-01 | 1 | 1 |
| 036160-052-FR001 | Joni 44 Inch Island | CAT9 | JONI | 2025-12-01 | 1 | 1 |
| 036160-052-FR001 | Joni 44 Inch Island | CAT9 | JONI | 2026-01-01 | 1 | 1 |
| 036261-010-FR001 | Cortina 44 Inch LED Oval Island | CAT9 | COL211 | 2026-01-01 | 1 | 1 |
| 036355-039-FR001 | Saturno 20 Inch LED Pendant | CAT1 | COL212 | 2026-04-01 | 1 | 1 |
| 036356-039-FR001 | Saturno 28 Inch LED Pendant | CAT1 | COL212 | 2026-04-01 | 1 | 1 |
| 036357-039-FR001 | Saturno 36 Inch LED Pendant | CAT1 | COL212 | 2026-02-01 | 1 | 1 |
| 036357-039-FR001 | Saturno 36 Inch LED Pendant | CAT1 | COL212 | 2026-03-01 | 1 | 1 |
| 036457-014-FR001 | FELICITY 32" PENDANT | CAT14 | COL548 | 2026-05-01 | 1 | 1 |
| 036521-010-FR001 | Livelli 9 Inch ADA Wall Sconce | CAT7 | COL254 | 2026-06-01 | 19 | 2 |
| 036545-010-FR001 | Livelli 18 Inch Semi Flush | CAT14 | COL254 | 2026-04-01 | 6 | 1 |
| 036555-010-FR001 | Livelli 22 Inch Pendant | CAT1 | COL254 | 2026-04-01 | 1 | 1 |
| 036557-010-FR001 | Livelli 34 Inch Pendant | CAT1 | COL254 | 2026-01-01 | 1 | 1 |
| 036557-010-FR001 | Livelli 34 Inch Pendant | CAT1 | COL254 | 2026-02-01 | 1 | 1 |
| 036561-010-FR001 | Livelli 44 Inch Island | CAT9 | COL254 | 2026-04-01 | 1 | 1 |
| 036655-010-FR001 | Piazze 22 Inch Pendant | CAT1 | COL255 | 2026-02-01 | 1 | 1 |
| 036655-038-FR001 | Piazze 22 Inch Pendant | CAT1 | COL255 | 2026-02-01 | 5 | 1 |
| 036655-038-FR001 | Piazze 22 Inch Pendant | CAT1 | COL255 | 2026-04-01 | 1 | 1 |
| 036655-038-FR001 | Piazze 22 Inch Pendant | CAT1 | COL255 | 2026-05-01 | 1 | 1 |
| 036656-038-FR001 | Piazze 29 Inch Pendant | CAT1 | COL255 | 2026-01-01 | 2 | 2 |
| 036656-038-FR001 | Piazze 29 Inch Pendant | CAT1 | COL255 | 2026-03-01 | 1 | 1 |
| 036657-038-FR001 | Piazze 35 Inch Pendant | CAT1 | COL255 | 2026-04-01 | 1 | 1 |
| 036657-038-FR001 | Piazze 35 Inch Pendant | CAT1 | COL255 | 2026-06-01 | 2 | 2 |
| 036661-010-FR001 | Piazze 45 Inch Island | CAT9 | COL255 | 2026-02-01 | 1 | 1 |
| 036721-051-FR001 | Serres 1 Light ADA LED Wall Sconce | CAT7 | COL246 | 2026-01-01 | 2 | 1 |
| 036962-052-FR001 | Capuccio 59 Inch LED Island | CAT9 | COL252 | 2026-04-01 | 2 | 2 |
| 037021-014-FR001 | Strato 6 Inch Wall Sconce | CAT7 | COL247 | 2026-05-01 | 2 | 1 |
| 037056-014-FR001 | Strato 32 Inch Pendant | CAT1 | COL247 | 2026-02-01 | 1 | 1 |
| 037061-014-FR001 | Strato 42 Inch Island | CAT9 | COL247 | 2026-01-01 | 1 | 1 |
| 037061-014-FR001 | Strato 42 Inch Island | CAT9 | COL247 | 2026-03-01 | 1 | 1 |
| 037255-010-FR001 | Alta 18 Inch Orb Pendant | CAT1 | ALTA | 2025-12-01 | 1 | 1 |
| 037255-010-FR001 | Alta 18 Inch Orb Pendant | CAT1 | ALTA | 2026-02-01 | 2 | 2 |
| 037255-010-FR001 | Alta 18 Inch Orb Pendant | CAT1 | ALTA | 2026-03-01 | 2 | 2 |
| 037255-010-FR001 | Alta 18 Inch Orb Pendant | CAT1 | ALTA | 2026-04-01 | 3 | 2 |
| 037255-010-FR001 | Alta 18 Inch Orb Pendant | CAT1 | ALTA | 2026-05-01 | 1 | 1 |
| 037255-010-FR001 | Alta 18 Inch Orb Pendant | CAT1 | ALTA | 2026-06-01 | 1 | 1 |
| 037255-184-FR102 | Alta 18 Inch Orb Pendant | CAT1 | ALTA | 2026-02-01 | 2 | 2 |
| 037255-184-FR102 | Alta 18 Inch Orb Pendant | CAT1 | ALTA | 2026-03-01 | 1 | 1 |
| 037255-184-FR102 | Alta 18 Inch Orb Pendant | CAT1 | ALTA | 2026-04-01 | 1 | 1 |
| 037255-184-FR102 | Alta 18 Inch Orb Pendant | CAT1 | ALTA | 2026-06-01 | 1 | 1 |
| 037256-010-FR001 | Alta 26 Inch Orb Pendant | CAT1 | ALTA | 2026-03-01 | 2 | 2 |
| 037256-184-FR102 | Alta 26 Inch Orb Pendant | CAT1 | ALTA | 2026-01-01 | 1 | 1 |
| 037256-184-FR102 | Alta 26 Inch Orb Pendant | CAT1 | ALTA | 2026-03-01 | 1 | 1 |
| 037256-184-FR102 | Alta 26 Inch Orb Pendant | CAT1 | ALTA | 2026-04-01 | 3 | 2 |
| 037257-010-FR001 | Alta 36 Inch Orb Pendant | CAT1 | ALTA | 2026-01-01 | 1 | 1 |
| 037257-010-FR001 | Alta 36 Inch Orb Pendant | CAT1 | ALTA | 2026-03-01 | 1 | 1 |
| 037257-184-FR102 | Alta 36 Inch Pendant | CAT1 | ALTA | 2026-01-01 | 1 | 1 |
| 037257-184-FR102 | Alta 36 Inch Pendant | CAT1 | ALTA | 2026-02-01 | 1 | 1 |
| 037257-184-FR102 | Alta 36 Inch Pendant | CAT1 | ALTA | 2026-04-01 | 1 | 1 |
| 037345-052-FR001 | Terzo 18 Inch Semi Flush | CAT6 | TERZO | 2026-01-01 | 4 | 1 |
| 037345-052-FR001 | Terzo 18 Inch Semi Flush | CAT6 | TERZO | 2026-02-01 | 1 | 1 |
| 037345-052-FR001 | Terzo 18 Inch Semi Flush | CAT6 | TERZO | 2026-03-01 | 1 | 1 |
| 037345-052-FR001 | Terzo 18 Inch Semi Flush | CAT6 | TERZO | 2026-04-01 | 1 | 1 |
| 037345-052-FR001 | Terzo 18 Inch Semi Flush | CAT6 | TERZO | 2026-05-01 | 1 | 1 |
| 037355-052-FR001 | Terzo 28 Inch Pendant | CAT1 | TERZO | 2026-03-01 | 3 | 2 |
| 037355-052-FR001 | Terzo 28 Inch Pendant | CAT1 | TERZO | 2026-04-01 | 2 | 2 |
| 037355-052-FR001 | Terzo 28 Inch Pendant | CAT1 | TERZO | 2026-05-01 | 1 | 1 |
| 037355-052-FR001 | Terzo 28 Inch Pendant | CAT1 | TERZO | 2026-06-01 | 1 | 1 |
| 037361-052-FR001 | Terzo 48 Inch Island | CAT9 | TERZO | 2026-01-01 | 1 | 1 |
| 037361-052-FR001 | Terzo 48 Inch Island | CAT9 | TERZO | 2026-02-01 | 1 | 1 |
| 037361-052-FR001 | Terzo 48 Inch Island | CAT9 | TERZO | 2026-03-01 | 1 | 1 |
| 037361-052-FR001 | Terzo 48 Inch Island | CAT9 | TERZO | 2026-04-01 | 3 | 3 |
| 037455-014-FR001 | Sprazzo 22 Inch Pendant | CAT1 | COL231 | 2026-04-01 | 1 | 1 |
| 037456-014-FR001 | Sprazzo 28 Inch Pendant | CAT1 | COL231 | 2026-06-01 | 1 | 1 |
| 037457-014-FR001 | Sprazzo 36 Inch Pendant | CAT1 | COL231 | 2026-03-01 | 2 | 1 |
| 037557-010-FR001 | Nuvole 36 Inch LED Pendant | CAT1 | COL248 | 2026-03-01 | 1 | 1 |
| 037621-038-FR001 | Estrella 10 Inch Wall Sconce | CAT7 | COL253 | 2025-12-01 | 10 | 4 |
| 037621-038-FR001 | Estrella 10 Inch Wall Sconce | CAT7 | COL253 | 2026-01-01 | 5 | 3 |
| 037621-038-FR001 | Estrella 10 Inch Wall Sconce | CAT7 | COL253 | 2026-02-01 | 12 | 6 |
| 037621-038-FR001 | Estrella 10 Inch Wall Sconce | CAT7 | COL253 | 2026-03-01 | 5 | 3 |
| 037621-038-FR001 | Estrella 10 Inch Wall Sconce | CAT7 | COL253 | 2026-04-01 | 6 | 3 |
| 037621-038-FR001 | Estrella 10 Inch Wall Sconce | CAT7 | COL253 | 2026-05-01 | 2 | 1 |
| 037621-038-FR001 | Estrella 10 Inch Wall Sconce | CAT7 | COL253 | 2026-06-01 | 6 | 2 |
| 037655-038-FR001 | Estrella 26 Inch Pendant | CAT1 | COL253 | 2025-12-01 | 2 | 2 |
| 037655-038-FR001 | Estrella 26 Inch Pendant | CAT1 | COL253 | 2026-01-01 | 7 | 5 |
| 037655-038-FR001 | Estrella 26 Inch Pendant | CAT1 | COL253 | 2026-02-01 | 7 | 5 |
| 037655-038-FR001 | Estrella 26 Inch Pendant | CAT1 | COL253 | 2026-03-01 | 6 | 6 |
| 037655-038-FR001 | Estrella 26 Inch Pendant | CAT1 | COL253 | 2026-04-01 | 17 | 16 |
| 037655-038-FR001 | Estrella 26 Inch Pendant | CAT1 | COL253 | 2026-05-01 | 8 | 8 |
| 037655-038-FR001 | Estrella 26 Inch Pendant | CAT1 | COL253 | 2026-06-01 | 4 | 3 |
| 037656-038-FR001 | Estrella 32 Inch Pendant | CAT1 | COL253 | 2025-12-01 | 1 | 1 |
| 037656-038-FR001 | Estrella 32 Inch Pendant | CAT1 | COL253 | 2026-01-01 | 12 | 11 |
| 037656-038-FR001 | Estrella 32 Inch Pendant | CAT1 | COL253 | 2026-02-01 | 7 | 7 |
| 037656-038-FR001 | Estrella 32 Inch Pendant | CAT1 | COL253 | 2026-03-01 | 7 | 7 |
| 037656-038-FR001 | Estrella 32 Inch Pendant | CAT1 | COL253 | 2026-04-01 | 7 | 5 |
| 037656-038-FR001 | Estrella 32 Inch Pendant | CAT1 | COL253 | 2026-05-01 | 5 | 5 |
| 037656-038-FR001 | Estrella 32 Inch Pendant | CAT1 | COL253 | 2026-06-01 | 4 | 4 |
| 037657-038-FR001 | Estrella 48" Pendant | CAT1 | COL253 | 2026-01-01 | 3 | 3 |
| 037657-038-FR001 | Estrella 48" Pendant | CAT1 | COL253 | 2026-02-01 | 1 | 1 |
| 037657-038-FR001 | Estrella 48" Pendant | CAT1 | COL253 | 2026-03-01 | 4 | 4 |
| 037657-038-FR001 | Estrella 48" Pendant | CAT1 | COL253 | 2026-04-01 | 1 | 1 |
| 037661-038-FR001 | Estrella 42 Inch Island | CAT9 | COL253 | 2025-12-01 | 1 | 1 |
| 037661-038-FR001 | Estrella 42 Inch Island | CAT9 | COL253 | 2026-01-01 | 4 | 4 |
| 037661-038-FR001 | Estrella 42 Inch Island | CAT9 | COL253 | 2026-02-01 | 3 | 3 |
| 037661-038-FR001 | Estrella 42 Inch Island | CAT9 | COL253 | 2026-03-01 | 4 | 4 |
| 037661-038-FR001 | Estrella 42 Inch Island | CAT9 | COL253 | 2026-04-01 | 5 | 5 |
| 037661-038-FR001 | Estrella 42 Inch Island | CAT9 | COL253 | 2026-05-01 | 3 | 2 |
| 037661-038-FR001 | Estrella 42 Inch Island | CAT9 | COL253 | 2026-06-01 | 1 | 1 |
| 037771-038-FR001 | Pendolo 8 Arm Orb Chandelier ( | CAT14 | COL232 | 2026-01-01 | 1 | 1 |
| 037771-038-FR001 | Pendolo 8 Arm Orb Chandelier ( | CAT14 | COL232 | 2026-02-01 | 3 | 2 |
| 037771-038-FR001 | Pendolo 8 Arm Orb Chandelier ( | CAT14 | COL232 | 2026-03-01 | 1 | 1 |
| 037773-038-FR001 | Pendolo 12 Arm Orb Chandelier (6+12 Light) | CAT2 | COL232 | 2026-01-01 | 1 | 1 |
| 037773-038-FR001 | Pendolo 12 Arm Orb Chandelier (6+12 Light) | CAT2 | COL232 | 2026-04-01 | 2 | 1 |
| 037911-010-FR001 | Lucca 2 Light Mini Pendant | CAT5 | LUCCA | 2026-01-01 | 4 | 2 |
| 037911-010-FR001 | Lucca 2 Light Mini Pendant | CAT5 | LUCCA | 2026-02-01 | 1 | 1 |
| 037911-010-FR001 | Lucca 2 Light Mini Pendant | CAT5 | LUCCA | 2026-04-01 | 5 | 2 |
| 037911-010-FR001 | Lucca 2 Light Mini Pendant | CAT5 | LUCCA | 2026-05-01 | 2 | 1 |
| 037911-038-FR001 | Lucca 2 Light Mini Pendant | CAT5 | LUCCA | 2026-01-01 | 2 | 1 |
| 037911-038-FR001 | Lucca 2 Light Mini Pendant | CAT5 | LUCCA | 2026-03-01 | 2 | 2 |
| 037911-038-FR001 | Lucca 2 Light Mini Pendant | CAT5 | LUCCA | 2026-04-01 | 2 | 1 |
| 037911-038-FR001 | Lucca 2 Light Mini Pendant | CAT5 | LUCCA | 2026-05-01 | 4 | 2 |
| 037911-038-FR001 | Lucca 2 Light Mini Pendant | CAT5 | LUCCA | 2026-06-01 | 2 | 1 |
| 037922-010-FR001 | Lucca 2 Light Wall Sconce | CAT7 | LUCCA | 2025-12-01 | 2 | 1 |
| 037922-010-FR001 | Lucca 2 Light Wall Sconce | CAT7 | LUCCA | 2026-01-01 | 4 | 2 |
| 037922-010-FR001 | Lucca 2 Light Wall Sconce | CAT7 | LUCCA | 2026-02-01 | 13 | 5 |
| 037922-010-FR001 | Lucca 2 Light Wall Sconce | CAT7 | LUCCA | 2026-03-01 | 2 | 1 |
| 037922-010-FR001 | Lucca 2 Light Wall Sconce | CAT7 | LUCCA | 2026-04-01 | 1 | 1 |
| 037922-010-FR001 | Lucca 2 Light Wall Sconce | CAT7 | LUCCA | 2026-05-01 | 6 | 4 |
| 037922-038-FR001 | Lucca 2 Light Wall Sconce | CAT7 | LUCCA | 2025-12-01 | 4 | 1 |
| 037922-038-FR001 | Lucca 2 Light Wall Sconce | CAT7 | LUCCA | 2026-01-01 | 15 | 4 |
| 037922-038-FR001 | Lucca 2 Light Wall Sconce | CAT7 | LUCCA | 2026-02-01 | 5 | 2 |
| 037922-038-FR001 | Lucca 2 Light Wall Sconce | CAT7 | LUCCA | 2026-03-01 | 8 | 3 |
| 037922-038-FR001 | Lucca 2 Light Wall Sconce | CAT7 | LUCCA | 2026-04-01 | 7 | 4 |
| 037922-038-FR001 | Lucca 2 Light Wall Sconce | CAT7 | LUCCA | 2026-05-01 | 9 | 4 |
| 037922-038-FR001 | Lucca 2 Light Wall Sconce | CAT7 | LUCCA | 2026-06-01 | 6 | 1 |
| 037951-010-FR001 | Lucca 3 Multi Drop Foyer | CAT1 | LUCCA | 2026-02-01 | 2 | 1 |
| 037951-010-FR001 | Lucca 3 Multi Drop Foyer | CAT1 | LUCCA | 2026-03-01 | 1 | 1 |
| 037951-038-FR001 | Lucca 3 Multi Drop Foyer | CAT1 | LUCCA | 2026-05-01 | 1 | 1 |
| 037951-038-FR001 | Lucca 3 Multi Drop Foyer | CAT1 | LUCCA | 2026-06-01 | 2 | 1 |
| 037952-010-FR001 | Lucca 5 Multi Drop Foyer | CAT1 | LUCCA | 2026-03-01 | 1 | 1 |
| 037952-038-FR001 | Lucca 5 Multi Drop Foyer | CAT1 | LUCCA | 2026-01-01 | 3 | 2 |
| 037991-010-FR001 | Lucca Table Lamp | CAT24 | LUCCA | 2026-06-01 | 1 | 1 |
| 037996-010-FR001 | Lucca Triple Floor Lamp | CAT8 | LUCCA | 2026-06-01 | 1 | 1 |
| 038121-044-FR001 | Inclanata Wall Sconce | CAT7 | COL1 | 2026-05-01 | 2 | 1 |
| 038155-044-FR001 | Inclanata 28" Pendant | CAT1 | COL1 | 2026-01-01 | 1 | 1 |
| 038155-044-FR001 | Inclanata 28" Pendant | CAT1 | COL1 | 2026-02-01 | 1 | 1 |
| 038161-044-FR001 | Inclanata 44" Island | CAT1 | COL1 | 2026-02-01 | 1 | 1 |
| 038161-044-FR001 | Inclanata 44" Island | CAT1 | COL1 | 2026-05-01 | 2 | 2 |
| 038162-044-FR001 | INCLANATA 72 IN ISLAND LIGHT | CAT9 | COL1 | 2026-01-01 | 1 | 1 |
| 038756-052-FR001 | Zaga 26 in Ring Pendant | CAT1 | ZAGA | 2026-02-01 | 1 | 1 |
| 038921-038-FR001 | Cometa 18 in Wall Sconce | CAT7 | COL11 | 2026-01-01 | 3 | 2 |
| 038921-038-FR001 | Cometa 18 in Wall Sconce | CAT7 | COL11 | 2026-02-01 | 1 | 1 |
| 038921-038-FR001 | Cometa 18 in Wall Sconce | CAT7 | COL11 | 2026-04-01 | 2 | 1 |
| 038956-038-FR001 | Cometa 34 in Pendant | CAT1 | COL11 | 2026-05-01 | 1 | 1 |
| 038961-038-FR001 | Cometa 40 in Island | CAT9 | COL11 | 2026-04-01 | 1 | 1 |
| 038961-038-FR001 | Cometa 40 in Island | CAT9 | COL11 | 2026-05-01 | 1 | 1 |
| 039021-032-FR001 | Venere 2 Light Wall Sconce | CAT7 | COL2 | 2026-02-01 | 2 | 1 |
| 039071-032-FR001 | Venere 6 Light Chandelier | CAT2 | COL2 | 2026-01-01 | 2 | 2 |
| 039071-032-FR001 | Venere 6 Light Chandelier | CAT2 | COL2 | 2026-02-01 | 1 | 1 |
| 039071-032-FR001 | Venere 6 Light Chandelier | CAT2 | COL2 | 2026-03-01 | 2 | 2 |
| 039156-010-FR001 | Orizzonte 36" LED Pendant | CAT1 | COL3 | 2026-01-01 | 1 | 1 |
| 039156-052-FR001 | Orizzonte 36" LED Pendant | CAT1 | COL3 | 2025-12-01 | 1 | 1 |
| 039156-052-FR001 | Orizzonte 36" LED Pendant | CAT1 | COL3 | 2026-04-01 | 1 | 1 |
| 039156-052-FR001 | Orizzonte 36" LED Pendant | CAT1 | COL3 | 2026-05-01 | 1 | 1 |
| 039161-052-FR001 | Orizzonte 44" island | CAT9 | COL3 | 2026-05-01 | 1 | 1 |
| 039161-052-FR001 | Orizzonte 44" island | CAT9 | COL3 | 2026-06-01 | 1 | 1 |
| 039162-052-FR001 | Orizzonte 60" island | CAT9 | COL3 | 2026-04-01 | 1 | 1 |
| 039221-044-FR001 | Laga LED Wall Sconce | CAT7 | LAGA | 2026-04-01 | 4 | 1 |
| 039256-044-FR001 | Laga LED Pendant | CAT1 | LAGA | 2026-03-01 | 1 | 1 |
| 039256-044-FR001 | Laga LED Pendant | CAT1 | LAGA | 2026-05-01 | 1 | 1 |
| 039355-039-FR001 | Piatta 22 in Pendant | CAT1 | COL12 | 2026-01-01 | 1 | 1 |
| 039555-062-FR001 | Triangulo 22" Pendant | CAT1 | COL41 | 2026-01-01 | 1 | 1 |
| 039555-062-FR001 | Triangulo 22" Pendant | CAT1 | COL41 | 2026-03-01 | 2 | 2 |
| 039555-062-FR001 | Triangulo 22" Pendant | CAT1 | COL41 | 2026-04-01 | 1 | 1 |
| 039556-062-FR001 | Triangulo 28" Pendant | CAT1 | COL41 | 2026-01-01 | 1 | 1 |
| 039556-062-FR001 | Triangulo 28" Pendant | CAT1 | COL41 | 2026-05-01 | 1 | 1 |
| 039557-062-FR001 | Triangulo 34" Pendant | CAT1 | COL41 | 2026-04-01 | 1 | 1 |
| 039621-044-FR001 | Vezzo Wall Sconce | CAT7 | VEZZO | 2026-03-01 | 2 | 1 |
| 039621-044-FR001 | Vezzo Wall Sconce | CAT7 | VEZZO | 2026-04-01 | 2 | 1 |
| 039656-044-FR001 | Vezzo 29 in Pendant | CAT1 | VEZZO | 2026-03-01 | 3 | 2 |
| 039821-062-FR001 | Torta Wall Sconce | CAT7 | TORTA | 2026-02-01 | 1 | 1 |
| 040055-010-FR001 | Lina 10" Pendant | CAT1 | LINA | 2026-01-01 | 2 | 1 |
| 040055-010-FR001 | Lina 10" Pendant | CAT1 | LINA | 2026-03-01 | 2 | 1 |
| 040055-010-FR001 | Lina 10" Pendant | CAT1 | LINA | 2026-05-01 | 4 | 2 |
| 040055-010-FR001-RGBW | Lina Colorata 10" Pendant RGBW | CAT1 | COL27 | 2026-03-01 | 2 | 2 |
| 040055-010-FR001-RGBW | Lina Colorata 10" Pendant RGBW | CAT1 | COL27 | 2026-04-01 | 3 | 1 |
| 040057-010-FR1AQCG | Lina Colorata 18" Pendant | CAT1 | COL27 | 2026-02-01 | 1 | 1 |
| 040221-010-FR001 | Piovere LED CCT Wall Sconce | CAT7 | COL456 | 2026-01-01 | 4 | 1 |
| 040221-010-FR001 | Piovere LED CCT Wall Sconce | CAT7 | COL456 | 2026-04-01 | 2 | 1 |
| 040221-010-FR001 | Piovere LED CCT Wall Sconce | CAT7 | COL456 | 2026-05-01 | 2 | 1 |
| 040221-010-FR001 | Piovere LED CCT Wall Sconce | CAT7 | COL456 | 2026-06-01 | 2 | 1 |
| 040256-010-FR001 | Piovere 28" Pendant | CAT1 | COL456 | 2026-01-01 | 1 | 1 |
| 040256-010-FR001 | Piovere 28" Pendant | CAT1 | COL456 | 2026-04-01 | 1 | 1 |
| 040256-010-FR001 | Piovere 28" Pendant | CAT1 | COL456 | 2026-06-01 | 2 | 2 |
| 040257-010-FR001 | Piovere 36" Pendant | CAT1 | COL456 | 2026-01-01 | 1 | 1 |
| 040261-010-FR001 | Piovere Island Light | CAT9 | COL456 | 2026-01-01 | 1 | 1 |
| 040376-044-FR001 | Tulipani 28" Pendant | CAT1 | COL454 | 2026-02-01 | 1 | 1 |
| 040376-044-FR001 | Tulipani 28" Pendant | CAT1 | COL454 | 2026-03-01 | 1 | 1 |
| 040376-044-FR001 | Tulipani 28" Pendant | CAT1 | COL454 | 2026-06-01 | 1 | 1 |
| 040523-062-FR008 | Fuji Wall Sconce | CAT7 | FUJI | 2026-01-01 | 2 | 1 |
| 040523-062-FR008 | Fuji Wall Sconce | CAT7 | FUJI | 2026-02-01 | 8 | 4 |
| 040523-062-FR008 | Fuji Wall Sconce | CAT7 | FUJI | 2026-03-01 | 1 | 1 |
| 040523-062-FR008 | Fuji Wall Sconce | CAT7 | FUJI | 2026-04-01 | 1 | 1 |
| 040555-062-FR008 | Fuji Foyer Light | CAT4 | FUJI | 2025-12-01 | 1 | 1 |
| 040555-062-FR008 | Fuji Foyer Light | CAT4 | FUJI | 2026-01-01 | 1 | 1 |
| 040555-062-FR008 | Fuji Foyer Light | CAT4 | FUJI | 2026-04-01 | 2 | 2 |
| 040561-062-FR008 | Fuji Island Light | CAT9 | FUJI | 2025-12-01 | 3 | 3 |
| 040561-062-FR008 | Fuji Island Light | CAT9 | FUJI | 2026-01-01 | 2 | 2 |
| 040561-062-FR008 | Fuji Island Light | CAT9 | FUJI | 2026-02-01 | 1 | 1 |
| 040561-062-FR008 | Fuji Island Light | CAT9 | FUJI | 2026-03-01 | 3 | 3 |
| 040561-062-FR008 | Fuji Island Light | CAT9 | FUJI | 2026-04-01 | 3 | 3 |
| 040623-010-FR001 | FRANGIA CHROME WALL SCONCE | CAT7 | COL457 | 2026-05-01 | 4 | 1 |
| 040623-038-FR001 | Frangia Wall Sconce | CAT7 | COL457 | 2026-01-01 | 10 | 3 |
| 040623-038-FR001 | Frangia Wall Sconce | CAT7 | COL457 | 2026-02-01 | 9 | 4 |
| 040623-038-FR001 | Frangia Wall Sconce | CAT7 | COL457 | 2026-03-01 | 6 | 3 |
| 040623-038-FR001 | Frangia Wall Sconce | CAT7 | COL457 | 2026-04-01 | 2 | 1 |
| 040623-038-FR001 | Frangia Wall Sconce | CAT7 | COL457 | 2026-05-01 | 4 | 3 |
| 040623-038-FR001 | Frangia Wall Sconce | CAT7 | COL457 | 2026-06-01 | 1 | 1 |
| 040655-038-FR001 | Frangia 29" Pendant | CAT1 | COL457 | 2025-12-01 | 2 | 1 |
| 040655-038-FR001 | Frangia 29" Pendant | CAT1 | COL457 | 2026-01-01 | 3 | 3 |
| 040655-038-FR001 | Frangia 29" Pendant | CAT1 | COL457 | 2026-02-01 | 4 | 4 |
| 040655-038-FR001 | Frangia 29" Pendant | CAT1 | COL457 | 2026-03-01 | 6 | 6 |
| 040655-038-FR001 | Frangia 29" Pendant | CAT1 | COL457 | 2026-04-01 | 2 | 2 |
| 040655-038-FR001 | Frangia 29" Pendant | CAT1 | COL457 | 2026-05-01 | 4 | 4 |
| 040655-038-FR001 | Frangia 29" Pendant | CAT1 | COL457 | 2026-06-01 | 2 | 2 |
| 040656-038-FR001 | Frangia 34" Pendant | CAT1 | COL457 | 2026-01-01 | 2 | 2 |
| 040656-038-FR001 | Frangia 34" Pendant | CAT1 | COL457 | 2026-02-01 | 5 | 5 |
| 040656-038-FR001 | Frangia 34" Pendant | CAT1 | COL457 | 2026-03-01 | 2 | 2 |
| 040656-038-FR001 | Frangia 34" Pendant | CAT1 | COL457 | 2026-04-01 | 1 | 1 |
| 040656-038-FR001 | Frangia 34" Pendant | CAT1 | COL457 | 2026-05-01 | 1 | 1 |
| 040955-010-FR001 | Scudo 27" Pendant | CAT1 | SCUDO | 2026-01-01 | 2 | 1 |
| 041122-044-FR001 | Petalo LED Wall Sconce | CAT7 | COL463 | 2026-02-01 | 1 | 1 |
| 041122-044-FR001 | Petalo LED Wall Sconce | CAT7 | COL463 | 2026-04-01 | 1 | 1 |
| 041450-065-FR001 | Fiore 16 Light Pendant | CAT1 | FIORE | 2025-12-01 | 1 | 1 |
| 041450-065-FR001 | Fiore 16 Light Pendant | CAT1 | FIORE | 2026-01-01 | 2 | 2 |
| 041450-065-FR001 | Fiore 16 Light Pendant | CAT1 | FIORE | 2026-02-01 | 1 | 1 |
| 041450-065-FR001 | Fiore 16 Light Pendant | CAT1 | FIORE | 2026-03-01 | 3 | 3 |
| 041451-065-FR001 | Fiore 39" Pendant | CAT1 | FIORE | 2026-02-01 | 2 | 2 |
| 041451-065-FR001 | Fiore 39" Pendant | CAT1 | FIORE | 2026-04-01 | 1 | 1 |
| 041755-014-FR001 | Vortice 22" Pendant | CAT1 | COL29 | 2026-01-01 | 1 | 1 |
| 041755-014-FR001 | Vortice 22" Pendant | CAT1 | COL29 | 2026-02-01 | 1 | 1 |
| 041931-062-FR001 | TUBO BATH LIGHT | CAT3 | TUBO | 2026-01-01 | 3 | 2 |
| 041931-062-FR001 | TUBO BATH LIGHT | CAT3 | TUBO | 2026-02-01 | 3 | 3 |
| 041931-062-FR001 | TUBO BATH LIGHT | CAT3 | TUBO | 2026-03-01 | 1 | 1 |
| 041931-062-FR001 | TUBO BATH LIGHT | CAT3 | TUBO | 2026-04-01 | 12 | 2 |
| 041931-062-FR001 | TUBO BATH LIGHT | CAT3 | TUBO | 2026-06-01 | 2 | 2 |
| 041955-062-FR001 | Tubo CCT LED Pendant | CAT1 | TUBO | 2026-04-01 | 3 | 2 |
| 041955-062-FR001 | Tubo CCT LED Pendant | CAT1 | TUBO | 2026-05-01 | 4 | 1 |
| 041955-062-FR001 | Tubo CCT LED Pendant | CAT1 | TUBO | 2026-06-01 | 1 | 1 |
| 041961-062-FR001 | Tubo CCT LED Island Light | CAT9 | TUBO | 2026-02-01 | 1 | 1 |
| 041961-062-FR001 | Tubo CCT LED Island Light | CAT9 | TUBO | 2026-03-01 | 1 | 1 |
| 041961-062-FR001 | Tubo CCT LED Island Light | CAT9 | TUBO | 2026-04-01 | 6 | 4 |
| 041961-062-FR001 | Tubo CCT LED Island Light | CAT9 | TUBO | 2026-05-01 | 2 | 2 |
| 041961-062-FR001 | Tubo CCT LED Island Light | CAT9 | TUBO | 2026-06-01 | 2 | 2 |
| 042011-044-FR001 | Diamante 1 Drop Pendant | CAT1 | COL26 | 2025-12-01 | 4 | 2 |
| 042011-044-FR001 | Diamante 1 Drop Pendant | CAT1 | COL26 | 2026-01-01 | 12 | 4 |
| 042011-044-FR001 | Diamante 1 Drop Pendant | CAT1 | COL26 | 2026-03-01 | 14 | 7 |
| 042011-044-FR001 | Diamante 1 Drop Pendant | CAT1 | COL26 | 2026-04-01 | 10 | 5 |
| 042055-044-FR001 | Diamante 3 Drop Pendant | CAT1 | COL26 | 2025-12-01 | 1 | 1 |
| 042055-044-FR001 | Diamante 3 Drop Pendant | CAT1 | COL26 | 2026-01-01 | 2 | 2 |
| 042055-044-FR001 | Diamante 3 Drop Pendant | CAT1 | COL26 | 2026-03-01 | 1 | 1 |
| 042055-044-FR001 | Diamante 3 Drop Pendant | CAT1 | COL26 | 2026-04-01 | 1 | 1 |
| 042055-044-FR001 | Diamante 3 Drop Pendant | CAT1 | COL26 | 2026-05-01 | 1 | 1 |
| 042057-044-FR001 | Diamante 5 Drop Pendant | CAT1 | COL26 | 2026-01-01 | 1 | 1 |
| 042057-044-FR001 | Diamante 5 Drop Pendant | CAT1 | COL26 | 2026-02-01 | 1 | 1 |
| 042057-044-FR001 | Diamante 5 Drop Pendant | CAT1 | COL26 | 2026-03-01 | 1 | 1 |
| 042057-044-FR001 | Diamante 5 Drop Pendant | CAT1 | COL26 | 2026-04-01 | 4 | 3 |
| 042161-024-FR001 | Ramo Island Light | CAT9 | RAMO | 2025-12-01 | 3 | 3 |
| 042161-024-FR001 | Ramo Island Light | CAT9 | RAMO | 2026-01-01 | 1 | 1 |
| 042161-024-FR001 | Ramo Island Light | CAT9 | RAMO | 2026-03-01 | 2 | 2 |
| 042161-024-FR001 | Ramo Island Light | CAT9 | RAMO | 2026-04-01 | 4 | 3 |
| 042521-018-FR001 | Girare LED Wall Sconce | CAT7 | COL42 | 2026-02-01 | 1 | 1 |
| 042521-018-FR001 | Girare LED Wall Sconce | CAT7 | COL42 | 2026-03-01 | 10 | 1 |
| 042522-018-FR001 | Girare 2 Disk LED Wall Sconce | CAT7 | COL42 | 2026-01-01 | 3 | 1 |
| 042522-018-FR001 | Girare 2 Disk LED Wall Sconce | CAT7 | COL42 | 2026-02-01 | 1 | 1 |
| 042656-010-FR001 | CORDA 38 IN PENDANT | CAT1 | CORDA | 2026-01-01 | 1 | 1 |
| 042661-010-FR001 | CORDA ISLAND LIGHT | CAT9 | CORDA | 2026-01-01 | 1 | 1 |
| 042661-010-FR001 | CORDA ISLAND LIGHT | CAT9 | CORDA | 2026-02-01 | 1 | 1 |
| 042821-068-FR001 | Pandere LED Wall Sconce | CAT7 | COL44 | 2026-02-01 | 2 | 2 |
| 042821-068-FR001 | Pandere LED Wall Sconce | CAT7 | COL44 | 2026-04-01 | 2 | 1 |
| 042821-068-FR001 | Pandere LED Wall Sconce | CAT7 | COL44 | 2026-05-01 | 4 | 2 |
| 042921-061-FR001 | Alloro Clear Crystal Wall Sconce | CAT7 | COL28 | 2026-04-01 | 2 | 1 |
| 042921-062-FR1EM | Alloro Green Crystal Wall Sconce | CAT7 | COL28 | 2026-01-01 | 2 | 1 |
| 042921-062-FR1EM | Alloro Green Crystal Wall Sconce | CAT7 | COL28 | 2026-02-01 | 9 | 5 |
| 042921-062-FR1EM | Alloro Green Crystal Wall Sconce | CAT7 | COL28 | 2026-03-01 | 6 | 2 |
| 042955-061-FR001 | Alloro 26" Clear Crystal Pendant | CAT1 | COL28 | 2026-01-01 | 1 | 1 |
| 042955-061-FR001 | Alloro 26" Clear Crystal Pendant | CAT1 | COL28 | 2026-03-01 | 1 | 1 |
| 042955-061-FR001 | Alloro 26" Clear Crystal Pendant | CAT1 | COL28 | 2026-04-01 | 3 | 2 |
| 042955-062-FR1EM | Alloro 26" Green Crystal Pendant | CAT1 | COL28 | 2026-02-01 | 3 | 3 |
| 042955-062-FR1EM | Alloro 26" Green Crystal Pendant | CAT1 | COL28 | 2026-06-01 | 1 | 1 |
| 042956-062-FR1EM | Alloro 32" Green Crystal Pendant | CAT1 | COL28 | 2026-01-01 | 1 | 1 |
| 042956-062-FR1EM | Alloro 32" Green Crystal Pendant | CAT1 | COL28 | 2026-02-01 | 3 | 3 |
| 042956-062-FR1EM | Alloro 32" Green Crystal Pendant | CAT1 | COL28 | 2026-03-01 | 1 | 1 |
| 043122-044-FR001 | Dama LED Winter Brass Wall Sconce | CAT7 | DAMA | 2026-02-01 | 1 | 1 |
| 043155-044-FR001 | Dama 28In LED Winter Brass Pendant | CAT1 | DAMA | 2025-12-01 | 1 | 1 |
| 043156-044-FR001 | Dama 34In LED Winter Brass Pendant | CAT1 | DAMA | 2026-01-01 | 1 | 1 |
| 043156-044-FR001 | Dama 34In LED Winter Brass Pendant | CAT1 | DAMA | 2026-02-01 | 1 | 1 |
| 043156-044-FR001 | Dama 34In LED Winter Brass Pendant | CAT1 | DAMA | 2026-03-01 | 1 | 1 |
| 043161-044-FR001 | Dama 48In LED Winter Brass Island | CAT9 | DAMA | 2026-02-01 | 1 | 1 |
| 043161-044-FR001 | Dama 48In LED Winter Brass Island | CAT9 | DAMA | 2026-04-01 | 1 | 1 |
| 043162-010-FR001 | Dama 60In LED Chrome Island Light | CAT9 | DAMA | 2026-02-01 | 1 | 1 |
| 043162-010-FR001 | Dama 60In LED Chrome Island Light | CAT9 | DAMA | 2026-04-01 | 3 | 1 |
| 043162-044-FR001 | Dama 60In LED Winter Brass Island | CAT9 | DAMA | 2026-01-01 | 3 | 3 |
| 043162-044-FR001 | Dama 60In LED Winter Brass Island | CAT9 | DAMA | 2026-03-01 | 1 | 1 |
| 043521-014-FR001 | Taglio LED Silver Wall Sconce | CAT7 | COL45 | 2026-02-01 | 1 | 1 |
| 043521-062-FR001 | Taglio LED Brass Wall Sconce | CAT7 | COL45 | 2026-06-01 | 2 | 1 |
| 043621-044-GLMULTI | TINTA WALL SCONCE | CAT7 | TINTA | 2026-01-01 | 24 | 5 |
| 043621-044-GLMULTI | TINTA WALL SCONCE | CAT7 | TINTA | 2026-02-01 | 4 | 2 |
| 043621-044-GLMULTI | TINTA WALL SCONCE | CAT7 | TINTA | 2026-03-01 | 16 | 7 |
| 043621-044-GLMULTI | TINTA WALL SCONCE | CAT7 | TINTA | 2026-04-01 | 1 | 1 |
| 043621-044-GLMULTI | TINTA WALL SCONCE | CAT7 | TINTA | 2026-05-01 | 2 | 2 |
| 043621-044-GLMULTI | TINTA WALL SCONCE | CAT7 | TINTA | 2026-06-01 | 2 | 1 |
| 043621-044-WHITE | Bianca Wall Sconce | CAT7 | COL495 | 2025-12-01 | 2 | 1 |
| 043621-044-WHITE | Bianca Wall Sconce | CAT7 | COL495 | 2026-01-01 | 1 | 1 |
| 043621-044-WHITE | Bianca Wall Sconce | CAT7 | COL495 | 2026-02-01 | 2 | 1 |
| 043670-044-GLMULTI | TINTA 6 LIGHT CHANDELIER | CAT2 | TINTA | 2026-01-01 | 2 | 2 |
| 043670-044-GLMULTI | TINTA 6 LIGHT CHANDELIER | CAT2 | TINTA | 2026-02-01 | 2 | 2 |
| 043670-044-GLMULTI | TINTA 6 LIGHT CHANDELIER | CAT2 | TINTA | 2026-03-01 | 4 | 3 |
| 043670-044-GLMULTI | TINTA 6 LIGHT CHANDELIER | CAT2 | TINTA | 2026-05-01 | 1 | 1 |
| 043670-044-GLMULTI | TINTA 6 LIGHT CHANDELIER | CAT2 | TINTA | 2026-06-01 | 1 | 1 |
| 043670-044-WHITE | Bianca 28 In Chandelier | CAT2 | COL495 | 2026-01-01 | 3 | 1 |
| 043670-044-WHITE | Bianca 28 In Chandelier | CAT2 | COL495 | 2026-03-01 | 1 | 1 |
| 043671-044-GLMULTI | TINTA 8 LIGHT CHANDELIER | CAT2 | TINTA | 2025-12-01 | 1 | 1 |
| 043671-044-GLMULTI | TINTA 8 LIGHT CHANDELIER | CAT2 | TINTA | 2026-01-01 | 2 | 2 |
| 043671-044-GLMULTI | TINTA 8 LIGHT CHANDELIER | CAT2 | TINTA | 2026-02-01 | 1 | 1 |
| 043671-044-GLMULTI | TINTA 8 LIGHT CHANDELIER | CAT2 | TINTA | 2026-03-01 | 2 | 2 |
| 043671-044-GLMULTI | TINTA 8 LIGHT CHANDELIER | CAT2 | TINTA | 2026-04-01 | 1 | 1 |
| 043671-044-WHITE | Bianca 42 In Chandelier | CAT2 | COL495 | 2026-06-01 | 1 | 1 |
| 043672-044-GLMULTI | TINTA 2-TIER CHANDELIER | CAT2 | TINTA | 2026-01-01 | 2 | 2 |
| 043672-044-GLMULTI | TINTA 2-TIER CHANDELIER | CAT2 | TINTA | 2026-02-01 | 1 | 1 |
| 043672-044-GLMULTI | TINTA 2-TIER CHANDELIER | CAT2 | TINTA | 2026-03-01 | 6 | 6 |
| 043672-044-GLMULTI | TINTA 2-TIER CHANDELIER | CAT2 | TINTA | 2026-05-01 | 1 | 1 |
| 043672-044-GLMULTI | TINTA 2-TIER CHANDELIER | CAT2 | TINTA | 2026-06-01 | 1 | 1 |
| 043755-062-FR001M | Allungato 1 LT LED Pendant | CAT1 | COL39 | 2026-03-01 | 1 | 1 |
| 043755-062-FR001M | Allungato 1 LT LED Pendant | CAT1 | COL39 | 2026-06-01 | 1 | 1 |
| 043757-062-FR001M | Allungato 5 LT LED Pendant | CAT1 | COL39 | 2026-03-01 | 1 | 1 |
| 044755-044-FR001 | Rotondo CCT LED Winter Brass Pendant | CAT1 | COL40 | 2026-03-01 | 1 | 1 |
| 044755-044-FR001 | Rotondo CCT LED Winter Brass Pendant | CAT1 | COL40 | 2026-04-01 | 1 | 1 |
| 045241-044-FR001 | ROCHE 18 IN PENDANT | CAT1 | ROCHE | 2026-04-01 | 1 | 1 |
| 045255-044-FR001 | ROCHE 2-TIER PENDANT | CAT1 | ROCHE | 2025-12-01 | 1 | 1 |
| 045255-044-FR001 | ROCHE 2-TIER PENDANT | CAT1 | ROCHE | 2026-02-01 | 1 | 1 |
| 045256-044-FR001 | ROCHE 3-TIER PENDANT | CAT1 | ROCHE | 2026-01-01 | 1 | 1 |
| 045256-044-FR001 | ROCHE 3-TIER PENDANT | CAT1 | ROCHE | 2026-02-01 | 1 | 1 |
| 045256-044-FR001 | ROCHE 3-TIER PENDANT | CAT1 | ROCHE | 2026-04-01 | 1 | 1 |
| 045321-003-FR1VR | Bella Wall Sconce | CAT7 | BELLA | 2026-03-01 | 1 | 1 |
| 045361-003-FR1VR | Bella Island Light | CAT9 | BELLA | 2026-01-01 | 1 | 1 |
| 045456-010-FR001 | Luminoso 31.75-in 14 Light (40-watt) Polished Chrome Chandelier | CAT2 | COL502 | 2026-01-01 | 1 | 1 |
| 045456-010-FR001 | Luminoso 31.75-in 14 Light (40-watt) Polished Chrome Chandelier | CAT2 | COL502 | 2026-02-01 | 2 | 2 |
| 045655-062-FR001 | Bilancia 36-in (21-watt) LED True Brass Chandelier | CAT2 | COL503 | 2026-02-01 | 1 | 1 |
| 045655-062-FR001 | Bilancia 36-in (21-watt) LED True Brass Chandelier | CAT2 | COL503 | 2026-05-01 | 1 | 1 |
| 045656-062-FR001 | Bilancia 48-in (28-watt) LED True Brass Chandelier | CAT2 | COL503 | 2026-02-01 | 2 | 2 |
| 045656-062-FR001 | Bilancia 48-in (28-watt) LED True Brass Chandelier | CAT2 | COL503 | 2026-05-01 | 1 | 1 |
| 045721-071-FR001 | MISTO LED SHORT WALL SCONCE | CAT7 | MISTO | 2026-03-01 | 2 | 1 |
| 045722-071-FR001 | MISTO TALL LED WALL SCONCE | CAT7 | MISTO | 2026-02-01 | 1 | 1 |
| 045755-071-FR001 | MISTO 5 LT LED CHANDELIER | CAT2 | MISTO | 2026-05-01 | 1 | 1 |
| 045755-071-FR001 | MISTO 5 LT LED CHANDELIER | CAT2 | MISTO | 2026-06-01 | 1 | 1 |
| 045756-071-FR001 | MISTO 6 LT LED CHANDELIER | CAT2 | MISTO | 2026-03-01 | 1 | 1 |
| 046022-069-FR001 | CORNA LED WALL SCONCE | CAT7 | CORNA | 2026-04-01 | 1 | 1 |
| 046057-069-FR001 | Corna 2-Tier Led Chandelier | CAT2 | CORNA | 2026-02-01 | 1 | 1 |
| 046176-014-FR001 | PASSO 6 LT SILVER CHANDELIER | CAT2 | PASSO | 2026-04-01 | 1 | 1 |
| 046176-039-FR001 | PASSO 6 LT CHAM GLD CHANDELIER | CAT2 | PASSO | 2026-01-01 | 2 | 2 |
| 046176-039-FR001 | PASSO 6 LT CHAM GLD CHANDELIER | CAT2 | PASSO | 2026-02-01 | 1 | 1 |
| 046176-039-FR001 | PASSO 6 LT CHAM GLD CHANDELIER | CAT2 | PASSO | 2026-05-01 | 1 | 1 |
| 046177-014-FR001 | PASSO 8 LT SILVER CHANDELIER | CAT2 | PASSO | 2026-03-01 | 1 | 1 |
| 046177-039-FR001 | PASSO 8 LT CHAM GLD CHANDELIER | CAT2 | PASSO | 2026-02-01 | 3 | 3 |
| 046178-014-FR001 | PASSO 15 LT SILVER CHANDELIER | CAT2 | PASSO | 2026-04-01 | 1 | 1 |
| 046178-039-FR001 | PASSO 15 LT CHAM GLD CHANDELIE | CAT2 | PASSO | 2026-01-01 | 1 | 1 |
| 046221-073-FR001 | CADERE WALL SCONCE | CAT7 | COL33 | 2026-01-01 | 4 | 1 |
| 046221-073-FR001 | CADERE WALL SCONCE | CAT7 | COL33 | 2026-02-01 | 8 | 4 |
| 046221-073-FR001 | CADERE WALL SCONCE | CAT7 | COL33 | 2026-03-01 | 7 | 3 |
| 046221-073-FR001 | CADERE WALL SCONCE | CAT7 | COL33 | 2026-04-01 | 2 | 1 |
| 046251-073-FR001 | CADERE FOYER LIGHT | CAT4 | COL33 | 2026-01-01 | 3 | 3 |
| 046251-073-FR001 | CADERE FOYER LIGHT | CAT4 | COL33 | 2026-05-01 | 1 | 1 |
| 046255-073-FR001 | CADERE 26 IN CHANDELIER | CAT2 | COL33 | 2025-12-01 | 1 | 1 |
| 046255-073-FR001 | CADERE 26 IN CHANDELIER | CAT2 | COL33 | 2026-01-01 | 2 | 2 |
| 046255-073-FR001 | CADERE 26 IN CHANDELIER | CAT2 | COL33 | 2026-02-01 | 3 | 3 |
| 046255-073-FR001 | CADERE 26 IN CHANDELIER | CAT2 | COL33 | 2026-03-01 | 2 | 2 |
| 046255-073-FR001 | CADERE 26 IN CHANDELIER | CAT2 | COL33 | 2026-04-01 | 3 | 2 |
| 046255-073-FR001 | CADERE 26 IN CHANDELIER | CAT2 | COL33 | 2026-05-01 | 1 | 1 |
| 046256-073-FR001 | CADERE 40 IN CHANDELIER | CAT2 | COL33 | 2025-12-01 | 1 | 1 |
| 046256-073-FR001 | CADERE 40 IN CHANDELIER | CAT2 | COL33 | 2026-01-01 | 6 | 4 |
| 046256-073-FR001 | CADERE 40 IN CHANDELIER | CAT2 | COL33 | 2026-02-01 | 2 | 2 |
| 046256-073-FR001 | CADERE 40 IN CHANDELIER | CAT2 | COL33 | 2026-03-01 | 1 | 1 |
| 046256-073-FR001 | CADERE 40 IN CHANDELIER | CAT2 | COL33 | 2026-04-01 | 1 | 1 |
| 046256-073-FR001 | CADERE 40 IN CHANDELIER | CAT2 | COL33 | 2026-05-01 | 3 | 3 |
| 046261-073-FR001 | CADERE ISLAND LIGHT | CAT9 | COL33 | 2025-12-01 | 1 | 1 |
| 046261-073-FR001 | CADERE ISLAND LIGHT | CAT9 | COL33 | 2026-01-01 | 5 | 3 |
| 046261-073-FR001 | CADERE ISLAND LIGHT | CAT9 | COL33 | 2026-02-01 | 8 | 3 |
| 046261-073-FR001 | CADERE ISLAND LIGHT | CAT9 | COL33 | 2026-04-01 | 6 | 1 |
| 046261-074-FR001 | — | — | — | 2026-04-01 | 1 | 1 |
| 046721-070-FR001 | CHALET WALL SCONCE | CAT7 | COL34 | 2025-12-01 | 1 | 1 |
| 046721-070-FR001 | CHALET WALL SCONCE | CAT7 | COL34 | 2026-01-01 | 1 | 1 |
| 046821-010-FR001 | MOSTRA LED CHROME WALL SCONCE | CAT7 | COL35 | 2026-02-01 | 1 | 1 |
| 046821-010-FR001 | MOSTRA LED CHROME WALL SCONCE | CAT7 | COL35 | 2026-03-01 | 1 | 1 |
| 046821-062-FR001 | MOSTRA LED BRASS WALL SCONCE | CAT7 | COL35 | 2025-12-01 | 2 | 1 |
| 046821-062-FR001 | MOSTRA LED BRASS WALL SCONCE | CAT7 | COL35 | 2026-01-01 | 10 | 3 |
| 046821-062-FR001 | MOSTRA LED BRASS WALL SCONCE | CAT7 | COL35 | 2026-02-01 | 13 | 5 |
| 046821-062-FR001 | MOSTRA LED BRASS WALL SCONCE | CAT7 | COL35 | 2026-03-01 | 1 | 1 |
| 046821-062-FR001 | MOSTRA LED BRASS WALL SCONCE | CAT7 | COL35 | 2026-05-01 | 2 | 1 |
| 047161-010-FR001 | Catene 60-in 7 Light (40-watt) Chrome Linear Pendant | CAT20 | COL36 | 2026-04-01 | 1 | 1 |
| 047321-038-FR001 | Farfalle 8.75-in 2 Light (40-watt) Brushed Champagne Gold Wall Sconce | CAT7 | COL394 | 2026-05-01 | 1 | 1 |
| 047355-038-FR001 | Farfalle 28-in 18 Light (40-watt) Brushed Champagne Gold Chandelier | CAT2 | COL394 | 2026-01-01 | 1 | 1 |
| 047355-038-FR001 | Farfalle 28-in 18 Light (40-watt) Brushed Champagne Gold Chandelier | CAT2 | COL394 | 2026-05-01 | 1 | 1 |
| 047361-038-FR001 | Farfalle 60.5-in 9 Light (40-watt) Brushed Champagne Gold Linear Pendant | CAT20 | COL394 | 2026-01-01 | 4 | 4 |
| 047361-038-FR001 | Farfalle 60.5-in 9 Light (40-watt) Brushed Champagne Gold Linear Pendant | CAT20 | COL394 | 2026-02-01 | 1 | 1 |
| 047361-038-FR001 | Farfalle 60.5-in 9 Light (40-watt) Brushed Champagne Gold Linear Pendant | CAT20 | COL394 | 2026-05-01 | 1 | 1 |
| 047421-062-FR001 | Ore 5-in (8-watt) LED True Brass Wall Sconce | CAT7 | ORE | 2026-02-01 | 2 | 2 |
| 047421-062-FR001 | Ore 5-in (8-watt) LED True Brass Wall Sconce | CAT7 | ORE | 2026-05-01 | 2 | 1 |
| 047611-044-FR001 | Goccia 6.25-in (7-watt) LED Winter Brass Chandelier | CAT2 | COL498 | 2026-01-01 | 3 | 3 |
| 047611-044-FR001 | Goccia 6.25-in (7-watt) LED Winter Brass Chandelier | CAT2 | COL498 | 2026-02-01 | 1 | 1 |
| 047611-044-FR001 | Goccia 6.25-in (7-watt) LED Winter Brass Chandelier | CAT2 | COL498 | 2026-04-01 | 1 | 1 |
| 047652-044-FR001 | Goccia 16.25-in (42-watt) LED Winter Brass Chandelier | CAT2 | COL498 | 2026-01-01 | 3 | 3 |
| 047653-044-FR001 | Goccia 21.75-in (63-watt) LED Winter Brass Chandelier | CAT2 | COL498 | 2026-01-01 | 3 | 3 |
| 047653-044-FR001 | Goccia 21.75-in (63-watt) LED Winter Brass Chandelier | CAT2 | COL498 | 2026-02-01 | 2 | 2 |
| 047653-044-FR001 | Goccia 21.75-in (63-watt) LED Winter Brass Chandelier | CAT2 | COL498 | 2026-05-01 | 3 | 1 |
| 090021-052-FR001 | Arpione Esterno 24" Outdoor Wall Sconce | CAT7 | COL6 | 2026-01-01 | 3 | 2 |
| 090021-052-FR001 | Arpione Esterno 24" Outdoor Wall Sconce | CAT7 | COL6 | 2026-04-01 | 2 | 1 |
| 090021-052-FR001 | Arpione Esterno 24" Outdoor Wall Sconce | CAT7 | COL6 | 2026-05-01 | 4 | 2 |
| 090021-064-FR001 | Arpione Esterno 24" Outdoor Wall Sconce | CAT7 | COL7 | 2026-01-01 | 2 | 1 |
| 090022-064-FR001 | Arpione Esterno 36" Outdoor Wall Sconce | CAT7 | COL7 | 2026-01-01 | 4 | 1 |
| 090222-052-FR001 | Glacier Esterno 32" Outdoor Wall Sconce | CAT7 | COL6 | 2026-03-01 | 1 | 1 |
| 090302-052 | Stainless Steel Mount | CAT10 | COL10 | 2026-01-01 | 4 | 1 |
| 090321-052-FR001 | Tenuta Esterno 20" Outdoor Wall Sconce | CAT7 | COL6 | 2026-01-01 | 3 | 2 |
| 090321-052-FR001 | Tenuta Esterno 20" Outdoor Wall Sconce | CAT7 | COL6 | 2026-02-01 | 4 | 2 |
| 090321-052-FR001 | Tenuta Esterno 20" Outdoor Wall Sconce | CAT7 | COL6 | 2026-05-01 | 4 | 2 |
| 090322-052-FR001 | Tenuta Esterno 30" Outdoor Wall Sconce | CAT7 | COL6 | 2026-01-01 | 3 | 1 |
| 090322-052-FR001 | Tenuta Esterno 30" Outdoor Wall Sconce | CAT7 | COL6 | 2026-02-01 | 2 | 1 |
| 090322-052-FR001 | Tenuta Esterno 30" Outdoor Wall Sconce | CAT7 | COL6 | 2026-03-01 | 4 | 1 |
| 090322-052-FR001 | Tenuta Esterno 30" Outdoor Wall Sconce | CAT7 | COL6 | 2026-05-01 | 4 | 2 |
| 090341-052-FR001 | Tenuta LED Flush Mount | CAT11 | COL6 | 2026-02-01 | 1 | 1 |
| 090421-023-FR001 | Lucca Esterno 30" Outdoor Wall Sconce | CAT7 | COL6 | 2026-01-01 | 9 | 2 |
| 090421-023-FR001 | Lucca Esterno 30" Outdoor Wall Sconce | CAT7 | COL6 | 2026-02-01 | 8 | 2 |
| 090421-023-FR001 | Lucca Esterno 30" Outdoor Wall Sconce | CAT7 | COL6 | 2026-03-01 | 4 | 2 |
| 090421-052-FR001 | Lucca Esterno 30" Outdoor Wall Sconce | CAT7 | COL6 | 2026-01-01 | 6 | 3 |
| 090421-052-FR001 | Lucca Esterno 30" Outdoor Wall Sconce | CAT7 | COL6 | 2026-02-01 | 10 | 1 |
| 090421-052-FR001 | Lucca Esterno 30" Outdoor Wall Sconce | CAT7 | COL6 | 2026-03-01 | 1 | 1 |
| 090520-063-FR001 | Carato Outdoor LED Wall Sconce | CAT34 | COL4 | 2026-02-01 | 1 | 1 |
| 090520-063-FR001 | Carato Outdoor LED Wall Sconce | CAT34 | COL4 | 2026-03-01 | 1 | 1 |
| 090520-063-FR001-J | — | — | — | 2026-05-01 | 12 | 1 |
| 090521-063-FR001 | Carato 2 Lt OD Led Wall Sconce | CAT23 | COL4 | 2026-01-01 | 1 | 1 |
| 090821-063-FR001 | OPPOSTO ESTERNO OD WALL SCONCE | CAT7 | COL6 | 2026-02-01 | 1 | 1 |
| 091121-063-FR001 | RETMO ESTERNO  OD WALL SCONCE | CAT34 | COL6 | 2026-03-01 | 3 | 2 |
| 091321-052-FR001 | LINA ESTERNO SHORT OD WS | CAT34 | COL6 | 2026-05-01 | 2 | 1 |
| 091322-052-FR001 | LINA ESTERNO TALL OD WS | CAT34 | COL6 | 2026-02-01 | 1 | 1 |
| 095501-052-FR001 | Lina Esterno LED Post Mount | CAT10 | COL6 | 2026-01-01 | 4 | 1 |
| 095521-052-FR001 | Lina Esterno 27" Outdoor Wall Sconce | CAT7 | COL6 | 2026-01-01 | 7 | 4 |
| 095521-052-FR001 | Lina Esterno 27" Outdoor Wall Sconce | CAT7 | COL6 | 2026-02-01 | 4 | 3 |
| 095521-052-FR001 | Lina Esterno 27" Outdoor Wall Sconce | CAT7 | COL6 | 2026-03-01 | 7 | 1 |
| 095521-052-FR001 | Lina Esterno 27" Outdoor Wall Sconce | CAT7 | COL6 | 2026-04-01 | 1 | 1 |
| 095521-052-FR001 | Lina Esterno 27" Outdoor Wall Sconce | CAT7 | COL6 | 2026-05-01 | 3 | 2 |
| 095522-052-FR001 | Lina Esterno 38" Outdoor Wall Sconce | CAT7 | COL6 | 2026-01-01 | 7 | 3 |
| 095522-052-FR001 | Lina Esterno 38" Outdoor Wall Sconce | CAT7 | COL6 | 2026-02-01 | 4 | 3 |
| 095522-052-FR001 | Lina Esterno 38" Outdoor Wall Sconce | CAT7 | COL6 | 2026-04-01 | 11 | 1 |
| 095522-052-FR001 | Lina Esterno 38" Outdoor Wall Sconce | CAT7 | COL6 | 2026-05-01 | 2 | 1 |
| 095522-052-FR001 | Lina Esterno 38" Outdoor Wall Sconce | CAT7 | COL6 | 2026-06-01 | 2 | 1 |
| 095523-052-FR001 | Lina Esterno 51" Outdoor Wall Sconce | CAT7 | COL6 | 2026-01-01 | 2 | 1 |
| 095523-052-FR001 | Lina Esterno 51" Outdoor Wall Sconce | CAT7 | COL6 | 2026-03-01 | 2 | 1 |
| 095523-052-FR001 | Lina Esterno 51" Outdoor Wall Sconce | CAT7 | COL6 | 2026-05-01 | 3 | 2 |
| 095523-052-FR001 | Lina Esterno 51" Outdoor Wall Sconce | CAT7 | COL6 | 2026-06-01 | 5 | 1 |
| 095541-052-FR001 | Lina 24" Outdoor Led Flush Mount | CAT11 | COL6 | 2026-04-01 | 2 | 1 |
| 095541-052-FR001 | Lina 24" Outdoor Led Flush Mount | CAT11 | COL6 | 2026-05-01 | 1 | 1 |
| 095542-052-FR001 | Lina 32" Outdoor Flush Mount | CAT11 | COL6 | 2026-01-01 | 2 | 1 |
| 095542-052-FR001 | Lina 32" Outdoor Flush Mount | CAT11 | COL6 | 2026-04-01 | 1 | 1 |
| 099021-063-FR001 | Tappata 24" LED Outdoor Wall Sconce | CAT7 | COL6 | 2026-02-01 | 2 | 2 |
| 099021-063-FR001 | Tappata 24" LED Outdoor Wall Sconce | CAT7 | COL6 | 2026-03-01 | 10 | 4 |
| 099021-063-FR001 | Tappata 24" LED Outdoor Wall Sconce | CAT7 | COL6 | 2026-04-01 | 1 | 1 |
| 099021-063-FR001 | Tappata 24" LED Outdoor Wall Sconce | CAT7 | COL6 | 2026-05-01 | 10 | 2 |
| 099022-063-FR001 | Tappata 34" LED Outdoor Wall Sconce | CAT7 | COL6 | 2026-04-01 | 4 | 1 |
| 099042-052-FR001 | Drita Outdoor LED Wall Sconce | CAT7 | COL6 | 2026-02-01 | 7 | 2 |
| 1100 | — | — | — | 2026-02-01 | 2 | 1 |
| 11191-010-FR001 | Vermeer 2 Light Wall Bracket | CAT14 | COL174 | 2026-01-01 | 2 | 1 |
| 11191-038-FR001 | Vermeer 2 Light Wall Bracket | CAT7 | COL174 | 2025-12-01 | 1 | 1 |
| 11191-038-FR001 | Vermeer 2 Light Wall Bracket | CAT7 | COL174 | 2026-01-01 | 2 | 2 |
| 11191-038-FR001 | Vermeer 2 Light Wall Bracket | CAT7 | COL174 | 2026-03-01 | 2 | 2 |
| 11192-038-FR001 | Vermeer 4 Light Wall Bracket | CAT7 | COL174 | 2026-04-01 | 1 | 1 |
| 11192-038-FR001 | Vermeer 4 Light Wall Bracket | CAT7 | COL174 | 2026-06-01 | 2 | 1 |
| 11193-010-FR001 | Vermeer 4 Light Square Flush Mount | CAT11 | COL174 | 2026-02-01 | 2 | 2 |
| 11193-010-FR001 | Vermeer 4 Light Square Flush Mount | CAT11 | COL174 | 2026-03-01 | 1 | 1 |
| 11194-010-FR001 | Vermeer 6 Light Hex Flush Mount | CAT11 | COL174 | 2026-01-01 | 1 | 1 |
| 11195-010-FR001 | Vermeer 1 Light Mini Pendant | CAT5 | COL174 | 2026-03-01 | 1 | 1 |
| 11195-038-FR001 | Vermeer 1 Light Mini Pendant | CAT5 | COL174 | 2025-12-01 | 1 | 1 |
| 11195-038-FR001 | Vermeer 1 Light Mini Pendant | CAT5 | COL174 | 2026-01-01 | 3 | 2 |
| 11195-038-FR001 | Vermeer 1 Light Mini Pendant | CAT5 | COL174 | 2026-05-01 | 3 | 1 |
| 11196-010-FR001 | Vermeer 21 Inch Square Pendant | CAT1 | COL174 | 2026-02-01 | 1 | 1 |
| 11196-038-FR001 | Vermeer 21 Inch Square Pendant | CAT1 | COL174 | 2026-03-01 | 1 | 1 |
| 11197-038-FR001 | Vermeer 24 Inch Hexagonal Pendant | CAT1 | COL174 | 2025-12-01 | 1 | 1 |
| 11197-038-FR001 | Vermeer 24 Inch Hexagonal Pendant | CAT1 | COL174 | 2026-05-01 | 1 | 1 |
| 11199-010-FR001 | Vermeer 8 Light Island | CAT9 | COL174 | 2026-01-01 | 1 | 1 |
| 11199-038-FR001 | Vermeer 8 Light Island | CAT9 | COL174 | 2026-05-01 | 1 | 1 |
| 11199-038-FR001 | Vermeer 8 Light Island | CAT9 | COL174 | 2026-06-01 | 1 | 1 |
| 11256-028-FR001 | — | — | — | 2025-12-01 | 1 | 1 |
| 11272-010-FR001 | Armanno 2 Light Wall Sconce | CAT7 | COL16 | 2026-02-01 | 1 | 1 |
| 11272-010-FR001 | Armanno 2 Light Wall Sconce | CAT7 | COL16 | 2026-03-01 | 11 | 3 |
| 11276-010-FR001 | Armanno 8 Inch Round Mini Pendant | CAT5 | COL16 | 2025-12-01 | 3 | 2 |
| 11276-010-FR001 | Armanno 8 Inch Round Mini Pendant | CAT5 | COL16 | 2026-01-01 | 2 | 1 |
| 11276-010-FR001 | Armanno 8 Inch Round Mini Pendant | CAT5 | COL16 | 2026-06-01 | 2 | 1 |
| 11426-010-FR001 | Auletta 24 Inch Convertible Pe | CAT14 | COL17 | 2026-05-01 | 1 | 1 |
| 11630-010-FRMULTI | CONSTELLATION COLOR WALL-FLUSH | CAT7 | COL38 | 2026-03-01 | 1 | 1 |
| 11630-018-FR001 | Constellation 3 Light Wall Bracket - Flush Mount | CAT7 | COL19 | 2026-01-01 | 2 | 1 |
| 11630-018-FRMULTI | CONSTELLATION COLORATA WALL-FL | CAT7 | COL38 | 2026-03-01 | 1 | 1 |
| 11630-018-FRMULTI | CONSTELLATION COLORATA WALL-FL | CAT7 | COL38 | 2026-06-01 | 1 | 1 |
| 11631-010-FR001 | Constellation 6 Light Mini Pendant | CAT5 | COL19 | 2026-04-01 | 1 | 1 |
| 11631-010-FR001 | Constellation 6 Light Mini Pendant | CAT5 | COL19 | 2026-05-01 | 2 | 1 |
| 11631-018-FR001 | Constellation 6 Light Mini Pendant | CAT5 | COL19 | 2026-05-01 | 2 | 2 |
| 11632-010-FR001 | Constellation 10 Light Pendant | CAT1 | COL19 | 2026-03-01 | 2 | 2 |
| 11632-010-FR001 | Constellation 10 Light Pendant | CAT1 | COL19 | 2026-04-01 | 1 | 1 |
| 11632-018-FR001 | Constellation 10 Light Pendant | CAT1 | COL19 | 2026-04-01 | 2 | 1 |
| 11632-018-FR001 | Constellation 10 Light Pendant | CAT1 | COL19 | 2026-05-01 | 2 | 2 |
| 11634-010-FR001 | Constellation 30 Light Pendant | CAT1 | COL19 | 2026-04-01 | 2 | 2 |
| 11634-010-FR001 | Constellation 30 Light Pendant | CAT1 | COL19 | 2026-05-01 | 1 | 1 |
| 11634-018-FR001 | Constellation 30 Light Oval Pendant | CAT1 | COL19 | 2026-04-01 | 3 | 1 |
| 11635-018-FR001 | Constellation 30 Light Oval Pendant | CAT1 | COL19 | 2026-01-01 | 2 | 1 |
| 11636-018-FR001 | Constellation 46 Light Oval Pendant | CAT1 | COL19 | 2026-01-01 | 1 | 1 |
| 11636-018-FR001 | Constellation 46 Light Oval Pendant | CAT1 | COL19 | 2026-03-01 | 1 | 1 |
| 11636-018-FRMULTI | CONSTELLATION COLORATA 46LT PE | CAT1 | COL38 | 2025-12-01 | 1 | 1 |
| 11639-010-FR001 | Constellation 50 Light 3 Tier Pendant | CAT1 | COL19 | 2026-01-01 | 1 | 1 |
| 11639-018-FR001 | Constellation 50 Light 3 Tier Pendant | CAT1 | COL19 | 2026-03-01 | 1 | 1 |
| 11639-018-FR001 | Constellation 50 Light 3 Tier Pendant | CAT1 | COL19 | 2026-04-01 | 1 | 1 |
| 11639-018-FR001 | Constellation 50 Light 3 Tier Pendant | CAT1 | COL19 | 2026-06-01 | 1 | 1 |
| 11664-010-FR001 | Milieu Metro 5 Light Flush Mount | CAT11 | COL20 | 2025-12-01 | 1 | 1 |
| 11664-010-FR001 | Milieu Metro 5 Light Flush Mount | CAT11 | COL20 | 2026-01-01 | 3 | 2 |
| 11664-010-FR001 | Milieu Metro 5 Light Flush Mount | CAT11 | COL20 | 2026-04-01 | 2 | 2 |
| 11664-010-FR001 | Milieu Metro 5 Light Flush Mount | CAT11 | COL20 | 2026-05-01 | 1 | 1 |
| 11702-010-FR001 | Rondelle 12 Inch Pendant | CAT1 | COL21 | 2026-01-01 | 3 | 2 |
| 11702-010-FR001 | Rondelle 12 Inch Pendant | CAT1 | COL21 | 2026-02-01 | 2 | 1 |
| 11702-010-FR001 | Rondelle 12 Inch Pendant | CAT1 | COL21 | 2026-04-01 | 2 | 1 |
| 11703-010-FR001 | Rondelle 18 Inch Pendant | CAT1 | COL21 | 2026-02-01 | 1 | 1 |
| 11703-010-FR001 | Rondelle 18 Inch Pendant | CAT1 | COL21 | 2026-03-01 | 2 | 2 |
| 11703-010-FR001 | Rondelle 18 Inch Pendant | CAT1 | COL21 | 2026-04-01 | 3 | 1 |
| 11703-010-FR001 | Rondelle 18 Inch Pendant | CAT1 | COL21 | 2026-05-01 | 1 | 1 |
| 11704-010-FR001 | Rondelle 26 Inch Pendant | CAT1 | COL21 | 2026-01-01 | 2 | 2 |
| 11704-010-FR001 | Rondelle 26 Inch Pendant | CAT1 | COL21 | 2026-02-01 | 3 | 3 |
| 11704-010-FR001 | Rondelle 26 Inch Pendant | CAT1 | COL21 | 2026-03-01 | 6 | 5 |
| 11704-010-FR001 | Rondelle 26 Inch Pendant | CAT1 | COL21 | 2026-04-01 | 7 | 3 |
| 11704-010-FR001 | Rondelle 26 Inch Pendant | CAT1 | COL21 | 2026-05-01 | 1 | 1 |
| 11704-010-FR001-J | — | — | — | 2026-04-01 | 22 | 1 |
| 11705-010-FR001 | Rondelle 35.5 Inch Pendant | CAT1 | COL21 | 2025-12-01 | 1 | 1 |
| 11705-010-FR001 | Rondelle 35.5 Inch Pendant | CAT1 | COL21 | 2026-03-01 | 1 | 1 |
| 11705-010-FR001 | Rondelle 35.5 Inch Pendant | CAT1 | COL21 | 2026-05-01 | 4 | 2 |
| 11705-010-FR001 | Rondelle 35.5 Inch Pendant | CAT1 | COL21 | 2026-06-01 | 1 | 1 |
| 11706-010-FR001 | Rondelle 47 Inch Pendant | CAT1 | COL21 | 2026-02-01 | 1 | 1 |
| 11706-010-FR001 | Rondelle 47 Inch Pendant | CAT1 | COL21 | 2026-04-01 | 1 | 1 |
| 11711-010-FR001 | Quadro 26 Inch Square Pendant | CAT14 | COL24 | 2026-06-01 | 1 | 1 |
| 11713-010-FR001 | Rondelle 60 Inch Pendant | CAT1 | COL21 | 2026-01-01 | 1 | 1 |
| 11720-010-FR001 | Rondelle 2 Tier Pendant (47" + 60") | CAT1 | COL21 | 2026-01-01 | 1 | 1 |
| 11740-010-FR005 | Luxor 16 Inch Pendant | CAT14 | COL573 | 2026-05-01 | 1 | 1 |
| 11761-010-FR104 | Milieu 1 Light Mini Pendant | CAT5 | COL22 | 2026-05-01 | 3 | 1 |
| 11762-010-FR103 | Milieu 1 Light Mini Pendant | CAT5 | COL22 | 2026-06-01 | 2 | 1 |
| 11762-010-FR105 | Milieu 1 Light Mini Pendant | CAT5 | COL22 | 2026-04-01 | 2 | 1 |
| 11762-010-FR1GT | Milieu 1 Light Mini Pendant | CAT5 | COL22 | 2026-05-01 | 1 | 1 |
| 11771-010-FR001 | Rondelle (18 + 26 + 36) Inch 3 Tier Pendant | CAT1 | COL21 | 2026-01-01 | 1 | 1 |
| 11772-010-FR001 | Rondelle (12 + 18 + 26) Inch 3 Tier Pendant | CAT1 | COL21 | 2025-12-01 | 3 | 1 |
| 11777-010-FR001 | Baguette 43 Inch Rectangular 3 Tier Pendant | CAT1 | COL23 | 2026-01-01 | 2 | 1 |
| 11780-010-FR001 | Quadro 35 Inch Square 3 Tier Pendant | CAT1 | COL24 | 2026-06-01 | 1 | 1 |
| 11805-010-FR001 | Ravina 7 Light + LED Convertib | CAT14 | COL25 | 2026-02-01 | 1 | 1 |
| 1305 | — | — | — | 2026-01-01 | 1 | 1 |
| 1851AC/ANTQ | — | — | — | 2026-02-01 | 1 | 1 |
| 2545GB | Foster 16 Inch Flush Mount | CAT14 | COL577 | 2026-03-01 | 2 | 2 |
| 2664PS/1100 | — | — | — | 2026-05-01 | 1 | 1 |
| 2673HB/1100 | Grayson 6 Light Chandelier | CAT14 | COL580 | 2026-03-01 | 1 | 1 |
| 2673HB/1100 | Grayson 6 Light Chandelier | CAT14 | COL580 | 2026-04-01 | 1 | 1 |
| 2763HB | Ashbourne 2 Light ADA Wall Sco | CAT14 | COL581 | 2026-05-01 | 2 | 1 |
| 2763VI | Ashbourne 2 Light ADA Wall Sco | CAT14 | COL581 | 2026-06-01 | 2 | 1 |
| 2891VI | Bexley 1 Light Bath | CAT3 | COL155 | 2025-12-01 | 5 | 1 |
| 2891VI | Bexley 1 Light Bath | CAT3 | COL155 | 2026-01-01 | 2 | 1 |
| 2891VI | Bexley 1 Light Bath | CAT3 | COL155 | 2026-04-01 | 2 | 1 |
| 2891VI | Bexley 1 Light Bath | CAT3 | COL155 | 2026-06-01 | 6 | 2 |
| 2892VI | Bexley 2 Light Bath | CAT3 | COL328 | 2026-01-01 | 1 | 1 |
| 2892VI | Bexley 2 Light Bath | CAT3 | COL328 | 2026-03-01 | 1 | 1 |
| 2893VI | Bexley 3 Light Bath | CAT3 | COL328 | 2026-02-01 | 3 | 2 |
| 2893VI | Bexley 3 Light Bath | CAT3 | COL328 | 2026-03-01 | 2 | 1 |
| 2893VI | Bexley 3 Light Bath | CAT3 | COL328 | 2026-04-01 | 1 | 1 |
| 2893VI | Bexley 3 Light Bath | CAT3 | COL328 | 2026-05-01 | 6 | 3 |
| 2894VI | Bexley 4 Light Bath | CAT3 | COL328 | 2026-02-01 | 3 | 1 |
| 2894VI | Bexley 4 Light Bath | CAT3 | COL328 | 2026-03-01 | 1 | 1 |
| 2911AC | Dover 1 Light Bath | CAT3 | DOVER | 2026-04-01 | 4 | 2 |
| 2911AC | Dover 1 Light Bath | CAT3 | DOVER | 2026-06-01 | 4 | 3 |
| 2912AC | Dover 2 Light Bath | CAT3 | DOVER | 2026-01-01 | 1 | 1 |
| 2912AC | Dover 2 Light Bath | CAT3 | DOVER | 2026-03-01 | 1 | 1 |
| 2912AC | Dover 2 Light Bath | CAT3 | DOVER | 2026-04-01 | 1 | 1 |
| 2912AC | Dover 2 Light Bath | CAT3 | DOVER | 2026-05-01 | 4 | 1 |
| 2912AC | Dover 2 Light Bath | CAT3 | DOVER | 2026-06-01 | 2 | 2 |
| 2913AC | Dover 3 Light Bath | CAT3 | DOVER | 2026-03-01 | 1 | 1 |
| 2914AC | Dover 4 Light Bath | CAT3 | DOVER | 2026-03-01 | 1 | 1 |
| 2914AC | Dover 4 Light Bath | CAT3 | DOVER | 2026-04-01 | 1 | 1 |
| 2914AC | Dover 4 Light Bath | CAT3 | DOVER | 2026-06-01 | 2 | 1 |
| 300440CH | Sharlow 3 Light Semi Flush Mount | CAT6 | COL329 | 2026-02-01 | 1 | 1 |
| 300480CH | Sharlow 5 Light Pendant | CAT1 | COL329 | 2026-01-01 | 1 | 1 |
| 300482CH | Sharlow 5 Light Chandelier | CAT2 | COL329 | 2026-05-01 | 1 | 1 |
| 300483CH | Sharlow 6 Light Pendant | CAT1 | COL329 | 2026-01-01 | 2 | 2 |
| 302350GL | Calistoga 12 Inch Mini Pendant | CAT5 | COL330 | 2025-12-01 | 3 | 1 |
| 302350GL | Calistoga 12 Inch Mini Pendant | CAT5 | COL330 | 2026-01-01 | 14 | 6 |
| 302350GL | Calistoga 12 Inch Mini Pendant | CAT5 | COL330 | 2026-03-01 | 10 | 5 |
| 302350GL | Calistoga 12 Inch Mini Pendant | CAT5 | COL330 | 2026-05-01 | 10 | 5 |
| 302351GL | Calistoga 25 Inch Pendant | CAT1 | COL330 | 2026-01-01 | 4 | 3 |
| 302351GL | Calistoga 25 Inch Pendant | CAT1 | COL330 | 2026-02-01 | 1 | 1 |
| 302351GL | Calistoga 25 Inch Pendant | CAT1 | COL330 | 2026-04-01 | 1 | 1 |
| 302351GL | Calistoga 25 Inch Pendant | CAT1 | COL330 | 2026-06-01 | 1 | 1 |
| 302831VBZ | Regent 1 Light Bath | CAT3 | COL331 | 2026-02-01 | 2 | 2 |
| 302832SN | Regent 2 Light Bath | CAT3 | COL331 | 2026-04-01 | 2 | 1 |
| 302832VBZ | Regent 2 Light Bath | CAT3 | COL331 | 2026-03-01 | 1 | 1 |
| 302833SN | Regent 3 Light Bath | CAT3 | COL331 | 2026-03-01 | 3 | 2 |
| 302834SN | Regent 4 Light Bath | CAT3 | COL331 | 2026-01-01 | 1 | 1 |
| 302834SN | Regent 4 Light Bath | CAT3 | COL331 | 2026-06-01 | 2 | 1 |
| 302835SN | Regent 5 Light Bath | CAT3 | COL331 | 2026-01-01 | 2 | 1 |
| 302835VBZ | Regent 5 Light Bath | CAT3 | COL331 | 2026-01-01 | 1 | 1 |
| 302835VBZ | Regent 5 Light Bath | CAT3 | COL331 | 2026-03-01 | 1 | 1 |
| 302835VBZ | Regent 5 Light Bath | CAT3 | COL331 | 2026-05-01 | 2 | 1 |
| 304534PN | Bianco 4 Light Bath | CAT14 | COL591 | 2026-02-01 | 1 | 1 |
| 304534PN | Bianco 4 Light Bath | CAT14 | COL591 | 2026-04-01 | 1 | 1 |
| 304535PN | Bianco 5 Light Bath | CAT14 | COL591 | 2026-02-01 | 1 | 1 |
| 304821CG | Carrara 1 Light Wall Bracket | CAT7 | COL332 | 2026-02-01 | 1 | 1 |
| 304850CG | Carrara 6 Light Chandelier | CAT2 | COL332 | 2026-02-01 | 2 | 2 |
| 304850CG | Carrara 6 Light Chandelier | CAT2 | COL332 | 2026-05-01 | 1 | 1 |
| 304851CG | Carrara 8 Light Chandelier | CAT2 | COL332 | 2026-01-01 | 1 | 1 |
| 304851CG | Carrara 8 Light Chandelier | CAT2 | COL332 | 2026-02-01 | 1 | 1 |
| 304851CG | Carrara 8 Light Chandelier | CAT2 | COL332 | 2026-05-01 | 1 | 1 |
| 304852CG | Carrara (10+5) Light 2 Tier Chandelier | CAT2 | COL332 | 2026-02-01 | 1 | 1 |
| 304951CG | Lassen 8 Light Chandelier | CAT2 | COL333 | 2026-01-01 | 1 | 1 |
| 304951CG | Lassen 8 Light Chandelier | CAT2 | COL333 | 2026-06-01 | 1 | 1 |
| 305031PN | Greenwich 1 Light Bath | CAT3 | COL334 | 2026-01-01 | 2 | 1 |
| 305031PN | Greenwich 1 Light Bath | CAT3 | COL334 | 2026-03-01 | 4 | 1 |
| 305032PN | Greenwich 2 Light Bath | CAT3 | COL334 | 2026-02-01 | 1 | 1 |
| 305032PN | Greenwich 2 Light Bath | CAT3 | COL334 | 2026-04-01 | 1 | 1 |
| 305033PN | Greenwich 3 Light Bath | CAT3 | COL334 | 2026-01-01 | 1 | 1 |
| 305033PN | Greenwich 3 Light Bath | CAT3 | COL334 | 2026-02-01 | 3 | 2 |
| 305033PN | Greenwich 3 Light Bath | CAT3 | COL334 | 2026-03-01 | 3 | 2 |
| 305033PN | Greenwich 3 Light Bath | CAT3 | COL334 | 2026-05-01 | 2 | 1 |
| 305034PN | Greenwich 4 Light Bath | CAT3 | COL334 | 2026-01-01 | 1 | 1 |
| 305034PN | Greenwich 4 Light Bath | CAT3 | COL334 | 2026-05-01 | 1 | 1 |
| 306433SN | Naples 3 Light Bath | CAT3 | COL335 | 2026-06-01 | 2 | 1 |
| 307533CH | Catalina 3 Light Bath | CAT3 | COL336 | 2026-01-01 | 1 | 1 |
| 307533SN | Catalina 3 Light Bath | CAT3 | COL336 | 2026-01-01 | 1 | 1 |
| 307534SN | Catalina 4 Light Bath | CAT3 | COL336 | 2026-05-01 | 1 | 1 |
| 308420WB | — | — | — | 2026-01-01 | 2 | 1 |
| 308420WB | — | — | — | 2026-02-01 | 3 | 1 |
| 308432WB | Harlowe 2 Light LED Bath | CAT3 | COL337 | 2026-05-01 | 1 | 1 |
| 308433WB | Harlowe 3 Light LED Bath | CAT3 | COL337 | 2025-12-01 | 1 | 1 |
| 308433WB | Harlowe 3 Light LED Bath | CAT3 | COL337 | 2026-03-01 | 1 | 1 |
| 308433WB | Harlowe 3 Light LED Bath | CAT3 | COL337 | 2026-05-01 | 1 | 1 |
| 308433WB | Harlowe 3 Light LED Bath | CAT3 | COL337 | 2026-06-01 | 1 | 1 |
| 308470WB | — | — | — | 2026-04-01 | 1 | 1 |
| 308471WB | — | — | — | 2026-02-01 | 1 | 1 |
| 308471WB | — | — | — | 2026-04-01 | 1 | 1 |
| 308471WB | — | — | — | 2026-05-01 | 1 | 1 |
| 309281VBR | Edgewater LED Bath | CAT3 | COL338 | 2026-05-01 | 2 | 1 |
| 309282VBR | Edgewater LED Bath | CAT3 | COL338 | 2026-02-01 | 1 | 1 |
| 309282VBR | Edgewater LED Bath | CAT3 | COL338 | 2026-04-01 | 1 | 1 |
| 309283VBR | Edgewater LED Bath | CAT3 | COL338 | 2026-03-01 | 2 | 1 |
| 309283VBR | Edgewater LED Bath | CAT3 | COL338 | 2026-04-01 | 2 | 1 |
| 309284EB | Edgewater LED Bath | CAT14 | COL338 | 2026-01-01 | 1 | 1 |
| 309510CH/AMBER | Meteor 1 Light Mini Pendant | CAT5 | COL339 | 2026-02-01 | 3 | 1 |
| 309510CH/AQUA | Meteor 1 Light Mini Pendant | CAT5 | COL339 | 2026-01-01 | 1 | 1 |
| 309510CH/CLEAR | Meteor 1 Light Mini Pendant | CAT5 | COL339 | 2026-02-01 | 4 | 1 |
| 309510CH/CLEAR | Meteor 1 Light Mini Pendant | CAT5 | COL339 | 2026-03-01 | 1 | 1 |
| 309520CH/AMBER | Meteor 1 Light Wall Bracket | CAT7 | COL339 | 2026-01-01 | 1 | 1 |
| 309541CH/CLEAR | Meteor 5 Light Pendant | CAT1 | COL339 | 2026-01-01 | 1 | 1 |
| 309541CH/CLEAR | Meteor 5 Light Pendant | CAT1 | COL339 | 2026-03-01 | 3 | 1 |
| 309542CH/SAPPH | Meteor 3 Light Island | CAT9 | COL339 | 2026-06-01 | 1 | 1 |
| 310410BVB | Milo 1 Light Mini Pendant | CAT5 | MILO | 2026-01-01 | 2 | 1 |
| 310410BVB | Milo 1 Light Mini Pendant | CAT5 | MILO | 2026-02-01 | 2 | 1 |
| 310410BVB | Milo 1 Light Mini Pendant | CAT5 | MILO | 2026-03-01 | 4 | 2 |
| 310410BVB | Milo 1 Light Mini Pendant | CAT5 | MILO | 2026-05-01 | 5 | 2 |
| 310410BVB-J | — | — | — | 2026-05-01 | 10 | 1 |
| 310410SN | Milo 1 Light Mini Pendant | CAT5 | MILO | 2026-02-01 | 2 | 1 |
| 310410WVB | Milo 1 Light Mini Pendant | CAT5 | MILO | 2026-02-01 | 5 | 4 |
| 310422BVB | Milo 2 Light ADA Wall Bracket | CAT7 | MILO | 2025-12-01 | 6 | 2 |
| 310422BVB | Milo 2 Light ADA Wall Bracket | CAT7 | MILO | 2026-01-01 | 18 | 6 |
| 310422BVB | Milo 2 Light ADA Wall Bracket | CAT7 | MILO | 2026-02-01 | 28 | 9 |
| 310422BVB | Milo 2 Light ADA Wall Bracket | CAT7 | MILO | 2026-03-01 | 21 | 7 |
| 310422BVB | Milo 2 Light ADA Wall Bracket | CAT7 | MILO | 2026-04-01 | 13 | 6 |
| 310422BVB | Milo 2 Light ADA Wall Bracket | CAT7 | MILO | 2026-05-01 | 50 | 15 |
| 310422BVB | Milo 2 Light ADA Wall Bracket | CAT7 | MILO | 2026-06-01 | 39 | 8 |
| 310422SN | Milo 2 Light ADA Wall Sconce | CAT12 | MILO | 2025-12-01 | 8 | 3 |
| 310422SN | Milo 2 Light ADA Wall Sconce | CAT12 | MILO | 2026-05-01 | 4 | 3 |
| 310422SN | Milo 2 Light ADA Wall Sconce | CAT12 | MILO | 2026-06-01 | 3 | 2 |
| 310422WVB | Milo 2 Light ADA Wall Bracket | CAT7 | MILO | 2025-12-01 | 7 | 1 |
| 310422WVB | Milo 2 Light ADA Wall Bracket | CAT7 | MILO | 2026-01-01 | 9 | 3 |
| 310422WVB | Milo 2 Light ADA Wall Bracket | CAT7 | MILO | 2026-02-01 | 12 | 5 |
| 310422WVB | Milo 2 Light ADA Wall Bracket | CAT7 | MILO | 2026-03-01 | 6 | 4 |
| 310422WVB | Milo 2 Light ADA Wall Bracket | CAT7 | MILO | 2026-04-01 | 11 | 5 |
| 310422WVB | Milo 2 Light ADA Wall Bracket | CAT7 | MILO | 2026-06-01 | 8 | 3 |
| 310422WVB-J | — | — | — | 2026-03-01 | 143 | 1 |
| 310470BVB | Milo 5 Arm Chandelier | CAT2 | MILO | 2026-03-01 | 1 | 1 |
| 310470WVB | Milo 5 Arm Chandelier | CAT2 | MILO | 2026-06-01 | 2 | 2 |
| 310471BVB | Milo 7 Arm Chandelier | CAT2 | MILO | 2026-02-01 | 1 | 1 |
| 310471BVB | Milo 7 Arm Chandelier | CAT2 | MILO | 2026-06-01 | 1 | 1 |
| 310471WVB | Milo 7 Arm Chandelier | CAT2 | MILO | 2026-01-01 | 1 | 1 |
| 311341PN | Montauk 14 Inch Flush Mount | CAT11 | COL340 | 2026-01-01 | 1 | 1 |
| 311341PN | Montauk 14 Inch Flush Mount | CAT11 | COL340 | 2026-04-01 | 2 | 1 |
| 311342PN | Montauk 16 Inch Flush Mount | CAT11 | COL340 | 2026-03-01 | 1 | 1 |
| 311350PN | Montauk 6.5 Inch Mini Pendant | CAT5 | COL340 | 2026-01-01 | 1 | 1 |
| 311350PN | Montauk 6.5 Inch Mini Pendant | CAT5 | COL340 | 2026-02-01 | 1 | 1 |
| 311353PN | Montauk 14 Inch Pendant | CAT1 | COL340 | 2026-04-01 | 1 | 1 |
| 311632BRB | Malibu 2 Light Bath | CAT14 | COL597 | 2026-06-01 | 1 | 1 |
| 311822SG | Laguna 2 Light ADA Wall Bracket | CAT7 | COL342 | 2025-12-01 | 2 | 1 |
| 311822SG | Laguna 2 Light ADA Wall Bracket | CAT7 | COL342 | 2026-02-01 | 1 | 1 |
| 312131SN | Clearwater 1 Light Bath | CAT3 | COL343 | 2026-02-01 | 2 | 1 |
| 312131SN | Clearwater 1 Light Bath | CAT3 | COL343 | 2026-04-01 | 2 | 1 |
| 312131VBZ | Clearwater 1 Light Bath | CAT3 | COL343 | 2026-03-01 | 2 | 1 |
| 312132VBZ | Clearwater 2 Light Bath | CAT3 | COL343 | 2026-02-01 | 1 | 1 |
| 312132VBZ | Clearwater 2 Light Bath | CAT3 | COL343 | 2026-04-01 | 2 | 2 |
| 312132VBZ | Clearwater 2 Light Bath | CAT3 | COL343 | 2026-06-01 | 1 | 1 |
| 312133SN | Clearwater 3 Light Bath | CAT3 | COL343 | 2026-06-01 | 1 | 1 |
| 312133VBZ | Clearwater 3 Light Bath | CAT3 | COL343 | 2026-02-01 | 1 | 1 |
| 312133VBZ | Clearwater 3 Light Bath | CAT3 | COL343 | 2026-03-01 | 2 | 1 |
| 312134VBZ | Clearwater 4 Light Bath | CAT3 | COL343 | 2026-02-01 | 1 | 1 |
| 312135VBZ | Clearwater 5 Light Bath | CAT3 | COL343 | 2026-06-01 | 1 | 1 |
| 312420RG | Avalon 2 Light ADA Wall Bracket | CAT7 | COL344 | 2026-01-01 | 1 | 1 |
| 312421RG | Avalon 2 Light ADA Wall Bracket | CAT7 | COL344 | 2026-01-01 | 1 | 1 |
| 312520PN | Bradbury 1 Light ADA Wall Sconce | CAT7 | COL345 | 2026-01-01 | 7 | 3 |
| 312520PN | Bradbury 1 Light ADA Wall Sconce | CAT7 | COL345 | 2026-02-01 | 2 | 1 |
| 312520PN | Bradbury 1 Light ADA Wall Sconce | CAT7 | COL345 | 2026-04-01 | 2 | 1 |
| 312540PN | Bradbury 15 Inch Flush Mount | CAT11 | COL345 | 2026-01-01 | 1 | 1 |
| 312540PN | Bradbury 15 Inch Flush Mount | CAT11 | COL345 | 2026-02-01 | 1 | 1 |
| 312540PN | Bradbury 15 Inch Flush Mount | CAT11 | COL345 | 2026-03-01 | 1 | 1 |
| 312550PN | Bradbury 9 Inch Mini Pendant | CAT5 | COL345 | 2026-02-01 | 3 | 2 |
| 312551PN | Bradbury 15 Inch Pendant | CAT1 | COL345 | 2025-12-01 | 2 | 1 |
| 312551PN | Bradbury 15 Inch Pendant | CAT1 | COL345 | 2026-02-01 | 4 | 2 |
| 312551PN | Bradbury 15 Inch Pendant | CAT1 | COL345 | 2026-03-01 | 1 | 1 |
| 312551PN | Bradbury 15 Inch Pendant | CAT1 | COL345 | 2026-04-01 | 3 | 2 |
| 312551PN | Bradbury 15 Inch Pendant | CAT1 | COL345 | 2026-05-01 | 1 | 1 |
| 312621CH | Bombay 2 Light ADA Wall Bracket | CAT7 | COL346 | 2026-03-01 | 1 | 1 |
| 312621CH | Bombay 2 Light ADA Wall Bracket | CAT7 | COL346 | 2026-04-01 | 2 | 1 |
| 313033EB | Vero 3 Light Bath | CAT3 | COL347 | 2026-06-01 | 1 | 1 |
| 313033SN | Vero 3 Light Bath | CAT3 | COL347 | 2026-04-01 | 1 | 1 |
| 313034SN | Vero 4 Light Bath | CAT3 | COL347 | 2026-01-01 | 1 | 1 |
| 313034SN | Vero 4 Light Bath | CAT3 | COL347 | 2026-03-01 | 1 | 1 |
| 313232BBN | Meridian 2 Light Bath | CAT14 | COL428 | 2026-06-01 | 4 | 1 |
| 313233BBN | Meridian 3 Light Bath | CAT14 | COL428 | 2026-06-01 | 2 | 1 |
| 313531BRB | Destin 1 Light Bath | CAT3 | COL348 | 2026-02-01 | 1 | 1 |
| 313532BRB | Destin 2 Light Bath | CAT3 | COL348 | 2026-01-01 | 1 | 1 |
| 313532BRB | Destin 2 Light Bath | CAT3 | COL348 | 2026-02-01 | 1 | 1 |
| 313532BRB | Destin 2 Light Bath | CAT3 | COL348 | 2026-05-01 | 2 | 1 |
| 313533BRB | Destin 3 Light Bath | CAT3 | COL348 | 2026-02-01 | 2 | 1 |
| 313533BRB | Destin 3 Light Bath | CAT3 | COL348 | 2026-04-01 | 1 | 1 |
| 313533CH | Destin 3 Light Bath | CAT3 | COL348 | 2026-01-01 | 1 | 1 |
| 313534BRB | Destin 4 Light Bath | CAT3 | COL348 | 2026-01-01 | 2 | 1 |
| 313534BRB | Destin 4 Light Bath | CAT3 | COL348 | 2026-02-01 | 2 | 1 |
| 313534BRB | Destin 4 Light Bath | CAT3 | COL348 | 2026-04-01 | 2 | 1 |
| 313534CH | Destin 4 Light Bath | CAT3 | COL348 | 2026-02-01 | 1 | 1 |
| 313733CH | South Bay 3 Light Bath | CAT3 | COL349 | 2026-02-01 | 2 | 2 |
| 313733SN | South Bay 3 Light Bath | CAT3 | COL349 | 2026-02-01 | 1 | 1 |
| 313733SN | South Bay 3 Light Bath | CAT3 | COL349 | 2026-04-01 | 1 | 1 |
| 313734SN | South Bay 4 Light Bath | CAT3 | COL349 | 2026-01-01 | 1 | 1 |
| 313734SN | South Bay 4 Light Bath | CAT3 | COL349 | 2026-02-01 | 1 | 1 |
| 313734SN | South Bay 4 Light Bath | CAT3 | COL349 | 2026-04-01 | 2 | 1 |
| 313931PN | Avanti 1 Light Bath | CAT14 | COL603 | 2026-02-01 | 2 | 1 |
| 313931PN | Avanti 1 Light Bath | CAT14 | COL603 | 2026-03-01 | 2 | 1 |
| 313932PN | Avanti 2 Light Bath | CAT14 | COL603 | 2026-02-01 | 1 | 1 |
| 315031SN | Corona 1 Light Bath | CAT3 | COL350 | 2025-12-01 | 1 | 1 |
| 315031SN | Corona 1 Light Bath | CAT3 | COL350 | 2026-02-01 | 2 | 1 |
| 315031SN | Corona 1 Light Bath | CAT3 | COL350 | 2026-03-01 | 2 | 1 |
| 315031SN | Corona 1 Light Bath | CAT3 | COL350 | 2026-06-01 | 3 | 1 |
| 315032CH | Corona 2 Light Bath | CAT3 | COL350 | 2026-04-01 | 1 | 1 |
| 315033CH | Corona 3 Light Bath | CAT3 | COL350 | 2026-02-01 | 1 | 1 |
| 315033SN | Corona 3 Light Bath | CAT3 | COL350 | 2026-01-01 | 2 | 1 |
| 315033SN | Corona 3 Light Bath | CAT3 | COL350 | 2026-02-01 | 3 | 2 |
| 315033SN | Corona 3 Light Bath | CAT3 | COL350 | 2026-03-01 | 3 | 2 |
| 315034CH | Corona 4 Light Bath | CAT3 | COL350 | 2026-02-01 | 2 | 1 |
| 315035SN | Corona 5 Light Bath | CAT3 | COL350 | 2026-01-01 | 1 | 1 |
| 315131SN | Galvaston 1 Light Bath | CAT3 | COL351 | 2026-01-01 | 1 | 1 |
| 315131SN | Galvaston 1 Light Bath | CAT3 | COL351 | 2026-04-01 | 2 | 1 |
| 315132SN | Galvaston 2 Light Bath | CAT3 | COL351 | 2026-01-01 | 1 | 1 |
| 315132SN | Galvaston 2 Light Bath | CAT3 | COL351 | 2026-02-01 | 1 | 1 |
| 315132SN | Galvaston 2 Light Bath | CAT3 | COL351 | 2026-05-01 | 2 | 1 |
| 315133SN | Galvaston 3 Light Bath | CAT3 | COL351 | 2026-01-01 | 1 | 1 |
| 315133SN | Galvaston 3 Light Bath | CAT3 | COL351 | 2026-02-01 | 1 | 1 |
| 315133SN | Galvaston 3 Light Bath | CAT3 | COL351 | 2026-05-01 | 1 | 1 |
| 315134PN | Galvaston 4 Light Bath | CAT3 | COL351 | 2026-05-01 | 1 | 1 |
| 315231CH | Arcata 1 Light Bath | CAT3 | COL352 | 2026-02-01 | 1 | 1 |
| 315233CH | Arcata 3 Light Bath | CAT3 | COL352 | 2026-04-01 | 2 | 1 |
| 315234CH | Arcata 4 Light Bath | CAT3 | COL352 | 2026-03-01 | 1 | 1 |
| 315410BPN | Cameo 1 Light Mini Pendant | CAT5 | COL353 | 2025-12-01 | 1 | 1 |
| 315440BBB | Cameo 4 Light Semi Flush Mount | CAT14 | COL353 | 2026-02-01 | 1 | 1 |
| 315531CH | Willow 1 Light Bath | CAT3 | COL354 | 2026-05-01 | 4 | 2 |
| 315531SN | Willow 1 Light Bath | CAT3 | COL354 | 2026-03-01 | 2 | 1 |
| 315531SN | Willow 1 Light Bath | CAT3 | COL354 | 2026-05-01 | 2 | 1 |
| 315531SN | Willow 1 Light Bath | CAT3 | COL354 | 2026-06-01 | 1 | 1 |
| 315532CH | Willow 2 Light Bath | CAT3 | COL354 | 2026-01-01 | 2 | 1 |
| 315532CH | Willow 2 Light Bath | CAT3 | COL354 | 2026-02-01 | 2 | 1 |
| 315532SN | Willow 2 Light Bath | CAT3 | COL354 | 2025-12-01 | 2 | 2 |
| 315532SN | Willow 2 Light Bath | CAT3 | COL354 | 2026-01-01 | 3 | 2 |
| 315532SN | Willow 2 Light Bath | CAT3 | COL354 | 2026-02-01 | 1 | 1 |
| 315532SN | Willow 2 Light Bath | CAT3 | COL354 | 2026-03-01 | 1 | 1 |
| 315532SN | Willow 2 Light Bath | CAT3 | COL354 | 2026-06-01 | 1 | 1 |
| 315533CH | Willow 3 Light Bath | CAT3 | COL354 | 2026-01-01 | 2 | 1 |
| 315533CH | Willow 3 Light Bath | CAT3 | COL354 | 2026-02-01 | 2 | 2 |
| 315533CH | Willow 3 Light Bath | CAT3 | COL354 | 2026-03-01 | 4 | 3 |
| 315533CH | Willow 3 Light Bath | CAT3 | COL354 | 2026-04-01 | 2 | 2 |
| 315533SN | Willow 3 Light Bath | CAT3 | COL354 | 2025-12-01 | 1 | 1 |
| 315533SN | Willow 3 Light Bath | CAT3 | COL354 | 2026-02-01 | 2 | 2 |
| 315533SN | Willow 3 Light Bath | CAT3 | COL354 | 2026-03-01 | 3 | 2 |
| 315533SN | Willow 3 Light Bath | CAT3 | COL354 | 2026-04-01 | 10 | 6 |
| 315533SN | Willow 3 Light Bath | CAT3 | COL354 | 2026-05-01 | 1 | 1 |
| 315533SN | Willow 3 Light Bath | CAT3 | COL354 | 2026-06-01 | 2 | 2 |
| 315534CH | Willow 4 Light Bath | CAT3 | COL354 | 2025-12-01 | 1 | 1 |
| 315534CH | Willow 4 Light Bath | CAT3 | COL354 | 2026-01-01 | 1 | 1 |
| 315534CH | Willow 4 Light Bath | CAT3 | COL354 | 2026-04-01 | 1 | 1 |
| 315534CH | Willow 4 Light Bath | CAT3 | COL354 | 2026-05-01 | 1 | 1 |
| 315534CH | Willow 4 Light Bath | CAT3 | COL354 | 2026-06-01 | 1 | 1 |
| 315534SN | Willow 4 Light Bath | CAT3 | COL354 | 2026-02-01 | 4 | 2 |
| 315534SN | Willow 4 Light Bath | CAT3 | COL354 | 2026-03-01 | 2 | 2 |
| 315534SN | Willow 4 Light Bath | CAT3 | COL354 | 2026-04-01 | 3 | 3 |
| 315534SN | Willow 4 Light Bath | CAT3 | COL354 | 2026-05-01 | 1 | 1 |
| 315534SN | Willow 4 Light Bath | CAT3 | COL354 | 2026-06-01 | 1 | 1 |
| 315922NRB | Aurora 2 Light Wall Bracket | CAT7 | COL355 | 2026-02-01 | 3 | 1 |
| 315922NRB | Aurora 2 Light Wall Bracket | CAT7 | COL355 | 2026-03-01 | 6 | 3 |
| 315922NRB | Aurora 2 Light Wall Bracket | CAT7 | COL355 | 2026-04-01 | 5 | 2 |
| 315922NRB | Aurora 2 Light Wall Bracket | CAT7 | COL355 | 2026-05-01 | 20 | 8 |
| 315922NRB | Aurora 2 Light Wall Bracket | CAT7 | COL355 | 2026-06-01 | 2 | 1 |
| 315940NRB | Aurora 14 Inch Flush Mount | CAT11 | COL355 | 2026-01-01 | 2 | 1 |
| 315940NRB | Aurora 14 Inch Flush Mount | CAT11 | COL355 | 2026-02-01 | 5 | 4 |
| 315940NRB | Aurora 14 Inch Flush Mount | CAT11 | COL355 | 2026-03-01 | 3 | 3 |
| 315940NRB | Aurora 14 Inch Flush Mount | CAT11 | COL355 | 2026-04-01 | 2 | 2 |
| 315940NRB | Aurora 14 Inch Flush Mount | CAT11 | COL355 | 2026-05-01 | 4 | 3 |
| 315940NRB | Aurora 14 Inch Flush Mount | CAT11 | COL355 | 2026-06-01 | 1 | 1 |
| 315950NRB | Aurora 6 Light Large Foyer | CAT4 | COL355 | 2026-02-01 | 1 | 1 |
| 315950NRB | Aurora 6 Light Large Foyer | CAT4 | COL355 | 2026-03-01 | 1 | 1 |
| 315951NRB | Aurora 26 Inch Pendant | CAT1 | COL355 | 2025-12-01 | 3 | 2 |
| 315951NRB | Aurora 26 Inch Pendant | CAT1 | COL355 | 2026-01-01 | 15 | 4 |
| 315951NRB | Aurora 26 Inch Pendant | CAT1 | COL355 | 2026-02-01 | 8 | 4 |
| 315951NRB | Aurora 26 Inch Pendant | CAT1 | COL355 | 2026-03-01 | 3 | 3 |
| 315951NRB | Aurora 26 Inch Pendant | CAT1 | COL355 | 2026-04-01 | 6 | 4 |
| 315951NRB | Aurora 26 Inch Pendant | CAT1 | COL355 | 2026-05-01 | 13 | 7 |
| 315951NRB | Aurora 26 Inch Pendant | CAT1 | COL355 | 2026-06-01 | 4 | 2 |
| 315952NRB | Aurora 32 Inch Pendant | CAT1 | COL355 | 2025-12-01 | 7 | 2 |
| 315952NRB | Aurora 32 Inch Pendant | CAT1 | COL355 | 2026-02-01 | 1 | 1 |
| 315952NRB | Aurora 32 Inch Pendant | CAT1 | COL355 | 2026-04-01 | 2 | 2 |
| 315952NRB | Aurora 32 Inch Pendant | CAT1 | COL355 | 2026-05-01 | 1 | 1 |
| 316331GN | Weston 1 Light Bath | CAT3 | COL356 | 2026-02-01 | 3 | 2 |
| 316332GN | Weston 2 Light Bath | CAT3 | COL356 | 2026-03-01 | 1 | 1 |
| 316333GN | Weston 3 Light Bath | CAT3 | COL356 | 2026-01-01 | 2 | 1 |
| 316333GN | Weston 3 Light Bath | CAT3 | COL356 | 2026-04-01 | 1 | 1 |
| 316335GN | Weston 5 Light Bath | CAT3 | COL356 | 2026-01-01 | 1 | 1 |
| 316432BM | Rhapsody 26 Inch ADA LED Bath | CAT3 | COL357 | 2026-02-01 | 2 | 1 |
| 316432BM | Rhapsody 26 Inch ADA LED Bath | CAT3 | COL357 | 2026-03-01 | 2 | 1 |
| 316432BM | Rhapsody 26 Inch ADA LED Bath | CAT3 | COL357 | 2026-04-01 | 5 | 1 |
| 316432BM | Rhapsody 26 Inch ADA LED Bath | CAT3 | COL357 | 2026-05-01 | 2 | 1 |
| 316433BM | Rhapsody 34 Inch ADA LED Bath | CAT3 | COL357 | 2026-04-01 | 1 | 1 |
| 3164TO | — | — | — | 2026-02-01 | 1 | 1 |
| 316531SN | Eaton 1 Light Bath | CAT3 | EATON | 2026-02-01 | 2 | 2 |
| 316531SN | Eaton 1 Light Bath | CAT3 | EATON | 2026-03-01 | 1 | 1 |
| 316531SN | Eaton 1 Light Bath | CAT3 | EATON | 2026-04-01 | 1 | 1 |
| 316532SN | Eaton 2 Light Bath | CAT3 | EATON | 2026-05-01 | 2 | 1 |
| 316533SN | Eaton 3 Light Bath | CAT3 | EATON | 2026-04-01 | 2 | 1 |
| 316533SN | Eaton 3 Light Bath | CAT3 | EATON | 2026-06-01 | 4 | 1 |
| 316534SN | Eaton 4 Light Bath | CAT3 | EATON | 2025-12-01 | 1 | 1 |
| 316534SN | Eaton 4 Light Bath | CAT3 | EATON | 2026-06-01 | 1 | 1 |
| 316535SN | Eaton 5 Light Bath | CAT3 | EATON | 2025-12-01 | 1 | 1 |
| 316731PN | Victoria 1 Light Bath | CAT3 | COL358 | 2026-02-01 | 1 | 1 |
| 316731PN | Victoria 1 Light Bath | CAT3 | COL358 | 2026-03-01 | 2 | 2 |
| 316732PN | Victoria 2 Light Bath | CAT3 | COL358 | 2026-03-01 | 2 | 1 |
| 316733PN | Victoria 3 Light Bath | CAT3 | COL358 | 2026-01-01 | 4 | 2 |
| 316733PN | Victoria 3 Light Bath | CAT3 | COL358 | 2026-02-01 | 5 | 3 |
| 316733PN | Victoria 3 Light Bath | CAT3 | COL358 | 2026-03-01 | 2 | 2 |
| 316733PN | Victoria 3 Light Bath | CAT3 | COL358 | 2026-05-01 | 1 | 1 |
| 316734PN | Victoria 4 Light Bath | CAT3 | COL358 | 2026-05-01 | 1 | 1 |
| 316735PN | Victoria 5 Light Bath | CAT3 | COL358 | 2026-06-01 | 1 | 1 |
| 3172TO/ALAB | — | — | — | 2026-06-01 | 2 | 1 |
| 3493BA | Vine 12 Light Chandelier | CAT14 | COL575 | 2026-01-01 | 2 | 1 |
| 3496BA/7256 | — | — | — | 2026-01-01 | 4 | 3 |
| 3496BA/7256 | — | — | — | 2026-04-01 | 2 | 1 |
| 3523BA/1255 | — | — | — | 2026-03-01 | 1 | 1 |
| 390450DB | Giada 1 Light Mini Pendant | CAT5 | GIADA | 2026-02-01 | 1 | 1 |
| 390450DB | Giada 1 Light Mini Pendant | CAT5 | GIADA | 2026-03-01 | 1 | 1 |
| 390450DB | Giada 1 Light Mini Pendant | CAT5 | GIADA | 2026-04-01 | 2 | 1 |
| 390450DB | Giada 1 Light Mini Pendant | CAT5 | GIADA | 2026-05-01 | 1 | 1 |
| 390450SL | Giada 1 Light Mini Pendant | CAT5 | GIADA | 2026-01-01 | 3 | 1 |
| 390452SL | Giada 27 Inch Pendant | CAT1 | GIADA | 2026-05-01 | 1 | 1 |
| 390454DB | Giada 30 Inch Pendant | CAT1 | GIADA | 2025-12-01 | 1 | 1 |
| 390465DB | Giada 37 Inch Island | CAT9 | GIADA | 2026-01-01 | 1 | 1 |
| 390465DB | Giada 37 Inch Island | CAT9 | GIADA | 2026-02-01 | 2 | 2 |
| 400620MZ | Ronan Wall Pocket | CAT34 | RONAN | 2026-01-01 | 1 | 1 |
| 400620MZ | Ronan Wall Pocket | CAT34 | RONAN | 2026-02-01 | 2 | 1 |
| 400621BD | Ronan Small Wall Bracket | CAT34 | RONAN | 2026-01-01 | 2 | 1 |
| 400622MZ | Ronan Medium Wall Bracket | CAT34 | RONAN | 2026-02-01 | 2 | 1 |
| 400622MZ | Ronan Medium Wall Bracket | CAT34 | RONAN | 2026-05-01 | 3 | 1 |
| 400622MZ | Ronan Medium Wall Bracket | CAT34 | RONAN | 2026-06-01 | 1 | 1 |
| 400650MZ | Ronan Small Hanging Lantern | CAT15 | RONAN | 2026-01-01 | 2 | 1 |
| 400650MZ | Ronan Small Hanging Lantern | CAT15 | RONAN | 2026-02-01 | 1 | 1 |
| 400650MZ | Ronan Small Hanging Lantern | CAT15 | RONAN | 2026-03-01 | 1 | 1 |
| 400650MZ | Ronan Small Hanging Lantern | CAT15 | RONAN | 2026-04-01 | 1 | 1 |
| 400650MZ | Ronan Small Hanging Lantern | CAT15 | RONAN | 2026-06-01 | 1 | 1 |
| 400651MZ | Ronan Medium Hanging Lantern | CAT15 | RONAN | 2025-12-01 | 1 | 1 |
| 400651MZ | Ronan Medium Hanging Lantern | CAT15 | RONAN | 2026-02-01 | 1 | 1 |
| 400651MZ | Ronan Medium Hanging Lantern | CAT15 | RONAN | 2026-04-01 | 3 | 1 |
| 400651MZ | Ronan Medium Hanging Lantern | CAT15 | RONAN | 2026-05-01 | 3 | 1 |
| 401921MB | Chrysler  20" Outdoor Wall Sconce | CAT7 | COL359 | 2026-01-01 | 2 | 1 |
| 401921MB | Chrysler  20" Outdoor Wall Sconce | CAT7 | COL359 | 2026-02-01 | 1 | 1 |
| 401921MB | Chrysler  20" Outdoor Wall Sconce | CAT7 | COL359 | 2026-05-01 | 1 | 1 |
| 401922MB | Chrysler  32" Outdoor Wall Sconce | CAT7 | COL359 | 2026-03-01 | 1 | 1 |
| 401922MB | Chrysler  32" Outdoor Wall Sconce | CAT7 | COL359 | 2026-06-01 | 1 | 1 |
| 403800CP | Chester Large Post - Pier Mount | CAT10 | COL360 | 2026-04-01 | 2 | 1 |
| 403820CP | Chester Small Wall Bracket | CAT34 | COL360 | 2026-03-01 | 2 | 1 |
| 403820CP | Chester Small Wall Bracket | CAT34 | COL360 | 2026-04-01 | 3 | 2 |
| 403820CP | Chester Small Wall Bracket | CAT34 | COL360 | 2026-06-01 | 1 | 1 |
| 403821CP | Chester Large Wall Bracket | CAT34 | COL360 | 2026-03-01 | 1 | 1 |
| 403822CP | Chester Long Wall Bracket | CAT34 | COL360 | 2026-01-01 | 2 | 1 |
| 403822CP | Chester Long Wall Bracket | CAT34 | COL360 | 2026-03-01 | 1 | 1 |
| 403822CP | Chester Long Wall Bracket | CAT34 | COL360 | 2026-06-01 | 11 | 2 |
| 403850CP | Chester Large Pendant | CAT15 | COL360 | 2026-06-01 | 2 | 2 |
| 404121AI | Saddlebrook 2 Light Medium Wal | CAT14 | COL614 | 2026-05-01 | 1 | 1 |
| 404150AI | Saddlebrook Large Hanging Lant | CAT14 | COL614 | 2026-03-01 | 1 | 1 |
| 404250AGB | Monterey Large Hanging Lantern | CAT14 | COL615 | 2026-05-01 | 1 | 1 |
| 404422FG | Belmont Large LED Wall Bracket | CAT34 | COL361 | 2026-01-01 | 2 | 1 |
| 404422FG | Belmont Large LED Wall Bracket | CAT34 | COL361 | 2026-02-01 | 1 | 1 |
| 404451FG | Belmont 19 Inch Outdoor Foyer | CAT16 | COL362 | 2026-04-01 | 1 | 1 |
| 404452FG | Belmont 28 Inch Outdoor Pendant | CAT16 | COL362 | 2026-01-01 | 1 | 1 |
| 404452FG | Belmont 28 Inch Outdoor Pendant | CAT16 | COL362 | 2026-02-01 | 2 | 2 |
| 404452FG | Belmont 28 Inch Outdoor Pendant | CAT16 | COL362 | 2026-03-01 | 1 | 1 |
| 404452FG | Belmont 28 Inch Outdoor Pendant | CAT16 | COL362 | 2026-04-01 | 1 | 1 |
| 404452FG | Belmont 28 Inch Outdoor Pendant | CAT16 | COL362 | 2026-05-01 | 1 | 1 |
| 404500AI | Lakewood Large Post Mount | CAT10 | COL363 | 2026-02-01 | 1 | 1 |
| 404521AI | Lakewood 3 Light Medium Wall Bracket | CAT34 | COL363 | 2026-01-01 | 2 | 1 |
| 404522AI | Lakewood 4 Light Medium Wall Bracket | CAT34 | COL363 | 2026-02-01 | 1 | 1 |
| 404651FG | Harper 25 Inch Outdoor Pendant | CAT16 | COL364 | 2026-01-01 | 1 | 1 |
| 404651FG | Harper 25 Inch Outdoor Pendant | CAT16 | COL364 | 2026-02-01 | 1 | 1 |
| 404651FG | Harper 25 Inch Outdoor Pendant | CAT16 | COL364 | 2026-03-01 | 2 | 1 |
| 404651FG | Harper 25 Inch Outdoor Pendant | CAT16 | COL364 | 2026-04-01 | 2 | 1 |
| 404651FG | Harper 25 Inch Outdoor Pendant | CAT16 | COL364 | 2026-05-01 | 1 | 1 |
| 404670FG | Harper 5 Light Outdoor Chandelier | CAT16 | COL364 | 2025-12-01 | 1 | 1 |
| 404670FG | Harper 5 Light Outdoor Chandelier | CAT16 | COL364 | 2026-02-01 | 1 | 1 |
| 404670FG | Harper 5 Light Outdoor Chandelier | CAT16 | COL364 | 2026-04-01 | 1 | 1 |
| 404670FG | Harper 5 Light Outdoor Chandelier | CAT16 | COL364 | 2026-05-01 | 1 | 1 |
| 404750NI | Ludlow 24 Inch Pendant | CAT14 | COL617 | 2026-03-01 | 1 | 1 |
| 404850CM | Emilia 12 Inch Pendant | CAT16 | COL365 | 2026-01-01 | 2 | 1 |
| 404850CM | Emilia 12 Inch Pendant | CAT16 | COL365 | 2026-04-01 | 1 | 1 |
| 404921MB | Drew Short ADA LED Wall Sconce | CAT34 | COL366 | 2026-02-01 | 3 | 1 |
| 404921MB | Drew Short ADA LED Wall Sconce | CAT34 | COL366 | 2026-03-01 | 4 | 1 |
| 404922MB | Drew Tall ADA LED Wall Sconce | CAT34 | COL366 | 2026-02-01 | 2 | 1 |
| 404922MB | Drew Tall ADA LED Wall Sconce | CAT34 | COL366 | 2026-03-01 | 3 | 1 |
| 404922MB | Drew Tall ADA LED Wall Sconce | CAT34 | COL366 | 2026-04-01 | 2 | 1 |
| 404924MB | Drew Extra Tall LED Outdoor Sconce | CAT7 | DREW | 2026-02-01 | 1 | 1 |
| 405021MB | Eames Short ADA LED Wall Sconce | CAT34 | COL367 | 2026-04-01 | 7 | 2 |
| 405022MB | Eames Tall ADA LED Wall Sconce | CAT34 | COL367 | 2026-02-01 | 1 | 1 |
| 405221MB | Optika Small LED Wall Sconce | CAT7 | COL369 | 2026-04-01 | 1 | 1 |
| 405520BSG | Ashland Small Wall Sconce | CAT34 | COL371 | 2025-12-01 | 3 | 1 |
| 405520BSG | Ashland Small Wall Sconce | CAT34 | COL371 | 2026-01-01 | 2 | 1 |
| 405520BSG | Ashland Small Wall Sconce | CAT34 | COL371 | 2026-03-01 | 2 | 1 |
| 405520BSG | Ashland Small Wall Sconce | CAT34 | COL371 | 2026-05-01 | 2 | 1 |
| 405521BSG | Ashland Medium Wall Sconce | CAT34 | COL371 | 2025-12-01 | 5 | 1 |
| 405521BSG | Ashland Medium Wall Sconce | CAT34 | COL371 | 2026-01-01 | 5 | 4 |
| 405521BSG | Ashland Medium Wall Sconce | CAT34 | COL371 | 2026-02-01 | 3 | 1 |
| 405521BSG | Ashland Medium Wall Sconce | CAT34 | COL371 | 2026-03-01 | 6 | 3 |
| 405521BSG | Ashland Medium Wall Sconce | CAT34 | COL371 | 2026-04-01 | 2 | 1 |
| 405521BSG | Ashland Medium Wall Sconce | CAT34 | COL371 | 2026-06-01 | 2 | 1 |
| 405522BSG | Ashland Large Wall Sconce | CAT34 | COL371 | 2025-12-01 | 2 | 1 |
| 405522BSG | Ashland Large Wall Sconce | CAT34 | COL371 | 2026-02-01 | 2 | 1 |
| 405522BSG | Ashland Large Wall Sconce | CAT34 | COL371 | 2026-03-01 | 2 | 1 |
| 405522BSG | Ashland Large Wall Sconce | CAT34 | COL371 | 2026-04-01 | 2 | 2 |
| 405522BSG | Ashland Large Wall Sconce | CAT34 | COL371 | 2026-06-01 | 1 | 1 |
| 409352BM | Sutter 19 Inch Outdoor Pendant | CAT15 | COL372 | 2026-01-01 | 2 | 2 |
| 409352BM | Sutter 19 Inch Outdoor Pendant | CAT15 | COL372 | 2026-02-01 | 4 | 4 |
| 409352BM | Sutter 19 Inch Outdoor Pendant | CAT15 | COL372 | 2026-03-01 | 1 | 1 |
| 409352BM | Sutter 19 Inch Outdoor Pendant | CAT15 | COL372 | 2026-04-01 | 2 | 1 |
| 409352BM | Sutter 19 Inch Outdoor Pendant | CAT15 | COL372 | 2026-05-01 | 2 | 2 |
| 409352BM | Sutter 19 Inch Outdoor Pendant | CAT15 | COL372 | 2026-06-01 | 2 | 1 |
| 409353BM | Sutter 24 Inch Outdoor Pendant | CAT15 | COL372 | 2026-01-01 | 2 | 2 |
| 409353BM | Sutter 24 Inch Outdoor Pendant | CAT15 | COL372 | 2026-02-01 | 1 | 1 |
| 409353BM | Sutter 24 Inch Outdoor Pendant | CAT15 | COL372 | 2026-03-01 | 3 | 3 |
| 409353BM | Sutter 24 Inch Outdoor Pendant | CAT15 | COL372 | 2026-04-01 | 5 | 4 |
| 409353BM | Sutter 24 Inch Outdoor Pendant | CAT15 | COL372 | 2026-05-01 | 1 | 1 |
| 409353BM | Sutter 24 Inch Outdoor Pendant | CAT15 | COL372 | 2026-06-01 | 4 | 3 |
| 409420OBZ | Folium OD 24" Wall Sconce | CAT34 | COL373 | 2026-06-01 | 1 | 1 |
| 409521OBZ | Jewel Outdoor LED Wall Sconce | CAT34 | JEWEL | 2026-02-01 | 2 | 2 |
| 409521OBZ | Jewel Outdoor LED Wall Sconce | CAT34 | JEWEL | 2026-03-01 | 1 | 1 |
| 409521OBZ | Jewel Outdoor LED Wall Sconce | CAT34 | JEWEL | 2026-04-01 | 4 | 2 |
| 409921BZ | PILLAR OUTDOOR LED WALL SCONCE | CAT34 | COL468 | 2026-01-01 | 1 | 1 |
| 409921BZ | PILLAR OUTDOOR LED WALL SCONCE | CAT34 | COL468 | 2026-02-01 | 1 | 1 |
| 409921BZ | PILLAR OUTDOOR LED WALL SCONCE | CAT34 | COL468 | 2026-04-01 | 3 | 1 |
| 410120MB | Midsummer Short Od Sconce | CAT23 | COL493 | 2026-05-01 | 1 | 1 |
| 410220MB | Marge Short Od Wall Sconce | CAT23 | MARGE | 2026-02-01 | 1 | 1 |
| 410221MB | Marge Tall Od Wall Sconce | CAT23 | MARGE | 2026-02-01 | 3 | 2 |
| 4264AC/1209 | — | — | — | 2026-05-01 | 2 | 1 |
| 4264AC/1209 | — | — | — | 2026-06-01 | 1 | 1 |
| 4273AC/S205 | — | — | — | 2026-05-01 | 1 | 1 |
| 4281AC/ANTQ | — | — | — | 2026-02-01 | 1 | 1 |
| 4283AC/ANTQ | — | — | — | 2026-01-01 | 1 | 1 |
| 4285AC/FROST | — | — | — | 2026-01-01 | 2 | 1 |
| 4288AC/ANTQ | — | — | — | 2026-01-01 | 2 | 1 |
| 4288AC/FROST | — | — | — | 2026-01-01 | 1 | 1 |
| 4289AC/ANTQ | — | — | — | 2026-05-01 | 1 | 1 |
| 4289AC/FROST | — | — | — | 2026-01-01 | 1 | 1 |
| 4300PS/FROST | — | — | — | 2026-04-01 | 1 | 1 |
| 4301AC/FROST | Tribecca 1 Light Large Pendant | CAT14 | COL618 | 2026-01-01 | 4 | 1 |
| 4302AC/FROST | — | — | — | 2026-01-01 | 1 | 1 |
| 4641B/ECRU | — | — | — | 2026-02-01 | 1 | 1 |
| 4647AC/ECRU | — | — | — | 2026-06-01 | 1 | 1 |
| 4650BZ | Espille 1 Light Wall Sconce | CAT7 | COL374 | 2025-12-01 | 1 | 1 |
| 4650BZ | Espille 1 Light Wall Sconce | CAT7 | COL374 | 2026-01-01 | 6 | 3 |
| 4650BZ | Espille 1 Light Wall Sconce | CAT7 | COL374 | 2026-02-01 | 3 | 2 |
| 4650BZ | Espille 1 Light Wall Sconce | CAT7 | COL374 | 2026-03-01 | 2 | 2 |
| 4650BZ | Espille 1 Light Wall Sconce | CAT7 | COL374 | 2026-04-01 | 2 | 2 |
| 4650SN | Espille 1 Light Wall Sconce | CAT7 | COL374 | 2025-12-01 | 2 | 1 |
| 4650SN | Espille 1 Light Wall Sconce | CAT7 | COL374 | 2026-01-01 | 24 | 3 |
| 4650SN | Espille 1 Light Wall Sconce | CAT7 | COL374 | 2026-02-01 | 3 | 2 |
| 4650SN | Espille 1 Light Wall Sconce | CAT7 | COL374 | 2026-03-01 | 7 | 3 |
| 4650SN | Espille 1 Light Wall Sconce | CAT7 | COL374 | 2026-05-01 | 4 | 3 |
| 4650SN | Espille 1 Light Wall Sconce | CAT7 | COL374 | 2026-06-01 | 1 | 1 |
| 4651BZ | Espille 1 Light Wall Sconce | CAT7 | COL374 | 2025-12-01 | 2 | 1 |
| 4651BZ | Espille 1 Light Wall Sconce | CAT7 | COL374 | 2026-01-01 | 12 | 2 |
| 4651BZ | Espille 1 Light Wall Sconce | CAT7 | COL374 | 2026-02-01 | 33 | 8 |
| 4651BZ | Espille 1 Light Wall Sconce | CAT7 | COL374 | 2026-03-01 | 17 | 10 |
| 4651BZ | Espille 1 Light Wall Sconce | CAT7 | COL374 | 2026-04-01 | 8 | 4 |
| 4651BZ | Espille 1 Light Wall Sconce | CAT7 | COL374 | 2026-05-01 | 9 | 5 |
| 4651BZ | Espille 1 Light Wall Sconce | CAT7 | COL374 | 2026-06-01 | 2 | 2 |
| 4652BZ | Espille 12.25-in 1 Light (60-watt) Bronze Wall Sconce | CAT7 | COL374 | 2026-05-01 | 3 | 2 |
| 4652SBN | Espille 12.25-in 1 Light (60-watt) Satin Black Nickel Wall Sconce | CAT7 | COL374 | 2026-02-01 | 1 | 1 |
| 4652SBN | Espille 12.25-in 1 Light (60-watt) Satin Black Nickel Wall Sconce | CAT7 | COL374 | 2026-03-01 | 1 | 1 |
| 4652SN | Espille 12.25-in 1 Light (60-watt) Satin Nickel Wall Sconce | CAT7 | COL374 | 2026-03-01 | 1 | 1 |
| 4652SN | Espille 12.25-in 1 Light (60-watt) Satin Nickel Wall Sconce | CAT7 | COL374 | 2026-04-01 | 3 | 2 |
| 4652SN | Espille 12.25-in 1 Light (60-watt) Satin Nickel Wall Sconce | CAT7 | COL374 | 2026-05-01 | 1 | 1 |
| 4652SN | Espille 12.25-in 1 Light (60-watt) Satin Nickel Wall Sconce | CAT7 | COL374 | 2026-06-01 | 1 | 1 |
| 500221FG | Belmont 2 Light Wall Sconce | CAT7 | COL362 | 2026-01-01 | 6 | 1 |
| 500221FG | Belmont 2 Light Wall Sconce | CAT7 | COL362 | 2026-04-01 | 5 | 3 |
| 500221FG | Belmont 2 Light Wall Sconce | CAT7 | COL362 | 2026-05-01 | 3 | 1 |
| 500221FG | Belmont 2 Light Wall Sconce | CAT7 | COL362 | 2026-06-01 | 4 | 1 |
| 500241FG | Belmont 16.5 Inch Flush Mount | CAT11 | COL362 | 2026-03-01 | 1 | 1 |
| 500241FG | Belmont 16.5 Inch Flush Mount | CAT11 | COL362 | 2026-04-01 | 1 | 1 |
| 500241FG | Belmont 16.5 Inch Flush Mount | CAT11 | COL362 | 2026-05-01 | 1 | 1 |
| 500251FG | Belmont 28.5 Inch Pendant | CAT1 | COL362 | 2026-01-01 | 8 | 7 |
| 500251FG | Belmont 28.5 Inch Pendant | CAT1 | COL362 | 2026-02-01 | 6 | 6 |
| 500251FG | Belmont 28.5 Inch Pendant | CAT1 | COL362 | 2026-03-01 | 7 | 5 |
| 500251FG | Belmont 28.5 Inch Pendant | CAT1 | COL362 | 2026-04-01 | 4 | 3 |
| 500251FG | Belmont 28.5 Inch Pendant | CAT1 | COL362 | 2026-05-01 | 2 | 1 |
| 500251FG | Belmont 28.5 Inch Pendant | CAT1 | COL362 | 2026-06-01 | 1 | 1 |
| 500252FG | Belmont 5 Light Foyer | CAT4 | COL362 | 2026-02-01 | 2 | 2 |
| 500252FG | Belmont 5 Light Foyer | CAT4 | COL362 | 2026-03-01 | 2 | 2 |
| 500253FG | — | — | — | 2026-05-01 | 1 | 1 |
| 500253FG | — | — | — | 2026-06-01 | 1 | 1 |
| 500320CL | Holmes 1 Light Wall Sconce CL | CAT14 | COL621 | 2026-02-01 | 3 | 1 |
| 500570CH | DuPont 4 Light Square Convertible Pendant - Semi Flush Mount | CAT1 | COL375 | 2026-03-01 | 1 | 1 |
| 500570CH | DuPont 4 Light Square Convertible Pendant - Semi Flush Mount | CAT1 | COL375 | 2026-04-01 | 3 | 1 |
| 500571CH | DuPont 4 Light Round Convertible Pendant - Semi Flush Mount | CAT1 | COL375 | 2026-02-01 | 1 | 1 |
| 500571CH | DuPont 4 Light Round Convertible Pendant - Semi Flush Mount | CAT1 | COL375 | 2026-03-01 | 1 | 1 |
| 500571CH | DuPont 4 Light Round Convertible Pendant - Semi Flush Mount | CAT1 | COL375 | 2026-05-01 | 1 | 1 |
| 500571CH | DuPont 4 Light Round Convertible Pendant - Semi Flush Mount | CAT1 | COL375 | 2026-06-01 | 1 | 1 |
| 500572CH | DuPont 5 Light Round Pendant | CAT1 | COL375 | 2026-03-01 | 2 | 2 |
| 500640MG | Metropolis 3 Light Semi Flush Mount | CAT6 | COL376 | 2026-01-01 | 2 | 2 |
| 500640MG | Metropolis 3 Light Semi Flush Mount | CAT6 | COL376 | 2026-03-01 | 1 | 1 |
| 500640MG | Metropolis 3 Light Semi Flush Mount | CAT6 | COL376 | 2026-05-01 | 2 | 2 |
| 500640MG | Metropolis 3 Light Semi Flush Mount | CAT6 | COL376 | 2026-06-01 | 2 | 1 |
| 500651MG | Metropolis 6 Light Pendant | CAT1 | COL376 | 2026-05-01 | 1 | 1 |
| 501051BJT | Denali 8 Light Chandelier | CAT2 | COL377 | 2026-03-01 | 2 | 2 |
| 501052BJT | Denali 12 Light Chandelier | CAT2 | COL377 | 2026-02-01 | 1 | 1 |
| 501122PS | Barrymore 2 Light Wall Sconce | CAT7 | COL378 | 2026-01-01 | 9 | 3 |
| 501122PS | Barrymore 2 Light Wall Sconce | CAT7 | COL378 | 2026-02-01 | 1 | 1 |
| 501125SM | Eden 2 Light Wall Sconce | CAT7 | EDEN | 2026-05-01 | 2 | 1 |
| 501126MM | MoMA 1 Light Wall Sconce | CAT7 | MOMA | 2026-02-01 | 3 | 2 |
| 501130BZG | Hudson 1 Light Wall Sconce | CAT7 | COL379 | 2025-12-01 | 4 | 3 |
| 501130BZG | Hudson 1 Light Wall Sconce | CAT7 | COL379 | 2026-01-01 | 2 | 1 |
| 501130BZG | Hudson 1 Light Wall Sconce | CAT7 | COL379 | 2026-02-01 | 4 | 2 |
| 501130BZG | Hudson 1 Light Wall Sconce | CAT7 | COL379 | 2026-04-01 | 2 | 1 |
| 501131BZG | Hudson 3 Light Wall Sconce | CAT7 | COL379 | 2026-01-01 | 10 | 3 |
| 501131BZG | Hudson 3 Light Wall Sconce | CAT7 | COL379 | 2026-04-01 | 2 | 1 |
| 501520CP | Ambassador 2 Light Sconce | CAT7 | COL381 | 2026-02-01 | 2 | 1 |
| 501520CP | Ambassador 2 Light Sconce | CAT7 | COL381 | 2026-03-01 | 5 | 3 |
| 501551CP | Ambassador 26 Inch Pendant | CAT1 | COL381 | 2026-03-01 | 1 | 1 |
| 501820MC | Soho 2 Light Wall Sconce | CAT7 | SOHO | 2026-01-01 | 1 | 1 |
| 501820MC | Soho 2 Light Wall Sconce | CAT7 | SOHO | 2026-04-01 | 1 | 1 |
| 501850MC | Soho 1 Light Mini Pendant | CAT5 | SOHO | 2026-06-01 | 1 | 1 |
| 501851MC | Soho 20 Inch Pendant | CAT1 | SOHO | 2025-12-01 | 2 | 1 |
| 502651BS | Fulton 26 Inch Pendant | CAT14 | COL632 | 2026-05-01 | 1 | 1 |
| 5031PD/8045 | — | — | — | 2025-12-01 | 1 | 1 |
| 5032PD | — | — | — | 2026-02-01 | 1 | 1 |
| 503452BZG | Tempest 3 Light Pendant | CAT14 | COL637 | 2026-02-01 | 1 | 1 |
| 503952JM | Broadway Foyer | CAT14 | COL640 | 2026-01-01 | 1 | 1 |
| 504152BZG | Hudson 24 Inch Pendant | CAT1 | COL379 | 2026-02-01 | 2 | 2 |
| 504152BZG | Hudson 24 Inch Pendant | CAT1 | COL379 | 2026-03-01 | 1 | 1 |
| 504160BZG | Hudson 32 Inch Island Light | CAT9 | COL379 | 2026-02-01 | 1 | 1 |
| 504160BZG | Hudson 32 Inch Island Light | CAT9 | COL379 | 2026-06-01 | 1 | 1 |
| 504421GL | Cestino 1 Light Wall Bracket | CAT7 | COL382 | 2026-01-01 | 2 | 1 |
| 504421GL | Cestino 1 Light Wall Bracket | CAT7 | COL382 | 2026-04-01 | 3 | 2 |
| 504421GL | Cestino 1 Light Wall Bracket | CAT7 | COL382 | 2026-05-01 | 6 | 1 |
| 504631BI | Bainbridge 1 Light Bath | CAT3 | COL383 | 2026-02-01 | 7 | 2 |
| 504631BI | Bainbridge 1 Light Bath | CAT3 | COL383 | 2026-03-01 | 1 | 1 |
| 504631BI | Bainbridge 1 Light Bath | CAT3 | COL383 | 2026-04-01 | 5 | 2 |
| 504631BI | Bainbridge 1 Light Bath | CAT3 | COL383 | 2026-05-01 | 2 | 1 |
| 504632BI | Bainbridge 2 Light Bath | CAT3 | COL383 | 2026-01-01 | 1 | 1 |
| 504632BI | Bainbridge 2 Light Bath | CAT3 | COL383 | 2026-03-01 | 1 | 1 |
| 504633BI | Bainbridge 3 Light Bath | CAT3 | COL383 | 2025-12-01 | 2 | 1 |
| 504633BI | Bainbridge 3 Light Bath | CAT3 | COL383 | 2026-02-01 | 1 | 1 |
| 504633BI | Bainbridge 3 Light Bath | CAT3 | COL383 | 2026-05-01 | 1 | 1 |
| 504633BI | Bainbridge 3 Light Bath | CAT3 | COL383 | 2026-06-01 | 1 | 1 |
| 504634BI | Bainbridge 4 Light Bath | CAT3 | COL383 | 2025-12-01 | 1 | 1 |
| 504634BI | Bainbridge 4 Light Bath | CAT3 | COL383 | 2026-01-01 | 1 | 1 |
| 504740PAB | Esmeralda 26 Inch Convertible | CAT14 | COL641 | 2026-03-01 | 1 | 1 |
| 504821BS | Whittaker 2 Light Wall Sconce | CAT7 | COL384 | 2026-03-01 | 3 | 1 |
| 504841BS | Whittaker 3 Light Semi Flush Mount | CAT6 | COL384 | 2026-01-01 | 6 | 5 |
| 504841BS | Whittaker 3 Light Semi Flush Mount | CAT6 | COL384 | 2026-02-01 | 4 | 3 |
| 504841BS | Whittaker 3 Light Semi Flush Mount | CAT6 | COL384 | 2026-03-01 | 1 | 1 |
| 504852BS | Whittaker 6 Light Pendant | CAT1 | COL384 | 2026-01-01 | 1 | 1 |
| 504921MI | Dillon 1 Light Wall Sconce | CAT7 | COL385 | 2026-02-01 | 2 | 1 |
| 504921MI | Dillon 1 Light Wall Sconce | CAT7 | COL385 | 2026-05-01 | 1 | 1 |
| 505021TS | Palisade 2 Light ADA Wall Sconce | CAT7 | COL386 | 2026-01-01 | 1 | 1 |
| 505021TS | Palisade 2 Light ADA Wall Sconce | CAT7 | COL386 | 2026-03-01 | 1 | 1 |
| 505021TS | Palisade 2 Light ADA Wall Sconce | CAT7 | COL386 | 2026-04-01 | 1 | 1 |
| 505041TS | Palisade 3 Light Semi Flush Mount | CAT6 | COL386 | 2026-01-01 | 1 | 1 |
| 505054TS | Palisade 27 Inch Convertible Pendant - Semi Flush Mount | CAT1 | COL386 | 2026-02-01 | 1 | 1 |
| 505054TS | Palisade 27 Inch Convertible Pendant - Semi Flush Mount | CAT1 | COL386 | 2026-03-01 | 1 | 1 |
| 505121DG | Sayville 1 Light Wall Sconce | CAT7 | COL387 | 2026-02-01 | 2 | 1 |
| 505121DG | Sayville 1 Light Wall Sconce | CAT7 | COL387 | 2026-03-01 | 6 | 1 |
| 505220RM | Beechwood 2 Light Wall Bracket | CAT7 | COL388 | 2026-04-01 | 3 | 1 |
| 505271RM | Beechwood 8 Light Chandelier | CAT2 | COL388 | 2026-01-01 | 2 | 2 |
| 505271RM | Beechwood 8 Light Chandelier | CAT2 | COL388 | 2026-03-01 | 1 | 1 |
| 505272RM | Beechwood 12 Light Chandelier | CAT2 | COL388 | 2026-01-01 | 1 | 1 |
| 505272RM | Beechwood 12 Light Chandelier | CAT2 | COL388 | 2026-04-01 | 1 | 1 |
| 505272RM | Beechwood 12 Light Chandelier | CAT2 | COL388 | 2026-05-01 | 2 | 2 |
| 505420OL | Ainsley 2 Light Wall Bracket | CAT7 | COL389 | 2025-12-01 | 2 | 1 |
| 505470OL | Ainsley 3 Light Chandelier | CAT2 | COL389 | 2026-03-01 | 2 | 1 |
| 505471OL | Ainsley 6 Light Chandelier | CAT2 | COL389 | 2025-12-01 | 1 | 1 |
| 505521BI | Lansdale 1 Light ADA Wall Sconce | CAT7 | COL390 | 2026-02-01 | 6 | 1 |
| 505521BI | Lansdale 1 Light ADA Wall Sconce | CAT7 | COL390 | 2026-03-01 | 6 | 2 |
| 505521BI-J | — | — | — | 2026-04-01 | 13 | 1 |
| 505540BI | Landsdale 14 Inch LED Flush Mount | CAT11 | COL390 | 2026-04-01 | 2 | 2 |
| 505540BI | Landsdale 14 Inch LED Flush Mount | CAT11 | COL390 | 2026-06-01 | 1 | 1 |
| 505541BI | Landsdale 18 Inch LED Flush Mount | CAT11 | COL390 | 2026-03-01 | 2 | 2 |
| 505541BI | Landsdale 18 Inch LED Flush Mount | CAT11 | COL390 | 2026-05-01 | 1 | 1 |
| 505541BI | Landsdale 18 Inch LED Flush Mount | CAT11 | COL390 | 2026-06-01 | 1 | 1 |
| 505553BI | Lansdale (12+6) Light 2 Tier Chandeleir | CAT2 | COL390 | 2026-04-01 | 2 | 2 |
| 505554BI | — | — | — | 2026-02-01 | 1 | 1 |
| 505554BI | — | — | — | 2026-04-01 | 1 | 1 |
| 505555BI | Lansdale 9 Light Chandelier | CAT2 | COL390 | 2026-02-01 | 1 | 1 |
| 505555BI | Lansdale 9 Light Chandelier | CAT2 | COL390 | 2026-04-01 | 3 | 3 |
| 505555BI | Lansdale 9 Light Chandelier | CAT2 | COL390 | 2026-06-01 | 1 | 1 |
| 505820OL | Roxy 2 Light ADA Sconce | CAT12 | ROXY | 2025-12-01 | 6 | 3 |
| 505820OL | Roxy 2 Light ADA Sconce | CAT12 | ROXY | 2026-01-01 | 43 | 14 |
| 505820OL | Roxy 2 Light ADA Sconce | CAT12 | ROXY | 2026-02-01 | 40 | 17 |
| 505820OL | Roxy 2 Light ADA Sconce | CAT12 | ROXY | 2026-03-01 | 58 | 18 |
| 505820OL | Roxy 2 Light ADA Sconce | CAT12 | ROXY | 2026-04-01 | 35 | 14 |
| 505820OL | Roxy 2 Light ADA Sconce | CAT12 | ROXY | 2026-05-01 | 22 | 9 |
| 505820OL | Roxy 2 Light ADA Sconce | CAT12 | ROXY | 2026-06-01 | 9 | 5 |
| 505820OL-J | — | — | — | 2026-04-01 | 18 | 1 |
| 505840OL | Roxy 17 Inch Semi Flush Mount | CAT6 | ROXY | 2025-12-01 | 12 | 7 |
| 505840OL | Roxy 17 Inch Semi Flush Mount | CAT6 | ROXY | 2026-01-01 | 31 | 25 |
| 505840OL | Roxy 17 Inch Semi Flush Mount | CAT6 | ROXY | 2026-02-01 | 30 | 27 |
| 505840OL | Roxy 17 Inch Semi Flush Mount | CAT6 | ROXY | 2026-03-01 | 29 | 26 |
| 505840OL | Roxy 17 Inch Semi Flush Mount | CAT6 | ROXY | 2026-04-01 | 34 | 27 |
| 505840OL | Roxy 17 Inch Semi Flush Mount | CAT6 | ROXY | 2026-05-01 | 25 | 20 |
| 505840OL | Roxy 17 Inch Semi Flush Mount | CAT6 | ROXY | 2026-06-01 | 12 | 8 |
| 505850OL | Roxy 2 Tier Foyer | CAT4 | ROXY | 2025-12-01 | 1 | 1 |
| 505850OL | Roxy 2 Tier Foyer | CAT4 | ROXY | 2026-01-01 | 4 | 3 |
| 505850OL | Roxy 2 Tier Foyer | CAT4 | ROXY | 2026-02-01 | 5 | 4 |
| 505850OL | Roxy 2 Tier Foyer | CAT4 | ROXY | 2026-03-01 | 3 | 3 |
| 505850OL | Roxy 2 Tier Foyer | CAT4 | ROXY | 2026-04-01 | 1 | 1 |
| 505850OL | Roxy 2 Tier Foyer | CAT4 | ROXY | 2026-05-01 | 1 | 1 |
| 505850OL | Roxy 2 Tier Foyer | CAT4 | ROXY | 2026-06-01 | 1 | 1 |
| 505851OL | Roxy 27 Inch Pendant | CAT1 | ROXY | 2025-12-01 | 2 | 2 |
| 505851OL | Roxy 27 Inch Pendant | CAT1 | ROXY | 2026-01-01 | 22 | 17 |
| 505851OL | Roxy 27 Inch Pendant | CAT1 | ROXY | 2026-02-01 | 31 | 23 |
| 505851OL | Roxy 27 Inch Pendant | CAT1 | ROXY | 2026-03-01 | 23 | 20 |
| 505851OL | Roxy 27 Inch Pendant | CAT1 | ROXY | 2026-04-01 | 27 | 17 |
| 505851OL | Roxy 27 Inch Pendant | CAT1 | ROXY | 2026-05-01 | 20 | 15 |
| 505851OL | Roxy 27 Inch Pendant | CAT1 | ROXY | 2026-06-01 | 15 | 14 |
| 505852OL | Roxy 33 Inch Pendant | CAT1 | ROXY | 2025-12-01 | 1 | 1 |
| 505852OL | Roxy 33 Inch Pendant | CAT1 | ROXY | 2026-01-01 | 2 | 2 |
| 505852OL | Roxy 33 Inch Pendant | CAT1 | ROXY | 2026-02-01 | 2 | 2 |
| 505852OL | Roxy 33 Inch Pendant | CAT1 | ROXY | 2026-03-01 | 4 | 4 |
| 505852OL | Roxy 33 Inch Pendant | CAT1 | ROXY | 2026-04-01 | 5 | 5 |
| 505852OL | Roxy 33 Inch Pendant | CAT1 | ROXY | 2026-05-01 | 6 | 6 |
| 505852OL | Roxy 33 Inch Pendant | CAT1 | ROXY | 2026-06-01 | 3 | 3 |
| 505860OL | Roxy 42 Inch Island Light | CAT9 | ROXY | 2026-01-01 | 11 | 3 |
| 505860OL | Roxy 42 Inch Island Light | CAT9 | ROXY | 2026-03-01 | 3 | 3 |
| 505860OL | Roxy 42 Inch Island Light | CAT9 | ROXY | 2026-04-01 | 3 | 3 |
| 505860OL | Roxy 42 Inch Island Light | CAT9 | ROXY | 2026-05-01 | 2 | 2 |
| 505891OL | Roxy 1 Light Table Lamp | CAT24 | ROXY | 2025-12-01 | 1 | 1 |
| 506141VSL | Palomar 3 Light Semi Flush Mount | CAT6 | COL391 | 2026-02-01 | 1 | 1 |
| 506141VSL | Palomar 3 Light Semi Flush Mount | CAT6 | COL391 | 2026-03-01 | 2 | 2 |
| 506152VSL | Palomar 12 Light Foyer | CAT4 | KALCO | 2026-03-01 | 2 | 2 |
| 506153VSL | Palomar 26 Inch Pendant | CAT1 | COL391 | 2026-05-01 | 1 | 1 |
| 506220MGM | Stuyvesant 1 Light Wall Sconce | CAT7 | COL392 | 2026-01-01 | 4 | 2 |
| 506220MGM | Stuyvesant 1 Light Wall Sconce | CAT7 | COL392 | 2026-03-01 | 8 | 1 |
| 506220MGM | Stuyvesant 1 Light Wall Sconce | CAT7 | COL392 | 2026-04-01 | 12 | 1 |
| 506220MGM | Stuyvesant 1 Light Wall Sconce | CAT7 | COL392 | 2026-05-01 | 4 | 2 |
| 506270MGM | Stuyvesant 8 Light  Chandelier | CAT2 | COL392 | 2026-01-01 | 1 | 1 |
| 506270MGM | Stuyvesant 8 Light  Chandelier | CAT2 | COL392 | 2026-03-01 | 3 | 2 |
| 506270MGM | Stuyvesant 8 Light  Chandelier | CAT2 | COL392 | 2026-04-01 | 2 | 2 |
| 506270MGM | Stuyvesant 8 Light  Chandelier | CAT2 | COL392 | 2026-05-01 | 1 | 1 |
| 506271MGM | Stuyvesant 12 Light Chandelier | CAT2 | COL392 | 2025-12-01 | 3 | 3 |
| 506271MGM | Stuyvesant 12 Light Chandelier | CAT2 | COL392 | 2026-02-01 | 1 | 1 |
| 506271MGM | Stuyvesant 12 Light Chandelier | CAT2 | COL392 | 2026-03-01 | 3 | 3 |
| 506271MGM | Stuyvesant 12 Light Chandelier | CAT2 | COL392 | 2026-04-01 | 1 | 1 |
| 506271MGM | Stuyvesant 12 Light Chandelier | CAT2 | COL392 | 2026-05-01 | 3 | 2 |
| 506271MGM | Stuyvesant 12 Light Chandelier | CAT2 | COL392 | 2026-06-01 | 2 | 2 |
| 506272MGM | Stuyvesant 8+12 Light 2 Tier Chandelier | CAT2 | COL392 | 2025-12-01 | 1 | 1 |
| 506272MGM | Stuyvesant 8+12 Light 2 Tier Chandelier | CAT2 | COL392 | 2026-02-01 | 1 | 1 |
| 506272MGM | Stuyvesant 8+12 Light 2 Tier Chandelier | CAT2 | COL392 | 2026-03-01 | 3 | 2 |
| 506272MGM | Stuyvesant 8+12 Light 2 Tier Chandelier | CAT2 | COL392 | 2026-04-01 | 3 | 3 |
| 506272MGM | Stuyvesant 8+12 Light 2 Tier Chandelier | CAT2 | COL392 | 2026-05-01 | 2 | 2 |
| 506272MGM | Stuyvesant 8+12 Light 2 Tier Chandelier | CAT2 | COL392 | 2026-06-01 | 2 | 2 |
| 506273MGM | Stuyvesant 12+16 Light 2 Tier Chandelier | CAT2 | COL392 | 2026-02-01 | 1 | 1 |
| 506273MGM | Stuyvesant 12+16 Light 2 Tier Chandelier | CAT2 | COL392 | 2026-03-01 | 2 | 2 |
| 506273MGM | Stuyvesant 12+16 Light 2 Tier Chandelier | CAT2 | COL392 | 2026-04-01 | 1 | 1 |
| 506273MGM | Stuyvesant 12+16 Light 2 Tier Chandelier | CAT2 | COL392 | 2026-06-01 | 1 | 1 |
| 506274MGM | Stuyvesant 12+16+8 Light 3 Tier Chandelier | CAT2 | COL392 | 2025-12-01 | 1 | 1 |
| 506274MGM | Stuyvesant 12+16+8 Light 3 Tier Chandelier | CAT2 | COL392 | 2026-01-01 | 4 | 4 |
| 506274MGM | Stuyvesant 12+16+8 Light 3 Tier Chandelier | CAT2 | COL392 | 2026-02-01 | 7 | 3 |
| 506274MGM | Stuyvesant 12+16+8 Light 3 Tier Chandelier | CAT2 | COL392 | 2026-03-01 | 10 | 7 |
| 506274MGM | Stuyvesant 12+16+8 Light 3 Tier Chandelier | CAT2 | COL392 | 2026-04-01 | 4 | 4 |
| 506274MGM | Stuyvesant 12+16+8 Light 3 Tier Chandelier | CAT2 | COL392 | 2026-05-01 | 6 | 6 |
| 506274MGM | Stuyvesant 12+16+8 Light 3 Tier Chandelier | CAT2 | COL392 | 2026-06-01 | 1 | 1 |
| 506420MG | Emery 1 Light Wall Sconce | CAT7 | COL393 | 2026-03-01 | 1 | 1 |
| 506440MG | Emery 16 Inch Convertible Pendant - Semi Flush Mount | CAT13 | COL393 | 2025-12-01 | 1 | 1 |
| 506440MG | Emery 16 Inch Convertible Pendant - Semi Flush Mount | CAT13 | COL393 | 2026-01-01 | 3 | 2 |
| 506440MG | Emery 16 Inch Convertible Pendant - Semi Flush Mount | CAT13 | COL393 | 2026-02-01 | 3 | 3 |
| 506440MG | Emery 16 Inch Convertible Pendant - Semi Flush Mount | CAT13 | COL393 | 2026-05-01 | 2 | 2 |
| 506451MG | Emery 24 Inch Pendant | CAT1 | COL393 | 2026-02-01 | 1 | 1 |
| 506822FG | Harper 2 Light Wall Bracket | CAT7 | COL364 | 2026-02-01 | 2 | 1 |
| 506822FG | Harper 2 Light Wall Bracket | CAT7 | COL364 | 2026-03-01 | 4 | 1 |
| 506822FG | Harper 2 Light Wall Bracket | CAT7 | COL364 | 2026-04-01 | 2 | 1 |
| 506822FG | Harper 2 Light Wall Bracket | CAT7 | COL364 | 2026-06-01 | 1 | 1 |
| 506840FG | Harper 3 Light Semi Flush Mount | CAT6 | COL364 | 2026-01-01 | 1 | 1 |
| 506840FG | Harper 3 Light Semi Flush Mount | CAT6 | COL364 | 2026-02-01 | 1 | 1 |
| 506840FG | Harper 3 Light Semi Flush Mount | CAT6 | COL364 | 2026-04-01 | 1 | 1 |
| 506840FG | Harper 3 Light Semi Flush Mount | CAT6 | COL364 | 2026-05-01 | 1 | 1 |
| 506850FG | Harper 19 Inch Pendant | CAT1 | COL364 | 2026-01-01 | 2 | 1 |
| 506850FG | Harper 19 Inch Pendant | CAT1 | COL364 | 2026-02-01 | 2 | 1 |
| 506851FG | Harper 25 Inch Pendant | CAT1 | COL364 | 2026-02-01 | 1 | 1 |
| 506870FG | Harper 5 Light Chandelier | CAT2 | COL364 | 2026-01-01 | 1 | 1 |
| 506870FG | Harper 5 Light Chandelier | CAT2 | COL364 | 2026-02-01 | 1 | 1 |
| 506870FG | Harper 5 Light Chandelier | CAT2 | COL364 | 2026-04-01 | 1 | 1 |
| 506872FG | Harper 8 Light Chandelier | CAT2 | COL364 | 2026-05-01 | 1 | 1 |
| 506873FG | Harper (10+5) Light 2 Tier Chandelier | CAT2 | COL364 | 2026-01-01 | 1 | 1 |
| 506873FG | Harper (10+5) Light 2 Tier Chandelier | CAT2 | COL364 | 2026-02-01 | 1 | 1 |
| 507520BI | Morre 1 Light ADA Sconce | CAT12 | COL395 | 2025-12-01 | 2 | 1 |
| 507520BI | Morre 1 Light ADA Sconce | CAT12 | COL395 | 2026-01-01 | 1 | 1 |
| 507520BI | Morre 1 Light ADA Sconce | CAT12 | COL395 | 2026-04-01 | 2 | 1 |
| 507520BI | Morre 1 Light ADA Sconce | CAT12 | COL395 | 2026-05-01 | 2 | 1 |
| 507540BI | Morre 16 Inch Convertible Pendant / Semi Flush | CAT13 | COL395 | 2025-12-01 | 1 | 1 |
| 507540BI | Morre 16 Inch Convertible Pendant / Semi Flush | CAT13 | COL395 | 2026-01-01 | 1 | 1 |
| 507540BI | Morre 16 Inch Convertible Pendant / Semi Flush | CAT13 | COL395 | 2026-02-01 | 1 | 1 |
| 507540BI | Morre 16 Inch Convertible Pendant / Semi Flush | CAT13 | COL395 | 2026-03-01 | 1 | 1 |
| 507540BI | Morre 16 Inch Convertible Pendant / Semi Flush | CAT13 | COL395 | 2026-04-01 | 1 | 1 |
| 507540BI | Morre 16 Inch Convertible Pendant / Semi Flush | CAT13 | COL395 | 2026-06-01 | 1 | 1 |
| 507541BI | Morre 21 Inch Convertible Pendant / Semi Flush | CAT13 | COL395 | 2025-12-01 | 1 | 1 |
| 507541BI | Morre 21 Inch Convertible Pendant / Semi Flush | CAT13 | COL395 | 2026-04-01 | 1 | 1 |
| 507541BI | Morre 21 Inch Convertible Pendant / Semi Flush | CAT13 | COL395 | 2026-05-01 | 2 | 2 |
| 507550BI | Morre 20 Inch Foyer | CAT4 | COL395 | 2026-01-01 | 2 | 1 |
| 507550BI | Morre 20 Inch Foyer | CAT4 | COL395 | 2026-04-01 | 1 | 1 |
| 507551BI | Morre 28 Inch Pendant | CAT1 | COL395 | 2026-02-01 | 1 | 1 |
| 507551BI | Morre 28 Inch Pendant | CAT1 | COL395 | 2026-03-01 | 1 | 1 |
| 507551BI | Morre 28 Inch Pendant | CAT1 | COL395 | 2026-04-01 | 2 | 2 |
| 507551BI | Morre 28 Inch Pendant | CAT1 | COL395 | 2026-05-01 | 1 | 1 |
| 507552BI | Morre 36 Inch Pendant | CAT1 | COL395 | 2026-04-01 | 1 | 1 |
| 507621OL | Jardin 3 Light ADA Sconce | CAT12 | COL396 | 2026-03-01 | 2 | 1 |
| 507621OL | Jardin 3 Light ADA Sconce | CAT12 | COL396 | 2026-04-01 | 1 | 1 |
| 507650OL | Jardin 18 Inch Pendant | CAT1 | COL396 | 2026-01-01 | 1 | 1 |
| 507650OL | Jardin 18 Inch Pendant | CAT1 | COL396 | 2026-02-01 | 1 | 1 |
| 507650OL | Jardin 18 Inch Pendant | CAT1 | COL396 | 2026-06-01 | 3 | 2 |
| 507651OL | Jardin 24 Inch Pendant | CAT1 | COL396 | 2026-03-01 | 2 | 2 |
| 507651OL | Jardin 24 Inch Pendant | CAT1 | COL396 | 2026-04-01 | 1 | 1 |
| 507940BMG | Corsa 16 Inch Semi Flush | CAT6 | CORSA | 2026-01-01 | 1 | 1 |
| 507940BMG | Corsa 16 Inch Semi Flush | CAT6 | CORSA | 2026-03-01 | 1 | 1 |
| 507940BMG | Corsa 16 Inch Semi Flush | CAT6 | CORSA | 2026-04-01 | 1 | 1 |
| 507940BMG | Corsa 16 Inch Semi Flush | CAT6 | CORSA | 2026-05-01 | 2 | 2 |
| 507950BMG | Corsa 28 Inch Pendant | CAT1 | CORSA | 2025-12-01 | 1 | 1 |
| 507950BMG | Corsa 28 Inch Pendant | CAT1 | CORSA | 2026-01-01 | 1 | 1 |
| 507950BMG | Corsa 28 Inch Pendant | CAT1 | CORSA | 2026-02-01 | 1 | 1 |
| 507950BMG | Corsa 28 Inch Pendant | CAT1 | CORSA | 2026-03-01 | 2 | 2 |
| 508220HB | Somers 2 Light ADA Sconce | CAT12 | COL398 | 2026-03-01 | 5 | 1 |
| 508220HB | Somers 2 Light ADA Sconce | CAT12 | COL398 | 2026-04-01 | 1 | 1 |
| 508220HB | Somers 2 Light ADA Sconce | CAT12 | COL398 | 2026-06-01 | 5 | 2 |
| 508532BPN | Bogart 2 Light Bath | CAT3 | COL399 | 2026-01-01 | 1 | 1 |
| 508532BPN | Bogart 2 Light Bath | CAT3 | COL399 | 2026-04-01 | 1 | 1 |
| 508533BPN | Bogart 3 Light Bath | CAT3 | COL399 | 2026-01-01 | 7 | 2 |
| 508534BPN | Bogart 4 Light Bath | CAT3 | COL399 | 2026-02-01 | 1 | 1 |
| 508535BPN | Bogart 5 Light Bath | CAT3 | COL399 | 2026-02-01 | 1 | 1 |
| 508620PN | Mercer 3 Light Wall Sconce | CAT7 | COL400 | 2026-02-01 | 2 | 1 |
| 508620PN | Mercer 3 Light Wall Sconce | CAT7 | COL400 | 2026-04-01 | 1 | 1 |
| 508640PN | Mercer 5 Light Semi Flush | CAT6 | COL400 | 2026-01-01 | 1 | 1 |
| 508640PN | Mercer 5 Light Semi Flush | CAT6 | COL400 | 2026-02-01 | 1 | 1 |
| 508640PN | Mercer 5 Light Semi Flush | CAT6 | COL400 | 2026-05-01 | 1 | 1 |
| 508650PN | Mercer 11 Light Foyer | CAT4 | COL400 | 2026-01-01 | 1 | 1 |
| 508720BS | Allegheny 1 Light Wall Sconce | CAT14 | COL652 | 2026-03-01 | 1 | 1 |
| 508920SZ | Duluth 2 Light ADA Wall Sconce | CAT12 | COL401 | 2025-12-01 | 2 | 1 |
| 508920SZ | Duluth 2 Light ADA Wall Sconce | CAT12 | COL401 | 2026-02-01 | 2 | 1 |
| 508920SZ | Duluth 2 Light ADA Wall Sconce | CAT12 | COL401 | 2026-05-01 | 2 | 1 |
| 508931SZ | Duluth 1 Light ADA Bath | CAT29 | COL401 | 2026-02-01 | 2 | 2 |
| 508931SZ | Duluth 1 Light ADA Bath | CAT29 | COL401 | 2026-03-01 | 14 | 2 |
| 508931SZ | Duluth 1 Light ADA Bath | CAT29 | COL401 | 2026-04-01 | 7 | 3 |
| 508931SZ | Duluth 1 Light ADA Bath | CAT29 | COL401 | 2026-05-01 | 6 | 3 |
| 508933SZ | Duluth 3 Light ADA Bath | CAT29 | COL401 | 2026-02-01 | 1 | 1 |
| 508933SZ | Duluth 3 Light ADA Bath | CAT29 | COL401 | 2026-04-01 | 1 | 1 |
| 508933SZ | Duluth 3 Light ADA Bath | CAT29 | COL401 | 2026-06-01 | 1 | 1 |
| 508934SZ | Duluth 4 Light ADA Bath | CAT29 | COL401 | 2026-02-01 | 1 | 1 |
| 508961SZ | Duluth 8 Light Island | CAT9 | COL401 | 2025-12-01 | 1 | 1 |
| 508961SZ | Duluth 8 Light Island | CAT9 | COL401 | 2026-01-01 | 1 | 1 |
| 508961SZ | Duluth 8 Light Island | CAT9 | COL401 | 2026-02-01 | 3 | 3 |
| 508961SZ | Duluth 8 Light Island | CAT9 | COL401 | 2026-04-01 | 2 | 2 |
| 508961SZ | Duluth 8 Light Island | CAT9 | COL401 | 2026-05-01 | 6 | 6 |
| 508962SZ | Duluth 12 Light Island | CAT9 | COL401 | 2025-12-01 | 1 | 1 |
| 508962SZ | Duluth 12 Light Island | CAT9 | COL401 | 2026-01-01 | 2 | 2 |
| 508962SZ | Duluth 12 Light Island | CAT9 | COL401 | 2026-02-01 | 1 | 1 |
| 508962SZ | Duluth 12 Light Island | CAT9 | COL401 | 2026-03-01 | 3 | 3 |
| 508962SZ | Duluth 12 Light Island | CAT9 | COL401 | 2026-04-01 | 5 | 4 |
| 508962SZ | Duluth 12 Light Island | CAT9 | COL401 | 2026-06-01 | 3 | 3 |
| 508970SZ | Duluth 4 Light Square Chandelier | CAT2 | COL401 | 2026-01-01 | 2 | 1 |
| 508970SZ | Duluth 4 Light Square Chandelier | CAT2 | COL401 | 2026-03-01 | 3 | 2 |
| 508970SZ | Duluth 4 Light Square Chandelier | CAT2 | COL401 | 2026-06-01 | 1 | 1 |
| 509120OSL | Prado 8 Inch ADA Wall Sconce | CAT12 | PRADO | 2026-02-01 | 4 | 1 |
| 509120OSL | Prado 8 Inch ADA Wall Sconce | CAT12 | PRADO | 2026-05-01 | 6 | 2 |
| 509120OSL | Prado 8 Inch ADA Wall Sconce | CAT12 | PRADO | 2026-06-01 | 2 | 1 |
| 509145OSL | Prado 17 Inch Semi Flush | CAT6 | PRADO | 2026-01-01 | 1 | 1 |
| 509145OSL | Prado 17 Inch Semi Flush | CAT6 | PRADO | 2026-02-01 | 3 | 3 |
| 509145OSL | Prado 17 Inch Semi Flush | CAT6 | PRADO | 2026-03-01 | 4 | 3 |
| 509145OSL | Prado 17 Inch Semi Flush | CAT6 | PRADO | 2026-04-01 | 8 | 8 |
| 509145OSL | Prado 17 Inch Semi Flush | CAT6 | PRADO | 2026-06-01 | 3 | 2 |
| 509151OSL | Prado 20 Inch Pendant | CAT1 | PRADO | 2025-12-01 | 3 | 2 |
| 509151OSL | Prado 20 Inch Pendant | CAT1 | PRADO | 2026-02-01 | 4 | 4 |
| 509151OSL | Prado 20 Inch Pendant | CAT1 | PRADO | 2026-03-01 | 3 | 3 |
| 509151OSL | Prado 20 Inch Pendant | CAT1 | PRADO | 2026-04-01 | 4 | 4 |
| 509151OSL | Prado 20 Inch Pendant | CAT1 | PRADO | 2026-05-01 | 2 | 2 |
| 509152OSL | Prado 26 Inch Pendant | CAT1 | PRADO | 2025-12-01 | 2 | 2 |
| 509152OSL | Prado 26 Inch Pendant | CAT1 | PRADO | 2026-01-01 | 5 | 5 |
| 509152OSL | Prado 26 Inch Pendant | CAT1 | PRADO | 2026-02-01 | 8 | 7 |
| 509152OSL | Prado 26 Inch Pendant | CAT1 | PRADO | 2026-03-01 | 4 | 4 |
| 509152OSL | Prado 26 Inch Pendant | CAT1 | PRADO | 2026-04-01 | 9 | 8 |
| 509152OSL | Prado 26 Inch Pendant | CAT1 | PRADO | 2026-05-01 | 5 | 4 |
| 509152OSL | Prado 26 Inch Pendant | CAT1 | PRADO | 2026-06-01 | 4 | 4 |
| 509153OSL | Prado 33 Inch Pendant | CAT1 | PRADO | 2026-01-01 | 1 | 1 |
| 509153OSL | Prado 33 Inch Pendant | CAT1 | PRADO | 2026-03-01 | 1 | 1 |
| 509153OSL | Prado 33 Inch Pendant | CAT1 | PRADO | 2026-04-01 | 2 | 2 |
| 509153OSL | Prado 33 Inch Pendant | CAT1 | PRADO | 2026-06-01 | 1 | 1 |
| 509160OSL | Prado 46 Inch Island | CAT9 | PRADO | 2026-01-01 | 4 | 3 |
| 509160OSL | Prado 46 Inch Island | CAT9 | PRADO | 2026-02-01 | 1 | 1 |
| 509160OSL | Prado 46 Inch Island | CAT9 | PRADO | 2026-03-01 | 2 | 1 |
| 509160OSL | Prado 46 Inch Island | CAT9 | PRADO | 2026-04-01 | 2 | 2 |
| 509160OSL | Prado 46 Inch Island | CAT9 | PRADO | 2026-05-01 | 1 | 1 |
| 509160OSL | Prado 46 Inch Island | CAT9 | PRADO | 2026-06-01 | 1 | 1 |
| 509233BI | Laramie 3 Light ADA Bath | CAT29 | COL402 | 2026-04-01 | 1 | 1 |
| 509233BI | Laramie 3 Light ADA Bath | CAT29 | COL402 | 2026-06-01 | 1 | 1 |
| 5095SN | Cirrus 1 Light Wall Sconce | CAT14 | COL656 | 2025-12-01 | 2 | 1 |
| 5096SN | Cirrus 24 Inch Semi Flush Moun | CAT14 | COL656 | 2026-02-01 | 2 | 2 |
| 5096SN | Cirrus 24 Inch Semi Flush Moun | CAT14 | COL656 | 2026-05-01 | 2 | 2 |
| 509751WB | Sussex 14 Inch Pendant | CAT1 | COL403 | 2026-03-01 | 2 | 1 |
| 509751WB | Sussex 14 Inch Pendant | CAT1 | COL403 | 2026-05-01 | 8 | 1 |
| 509752PN | Sussex 18 Inch Pendant | CAT1 | COL403 | 2026-03-01 | 2 | 1 |
| 509752WB | Sussex 18 Inch Pendant | CAT1 | COL403 | 2026-05-01 | 1 | 1 |
| 509757WB | Sussex 3 Orb Multi Drop Foyer (14"+18"+18") | CAT1 | COL403 | 2026-04-01 | 1 | 1 |
| 5098SN | Cirrus 24 Inch Pendant | CAT14 | COL656 | 2026-02-01 | 1 | 1 |
| 509921WB | Lavo LED ADA Wall Sconce | CAT7 | LAVO | 2025-12-01 | 4 | 2 |
| 509921WB | Lavo LED ADA Wall Sconce | CAT7 | LAVO | 2026-01-01 | 2 | 2 |
| 509921WB | Lavo LED ADA Wall Sconce | CAT7 | LAVO | 2026-02-01 | 2 | 1 |
| 509921WB | Lavo LED ADA Wall Sconce | CAT7 | LAVO | 2026-03-01 | 4 | 1 |
| 509921WB | Lavo LED ADA Wall Sconce | CAT7 | LAVO | 2026-04-01 | 3 | 1 |
| 509921WB | Lavo LED ADA Wall Sconce | CAT7 | LAVO | 2026-06-01 | 2 | 1 |
| 509950WB | Lavo 28 Inch Round LED Pendant | CAT1 | LAVO | 2026-02-01 | 3 | 2 |
| 509950WB | Lavo 28 Inch Round LED Pendant | CAT1 | LAVO | 2026-03-01 | 1 | 1 |
| 509950WB | Lavo 28 Inch Round LED Pendant | CAT1 | LAVO | 2026-05-01 | 2 | 1 |
| 509950WB | Lavo 28 Inch Round LED Pendant | CAT1 | LAVO | 2026-06-01 | 2 | 2 |
| 509952WB | Lavo 39 Inch Round LED Pendant | CAT1 | LAVO | 2026-01-01 | 4 | 4 |
| 509952WB | Lavo 39 Inch Round LED Pendant | CAT1 | LAVO | 2026-02-01 | 6 | 4 |
| 509952WB | Lavo 39 Inch Round LED Pendant | CAT1 | LAVO | 2026-03-01 | 3 | 3 |
| 509952WB | Lavo 39 Inch Round LED Pendant | CAT1 | LAVO | 2026-04-01 | 4 | 2 |
| 509952WB | Lavo 39 Inch Round LED Pendant | CAT1 | LAVO | 2026-05-01 | 1 | 1 |
| 509952WB | Lavo 39 Inch Round LED Pendant | CAT1 | LAVO | 2026-06-01 | 2 | 1 |
| 509961WB | Lavo 48 Inch LED Island | CAT9 | LAVO | 2026-01-01 | 1 | 1 |
| 509961WB | Lavo 48 Inch LED Island | CAT9 | LAVO | 2026-02-01 | 1 | 1 |
| 509961WB | Lavo 48 Inch LED Island | CAT9 | LAVO | 2026-03-01 | 1 | 1 |
| 509961WB | Lavo 48 Inch LED Island | CAT9 | LAVO | 2026-04-01 | 1 | 1 |
| 510520HB | Chateau 2 Light ADA Wall Sconce | CAT12 | COL404 | 2026-03-01 | 4 | 3 |
| 510520HB | Chateau 2 Light ADA Wall Sconce | CAT12 | COL404 | 2026-04-01 | 4 | 1 |
| 510520HB | Chateau 2 Light ADA Wall Sconce | CAT12 | COL404 | 2026-05-01 | 2 | 1 |
| 510520HB | Chateau 2 Light ADA Wall Sconce | CAT12 | COL404 | 2026-06-01 | 8 | 1 |
| 510620CSL | Carlyle 2 Light ADA Wall Sconce | CAT12 | COL405 | 2026-02-01 | 2 | 1 |
| 510620CSL | Carlyle 2 Light ADA Wall Sconce | CAT12 | COL405 | 2026-03-01 | 2 | 2 |
| 510620CSL | Carlyle 2 Light ADA Wall Sconce | CAT12 | COL405 | 2026-05-01 | 4 | 1 |
| 511521WB | June 1 Light ADA Wall Sconce | CAT12 | JUNE | 2026-03-01 | 2 | 1 |
| 511521WB | June 1 Light ADA Wall Sconce | CAT12 | JUNE | 2026-05-01 | 4 | 2 |
| 511521WB | June 1 Light ADA Wall Sconce | CAT12 | JUNE | 2026-06-01 | 2 | 1 |
| 511571WB | June 8 Light Chandelier | CAT2 | JUNE | 2026-04-01 | 1 | 1 |
| 511571WB | June 8 Light Chandelier | CAT2 | JUNE | 2026-05-01 | 2 | 2 |
| 511571WB | June 8 Light Chandelier | CAT2 | JUNE | 2026-06-01 | 1 | 1 |
| 511760MG | Kiera 5 Light Island | CAT9 | KIERA | 2026-01-01 | 1 | 1 |
| 511760MG | Kiera 5 Light Island | CAT9 | KIERA | 2026-02-01 | 1 | 1 |
| 511760MG | Kiera 5 Light Island | CAT9 | KIERA | 2026-03-01 | 1 | 1 |
| 511760MG | Kiera 5 Light Island | CAT9 | KIERA | 2026-04-01 | 1 | 1 |
| 511760MG | Kiera 5 Light Island | CAT9 | KIERA | 2026-05-01 | 2 | 2 |
| 511771MG | Kiera (3 + 3) Light 2 Tier Chandelier | CAT2 | KIERA | 2026-03-01 | 2 | 2 |
| 511771MG | Kiera (3 + 3) Light 2 Tier Chandelier | CAT2 | KIERA | 2026-05-01 | 1 | 1 |
| 511772MG | Kiera (4 + 4) Light 2 Tier Chandelier | CAT2 | KIERA | 2026-02-01 | 2 | 2 |
| 511772MG | Kiera (4 + 4) Light 2 Tier Chandelier | CAT2 | KIERA | 2026-03-01 | 1 | 1 |
| 511772MG | Kiera (4 + 4) Light 2 Tier Chandelier | CAT2 | KIERA | 2026-05-01 | 2 | 1 |
| 511821BCG | Esperanza 11 Inch Wall Sconce | CAT7 | COL406 | 2026-01-01 | 3 | 2 |
| 511841BCG | Esperanza 18 Inch Flush Mount | CAT11 | COL406 | 2026-01-01 | 5 | 4 |
| 511841BCG | Esperanza 18 Inch Flush Mount | CAT11 | COL406 | 2026-02-01 | 3 | 3 |
| 511841BCG | Esperanza 18 Inch Flush Mount | CAT11 | COL406 | 2026-03-01 | 5 | 4 |
| 511841BCG | Esperanza 18 Inch Flush Mount | CAT11 | COL406 | 2026-04-01 | 6 | 3 |
| 511841BCG | Esperanza 18 Inch Flush Mount | CAT11 | COL406 | 2026-05-01 | 6 | 4 |
| 511855BCG | Esperanza 16 Inch Pendant | CAT1 | COL406 | 2026-02-01 | 1 | 1 |
| 511855BCG | Esperanza 16 Inch Pendant | CAT1 | COL406 | 2026-04-01 | 4 | 1 |
| 511855BCG | Esperanza 16 Inch Pendant | CAT1 | COL406 | 2026-05-01 | 2 | 2 |
| 511856BCG | Esperanza 25 Inch Pendant | CAT1 | COL406 | 2026-01-01 | 2 | 2 |
| 511856BCG | Esperanza 25 Inch Pendant | CAT1 | COL406 | 2026-02-01 | 3 | 3 |
| 511856BCG | Esperanza 25 Inch Pendant | CAT1 | COL406 | 2026-03-01 | 2 | 2 |
| 511856BCG | Esperanza 25 Inch Pendant | CAT1 | COL406 | 2026-04-01 | 4 | 3 |
| 511856BCG | Esperanza 25 Inch Pendant | CAT1 | COL406 | 2026-05-01 | 4 | 3 |
| 511857BCG | Esperanza 32 Inch Pendant | CAT1 | COL406 | 2026-01-01 | 1 | 1 |
| 511857BCG | Esperanza 32 Inch Pendant | CAT1 | COL406 | 2026-02-01 | 1 | 1 |
| 511857BCG | Esperanza 32 Inch Pendant | CAT1 | COL406 | 2026-03-01 | 5 | 5 |
| 511857BCG | Esperanza 32 Inch Pendant | CAT1 | COL406 | 2026-04-01 | 4 | 4 |
| 511857BCG | Esperanza 32 Inch Pendant | CAT1 | COL406 | 2026-05-01 | 3 | 3 |
| 511857BCG | Esperanza 32 Inch Pendant | CAT1 | COL406 | 2026-06-01 | 1 | 1 |
| 511858BCG | Esperanza 39 Inch Pendant | CAT1 | COL406 | 2025-12-01 | 1 | 1 |
| 511858BCG | Esperanza 39 Inch Pendant | CAT1 | COL406 | 2026-01-01 | 2 | 2 |
| 511858BCG | Esperanza 39 Inch Pendant | CAT1 | COL406 | 2026-02-01 | 2 | 2 |
| 512111PN | Portland 10 Inch LED Mini Pendant | CAT5 | COL407 | 2026-02-01 | 16 | 5 |
| 512111PN | Portland 10 Inch LED Mini Pendant | CAT5 | COL407 | 2026-05-01 | 1 | 1 |
| 512111WB | Portland 10 Inch LED Mini Pendant | CAT5 | COL407 | 2025-12-01 | 3 | 1 |
| 512111WB | Portland 10 Inch LED Mini Pendant | CAT5 | COL407 | 2026-01-01 | 3 | 1 |
| 512111WB | Portland 10 Inch LED Mini Pendant | CAT5 | COL407 | 2026-02-01 | 8 | 4 |
| 512111WB | Portland 10 Inch LED Mini Pendant | CAT5 | COL407 | 2026-03-01 | 5 | 2 |
| 512111WB | Portland 10 Inch LED Mini Pendant | CAT5 | COL407 | 2026-04-01 | 7 | 4 |
| 512111WB | Portland 10 Inch LED Mini Pendant | CAT5 | COL407 | 2026-05-01 | 4 | 2 |
| 512111WB | Portland 10 Inch LED Mini Pendant | CAT5 | COL407 | 2026-06-01 | 7 | 3 |
| 512112PN | Portland 10 Inch LED Mini Pendant | CAT5 | COL407 | 2026-03-01 | 1 | 1 |
| 512112PN | Portland 10 Inch LED Mini Pendant | CAT5 | COL407 | 2026-04-01 | 8 | 1 |
| 512112WB | Portland 10 Inch LED Mini Pendant | CAT5 | COL407 | 2026-01-01 | 1 | 1 |
| 512112WB | Portland 10 Inch LED Mini Pendant | CAT5 | COL407 | 2026-03-01 | 1 | 1 |
| 512141PN | Portland 10 Inch LED Flush Mount | CAT11 | COL407 | 2026-02-01 | 2 | 2 |
| 512141WB | Portland 10 Inch LED Flush Mount | CAT11 | COL407 | 2025-12-01 | 5 | 1 |
| 512141WB | Portland 10 Inch LED Flush Mount | CAT11 | COL407 | 2026-04-01 | 3 | 1 |
| 512141WB | Portland 10 Inch LED Flush Mount | CAT11 | COL407 | 2026-05-01 | 1 | 1 |
| 512142PN | Portland 16 Inch LED Flush Mount | CAT11 | COL407 | 2026-04-01 | 1 | 1 |
| 512142WB | Portland 16 Inch LED Flush Mount | CAT11 | COL407 | 2026-01-01 | 3 | 2 |
| 512142WB | Portland 16 Inch LED Flush Mount | CAT11 | COL407 | 2026-04-01 | 2 | 1 |
| 512155PN | Portland 16 Inch LED Pendant | CAT1 | COL407 | 2026-04-01 | 4 | 2 |
| 512155WB | Portland 16 Inch LED Pendant | CAT1 | COL407 | 2026-03-01 | 2 | 2 |
| 512155WB | Portland 16 Inch LED Pendant | CAT1 | COL407 | 2026-05-01 | 2 | 2 |
| 512155WB | Portland 16 Inch LED Pendant | CAT1 | COL407 | 2026-06-01 | 2 | 1 |
| 512156WB | Portland 16 Inch LED Pendant | CAT1 | COL407 | 2026-05-01 | 8 | 1 |
| 512511WB | Canterbury 10 Inch LED Mini Pendant | CAT5 | COL409 | 2026-01-01 | 4 | 2 |
| 512511WB | Canterbury 10 Inch LED Mini Pendant | CAT5 | COL409 | 2026-02-01 | 2 | 1 |
| 512511WB | Canterbury 10 Inch LED Mini Pendant | CAT5 | COL409 | 2026-03-01 | 7 | 2 |
| 512511WB | Canterbury 10 Inch LED Mini Pendant | CAT5 | COL409 | 2026-05-01 | 1 | 1 |
| 512511WB | Canterbury 10 Inch LED Mini Pendant | CAT5 | COL409 | 2026-06-01 | 3 | 1 |
| 512555WB | Canterbury 16 Inch LED Pendant | CAT1 | COL409 | 2026-02-01 | 2 | 1 |
| 512555WB | Canterbury 16 Inch LED Pendant | CAT1 | COL409 | 2026-04-01 | 1 | 1 |
| 512555WB | Canterbury 16 Inch LED Pendant | CAT1 | COL409 | 2026-06-01 | 1 | 1 |
| 512922PN | Provence 2 Light ADA Wall Sconce | CAT7 | COL410 | 2026-02-01 | 6 | 2 |
| 512922PN | Provence 2 Light ADA Wall Sconce | CAT7 | COL410 | 2026-05-01 | 2 | 1 |
| 512952PN | Provence Large Foyer (3+3 Light) | CAT4 | COL410 | 2025-12-01 | 1 | 1 |
| 512952PN | Provence Large Foyer (3+3 Light) | CAT4 | COL410 | 2026-03-01 | 1 | 1 |
| 512961PN | Provence 12 Light Island | CAT9 | COL410 | 2026-03-01 | 1 | 1 |
| 512961PN | Provence 12 Light Island | CAT9 | COL410 | 2026-06-01 | 1 | 1 |
| 512971PN | Provence 4 Light Chandelier | CAT2 | COL410 | 2026-01-01 | 1 | 1 |
| 512971PN | Provence 4 Light Chandelier | CAT2 | COL410 | 2026-02-01 | 1 | 1 |
| 512971PN | Provence 4 Light Chandelier | CAT2 | COL410 | 2026-03-01 | 5 | 4 |
| 512971PN | Provence 4 Light Chandelier | CAT2 | COL410 | 2026-05-01 | 1 | 1 |
| 512972PN | Provence 6 Light Chandelier | CAT2 | COL410 | 2026-01-01 | 1 | 1 |
| 512972PN | Provence 6 Light Chandelier | CAT2 | COL410 | 2026-02-01 | 2 | 2 |
| 512972PN | Provence 6 Light Chandelier | CAT2 | COL410 | 2026-03-01 | 3 | 3 |
| 512972PN | Provence 6 Light Chandelier | CAT2 | COL410 | 2026-04-01 | 2 | 2 |
| 512972PN | Provence 6 Light Chandelier | CAT2 | COL410 | 2026-05-01 | 2 | 2 |
| 513021WB | Ascher 1 Light Wall Sconce | CAT7 | COL411 | 2026-01-01 | 3 | 2 |
| 513021WB | Ascher 1 Light Wall Sconce | CAT7 | COL411 | 2026-02-01 | 3 | 2 |
| 513021WB | Ascher 1 Light Wall Sconce | CAT7 | COL411 | 2026-03-01 | 2 | 1 |
| 513021WB | Ascher 1 Light Wall Sconce | CAT7 | COL411 | 2026-04-01 | 2 | 1 |
| 513022WB | Ascher 2 Light Wall Sconce | CAT7 | COL411 | 2026-01-01 | 1 | 1 |
| 513022WB | Ascher 2 Light Wall Sconce | CAT7 | COL411 | 2026-02-01 | 4 | 3 |
| 513022WB | Ascher 2 Light Wall Sconce | CAT7 | COL411 | 2026-03-01 | 2 | 1 |
| 513022WB | Ascher 2 Light Wall Sconce | CAT7 | COL411 | 2026-04-01 | 1 | 1 |
| 513022WB | Ascher 2 Light Wall Sconce | CAT7 | COL411 | 2026-05-01 | 2 | 1 |
| 513061WB | Ascher 6 Light Island | CAT9 | COL411 | 2026-01-01 | 1 | 1 |
| 513061WB | Ascher 6 Light Island | CAT9 | COL411 | 2026-02-01 | 1 | 1 |
| 513061WB | Ascher 6 Light Island | CAT9 | COL411 | 2026-05-01 | 1 | 1 |
| 513071WB | Ascher 4 Light Chandelier | CAT2 | COL411 | 2026-02-01 | 1 | 1 |
| 513071WB | Ascher 4 Light Chandelier | CAT2 | COL411 | 2026-05-01 | 1 | 1 |
| 513071WB | Ascher 4 Light Chandelier | CAT2 | COL411 | 2026-06-01 | 1 | 1 |
| 513072WB | Ascher 6 Light Chandelier | CAT2 | COL411 | 2026-01-01 | 1 | 1 |
| 513072WB | Ascher 6 Light Chandelier | CAT2 | COL411 | 2026-04-01 | 1 | 1 |
| 513073WB | Ascher 8 Light Chandelier | CAT2 | COL411 | 2026-01-01 | 1 | 1 |
| 513073WB | Ascher 8 Light Chandelier | CAT2 | COL411 | 2026-02-01 | 1 | 1 |
| 513131BNB | Ponti 1 Light ADA Bath | CAT3 | PONTI | 2026-01-01 | 4 | 2 |
| 513131BNB | Ponti 1 Light ADA Bath | CAT3 | PONTI | 2026-02-01 | 3 | 1 |
| 513131BNB | Ponti 1 Light ADA Bath | CAT3 | PONTI | 2026-04-01 | 5 | 3 |
| 513132BNB | Ponti 2 Light ADA Bath | CAT3 | PONTI | 2026-03-01 | 2 | 1 |
| 513133BNB | Ponti 3 Light ADA Bath | CAT3 | PONTI | 2025-12-01 | 1 | 1 |
| 513133BNB | Ponti 3 Light ADA Bath | CAT3 | PONTI | 2026-02-01 | 2 | 2 |
| 513133BNB | Ponti 3 Light ADA Bath | CAT3 | PONTI | 2026-03-01 | 3 | 2 |
| 513133BNB | Ponti 3 Light ADA Bath | CAT3 | PONTI | 2026-04-01 | 1 | 1 |
| 513133BNB | Ponti 3 Light ADA Bath | CAT3 | PONTI | 2026-05-01 | 3 | 2 |
| 513133BNB | Ponti 3 Light ADA Bath | CAT3 | PONTI | 2026-06-01 | 1 | 1 |
| 513134BNB | Ponti 4 Light ADA Bath | CAT3 | PONTI | 2026-01-01 | 7 | 2 |
| 513134BNB | Ponti 4 Light ADA Bath | CAT3 | PONTI | 2026-02-01 | 1 | 1 |
| 513134BNB | Ponti 4 Light ADA Bath | CAT3 | PONTI | 2026-03-01 | 4 | 3 |
| 513134BNB | Ponti 4 Light ADA Bath | CAT3 | PONTI | 2026-04-01 | 4 | 3 |
| 513134BNB | Ponti 4 Light ADA Bath | CAT3 | PONTI | 2026-05-01 | 2 | 1 |
| 513135BNB | Ponti 5 Light ADA Bath | CAT3 | PONTI | 2026-01-01 | 1 | 1 |
| 513135BNB | Ponti 5 Light ADA Bath | CAT3 | PONTI | 2026-03-01 | 2 | 1 |
| 513135BNB | Ponti 5 Light ADA Bath | CAT3 | PONTI | 2026-04-01 | 1 | 1 |
| 513136BNB | Ponti 6 Light ADA Bath | CAT3 | PONTI | 2026-04-01 | 2 | 1 |
| 513136BNB | Ponti 6 Light ADA Bath | CAT3 | PONTI | 2026-05-01 | 3 | 2 |
| 513141BNB | Ponti 3 Light Semi Flush | CAT6 | PONTI | 2026-03-01 | 4 | 3 |
| 513141BNB | Ponti 3 Light Semi Flush | CAT6 | PONTI | 2026-04-01 | 1 | 1 |
| 513141BNB | Ponti 3 Light Semi Flush | CAT6 | PONTI | 2026-06-01 | 1 | 1 |
| 513161BNB | Ponti 6 Light Island | CAT9 | PONTI | 2025-12-01 | 1 | 1 |
| 513161BNB | Ponti 6 Light Island | CAT9 | PONTI | 2026-03-01 | 2 | 1 |
| 513172BNB | Ponti 8 Light Chandelier | CAT2 | PONTI | 2026-01-01 | 1 | 1 |
| 513172BNB | Ponti 8 Light Chandelier | CAT2 | PONTI | 2026-06-01 | 1 | 1 |
| 513241PN | Carson 18 Inch Convertible Pendant / Semi Flush | CAT1 | COL412 | 2026-04-01 | 1 | 1 |
| 513241PN | Carson 18 Inch Convertible Pendant / Semi Flush | CAT1 | COL412 | 2026-05-01 | 1 | 1 |
| 513255PN | Carson 26 Inch Pendant | CAT1 | COL412 | 2026-01-01 | 51 | 1 |
| 513311MB | Lennox 9 Inch Mini Pendant | CAT5 | COL413 | 2026-01-01 | 2 | 1 |
| 513311MB | Lennox 9 Inch Mini Pendant | CAT5 | COL413 | 2026-02-01 | 4 | 2 |
| 513311MB | Lennox 9 Inch Mini Pendant | CAT5 | COL413 | 2026-03-01 | 1 | 1 |
| 513311MB | Lennox 9 Inch Mini Pendant | CAT5 | COL413 | 2026-05-01 | 3 | 1 |
| 513311NB | Lennox 9 Inch Mini Pendant | CAT5 | COL413 | 2026-01-01 | 3 | 1 |
| 513311NB | Lennox 9 Inch Mini Pendant | CAT5 | COL413 | 2026-02-01 | 6 | 4 |
| 513311NB | Lennox 9 Inch Mini Pendant | CAT5 | COL413 | 2026-03-01 | 1 | 1 |
| 513311PN | Lennox 9 Inch Mini Pendant | CAT5 | COL413 | 2026-04-01 | 2 | 1 |
| 513311PN | Lennox 9 Inch Mini Pendant | CAT5 | COL413 | 2026-05-01 | 1 | 1 |
| 513421BPN | Tahoe 10 Inch ADA Wall Sconce | CAT7 | TAHOE | 2026-05-01 | 2 | 1 |
| 513473BPN | Tahoe 7 Light Chandelier | CAT2 | TAHOE | 2026-05-01 | 1 | 1 |
| 513622BWB | Redding 2 Light LED Wall Sconce | CAT7 | COL414 | 2026-02-01 | 6 | 3 |
| 513622BWB | Redding 2 Light LED Wall Sconce | CAT7 | COL414 | 2026-03-01 | 22 | 7 |
| 513622BWB | Redding 2 Light LED Wall Sconce | CAT7 | COL414 | 2026-04-01 | 5 | 3 |
| 513622BWB | Redding 2 Light LED Wall Sconce | CAT7 | COL414 | 2026-05-01 | 5 | 4 |
| 513622BWB | Redding 2 Light LED Wall Sconce | CAT7 | COL414 | 2026-06-01 | 2 | 1 |
| 513645BWB | Redding 3 Light LED Semi Flush | CAT6 | COL414 | 2026-03-01 | 3 | 3 |
| 513645BWB | Redding 3 Light LED Semi Flush | CAT6 | COL414 | 2026-04-01 | 2 | 2 |
| 513645BWB | Redding 3 Light LED Semi Flush | CAT6 | COL414 | 2026-06-01 | 1 | 1 |
| 513661BWB | Redding 2 Light LED Island | CAT9 | COL414 | 2025-12-01 | 2 | 2 |
| 513661BWB | Redding 2 Light LED Island | CAT9 | COL414 | 2026-01-01 | 6 | 3 |
| 513661BWB | Redding 2 Light LED Island | CAT9 | COL414 | 2026-02-01 | 6 | 3 |
| 513661BWB | Redding 2 Light LED Island | CAT9 | COL414 | 2026-03-01 | 6 | 4 |
| 513661BWB | Redding 2 Light LED Island | CAT9 | COL414 | 2026-04-01 | 4 | 2 |
| 513661BWB | Redding 2 Light LED Island | CAT9 | COL414 | 2026-05-01 | 2 | 2 |
| 513661BWB | Redding 2 Light LED Island | CAT9 | COL414 | 2026-06-01 | 3 | 2 |
| 513671BWB | Redding 5 Light LED Chandelier | CAT2 | COL414 | 2025-12-01 | 4 | 2 |
| 513671BWB | Redding 5 Light LED Chandelier | CAT2 | COL414 | 2026-01-01 | 2 | 2 |
| 513671BWB | Redding 5 Light LED Chandelier | CAT2 | COL414 | 2026-02-01 | 6 | 6 |
| 513671BWB | Redding 5 Light LED Chandelier | CAT2 | COL414 | 2026-03-01 | 6 | 5 |
| 513671BWB | Redding 5 Light LED Chandelier | CAT2 | COL414 | 2026-04-01 | 6 | 6 |
| 513671BWB | Redding 5 Light LED Chandelier | CAT2 | COL414 | 2026-05-01 | 3 | 3 |
| 513671BWB | Redding 5 Light LED Chandelier | CAT2 | COL414 | 2026-06-01 | 3 | 3 |
| 513672BWB | Redding 7 Light LED Chandelier | CAT2 | COL414 | 2026-01-01 | 5 | 5 |
| 513672BWB | Redding 7 Light LED Chandelier | CAT2 | COL414 | 2026-02-01 | 3 | 3 |
| 513672BWB | Redding 7 Light LED Chandelier | CAT2 | COL414 | 2026-03-01 | 2 | 2 |
| 513672BWB | Redding 7 Light LED Chandelier | CAT2 | COL414 | 2026-04-01 | 2 | 2 |
| 513672BWB | Redding 7 Light LED Chandelier | CAT2 | COL414 | 2026-05-01 | 1 | 1 |
| 513672BWB | Redding 7 Light LED Chandelier | CAT2 | COL414 | 2026-06-01 | 1 | 1 |
| 513673BWB | Redding 2 Tier LED Chandelier (4+8 Light) | CAT2 | COL414 | 2025-12-01 | 2 | 2 |
| 513673BWB | Redding 2 Tier LED Chandelier (4+8 Light) | CAT2 | COL414 | 2026-05-01 | 1 | 1 |
| 513721BNB | Marcel 1 Light Wall Sconce | CAT7 | COL415 | 2025-12-01 | 2 | 1 |
| 513721BNB | Marcel 1 Light Wall Sconce | CAT7 | COL415 | 2026-01-01 | 4 | 2 |
| 513721BNB | Marcel 1 Light Wall Sconce | CAT7 | COL415 | 2026-02-01 | 2 | 1 |
| 513721BNB | Marcel 1 Light Wall Sconce | CAT7 | COL415 | 2026-06-01 | 2 | 1 |
| 513771BNB | Marcel 3 Light Chandeleir | CAT2 | COL415 | 2026-02-01 | 1 | 1 |
| 513771BNB | Marcel 3 Light Chandeleir | CAT2 | COL415 | 2026-03-01 | 1 | 1 |
| 513771BNB | Marcel 3 Light Chandeleir | CAT2 | COL415 | 2026-05-01 | 1 | 1 |
| 514045MB | Cupola 4 Light Semi Flush | CAT6 | COL416 | 2025-12-01 | 1 | 1 |
| 514045MB | Cupola 4 Light Semi Flush | CAT6 | COL416 | 2026-01-01 | 1 | 1 |
| 514051MB | Cupola 5 Light Large Foyer | CAT4 | COL416 | 2026-04-01 | 1 | 1 |
| 514122BPN | Bruno 2 Light Wall Sconce | CAT7 | BRUNO | 2025-12-01 | 1 | 1 |
| 514122BPN | Bruno 2 Light Wall Sconce | CAT7 | BRUNO | 2026-02-01 | 1 | 1 |
| 514161BPN | Bruno 6 Light Island | CAT9 | BRUNO | 2026-02-01 | 1 | 1 |
| 514161BPN | Bruno 6 Light Island | CAT9 | BRUNO | 2026-03-01 | 1 | 1 |
| 514173BPN | Bruno 8 Light Chandelier | CAT2 | BRUNO | 2026-01-01 | 1 | 1 |
| 514173BPN | Bruno 8 Light Chandelier | CAT2 | BRUNO | 2026-02-01 | 1 | 1 |
| 514323NB | Sophia 3 Light Wall Sconce | CAT7 | COL417 | 2026-01-01 | 2 | 1 |
| 514323NB | Sophia 3 Light Wall Sconce | CAT7 | COL417 | 2026-02-01 | 2 | 2 |
| 514323NB | Sophia 3 Light Wall Sconce | CAT7 | COL417 | 2026-03-01 | 3 | 2 |
| 514323NB | Sophia 3 Light Wall Sconce | CAT7 | COL417 | 2026-04-01 | 1 | 1 |
| 514323PN | Sophia 3 Light Wall Sconce | CAT7 | COL417 | 2026-03-01 | 3 | 2 |
| 514323PN | Sophia 3 Light Wall Sconce | CAT7 | COL417 | 2026-05-01 | 1 | 1 |
| 514361NB | Sophia 6 Light Island | CAT9 | COL417 | 2026-02-01 | 1 | 1 |
| 514361NB | Sophia 6 Light Island | CAT9 | COL417 | 2026-05-01 | 1 | 1 |
| 514371NB | Sophia 4 Light Chandelier | CAT2 | COL417 | 2026-02-01 | 1 | 1 |
| 514371NB | Sophia 4 Light Chandelier | CAT2 | COL417 | 2026-04-01 | 1 | 1 |
| 514373NB | Sophia 8 Light Chandelier | CAT2 | COL417 | 2026-01-01 | 3 | 3 |
| 514373NB | Sophia 8 Light Chandelier | CAT2 | COL417 | 2026-02-01 | 1 | 1 |
| 514555GLD | Aster 3 Light Pendant | CAT1 | ASTER | 2026-02-01 | 1 | 1 |
| 514555GLD | Aster 3 Light Pendant | CAT1 | ASTER | 2026-04-01 | 1 | 1 |
| 514691GLD | Aster 3 Light Table Lamp | CAT24 | ASTER | 2026-01-01 | 1 | 1 |
| 514691GLD | Aster 3 Light Table Lamp | CAT24 | ASTER | 2026-02-01 | 2 | 1 |
| 514721PBB | Piaga 24" Wall Sconce | CAT7 | PIAGA | 2026-01-01 | 7 | 3 |
| 514721PBB | Piaga 24" Wall Sconce | CAT7 | PIAGA | 2026-02-01 | 6 | 1 |
| 514721PBB | Piaga 24" Wall Sconce | CAT7 | PIAGA | 2026-03-01 | 2 | 1 |
| 514721PBN | Piaga 24" Wall Sconce | CAT7 | PIAGA | 2026-01-01 | 11 | 2 |
| 514721PBN | Piaga 24" Wall Sconce | CAT7 | PIAGA | 2026-02-01 | 1 | 1 |
| 514721PBN | Piaga 24" Wall Sconce | CAT7 | PIAGA | 2026-04-01 | 2 | 1 |
| 514721PBN | Piaga 24" Wall Sconce | CAT7 | PIAGA | 2026-05-01 | 4 | 1 |
| 514721PBW | Piaga 24" Wall Sconce | CAT7 | PIAGA | 2026-01-01 | 6 | 2 |
| 514721PBW | Piaga 24" Wall Sconce | CAT7 | PIAGA | 2026-05-01 | 2 | 2 |
| 514891GD | Dahlia 6 Light Table Lamp | CAT24 | COL418 | 2026-01-01 | 1 | 1 |
| 514891GD | Dahlia 6 Light Table Lamp | CAT24 | COL418 | 2026-02-01 | 1 | 1 |
| 514921MB | Sanibel 5 Inch ADA Wall Sconce | CAT7 | COL419 | 2026-01-01 | 2 | 1 |
| 514955MB | Sanibel 26 Inch Pendant | CAT1 | COL419 | 2026-04-01 | 1 | 1 |
| 514957MB | Sanibel 42 Inch Pendant | CAT1 | COL419 | 2026-04-01 | 2 | 2 |
| 514961MB | Sanibel 44 Inch Island | CAT9 | COL419 | 2026-02-01 | 2 | 2 |
| 514961MB | Sanibel 44 Inch Island | CAT9 | COL419 | 2026-03-01 | 1 | 1 |
| 514962MB | Sanibel 57 Inch Island | CAT9 | COL419 | 2026-03-01 | 2 | 2 |
| 514962MB | Sanibel 57 Inch Island | CAT9 | COL419 | 2026-04-01 | 1 | 1 |
| 514962MB | Sanibel 57 Inch Island | CAT9 | COL419 | 2026-05-01 | 1 | 1 |
| 515021OL | Maurelle 8 Inch Wall Sconce | CAT7 | COL420 | 2026-03-01 | 4 | 2 |
| 515021OL | Maurelle 8 Inch Wall Sconce | CAT7 | COL420 | 2026-05-01 | 4 | 1 |
| 515021OL | Maurelle 8 Inch Wall Sconce | CAT7 | COL420 | 2026-06-01 | 4 | 1 |
| 515045OL | Maurelle 17 Inch Semi Flush | CAT6 | COL420 | 2025-12-01 | 4 | 3 |
| 515045OL | Maurelle 17 Inch Semi Flush | CAT6 | COL420 | 2026-01-01 | 39 | 21 |
| 515045OL | Maurelle 17 Inch Semi Flush | CAT6 | COL420 | 2026-02-01 | 17 | 12 |
| 515045OL | Maurelle 17 Inch Semi Flush | CAT6 | COL420 | 2026-03-01 | 13 | 10 |
| 515045OL | Maurelle 17 Inch Semi Flush | CAT6 | COL420 | 2026-04-01 | 18 | 18 |
| 515045OL | Maurelle 17 Inch Semi Flush | CAT6 | COL420 | 2026-05-01 | 19 | 14 |
| 515045OL | Maurelle 17 Inch Semi Flush | CAT6 | COL420 | 2026-06-01 | 7 | 5 |
| 515050OL | Maurelle 27 Inch Pendant | CAT1 | COL420 | 2025-12-01 | 1 | 1 |
| 515050OL | Maurelle 27 Inch Pendant | CAT1 | COL420 | 2026-01-01 | 13 | 13 |
| 515050OL | Maurelle 27 Inch Pendant | CAT1 | COL420 | 2026-02-01 | 9 | 8 |
| 515050OL | Maurelle 27 Inch Pendant | CAT1 | COL420 | 2026-03-01 | 6 | 6 |
| 515050OL | Maurelle 27 Inch Pendant | CAT1 | COL420 | 2026-04-01 | 14 | 11 |
| 515050OL | Maurelle 27 Inch Pendant | CAT1 | COL420 | 2026-05-01 | 10 | 8 |
| 515050OL | Maurelle 27 Inch Pendant | CAT1 | COL420 | 2026-06-01 | 2 | 2 |
| 515056OL | Maurelle 36 Inch Pendant | CAT1 | COL420 | 2025-12-01 | 2 | 2 |
| 515056OL | Maurelle 36 Inch Pendant | CAT1 | COL420 | 2026-01-01 | 1 | 1 |
| 515056OL | Maurelle 36 Inch Pendant | CAT1 | COL420 | 2026-02-01 | 3 | 3 |
| 515056OL | Maurelle 36 Inch Pendant | CAT1 | COL420 | 2026-03-01 | 2 | 2 |
| 515056OL | Maurelle 36 Inch Pendant | CAT1 | COL420 | 2026-04-01 | 3 | 3 |
| 515056OL | Maurelle 36 Inch Pendant | CAT1 | COL420 | 2026-05-01 | 2 | 2 |
| 515061OL | Maurelle 45 Inch Island | CAT9 | COL420 | 2025-12-01 | 1 | 1 |
| 515061OL | Maurelle 45 Inch Island | CAT9 | COL420 | 2026-01-01 | 2 | 2 |
| 515061OL | Maurelle 45 Inch Island | CAT9 | COL420 | 2026-02-01 | 5 | 5 |
| 515061OL | Maurelle 45 Inch Island | CAT9 | COL420 | 2026-04-01 | 3 | 2 |
| 515141OL | Samal 12 in Flush Mount | CAT11 | SAMAL | 2026-01-01 | 5 | 5 |
| 515141OL | Samal 12 in Flush Mount | CAT11 | SAMAL | 2026-02-01 | 5 | 5 |
| 515141OL | Samal 12 in Flush Mount | CAT11 | SAMAL | 2026-03-01 | 2 | 2 |
| 515141OL | Samal 12 in Flush Mount | CAT11 | SAMAL | 2026-04-01 | 4 | 3 |
| 515141OL | Samal 12 in Flush Mount | CAT11 | SAMAL | 2026-05-01 | 3 | 3 |
| 515145OL | Samal 21 in Pendant | CAT1 | SAMAL | 2025-12-01 | 8 | 2 |
| 515145OL | Samal 21 in Pendant | CAT1 | SAMAL | 2026-01-01 | 7 | 7 |
| 515145OL | Samal 21 in Pendant | CAT1 | SAMAL | 2026-02-01 | 6 | 6 |
| 515145OL | Samal 21 in Pendant | CAT1 | SAMAL | 2026-03-01 | 12 | 7 |
| 515145OL | Samal 21 in Pendant | CAT1 | SAMAL | 2026-04-01 | 1 | 1 |
| 515145OL | Samal 21 in Pendant | CAT1 | SAMAL | 2026-05-01 | 14 | 9 |
| 515145OL | Samal 21 in Pendant | CAT1 | SAMAL | 2026-06-01 | 3 | 2 |
| 515155OL | Samal 21 Inch Pendant | CAT1 | SAMAL | 2025-12-01 | 1 | 1 |
| 515155OL | Samal 21 Inch Pendant | CAT1 | SAMAL | 2026-01-01 | 6 | 5 |
| 515155OL | Samal 21 Inch Pendant | CAT1 | SAMAL | 2026-02-01 | 17 | 8 |
| 515155OL | Samal 21 Inch Pendant | CAT1 | SAMAL | 2026-03-01 | 8 | 7 |
| 515155OL | Samal 21 Inch Pendant | CAT1 | SAMAL | 2026-04-01 | 14 | 9 |
| 515155OL | Samal 21 Inch Pendant | CAT1 | SAMAL | 2026-05-01 | 15 | 12 |
| 515155OL | Samal 21 Inch Pendant | CAT1 | SAMAL | 2026-06-01 | 4 | 4 |
| 515156OL | Samal 25 Inch Pendant | CAT1 | SAMAL | 2025-12-01 | 4 | 3 |
| 515156OL | Samal 25 Inch Pendant | CAT1 | SAMAL | 2026-01-01 | 6 | 6 |
| 515156OL | Samal 25 Inch Pendant | CAT1 | SAMAL | 2026-02-01 | 8 | 6 |
| 515156OL | Samal 25 Inch Pendant | CAT1 | SAMAL | 2026-03-01 | 5 | 5 |
| 515156OL | Samal 25 Inch Pendant | CAT1 | SAMAL | 2026-04-01 | 8 | 7 |
| 515156OL | Samal 25 Inch Pendant | CAT1 | SAMAL | 2026-05-01 | 4 | 4 |
| 515156OL | Samal 25 Inch Pendant | CAT1 | SAMAL | 2026-06-01 | 4 | 2 |
| 515241MB | Seychelles 16 Inch Flush Mount | CAT11 | COL421 | 2025-12-01 | 1 | 1 |
| 515241MB | Seychelles 16 Inch Flush Mount | CAT11 | COL421 | 2026-01-01 | 2 | 2 |
| 515241MB | Seychelles 16 Inch Flush Mount | CAT11 | COL421 | 2026-03-01 | 14 | 1 |
| 515241MB | Seychelles 16 Inch Flush Mount | CAT11 | COL421 | 2026-04-01 | 4 | 2 |
| 515241MB | Seychelles 16 Inch Flush Mount | CAT11 | COL421 | 2026-05-01 | 1 | 1 |
| 515261MB | Seychelles 46 Inch Island | CAT9 | COL421 | 2025-12-01 | 2 | 2 |
| 515261MB | Seychelles 46 Inch Island | CAT9 | COL421 | 2026-04-01 | 1 | 1 |
| 515345MB | Tablas 16 Inch Semi Flush | CAT6 | COL422 | 2026-02-01 | 1 | 1 |
| 515355MB | Tablas 28 Inch Pendant | CAT1 | COL422 | 2026-02-01 | 1 | 1 |
| 515355MB | Tablas 28 Inch Pendant | CAT1 | COL422 | 2026-05-01 | 1 | 1 |
| 515445MB | Cebu 16 Inch Semi Flush | CAT6 | CEBU | 2026-02-01 | 1 | 1 |
| 515445MB | Cebu 16 Inch Semi Flush | CAT6 | CEBU | 2026-04-01 | 2 | 2 |
| 515445MB | Cebu 16 Inch Semi Flush | CAT6 | CEBU | 2026-05-01 | 1 | 1 |
| 515445MB | Cebu 16 Inch Semi Flush | CAT6 | CEBU | 2026-06-01 | 1 | 1 |
| 515455MB | Cebu 20 Inch Pendant | CAT1 | CEBU | 2026-02-01 | 2 | 2 |
| 515456MB | Cebu 26 Inch Pendant | CAT1 | CEBU | 2026-02-01 | 1 | 1 |
| 515456MB | Cebu 26 Inch Pendant | CAT1 | CEBU | 2026-03-01 | 1 | 1 |
| 515456MB | Cebu 26 Inch Pendant | CAT1 | CEBU | 2026-05-01 | 2 | 1 |
| 515456MB | Cebu 26 Inch Pendant | CAT1 | CEBU | 2026-06-01 | 1 | 1 |
| 515461MB | Cebu 44 Inch Island | CAT9 | CEBU | 2026-01-01 | 2 | 2 |
| 515461MB | Cebu 44 Inch Island | CAT9 | CEBU | 2026-02-01 | 1 | 1 |
| 515461MB | Cebu 44 Inch Island | CAT9 | CEBU | 2026-04-01 | 2 | 1 |
| 515461MB | Cebu 44 Inch Island | CAT9 | CEBU | 2026-05-01 | 1 | 1 |
| 515541MB | Madura 16 Inch Flush Mount | CAT11 | COL423 | 2026-01-01 | 2 | 1 |
| 515541MB | Madura 16 Inch Flush Mount | CAT11 | COL423 | 2026-06-01 | 1 | 1 |
| 515555MB | Madura 22 Inch Pendant | CAT1 | COL423 | 2026-04-01 | 2 | 1 |
| 515561MB | Madura 42 Inch Island | CAT9 | COL423 | 2026-01-01 | 1 | 1 |
| 515561MB | Madura 42 Inch Island | CAT9 | COL423 | 2026-04-01 | 1 | 1 |
| 515561MB | Madura 42 Inch Island | CAT9 | COL423 | 2026-05-01 | 2 | 2 |
| 516055MB | Marco 1 LT Pendant | CAT1 | MARCO | 2026-02-01 | 1 | 1 |
| 516055MB | Marco 1 LT Pendant | CAT1 | MARCO | 2026-04-01 | 4 | 2 |
| 516055WB | Marco 1 LT Pendant | CAT1 | MARCO | 2026-01-01 | 2 | 1 |
| 516055WB | Marco 1 LT Pendant | CAT1 | MARCO | 2026-04-01 | 1 | 1 |
| 516245WMB | Fresno Flush Mount / Wall Sconce | CAT11 | COL424 | 2026-01-01 | 1 | 1 |
| 516245WMB | Fresno Flush Mount / Wall Sconce | CAT11 | COL424 | 2026-02-01 | 2 | 2 |
| 516261WMB | Fresno 4 LT Island | CAT9 | COL424 | 2025-12-01 | 1 | 1 |
| 516261WMB | Fresno 4 LT Island | CAT9 | COL424 | 2026-02-01 | 1 | 1 |
| 516271WMB | Fresno 5LT LED Chandelier | CAT2 | COL424 | 2026-04-01 | 1 | 1 |
| 516341WB | Lotus 10" Flush Mount | CAT11 | LOTUS | 2026-01-01 | 1 | 1 |
| 516341WB | Lotus 10" Flush Mount | CAT11 | LOTUS | 2026-02-01 | 1 | 1 |
| 516341WB | Lotus 10" Flush Mount | CAT11 | LOTUS | 2026-03-01 | 1 | 1 |
| 516342WB | Lotus 14" Flush Mount | CAT11 | LOTUS | 2026-02-01 | 1 | 1 |
| 516342WB | Lotus 14" Flush Mount | CAT11 | LOTUS | 2026-03-01 | 1 | 1 |
| 516521MB | Quadra ADA Wall Sconce | CAT7 | COL425 | 2025-12-01 | 1 | 1 |
| 516521MB | Quadra ADA Wall Sconce | CAT7 | COL425 | 2026-02-01 | 2 | 1 |
| 516521MB | Quadra ADA Wall Sconce | CAT7 | COL425 | 2026-03-01 | 2 | 1 |
| 516521MB | Quadra ADA Wall Sconce | CAT7 | COL425 | 2026-05-01 | 1 | 1 |
| 517055WY | Flor 18 in Pendant | CAT1 | FLOR | 2026-03-01 | 1 | 1 |
| 517055WY | Flor 18 in Pendant | CAT1 | FLOR | 2026-05-01 | 3 | 2 |
| 517055WY | Flor 18 in Pendant | CAT1 | FLOR | 2026-06-01 | 1 | 1 |
| 517056WG | Flor 26 in Pendant | CAT1 | FLOR | 2026-04-01 | 1 | 1 |
| 517361MB | Anel 3LT Island | CAT9 | ANEL | 2026-01-01 | 1 | 1 |
| 517361MB | Anel 3LT Island | CAT9 | ANEL | 2026-04-01 | 1 | 1 |
| 517371MB | Anel 3LT LED Chandelier | CAT1 | ANEL | 2026-01-01 | 1 | 1 |
| 517372MB | Anel 5LT LED Chandelier | CAT1 | ANEL | 2026-03-01 | 1 | 1 |
| 517461WNB | Tres 6 LT Island | CAT9 | TRES | 2026-04-01 | 1 | 1 |
| 517555WB | Hugo  14" Kitchen Pendant Winter Brass | CAT1 | HUGO | 2026-02-01 | 1 | 1 |
| 517555WB | Hugo  14" Kitchen Pendant Winter Brass | CAT1 | HUGO | 2026-04-01 | 2 | 1 |
| 517721HBR | Venus 2 Light Wall Sconce | CAT7 | VENUS | 2026-04-01 | 2 | 1 |
| 517771HBR | Venus 6 Light Chandelier | CAT2 | VENUS | 2026-04-01 | 2 | 1 |
| 517911MB | Cores Small Grey Mini Pendant | CAT1 | CORES | 2026-03-01 | 1 | 1 |
| 517912MB | Cores Medium Purple Mini Pendant | CAT1 | CORES | 2026-04-01 | 2 | 1 |
| 517912MB | Cores Medium Purple Mini Pendant | CAT1 | CORES | 2026-05-01 | 3 | 1 |
| 517913MB | Cores Large Green Mini Pendant | CAT1 | CORES | 2026-04-01 | 3 | 1 |
| 518321MB | Chico 22" LED Wall Sconce | CAT7 | CHICO | 2026-01-01 | 1 | 1 |
| 518321MB | Chico 22" LED Wall Sconce | CAT7 | CHICO | 2026-05-01 | 1 | 1 |
| 518361MB | Chico 44" LED Island Light | CAT9 | CHICO | 2026-02-01 | 1 | 1 |
| 518361MB | Chico 44" LED Island Light | CAT9 | CHICO | 2026-04-01 | 2 | 2 |
| 518361MB | Chico 44" LED Island Light | CAT9 | CHICO | 2026-06-01 | 3 | 3 |
| 518421WB | Meridian 22" LED Wall Sconce | CAT7 | COL428 | 2026-02-01 | 2 | 1 |
| 518461WB | Meridian 48" LED Island Light | CAT1 | COL428 | 2026-03-01 | 1 | 1 |
| 518461WB | Meridian 48" LED Island Light | CAT1 | COL428 | 2026-04-01 | 1 | 1 |
| 518462WB | Meridian 60" LED Island Light | CAT1 | COL428 | 2026-02-01 | 2 | 2 |
| 518462WB | Meridian 60" LED Island Light | CAT1 | COL428 | 2026-03-01 | 1 | 1 |
| 518462WB | Meridian 60" LED Island Light | CAT1 | COL428 | 2026-05-01 | 1 | 1 |
| 518521NG | Grace Wall Sconce | CAT7 | GRACE | 2026-01-01 | 1 | 1 |
| 518521NG | Grace Wall Sconce | CAT7 | GRACE | 2026-03-01 | 4 | 3 |
| 518521NG | Grace Wall Sconce | CAT7 | GRACE | 2026-05-01 | 2 | 1 |
| 518555NG | Grace 2 Tier Pendant | CAT1 | GRACE | 2025-12-01 | 1 | 1 |
| 518555NG | Grace 2 Tier Pendant | CAT1 | GRACE | 2026-01-01 | 1 | 1 |
| 518555NG | Grace 2 Tier Pendant | CAT1 | GRACE | 2026-02-01 | 1 | 1 |
| 518555NG | Grace 2 Tier Pendant | CAT1 | GRACE | 2026-05-01 | 2 | 1 |
| 518555NG | Grace 2 Tier Pendant | CAT1 | GRACE | 2026-06-01 | 1 | 1 |
| 518561NG | Grace 44" Island Light | CAT9 | GRACE | 2026-03-01 | 1 | 1 |
| 518721WB | Demi LED Green Wall Sconce | CAT7 | DEMI | 2026-01-01 | 5 | 3 |
| 518721WB | Demi LED Green Wall Sconce | CAT7 | DEMI | 2026-02-01 | 2 | 2 |
| 518721WB | Demi LED Green Wall Sconce | CAT7 | DEMI | 2026-03-01 | 2 | 2 |
| 518721WB | Demi LED Green Wall Sconce | CAT7 | DEMI | 2026-04-01 | 3 | 2 |
| 518721WB | Demi LED Green Wall Sconce | CAT7 | DEMI | 2026-05-01 | 1 | 1 |
| 518722WB | Demi LED Pink Wall Sconce | CAT7 | DEMI | 2026-01-01 | 2 | 1 |
| 518722WB | Demi LED Pink Wall Sconce | CAT7 | DEMI | 2026-03-01 | 2 | 1 |
| 518722WB | Demi LED Pink Wall Sconce | CAT7 | DEMI | 2026-04-01 | 5 | 3 |
| 518755WB | Demi LED Green Pendant | CAT1 | DEMI | 2025-12-01 | 2 | 1 |
| 518755WB | Demi LED Green Pendant | CAT1 | DEMI | 2026-01-01 | 3 | 2 |
| 518755WB | Demi LED Green Pendant | CAT1 | DEMI | 2026-02-01 | 7 | 5 |
| 518755WB | Demi LED Green Pendant | CAT1 | DEMI | 2026-03-01 | 3 | 3 |
| 518755WB | Demi LED Green Pendant | CAT1 | DEMI | 2026-04-01 | 11 | 7 |
| 518755WB | Demi LED Green Pendant | CAT1 | DEMI | 2026-05-01 | 5 | 4 |
| 518755WB | Demi LED Green Pendant | CAT1 | DEMI | 2026-06-01 | 2 | 2 |
| 518756WB | Demi LED Pink Pendant | CAT1 | DEMI | 2025-12-01 | 2 | 2 |
| 518756WB | Demi LED Pink Pendant | CAT1 | DEMI | 2026-01-01 | 2 | 2 |
| 518756WB | Demi LED Pink Pendant | CAT1 | DEMI | 2026-02-01 | 6 | 4 |
| 518756WB | Demi LED Pink Pendant | CAT1 | DEMI | 2026-03-01 | 2 | 2 |
| 518756WB | Demi LED Pink Pendant | CAT1 | DEMI | 2026-04-01 | 2 | 1 |
| 518756WB | Demi LED Pink Pendant | CAT1 | DEMI | 2026-05-01 | 3 | 3 |
| 519121WB | Boba 1 Light Wall Sconce | CAT7 | BOBA | 2026-02-01 | 2 | 1 |
| 519121WB | Boba 1 Light Wall Sconce | CAT7 | BOBA | 2026-04-01 | 3 | 1 |
| 519121WB | Boba 1 Light Wall Sconce | CAT7 | BOBA | 2026-05-01 | 2 | 2 |
| 519221WB | Flint 1 Light Led  Convertible Wall Sconce/Mini Pendant | CAT7 | FLINT | 2025-12-01 | 4 | 3 |
| 519221WB | Flint 1 Light Led  Convertible Wall Sconce/Mini Pendant | CAT7 | FLINT | 2026-01-01 | 19 | 11 |
| 519221WB | Flint 1 Light Led  Convertible Wall Sconce/Mini Pendant | CAT7 | FLINT | 2026-02-01 | 30 | 20 |
| 519221WB | Flint 1 Light Led  Convertible Wall Sconce/Mini Pendant | CAT7 | FLINT | 2026-03-01 | 29 | 17 |
| 519221WB | Flint 1 Light Led  Convertible Wall Sconce/Mini Pendant | CAT7 | FLINT | 2026-04-01 | 38 | 26 |
| 519221WB | Flint 1 Light Led  Convertible Wall Sconce/Mini Pendant | CAT7 | FLINT | 2026-05-01 | 15 | 8 |
| 519221WB | Flint 1 Light Led  Convertible Wall Sconce/Mini Pendant | CAT7 | FLINT | 2026-06-01 | 7 | 5 |
| 519273WB | Flint 3 Light Multi-Drop Pendant | CAT1 | FLINT | 2025-12-01 | 4 | 4 |
| 519273WB | Flint 3 Light Multi-Drop Pendant | CAT1 | FLINT | 2026-01-01 | 21 | 20 |
| 519273WB | Flint 3 Light Multi-Drop Pendant | CAT1 | FLINT | 2026-02-01 | 17 | 16 |
| 519273WB | Flint 3 Light Multi-Drop Pendant | CAT1 | FLINT | 2026-03-01 | 13 | 12 |
| 519273WB | Flint 3 Light Multi-Drop Pendant | CAT1 | FLINT | 2026-04-01 | 18 | 17 |
| 519273WB | Flint 3 Light Multi-Drop Pendant | CAT1 | FLINT | 2026-05-01 | 21 | 19 |
| 519273WB | Flint 3 Light Multi-Drop Pendant | CAT1 | FLINT | 2026-06-01 | 11 | 10 |
| 519275WB | Flint 5 Light Multi-Drop Pendant | CAT1 | FLINT | 2025-12-01 | 9 | 8 |
| 519275WB | Flint 5 Light Multi-Drop Pendant | CAT1 | FLINT | 2026-01-01 | 23 | 23 |
| 519275WB | Flint 5 Light Multi-Drop Pendant | CAT1 | FLINT | 2026-02-01 | 52 | 34 |
| 519275WB | Flint 5 Light Multi-Drop Pendant | CAT1 | FLINT | 2026-03-01 | 28 | 25 |
| 519275WB | Flint 5 Light Multi-Drop Pendant | CAT1 | FLINT | 2026-04-01 | 26 | 25 |
| 519275WB | Flint 5 Light Multi-Drop Pendant | CAT1 | FLINT | 2026-05-01 | 29 | 29 |
| 519275WB | Flint 5 Light Multi-Drop Pendant | CAT1 | FLINT | 2026-06-01 | 18 | 15 |
| 519275WB-CUST20FT | — | — | — | 2025-12-01 | 1 | 1 |
| 519276WB | Flint 3 Light Full Canopy Pendant | CAT1 | COL429 | 2025-12-01 | 5 | 4 |
| 519276WB | Flint 3 Light Full Canopy Pendant | CAT1 | COL429 | 2026-01-01 | 10 | 8 |
| 519276WB | Flint 3 Light Full Canopy Pendant | CAT1 | COL429 | 2026-02-01 | 11 | 6 |
| 519276WB | Flint 3 Light Full Canopy Pendant | CAT1 | COL429 | 2026-03-01 | 8 | 7 |
| 519276WB | Flint 3 Light Full Canopy Pendant | CAT1 | COL429 | 2026-04-01 | 3 | 3 |
| 519276WB | Flint 3 Light Full Canopy Pendant | CAT1 | COL429 | 2026-05-01 | 5 | 4 |
| 519276WB | Flint 3 Light Full Canopy Pendant | CAT1 | COL429 | 2026-06-01 | 2 | 1 |
| 519277WB | Flint 5 Light Full Canopy Pendant | CAT1 | COL429 | 2026-01-01 | 1 | 1 |
| 519277WB | Flint 5 Light Full Canopy Pendant | CAT1 | COL429 | 2026-02-01 | 4 | 4 |
| 519277WB | Flint 5 Light Full Canopy Pendant | CAT1 | COL429 | 2026-03-01 | 2 | 2 |
| 519277WB | Flint 5 Light Full Canopy Pendant | CAT1 | COL429 | 2026-05-01 | 2 | 2 |
| 519277WB | Flint 5 Light Full Canopy Pendant | CAT1 | COL429 | 2026-06-01 | 2 | 2 |
| 519455WB | Volterra Alabaster Pendant | CAT1 | COL430 | 2025-12-01 | 1 | 1 |
| 519455WB | Volterra Alabaster Pendant | CAT1 | COL430 | 2026-01-01 | 2 | 2 |
| 519455WB | Volterra Alabaster Pendant | CAT1 | COL430 | 2026-02-01 | 1 | 1 |
| 519455WB | Volterra Alabaster Pendant | CAT1 | COL430 | 2026-03-01 | 5 | 2 |
| 519455WB | Volterra Alabaster Pendant | CAT1 | COL430 | 2026-04-01 | 2 | 1 |
| 519455WB | Volterra Alabaster Pendant | CAT1 | COL430 | 2026-05-01 | 1 | 1 |
| 519455WB | Volterra Alabaster Pendant | CAT1 | COL430 | 2026-06-01 | 1 | 1 |
| 519456WB | Volterra Alabaster Pendant | CAT1 | COL430 | 2026-01-01 | 2 | 1 |
| 519456WB | Volterra Alabaster Pendant | CAT1 | COL430 | 2026-02-01 | 1 | 1 |
| 519456WB | Volterra Alabaster Pendant | CAT1 | COL430 | 2026-04-01 | 3 | 2 |
| 519456WB | Volterra Alabaster Pendant | CAT1 | COL430 | 2026-05-01 | 2 | 1 |
| 519456WB | Volterra Alabaster Pendant | CAT1 | COL430 | 2026-06-01 | 1 | 1 |
| 519611STB | Verde Mini Pendant | CAT5 | VERDE | 2025-12-01 | 1 | 1 |
| 519611STB | Verde Mini Pendant | CAT5 | VERDE | 2026-01-01 | 5 | 4 |
| 519611STB | Verde Mini Pendant | CAT5 | VERDE | 2026-02-01 | 6 | 4 |
| 519611STB | Verde Mini Pendant | CAT5 | VERDE | 2026-03-01 | 8 | 6 |
| 519611STB | Verde Mini Pendant | CAT5 | VERDE | 2026-04-01 | 6 | 3 |
| 519611STB | Verde Mini Pendant | CAT5 | VERDE | 2026-05-01 | 2 | 2 |
| 519611STB | Verde Mini Pendant | CAT5 | VERDE | 2026-06-01 | 3 | 2 |
| 519611STB/MGNT | Verde 4-in 1 Light (40-watt) Satin Brass Pendant | CAT1 | VERDE | 2026-01-01 | 1 | 1 |
| 519611STB/MGNT | Verde 4-in 1 Light (40-watt) Satin Brass Pendant | CAT1 | VERDE | 2026-02-01 | 2 | 2 |
| 519611STB/MGNT | Verde 4-in 1 Light (40-watt) Satin Brass Pendant | CAT1 | VERDE | 2026-03-01 | 4 | 3 |
| 519611STB/MGNT | Verde 4-in 1 Light (40-watt) Satin Brass Pendant | CAT1 | VERDE | 2026-04-01 | 4 | 2 |
| 519611STB/MGNT | Verde 4-in 1 Light (40-watt) Satin Brass Pendant | CAT1 | VERDE | 2026-05-01 | 1 | 1 |
| 519611STB/MGNT | Verde 4-in 1 Light (40-watt) Satin Brass Pendant | CAT1 | VERDE | 2026-06-01 | 1 | 1 |
| 519621STB | Verde 2 Light Wall Sconce | CAT7 | VERDE | 2026-01-01 | 9 | 3 |
| 519621STB | Verde 2 Light Wall Sconce | CAT7 | VERDE | 2026-02-01 | 2 | 1 |
| 519621STB | Verde 2 Light Wall Sconce | CAT7 | VERDE | 2026-03-01 | 12 | 6 |
| 519621STB | Verde 2 Light Wall Sconce | CAT7 | VERDE | 2026-04-01 | 7 | 3 |
| 519621STB | Verde 2 Light Wall Sconce | CAT7 | VERDE | 2026-05-01 | 12 | 6 |
| 519621STB | Verde 2 Light Wall Sconce | CAT7 | VERDE | 2026-06-01 | 2 | 1 |
| 519621STB/MGNT | Verde 10-in 2 Light (40-watt) Satin Brass Wall Sconce | CAT7 | VERDE | 2026-01-01 | 6 | 5 |
| 519621STB/MGNT | Verde 10-in 2 Light (40-watt) Satin Brass Wall Sconce | CAT7 | VERDE | 2026-03-01 | 2 | 1 |
| 519621STB/MGNT | Verde 10-in 2 Light (40-watt) Satin Brass Wall Sconce | CAT7 | VERDE | 2026-04-01 | 3 | 1 |
| 519621STB/MGNT | Verde 10-in 2 Light (40-watt) Satin Brass Wall Sconce | CAT7 | VERDE | 2026-05-01 | 9 | 2 |
| 519671STB | Verde 6 Light Chandelier | CAT2 | VERDE | 2025-12-01 | 1 | 1 |
| 519671STB | Verde 6 Light Chandelier | CAT2 | VERDE | 2026-01-01 | 8 | 8 |
| 519671STB | Verde 6 Light Chandelier | CAT2 | VERDE | 2026-02-01 | 6 | 6 |
| 519671STB | Verde 6 Light Chandelier | CAT2 | VERDE | 2026-03-01 | 9 | 9 |
| 519671STB | Verde 6 Light Chandelier | CAT2 | VERDE | 2026-04-01 | 7 | 6 |
| 519671STB | Verde 6 Light Chandelier | CAT2 | VERDE | 2026-05-01 | 6 | 6 |
| 519671STB | Verde 6 Light Chandelier | CAT2 | VERDE | 2026-06-01 | 5 | 4 |
| 519671STB/MGNT | Verde 40-in 6 Light (40-watt) Satin Brass Chandelier | CAT2 | VERDE | 2026-01-01 | 3 | 3 |
| 519671STB/MGNT | Verde 40-in 6 Light (40-watt) Satin Brass Chandelier | CAT2 | VERDE | 2026-02-01 | 6 | 6 |
| 519671STB/MGNT | Verde 40-in 6 Light (40-watt) Satin Brass Chandelier | CAT2 | VERDE | 2026-03-01 | 2 | 2 |
| 519671STB/MGNT | Verde 40-in 6 Light (40-watt) Satin Brass Chandelier | CAT2 | VERDE | 2026-04-01 | 4 | 4 |
| 519671STB/MGNT | Verde 40-in 6 Light (40-watt) Satin Brass Chandelier | CAT2 | VERDE | 2026-05-01 | 2 | 2 |
| 519671STB/MGNT | Verde 40-in 6 Light (40-watt) Satin Brass Chandelier | CAT2 | VERDE | 2026-06-01 | 1 | 1 |
| 519821AGG | Azul 2 Light Wall Sconce | CAT7 | AZUL | 2025-12-01 | 1 | 1 |
| 519821AGG | Azul 2 Light Wall Sconce | CAT7 | AZUL | 2026-01-01 | 4 | 2 |
| 519821AGG | Azul 2 Light Wall Sconce | CAT7 | AZUL | 2026-02-01 | 2 | 2 |
| 519821AGG | Azul 2 Light Wall Sconce | CAT7 | AZUL | 2026-03-01 | 2 | 1 |
| 519821AGG | Azul 2 Light Wall Sconce | CAT7 | AZUL | 2026-04-01 | 4 | 1 |
| 519821AGG | Azul 2 Light Wall Sconce | CAT7 | AZUL | 2026-05-01 | 1 | 1 |
| 519821AGG | Azul 2 Light Wall Sconce | CAT7 | AZUL | 2026-06-01 | 1 | 1 |
| 519861AGG | Azul 8 Light Island | CAT9 | AZUL | 2026-01-01 | 2 | 2 |
| 519861AGG | Azul 8 Light Island | CAT9 | AZUL | 2026-03-01 | 1 | 1 |
| 519861AGG | Azul 8 Light Island | CAT9 | AZUL | 2026-05-01 | 1 | 1 |
| 519871AGG | Azul 6 Arm Chandelier | CAT2 | AZUL | 2026-01-01 | 2 | 2 |
| 519871AGG | Azul 6 Arm Chandelier | CAT2 | AZUL | 2026-03-01 | 8 | 5 |
| 519871AGG | Azul 6 Arm Chandelier | CAT2 | AZUL | 2026-04-01 | 2 | 2 |
| 519871AGG | Azul 6 Arm Chandelier | CAT2 | AZUL | 2026-05-01 | 1 | 1 |
| 519921STB | Cape LED Wall Sconce | CAT7 | COL431 | 2025-12-01 | 4 | 2 |
| 519921STB | Cape LED Wall Sconce | CAT7 | COL431 | 2026-01-01 | 16 | 7 |
| 519921STB | Cape LED Wall Sconce | CAT7 | COL431 | 2026-02-01 | 10 | 2 |
| 519921STB | Cape LED Wall Sconce | CAT7 | COL431 | 2026-03-01 | 20 | 9 |
| 519921STB | Cape LED Wall Sconce | CAT7 | COL431 | 2026-04-01 | 15 | 9 |
| 519921STB | Cape LED Wall Sconce | CAT7 | COL431 | 2026-05-01 | 7 | 5 |
| 519921STB | Cape LED Wall Sconce | CAT7 | COL431 | 2026-06-01 | 6 | 2 |
| 519922STB | Cape LED Wall Sconce | CAT7 | COL431 | 2025-12-01 | 8 | 4 |
| 519922STB | Cape LED Wall Sconce | CAT7 | COL431 | 2026-01-01 | 3 | 2 |
| 519922STB | Cape LED Wall Sconce | CAT7 | COL431 | 2026-02-01 | 26 | 9 |
| 519922STB | Cape LED Wall Sconce | CAT7 | COL431 | 2026-03-01 | 5 | 2 |
| 519922STB | Cape LED Wall Sconce | CAT7 | COL431 | 2026-04-01 | 10 | 5 |
| 519922STB | Cape LED Wall Sconce | CAT7 | COL431 | 2026-05-01 | 4 | 2 |
| 519922STB | Cape LED Wall Sconce | CAT7 | COL431 | 2026-06-01 | 5 | 2 |
| 519923STB | Cape LED Wall Sconce | CAT7 | COL431 | 2026-01-01 | 3 | 2 |
| 519923STB | Cape LED Wall Sconce | CAT7 | COL431 | 2026-02-01 | 4 | 2 |
| 519923STB | Cape LED Wall Sconce | CAT7 | COL431 | 2026-03-01 | 5 | 3 |
| 519923STB | Cape LED Wall Sconce | CAT7 | COL431 | 2026-04-01 | 2 | 1 |
| 519923STB | Cape LED Wall Sconce | CAT7 | COL431 | 2026-05-01 | 5 | 1 |
| 519923STB | Cape LED Wall Sconce | CAT7 | COL431 | 2026-06-01 | 2 | 1 |
| 520021OL | Flair 1 Light Wall Sconce | CAT7 | FLAIR | 2026-01-01 | 1 | 1 |
| 520021OL | Flair 1 Light Wall Sconce | CAT7 | FLAIR | 2026-03-01 | 1 | 1 |
| 520021OL | Flair 1 Light Wall Sconce | CAT7 | FLAIR | 2026-05-01 | 2 | 2 |
| 520021OL | Flair 1 Light Wall Sconce | CAT7 | FLAIR | 2026-06-01 | 2 | 1 |
| 520055OL | Flair 4 Light Pendant | CAT1 | FLAIR | 2026-01-01 | 7 | 7 |
| 520055OL | Flair 4 Light Pendant | CAT1 | FLAIR | 2026-02-01 | 8 | 6 |
| 520055OL | Flair 4 Light Pendant | CAT1 | FLAIR | 2026-03-01 | 3 | 3 |
| 520055OL | Flair 4 Light Pendant | CAT1 | FLAIR | 2026-04-01 | 5 | 5 |
| 520055OL | Flair 4 Light Pendant | CAT1 | FLAIR | 2026-05-01 | 2 | 2 |
| 520055OL | Flair 4 Light Pendant | CAT1 | FLAIR | 2026-06-01 | 2 | 1 |
| 520056OL | Flair 6 Light Pendant | CAT1 | FLAIR | 2026-01-01 | 1 | 1 |
| 520056OL | Flair 6 Light Pendant | CAT1 | FLAIR | 2026-02-01 | 2 | 2 |
| 520056OL | Flair 6 Light Pendant | CAT1 | FLAIR | 2026-03-01 | 2 | 2 |
| 520056OL | Flair 6 Light Pendant | CAT1 | FLAIR | 2026-04-01 | 3 | 3 |
| 520056OL | Flair 6 Light Pendant | CAT1 | FLAIR | 2026-05-01 | 1 | 1 |
| 520056OL | Flair 6 Light Pendant | CAT1 | FLAIR | 2026-06-01 | 2 | 2 |
| 520057OL | Flair 8 Light Pendant | CAT1 | FLAIR | 2026-01-01 | 3 | 3 |
| 520057OL | Flair 8 Light Pendant | CAT1 | FLAIR | 2026-02-01 | 3 | 3 |
| 520057OL | Flair 8 Light Pendant | CAT1 | FLAIR | 2026-03-01 | 1 | 1 |
| 520057OL | Flair 8 Light Pendant | CAT1 | FLAIR | 2026-04-01 | 2 | 2 |
| 520061OL | Flair 5 Light Island | CAT9 | FLAIR | 2026-02-01 | 2 | 2 |
| 520061OL | Flair 5 Light Island | CAT9 | FLAIR | 2026-03-01 | 4 | 4 |
| 520061OL | Flair 5 Light Island | CAT9 | FLAIR | 2026-04-01 | 2 | 2 |
| 520061OL | Flair 5 Light Island | CAT9 | FLAIR | 2026-05-01 | 2 | 2 |
| 520061OL | Flair 5 Light Island | CAT9 | FLAIR | 2026-06-01 | 1 | 1 |
| 520256MW | Gabardine 18" Pendant | CAT1 | COL432 | 2026-05-01 | 1 | 1 |
| 520321WVB | Damask 4 Light Wall Sconce | CAT7 | COL433 | 2026-05-01 | 1 | 1 |
| 520353BVB | Damask Large Foyer | CAT4 | COL433 | 2026-01-01 | 1 | 1 |
| 520353BVB | Damask Large Foyer | CAT4 | COL433 | 2026-02-01 | 1 | 1 |
| 520355BVB | Damask 15 Light Semi Flush | CAT6 | COL433 | 2026-01-01 | 1 | 1 |
| 520355BVB | Damask 15 Light Semi Flush | CAT6 | COL433 | 2026-03-01 | 1 | 1 |
| 520355WVB | Damask 15 Light Semi Flush | CAT6 | COL433 | 2026-05-01 | 1 | 1 |
| 520356BVB | Damask 28 Light Orb Pendant | CAT1 | COL433 | 2026-01-01 | 1 | 1 |
| 520356WVB | Damask 28 Light Orb Pendant | CAT1 | COL433 | 2026-02-01 | 1 | 1 |
| 520455PAB | Emblem Dome Pendant | CAT1 | COL434 | 2026-01-01 | 1 | 1 |
| 520455PAB | Emblem Dome Pendant | CAT1 | COL434 | 2026-03-01 | 4 | 2 |
| 520455PAB | Emblem Dome Pendant | CAT1 | COL434 | 2026-05-01 | 4 | 2 |
| 520521OL | Crescent 3 Light Ada Wall Sconce | CAT7 | COL435 | 2026-01-01 | 2 | 2 |
| 520521OL | Crescent 3 Light Ada Wall Sconce | CAT7 | COL435 | 2026-02-01 | 6 | 3 |
| 520521OL | Crescent 3 Light Ada Wall Sconce | CAT7 | COL435 | 2026-03-01 | 10 | 5 |
| 520521OL | Crescent 3 Light Ada Wall Sconce | CAT7 | COL435 | 2026-04-01 | 5 | 2 |
| 520521OL | Crescent 3 Light Ada Wall Sconce | CAT7 | COL435 | 2026-05-01 | 3 | 2 |
| 520521OL | Crescent 3 Light Ada Wall Sconce | CAT7 | COL435 | 2026-06-01 | 6 | 3 |
| 520541OL | Crescent 4 Light Flush Mount | CAT11 | COL435 | 2026-01-01 | 6 | 5 |
| 520541OL | Crescent 4 Light Flush Mount | CAT11 | COL435 | 2026-02-01 | 7 | 7 |
| 520541OL | Crescent 4 Light Flush Mount | CAT11 | COL435 | 2026-03-01 | 1 | 1 |
| 520541OL | Crescent 4 Light Flush Mount | CAT11 | COL435 | 2026-04-01 | 5 | 5 |
| 520541OL | Crescent 4 Light Flush Mount | CAT11 | COL435 | 2026-05-01 | 6 | 5 |
| 520541OL | Crescent 4 Light Flush Mount | CAT11 | COL435 | 2026-06-01 | 1 | 1 |
| 520555OL | Crescent 6 Light Pendant | CAT1 | COL435 | 2026-01-01 | 2 | 2 |
| 520555OL | Crescent 6 Light Pendant | CAT1 | COL435 | 2026-02-01 | 9 | 9 |
| 520555OL | Crescent 6 Light Pendant | CAT1 | COL435 | 2026-03-01 | 8 | 8 |
| 520555OL | Crescent 6 Light Pendant | CAT1 | COL435 | 2026-04-01 | 6 | 5 |
| 520555OL | Crescent 6 Light Pendant | CAT1 | COL435 | 2026-05-01 | 1 | 1 |
| 520555OL | Crescent 6 Light Pendant | CAT1 | COL435 | 2026-06-01 | 1 | 1 |
| 520561OL | Crescent 5 Light Island | CAT9 | COL435 | 2026-02-01 | 2 | 2 |
| 520561OL | Crescent 5 Light Island | CAT9 | COL435 | 2026-04-01 | 3 | 3 |
| 520561OL | Crescent 5 Light Island | CAT9 | COL435 | 2026-05-01 | 3 | 3 |
| 520561OL | Crescent 5 Light Island | CAT9 | COL435 | 2026-06-01 | 2 | 2 |
| 520656WB | Crest 26" Pendant | CAT1 | CREST | 2026-01-01 | 1 | 1 |
| 520656WB | Crest 26" Pendant | CAT1 | CREST | 2026-02-01 | 1 | 1 |
| 520656WB | Crest 26" Pendant | CAT1 | CREST | 2026-04-01 | 2 | 2 |
| 520661WB | Crest Island Light | CAT9 | CREST | 2026-01-01 | 1 | 1 |
| 520711WB | Vertical Single Drop LED Pendant | CAT1 | COL436 | 2025-12-01 | 3 | 2 |
| 520711WB | Vertical Single Drop LED Pendant | CAT1 | COL436 | 2026-01-01 | 2 | 1 |
| 520711WB | Vertical Single Drop LED Pendant | CAT1 | COL436 | 2026-02-01 | 2 | 1 |
| 520711WB | Vertical Single Drop LED Pendant | CAT1 | COL436 | 2026-03-01 | 2 | 1 |
| 520711WB | Vertical Single Drop LED Pendant | CAT1 | COL436 | 2026-04-01 | 5 | 2 |
| 520711WB | Vertical Single Drop LED Pendant | CAT1 | COL436 | 2026-05-01 | 3 | 1 |
| 520721WB | Vertical LED Wall Sconce | CAT7 | COL436 | 2026-01-01 | 7 | 2 |
| 520721WB | Vertical LED Wall Sconce | CAT7 | COL436 | 2026-02-01 | 1 | 1 |
| 520721WB | Vertical LED Wall Sconce | CAT7 | COL436 | 2026-03-01 | 2 | 1 |
| 520721WB | Vertical LED Wall Sconce | CAT7 | COL436 | 2026-04-01 | 3 | 2 |
| 520721WB | Vertical LED Wall Sconce | CAT7 | COL436 | 2026-05-01 | 4 | 2 |
| 520721WB | Vertical LED Wall Sconce | CAT7 | COL436 | 2026-06-01 | 2 | 1 |
| 520751WB | Vertical Three Drop LED Pendant | CAT1 | COL436 | 2026-01-01 | 1 | 1 |
| 520751WB | Vertical Three Drop LED Pendant | CAT1 | COL436 | 2026-03-01 | 1 | 1 |
| 520751WB | Vertical Three Drop LED Pendant | CAT1 | COL436 | 2026-04-01 | 4 | 3 |
| 520752WB | Vertical Five Drop LED Pendant | CAT1 | COL436 | 2026-05-01 | 1 | 1 |
| 520921TRB | Mirage Bath Light | CAT3 | COL437 | 2026-02-01 | 5 | 2 |
| 520921TRB | Mirage Bath Light | CAT3 | COL437 | 2026-04-01 | 4 | 1 |
| 521055WB | Tulipa Pendant | CAT1 | COL438 | 2026-01-01 | 1 | 1 |
| 521055WB | Tulipa Pendant | CAT1 | COL438 | 2026-02-01 | 3 | 3 |
| 521055WB | Tulipa Pendant | CAT1 | COL438 | 2026-04-01 | 3 | 2 |
| 521055WB | Tulipa Pendant | CAT1 | COL438 | 2026-05-01 | 2 | 1 |
| 521156PAB | Sphere 28" Capiz Pendant | CAT1 | COL439 | 2025-12-01 | 2 | 1 |
| 521156PAB | Sphere 28" Capiz Pendant | CAT1 | COL439 | 2026-01-01 | 5 | 5 |
| 521156PAB | Sphere 28" Capiz Pendant | CAT1 | COL439 | 2026-02-01 | 12 | 10 |
| 521156PAB | Sphere 28" Capiz Pendant | CAT1 | COL439 | 2026-03-01 | 5 | 3 |
| 521156PAB | Sphere 28" Capiz Pendant | CAT1 | COL439 | 2026-04-01 | 5 | 5 |
| 521156PAB | Sphere 28" Capiz Pendant | CAT1 | COL439 | 2026-05-01 | 3 | 3 |
| 521156PAB | Sphere 28" Capiz Pendant | CAT1 | COL439 | 2026-06-01 | 2 | 2 |
| 521158PAB | Sphere 36" Capiz Pendant | CAT1 | COL439 | 2025-12-01 | 2 | 2 |
| 521158PAB | Sphere 36" Capiz Pendant | CAT1 | COL439 | 2026-01-01 | 6 | 6 |
| 521158PAB | Sphere 36" Capiz Pendant | CAT1 | COL439 | 2026-02-01 | 5 | 4 |
| 521158PAB | Sphere 36" Capiz Pendant | CAT1 | COL439 | 2026-03-01 | 5 | 4 |
| 521158PAB | Sphere 36" Capiz Pendant | CAT1 | COL439 | 2026-04-01 | 6 | 6 |
| 521158PAB | Sphere 36" Capiz Pendant | CAT1 | COL439 | 2026-05-01 | 4 | 3 |
| 521158PAB | Sphere 36" Capiz Pendant | CAT1 | COL439 | 2026-06-01 | 6 | 6 |
| 521159PAB | Sphere 48" Capiz Pendant | CAT1 | COL439 | 2026-06-01 | 1 | 1 |
| 521332VGB | Duet ADA Wall Sconce | CAT12 | DUET | 2026-01-01 | 18 | 3 |
| 521332VGB | Duet ADA Wall Sconce | CAT12 | DUET | 2026-02-01 | 3 | 2 |
| 521332VGB | Duet ADA Wall Sconce | CAT12 | DUET | 2026-03-01 | 4 | 1 |
| 521332VGB | Duet ADA Wall Sconce | CAT12 | DUET | 2026-04-01 | 6 | 2 |
| 521332VGB | Duet ADA Wall Sconce | CAT12 | DUET | 2026-06-01 | 1 | 1 |
| 521356VGB | Duet 18 Lt Chandeliers | CAT22 | DUET | 2026-03-01 | 3 | 1 |
| 521356VGB | Duet 18 Lt Chandeliers | CAT22 | DUET | 2026-05-01 | 1 | 1 |
| 521524PWB | HORTENSIA WALL SCONCE | CAT7 | COL469 | 2026-01-01 | 3 | 2 |
| 521524PWB | HORTENSIA WALL SCONCE | CAT7 | COL469 | 2026-02-01 | 7 | 3 |
| 521524PWB | HORTENSIA WALL SCONCE | CAT7 | COL469 | 2026-03-01 | 16 | 3 |
| 521524PWB | HORTENSIA WALL SCONCE | CAT7 | COL469 | 2026-04-01 | 9 | 4 |
| 521524PWB | HORTENSIA WALL SCONCE | CAT7 | COL469 | 2026-05-01 | 7 | 5 |
| 521524PWB | HORTENSIA WALL SCONCE | CAT7 | COL469 | 2026-06-01 | 3 | 2 |
| 521545PWB | HORTENSIA FLUSH MOUNT | CAT11 | COL469 | 2026-01-01 | 2 | 2 |
| 521545PWB | HORTENSIA FLUSH MOUNT | CAT11 | COL469 | 2026-02-01 | 3 | 3 |
| 521545PWB | HORTENSIA FLUSH MOUNT | CAT11 | COL469 | 2026-03-01 | 2 | 2 |
| 521545PWB | HORTENSIA FLUSH MOUNT | CAT11 | COL469 | 2026-04-01 | 3 | 3 |
| 521545PWB | HORTENSIA FLUSH MOUNT | CAT11 | COL469 | 2026-06-01 | 1 | 1 |
| 521555PWB | HORTENSIA 24 IN PENDANT | CAT1 | COL469 | 2026-01-01 | 1 | 1 |
| 521555PWB | HORTENSIA 24 IN PENDANT | CAT1 | COL469 | 2026-03-01 | 2 | 1 |
| 521691TRB | Chroma Table Lamp | CAT24 | COL440 | 2026-02-01 | 2 | 1 |
| 521695TRB | Chroma Floor Lamp | CAT8 | COL440 | 2026-04-01 | 1 | 1 |
| 521856MB | Elliptical 44" LED Pendant | CAT1 | COL441 | 2026-01-01 | 1 | 1 |
| 521856MB | Elliptical 44" LED Pendant | CAT1 | COL441 | 2026-02-01 | 1 | 1 |
| 521856MB | Elliptical 44" LED Pendant | CAT1 | COL441 | 2026-05-01 | 1 | 1 |
| 522011MB | Pearls 3 Ball Drop Pendant | CAT1 | COL443 | 2026-03-01 | 1 | 1 |
| 522012MB | Pearls 4 Ball Drop Pendant | CAT1 | COL443 | 2026-01-01 | 1 | 1 |
| 522053MB | Pearls 3 Light Drop Pendant | CAT1 | COL443 | 2026-04-01 | 1 | 1 |
| 522066MB | Pearls 6 Light Island | CAT9 | COL443 | 2026-02-01 | 1 | 1 |
| 522154BGLW | Rotary 24" Pendant | CAT1 | COL444 | 2026-02-01 | 2 | 2 |
| 522323PAB | Pelt Leather Wall Sconce | CAT7 | PELT | 2025-12-01 | 2 | 1 |
| 522355PAB | Pelt Leather 3 Tier Chandelier | CAT2 | PELT | 2026-01-01 | 2 | 2 |
| 522355PAB | Pelt Leather 3 Tier Chandelier | CAT2 | PELT | 2026-02-01 | 1 | 1 |
| 522355PAB | Pelt Leather 3 Tier Chandelier | CAT2 | PELT | 2026-03-01 | 2 | 2 |
| 522355PAB | Pelt Leather 3 Tier Chandelier | CAT2 | PELT | 2026-04-01 | 1 | 1 |
| 522355PAB | Pelt Leather 3 Tier Chandelier | CAT2 | PELT | 2026-05-01 | 1 | 1 |
| 522495WGL | Folia LED Floor Lamp | CAT8 | FOLIA | 2026-01-01 | 1 | 1 |
| 522555PAB | Poppy 37" Pendant | CAT1 | POPPY | 2025-12-01 | 1 | 1 |
| 522555PAB | Poppy 37" Pendant | CAT1 | POPPY | 2026-01-01 | 1 | 1 |
| 522555PAB | Poppy 37" Pendant | CAT1 | POPPY | 2026-02-01 | 3 | 3 |
| 522555PAB | Poppy 37" Pendant | CAT1 | POPPY | 2026-03-01 | 1 | 1 |
| 522555PAB | Poppy 37" Pendant | CAT1 | POPPY | 2026-04-01 | 1 | 1 |
| 522555PAB | Poppy 37" Pendant | CAT1 | POPPY | 2026-05-01 | 2 | 2 |
| 522555PAB | Poppy 37" Pendant | CAT1 | POPPY | 2026-06-01 | 1 | 1 |
| 522568PAB | Poppy Island Light | CAT9 | POPPY | 2026-03-01 | 1 | 1 |
| 522621OL | Fractal 8.5-in 2 Light (40-watt) Oxidized Gold Leaf Wall Sconce | CAT7 | COL471 | 2026-02-01 | 2 | 2 |
| 522621OL | Fractal 8.5-in 2 Light (40-watt) Oxidized Gold Leaf Wall Sconce | CAT7 | COL471 | 2026-05-01 | 2 | 1 |
| 522621OL | Fractal 8.5-in 2 Light (40-watt) Oxidized Gold Leaf Wall Sconce | CAT7 | COL471 | 2026-06-01 | 3 | 1 |
| 522645OL | Fractal Flush Mount | CAT11 | COL471 | 2025-12-01 | 2 | 2 |
| 522645OL | Fractal Flush Mount | CAT11 | COL471 | 2026-01-01 | 2 | 2 |
| 522645OL | Fractal Flush Mount | CAT11 | COL471 | 2026-02-01 | 8 | 8 |
| 522645OL | Fractal Flush Mount | CAT11 | COL471 | 2026-03-01 | 5 | 3 |
| 522645OL | Fractal Flush Mount | CAT11 | COL471 | 2026-04-01 | 5 | 4 |
| 522645OL | Fractal Flush Mount | CAT11 | COL471 | 2026-05-01 | 5 | 3 |
| 522645OL | Fractal Flush Mount | CAT11 | COL471 | 2026-06-01 | 2 | 2 |
| 522655OL | Fractal 28-in 8 Light (40-watt) Oxidized Gold Leaf Chandelier | CAT2 | COL471 | 2026-02-01 | 7 | 7 |
| 522655OL | Fractal 28-in 8 Light (40-watt) Oxidized Gold Leaf Chandelier | CAT2 | COL471 | 2026-04-01 | 1 | 1 |
| 522655OL | Fractal 28-in 8 Light (40-watt) Oxidized Gold Leaf Chandelier | CAT2 | COL471 | 2026-05-01 | 3 | 3 |
| 522655OL | Fractal 28-in 8 Light (40-watt) Oxidized Gold Leaf Chandelier | CAT2 | COL471 | 2026-06-01 | 1 | 1 |
| 522661OL | Fractal 52-in 10 Light (40-watt) Oxidized Gold Leaf Linear Pendant | CAT20 | COL471 | 2026-02-01 | 3 | 3 |
| 522661OL | Fractal 52-in 10 Light (40-watt) Oxidized Gold Leaf Linear Pendant | CAT20 | COL471 | 2026-05-01 | 3 | 3 |
| 522661OL | Fractal 52-in 10 Light (40-watt) Oxidized Gold Leaf Linear Pendant | CAT20 | COL471 | 2026-06-01 | 1 | 1 |
| 522672MB | Discus 2 Tier Pendant | CAT1 | COL445 | 2026-01-01 | 1 | 1 |
| 522672MB | Discus 2 Tier Pendant | CAT1 | COL445 | 2026-04-01 | 1 | 1 |
| 522721OL | Edgy LED Wall Sconce | CAT7 | EDGY | 2026-01-01 | 3 | 2 |
| 522721OL | Edgy LED Wall Sconce | CAT7 | EDGY | 2026-02-01 | 4 | 2 |
| 522721OL | Edgy LED Wall Sconce | CAT7 | EDGY | 2026-03-01 | 2 | 1 |
| 522721OL | Edgy LED Wall Sconce | CAT7 | EDGY | 2026-04-01 | 5 | 3 |
| 522721OL | Edgy LED Wall Sconce | CAT7 | EDGY | 2026-05-01 | 11 | 4 |
| 522823BGL | Ripple Tall Sconce | CAT7 | COL447 | 2026-02-01 | 2 | 1 |
| 522823BGL | Ripple Tall Sconce | CAT7 | COL447 | 2026-05-01 | 2 | 1 |
| 522823BGL | Ripple Tall Sconce | CAT7 | COL447 | 2026-06-01 | 1 | 1 |
| 522851BGL | Ripple Medium Foyer | CAT4 | COL447 | 2026-03-01 | 1 | 1 |
| 522856BGL | Ripple 6 Light Pendant | CAT1 | COL447 | 2026-02-01 | 1 | 1 |
| 522856BGL | Ripple 6 Light Pendant | CAT1 | COL447 | 2026-05-01 | 1 | 1 |
| 523056BGD | Midway 28" Pendant | CAT1 | COL466 | 2026-03-01 | 1 | 1 |
| 523056BGD | Midway 28" Pendant | CAT1 | COL466 | 2026-05-01 | 2 | 2 |
| 523056BGD | Midway 28" Pendant | CAT1 | COL466 | 2026-06-01 | 1 | 1 |
| 523065BGD | Midway Island Light | CAT9 | COL466 | 2026-03-01 | 1 | 1 |
| 523065BGD | Midway Island Light | CAT9 | COL466 | 2026-04-01 | 1 | 1 |
| 523065BGD | Midway Island Light | CAT9 | COL466 | 2026-05-01 | 1 | 1 |
| 523155OL | Geo 27" Pendant | CAT1 | GEO | 2026-03-01 | 1 | 1 |
| 523155OL | Geo 27" Pendant | CAT1 | GEO | 2026-06-01 | 1 | 1 |
| 523156OL | Geo 39" Pendant | CAT1 | GEO | 2026-05-01 | 1 | 1 |
| 523255CH | Gisel 24" Pendant | CAT1 | GISEL | 2026-02-01 | 2 | 2 |
| 523257CH | Gisel 40" Pendant | CAT1 | GISEL | 2026-01-01 | 1 | 1 |
| 523331PAB | Spat 1 Light LED Wall Sconce | CAT7 | SPAT | 2026-02-01 | 2 | 2 |
| 523331PAB | Spat 1 Light LED Wall Sconce | CAT7 | SPAT | 2026-03-01 | 3 | 2 |
| 523331PAB | Spat 1 Light LED Wall Sconce | CAT7 | SPAT | 2026-05-01 | 2 | 1 |
| 523331PAB | Spat 1 Light LED Wall Sconce | CAT7 | SPAT | 2026-06-01 | 7 | 3 |
| 523332PAB | Spat 2 Light LED Wall Sconce | CAT7 | SPAT | 2026-04-01 | 5 | 3 |
| 523356PAB | Spat 27" Chandelier | CAT1 | SPAT | 2025-12-01 | 2 | 1 |
| 523431TRB | Gypsum Block LED Wall Sconce | CAT7 | COL448 | 2026-01-01 | 1 | 1 |
| 523431TRB | Gypsum Block LED Wall Sconce | CAT7 | COL448 | 2026-02-01 | 1 | 1 |
| 523431TRB | Gypsum Block LED Wall Sconce | CAT7 | COL448 | 2026-04-01 | 11 | 4 |
| 523431TRB | Gypsum Block LED Wall Sconce | CAT7 | COL448 | 2026-05-01 | 3 | 1 |
| 523455WB | Camellia 28In Pendant | CAT1 | COL490 | 2026-02-01 | 2 | 2 |
| 523455WB | Camellia 28In Pendant | CAT1 | COL490 | 2026-03-01 | 4 | 4 |
| 523455WB | Camellia 28In Pendant | CAT1 | COL490 | 2026-04-01 | 2 | 2 |
| 523455WB | Camellia 28In Pendant | CAT1 | COL490 | 2026-05-01 | 2 | 2 |
| 523456WB | Camellia 36In Pendant | CAT1 | COL490 | 2025-12-01 | 1 | 1 |
| 523456WB | Camellia 36In Pendant | CAT1 | COL490 | 2026-03-01 | 2 | 2 |
| 523456WB | Camellia 36In Pendant | CAT1 | COL490 | 2026-04-01 | 1 | 1 |
| 523521WB | BLUSH WALL SCONCE | CAT7 | BLUSH | 2026-02-01 | 2 | 2 |
| 523521WB | BLUSH WALL SCONCE | CAT7 | BLUSH | 2026-04-01 | 1 | 1 |
| 523521WB | BLUSH WALL SCONCE | CAT7 | BLUSH | 2026-05-01 | 1 | 1 |
| 523531TRB | Gypsum Tubular LED Wall Sconce | CAT7 | COL448 | 2025-12-01 | 3 | 2 |
| 523531TRB | Gypsum Tubular LED Wall Sconce | CAT7 | COL448 | 2026-01-01 | 9 | 3 |
| 523531TRB | Gypsum Tubular LED Wall Sconce | CAT7 | COL448 | 2026-02-01 | 2 | 1 |
| 523531TRB | Gypsum Tubular LED Wall Sconce | CAT7 | COL448 | 2026-03-01 | 3 | 2 |
| 523531TRB | Gypsum Tubular LED Wall Sconce | CAT7 | COL448 | 2026-04-01 | 9 | 4 |
| 523531TRB | Gypsum Tubular LED Wall Sconce | CAT7 | COL448 | 2026-05-01 | 2 | 1 |
| 523531TRB | Gypsum Tubular LED Wall Sconce | CAT7 | COL448 | 2026-06-01 | 1 | 1 |
| 523661OL | Gossamer Island Light | CAT9 | COL449 | 2026-01-01 | 1 | 1 |
| 523661OL | Gossamer Island Light | CAT9 | COL449 | 2026-02-01 | 4 | 3 |
| 523661OL | Gossamer Island Light | CAT9 | COL449 | 2026-03-01 | 2 | 2 |
| 523661OL | Gossamer Island Light | CAT9 | COL449 | 2026-04-01 | 1 | 1 |
| 523661OL | Gossamer Island Light | CAT9 | COL449 | 2026-05-01 | 1 | 1 |
| 523670OL | Gossamer 32" Pendant | CAT1 | COL449 | 2025-12-01 | 1 | 1 |
| 523670OL | Gossamer 32" Pendant | CAT1 | COL449 | 2026-02-01 | 2 | 2 |
| 523670OL | Gossamer 32" Pendant | CAT1 | COL449 | 2026-03-01 | 2 | 2 |
| 523670OL | Gossamer 32" Pendant | CAT1 | COL449 | 2026-04-01 | 1 | 1 |
| 523670OL | Gossamer 32" Pendant | CAT1 | COL449 | 2026-05-01 | 1 | 1 |
| 523670OL | Gossamer 32" Pendant | CAT1 | COL449 | 2026-06-01 | 1 | 1 |
| 523731TRB | Gypsum LED Wall Sconce | CAT7 | COL448 | 2026-01-01 | 1 | 1 |
| 523731TRB | Gypsum LED Wall Sconce | CAT7 | COL448 | 2026-02-01 | 3 | 2 |
| 523731TRB | Gypsum LED Wall Sconce | CAT7 | COL448 | 2026-05-01 | 3 | 2 |
| 523755MB | Radiance 26" Pendant | CAT1 | COL465 | 2026-01-01 | 1 | 1 |
| 523755PAB | Radiance 26" Pendant | CAT1 | COL465 | 2026-01-01 | 1 | 1 |
| 523858WGL | Botanica 28" Pendant | CAT1 | COL462 | 2026-01-01 | 1 | 1 |
| 523911WGL | Bougainvillea 1LT Drop Pendant | CAT1 | COL464 | 2026-03-01 | 2 | 1 |
| 523911WGL | Bougainvillea 1LT Drop Pendant | CAT1 | COL464 | 2026-04-01 | 2 | 1 |
| 523911WGL | Bougainvillea 1LT Drop Pendant | CAT1 | COL464 | 2026-05-01 | 2 | 1 |
| 523956WGL | Bougainvillea 3LT Drop Pendant | CAT1 | COL464 | 2025-12-01 | 1 | 1 |
| 523956WGL | Bougainvillea 3LT Drop Pendant | CAT1 | COL464 | 2026-01-01 | 1 | 1 |
| 523956WGL | Bougainvillea 3LT Drop Pendant | CAT1 | COL464 | 2026-03-01 | 1 | 1 |
| 523956WGL | Bougainvillea 3LT Drop Pendant | CAT1 | COL464 | 2026-05-01 | 1 | 1 |
| 523956WGL | Bougainvillea 3LT Drop Pendant | CAT1 | COL464 | 2026-06-01 | 1 | 1 |
| 524155RSG | Cirque Pendant | CAT1 | COL491 | 2026-01-01 | 4 | 4 |
| 524155RSG | Cirque Pendant | CAT1 | COL491 | 2026-04-01 | 1 | 1 |
| 524156RSG | Cirque Foyer Light | CAT4 | COL491 | 2026-01-01 | 4 | 4 |
| 524156RSG | Cirque Foyer Light | CAT4 | COL491 | 2026-02-01 | 5 | 5 |
| 524156RSG | Cirque Foyer Light | CAT4 | COL491 | 2026-04-01 | 3 | 3 |
| 524321WB | COCOON WALL SCONCE | CAT7 | COL470 | 2026-03-01 | 1 | 1 |
| 524321WB | COCOON WALL SCONCE | CAT7 | COL470 | 2026-04-01 | 3 | 1 |
| 524321WB | COCOON WALL SCONCE | CAT7 | COL470 | 2026-05-01 | 2 | 1 |
| 524321WB | COCOON WALL SCONCE | CAT7 | COL470 | 2026-06-01 | 2 | 1 |
| 524355WB | COCOON 28 IN CHANDELIER | CAT2 | COL470 | 2025-12-01 | 1 | 1 |
| 524355WB | COCOON 28 IN CHANDELIER | CAT2 | COL470 | 2026-02-01 | 2 | 2 |
| 524355WB | COCOON 28 IN CHANDELIER | CAT2 | COL470 | 2026-03-01 | 1 | 1 |
| 524356WB | COCOON 36 IN CHANDELIER | CAT2 | COL470 | 2026-01-01 | 1 | 1 |
| 524356WB | COCOON 36 IN CHANDELIER | CAT2 | COL470 | 2026-02-01 | 2 | 2 |
| 524356WB | COCOON 36 IN CHANDELIER | CAT2 | COL470 | 2026-05-01 | 1 | 1 |
| 524622BN | UROKO 12 IN WALL SCONCE BN | CAT7 | UROKO | 2025-12-01 | 2 | 1 |
| 524622BN | UROKO 12 IN WALL SCONCE BN | CAT7 | UROKO | 2026-01-01 | 18 | 7 |
| 524622BN | UROKO 12 IN WALL SCONCE BN | CAT7 | UROKO | 2026-02-01 | 9 | 5 |
| 524622BN | UROKO 12 IN WALL SCONCE BN | CAT7 | UROKO | 2026-03-01 | 6 | 4 |
| 524622BN | UROKO 12 IN WALL SCONCE BN | CAT7 | UROKO | 2026-04-01 | 11 | 7 |
| 524622BN | UROKO 12 IN WALL SCONCE BN | CAT7 | UROKO | 2026-05-01 | 14 | 9 |
| 524622PWB | Uroko Wall Sconce | CAT7 | UROKO | 2025-12-01 | 1 | 1 |
| 524622PWB | Uroko Wall Sconce | CAT7 | UROKO | 2026-02-01 | 3 | 2 |
| 524622PWB | Uroko Wall Sconce | CAT7 | UROKO | 2026-03-01 | 98 | 7 |
| 524622PWB | Uroko Wall Sconce | CAT7 | UROKO | 2026-04-01 | 6 | 4 |
| 524622PWB | Uroko Wall Sconce | CAT7 | UROKO | 2026-05-01 | 7 | 3 |
| 524622PWB | Uroko Wall Sconce | CAT7 | UROKO | 2026-06-01 | 6 | 2 |
| 524645BN | Uroko 19.75-in 4 Light (40-watt) Black Nickel Flush Mount | CAT11 | UROKO | 2026-01-01 | 1 | 1 |
| 524645BN | Uroko 19.75-in 4 Light (40-watt) Black Nickel Flush Mount | CAT11 | UROKO | 2026-02-01 | 1 | 1 |
| 524645BN | Uroko 19.75-in 4 Light (40-watt) Black Nickel Flush Mount | CAT11 | UROKO | 2026-03-01 | 6 | 6 |
| 524645BN | Uroko 19.75-in 4 Light (40-watt) Black Nickel Flush Mount | CAT11 | UROKO | 2026-04-01 | 6 | 5 |
| 524645BN | Uroko 19.75-in 4 Light (40-watt) Black Nickel Flush Mount | CAT11 | UROKO | 2026-05-01 | 2 | 2 |
| 524645BN | Uroko 19.75-in 4 Light (40-watt) Black Nickel Flush Mount | CAT11 | UROKO | 2026-06-01 | 2 | 1 |
| 524645PWB | Uroko 19.75-in 4 Light (40-watt) Polished Winter Brass Flush Mount | CAT11 | UROKO | 2026-01-01 | 5 | 5 |
| 524645PWB | Uroko 19.75-in 4 Light (40-watt) Polished Winter Brass Flush Mount | CAT11 | UROKO | 2026-02-01 | 5 | 5 |
| 524645PWB | Uroko 19.75-in 4 Light (40-watt) Polished Winter Brass Flush Mount | CAT11 | UROKO | 2026-03-01 | 1 | 1 |
| 524645PWB | Uroko 19.75-in 4 Light (40-watt) Polished Winter Brass Flush Mount | CAT11 | UROKO | 2026-04-01 | 6 | 5 |
| 524645PWB | Uroko 19.75-in 4 Light (40-watt) Polished Winter Brass Flush Mount | CAT11 | UROKO | 2026-05-01 | 4 | 4 |
| 524655BN | UROKO 28 IN PENDANT BN | CAT1 | UROKO | 2026-01-01 | 9 | 8 |
| 524655BN | UROKO 28 IN PENDANT BN | CAT1 | UROKO | 2026-02-01 | 10 | 9 |
| 524655BN | UROKO 28 IN PENDANT BN | CAT1 | UROKO | 2026-03-01 | 8 | 8 |
| 524655BN | UROKO 28 IN PENDANT BN | CAT1 | UROKO | 2026-04-01 | 7 | 6 |
| 524655BN | UROKO 28 IN PENDANT BN | CAT1 | UROKO | 2026-05-01 | 7 | 6 |
| 524655BN | UROKO 28 IN PENDANT BN | CAT1 | UROKO | 2026-06-01 | 5 | 3 |
| 524655PWB | Uroko 28" Pendant | CAT1 | UROKO | 2025-12-01 | 1 | 1 |
| 524655PWB | Uroko 28" Pendant | CAT1 | UROKO | 2026-01-01 | 3 | 3 |
| 524655PWB | Uroko 28" Pendant | CAT1 | UROKO | 2026-02-01 | 4 | 4 |
| 524655PWB | Uroko 28" Pendant | CAT1 | UROKO | 2026-03-01 | 9 | 9 |
| 524655PWB | Uroko 28" Pendant | CAT1 | UROKO | 2026-04-01 | 11 | 9 |
| 524655PWB | Uroko 28" Pendant | CAT1 | UROKO | 2026-05-01 | 9 | 9 |
| 524655PWB | Uroko 28" Pendant | CAT1 | UROKO | 2026-06-01 | 3 | 3 |
| 524656BN | UROKO 34 IN PENDANT BN | CAT1 | UROKO | 2025-12-01 | 1 | 1 |
| 524656BN | UROKO 34 IN PENDANT BN | CAT1 | UROKO | 2026-01-01 | 2 | 2 |
| 524656BN | UROKO 34 IN PENDANT BN | CAT1 | UROKO | 2026-02-01 | 5 | 5 |
| 524656BN | UROKO 34 IN PENDANT BN | CAT1 | UROKO | 2026-03-01 | 2 | 2 |
| 524656BN | UROKO 34 IN PENDANT BN | CAT1 | UROKO | 2026-04-01 | 3 | 2 |
| 524656BN | UROKO 34 IN PENDANT BN | CAT1 | UROKO | 2026-05-01 | 3 | 3 |
| 524656BN | UROKO 34 IN PENDANT BN | CAT1 | UROKO | 2026-06-01 | 4 | 4 |
| 524656PWB | Uroko 34" Pendant | CAT1 | UROKO | 2026-01-01 | 2 | 2 |
| 524656PWB | Uroko 34" Pendant | CAT1 | UROKO | 2026-02-01 | 5 | 4 |
| 524656PWB | Uroko 34" Pendant | CAT1 | UROKO | 2026-03-01 | 4 | 4 |
| 524656PWB | Uroko 34" Pendant | CAT1 | UROKO | 2026-04-01 | 5 | 4 |
| 524656PWB | Uroko 34" Pendant | CAT1 | UROKO | 2026-05-01 | 4 | 4 |
| 524656PWB | Uroko 34" Pendant | CAT1 | UROKO | 2026-06-01 | 1 | 1 |
| 524661BN | Uroko 49.5-in 9 Light (40-watt) Black Nickel Linear Pendant | CAT20 | UROKO | 2026-02-01 | 3 | 3 |
| 524661BN | Uroko 49.5-in 9 Light (40-watt) Black Nickel Linear Pendant | CAT20 | UROKO | 2026-03-01 | 2 | 2 |
| 524661BN | Uroko 49.5-in 9 Light (40-watt) Black Nickel Linear Pendant | CAT20 | UROKO | 2026-04-01 | 3 | 2 |
| 524661BN | Uroko 49.5-in 9 Light (40-watt) Black Nickel Linear Pendant | CAT20 | UROKO | 2026-05-01 | 2 | 2 |
| 524661BN | Uroko 49.5-in 9 Light (40-watt) Black Nickel Linear Pendant | CAT20 | UROKO | 2026-06-01 | 1 | 1 |
| 524661PWB | Uroko 49.5-in 9 Light (40-watt) Polished Winter Brass Linear Pendant | CAT20 | UROKO | 2026-02-01 | 2 | 2 |
| 524661PWB | Uroko 49.5-in 9 Light (40-watt) Polished Winter Brass Linear Pendant | CAT20 | UROKO | 2026-04-01 | 4 | 3 |
| 524661PWB | Uroko 49.5-in 9 Light (40-watt) Polished Winter Brass Linear Pendant | CAT20 | UROKO | 2026-05-01 | 2 | 2 |
| 524661PWB | Uroko 49.5-in 9 Light (40-watt) Polished Winter Brass Linear Pendant | CAT20 | UROKO | 2026-06-01 | 3 | 3 |
| 524845JT | NATURALE SEMI FLUSH MOUNT | CAT11 | COL472 | 2026-03-01 | 1 | 1 |
| 524845JT | NATURALE SEMI FLUSH MOUNT | CAT11 | COL472 | 2026-04-01 | 1 | 1 |
| 524845JT | NATURALE SEMI FLUSH MOUNT | CAT11 | COL472 | 2026-05-01 | 1 | 1 |
| 524855JT | NATURALE 28 IN PENDANT | CAT1 | COL472 | 2026-02-01 | 1 | 1 |
| 524855JT | NATURALE 28 IN PENDANT | CAT1 | COL472 | 2026-04-01 | 1 | 1 |
| 524855JT | NATURALE 28 IN PENDANT | CAT1 | COL472 | 2026-06-01 | 1 | 1 |
| 524861JT | NATURALE ISLAND LIGHT | CAT9 | COL472 | 2026-02-01 | 1 | 1 |
| 524911WB | Kiriko 6-in (6-watt) LED Winter Brass Pendant | CAT1 | COL497 | 2026-02-01 | 3 | 1 |
| 524911WB | Kiriko 6-in (6-watt) LED Winter Brass Pendant | CAT1 | COL497 | 2026-03-01 | 1 | 1 |
| 524921WB | Kiriko 16.25-in (6-watt) LED Winter Brass Wall Sconce | CAT7 | COL497 | 2026-02-01 | 1 | 1 |
| 524921WB | Kiriko 16.25-in (6-watt) LED Winter Brass Wall Sconce | CAT7 | COL497 | 2026-03-01 | 1 | 1 |
| 524921WB | Kiriko 16.25-in (6-watt) LED Winter Brass Wall Sconce | CAT7 | COL497 | 2026-04-01 | 1 | 1 |
| 524921WB | Kiriko 16.25-in (6-watt) LED Winter Brass Wall Sconce | CAT7 | COL497 | 2026-05-01 | 2 | 1 |
| 524922WB | Kiriko 28-in (12-watt) LED Winter Brass Wall Sconce | CAT7 | COL497 | 2026-01-01 | 1 | 1 |
| 524922WB | Kiriko 28-in (12-watt) LED Winter Brass Wall Sconce | CAT7 | COL497 | 2026-02-01 | 3 | 3 |
| 524922WB | Kiriko 28-in (12-watt) LED Winter Brass Wall Sconce | CAT7 | COL497 | 2026-03-01 | 1 | 1 |
| 524922WB | Kiriko 28-in (12-watt) LED Winter Brass Wall Sconce | CAT7 | COL497 | 2026-04-01 | 1 | 1 |
| 524922WB | Kiriko 28-in (12-watt) LED Winter Brass Wall Sconce | CAT7 | COL497 | 2026-05-01 | 2 | 2 |
| 524951WB | Kiriko 24-in (54-watt) LED Winter Brass Chandelier | CAT2 | COL497 | 2026-01-01 | 1 | 1 |
| 524961WB | Kiriko 48-in (36-watt) LED Winter Brass Linear Pendant | CAT20 | COL497 | 2026-04-01 | 1 | 1 |
| 525155MG | MANTA 32 IN PENDANT | CAT1 | MANTA | 2026-01-01 | 1 | 1 |
| 525211PAB | EMBRACE 1 LT PENDANT | CAT1 | COL473 | 2026-01-01 | 2 | 1 |
| 525211PAB | EMBRACE 1 LT PENDANT | CAT1 | COL473 | 2026-02-01 | 3 | 3 |
| 525211PAB | EMBRACE 1 LT PENDANT | CAT1 | COL473 | 2026-03-01 | 3 | 1 |
| 525211PAB | EMBRACE 1 LT PENDANT | CAT1 | COL473 | 2026-04-01 | 4 | 2 |
| 525211PAB | EMBRACE 1 LT PENDANT | CAT1 | COL473 | 2026-05-01 | 8 | 3 |
| 525251PAB | EMBRACE 3 LT PENDANT | CAT1 | COL473 | 2026-01-01 | 1 | 1 |
| 525251PAB | EMBRACE 3 LT PENDANT | CAT1 | COL473 | 2026-02-01 | 1 | 1 |
| 525251PAB | EMBRACE 3 LT PENDANT | CAT1 | COL473 | 2026-05-01 | 2 | 2 |
| 525251PAB | EMBRACE 3 LT PENDANT | CAT1 | COL473 | 2026-06-01 | 1 | 1 |
| 525320MG | Flora Short Wall Sconce | CAT7 | FLORA | 2025-12-01 | 1 | 1 |
| 525320MG | Flora Short Wall Sconce | CAT7 | FLORA | 2026-01-01 | 17 | 8 |
| 525320MG | Flora Short Wall Sconce | CAT7 | FLORA | 2026-02-01 | 5 | 3 |
| 525320MG | Flora Short Wall Sconce | CAT7 | FLORA | 2026-03-01 | 20 | 12 |
| 525320MG | Flora Short Wall Sconce | CAT7 | FLORA | 2026-04-01 | 7 | 5 |
| 525320MG | Flora Short Wall Sconce | CAT7 | FLORA | 2026-05-01 | 10 | 2 |
| 525321MG | Flora Tall Wall Sconce | CAT7 | FLORA | 2026-01-01 | 6 | 4 |
| 525321MG | Flora Tall Wall Sconce | CAT7 | FLORA | 2026-02-01 | 24 | 10 |
| 525321MG | Flora Tall Wall Sconce | CAT7 | FLORA | 2026-03-01 | 17 | 9 |
| 525321MG | Flora Tall Wall Sconce | CAT7 | FLORA | 2026-04-01 | 13 | 6 |
| 525321MG | Flora Tall Wall Sconce | CAT7 | FLORA | 2026-05-01 | 10 | 4 |
| 525321MG | Flora Tall Wall Sconce | CAT7 | FLORA | 2026-06-01 | 2 | 2 |
| 525322MG | Flora Beaded Wall Sconce | CAT7 | FLORA | 2026-01-01 | 7 | 4 |
| 525322MG | Flora Beaded Wall Sconce | CAT7 | FLORA | 2026-02-01 | 1 | 1 |
| 525322MG | Flora Beaded Wall Sconce | CAT7 | FLORA | 2026-03-01 | 3 | 3 |
| 525322MG | Flora Beaded Wall Sconce | CAT7 | FLORA | 2026-04-01 | 4 | 2 |
| 525322MG | Flora Beaded Wall Sconce | CAT7 | FLORA | 2026-05-01 | 15 | 10 |
| 525322MG | Flora Beaded Wall Sconce | CAT7 | FLORA | 2026-06-01 | 8 | 3 |
| 525361MG | Flora Island Light | CAT9 | FLORA | 2026-01-01 | 7 | 5 |
| 525361MG | Flora Island Light | CAT9 | FLORA | 2026-03-01 | 4 | 4 |
| 525361MG | Flora Island Light | CAT9 | FLORA | 2026-04-01 | 6 | 4 |
| 525361MG | Flora Island Light | CAT9 | FLORA | 2026-05-01 | 4 | 3 |
| 525421OL | ALIFORM WALL SCONCE | CAT7 | COL474 | 2025-12-01 | 11 | 1 |
| 525457OL | ALIFORM 32 IN PENDANT | CAT1 | COL474 | 2026-02-01 | 1 | 1 |
| 525521PABW | SPIRA WALL SCONCE | CAT7 | SPIRA | 2026-01-01 | 4 | 2 |
| 525521PABW | SPIRA WALL SCONCE | CAT7 | SPIRA | 2026-02-01 | 2 | 1 |
| 525521PABW | SPIRA WALL SCONCE | CAT7 | SPIRA | 2026-03-01 | 2 | 1 |
| 525521PABW | SPIRA WALL SCONCE | CAT7 | SPIRA | 2026-04-01 | 1 | 1 |
| 525521PABW | SPIRA WALL SCONCE | CAT7 | SPIRA | 2026-05-01 | 3 | 2 |
| 525556PABW | SPIRA 36 IN CHANDELIER | CAT2 | SPIRA | 2026-04-01 | 2 | 2 |
| 525621OL | BLOOM WALL SCONCE | CAT7 | BLOOM | 2026-01-01 | 2 | 2 |
| 525621OL | BLOOM WALL SCONCE | CAT7 | BLOOM | 2026-02-01 | 1 | 1 |
| 525621OL | BLOOM WALL SCONCE | CAT7 | BLOOM | 2026-06-01 | 1 | 1 |
| 525656OL | BLOOM 28 IN CHANDELIER | CAT2 | BLOOM | 2026-01-01 | 1 | 1 |
| 525656OL | BLOOM 28 IN CHANDELIER | CAT2 | BLOOM | 2026-03-01 | 1 | 1 |
| 525745MGW | SOGA SEMI FLUSH MOUNT | CAT6 | SOGA | 2026-02-01 | 1 | 1 |
| 525745MGW | SOGA SEMI FLUSH MOUNT | CAT6 | SOGA | 2026-04-01 | 2 | 2 |
| 525745MGW | SOGA SEMI FLUSH MOUNT | CAT6 | SOGA | 2026-05-01 | 1 | 1 |
| 525756MGW | SOGA 28 IN PENDANT | CAT1 | SOGA | 2026-03-01 | 2 | 2 |
| 525756MGW | SOGA 28 IN PENDANT | CAT1 | SOGA | 2026-06-01 | 1 | 1 |
| 525761MGW | SOGA ISLAND LIGHT | CAT9 | SOGA | 2026-04-01 | 1 | 1 |
| 525921BCG/CLR | Coral Clear Glass Wall Sconce | CAT7 | CORAL | 2026-06-01 | 2 | 1 |
| 525921BCG/GRN | Coral Green Glass Wall Sconce | CAT7 | CORAL | 2026-01-01 | 1 | 1 |
| 525955BCG/GRN | Coral 8LT Green Glass Pendant | CAT2 | CORAL | 2026-02-01 | 1 | 1 |
| 525955BCG/GRN | Coral 8LT Green Glass Pendant | CAT2 | CORAL | 2026-05-01 | 1 | 1 |
| 526521BCG | Autumna 14.5-in 1 Light (40-watt) Brushed Champagne Gold Wall Sconce | CAT7 | COL501 | 2026-01-01 | 1 | 1 |
| 526521BCG | Autumna 14.5-in 1 Light (40-watt) Brushed Champagne Gold Wall Sconce | CAT7 | COL501 | 2026-02-01 | 2 | 1 |
| 526521BCG | Autumna 14.5-in 1 Light (40-watt) Brushed Champagne Gold Wall Sconce | CAT7 | COL501 | 2026-03-01 | 1 | 1 |
| 526521BCG | Autumna 14.5-in 1 Light (40-watt) Brushed Champagne Gold Wall Sconce | CAT7 | COL501 | 2026-05-01 | 6 | 2 |
| 526555BCG | Autumna 29.5-in 22 Light (40-watt) Brushed Champagne Gold Chandelier | CAT2 | COL501 | 2026-01-01 | 2 | 2 |
| 526555BCG | Autumna 29.5-in 22 Light (40-watt) Brushed Champagne Gold Chandelier | CAT2 | COL501 | 2026-02-01 | 2 | 2 |
| 526555BCG | Autumna 29.5-in 22 Light (40-watt) Brushed Champagne Gold Chandelier | CAT2 | COL501 | 2026-03-01 | 2 | 2 |
| 526821PABMG | Button Wall Sconce | CAT7 | COL489 | 2026-01-01 | 1 | 1 |
| 526821PABMG | Button Wall Sconce | CAT7 | COL489 | 2026-02-01 | 1 | 1 |
| 526821PABMG | Button Wall Sconce | CAT7 | COL489 | 2026-03-01 | 2 | 1 |
| 526821PABMG | Button Wall Sconce | CAT7 | COL489 | 2026-05-01 | 2 | 1 |
| 526821PABMG | Button Wall Sconce | CAT7 | COL489 | 2026-06-01 | 8 | 8 |
| 526845PABMG | Button Semi-Flush | CAT21 | COL489 | 2026-01-01 | 1 | 1 |
| 526845PABMG | Button Semi-Flush | CAT21 | COL489 | 2026-02-01 | 1 | 1 |
| 526845PABMG | Button Semi-Flush | CAT21 | COL489 | 2026-06-01 | 1 | 1 |
| 526855PABMG | Button 6 Lt Pendant | CAT1 | COL489 | 2026-01-01 | 2 | 2 |
| 526855PABMG | Button 6 Lt Pendant | CAT1 | COL489 | 2026-02-01 | 6 | 6 |
| 526855PABMG | Button 6 Lt Pendant | CAT1 | COL489 | 2026-03-01 | 2 | 2 |
| 526855PABMG | Button 6 Lt Pendant | CAT1 | COL489 | 2026-05-01 | 5 | 5 |
| 526855PABMG | Button 6 Lt Pendant | CAT1 | COL489 | 2026-06-01 | 10 | 10 |
| 527021WIV | Branche Wall Sconce | CAT7 | COL488 | 2026-03-01 | 1 | 1 |
| 527021WIV | Branche Wall Sconce | CAT7 | COL488 | 2026-04-01 | 2 | 1 |
| 527021WIV | Branche Wall Sconce | CAT7 | COL488 | 2026-05-01 | 2 | 1 |
| 527055WIV | Branche 27In Chandelier | CAT2 | COL488 | 2026-01-01 | 1 | 1 |
| 527055WIV | Branche 27In Chandelier | CAT2 | COL488 | 2026-02-01 | 2 | 2 |
| 527055WIV | Branche 27In Chandelier | CAT2 | COL488 | 2026-04-01 | 1 | 1 |
| 527055WIV | Branche 27In Chandelier | CAT2 | COL488 | 2026-06-01 | 1 | 1 |
| 527211BGZ | Onyx Vertical Pendant | CAT1 | ONYX | 2026-02-01 | 5 | 4 |
| 527211BGZ | Onyx Vertical Pendant | CAT1 | ONYX | 2026-04-01 | 1 | 1 |
| 527211BGZ | Onyx Vertical Pendant | CAT1 | ONYX | 2026-05-01 | 1 | 1 |
| 527261BGZ | Onyx Island Light | CAT9 | ONYX | 2026-02-01 | 4 | 4 |
| 527261BGZ | Onyx Island Light | CAT9 | ONYX | 2026-03-01 | 1 | 1 |
| 527261BGZ | Onyx Island Light | CAT9 | ONYX | 2026-05-01 | 1 | 1 |
| 527321WIV | Reef 8-in 2 Light (40-watt) Warm Ivory Wall Sconce | CAT7 | REEF | 2026-01-01 | 3 | 3 |
| 527321WIV | Reef 8-in 2 Light (40-watt) Warm Ivory Wall Sconce | CAT7 | REEF | 2026-03-01 | 4 | 4 |
| 527321WIV | Reef 8-in 2 Light (40-watt) Warm Ivory Wall Sconce | CAT7 | REEF | 2026-04-01 | 5 | 3 |
| 527321WIV | Reef 8-in 2 Light (40-watt) Warm Ivory Wall Sconce | CAT7 | REEF | 2026-06-01 | 1 | 1 |
| 527355WIV | Reef 34-in 8 Light (40-watt) Warm Ivory Chandelier | CAT2 | REEF | 2026-01-01 | 3 | 3 |
| 527355WIV | Reef 34-in 8 Light (40-watt) Warm Ivory Chandelier | CAT2 | REEF | 2026-02-01 | 1 | 1 |
| 527355WIV | Reef 34-in 8 Light (40-watt) Warm Ivory Chandelier | CAT2 | REEF | 2026-03-01 | 3 | 3 |
| 527355WIV | Reef 34-in 8 Light (40-watt) Warm Ivory Chandelier | CAT2 | REEF | 2026-04-01 | 4 | 4 |
| 527355WIV | Reef 34-in 8 Light (40-watt) Warm Ivory Chandelier | CAT2 | REEF | 2026-05-01 | 2 | 2 |
| 527455OLW | Amor 36-in 8 Light (40-watt) Oxidized Gold Leaf And White Chandelier | CAT2 | AMOR | 2026-01-01 | 3 | 3 |
| 527455OLW | Amor 36-in 8 Light (40-watt) Oxidized Gold Leaf And White Chandelier | CAT2 | AMOR | 2026-02-01 | 8 | 8 |
| 527455OLW | Amor 36-in 8 Light (40-watt) Oxidized Gold Leaf And White Chandelier | CAT2 | AMOR | 2026-03-01 | 3 | 2 |
| 527455OLW | Amor 36-in 8 Light (40-watt) Oxidized Gold Leaf And White Chandelier | CAT2 | AMOR | 2026-04-01 | 1 | 1 |
| 527751VGB | Adorn 35.75-in 40 Light (40-watt) Vintage Brass Chandelier | CAT2 | ADORN | 2026-01-01 | 1 | 1 |
| 527751VGB | Adorn 35.75-in 40 Light (40-watt) Vintage Brass Chandelier | CAT2 | ADORN | 2026-02-01 | 5 | 5 |
| 527751VGB | Adorn 35.75-in 40 Light (40-watt) Vintage Brass Chandelier | CAT2 | ADORN | 2026-03-01 | 1 | 1 |
| 527751VGB | Adorn 35.75-in 40 Light (40-watt) Vintage Brass Chandelier | CAT2 | ADORN | 2026-06-01 | 1 | 1 |
| 528051CH | Spettro 36-in 13 Light (50-watt) Chrome Chandelier | CAT2 | COL408 | 2026-02-01 | 2 | 2 |
| 528051PWB | — | — | — | 2026-03-01 | 5 | 1 |
| 528221MG | Fern 11.5-in 3 Light (40-watt) Modern Gold Wall Sconce | CAT7 | FERN | 2026-02-01 | 1 | 1 |
| 528221MG | Fern 11.5-in 3 Light (40-watt) Modern Gold Wall Sconce | CAT7 | FERN | 2026-03-01 | 1 | 1 |
| 528221MG | Fern 11.5-in 3 Light (40-watt) Modern Gold Wall Sconce | CAT7 | FERN | 2026-05-01 | 2 | 1 |
| 528255MG | Fern 36-in 14 Light (40-watt) Modern Gold Chandelier | CAT2 | FERN | 2026-02-01 | 2 | 2 |
| 528255MG | Fern 36-in 14 Light (40-watt) Modern Gold Chandelier | CAT2 | FERN | 2026-03-01 | 2 | 2 |
| 528255MG | Fern 36-in 14 Light (40-watt) Modern Gold Chandelier | CAT2 | FERN | 2026-04-01 | 1 | 1 |
| 528311WB | Bolsa 6.5-in 1 Light (40-watt) Winter Brass Pendant | CAT1 | BOLSA | 2026-01-01 | 2 | 2 |
| 528311WB | Bolsa 6.5-in 1 Light (40-watt) Winter Brass Pendant | CAT1 | BOLSA | 2026-02-01 | 2 | 2 |
| 528311WB | Bolsa 6.5-in 1 Light (40-watt) Winter Brass Pendant | CAT1 | BOLSA | 2026-04-01 | 3 | 2 |
| 528311WB | Bolsa 6.5-in 1 Light (40-watt) Winter Brass Pendant | CAT1 | BOLSA | 2026-05-01 | 5 | 3 |
| 528312WB | Bolsa 8-in 1 Light (40-watt) Winter Brass Pendant | CAT1 | BOLSA | 2026-01-01 | 1 | 1 |
| 528312WB | Bolsa 8-in 1 Light (40-watt) Winter Brass Pendant | CAT1 | BOLSA | 2026-02-01 | 2 | 2 |
| 528312WB | Bolsa 8-in 1 Light (40-watt) Winter Brass Pendant | CAT1 | BOLSA | 2026-04-01 | 3 | 1 |
| 528313WB | Bolsa 12-in 1 Light (40-watt) Winter Brass Pendant | CAT1 | BOLSA | 2026-02-01 | 3 | 3 |
| 528313WB | Bolsa 12-in 1 Light (40-watt) Winter Brass Pendant | CAT1 | BOLSA | 2026-04-01 | 5 | 4 |
| 528313WBWT | Bolsa 12-in 1 Light (40-watt) Winter Brass Pendant | CAT1 | BOLSA | 2026-01-01 | 1 | 1 |
| 528313WBWT | Bolsa 12-in 1 Light (40-watt) Winter Brass Pendant | CAT1 | BOLSA | 2026-02-01 | 1 | 1 |
| 528313WBWT | Bolsa 12-in 1 Light (40-watt) Winter Brass Pendant | CAT1 | BOLSA | 2026-03-01 | 1 | 1 |
| 528351WB | Bolsa 21.25-in 3 Light (40-watt) Winter Brass Chandelier | CAT2 | BOLSA | 2026-02-01 | 2 | 2 |
| 528351WB | Bolsa 21.25-in 3 Light (40-watt) Winter Brass Chandelier | CAT2 | BOLSA | 2026-03-01 | 5 | 5 |
| 528351WB | Bolsa 21.25-in 3 Light (40-watt) Winter Brass Chandelier | CAT2 | BOLSA | 2026-04-01 | 2 | 2 |
| 528351WB | Bolsa 21.25-in 3 Light (40-watt) Winter Brass Chandelier | CAT2 | BOLSA | 2026-05-01 | 1 | 1 |
| 528351WB | Bolsa 21.25-in 3 Light (40-watt) Winter Brass Chandelier | CAT2 | BOLSA | 2026-06-01 | 1 | 1 |
| 528351WBWT | Bolsa 21.25-in 3 Light (40-watt) Winter Brass Chandelier | CAT2 | BOLSA | 2026-02-01 | 3 | 3 |
| 528351WBWT | Bolsa 21.25-in 3 Light (40-watt) Winter Brass Chandelier | CAT2 | BOLSA | 2026-03-01 | 1 | 1 |
| 528352WB | Bolsa 31-in 6 Light (40-watt) Winter Brass Chandelier | CAT2 | BOLSA | 2026-02-01 | 4 | 4 |
| 528352WB | Bolsa 31-in 6 Light (40-watt) Winter Brass Chandelier | CAT2 | BOLSA | 2026-03-01 | 2 | 2 |
| 528352WB | Bolsa 31-in 6 Light (40-watt) Winter Brass Chandelier | CAT2 | BOLSA | 2026-05-01 | 1 | 1 |
| 528421RBG | Dos 14-in (7-watt) LED Rustic Gold and Brushed Gold Wall Sconce | CAT7 | DOS | 2026-02-01 | 1 | 1 |
| 528421RBG | Dos 14-in (7-watt) LED Rustic Gold and Brushed Gold Wall Sconce | CAT7 | DOS | 2026-04-01 | 1 | 1 |
| 528421RBG | Dos 14-in (7-watt) LED Rustic Gold and Brushed Gold Wall Sconce | CAT7 | DOS | 2026-06-01 | 1 | 1 |
| 528461RBG | Dos 48-in 6 Light (40-watt) Rustic Gold and Brushed Gold Linear Pendant | CAT20 | DOS | 2026-01-01 | 3 | 3 |
| 528461RBG | Dos 48-in 6 Light (40-watt) Rustic Gold and Brushed Gold Linear Pendant | CAT20 | DOS | 2026-02-01 | 2 | 2 |
| 528461RBG | Dos 48-in 6 Light (40-watt) Rustic Gold and Brushed Gold Linear Pendant | CAT20 | DOS | 2026-06-01 | 1 | 1 |
| 528521WB | Optics 11-in 1 Light (6-watt) Winter Brass Wall Sconce | CAT7 | COL481 | 2026-02-01 | 1 | 1 |
| 528521WB | Optics 11-in 1 Light (6-watt) Winter Brass Wall Sconce | CAT7 | COL481 | 2026-03-01 | 2 | 1 |
| 528521WB | Optics 11-in 1 Light (6-watt) Winter Brass Wall Sconce | CAT7 | COL481 | 2026-04-01 | 2 | 1 |
| 528521WB | Optics 11-in 1 Light (6-watt) Winter Brass Wall Sconce | CAT7 | COL481 | 2026-05-01 | 2 | 1 |
| 528555WB | Optics 36-in 6 Light (6-watt) Winter Brass Chandelier | CAT2 | COL481 | 2026-01-01 | 1 | 1 |
| 528555WB | Optics 36-in 6 Light (6-watt) Winter Brass Chandelier | CAT2 | COL481 | 2026-03-01 | 1 | 1 |
| 528555WB | Optics 36-in 6 Light (6-watt) Winter Brass Chandelier | CAT2 | COL481 | 2026-06-01 | 1 | 1 |
| 528645RSG | Moda 22-in 8 Light (6-watt) Rustic Gold Convertible Pendant / Semi-Flush | CAT21 | MODA | 2026-02-01 | 3 | 3 |
| 528645RSG | Moda 22-in 8 Light (6-watt) Rustic Gold Convertible Pendant / Semi-Flush | CAT21 | MODA | 2026-04-01 | 1 | 1 |
| 528645RSG | Moda 22-in 8 Light (6-watt) Rustic Gold Convertible Pendant / Semi-Flush | CAT21 | MODA | 2026-05-01 | 2 | 1 |
| 528655RSG | Moda 32-in 12 Light (6-watt) Rustic Gold Chandelier | CAT2 | MODA | 2026-02-01 | 2 | 2 |
| 528655RSG | Moda 32-in 12 Light (6-watt) Rustic Gold Chandelier | CAT2 | MODA | 2026-03-01 | 1 | 1 |
| 528655RSG/F | — | — | — | 2026-03-01 | 5 | 1 |
| 528721WB | Lumba 20-in (12-watt) LED Winter Brass Wall Sconce | CAT7 | LUMBA | 2026-02-01 | 3 | 3 |
| 528721WB | Lumba 20-in (12-watt) LED Winter Brass Wall Sconce | CAT7 | LUMBA | 2026-04-01 | 9 | 3 |
| 528721WB | Lumba 20-in (12-watt) LED Winter Brass Wall Sconce | CAT7 | LUMBA | 2026-05-01 | 3 | 2 |
| 528721WB | Lumba 20-in (12-watt) LED Winter Brass Wall Sconce | CAT7 | LUMBA | 2026-06-01 | 2 | 2 |
| 528741WB | Lumba 14-in (6-watt) LED Winter Brass Flush Mount | CAT11 | LUMBA | 2026-04-01 | 2 | 1 |
| 528742WB | Lumba 17-in (12-watt) LED Winter Brass Flush Mount | CAT11 | LUMBA | 2026-01-01 | 1 | 1 |
| 528742WB | Lumba 17-in (12-watt) LED Winter Brass Flush Mount | CAT11 | LUMBA | 2026-04-01 | 2 | 1 |
| 528743WB | Lumba 21-in (20-watt) LED Winter Brass Flush Mount | CAT11 | LUMBA | 2026-01-01 | 2 | 2 |
| 528743WB | Lumba 21-in (20-watt) LED Winter Brass Flush Mount | CAT11 | LUMBA | 2026-02-01 | 1 | 1 |
| 528743WB | Lumba 21-in (20-watt) LED Winter Brass Flush Mount | CAT11 | LUMBA | 2026-06-01 | 2 | 2 |
| 528821MG | Florette 6.5-in 1 Light (25-watt) Modern Gold Wall Sconce | CAT7 | COL482 | 2026-02-01 | 8 | 5 |
| 528821MG | Florette 6.5-in 1 Light (25-watt) Modern Gold Wall Sconce | CAT7 | COL482 | 2026-03-01 | 1 | 1 |
| 528821MG | Florette 6.5-in 1 Light (25-watt) Modern Gold Wall Sconce | CAT7 | COL482 | 2026-04-01 | 1 | 1 |
| 529021PAB | Vittoria 10.75-in 2 Light (40-watt) Pearlized Antique Brass Wall Sconce | CAT7 | COL500 | 2026-02-01 | 2 | 1 |
| 529055PAB | Vittoria 28-in 6 Light (40-watt) Pearlized Antique Brass Chandelier | CAT2 | COL500 | 2026-02-01 | 1 | 1 |
| 529055PAB | Vittoria 28-in 6 Light (40-watt) Pearlized Antique Brass Chandelier | CAT2 | COL500 | 2026-03-01 | 2 | 2 |
| 529056PAB | Vittoria 34-in 9 Light (40-watt) Pearlized Antique Brass Chandelier | CAT2 | COL500 | 2026-04-01 | 1 | 1 |
| 529056PAB | Vittoria 34-in 9 Light (40-watt) Pearlized Antique Brass Chandelier | CAT2 | COL500 | 2026-05-01 | 1 | 1 |
| 529255ORB | Rizo 28-in 6 Light (40-watt) Oil Rubbed Bronze Chandelier | CAT2 | RIZO | 2026-04-01 | 1 | 1 |
| 529321BCG | Spilla 18-in (5-watt) LED Brushed Champagne Gold Wall Sconce | CAT7 | COL504 | 2026-02-01 | 1 | 1 |
| 529321BCG | Spilla 18-in (5-watt) LED Brushed Champagne Gold Wall Sconce | CAT7 | COL504 | 2026-05-01 | 1 | 1 |
| 529511SBN | Pallina 7.5-in 1 Light (40-watt) Satin Black Nickel Pendant | CAT1 | COL499 | 2026-01-01 | 1 | 1 |
| 529511SBN | Pallina 7.5-in 1 Light (40-watt) Satin Black Nickel Pendant | CAT1 | COL499 | 2026-03-01 | 2 | 2 |
| 529552SBN | Pallina 24-in 6 Light (40-watt) Satin Black Nickel Chandelier | CAT2 | COL499 | 2026-02-01 | 1 | 1 |
| 529553SGWB | Pallina 32-in 9 Light (40-watt) Smoked Glass Winter Brass Chandelier | CAT2 | COL499 | 2026-02-01 | 3 | 3 |
| 5407SV | Windsor 10 Light Island Light | CAT14 | COL668 | 2026-01-01 | 1 | 1 |
| 5413SV | Windsor 40 Light 2 Tier Chande | CAT14 | COL668 | 2026-01-01 | 1 | 1 |
| 5415SV | Windsor 4 Light 27.5 Inch Pend | CAT14 | COL668 | 2026-01-01 | 3 | 1 |
| 5756SZ | — | — | — | 2025-12-01 | 2 | 1 |
| 6273PSN | Ashington 3 Light Bath | CAT3 | COL450 | 2026-01-01 | 1 | 1 |
| 6273PSN | Ashington 3 Light Bath | CAT3 | COL450 | 2026-05-01 | 1 | 1 |
| 6304OB-1 | Lunaire 4 Light Bath | CAT14 | COL673 | 2026-03-01 | 1 | 1 |
| 6311AC | — | — | — | 2026-03-01 | 13 | 1 |
| 6311AC | — | — | — | 2026-04-01 | 3 | 1 |
| 6311AC | — | — | — | 2026-06-01 | 4 | 1 |
| 6312AC | — | — | — | 2025-12-01 | 3 | 2 |
| 6312AC | — | — | — | 2026-01-01 | 2 | 2 |
| 6312AC | — | — | — | 2026-02-01 | 2 | 2 |
| 6312AC | — | — | — | 2026-03-01 | 3 | 2 |
| 6312AC | — | — | — | 2026-04-01 | 4 | 3 |
| 6312AC | — | — | — | 2026-05-01 | 1 | 1 |
| 6312AC | — | — | — | 2026-06-01 | 2 | 2 |
| 6314AC | — | — | — | 2025-12-01 | 2 | 1 |
| 6314AC | — | — | — | 2026-01-01 | 4 | 2 |
| 6314AC | — | — | — | 2026-03-01 | 6 | 3 |
| 6314AC | — | — | — | 2026-04-01 | 1 | 1 |
| 6314AC | — | — | — | 2026-05-01 | 1 | 1 |
| 6314PS | — | — | — | 2026-02-01 | 2 | 1 |
| 6314PS | — | — | — | 2026-03-01 | 1 | 1 |
| 6483TS | Atelier 23 Inch Pendant | CAT14 | COL675 | 2026-04-01 | 2 | 1 |
| 6495AC | — | — | — | 2026-01-01 | 1 | 1 |
| 6601EZ | Eternity 1 Light Wall Sconce | CAT7 | COL451 | 2026-05-01 | 9 | 3 |
| 6605EZ | Eternity 3 Light Semi Flush Mount | CAT6 | COL451 | 2026-01-01 | 2 | 1 |
| 6605EZ | Eternity 3 Light Semi Flush Mount | CAT6 | COL451 | 2026-03-01 | 5 | 1 |
| 6605EZ | Eternity 3 Light Semi Flush Mount | CAT6 | COL451 | 2026-04-01 | 1 | 1 |
| 6606EZ | Eternity 3 Light Pendant | CAT1 | COL451 | 2025-12-01 | 3 | 2 |
| 6606EZ | Eternity 3 Light Pendant | CAT1 | COL451 | 2026-03-01 | 1 | 1 |
| 6606EZ | Eternity 3 Light Pendant | CAT1 | COL451 | 2026-06-01 | 1 | 1 |
| 6609EZ | Eternity 5 Light Pendant | CAT1 | COL451 | 2025-12-01 | 1 | 1 |
| 6609EZ | Eternity 5 Light Pendant | CAT1 | COL451 | 2026-01-01 | 1 | 1 |
| 6609EZ | Eternity 5 Light Pendant | CAT1 | COL451 | 2026-03-01 | 3 | 2 |
| 6609EZ | Eternity 5 Light Pendant | CAT1 | COL451 | 2026-04-01 | 1 | 1 |
| 6609EZ | Eternity 5 Light Pendant | CAT1 | COL451 | 2026-05-01 | 4 | 4 |
| 6609EZ | Eternity 5 Light Pendant | CAT1 | COL451 | 2026-06-01 | 1 | 1 |
| 6615BZG | — | — | — | 2026-02-01 | 1 | 1 |
| 7040FG | Coronado 15 Light Round Chandelier | CAT2 | COL452 | 2026-01-01 | 3 | 3 |
| 7040FG | Coronado 15 Light Round Chandelier | CAT2 | COL452 | 2026-02-01 | 1 | 1 |
| 7040FG | Coronado 15 Light Round Chandelier | CAT2 | COL452 | 2026-03-01 | 3 | 3 |
| 7040FG | Coronado 15 Light Round Chandelier | CAT2 | COL452 | 2026-04-01 | 4 | 2 |
| 7042FG | Coronado 2 Light Wall Bracket | CAT7 | COL452 | 2026-02-01 | 4 | 1 |
| 7042FG | Coronado 2 Light Wall Bracket | CAT7 | COL452 | 2026-03-01 | 4 | 2 |
| 7042FG | Coronado 2 Light Wall Bracket | CAT7 | COL452 | 2026-04-01 | 2 | 1 |
| 7046FG | Coronado 6 Light Chandelier | CAT2 | COL452 | 2026-02-01 | 3 | 2 |
| 7046FG | Coronado 6 Light Chandelier | CAT2 | COL452 | 2026-04-01 | 2 | 1 |
| 7046FG | Coronado 6 Light Chandelier | CAT2 | COL452 | 2026-05-01 | 1 | 1 |
| 7047FG | Coronado 16 Inch Semi Flush Mount | CAT6 | COL452 | 2026-06-01 | 1 | 1 |
| 7048FG | Coronado 8 Light Oval Chandelier | CAT2 | COL452 | 2026-01-01 | 1 | 1 |
| 7049FG | Coronado 8 Light Round Chandelier | CAT2 | COL452 | 2026-05-01 | 1 | 1 |
| 7091VI | Irvine 1 Light Wall Sconce | CAT7 | COL453 | 2026-06-01 | 1 | 1 |
| 7095VI | Irvine 1 Light Mini Pendant | CAT5 | COL453 | 2026-01-01 | 1 | 1 |
| 7095VI | Irvine 1 Light Mini Pendant | CAT5 | COL453 | 2026-02-01 | 2 | 1 |
| 7097VI | Irvine 4 Light Chandelier | CAT2 | COL453 | 2026-06-01 | 1 | 1 |
| 7098VI | Irvine 8 Light Chandelier | CAT2 | COL453 | 2026-03-01 | 1 | 1 |
| 7202 | — | — | — | 2026-01-01 | 1 | 1 |
| 7202 | — | — | — | 2026-03-01 | 2 | 2 |
| 7414CL | Livingston Small Lantern | CAT4 | COL458 | 2026-01-01 | 2 | 1 |
| 7414CL | Livingston Small Lantern | CAT4 | COL458 | 2026-04-01 | 6 | 3 |
| 7415CL | Livingston Medium Lantern | CAT4 | COL458 | 2026-02-01 | 1 | 1 |
| 7415CL | Livingston Medium Lantern | CAT4 | COL458 | 2026-04-01 | 3 | 2 |
| 7415CL | Livingston Medium Lantern | CAT4 | COL458 | 2026-05-01 | 2 | 2 |
| 7415CL | Livingston Medium Lantern | CAT4 | COL458 | 2026-06-01 | 2 | 2 |
| 7416CL | Livingston Large Lantern | CAT4 | COL458 | 2026-02-01 | 3 | 3 |
| 7416CL | Livingston Large Lantern | CAT4 | COL458 | 2026-06-01 | 1 | 1 |
| 7540OC | Solana (5+1) Light 2 Tier Chan | CAT14 | COL689 | 2026-06-01 | 1 | 1 |
| 803505 | Colorways 36In Mirror | CAT18 | COL494 | 2026-02-01 | 1 | 1 |
| 803605 | Cocco 31" Coconut Mirror | CAT18 | COCCO | 2026-04-01 | 2 | 2 |
| 803805 | Rose 36" Capiz Mirror | CAT18 | ROSE | 2026-01-01 | 2 | 2 |
| 803805 | Rose 36" Capiz Mirror | CAT18 | ROSE | 2026-02-01 | 2 | 2 |
| 803805 | Rose 36" Capiz Mirror | CAT18 | ROSE | 2026-03-01 | 1 | 1 |
| 803805 | Rose 36" Capiz Mirror | CAT18 | ROSE | 2026-04-01 | 3 | 3 |
| 803805 | Rose 36" Capiz Mirror | CAT18 | ROSE | 2026-05-01 | 1 | 1 |
| 803905 | Divisio 30" Mirror | CAT18 | COL486 | 2026-02-01 | 1 | 1 |
| 803905 | Divisio 30" Mirror | CAT18 | COL486 | 2026-03-01 | 1 | 1 |
| 803905 | Divisio 30" Mirror | CAT18 | COL486 | 2026-05-01 | 1 | 1 |
| 804105 | Foglie 40" Jute Mirror | CAT18 | COL487 | 2026-04-01 | 1 | 1 |
| 8045 | — | — | — | 2026-02-01 | 8 | 1 |
| 8045 | — | — | — | 2026-04-01 | 12 | 1 |
| 9000BB | Santa Barbara Outdoor 2 Light Medium Porch Light | CAT34 | COL459 | 2026-01-01 | 2 | 1 |
| 9001BB | Santa Barbara Outdoor 2 Light Small Wall Bracket | CAT34 | COL459 | 2026-02-01 | 2 | 1 |
| 9001BB | Santa Barbara Outdoor 2 Light Small Wall Bracket | CAT34 | COL459 | 2026-04-01 | 11 | 2 |
| 9001BB | Santa Barbara Outdoor 2 Light Small Wall Bracket | CAT34 | COL459 | 2026-05-01 | 9 | 1 |
| 9001BB | Santa Barbara Outdoor 2 Light Small Wall Bracket | CAT34 | COL459 | 2026-06-01 | 2 | 1 |
| 9001MB | Santa Barbara Outdoor 2 Light Small Wall Bracket | CAT34 | COL459 | 2026-02-01 | 4 | 3 |
| 9001MB | Santa Barbara Outdoor 2 Light Small Wall Bracket | CAT34 | COL459 | 2026-03-01 | 4 | 2 |
| 9001MB | Santa Barbara Outdoor 2 Light Small Wall Bracket | CAT34 | COL459 | 2026-04-01 | 1 | 1 |
| 9001MB | Santa Barbara Outdoor 2 Light Small Wall Bracket | CAT34 | COL459 | 2026-05-01 | 1 | 1 |
| 9002BB | Santa Barbara Outdoor 3 Light Medium Wall Bracket | CAT34 | COL459 | 2026-02-01 | 3 | 1 |
| 9002BB | Santa Barbara Outdoor 3 Light Medium Wall Bracket | CAT34 | COL459 | 2026-04-01 | 10 | 2 |
| 9002MB | Santa Barbara Outdoor 3 Light Medium Wall Bracket | CAT34 | COL459 | 2026-01-01 | 4 | 1 |
| 9002MB | Santa Barbara Outdoor 3 Light Medium Wall Bracket | CAT34 | COL459 | 2026-02-01 | 3 | 2 |
| 9003BB | Santa Barbara Outdoor 4 Light Large Wall Bracket | CAT34 | COL459 | 2026-02-01 | 2 | 1 |
| 9003BB | Santa Barbara Outdoor 4 Light Large Wall Bracket | CAT34 | COL459 | 2026-04-01 | 3 | 1 |
| 9003MB | Santa Barbara Outdoor 4 Light Large Wall Bracket | CAT34 | COL459 | 2026-01-01 | 8 | 2 |
| 9003MB | Santa Barbara Outdoor 4 Light Large Wall Bracket | CAT34 | COL459 | 2026-06-01 | 2 | 1 |
| 9007BB | Santa Barbara Outdoor 3 Light Medium Hanging Lantern | CAT15 | COL459 | 2025-12-01 | 1 | 1 |
| 9007BB | Santa Barbara Outdoor 3 Light Medium Hanging Lantern | CAT15 | COL459 | 2026-04-01 | 2 | 2 |
| 9007BB | Santa Barbara Outdoor 3 Light Medium Hanging Lantern | CAT15 | COL459 | 2026-05-01 | 2 | 2 |
| 9007MB | Santa Barbara Outdoor 3 Light Medium Hanging Lantern | CAT15 | COL459 | 2026-03-01 | 1 | 1 |
| 9012BB | Santa Barbara Outdoor 3 Light Medium Post Mount Lantern | CAT10 | COL459 | 2026-04-01 | 2 | 2 |
| 9012BB | Santa Barbara Outdoor 3 Light Medium Post Mount Lantern | CAT10 | COL459 | 2026-05-01 | 5 | 3 |
| 9017BB | Santa Barbara Outdoor 2 Light Flush Mount | CAT17 | COL459 | 2026-02-01 | 1 | 1 |
| 9017BB | Santa Barbara Outdoor 2 Light Flush Mount | CAT17 | COL459 | 2026-03-01 | 1 | 1 |
| 9017BB | Santa Barbara Outdoor 2 Light Flush Mount | CAT17 | COL459 | 2026-05-01 | 1 | 1 |
| 9059BB | — | — | — | 2026-04-01 | 1 | 1 |
| 9059MB | — | — | — | 2026-04-01 | 2 | 1 |
| 9162PD | Ponderosa Outdoor 2 Light Wall Bracket (Left) | CAT34 | COL460 | 2026-01-01 | 1 | 1 |
| 9162PD | Ponderosa Outdoor 2 Light Wall Bracket (Left) | CAT34 | COL460 | 2026-05-01 | 1 | 1 |
| 9163PD | Ponderosa Outdoor 2 Light Wall Bracket (Right) | CAT34 | COL460 | 2026-05-01 | 1 | 1 |
| 9173PD | Ponderosa Outdoor 3 Light Lant | CAT14 | COL590 | 2026-03-01 | 1 | 1 |
| 9178PD | Ponderosa Outdoor Pier Mount Base | CAT10 | COL460 | 2026-01-01 | 1 | 1 |
| 9178PD | Ponderosa Outdoor Pier Mount Base | CAT10 | COL460 | 2026-04-01 | 2 | 1 |
| 9238BB | Hartford Outdoor 3 Light Mediu | CAT14 | COL694 | 2026-04-01 | 1 | 1 |
| 9392WT | Tudor Outdoor 3 Light Medium W | CAT14 | COL696 | 2026-02-01 | 2 | 1 |
| 9392WT | Tudor Outdoor 3 Light Medium W | CAT14 | COL696 | 2026-04-01 | 1 | 1 |
| 9411MB | Anastasia Outdoor 1 Light Small Wall Bracket | CAT34 | COL461 | 2026-01-01 | 1 | 1 |
| 9411MB | Anastasia Outdoor 1 Light Small Wall Bracket | CAT34 | COL461 | 2026-02-01 | 1 | 1 |
| 9411MB | Anastasia Outdoor 1 Light Small Wall Bracket | CAT34 | COL461 | 2026-03-01 | 2 | 1 |
| 9411MB | Anastasia Outdoor 1 Light Small Wall Bracket | CAT34 | COL461 | 2026-04-01 | 1 | 1 |
| 9411MB | Anastasia Outdoor 1 Light Small Wall Bracket | CAT34 | COL461 | 2026-05-01 | 5 | 2 |
| 9412MB | Anastasia Outdoor 2 Light Medium Wall Bracket | CAT34 | COL461 | 2026-01-01 | 5 | 3 |
| 9412MB | Anastasia Outdoor 2 Light Medium Wall Bracket | CAT34 | COL461 | 2026-02-01 | 10 | 3 |
| 9412MB | Anastasia Outdoor 2 Light Medium Wall Bracket | CAT34 | COL461 | 2026-03-01 | 3 | 1 |
| 9412MB | Anastasia Outdoor 2 Light Medium Wall Bracket | CAT34 | COL461 | 2026-04-01 | 7 | 2 |
| 9412MB | Anastasia Outdoor 2 Light Medium Wall Bracket | CAT34 | COL461 | 2026-05-01 | 21 | 3 |
| 9412MB | Anastasia Outdoor 2 Light Medium Wall Bracket | CAT34 | COL461 | 2026-06-01 | 2 | 1 |
| 9413MB | Anastasia Outdoor 2 Light Large Wall Bracket | CAT34 | COL461 | 2026-01-01 | 9 | 2 |
| 9413MB | Anastasia Outdoor 2 Light Large Wall Bracket | CAT34 | COL461 | 2026-05-01 | 4 | 1 |
| 9417BB | Anastasia Outdoor 2 Light Medium Hanging Lantern | CAT15 | COL461 | 2026-02-01 | 4 | 1 |
| 9422BB | Anastasia Outdoor 2 Light Large Post Mount | CAT10 | COL461 | 2026-02-01 | 6 | 1 |
| 9422MB | Anastasia Outdoor 2 Light Large Post Mount | CAT10 | COL461 | 2026-04-01 | 2 | 1 |
| AMFS-044 | — | — | — | 2026-05-01 | 2 | 2 |
| AP520711-21-51-52 | — | — | — | 2025-12-01 | 1 | 1 |
| B135-0038-00 | — | — | — | 2026-03-01 | 6 | 1 |
| B135-0038-01 | — | — | — | 2026-04-01 | 15 | 1 |
| B135-0040-01 | — | — | — | 2025-12-01 | 20 | 1 |
| B135-0040-01 | — | — | — | 2026-01-01 | 40 | 2 |
| B135-0040-01 | — | — | — | 2026-02-01 | 18 | 1 |
| B135-0040-01 | — | — | — | 2026-04-01 | 140 | 1 |
| B135-0040-01 | — | — | — | 2026-06-01 | 100 | 1 |
| B136-0045-1A | — | — | — | 2026-03-01 | 5 | 1 |
| B136-0045-2A | — | — | — | 2026-05-01 | 1 | 1 |
| B230-0002-00 | — | — | — | 2026-02-01 | 56 | 1 |
| B242-0008-2A | — | — | — | 2026-05-01 | 5 | 1 |
| B4285TO | — | — | — | 2026-05-01 | 2 | 1 |
| BP090021-052 | — | — | — | 2025-12-01 | 2 | 1 |
| BP090021-052 | — | — | — | 2026-01-01 | 2 | 1 |
| BP090021-052 | — | — | — | 2026-04-01 | 1 | 1 |
| BW6018 | — | — | — | 2026-02-01 | 1 | 1 |
| BW6031 | — | — | — | 2026-02-01 | 1 | 1 |
| BW6038 | — | — | — | 2026-01-01 | 1 | 1 |
| BW6044 | — | — | — | 2026-03-01 | 4 | 2 |
| BW6045 | — | — | — | 2026-03-01 | 1 | 1 |
| BW6045 | — | — | — | 2026-06-01 | 1 | 1 |
| BW6184 | — | — | — | 2026-03-01 | 1 | 1 |
| BW6MG | — | — | — | 2026-02-01 | 1 | 1 |
| BW6PAB | — | — | — | 2026-02-01 | 1 | 1 |
| BW6WB | — | — | — | 2026-01-01 | 1 | 1 |
| C034740-010-FR001 | — | — | — | 2026-01-01 | 1 | 1 |
| C045221-41-55-56-LEAF | — | — | — | 2026-04-01 | 1 | 1 |
| C046821 | — | — | — | 2026-04-01 | 2 | 1 |
| C099021-22 | — | — | — | 2026-01-01 | 1 | 1 |
| C099021-22 | — | — | — | 2026-04-01 | 1 | 1 |
| C099021-22 | — | — | — | 2026-05-01 | 1 | 1 |
| C10-10-14-0G-052 | — | — | — | 2026-03-01 | 3 | 1 |
| C11831-010-FR001 | — | — | — | 2026-03-01 | 1 | 1 |
| CCTSAMPLE4X4X3 | — | — | — | 2026-04-01 | 1 | 1 |
| CH4GA-CL-O | — | — | — | 2026-01-01 | 1 | 1 |
| CH4GA-CL-O | — | — | — | 2026-02-01 | 1 | 1 |
| CH4GA-MGM-R | — | — | — | 2026-01-01 | 2 | 1 |
| CH4MM010R | — | — | — | 2026-05-01 | 2 | 1 |
| CH4MM052R | — | — | — | 2026-01-01 | 1 | 1 |
| CH4MMDBR | — | — | — | 2026-01-01 | 4 | 1 |
| CH519455WB-CENTER | — | — | — | 2026-01-01 | 10 | 5 |
| CH519455WB-CENTER | — | — | — | 2026-02-01 | 6 | 2 |
| CH519455WB-CENTER | — | — | — | 2026-05-01 | 1 | 1 |
| CH519455WB-CENTER-16FT | — | — | — | 2026-02-01 | 14 | 5 |
| CH519455WB-CENTER-16FT | — | — | — | 2026-03-01 | 1 | 1 |
| CH519455WB-CENTER-16FT | — | — | — | 2026-06-01 | 1 | 1 |
| CH519455WB-CENTER-20FT | — | — | — | 2026-03-01 | 4 | 2 |
| CH519455WB-CENTER-20FT | — | — | — | 2026-05-01 | 6 | 2 |
| CH519671STB | — | — | — | 2026-01-01 | 1 | 1 |
| CH523911-56-WGL | — | — | — | 2026-04-01 | 1 | 1 |
| CH5MM004R | — | — | — | 2026-04-01 | 1 | 1 |
| CH5MM010R | — | — | — | 2026-01-01 | 2 | 1 |
| CH5MM010R | — | — | — | 2026-04-01 | 3 | 2 |
| CH5MM017R | — | — | — | 2026-03-01 | 1 | 1 |
| CH5MM045R | — | — | — | 2026-06-01 | 2 | 2 |
| CH6MM010R | — | — | — | 2026-02-01 | 12 | 1 |
| CH6MM044R | — | — | — | 2026-03-01 | 1 | 1 |
| CH6MM045R | — | — | — | 2026-05-01 | 1 | 1 |
| CH6MM184R | — | — | — | 2026-04-01 | 2 | 1 |
| CH7GA-BI-O | — | — | — | 2025-12-01 | 6 | 2 |
| CH7GA-FG-O | — | — | — | 2026-05-01 | 2 | 1 |
| CH7GA-MG-O | — | — | — | 2026-03-01 | 4 | 1 |
| CH7GA-OL-O | — | — | — | 2026-01-01 | 2 | 2 |
| CH7GA-OL-O | — | — | — | 2026-02-01 | 4 | 3 |
| CH7GA-OL-O | — | — | — | 2026-03-01 | 1 | 1 |
| CH7GA-OL-O | — | — | — | 2026-04-01 | 6 | 6 |
| CH7GA-OL-O | — | — | — | 2026-05-01 | 8 | 4 |
| CH7GA-OSL-R | — | — | — | 2026-01-01 | 2 | 2 |
| CH7GA-OSL-R | — | — | — | 2026-04-01 | 1 | 1 |
| CH7GA-PAB-O | — | — | — | 2026-06-01 | 3 | 1 |
| CH7GA-RM-O | — | — | — | 2026-01-01 | 1 | 1 |
| CH7GA-RM-O | — | — | — | 2026-04-01 | 1 | 1 |
| CH8MM038R | — | — | — | 2026-02-01 | 3 | 3 |
| CS012170-010-FR001-A | — | — | — | 2026-06-01 | 1 | 1 |
| CS012170-045-FR001-A | — | — | — | 2026-02-01 | 1 | 1 |
| CS012171-010-FR001-A | — | — | — | 2026-05-01 | 2 | 1 |
| CS012172-045-FR001-A | — | — | — | 2026-03-01 | 2 | 1 |
| CS012172-045-FR001-B | — | — | — | 2026-03-01 | 2 | 1 |
| CS012174-010-FR001-A | — | — | — | 2026-01-01 | 1 | 1 |
| CS012174-010-FR001-A | — | — | — | 2026-04-01 | 2 | 1 |
| CS012174-010-FR001-B | — | — | — | 2026-04-01 | 2 | 1 |
| CS012174-045-FR001-C | — | — | — | 2026-02-01 | 2 | 2 |
| CS012174-045-FR001-C | — | — | — | 2026-03-01 | 1 | 1 |
| CS028541-017-FR001-A | — | — | — | 2026-02-01 | 1 | 1 |
| CS034751-010-FR001-A | — | — | — | 2026-01-01 | 5 | 1 |
| CS036661-038-FR001-C | — | — | — | 2026-05-01 | 20 | 2 |
| CS036661-038-FR001-C | — | — | — | 2026-06-01 | 77 | 1 |
| CS036661-038-FR001-D | — | — | — | 2026-05-01 | 20 | 2 |
| CS036661-038-FR001-D | — | — | — | 2026-06-01 | 77 | 1 |
| CS036721-STD | — | — | — | 2026-05-01 | 1 | 1 |
| CS037656-038-FR001-B | — | — | — | 2026-04-01 | 1 | 1 |
| CS037656-038-FR001-B | — | — | — | 2026-06-01 | 1 | 1 |
| CS037656-038-FR001-C | — | — | — | 2026-06-01 | 1 | 1 |
| CS037656-038-FR001-D | — | — | — | 2026-03-01 | 2 | 1 |
| CS040376-044-FR001-A | — | — | — | 2026-01-01 | 2 | 1 |
| CS040376-044-FR001-A | — | — | — | 2026-02-01 | 2 | 1 |
| CS040376-044-FR001-A | — | — | — | 2026-03-01 | 4 | 1 |
| CS040561-062-FR008-B | — | — | — | 2026-03-01 | 3 | 1 |
| CS040561-062-FR008-E | — | — | — | 2026-03-01 | 3 | 1 |
| CS041450-51-FR001 | — | — | — | 2026-05-01 | 6 | 1 |
| CS042656-61-FR001-A | — | — | — | 2026-01-01 | 6 | 1 |
| CS046251-073-FR001-C7 | — | — | — | 2026-06-01 | 4 | 1 |
| CS046721-73-LONG | — | — | — | 2026-01-01 | 1 | 1 |
| CS046721-73-SHORT | — | — | — | 2026-01-01 | 2 | 1 |
| CS511856BCG-A | — | — | — | 2026-03-01 | 2 | 1 |
| CS511856BCG-A | — | — | — | 2026-05-01 | 4 | 1 |
| CS511856BCG-C | — | — | — | 2026-04-01 | 2 | 1 |
| CS511857BCG-A | — | — | — | 2026-03-01 | 3 | 1 |
| CS511857BCG-A | — | — | — | 2026-04-01 | 3 | 1 |
| CS521156PAB-B | — | — | — | 2026-02-01 | 30 | 1 |
| CS521158PAB-A | — | — | — | 2026-01-01 | 3 | 1 |
| CS521158PAB-B | — | — | — | 2026-01-01 | 15 | 1 |
| CS521158PAB-B | — | — | — | 2026-02-01 | 27 | 1 |
| CS521158PAB-B | — | — | — | 2026-05-01 | 2 | 1 |
| CS521158PAB-C | — | — | — | 2026-03-01 | 3 | 1 |
| CS521158PAB-C | — | — | — | 2026-05-01 | 2 | 1 |
| CS521158PAB-D | — | — | — | 2026-05-01 | 4 | 1 |
| CS521158PAB-E | — | — | — | 2026-01-01 | 5 | 1 |
| CS521158PAB-E | — | — | — | 2026-03-01 | 48 | 2 |
| CS521158PAB-E | — | — | — | 2026-05-01 | 9 | 1 |
| CS521158PAB-F | — | — | — | 2026-02-01 | 2 | 1 |
| CS521158PAB-F | — | — | — | 2026-03-01 | 3 | 1 |
| CS521158PAB-F | — | — | — | 2026-05-01 | 5 | 1 |
| CS521158PAB-G | — | — | — | 2026-03-01 | 3 | 1 |
| CS521158PAB-G | — | — | — | 2026-05-01 | 7 | 2 |
| CS521158PAB-H | — | — | — | 2026-01-01 | 5 | 1 |
| CS521158PAB-J | — | — | — | 2026-05-01 | 2 | 1 |
| CS524156-B | — | — | — | 2026-05-01 | 1 | 1 |
| D0699-004-09 | — | — | — | 2026-02-01 | 1 | 1 |
| DF-099042-052 | — | — | — | 2026-03-01 | 1 | 1 |
| DF-524655-56-SMOKY | — | — | — | 2025-12-01 | 1 | 1 |
| DF-524655-56-SMOKY | — | — | — | 2026-01-01 | 1 | 1 |
| DF-524655-56-SMOKY | — | — | — | 2026-02-01 | 2 | 2 |
| DF-524655-56-SMOKY | — | — | — | 2026-03-01 | 2 | 1 |
| FC-062 | — | — | — | 2026-03-01 | 1 | 1 |
| FC-WB | — | — | — | 2026-02-01 | 1 | 1 |
| FC-WGL | — | — | — | 2026-03-01 | 1 | 1 |
| G10 | — | — | — | 2026-05-01 | 6 | 1 |
| G10 | — | — | — | 2026-06-01 | 1 | 1 |
| G10B | — | — | — | 2026-05-01 | 2 | 1 |
| G11116-00150-000 | — | — | — | 2026-05-01 | 1 | 1 |
| G11C | — | — | — | 2026-06-01 | 1 | 1 |
| G1200 | — | — | — | 2026-01-01 | 2 | 1 |
| G1200 | — | — | — | 2026-04-01 | 3 | 2 |
| G1201 | — | — | — | 2026-05-01 | 1 | 1 |
| G1204 | — | — | — | 2026-01-01 | 1 | 1 |
| G1206 | — | — | — | 2026-01-01 | 1 | 1 |
| G1206 | — | — | — | 2026-04-01 | 1 | 1 |
| G1208 | — | — | — | 2026-01-01 | 4 | 2 |
| G1208 | — | — | — | 2026-05-01 | 2 | 1 |
| G12116-00075-000 | — | — | — | 2026-05-01 | 1 | 1 |
| G12116-00100-000 | — | — | — | 2026-04-01 | 1 | 1 |
| G12116-00100-000 | — | — | — | 2026-05-01 | 3 | 1 |
| G1227 | — | — | — | 2026-06-01 | 1 | 1 |
| G1228 | — | — | — | 2026-06-01 | 1 | 1 |
| G1248 | — | — | — | 2026-01-01 | 1 | 1 |
| G1248 | — | — | — | 2026-03-01 | 3 | 1 |
| G1248 | — | — | — | 2026-05-01 | 3 | 1 |
| G1249C | — | — | — | 2026-04-01 | 1 | 1 |
| G1252 | — | — | — | 2026-03-01 | 1 | 1 |
| G13101-00220-24G | — | — | — | 2026-01-01 | 1 | 1 |
| G13101-00395-02G | — | — | — | 2026-03-01 | 1 | 1 |
| G13116-00100-000 | — | — | — | 2026-05-01 | 3 | 1 |
| G13116-00100-000-1 | — | — | — | 2026-06-01 | 3 | 1 |
| G17906-00130-001 | — | — | — | 2026-03-01 | 1 | 1 |
| G305031 | — | — | — | 2026-04-01 | 1 | 1 |
| G309282 | — | — | — | 2026-01-01 | 1 | 1 |
| G309282 | — | — | — | 2026-03-01 | 1 | 1 |
| G3095AMB6 | — | — | — | 2026-01-01 | 1 | 1 |
| G3095AQU6 | — | — | — | 2026-01-01 | 1 | 1 |
| G3095CLR8 | — | — | — | 2026-06-01 | 2 | 1 |
| G3095SAP6 | — | — | — | 2026-01-01 | 1 | 1 |
| G315410BPN | — | — | — | 2026-02-01 | 1 | 1 |
| G508531-5 | — | — | — | 2026-02-01 | 1 | 1 |
| G508531-5 | — | — | — | 2026-03-01 | 4 | 2 |
| G508531-5 | — | — | — | 2026-04-01 | 2 | 1 |
| G509751-FROST-IN | — | — | — | 2025-12-01 | 2 | 1 |
| G509752-CLEAR-OUT | — | — | — | 2026-02-01 | 1 | 1 |
| G512112 | — | — | — | 2026-04-01 | 1 | 1 |
| G512511-ALABASTER | — | — | — | 2025-12-01 | 6 | 1 |
| G512821-STD | — | — | — | 2026-04-01 | 3 | 1 |
| G513131 | — | — | — | 2026-05-01 | 2 | 1 |
| G513311PN | — | — | — | 2025-12-01 | 1 | 1 |
| G513961-SET | — | — | — | 2026-02-01 | 1 | 1 |
| G5187GREEN | — | — | — | 2026-02-01 | 1 | 1 |
| G5187GREEN | — | — | — | 2026-04-01 | 1 | 1 |
| G5187PEACH | — | — | — | 2026-05-01 | 2 | 1 |
| G5187SMOKY | — | — | — | 2026-04-01 | 2 | 2 |
| G5187SMOKY | — | — | — | 2026-05-01 | 1 | 1 |
| G5198-NAVY | — | — | — | 2026-03-01 | 2 | 1 |
| G520656-61 | — | — | — | 2026-01-01 | 1 | 1 |
| G520656-61 | — | — | — | 2026-02-01 | 1 | 1 |
| G520661-B | — | — | — | 2026-01-01 | 1 | 1 |
| G520921TRB | — | — | — | 2026-01-01 | 1 | 1 |
| G521332 | — | — | — | 2026-05-01 | 10 | 1 |
| G528 | — | — | — | 2026-04-01 | 2 | 2 |
| G528 | — | — | — | 2026-05-01 | 1 | 1 |
| GL512972 | — | — | — | 2026-05-01 | 1 | 1 |
| GL521524 | — | — | — | 2026-02-01 | 3 | 1 |
| GL521524 | — | — | — | 2026-04-01 | 2 | 1 |
| GL521524 | — | — | — | 2026-05-01 | 2 | 1 |
| GL521545-55 | — | — | — | 2026-03-01 | 1 | 1 |
| GL5232-STD | — | — | — | 2026-04-01 | 3 | 2 |
| GL5246-AMBER | — | — | — | 2025-12-01 | 2 | 1 |
| GL5246-AMBER | — | — | — | 2026-02-01 | 1 | 1 |
| GL5246-AMBER | — | — | — | 2026-03-01 | 4 | 2 |
| GL5246-AMBER | — | — | — | 2026-04-01 | 5 | 2 |
| GL5246-SMOKY | — | — | — | 2026-01-01 | 5 | 3 |
| GL5246-SMOKY | — | — | — | 2026-02-01 | 3 | 2 |
| GL5246-SMOKY | — | — | — | 2026-04-01 | 5 | 3 |
| GL5246-SMOKY | — | — | — | 2026-05-01 | 3 | 1 |
| GL9000 | — | — | — | 2026-02-01 | 1 | 1 |
| GL9001 | — | — | — | 2026-02-01 | 1 | 1 |
| GL9001 | — | — | — | 2026-05-01 | 1 | 1 |
| GL9001BB | — | — | — | 2026-04-01 | 1 | 1 |
| GL9002 | — | — | — | 2026-02-01 | 2 | 1 |
| GL9002 | — | — | — | 2026-04-01 | 1 | 1 |
| GL9002 | — | — | — | 2026-06-01 | 1 | 1 |
| GL9403MB | — | — | — | 2026-03-01 | 3 | 1 |
| GL9412MB | — | — | — | 2026-02-01 | 4 | 2 |
| GL9412MB | — | — | — | 2026-05-01 | 1 | 1 |
| GL9413MB | — | — | — | 2026-01-01 | 2 | 2 |
| H519275WB | — | — | — | 2026-03-01 | 1 | 1 |
| KMFS-WB | — | — | — | 2026-05-01 | 1 | 1 |
| KMFS-WB | — | — | — | 2026-06-01 | 1 | 1 |
| LED-5136-STD | — | — | — | 2026-01-01 | 2 | 1 |
| LED-TA20WD24 | — | — | — | 2026-02-01 | 1 | 1 |
| LED-TA20WD24 | — | — | — | 2026-03-01 | 1 | 1 |
| LED-TA20WD24 | — | — | — | 2026-06-01 | 2 | 2 |
| LED-TA96WD24 | — | — | — | 2026-01-01 | 2 | 2 |
| LS-519922 | — | — | — | 2026-01-01 | 1 | 1 |
| LS-519922 | — | — | — | 2026-03-01 | 3 | 1 |
| LS-519923 | — | — | — | 2026-01-01 | 1 | 1 |
| LS522355-BOTTOM | — | — | — | 2025-12-01 | 7 | 1 |
| LS522355-BOTTOM | — | — | — | 2026-02-01 | 17 | 1 |
| LS522355-BOTTOM | — | — | — | 2026-03-01 | 21 | 2 |
| M0452-044 | — | — | — | 2026-04-01 | 1 | 1 |
| MA-2024KALCOFINISHCHIPRING | — | — | — | 2026-02-01 | 1 | 1 |
| MA-2024KALCOFINISHCHIPRING | — | — | — | 2026-04-01 | 2 | 2 |
| MA-2026ALLEGRIFINISHCHIPRING | — | — | — | 2026-02-01 | 1 | 1 |
| MA-2026ALLEGRIFINISHCHIPRING | — | — | — | 2026-03-01 | 22 | 7 |
| MA-2026ALLEGRIFINISHCHIPRING | — | — | — | 2026-04-01 | 12 | 1 |
| MA-2026KALCOFINISHCHIPRING | — | — | — | 2026-02-01 | 1 | 1 |
| MA-2026KALCOFINISHCHIPRING | — | — | — | 2026-03-01 | 23 | 8 |
| MA-A26MFS-RING | — | — | — | 2026-04-01 | 3 | 3 |
| MA-A26MFS-RING | — | — | — | 2026-05-01 | 6 | 5 |
| MA-A26MFS-RING | — | — | — | 2026-06-01 | 1 | 1 |
| MA-AL0121CAT | — | — | — | 2026-05-01 | 16 | 1 |
| MA-AL0123CAT | — | — | — | 2026-01-01 | 22 | 2 |
| MA-AL0123CAT | — | — | — | 2026-02-01 | 24 | 1 |
| MA-AL0123CAT | — | — | — | 2026-03-01 | 20 | 2 |
| MA-AL0123CAT | — | — | — | 2026-04-01 | 5 | 3 |
| MA-AL0123CAT | — | — | — | 2026-05-01 | 2 | 2 |
| MA-AL0125SUP | — | — | — | 2026-01-01 | 36 | 2 |
| MA-AL0125SUP | — | — | — | 2026-02-01 | 28 | 2 |
| MA-AL0125SUP | — | — | — | 2026-03-01 | 30 | 3 |
| MA-AL0125SUP | — | — | — | 2026-04-01 | 1 | 1 |
| MA-AL0125SUP | — | — | — | 2026-05-01 | 69 | 7 |
| MA-AL0625SUP | — | — | — | 2026-01-01 | 36 | 2 |
| MA-AL0625SUP | — | — | — | 2026-02-01 | 28 | 2 |
| MA-AL0625SUP | — | — | — | 2026-03-01 | 24 | 2 |
| MA-AL0625SUP | — | — | — | 2026-04-01 | 1 | 1 |
| MA-AL0625SUP | — | — | — | 2026-05-01 | 69 | 7 |
| MA-ALBAG24 | — | — | — | 2026-02-01 | 50 | 1 |
| MA-ALBINDER24 | — | — | — | 2026-01-01 | 6 | 1 |
| MA-ALBINDER24 | — | — | — | 2026-03-01 | 6 | 1 |
| MA-ALBINDER24 | — | — | — | 2026-04-01 | 7 | 2 |
| MA-ALGALLERYACRYLICSIGN | — | — | — | 2026-03-01 | 1 | 1 |
| MA-ALLEGRIHANDSAN | — | — | — | 2026-06-01 | 10 | 1 |
| MA-K26MFS-RING | — | — | — | 2026-04-01 | 2 | 2 |
| MA-K26MFS-RING | — | — | — | 2026-05-01 | 6 | 5 |
| MA-K26MFS-RING | — | — | — | 2026-06-01 | 1 | 1 |
| MA-KA-26PR-FL-A | — | — | — | 2026-03-01 | 195 | 21 |
| MA-KA-26PR-FL-B | — | — | — | 2026-03-01 | 201 | 22 |
| MA-KA-26PR-PST-A | — | — | — | 2026-03-01 | 25 | 18 |
| MA-KA-26PR-PST-B | — | — | — | 2026-03-01 | 22 | 17 |
| MA-KA0123CAT | — | — | — | 2026-01-01 | 22 | 2 |
| MA-KA0123CAT | — | — | — | 2026-02-01 | 37 | 3 |
| MA-KA0123CAT | — | — | — | 2026-03-01 | 81 | 7 |
| MA-KA0123CAT | — | — | — | 2026-04-01 | 2 | 2 |
| MA-KA0123CAT | — | — | — | 2026-05-01 | 35 | 6 |
| MA-KA0125SUP | — | — | — | 2026-01-01 | 56 | 3 |
| MA-KA0125SUP | — | — | — | 2026-02-01 | 28 | 2 |
| MA-KA0125SUP | — | — | — | 2026-03-01 | 12 | 1 |
| MA-KA0125SUP | — | — | — | 2026-04-01 | 1 | 1 |
| MA-KA0125SUP | — | — | — | 2026-05-01 | 67 | 5 |
| MA-KA0126SUP | — | — | — | 2026-01-01 | 1,558 | 38 |
| MA-KA0126SUP | — | — | — | 2026-02-01 | 164 | 12 |
| MA-KA0126SUP | — | — | — | 2026-03-01 | 197 | 10 |
| MA-KA0126SUP | — | — | — | 2026-04-01 | 52 | 3 |
| MA-KA0126SUP | — | — | — | 2026-05-01 | 58 | 4 |
| MA-KA0625SUP | — | — | — | 2026-01-01 | 36 | 2 |
| MA-KA0625SUP | — | — | — | 2026-02-01 | 28 | 2 |
| MA-KA0625SUP | — | — | — | 2026-03-01 | 12 | 1 |
| MA-KA0625SUP | — | — | — | 2026-04-01 | 1 | 1 |
| MA-KA0625SUP | — | — | — | 2026-05-01 | 83 | 7 |
| MA-KA0925SUP | — | — | — | 2026-03-01 | 8 | 1 |
| MA-KA0925SUP | — | — | — | 2026-04-01 | 1 | 1 |
| MA-KA0925SUP | — | — | — | 2026-05-01 | 109 | 8 |
| MA-KABAG24 | — | — | — | 2026-02-01 | 50 | 1 |
| MA-KABIND24 | — | — | — | 2026-01-01 | 6 | 1 |
| MA-KABIND24 | — | — | — | 2026-03-01 | 6 | 1 |
| MA-KABIND24 | — | — | — | 2026-04-01 | 7 | 2 |
| MA-KAGALLERYACRYLICSIGN | — | — | — | 2026-03-01 | 1 | 1 |
| MA-KALCOHANDSAN | — | — | — | 2026-06-01 | 10 | 1 |
| MA-ME0125CAT | — | — | — | 2026-01-01 | 6 | 1 |
| MODD-020272-063 | — | — | — | 2026-02-01 | 1 | 1 |
| MODD-026222-038 | — | — | — | 2026-03-01 | 2 | 1 |
| MODD-035556-60IN | — | — | — | 2026-01-01 | 12 | 1 |
| MODD-035556-80IN | — | — | — | 2026-01-01 | 1 | 1 |
| MODD-035833-038-FR001 | — | — | — | 2026-05-01 | 4 | 1 |
| MODD-039557-062-42IN | — | — | — | 2026-01-01 | 1 | 1 |
| MODD-039561-062-78IN | — | — | — | 2026-01-01 | 1 | 1 |
| MODD-041951-062-6LT | — | — | — | 2026-04-01 | 1 | 1 |
| MODD-042921-065-FR001 | — | — | — | 2026-05-01 | 2 | 1 |
| MODD-042955-SL | — | — | — | 2026-02-01 | 12 | 1 |
| MODD-043621-044-GREEN | — | — | — | 2026-03-01 | 2 | 1 |
| MODD-043671-044-16IN | — | — | — | 2026-05-01 | 1 | 1 |
| MODD-046221-073-14IN | — | — | — | 2026-04-01 | 2 | 1 |
| MODD-046221-073-16IN | — | — | — | 2026-04-01 | 4 | 1 |
| MODD-046261-NG | — | — | — | 2025-12-01 | 1 | 1 |
| MODD-047151-038 | — | — | — | 2026-03-01 | 1 | 1 |
| MODD-047161-038 | — | — | — | 2026-03-01 | 1 | 1 |
| MODD-099022-063-39IN | — | — | — | 2026-05-01 | 15 | 1 |
| MODD-099022-063-62IN | — | — | — | 2026-05-01 | 5 | 1 |
| MODD-10FT-BRASS-ABSTRACT | — | — | — | 2026-03-01 | 1 | 1 |
| MODD-11193-038-FR001 | — | — | — | 2026-01-01 | 1 | 1 |
| MODD-11710-038-15IN | — | — | — | 2026-05-01 | 2 | 1 |
| MODD-11778-038-FR001 | — | — | — | 2026-05-01 | 2 | 1 |
| MODD-11804-010-OVAL-CANNOPY | — | — | — | 2026-04-01 | 4 | 1 |
| MODD-127IN-CYL-GLSS | — | — | — | 2026-03-01 | 1 | 1 |
| MODD-12FT-BRASS-PEND | — | — | — | 2026-03-01 | 1 | 1 |
| MODD-12IN-GLD-BRONZ-WS | — | — | — | 2026-01-01 | 1 | 1 |
| MODD-16IN-GLSS-SLAB-WS | — | — | — | 2026-01-01 | 4 | 1 |
| MODD-18IN-TUBE-PEND | — | — | — | 2026-01-01 | 1 | 1 |
| MODD-22IN-DB-WS | — | — | — | 2026-01-01 | 10 | 1 |
| MODD-22LT-75INBRNZ-CHAND | — | — | — | 2026-03-01 | 1 | 1 |
| MODD-24D-SMK-GLASS-PEND | — | — | — | 2026-01-01 | 1 | 1 |
| MODD-24IN-WALLSCONCE | — | — | — | 2025-12-01 | 39 | 1 |
| MODD-3.5D-ALABGLASS | — | — | — | 2026-03-01 | 36 | 1 |
| MODD-32LT-53INBRNZ-CHAND | — | — | — | 2026-03-01 | 1 | 1 |
| MODD-34IN-CANOPY | — | — | — | 2026-02-01 | 1 | 1 |
| MODD-36IN-DB-TUBE-PEND | — | — | — | 2026-01-01 | 5 | 1 |
| MODD-36IN-TUBE-PEND | — | — | — | 2026-01-01 | 1 | 1 |
| MODD-3FT-COLUMN-WS | — | — | — | 2026-05-01 | 12 | 1 |
| MODD-3TIER-CONSTELLATION-STEM | — | — | — | 2026-01-01 | 4 | 2 |
| MODD-45X82-FUJIFOYER | — | — | — | 2026-02-01 | 1 | 1 |
| MODD-48D-SMK-GLASS-PEND | — | — | — | 2026-01-01 | 1 | 1 |
| MODD-48IN-BRASS-CHAND | — | — | — | 2026-03-01 | 1 | 1 |
| MODD-4TIER-10IN-STEM | — | — | — | 2026-01-01 | 1 | 1 |
| MODD-519275-BRNZ | — | — | — | 2026-02-01 | 1 | 1 |
| MODD-51IN-GLDCRYSTAL-CHA | — | — | — | 2026-03-01 | 2 | 1 |
| MODD-5FT-WALL-TORCH-L | — | — | — | 2026-03-01 | 2 | 1 |
| MODD-5FT-WALL-TORCH-R | — | — | — | 2026-03-01 | 2 | 1 |
| MODD-60IN-SINGLETIER-PEND | — | — | — | 2025-12-01 | 3 | 1 |
| MODD-60IN-WS | — | — | — | 2026-01-01 | 2 | 1 |
| MODD-72IN-LINA-ESTERNO-WS | — | — | — | 2025-12-01 | 2 | 1 |
| MODD-72IN-WS | — | — | — | 2026-01-01 | 2 | 1 |
| MODD-82IN-SLVR-DUAL-WS | — | — | — | 2026-05-01 | 1 | 1 |
| MODD-8FT-COLUMN-WS | — | — | — | 2026-05-01 | 8 | 1 |
| MODD-AB-5IN-PEND | — | — | — | 2026-03-01 | 2 | 1 |
| MODD-BAR-LIGHT | — | — | — | 2026-01-01 | 20 | 1 |
| MODD-BB-72IN-WS | — | — | — | 2026-01-01 | 3 | 1 |
| MODD-CH519455WB-13FT | — | — | — | 2026-05-01 | 1 | 1 |
| MODD-CH519455WB-37FT | — | — | — | 2026-05-01 | 1 | 1 |
| MODD-DF-8-GLASS-DROP | — | — | — | 2026-02-01 | 26 | 1 |
| MODD-DL-10 | — | — | — | 2026-04-01 | 3 | 1 |
| MODD-DL-13 | — | — | — | 2026-04-01 | 4 | 1 |
| MODD-DL-14 | — | — | — | 2026-04-01 | 15 | 1 |
| MODD-DL-2 | — | — | — | 2026-04-01 | 7 | 1 |
| MODD-DL-4 | — | — | — | 2026-04-01 | 22 | 1 |
| MODD-DL-5A | — | — | — | 2026-04-01 | 9 | 1 |
| MODD-DL-5B | — | — | — | 2026-04-01 | 8 | 1 |
| MODD-DL-7 | — | — | — | 2026-04-01 | 19 | 1 |
| MODD-DL-8 | — | — | — | 2026-04-01 | 2 | 1 |
| MODD-DL-9A | — | — | — | 2026-04-01 | 4 | 1 |
| MODD-DL-9B | — | — | — | 2026-04-01 | 2 | 1 |
| MODD-DR-404-2LT | — | — | — | 2026-04-01 | 5 | 1 |
| MODD-DROP-WB-28INX156OAH | — | — | — | 2026-06-01 | 2 | 1 |
| MODD-DROP-WB-36IN | — | — | — | 2026-01-01 | 1 | 1 |
| MODD-FLINTCABLE-13FT | — | — | — | 2026-05-01 | 1 | 1 |
| MODD-FLINTCABLE-37FT | — | — | — | 2026-05-01 | 1 | 1 |
| MODD-GL-BBGLASS-MD | — | — | — | 2026-04-01 | 1 | 1 |
| MODD-GL-BBGLASS-MD-72IN-BLK | — | — | — | 2026-01-01 | 1 | 1 |
| MODD-GLOBE-CUSTOM | — | — | — | 2025-12-01 | 7 | 1 |
| MODD-GLOBE-MULTIDROP | — | — | — | 2026-04-01 | 1 | 1 |
| MODD-MB-GLSS-DROP-10FT-FIXTURE | — | — | — | 2026-04-01 | 1 | 1 |
| MODD-MULTI-25IN-CHAND | — | — | — | 2026-03-01 | 1 | 1 |
| MODD-SC-10 | — | — | — | 2026-04-01 | 2 | 1 |
| MODD-SC-2 | — | — | — | 2026-04-01 | 19 | 1 |
| MODD-SC-3 | — | — | — | 2026-04-01 | 10 | 1 |
| MODD-SC-4 | — | — | — | 2026-04-01 | 11 | 1 |
| MODD-SC-6 | — | — | — | 2026-04-01 | 2 | 1 |
| MODD-SC-9 | — | — | — | 2026-04-01 | 4 | 1 |
| MODD-STEEL-ARC-1 | — | — | — | 2026-03-01 | 1 | 1 |
| MODD-STEEL-ARC-2 | — | — | — | 2026-03-01 | 2 | 1 |
| MODD-SWIVEL-LAMP | — | — | — | 2026-01-01 | 10 | 1 |
| MODG-12X6-TUBE-INSTALL | — | — | — | 2026-01-01 | 1 | 1 |
| MODG-18LT-52IN-CHAND | — | — | — | 2026-03-01 | 1 | 1 |
| MODG-40X10-GLASS-INSTALL | — | — | — | 2026-01-01 | 1 | 1 |
| MODG-60IN-ARCHED-ARM | — | — | — | 2026-03-01 | 1 | 1 |
| MODH-3163TO | — | — | — | 2026-05-01 | 1 | 1 |
| MODH-515145OL-17IN | — | — | — | 2026-05-01 | 1 | 1 |
| MODH-519273WB-RW20FT | — | — | — | 2026-01-01 | 1 | 1 |
| MODP-046773-070-FR001-5TIER | — | — | — | 2026-02-01 | 1 | 1 |
| MODP-30IN-LASERCUT-LANTERN | — | — | — | 2026-04-01 | 6 | 1 |
| MODP-36IN-JUTE-PEND | — | — | — | 2026-01-01 | 1 | 1 |
| MODP-36IN-STEEL CANOPY-MB | — | — | — | 2026-04-01 | 3 | 1 |
| MODP-36IN-STEEL-CANOPY-WB | — | — | — | 2026-04-01 | 3 | 1 |
| MODP-40IN-6LT-CHAND | — | — | — | 2026-05-01 | 2 | 1 |
| MODP-48IN-LASERCUT-LANTERN | — | — | — | 2026-04-01 | 2 | 1 |
| MODP-501552CP-48IN | — | — | — | 2026-01-01 | 4 | 1 |
| MODP-72IN-LASERCUT-CHAND | — | — | — | 2026-04-01 | 4 | 1 |
| MODP-96IN-LASERCUT-CHAND | — | — | — | 2026-04-01 | 6 | 1 |
| MODP-OUTDOOR-LAMP-3000K | — | — | — | 2026-01-01 | 4 | 1 |
| MODW-036355-CH-5000K | — | — | — | 2026-01-01 | 5 | 1 |
| MODW-040655-OVALSHAPED | — | — | — | 2026-05-01 | 6 | 1 |
| MODW-12.6IN-META-PENDANT | — | — | — | 2026-03-01 | 5 | 1 |
| MODW-12IN-TBL-LAMP | — | — | — | 2026-04-01 | 17 | 1 |
| MODW-D18IN-PENDANT | — | — | — | 2026-05-01 | 66 | 1 |
| MODW-DL-11 | — | — | — | 2026-04-01 | 4 | 1 |
| MODW-DL-12 | — | — | — | 2026-04-01 | 4 | 1 |
| MODW-DL-3 | — | — | — | 2026-04-01 | 4 | 1 |
| MODW-DL-6 | — | — | — | 2026-04-01 | 19 | 1 |
| MODW-ESTRELLA-60IN-X-16IN-CUST | — | — | — | 2026-05-01 | 3 | 1 |
| MODW-SC-1 | — | — | — | 2026-04-01 | 9 | 1 |
| MODW-SC-5 | — | — | — | 2026-04-01 | 17 | 1 |
| MODW-SC-7 | — | — | — | 2026-04-01 | 18 | 1 |
| MODW-SC-8 | — | — | — | 2026-04-01 | 11 | 1 |
| MSW-NOTEBOOK-USA | — | — | — | 2026-06-01 | 30 | 1 |
| P15A | — | — | — | 2026-05-01 | 1 | 1 |
| P35-037255-010 | — | — | — | 2026-05-01 | 1 | 1 |
| P35-315950-51-52NRB | — | — | — | 2026-03-01 | 2 | 2 |
| P35-315950-51-52NRB | — | — | — | 2026-06-01 | 1 | 1 |
| P35-409352-53-BM | — | — | — | 2026-05-01 | 1 | 1 |
| P35-511855-56-57-58-BCG | — | — | — | 2026-03-01 | 1 | 1 |
| P35-515045OL | — | — | — | 2026-05-01 | 1 | 1 |
| P35-515145-55-56-OL | — | — | — | 2026-03-01 | 1 | 1 |
| P35-519211-73-75-WB | — | — | — | 2025-12-01 | 1 | 1 |
| P35-519211-73-75-WB | — | — | — | 2026-01-01 | 1 | 1 |
| P35-519211-73-75-WB | — | — | — | 2026-02-01 | 1 | 1 |
| P35-519211-73-75-WB | — | — | — | 2026-03-01 | 1 | 1 |
| P35-519211-73-75-WB | — | — | — | 2026-04-01 | 2 | 1 |
| P35-519211-73-75-WB | — | — | — | 2026-05-01 | 1 | 1 |
| P35-519221WB | — | — | — | 2026-02-01 | 1 | 1 |
| P35-520361BVB | — | — | — | 2026-03-01 | 1 | 1 |
| P35-523670OL | — | — | — | 2026-06-01 | 1 | 1 |
| P35-524655-56-BN | — | — | — | 2026-01-01 | 1 | 1 |
| P35ABPD | — | — | — | 2026-02-01 | 1 | 1 |
| P35DB-TS | — | — | — | 2026-04-01 | 2 | 1 |
| P35HPC | — | — | — | 2026-05-01 | 1 | 1 |
| P35HS | — | — | — | 2026-01-01 | 1 | 1 |
| P41-509151-52-53-60 | — | — | — | 2026-04-01 | 1 | 1 |
| P41-520561 | — | — | — | 2026-02-01 | 1 | 1 |
| P41-520561 | — | — | — | 2026-05-01 | 3 | 1 |
| P41-D22H110MM-WB | — | — | — | 2026-01-01 | 3 | 3 |
| P41-D22H110MM-WB | — | — | — | 2026-02-01 | 2 | 2 |
| P41BBPD | — | — | — | 2026-04-01 | 12 | 1 |
| P41BFG | — | — | — | 2026-01-01 | 1 | 1 |
| P41BJ | — | — | — | 2025-12-01 | 2 | 1 |
| P42-523661OL-ARM | — | — | — | 2026-03-01 | 2 | 1 |
| P45-519621STB | — | — | — | 2026-02-01 | 1 | 1 |
| P46-521156PAB-RING | — | — | — | 2026-03-01 | 1 | 1 |
| P49-6609 | — | — | — | 2026-02-01 | 1 | 1 |
| P50-506840FG | — | — | — | 2026-01-01 | 1 | 1 |
| P50-511675CH | — | — | — | 2026-04-01 | 1 | 1 |
| P50-519671STB | — | — | — | 2026-05-01 | 1 | 1 |
| P50-5246PWB | — | — | — | 2026-03-01 | 8 | 1 |
| P50-5246PWB | — | — | — | 2026-04-01 | 6 | 1 |
| P50-525322 | — | — | — | 2026-01-01 | 1 | 1 |
| P52-515050OL | — | — | — | 2026-01-01 | 1 | 1 |
| P52-515050OL | — | — | — | 2026-04-01 | 1 | 1 |
| P52-525361MG | — | — | — | 2026-03-01 | 2 | 1 |
| P53-508840-L12-CSL | — | — | — | 2026-05-01 | 1 | 1 |
| P53-508840-L6-CSL | — | — | — | 2026-05-01 | 5 | 1 |
| P53-524661BN | — | — | — | 2026-04-01 | 1 | 1 |
| P53-5246PWB | — | — | — | 2026-03-01 | 3 | 1 |
| P53-5246PWB | — | — | — | 2026-04-01 | 2 | 1 |
| P53L12-1/2-3/8-MB | — | — | — | 2026-02-01 | 1 | 1 |
| P53L12-1/2-3/8-MB | — | — | — | 2026-05-01 | 1 | 1 |
| P53L12-1/2-3/8-MB | — | — | — | 2026-06-01 | 2 | 1 |
| P53L12-1/2-3/8-MGW | — | — | — | 2026-03-01 | 2 | 1 |
| P53L12-1/2-3/8-OL | — | — | — | 2026-01-01 | 1 | 1 |
| P53L12-1/2-3/8-OL | — | — | — | 2026-06-01 | 2 | 1 |
| P53L12-12.212-PN | — | — | — | 2026-02-01 | 1 | 1 |
| P53L12-12.212-WB | — | — | — | 2026-02-01 | 3 | 1 |
| P53L12-1310-010 | — | — | — | 2026-05-01 | 3 | 1 |
| P53L12-1310-NRB | — | — | — | 2026-01-01 | 4 | 1 |
| P53L12-1310-NRB | — | — | — | 2026-02-01 | 6 | 1 |
| P53L12-1310-NRB | — | — | — | 2026-06-01 | 18 | 1 |
| P53L12-1310-WB | — | — | — | 2026-02-01 | 6 | 1 |
| P53L12-1310-WB | — | — | — | 2026-04-01 | 2 | 1 |
| P53L12-15.5-BN | — | — | — | 2026-02-01 | 2 | 1 |
| P53L12-15.5-BN | — | — | — | 2026-03-01 | 1 | 1 |
| P53L12-15.5-PWB | — | — | — | 2026-02-01 | 3 | 1 |
| P53L12-15.8-2.0-AGG | — | — | — | 2026-05-01 | 1 | 1 |
| P53L12-1613-WB | — | — | — | 2026-01-01 | 8 | 1 |
| P53L12-1613-WB | — | — | — | 2026-02-01 | 1 | 1 |
| P53L12-1613-WB | — | — | — | 2026-05-01 | 2 | 1 |
| P53L12-1913-WB | — | — | — | 2026-01-01 | 1 | 1 |
| P53L12-5/8-1/2-MB | — | — | — | 2026-01-01 | 1 | 1 |
| P53L12-5/8-1/2-PAB | — | — | — | 2026-03-01 | 1 | 1 |
| P53L12-5/8-1/2-WGL | — | — | — | 2026-01-01 | 2 | 1 |
| P53L24-1/2-3/8-MB | — | — | — | 2026-02-01 | 1 | 1 |
| P53L24-1/2-3/8-MB | — | — | — | 2026-05-01 | 1 | 1 |
| P53L24-1/2-3/8-MB | — | — | — | 2026-06-01 | 2 | 1 |
| P53L24-12.212-PN | — | — | — | 2026-02-01 | 1 | 1 |
| P53L24-1310-MB | — | — | — | 2026-02-01 | 1 | 1 |
| P53L24-1310-MB | — | — | — | 2026-05-01 | 4 | 1 |
| P53L24-1310-NRB | — | — | — | 2026-02-01 | 18 | 1 |
| P53L24-1310-NRB | — | — | — | 2026-03-01 | 2 | 1 |
| P53L24-1310-WB | — | — | — | 2026-02-01 | 2 | 2 |
| P53L24-15.8-2.0-AGG | — | — | — | 2026-05-01 | 1 | 1 |
| P53L24-1613-WB | — | — | — | 2026-02-01 | 1 | 1 |
| P53L24-1613-WB | — | — | — | 2026-05-01 | 2 | 1 |
| P53L24-1913-WB | — | — | — | 2026-01-01 | 2 | 1 |
| P53L24-1913-WB | — | — | — | 2026-05-01 | 3 | 1 |
| P53L24-1913-WB | — | — | — | 2026-06-01 | 2 | 1 |
| P53L24-5/8-1/2-BZG | — | — | — | 2026-02-01 | 1 | 1 |
| P53L24-5/8-1/2-BZG | — | — | — | 2026-05-01 | 6 | 1 |
| P53L24-5/8-1/2-MB | — | — | — | 2026-01-01 | 2 | 1 |
| P53L24-5/8-1/2-PAB | — | — | — | 2026-02-01 | 3 | 1 |
| P53L24-5/8-1/2-WGL | — | — | — | 2026-01-01 | 1 | 1 |
| P53L6-1/2-3/8-MB | — | — | — | 2026-02-01 | 1 | 1 |
| P53L6-1/2-3/8-MB | — | — | — | 2026-05-01 | 1 | 1 |
| P53L6-1/2-3/8-OL | — | — | — | 2026-01-01 | 1 | 1 |
| P53L6-1/2-3/8-OL | — | — | — | 2026-03-01 | 1 | 1 |
| P53L6-1/2-3/8-OL | — | — | — | 2026-04-01 | 1 | 1 |
| P53L6-1/2-3/8-OL | — | — | — | 2026-06-01 | 1 | 1 |
| P53L6-12.212-PN | — | — | — | 2026-02-01 | 1 | 1 |
| P53L6-1310-NRB | — | — | — | 2026-04-01 | 1 | 1 |
| P53L6-15.5-BN | — | — | — | 2026-03-01 | 1 | 1 |
| P53L6-15.8-2.0-AGG | — | — | — | 2026-05-01 | 1 | 1 |
| P53L6-1613-WB | — | — | — | 2026-02-01 | 7 | 1 |
| P53L6-5/8-1/2-MB | — | — | — | 2026-01-01 | 1 | 1 |
| P53SW-1310-WVB | — | — | — | 2026-04-01 | 2 | 1 |
| P53SW-522461WGL | — | — | — | 2026-01-01 | 1 | 1 |
| P54-315922NRB | — | — | — | 2026-05-01 | 1 | 1 |
| P54DOL | — | — | — | 2026-01-01 | 2 | 1 |
| P55BNTS | — | — | — | 2026-04-01 | 2 | 1 |
| P90-9002 | — | — | — | 2026-02-01 | 1 | 1 |
| P90-9002 | — | — | — | 2026-05-01 | 6 | 1 |
| P90-9003 | — | — | — | 2026-05-01 | 3 | 1 |
| P9002G | — | — | — | 2026-01-01 | 2 | 1 |
| P9002G | — | — | — | 2026-05-01 | 7 | 2 |
| P9003G | — | — | — | 2026-01-01 | 4 | 1 |
| P9003G | — | — | — | 2026-05-01 | 1 | 1 |
| P92-311822SG | — | — | — | 2026-05-01 | 1 | 1 |
| P92-519221-73-75-WB | — | — | — | 2026-01-01 | 10 | 1 |
| P92-519221-73-75-WB | — | — | — | 2026-02-01 | 1 | 1 |
| P92-519221-73-75-WB | — | — | — | 2026-05-01 | 2 | 1 |
| P92-521524-45-55-PWB | — | — | — | 2026-03-01 | 1 | 1 |
| P93-511858BCG | — | — | — | 2026-04-01 | 5 | 1 |
| PA0298-180MMGLS | — | — | — | 2026-03-01 | 2 | 1 |
| PA0298-200MMGLS | — | — | — | 2026-03-01 | 2 | 1 |
| PA11630-31-018-ROD | — | — | — | 2026-01-01 | 1 | 1 |
| PA35-029852-038 | — | — | — | 2026-02-01 | 2 | 2 |
| PA35-030250-010 | — | — | — | 2026-06-01 | 1 | 1 |
| PA35-030254-55-010 | — | — | — | 2026-04-01 | 1 | 1 |
| PA35-030258-038 | — | — | — | 2026-02-01 | 1 | 1 |
| PA35-030258-038 | — | — | — | 2026-03-01 | 1 | 1 |
| PA35-035564-010 | — | — | — | 2026-04-01 | 1 | 1 |
| PA35-0376-STD-038 | — | — | — | 2026-01-01 | 1 | 1 |
| PA35-037951-010 | — | — | — | 2026-01-01 | 1 | 1 |
| PA35-039871-062 | — | — | — | 2025-12-01 | 1 | 1 |
| PA35-043670-71-72-GLMULTI | — | — | — | 2026-01-01 | 1 | 1 |
| PA35-11771-72-74-75-76-010 | — | — | — | 2026-03-01 | 1 | 1 |
| PA35CA-039 | — | — | — | 2026-05-01 | 1 | 1 |
| PA42-037621-ARM | — | — | — | 2026-03-01 | 1 | 1 |
| PA42-037656-ARM | — | — | — | 2026-03-01 | 3 | 2 |
| PA42-037657-ARM | — | — | — | 2025-12-01 | 5 | 1 |
| PA42-040523-55-61 | — | — | — | 2026-05-01 | 1 | 1 |
| PA42-042956-062-FR1EM | — | — | — | 2026-03-01 | 1 | 1 |
| PA42-043670-ARM-PORCELAIN | — | — | — | 2025-12-01 | 1 | 1 |
| PA42-043670-ARM-PORCELAIN | — | — | — | 2026-01-01 | 1 | 1 |
| PA42-043670-ARM-PORCELAIN | — | — | — | 2026-02-01 | 3 | 2 |
| PA42-043670-ARM-PORCELAIN | — | — | — | 2026-03-01 | 1 | 1 |
| PA42-043670-ARM-PORCELAIN | — | — | — | 2026-04-01 | 1 | 1 |
| PA42-043670-WHT | — | — | — | 2026-03-01 | 3 | 2 |
| PA42-043670-WHT | — | — | — | 2026-04-01 | 2 | 1 |
| PA42-043670-WHT | — | — | — | 2026-06-01 | 2 | 1 |
| PA42-046255-073-ARM-A | — | — | — | 2026-02-01 | 1 | 1 |
| PA44-012171-E | — | — | — | 2026-01-01 | 1 | 1 |
| PA44AK | — | — | — | 2026-02-01 | 1 | 1 |
| PA44CC | — | — | — | 2026-05-01 | 2 | 1 |
| PA45-030250-58-010 | — | — | — | 2026-01-01 | 2 | 1 |
| PA45-030250-58-052 | — | — | — | 2025-12-01 | 2 | 1 |
| PA46-030210-038 | — | — | — | 2026-02-01 | 1 | 1 |
| PA46-037355-052 | — | — | — | 2026-04-01 | 1 | 1 |
| PA46-037657-038 | — | — | — | 2026-02-01 | 2 | 2 |
| PA49-0436-MOSS | — | — | — | 2026-01-01 | 1 | 1 |
| PA49AU-018 | — | — | — | 2026-01-01 | 2 | 1 |
| PA49AU-018 | — | — | — | 2026-04-01 | 12 | 1 |
| PA49BDA-010 | — | — | — | 2026-04-01 | 4 | 1 |
| PA49BDA-018 | — | — | — | 2026-05-01 | 4 | 1 |
| PA49BEA | — | — | — | 2026-04-01 | 4 | 1 |
| PA50AJ | — | — | — | 2026-02-01 | 1 | 1 |
| PA50APA-045 | — | — | — | 2025-12-01 | 1 | 1 |
| PA50APA-045 | — | — | — | 2026-03-01 | 1 | 1 |
| PA50APA-045 | — | — | — | 2026-05-01 | 1 | 1 |
| PA50AQ | — | — | — | 2025-12-01 | 1 | 1 |
| PA51ACM | — | — | — | 2026-02-01 | 1 | 1 |
| PA51ACM | — | — | — | 2026-04-01 | 6 | 1 |
| PA51ACM | — | — | — | 2026-05-01 | 4 | 2 |
| PA51AEO | — | — | — | 2026-01-01 | 1 | 1 |
| PA51AFL | — | — | — | 2025-12-01 | 4 | 1 |
| PA51AFLA | — | — | — | 2025-12-01 | 4 | 1 |
| PA51AFLD | — | — | — | 2025-12-01 | 5 | 1 |
| PA51AFLF | — | — | — | 2025-12-01 | 2 | 1 |
| PA51AFLH | — | — | — | 2025-12-01 | 1 | 1 |
| PA51AM | — | — | — | 2026-03-01 | 3 | 1 |
| PA52-037255-010 | — | — | — | 2026-03-01 | 1 | 1 |
| PA52-039871-72 | — | — | — | 2026-05-01 | 2 | 1 |
| PA53-037657-038-BOTTOM | — | — | — | 2026-01-01 | 1 | 1 |
| PA53-037657-038-BOTTOM | — | — | — | 2026-02-01 | 3 | 3 |
| PA53-037657-038-BOTTOM | — | — | — | 2026-03-01 | 1 | 1 |
| PA53AO | — | — | — | 2026-04-01 | 4 | 1 |
| PA53L12-15.515-038 | — | — | — | 2025-12-01 | 5 | 2 |
| PA53L12-15.515-038 | — | — | — | 2026-01-01 | 4 | 2 |
| PA53L12-15.515-038 | — | — | — | 2026-02-01 | 2 | 1 |
| PA53L12-15.515-038 | — | — | — | 2026-03-01 | 1 | 1 |
| PA53L12-15.515-038 | — | — | — | 2026-04-01 | 5 | 3 |
| PA53L12-15.515-038 | — | — | — | 2026-05-01 | 1 | 1 |
| PA53L12-15.515-038 | — | — | — | 2026-06-01 | 2 | 1 |
| PA53L12-1613-014 | — | — | — | 2026-02-01 | 2 | 1 |
| PA53L12-1913-014 | — | — | — | 2026-04-01 | 2 | 1 |
| PA53L12-1913-046 | — | — | — | 2026-04-01 | 1 | 1 |
| PA53L12-1913-051 | — | — | — | 2026-04-01 | 1 | 1 |
| PA53L24-15.515-038 | — | — | — | 2025-12-01 | 1 | 1 |
| PA53L24-15.515-038 | — | — | — | 2026-01-01 | 2 | 2 |
| PA53L24-15.515-038 | — | — | — | 2026-02-01 | 1 | 1 |
| PA53L24-15.515-038 | — | — | — | 2026-04-01 | 2 | 1 |
| PA53L24-15.515-038 | — | — | — | 2026-06-01 | 2 | 1 |
| PA53L24-1613-052 | — | — | — | 2026-04-01 | 6 | 1 |
| PA53L24-2519-069 | — | — | — | 2026-02-01 | 2 | 1 |
| PA53L6-1310-010 | — | — | — | 2026-05-01 | 3 | 1 |
| PA53L6-15.5-062 | — | — | — | 2026-04-01 | 1 | 1 |
| PA53L6-15.515-038 | — | — | — | 2025-12-01 | 1 | 1 |
| PA53L6-15.515-038 | — | — | — | 2026-01-01 | 2 | 2 |
| PA53L6-15.515-038 | — | — | — | 2026-03-01 | 1 | 1 |
| PA53L6-15.515-038 | — | — | — | 2026-04-01 | 3 | 2 |
| PA53L6-15.515-038 | — | — | — | 2026-05-01 | 1 | 1 |
| PA53L6-15.515-038 | — | — | — | 2026-06-01 | 2 | 1 |
| PA53L6-1913-014 | — | — | — | 2026-04-01 | 2 | 1 |
| PA53L6-1913-046 | — | — | — | 2026-04-01 | 1 | 1 |
| PA53L6-1913-051 | — | — | — | 2026-04-01 | 1 | 1 |
| PA92-029151-SCREW | — | — | — | 2026-01-01 | 5 | 1 |
| PA92-037621-038 | — | — | — | 2026-01-01 | 48 | 1 |
| PA92-037621-038 | — | — | — | 2026-05-01 | 48 | 1 |
| PA92-041450-51-065 | — | — | — | 2026-06-01 | 6 | 1 |
| PA92AF | — | — | — | 2026-01-01 | 1 | 1 |
| PA92AF-038 | — | — | — | 2026-01-01 | 20 | 2 |
| QL5MM044R | — | — | — | 2026-02-01 | 2 | 1 |
| QL6MM-BJT-R | — | — | — | 2026-03-01 | 1 | 1 |
| R20002-012-00-OG-METER | — | — | — | 2026-03-01 | 6 | 1 |
| R20006-020-00-21 | — | — | — | 2026-02-01 | 1 | 1 |
| R20006-020-00-21 | — | — | — | 2026-03-01 | 1 | 1 |
| R20006-020-00-21 | — | — | — | 2026-04-01 | 1 | 1 |
| R20006-310-00-01 | — | — | — | 2026-03-01 | 1 | 1 |
| R20006-400-00-03 | — | — | — | 2026-05-01 | 2 | 1 |
| R20006-465-00-02 | — | — | — | 2026-02-01 | 1 | 1 |
| R20006-470-00-00 | — | — | — | 2026-03-01 | 1 | 1 |
| R20006-567-00-00 | — | — | — | 2026-02-01 | 1 | 1 |
| R20006-585-00-00 | — | — | — | 2026-03-01 | 1 | 1 |
| R20006-635-00-00 | — | — | — | 2026-02-01 | 1 | 1 |
| R20006-640-00-00 | — | — | — | 2026-03-01 | 1 | 1 |
| R20006-650-00-00 | — | — | — | 2026-02-01 | 1 | 1 |
| R20006-750-00-00 | — | — | — | 2026-03-01 | 1 | 1 |
| R20006-820-00-00 | — | — | — | 2026-02-01 | 2 | 1 |
| R20011-040-00-01 | — | — | — | 2026-02-01 | 2 | 1 |
| R20013-170-00-01 | — | — | — | 2026-02-01 | 1 | 1 |
| R20013-170-00-02 | — | — | — | 2026-01-01 | 1 | 1 |
| R20013-230-00-1G | — | — | — | 2026-02-01 | 8 | 2 |
| R20013-230-00-1G | — | — | — | 2026-03-01 | 3 | 1 |
| R20013-230-00-1G | — | — | — | 2026-04-01 | 1 | 1 |
| R20013-230-00-2G | — | — | — | 2026-02-01 | 8 | 2 |
| R20013-230-00-2G | — | — | — | 2026-03-01 | 3 | 1 |
| R20013-230-00-2G | — | — | — | 2026-04-01 | 1 | 1 |
| R20013-300-00-06 | — | — | — | 2025-12-01 | 3 | 1 |
| R20013-300-00-06 | — | — | — | 2026-01-01 | 2 | 1 |
| R20013-300-00-06 | — | — | — | 2026-02-01 | 5 | 2 |
| R20013-300-00-06 | — | — | — | 2026-03-01 | 14 | 3 |
| R20013-300-00-06 | — | — | — | 2026-04-01 | 1 | 1 |
| R20013-300-00-06 | — | — | — | 2026-05-01 | 23 | 1 |
| R20013-300-00-07 | — | — | — | 2025-12-01 | 3 | 1 |
| R20013-300-00-07 | — | — | — | 2026-01-01 | 2 | 1 |
| R20013-300-00-07 | — | — | — | 2026-02-01 | 5 | 2 |
| R20013-300-00-07 | — | — | — | 2026-03-01 | 14 | 3 |
| R20013-300-00-07 | — | — | — | 2026-04-01 | 1 | 1 |
| R20013-300-00-07 | — | — | — | 2026-05-01 | 23 | 1 |
| R20014-165-00-02 | — | — | — | 2026-02-01 | 2 | 1 |
| R2006-250-00-02-2SET-038 | — | — | — | 2026-02-01 | 1 | 1 |
| R20604-058-00-2G | — | — | — | 2026-03-01 | 2 | 1 |
| R20604-058-00-2G | — | — | — | 2026-05-01 | 3 | 1 |
| R20873-050-00-00 | — | — | — | 2026-02-01 | 1 | 1 |
| R20873-076-00-00 | — | — | — | 2026-02-01 | 1 | 1 |
| R22021-040-00-00 | — | — | — | 2026-05-01 | 20 | 2 |
| R22021-040-00-00 | — | — | — | 2026-06-01 | 113 | 2 |
| R32021-026-00-00 | — | — | — | 2026-05-01 | 20 | 2 |
| R32021-026-00-00 | — | — | — | 2026-06-01 | 59 | 2 |
| S505850-2 | — | — | — | 2026-02-01 | 1 | 1 |
| S505851 | — | — | — | 2026-01-01 | 1 | 1 |
| S505851 | — | — | — | 2026-03-01 | 1 | 1 |
| S505851 | — | — | — | 2026-04-01 | 1 | 1 |
| S505851 | — | — | — | 2026-05-01 | 2 | 2 |
| S505852 | — | — | — | 2026-03-01 | 1 | 1 |
| S505860 | — | — | — | 2026-03-01 | 2 | 2 |
| S509151-OSL | — | — | — | 2026-03-01 | 1 | 1 |
| S509153-OSL | — | — | — | 2026-01-01 | 1 | 1 |
| S513622BWB-A | — | — | — | 2026-04-01 | 1 | 1 |
| S513661-MB | — | — | — | 2026-02-01 | 1 | 1 |
| S513671-72-MB | — | — | — | 2026-03-01 | 6 | 1 |
| S513671-72-MB | — | — | — | 2026-04-01 | 3 | 1 |
| S513671-72-MB | — | — | — | 2026-05-01 | 14 | 1 |
| S513671-72-MB | — | — | — | 2026-06-01 | 17 | 2 |
| S5143-STD-WHT | — | — | — | 2026-02-01 | 8 | 1 |
| S5143-STD-WHT | — | — | — | 2026-04-01 | 6 | 1 |
| S5143-STD-WHT | — | — | — | 2026-05-01 | 8 | 1 |
| S519221-73-75-76-77 | — | — | — | 2025-12-01 | 2 | 1 |
| S519221-73-75-76-77 | — | — | — | 2026-01-01 | 6 | 2 |
| S519221-73-75-76-77 | — | — | — | 2026-03-01 | 5 | 1 |
| S519221-73-75-76-77 | — | — | — | 2026-04-01 | 2 | 1 |
| S519221-73-75-76-77 | — | — | — | 2026-05-01 | 16 | 6 |
| S519221-73-75-76-77 | — | — | — | 2026-06-01 | 5 | 2 |
| S5253-STD | — | — | — | 2026-01-01 | 4 | 2 |
| S5253-STD | — | — | — | 2026-02-01 | 4 | 3 |
| S5253-STD | — | — | — | 2026-04-01 | 1 | 1 |
| S5253-STD | — | — | — | 2026-05-01 | 3 | 1 |
| S5253-STD | — | — | — | 2026-06-01 | 5 | 1 |
| ST0392-12-044 | — | — | — | 2026-05-01 | 1 | 1 |
| ST0392-6-044 | — | — | — | 2026-05-01 | 1 | 1 |
| ST518555-61-24NG | — | — | — | 2026-05-01 | 1 | 1 |
| ST5187-12WB | — | — | — | 2026-02-01 | 3 | 1 |
| ST5187-24WB | — | — | — | 2026-02-01 | 2 | 1 |
| TA20WD24LED | — | — | — | 2026-03-01 | 1 | 1 |
| TA60WD24LEDB15 | — | — | — | 2025-12-01 | 2 | 2 |
| TA60WD24LEDB15 | — | — | — | 2026-01-01 | 3 | 3 |
| TA60WD24LEDB15 | — | — | — | 2026-02-01 | 6 | 6 |
| TA60WD24LEDB15 | — | — | — | 2026-03-01 | 5 | 4 |
| TA60WD24LEDB15 | — | — | — | 2026-04-01 | 2 | 2 |
| TA60WD24LEDS | — | — | — | 2026-06-01 | 1 | 1 |
| TA60WD24LEDS-0000 | — | — | — | 2026-01-01 | 1 | 1 |
| TA60WD24LEDS-0000 | — | — | — | 2026-03-01 | 1 | 1 |
| TA60WD24LEDS-0000 | — | — | — | 2026-06-01 | 4 | 3 |
| WA011 | — | — | — | 2026-02-01 | 1 | 1 |
| X2A | — | — | — | 2025-12-01 | 1 | 1 |
| X2A | — | — | — | 2026-01-01 | 1 | 1 |
| X2A | — | — | — | 2026-04-01 | 2 | 1 |
| XA14-025651 | — | — | — | 2026-03-01 | 1 | 1 |

### Q-39_category_results.md

# Q-39-cat Results — Kalco Lighting / Allegri Crystal (kal, org_id=146)
- **Query**: Q-39-cat — Line Analysis by Category
- **Period**: LTM (2025-06-17 to 2026-06-17)
- **Row count**: 27
- **Run date**: 2026-06-17


| category_code | total_erp_sales | total_qty | item_count | sales_per_item |
| --- | --- | --- | --- | --- |
| CAT1 | $7.7M | 8,757 | 418 | $18,467 |
| CAT2 | $2.3M | 2,516 | 173 | $13,050 |
| CAT7 | $2.1M | 9,160 | 255 | $8,165 |
| CAT9 | $1.8M | 1,699 | 113 | $15,607 |
| CAT3 | $477,391 | 2,079 | 152 | $3,141 |
| CAT6 | $469,151 | 1,704 | 29 | $16,178 |
| CAT11 | $400,506 | 1,399 | 60 | $6,675 |
| CAT4 | $377,132 | 356 | 40 | $9,428 |
| CAT14 | $352,298 | 1,283 | 399 | $883 |
| CAT5 | $349,634 | 1,264 | 47 | $7,439 |
| CAT34 | $316,970 | 1,009 | 43 | $7,371 |
| CAT12 | $199,528 | 1,211 | 20 | $9,976 |
| CAT29 | $107,912 | 266 | 13 | $8,301 |
| CAT8 | $94,103 | 81 | 13 | $7,239 |
| CAT15 | $74,184 | 171 | 10 | $7,418 |
| CAT13 | $40,188 | 108 | 4 | $10,047 |
| CAT10 | $39,270 | 81 | 11 | $3,570 |
| CAT16 | $38,683 | 61 | 6 | $6,447 |
| CAT20 | $28,661 | 26 | 6 | $4,777 |
| CAT18 | $12,831 | 38 | 5 | $2,566 |
| CAT25 | $10,396 | 7 | 3 | $3,465 |
| CAT24 | $9,434 | 32 | 8 | $1,179 |
| CAT23 | $9,050 | 19 | 5 | $1,810 |
| CAT21 | $4,025 | 10 | 2 | $2,012 |
| TABLE | $3,268 | 4 | 4 | $817 |
| CAT22 | $2,439 | 2 | 1 | $2,439 |
| CAT17 | $951 | 6 | 2 | $475 |

### Q-39_collection_results.md

# Q-39-col Results — Kalco Lighting / Allegri Crystal (kal, org_id=146)
- **Query**: Q-39-col — Line Analysis by Collection
- **Period**: LTM (2025-06-17 to 2026-06-17)
- **Row count**: 25
- **Run date**: 2026-06-17


| collection_code | total_erp_sales | total_qty | item_count | sales_per_item |
| --- | --- | --- | --- | --- |
| COL185 | $1.6M | 1,125 | 58 | $27,331 |
| FLINT | $1.0M | 1,254 | 3 | $337,771 |
| ROXY | $668,533 | 2,136 | 7 | $95,505 |
| COL253 | $643,343 | 805 | 5 | $128,669 |
| COL6 | $451,450 | 656 | 30 | $15,048 |
| COL392 | $446,652 | 528 | 6 | $74,442 |
| VERDE | $383,731 | 501 | 6 | $63,955 |
| COL420 | $332,757 | 833 | 6 | $55,460 |
| SAMAL | $323,353 | 594 | 4 | $80,838 |
| COL154 | $322,054 | 497 | 14 | $23,004 |
| LINA | $294,705 | 547 | 25 | $11,788 |
| COL21 | $276,910 | 201 | 16 | $17,307 |
| UROKO | $248,243 | 467 | 10 | $24,824 |
| COL19 | $234,803 | 193 | 14 | $16,772 |
| COL439 | $230,788 | 254 | 3 | $76,929 |
| PRADO | $213,629 | 457 | 8 | $26,704 |
| COL33 | $212,095 | 171 | 5 | $42,419 |
| COL457 | $208,106 | 201 | 6 | $34,684 |
| ALTA | $205,292 | 122 | 13 | $15,792 |
| COL355 | $200,147 | 606 | 5 | $40,029 |
| COL431 | $199,384 | 662 | 3 | $66,461 |
| COL177 | $192,021 | 95 | 10 | $19,202 |
| COL206 | $178,795 | 331 | 17 | $10,517 |
| LUCCA | $175,872 | 393 | 11 | $15,988 |
| COL169 | $165,346 | 830 | 10 | $16,535 |

### Q-42_results.md

# Q-42 Results — Kalco Lighting / Allegri Crystal (kal, org_id=146)
- **Query**: Q-42 — New Item Performance
- **Period**: LTM (2025-06-17 to 2026-06-17)
- **Row count**: 135
- **Run date**: 2026-06-17


| collection_code | new_item_count | total_erp_sales | total_qty_sold | sales_per_new_item |
| --- | --- | --- | --- | --- |
| COL439 | 95 | $230,788 | 265 | $2,429 |
| COL33 | 93 | $212,095 | 199 | $2,281 |
| COL457 | 127 | $208,106 | 226 | $1,639 |
| UROKO | 169 | $137,622 | 273 | $814 |
| FUJI | 72 | $126,114 | 91 | $1,752 |
| TINTA | 65 | $109,369 | 145 | $1,683 |
| COL253 | 56 | $108,111 | 58 | $1,931 |
| COL429 | 63 | $98,161 | 128 | $1,558 |
| TUBO | 50 | $76,071 | 108 | $1,521 |
| COL436 | 66 | $72,767 | 136 | $1,103 |
| FLORA | 111 | $66,762 | 365 | $601 |
| ROCHE | 27 | $53,521 | 39 | $1,982 |
| COL448 | 49 | $51,984 | 125 | $1,061 |
| ALTA | 29 | $45,676 | 29 | $1,575 |
| COL456 | 44 | $41,089 | 58 | $934 |
| COL28 | 59 | $41,067 | 91 | $696 |
| COL449 | 37 | $38,205 | 60 | $1,033 |
| PELT | 42 | $36,677 | 63 | $873 |
| COL470 | 49 | $36,628 | 76 | $748 |
| FIORE | 31 | $34,300 | 38 | $1,106 |
| SPAT | 39 | $27,787 | 93 | $712 |
| COL29 | 24 | $26,839 | 31 | $1,118 |
| PASSO | 25 | $25,551 | 30 | $1,022 |
| COL472 | 28 | $24,586 | 35 | $878 |
| COL469 | 40 | $24,438 | 122 | $611 |
| DAMA | 26 | $23,720 | 25 | $912 |
| COL359 | 50 | $22,893 | 52 | $458 |
| VERDE | 29 | $22,303 | 46 | $769 |
| COL471 | 54 | $21,314 | 75 | $395 |
| POPPY | 43 | $20,894 | 48 | $486 |
| COL490 | 18 | $20,480 | 17 | $1,138 |
| COL185 | 15 | $20,120 | 18 | $1,341 |
| COL454 | 25 | $19,672 | 20 | $787 |
| COL489 | 33 | $18,319 | 55 | $555 |
| COL465 | 26 | $17,512 | 35 | $674 |
| COL35 | 27 | $16,305 | 68 | $604 |
| BOLSA | 43 | $15,928 | 42 | $370 |
| COL473 | 24 | $14,917 | 39 | $622 |
| COL495 | 15 | $14,669 | 20 | $978 |
| ROMAN | 18 | $14,578 | 37 | $810 |
| FOLIA | 35 | $13,997 | 27 | $400 |
| SOGA | 27 | $13,810 | 36 | $511 |
| ONYX | 15 | $13,400 | 22 | $893 |
| COL40 | 7 | $13,169 | 10 | $1,881 |
| COL491 | 27 | $13,147 | 24 | $487 |
| SPIRA | 25 | $12,915 | 46 | $517 |
| COL466 | 29 | $12,856 | 38 | $443 |
| COL38 | 22 | $12,844 | 25 | $584 |
| COL230 | 20 | $12,757 | 19 | $638 |
| COL447 | 43 | $12,754 | 55 | $297 |
| CREST | 29 | $12,434 | 34 | $429 |
| COL5 | 5 | $12,098 | 7 | $2,420 |
| COL27 | 17 | $11,694 | 27 | $688 |
| MISTO | 14 | $11,407 | 17 | $815 |
| GISEL | 17 | $11,262 | 18 | $662 |
| COL441 | 21 | $11,075 | 16 | $527 |
| COL43 | 4 | $10,951 | 12 | $2,738 |
| REEF | 19 | $10,827 | 24 | $570 |
| COL34 | 9 | $10,436 | 15 | $1,160 |
| EDGY | 24 | $10,425 | 72 | $434 |
| COL498 | 14 | $10,310 | 16 | $736 |
| COL474 | 9 | $10,272 | 23 | $1,141 |
| GEO | 14 | $10,088 | 20 | $721 |
| CORAL | 12 | $10,081 | 19 | $840 |
| BLOOM | 16 | $9,891 | 20 | $618 |
| CORDA | 10 | $9,705 | 11 | $971 |
| LUMBA | 18 | $9,653 | 27 | $536 |
| COL36 | 2 | $9,499 | 2 | $4,749 |
| COL39 | 5 | $9,187 | 9 | $1,837 |
| MANTA | 9 | $8,743 | 14 | $971 |
| COL1 | 5 | $7,946 | 5 | $1,589 |
| CORNA | 4 | $7,753 | 3 | $1,938 |
| COL32 | 14 | $7,752 | 13 | $554 |
| COL6 | 23 | $7,629 | 30 | $332 |
| DUET | 25 | $7,435 | 72 | $297 |
| COL463 | 12 | $7,241 | 20 | $603 |
| AMOR | 15 | $7,192 | 14 | $479 |
| ROSE | 20 | $6,820 | 22 | $341 |
| COL440 | 19 | $6,679 | 11 | $352 |
| COL445 | 11 | $5,888 | 8 | $535 |
| COL443 | 36 | $5,515 | 27 | $153 |
| COL408 | 2 | $5,361 | 2 | $2,680 |
| COL44 | 11 | $5,283 | 23 | $480 |
| BLUSH | 11 | $5,129 | 19 | $466 |
| COL37 | 3 | $5,109 | 3 | $1,703 |
| COL42 | 9 | $5,020 | 26 | $558 |
| COL442 | 7 | $5,006 | 9 | $715 |
| COL488 | 10 | $4,875 | 11 | $488 |
| MARGE | 7 | $4,722 | 11 | $675 |
| COL503 | 4 | $4,608 | 3 | $1,152 |
| COL481 | 7 | $4,215 | 11 | $602 |
| ADORN | 7 | $3,999 | 2 | $571 |
| BELLA | 7 | $3,500 | 5 | $500 |
| FERN | 8 | $3,399 | 9 | $425 |
| COL497 | 15 | $3,315 | 6 | $221 |
| TEMPO | 6 | $3,298 | 4 | $550 |
| COL493 | 3 | $2,979 | 6 | $993 |
| COL444 | 14 | $2,962 | 12 | $212 |
| COL467 | 4 | $2,547 | 6 | $637 |
| ROXY | 24 | $2,501 | 10 | $104 |
| COL394 | 9 | $2,498 | 3 | $278 |
| LOOPS | 6 | $2,463 | 4 | $410 |
| COL4 | 11 | $2,460 | 10 | $224 |
| COL468 | 7 | $2,448 | 9 | $350 |
| COL30 | 7 | $2,398 | 9 | $343 |
| JEWEL | 8 | $2,335 | 12 | $292 |
| COL502 | 4 | $2,249 | 1 | $562 |
| DUO | 6 | $2,213 | 8 | $369 |
| COL486 | 8 | $2,116 | 12 | $264 |
| COL501 | 11 | $1,944 | 10 | $177 |
| COL487 | 5 | $1,838 | 6 | $368 |
| MODA | 8 | $1,610 | 2 | $201 |
| COL475 | 3 | $1,498 | 3 | $500 |
| COL373 | 12 | $1,311 | 5 | $109 |
| COL492 | 2 | $1,299 | 2 | $649 |
| COL374 | 8 | $1,199 | 11 | $150 |
| COL31 | 3 | $1,126 | 3 | $375 |
| COCCO | 11 | $1,008 | 6 | $92 |
| COL499 | 11 | $1,003 | 4 | $91 |
| ORE | 3 | $822 | 4 | $274 |
| COL45 | 5 | $774 | 5 | $155 |
| DELTA | 4 | $478 | 4 | $120 |
| TART | 2 | $400 | 2 | $200 |
| COL504 | 2 | $349 | 2 | $174 |
| COL482 | 6 | $295 | 5 | $49 |
| RIZO | 3 | $250 | 1 | $83 |
| COL446 | 2 | $174 | 2 | $87 |
| COL248 | 1 | $149 | 1 | $149 |
| COL462 | 1 | $74 | 1 | $74 |
| COL464 | 1 | $54 | 1 | $54 |
| COL455 | 1 | $0 | 0 | $0 |
| COL494 | 1 | $0 | 1 | $0 |
| COL500 | 5 | $0 | 0 | $0 |
| DOS | 9 | $0 | 0 | $0 |
| ORI | 1 | $0 | 0 | $0 |

### Q-59_results.md

# Q-59 Results — Kalco Lighting / Allegri Crystal (kal, org_id=146)
- **Query**: Q-59 — Fill Rate & Backorder Revenue Impact
- **Period**: LTM (2025-06-17 to 2026-06-17)
- **Row count**: 16
- **Run date**: 2026-06-17


| row_type | item_number | item_description | category | fill_rate_pct | total_unfilled | qty_backordered | affected_customers | avg_unit_price | backorder_exposure | annual_revenue | annual_buyers |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| ITEM | 519275WB | Flint 5 Light Multi-Drop Pendant | CAT1 | — | — | 7 | 7 | 1,405.89 | 9,841.20 | 447,201.28 | 102 |
| ITEM | 526555BCG | Autumna 29.5-in 22 Light (40-watt) Brushed Champagne Gold Chandelier | CAT2 | — | — | 6 | 6 | 1,415.67 | 8,494 | 8,494 | 6 |
| ITEM | 527751VGB | Adorn 35.75-in 40 Light (40-watt) Vintage Brass Chandelier | CAT2 | — | — | 3 | 2 | 2,666 | 7,998 | 27,993 | 7 |
| ITEM | 524622PWB | Uroko Wall Sconce | CAT7 | — | — | 59 | 1 | 121.50 | 7,168.50 | 18,572.35 | 16 |
| ITEM | MODD-GL-BBGLASS-MD | CUSTOM GOLD LEAF BUBBLES GLASS | Uncategorized | — | — | 1 | 1 | 5,813 | 5,813 | 10,463 | 1 |
| ITEM | 519276WB | Flint 3 Light Full Canopy Pendant | CAT1 | — | — | 7 | 5 | 779.78 | 5,458.48 | 56,331.15 | 34 |
| ITEM | 528655RSG | Moda 32-in 12 Light (6-watt) Rustic Gold Chandelier | CAT2 | — | — | 3 | 3 | 1,499 | 4,497 | 4,497 | 3 |
| ITEM | 030257-038 | Glacier 60 Inch LED Round Pendant | CAT1 | — | — | 1 | 1 | 4,333 | 4,333 | 71,379.10 | 12 |
| ITEM | 524156RSG | Cirque Foyer Light | CAT4 | — | — | 3 | 3 | 1,441 | 4,323 | 25,657.75 | 17 |
| ITEM | 524922WB | Kiriko 28-in (12-watt) LED Winter Brass Wall Sconce | CAT7 | — | — | 8 | 6 | 486.69 | 3,893.50 | 3,893.50 | 6 |
| ITEM | 047361-038-FR001 | Farfalle 60.5-in 9 Light (40-watt) Brushed Champagne Gold Linear Pendant | CAT20 | — | — | 3 | 3 | 1,249 | 3,747 | 7,494 | 6 |
| ITEM | 047355-038-FR001 | Farfalle 28-in 18 Light (40-watt) Brushed Champagne Gold Chandelier | CAT2 | — | — | 2 | 2 | 1,799 | 3,598 | 3,598 | 2 |
| ITEM | 523455WB | Camellia 28In Pendant | CAT1 | — | — | 3 | 2 | 1,132.67 | 3,398 | 21,622.10 | 12 |
| ITEM | 528461RBG | Dos 48-in 6 Light (40-watt) Rustic Gold and Brushed Gold Linear Pendant | CAT20 | — | — | 6 | 6 | 549 | 3,294 | 3,294 | 6 |
| ITEM | 043162-010-FR001 | Dama 60In LED Chrome Island Light | CAT9 | — | — | 3 | 1 | 1,029 | 3,087 | 5,085 | 2 |
| ITEM | 524661PWB | Uroko 49.5-in 9 Light (40-watt) Polished Winter Brass Linear Pendant | CAT20 | — | — | 2 | 2 | 1,499 | 2,998 | 16,489 | 9 |

### Q-61_results.md

# Q-61 Results — Kalco Lighting / Allegri Crystal (kal, org_id=146)
- **Query**: Q-61 — New Introduction Adoption Gap
- **Period**: LTM (2025-06-17 to 2026-06-17)
- **Row count**: 30
- **Run date**: 2026-06-17


| item_number | description | category | buyers | qty_ordered | revenue | orders | list_price |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 521158PAB | Sphere 36" Capiz Pendant | CAT1 | 17 | 34 | 47,489.80 | 31 | 1,416 |
| 046261-073-FR001 | CADERE ISLAND LIGHT | CAT9 | 5 | 20 | 44,156.10 | 8 | 2,265 |
| 046256-073-FR001 | CADERE 40 IN CHANDELIER | CAT2 | 10 | 14 | 41,425.40 | 12 | 2,832 |
| 524655BN | UROKO 28 IN PENDANT BN | CAT1 | 30 | 46 | 39,816.40 | 40 | 906 |
| 043672-044-GLMULTI | TINTA 2-TIER CHANDELIER | CAT2 | 9 | 11 | 39,032.90 | 11 | 3,398 |
| 040555-062-FR008 | Fuji Foyer Light | CAT4 | 4 | 4 | 38,592 | 4 | 8,497 |
| 040655-038-FR001 | Frangia 29" Pendant | CAT1 | 16 | 23 | 33,302.95 | 22 | 1,529 |
| 519276WB | Flint 3 Light Full Canopy Pendant | CAT1 | 22 | 44 | 33,107.35 | 33 | 793 |
| 524656BN | UROKO 34 IN PENDANT BN | CAT1 | 18 | 20 | 30,245.50 | 19 | 1,540 |
| 519671STB/MGNT | Verde 40-in 6 Light (40-watt) Satin Brass Chandelier | CAT2 | 15 | 18 | 28,363.10 | 18 | 1,649 |
| 521156PAB | Sphere 28" Capiz Pendant | CAT1 | 22 | 34 | 28,237.65 | 29 | 849 |
| 527751VGB | Adorn 35.75-in 40 Light (40-watt) Vintage Brass Chandelier | CAT2 | 7 | 8 | 27,993 | 8 | 3,999 |
| 040656-038-FR001 | Frangia 34" Pendant | CAT1 | 11 | 11 | 26,218.65 | 11 | 2,605 |
| 040561-062-FR008 | Fuji Island Light | CAT9 | 11 | 12 | 25,941.75 | 12 | 2,265 |
| 037657-038-FR001 | Estrella 48" Pendant | CAT1 | 7 | 9 | 22,641 | 9 | 2,549 |
| 046251-073-FR001 | CADERE FOYER LIGHT | CAT4 | 4 | 4 | 20,367.40 | 4 | 4,531 |
| 526855PABMG | Button 6 Lt Pendant | CAT1 | 16 | 25 | 18,652.80 | 25 | 772 |
| 046255-073-FR001 | CADERE 26 IN CHANDELIER | CAT2 | 11 | 12 | 18,002.20 | 11 | 1,416 |
| 523531TRB | Gypsum Tubular LED Wall Sconce | CAT7 | 10 | 29 | 17,617.90 | 14 | 623 |
| 041961-062-FR001 | Tubo CCT LED Island Light | CAT9 | 8 | 12 | 16,979.60 | 10 | 1,416 |
| 524156RSG | Cirque Foyer Light | CAT4 | 11 | 12 | 16,844.05 | 12 | 1,441 |
| 524661BN | Uroko 49.5-in 9 Light (40-watt) Black Nickel Linear Pendant | CAT20 | 9 | 11 | 16,789 | 10 | 1,499 |
| 524661PWB | Uroko 49.5-in 9 Light (40-watt) Polished Winter Brass Linear Pendant | CAT20 | 9 | 11 | 16,489 | 10 | 1,499 |
| 041931-062-FR001 | TUBO BATH LIGHT | CAT3 | 7 | 21 | 15,331.50 | 10 | 793 |
| 519277WB | Flint 5 Light Full Canopy Pendant | CAT1 | 6 | 11 | 15,091.10 | 11 | 1,450 |
| 525361MG | Flora Island Light | CAT9 | 11 | 21 | 14,934 | 16 | 736 |
| 523455WB | Camellia 28In Pendant | CAT1 | 8 | 10 | 14,366.50 | 10 | 1,699 |
| 527455OLW | Amor 36-in 8 Light (40-watt) Oxidized Gold Leaf And White Chandelier | CAT2 | 14 | 15 | 13,485 | 14 | 899 |
| 043670-044-GLMULTI | TINTA 6 LIGHT CHANDELIER | CAT2 | 7 | 10 | 13,457.40 | 9 | 1,472 |
| 528352WB | Bolsa 31-in 6 Light (40-watt) Winter Brass Chandelier | CAT2 | 5 | 7 | 12,993.50 | 7 | 1,999 |

### Q-ORG-GHOST_results.md

# Q-ORG-GHOST Results — Kalco Lighting / Allegri Crystal (kal, org_id=146)
- **Query**: Q-ORG-GHOST — Ghost SKU Detection
- **Period**: LTM (2025-06-17 to 2026-06-17)
- **Row count**: 0
- **Run date**: 2026-06-17


*(No data returned)*

### Q-ORG-STOCKOUT_results.md

# Q-ORG-STOCKOUT Results — Kalco Lighting / Allegri Crystal (kal, org_id=146)
- **Query**: Q-ORG-STOCKOUT — Stock-Out Impact with Customer Mapping
- **Period**: LTM (2025-06-17 to 2026-06-17)
- **Row count**: 8
- **Run date**: 2026-06-17


| item_number | long_description | collection_code | ltm_revenue | ltm_units | qty_on_backorder | next_scheduled_receipt_date | top_customers | alternatives |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 519275WB | Flint 5 Light Multi-Drop Pendant | FLINT | 583,127.50 | 515 | — | 2026-6-12 | [{'customer': 'LUMENS LIGHT & LIVING', 'revenue': 100065.55}, {'customer': 'LIGHTOLOGY LLC', 'revenue': 75687.42}, {'customer': 'FEI  FERGUSON MAIN ACCOUNT', 'revenue': 64745.71}, {'customer': 'BUILD.COM', 'revenue': 32335.17}, {'customer': 'LIGHTING NEW YORK (INTERNET)', 'revenue': 28304.4}, {'customer': 'GRAHAMS LIGHTING INC FRANKLI', 'revenue': 21462.92}, {'customer': 'WAYFAIR LLC', 'revenue': 21028.11}, {'customer': 'LIGHTOPIA, LLC', 'revenue': 15856.57}, {'customer': 'SUN LIGHTING', 'revenue': 13280.4}, {'customer': 'HYE LIGHTING CO INC', 'revenue': 11728.44}, {'customer': 'DANIEL HOUSE CLUB', 'revenue': 9742.62}, {'customer': 'CITY LIGHTS', 'revenue': 7456.5}, {'customer': 'PINE TREE LIGHTING', 'revenue': 6426.94}, {'customer': '1-800-MY-LAMPS', 'revenue': 4469.14}, {'customer': 'DULLES ELECTRIC & SUPPLY', 'revenue': 4408.97}, {'customer': 'GOING GROUP  LLC  THE', 'revenue': 4252.84}, {'customer': 'CAPITOL LIGHTING / 1-800LIGHTI', 'revenue': 4028.1}, {'customer': "HINKLEY'S LTG FACTORY", 'revenue': 3934.35}, {'customer': 'LIGHTING WORLD DECORATOR', 'revenue': 3915.9}, {'customer': 'LIGHTING ETC', 'revenue': 3872.0}, {'customer': 'NEIMAN MARCUS', 'revenue': 3747.0}, {'customer': 'LITTMAN BROTHERS BROTHERS', 'revenue': 3372.3}, {'customer': 'DOLAN NORTHWEST LLC  PORTLAND', 'revenue': 3372.3}, {'customer': 'MANHATTAN LIGHTS INC', 'revenue': 3095.14}, {'customer': 'UNIVERSAL LAMP', 'revenue': 3095.14}, {'customer': 'PLUMBING DISTRIBUTORS  INC', 'revenue': 3095.14}, {'customer': 'KRELL LIGHTING', 'revenue': 3037.32}, {'customer': 'Lighting Design Center', 'revenue': 2832.0}, {'customer': 'SOUTHERN LIGHTING INC', 'revenue': 2790.0}, {'customer': 'RAINBOW LIGHTING II LLC', 'revenue': 2748.0}, {'customer': 'LUXUR LIGHTING', 'revenue': 2748.0}, {'customer': 'DESIGNERS RESOURCE COLLECTION', 'revenue': 2747.8}, {'customer': "WILKINSON'S HOUSE OF LTS", 'revenue': 2665.0}, {'customer': 'NOVA LIGHTING', 'revenue': 2610.6}, {'customer': 'HERALD WHOLESALE', 'revenue': 2498.0}, {'customer': 'KENDALL ELECTRIC INC', 'revenue': 2498.0}, {'customer': 'EAGLE LIGHTING DISTRIBUTORS', 'revenue': 2498.0}, {'customer': 'LAMPS EXPO/LAMPCLICK.COM', 'revenue': 2498.0}, {'customer': 'GEORGIA LIGHTING', 'revenue': 2466.03}, {'customer': 'WILSON LIGHTING- NAPLES', 'revenue': 2248.2}, {'customer': 'CAPITOL LIGHTING--E. HANOVER', 'revenue': 2061.0}, {'customer': 'CAPITOL LIGHTING PARAMUS', 'revenue': 1967.25}, {'customer': 'CAPITOL LIGHTING BOCA RATON', 'revenue': 1967.25}, {'customer': 'URBAN LIGHTS', 'revenue': 1957.0}, {'customer': 'R&F LIGHTING & SUPPLIES', 'revenue': 1896.32}, {'customer': 'TEXAS BRIGHT IDEAS INC', 'revenue': 1628.4}, {'customer': 'GEORGIAN LIGHTING GALERY INC', 'revenue': 1621.32}, {'customer': 'REFLECTIONS L+M', 'revenue': 1621.32}, {'customer': 'SUPREME LTG & ELEC', 'revenue': 1621.32}, {'customer': 'NORTHERN LIGHTING WESTERV', 'revenue': 1621.32}, {'customer': 'EFIRDS INTERIORS', 'revenue': 1621.32}, {'customer': "AARON'S SUPPLY  INC", 'revenue': 1621.32}, {'customer': 'KING ELECTRIC COMPANY INC', 'revenue': 1621.32}, {'customer': 'B A ROBINSON COMPANY LTD CALG', 'revenue': 1621.2}, {'customer': 'THE JARRELL COMPANY', 'revenue': 1580.1}, {'customer': 'FUSION LIGHT AND DESIGN LLC', 'revenue': 1580.1}, {'customer': 'IBS LIGHTING LTD.', 'revenue': 1580.1}, {'customer': 'ILLUMINATIONS MC ALLEN', 'revenue': 1580.1}, {'customer': 'CED / GLACIER STATE ELECTRIC', 'revenue': 1580.1}, {'customer': 'LIGHTING INC', 'revenue': 1511.4}, {'customer': 'RITTENHOUSE ELECTRIC', 'revenue': 1473.82}, {'customer': 'FANWORLD', 'revenue': 1473.82}, {'customer': 'WINSUPPLY HENDERSONVILLE', 'revenue': 1473.82}, {'customer': 'WOLBERG ELECTRICAL SUPPLY', 'revenue': 1473.82}, {'customer': 'LIGHT LAB DESIGN', 'revenue': 1473.82}, {'customer': 'MONTREAL LIGHTING & HARDWARE,', 'revenue': 1473.82}, {'customer': 'FOUNDRY  ARC DISTRIBUTION', 'revenue': 1473.82}, {'customer': 'CORDREY COLLECTION', 'revenue': 1436.35}, {'customer': 'PREMIER LIGHTING', 'revenue': 1436.35}, {'customer': 'LIGHTING ZONE', 'revenue': 1436.35}, {'customer': 'HALL ELECTRIC COMPANY', 'revenue': 1416.0}, {'customer': 'LIGHTING BY FOX LLC', 'revenue': 1416.0}, {'customer': 'ROBINSON LIGHTING LTD.', 'revenue': 1374.0}, {'customer': 'HOMIER LUMINAIRE INC.', 'revenue': 1374.0}, {'customer': 'LUXURY DESIGN BROOKLYN', 'revenue': 1374.0}, {'customer': 'CONSUMERS LIGHTING AND LAMPS L', 'revenue': 1374.0}, {'customer': 'MUSKA LIGHTING CENTER', 'revenue': 1374.0}, {'customer': 'WALNUT CREEK LIGHTING', 'revenue': 1374.0}, {'customer': 'LIGHT BULBS UNLIMITED BOCA RA', 'revenue': 1374.0}, {'customer': 'LIGHT GALLERY PLUS', 'revenue': 1374.0}, {'customer': 'LEEWAL LLC', 'revenue': 1374.0}, {'customer': 'BISONOFFICE LLC', 'revenue': 1374.0}, {'customer': 'DEMENT LIGHTING', 'revenue': 1374.0}, {'customer': 'INDIANA LIGHTING CENTER', 'revenue': 1374.0}, {'customer': 'LIGHTING SUPERSTORE', 'revenue': 1374.0}, {'customer': 'RAY ELECTRIC', 'revenue': 1345.2}, {'customer': 'BELAMI, INC / 1STOP LIGHTING', 'revenue': 1332.78}, {'customer': 'LIGHTING INSTYLE', 'revenue': 1311.45}, {'customer': 'ACCENT LTG GALLERIES', 'revenue': 1249.0}, {'customer': 'ONE STOP LIGHTING', 'revenue': 1249.0}, {'customer': 'SHOPFREELY.COM', 'revenue': 1249.0}, {'customer': 'LIGHTING DESIGN COMPANY', 'revenue': 1249.0}, {'customer': 'WOLSELEY CANADA  INC', 'revenue': 1249.0}, {'customer': 'A A PORTER LTG CO (DO NOT CONTACT)', 'revenue': 1249.0}, {'customer': 'LIGHT SOURCE LIGHTING', 'revenue': 1249.0}, {'customer': 'PROGRESSIVE LIGHTING', 'revenue': 1124.1}, {'customer': 'BELL & MCCOY COMPANIES', 'revenue': 1124.1}, {'customer': 'LIGHTSTYLES', 'revenue': 1099.2}, {'customer': 'CAPITOL LIGHTING--EATONTOWN', 'revenue': 1030.5}, {'customer': 'LIGHTING WAREHOUSE', 'revenue': 961.8}, {'customer': 'INFO LIGHTING, INC.', 'revenue': 811.85}, {'customer': 'HERMITAGE ELECTRIC SUPPLY', 'revenue': 687.0}, {'customer': 'LEE SUPPLY CORP', 'revenue': 624.5}, {'customer': 'WASATCH LIGHTING', 'revenue': 624.5}, {'customer': 'DHILLON LIGHTING', 'revenue': 624.5}, {'customer': 'MST LIGHTING INC.', 'revenue': 421.02}, {'customer': 'LIGHTING CONNECTION LLC', 'revenue': 187.35}, {'customer': 'SCOUT LIGHTING', 'revenue': 0.1}, {'customer': 'CARTWRIGHT LIGHTING', 'revenue': 0.0}, {'customer': 'LUXURY LIGHTING GROUP', 'revenue': 0.0}, {'customer': 'LIGHT & DAY LLC', 'revenue': 0.0}, {'customer': 'MI CASA LIGHTING AND FAN', 'revenue': 0.0}, {'customer': 'PARK LIGHTING', 'revenue': 0.0}, {'customer': 'RAINBOW LIGHTING INC /NBROOK', 'revenue': 0.0}, {'customer': 'EISENREICH INTERIORS', 'revenue': 0.0}, {'customer': 'EMMY COUTURE DESIGNS', 'revenue': 0.0}, {'customer': 'VALLEY LGT GALLERY', 'revenue': 0.0}, {'customer': 'GINA IRELAND INTERIORS', 'revenue': 0.0}, {'customer': 'BUSTED 2 BANGIN', 'revenue': 0.0}, {'customer': 'ARYA GROUP INC', 'revenue': 0.0}, {'customer': 'KITCHEN SOCIETY', 'revenue': 0.0}, {'customer': 'I.D. HOME LOGISTICS INC', 'revenue': 0.0}, {'customer': 'B PILA DESIGN STUDIO', 'revenue': 0.0}, {'customer': 'TEELA BENNETT DESIGN', 'revenue': 0.0}, {'customer': 'JGIB INTERIORS', 'revenue': 0.0}, {'customer': 'AURORA LIGHTING & DESIGN', 'revenue': 0.0}, {'customer': 'DESIGN HUTCH', 'revenue': 0.0}, {'customer': 'EL DESIGN', 'revenue': 0.0}, {'customer': 'STEPHANIE ERVIN INTERIORS', 'revenue': 0.0}, {'customer': 'CARISA INTERIOR DESIGN', 'revenue': 0.0}, {'customer': 'COAST LIGHTING', 'revenue': 0.0}, {'customer': 'UNCOMMON ROSE DESIGNS', 'revenue': 0.0}, {'customer': 'THE VIBE INTERIORS', 'revenue': 0.0}, {'customer': 'PFH DESIGNS LLC', 'revenue': 0.0}, {'customer': 'JAQUELINE DOWNS INTERIOR DESIGN', 'revenue': 0.0}, {'customer': 'DESIGN SQUARED', 'revenue': 0.0}, {'customer': 'LIGHTING FIRST - BONITA', 'revenue': 0.0}, {'customer': 'BEND LIGHTING', 'revenue': 0.0}, {'customer': 'LIGHTING BY DESIGN', 'revenue': 0.0}, {'customer': 'PINE LIGHTING LTD', 'revenue': 0.0}, {'customer': 'LIGHTING BY LAVONNE  LLC', 'revenue': 0.0}, {'customer': 'BALTIMORE DESIGN CENTER', 'revenue': 0.0}, {'customer': 'DESIGNER LIGHTING & FAN/DECOR', 'revenue': 0.0}, {'customer': 'LUMBER ONE HOME CENTER, INC.', 'revenue': 0.0}, {'customer': "HAGEN'S LIGHTING", 'revenue': 0.0}, {'customer': 'P&F LITES ECT. LLC', 'revenue': 0.0}, {'customer': 'UNIVERSAL LIGHTS', 'revenue': 0.0}, {'customer': 'WATSON & CO.', 'revenue': 0.0}, {'customer': 'ALLOWAY LIGHTING COMPANY', 'revenue': 0.0}, {'customer': 'BEAUTIFUL LIGHTS LLC', 'revenue': 0.0}, {'customer': 'CENTRAL BULB INC', 'revenue': 0.0}, {'customer': 'FIXTURE EXCHANGE, THE', 'revenue': 0.0}, {'customer': 'CAPITAL ELECTRIC', 'revenue': 0.0}, {'customer': 'IDLEWOOD ELECTRIC SUPPLY', 'revenue': 0.0}, {'customer': 'ROYCE COLLECTION INC', 'revenue': 0.0}, {'customer': 'EXCEL LIGHTING & ELECTRICAL', 'revenue': 0.0}, {'customer': 'UNION ELECTRIC LIGHTING - TORO', 'revenue': 0.0}, {'customer': 'IMAGINE MORE SERVICES CORP.', 'revenue': 0.0}, {'customer': 'JL DESIGNS', 'revenue': 0.0}, {'customer': 'BRADLEY ADCOCK DESIGNS INC', 'revenue': 0.0}, {'customer': 'BLISS LINENS WORLD LP', 'revenue': 0.0}, {'customer': 'WHITE ROOM DESIGN LLC', 'revenue': 0.0}, {'customer': 'CHRISTINE VROOM INTERIORS', 'revenue': 0.0}, {'customer': 'LIGHTING SOLUTIONS & DESIGN', 'revenue': 0.0}, {'customer': 'PATTERSON HOMES', 'revenue': 0.0}, {'customer': 'ALADDIN LIGHTING AND SUPPLY INC.', 'revenue': 0.0}, {'customer': 'ANDERSON DESIGN STUDIO, LLC', 'revenue': 0.0}, {'customer': 'NYE DESIGN LLC', 'revenue': 0.0}, {'customer': 'BAYLEE DEYON DESIGN LLC', 'revenue': 0.0}, {'customer': 'FONDE INTERIORS', 'revenue': 0.0}, {'customer': 'LAURA KEHOE DESIGN', 'revenue': 0.0}, {'customer': 'CLASSIC IMPORTS & DESIGN LLC', 'revenue': 0.0}, {'customer': 'LIGHT CENTER', 'revenue': 0.0}, {'customer': "MONTGOMERY'S", 'revenue': 0.0}, {'customer': 'SHARED TREASURES', 'revenue': 0.0}, {'customer': 'LJR DESIGN', 'revenue': 0.0}, {'customer': 'CRESPO DESIGN GROUP', 'revenue': 0.0}, {'customer': 'AWARD INTERIORS', 'revenue': 0.0}, {'customer': 'AUDREY CAMPBELL DESIGN', 'revenue': 0.0}, {'customer': 'BYBRITT DESIGN', 'revenue': 0.0}, {'customer': 'TRACI CONNELL INTERIORS', 'revenue': 0.0}, {'customer': 'HAMILTON INTERIORS', 'revenue': 0.0}, {'customer': 'AGAPE DESIGN GROUP', 'revenue': 0.0}, {'customer': 'ARTISTIC ELEMENTS', 'revenue': -1768.82}] | [{'item': '519273WB', 'desc': 'Flint 3 Light Multi-Drop Pendant', 'available': 45}] |
| 515155OL | Samal 21 Inch Pendant | SAMAL | 124,924.90 | 260 | — | 2026-6-28 | [{'customer': 'LUMENS LIGHT & LIVING', 'revenue': 8853.33}, {'customer': 'SOUTHERN LIGHTING INC', 'revenue': 8239.6}, {'customer': 'SHADES OF LIGHT', 'revenue': 8078.46}, {'customer': "PINE GROVE ELEC'L SPL INC", 'revenue': 6807.15}, {'customer': 'CARTWRIGHT LIGHTING', 'revenue': 6050.7}, {'customer': 'LIGHTING NEW YORK (INTERNET)', 'revenue': 6045.5}, {'customer': 'FEI  FERGUSON MAIN ACCOUNT', 'revenue': 5304.97}, {'customer': 'CREGGER COMPANY  INC', 'revenue': 5138.88}, {'customer': 'LOWCOUNTRY LIGHTING STUDIO LLC', 'revenue': 3371.52}, {'customer': 'LIGHTOLOGY LLC', 'revenue': 3367.75}, {'customer': 'LIGHTING EMPORIUM', 'revenue': 3145.05}, {'customer': 'DANIEL HOUSE CLUB', 'revenue': 2859.45}, {'customer': 'PARK LIGHTING', 'revenue': 2687.4}, {'customer': 'FUSION LIGHT AND DESIGN LLC', 'revenue': 2610.55}, {'customer': "BUTLER'S ELECTRIC", 'revenue': 2249.62}, {'customer': 'BRECHERS COMPANY', 'revenue': 2246.8}, {'customer': 'BEE RIDGE LIGHTING DESIGN', 'revenue': 1865.58}, {'customer': 'BLACK WHALE LIGHTING', 'revenue': 1832.33}, {'customer': 'IMAGINE MORE SERVICES CORP.', 'revenue': 1762.95}, {'customer': 'CAROLINA LANTERNS & ACCS', 'revenue': 1730.08}, {'customer': 'REVIVAL LIGHTING', 'revenue': 1707.75}, {'customer': 'COASTAL LTG SUPPLY/WILMIN', 'revenue': 1695.66}, {'customer': 'HOBRECHT LIGHTING CO INC', 'revenue': 1652.55}, {'customer': 'MAPLE RIDGE LIGHTING, INC. dba', 'revenue': 1652.55}, {'customer': 'GARBE INDUSTRIES INC  TU', 'revenue': 1630.45}, {'customer': 'SISTER LIGHTING dba', 'revenue': 1572.85}, {'customer': 'SUN LIGHTING', 'revenue': 1501.95}, {'customer': 'BEAUTIFUL THINGS LIGHTING', 'revenue': 1501.95}, {'customer': 'WATTS CURRENT', 'revenue': 1437.0}, {'customer': 'PLUMBING DISTRIBUTORS  INC', 'revenue': 1332.64}, {'customer': 'LIGHT BY ALEXANDRIA', 'revenue': 1187.08}, {'customer': 'ULTRA DESIGN CENTER LLC', 'revenue': 1101.7}, {'customer': 'HYDROLOGIC CORPORATE', 'revenue': 1054.0}, {'customer': 'BUILD.COM', 'revenue': 1016.5}, {'customer': 'BISONOFFICE LLC', 'revenue': 1006.0}, {'customer': 'WAYFAIR LLC', 'revenue': 1001.3}, {'customer': 'DOMINION ELECTRIC SUPPLY DBA BORDER STATES', 'revenue': 952.09}, {'customer': 'VALLEY LGT GALLERY', 'revenue': 862.2}, {'customer': 'M & M LIGHTING LP', 'revenue': 782.5}, {'customer': 'KENDALL ELECTRIC INC', 'revenue': 766.5}, {'customer': 'OLD WORLD STONE IMPORTS', 'revenue': 661.25}, {'customer': 'STOKES ELECTRIC', 'revenue': 640.74}, {'customer': 'FOREST HILL LIGHTING', 'revenue': 621.86}, {'customer': "RICHARD'S LIGHTING", 'revenue': 621.86}, {'customer': 'CAPITAL ELECTRIC', 'revenue': 621.86}, {'customer': 'LIFESTYLES STORES INC', 'revenue': 606.05}, {'customer': 'LIGHT CENTER', 'revenue': 606.05}, {'customer': 'ONE SIDE DOOR', 'revenue': 565.22}, {'customer': "AARON'S SUPPLY  INC", 'revenue': 565.22}, {'customer': 'CAMINITI ASSOCIATE  INC  ILL', 'revenue': 565.22}, {'customer': 'CARRINGTON LIGHTING', 'revenue': 553.35}, {'customer': "HINKLEY'S LTG FACTORY", 'revenue': 543.0}, {'customer': 'FIRST COAST LIGHTING AND FAN', 'revenue': 543.0}, {'customer': 'GRAHAMS LIGHTING INC FRANKLI', 'revenue': 542.81}, {'customer': 'LIGHTING DESIGN COMPANY', 'revenue': 527.0}, {'customer': 'SUNBELT FANS & LTG LAUREL', 'revenue': 527.0}, {'customer': 'LIGHT SOURCE LIGHTING', 'revenue': 527.0}, {'customer': 'BELAMI, INC / 1STOP LIGHTING', 'revenue': 511.19}, {'customer': 'KALCO MARKETING CRM', 'revenue': 479.0}, {'customer': 'IDLEWOOD ELECTRIC SUPPLY', 'revenue': 479.0}, {'customer': 'COAST LIGHTING', 'revenue': 479.0}, {'customer': "CAROL'S LIGHTING", 'revenue': 479.0}, {'customer': 'MUSKA LIGHTING CENTER', 'revenue': 479.0}, {'customer': 'RIVERSIDE LIGHTING', 'revenue': 479.0}, {'customer': 'NOVA LIGHTING', 'revenue': 474.3}, {'customer': 'GOING GROUP  LLC  THE', 'revenue': 443.07}, {'customer': 'VP SUPPLY CORP', 'revenue': 342.55}, {'customer': 'LEE SUPPLY CORP', 'revenue': 239.5}, {'customer': 'EUROPEAN CUSTOM LIGHTING', 'revenue': 239.5}, {'customer': 'ROBINSON LIGHTING LTD / PLYMOU', 'revenue': 217.2}, {'customer': 'PURPOSE INTERIORS', 'revenue': 82.21}, {'customer': 'AURORA LIGHTING & DESIGN', 'revenue': 0.0}, {'customer': 'LESSMAN ELECTRIC SUPPLY CO. INC.', 'revenue': 0.0}, {'customer': 'LINDSEY GLASS', 'revenue': 0.0}, {'customer': 'KALCO LIGHTING SHOWROOM\\D', 'revenue': 0.0}, {'customer': 'BERKELEY LIGHTING COMPANY', 'revenue': 0.0}, {'customer': 'LIGHT HOUSE  THE   HARLINGEN', 'revenue': 0.0}, {'customer': 'WILSON COMPANY-KANSAS', 'revenue': 0.0}, {'customer': 'HUNZICKER BROTHERS INC', 'revenue': 0.0}, {'customer': 'NOTOCO INDUSTRIES', 'revenue': 0.0}, {'customer': 'RE-LIGHTING INC', 'revenue': 0.0}, {'customer': 'SUPREME LTG & ELEC', 'revenue': 0.0}, {'customer': 'LIGHT INNOVATIONS', 'revenue': 0.0}, {'customer': 'SUPER LITE LIGHTING LTD', 'revenue': 0.0}, {'customer': 'SOUTH DADE LIGHTING INC\\M', 'revenue': 0.0}, {'customer': 'ROCKINGHAM ELEC. SUPPLY', 'revenue': 0.0}, {'customer': 'LIGHT GALLERY PLUS', 'revenue': 0.0}, {'customer': 'BRAND LIGHTING', 'revenue': 0.0}, {'customer': 'HOUSE OF LIGHTS INC', 'revenue': 0.0}, {'customer': 'CONNECTICUT LTG CENTER', 'revenue': 0.0}, {'customer': 'DULLES ELECTRIC & SUPPLY', 'revenue': 0.0}, {'customer': 'SALTBOX THE', 'revenue': 0.0}, {'customer': 'AVON CLOCK & LIGHTING', 'revenue': 0.0}, {'customer': 'CARAVELLE LIGHTING INC', 'revenue': 0.0}, {'customer': 'LIGHTHOUSE INC THE', 'revenue': 0.0}, {'customer': 'LIGHTING FIRST', 'revenue': 0.0}, {'customer': 'EFIRDS INTERIORS', 'revenue': 0.0}, {'customer': 'RENSENHOUSE OF LIGHTS', 'revenue': 0.0}, {'customer': 'WILSON LIGHTING- NAPLES', 'revenue': 0.0}, {'customer': "HORTON'S OF LA GRANGE", 'revenue': 0.0}, {'customer': 'Lighting Design Center', 'revenue': 0.0}, {'customer': "ARMSTRONG'S SUPPLY CO., INC.", 'revenue': 0.0}, {'customer': 'BESCO ELECTRIC SUPPLY CO', 'revenue': 0.0}, {'customer': 'MCLAREN LIGHTING', 'revenue': 0.0}, {'customer': 'KILOHANA LIGHTING/LIHUE', 'revenue': 0.0}, {'customer': 'HOUSE OF LAMPS & SHADES', 'revenue': 0.0}, {'customer': 'LIGHTSTYLE OF ORLANDO', 'revenue': 0.0}, {'customer': 'COLONIAL ELECTRIC SUPPLY', 'revenue': 0.0}, {'customer': 'WISEWAY SUPPLY INC', 'revenue': 0.0}, {'customer': 'METRO ELECTRIC', 'revenue': 0.0}, {'customer': 'LIGHTSTYLES', 'revenue': 0.0}, {'customer': 'FORT WORTH LIGHTING', 'revenue': 0.0}, {'customer': 'FIXTURE THIS INC', 'revenue': 0.0}, {'customer': 'FILAMENT LIGHTING', 'revenue': 0.0}, {'customer': '1-800-MY-LAMPS', 'revenue': 0.0}, {'customer': 'LIGHTING BY FOX LLC', 'revenue': 0.0}, {'customer': 'URBAN LIGHTS', 'revenue': 0.0}, {'customer': 'LBX LIGHTING INC', 'revenue': 0.0}, {'customer': 'CAPITOL LIGHTING / 1-800LIGHTI', 'revenue': 0.0}, {'customer': 'LIGHTING FIRST - BONITA', 'revenue': 0.0}, {'customer': 'ROBINSON LIGHTING LTD.', 'revenue': 0.0}, {'customer': 'MONTREAL LIGHTING & HARDWARE,', 'revenue': 0.0}, {'customer': 'PINE LIGHTING LTD', 'revenue': 0.0}, {'customer': 'NORTHWEST ELECTRICAL SUPPLY', 'revenue': 0.0}, {'customer': 'DESIGNER LIGHTING & FAN/DECOR', 'revenue': 0.0}, {'customer': 'MAGNOLIA LIGHTING, INC.', 'revenue': 0.0}, {'customer': 'PIONEER LIGHTING  INC', 'revenue': 0.0}, {'customer': 'CONSTRUCTION RESOURCES COMPANY LLC', 'revenue': 0.0}, {'customer': 'LIGHTS & MORE / TAMPA', 'revenue': 0.0}, {'customer': 'CATES LIGHTING AT ELEMENTS OF', 'revenue': 0.0}, {'customer': 'LIGHTING FIRST / FT. MYERS', 'revenue': 0.0}, {'customer': 'FORESIGHT LIGHTING (DO NOT USE)', 'revenue': 0.0}, {'customer': 'LIGHTING FACTORY OUTLET', 'revenue': 0.0}, {'customer': 'INSIDE OUT LIGHTING & DECOR', 'revenue': 0.0}, {'customer': 'ELAN STUDIO LIGHTING', 'revenue': 0.0}, {'customer': 'QUINN WHOLESALE DBA', 'revenue': 0.0}, {'customer': 'CRIMSON DESIGN GROUP', 'revenue': 0.0}, {'customer': '18 SETENTA GALLERIA', 'revenue': 0.0}, {'customer': 'GARBES LIGHTING', 'revenue': 0.0}, {'customer': 'LEEWAL LLC', 'revenue': 0.0}, {'customer': 'GW KEETER LIGHTING&HOME DECOR', 'revenue': 0.0}, {'customer': 'DE LAVENNE DESIGN', 'revenue': 0.0}, {'customer': 'SAVE MORE PLUMBING & LIGHTING', 'revenue': 0.0}, {'customer': 'INSPIRED INTERIORS', 'revenue': 0.0}, {'customer': 'BEAUTIFUL INTERIORS DESIGN GROUP', 'revenue': 0.0}, {'customer': 'EAST INDIES TRADING DBA WEST HOME COLLECTION', 'revenue': 0.0}] | [{'item': '515145OL', 'desc': 'Samal 21 in Pendant', 'available': 26}, {'item': '515141OL', 'desc': 'Samal 12 in Flush Mount', 'available': 20}, {'item': '515156OL', 'desc': 'Samal 25 Inch Pendant', 'available': 12}] |
| 030257-038 | Glacier 60 Inch LED Round Pendant | COL185 | 90,966.21 | 29 | — | 2026-7-7 | [{'customer': 'LIGHTING INC', 'revenue': 15980.9}, {'customer': 'B. COLLECTIVE CO.', 'revenue': 12235.0}, {'customer': 'LIGHTING NEW YORK (INTERNET)', 'revenue': 7680.8}, {'customer': 'DOLAN NORTHWEST LLC  PORTLAND', 'revenue': 6881.4}, {'customer': 'FANWERKS & LIGHTING INC (HOLD)', 'revenue': 4206.0}, {'customer': 'RAINBOW LIGHTING II LLC', 'revenue': 4206.0}, {'customer': 'NAPLES LIGHTING & FAN DEPOT', 'revenue': 4206.0}, {'customer': 'FEI  FERGUSON MAIN ACCOUNT', 'revenue': 3995.7}, {'customer': 'EFIRDS INTERIORS', 'revenue': 3823.0}, {'customer': 'VENICE LIGHTING COMPANY', 'revenue': 3823.0}, {'customer': 'CLIVE DANIEL HOME', 'revenue': 3823.0}, {'customer': 'COAST LIGHTING', 'revenue': 3823.0}, {'customer': 'ELEGANTE INTERIORS & DESIGN LLC', 'revenue': 3823.0}, {'customer': 'BELAMI, INC / 1STOP LIGHTING', 'revenue': 3708.31}, {'customer': 'DESIGNER LIGHTING & FAN/DECOR', 'revenue': 3685.1}, {'customer': 'HYE LIGHTING CO INC', 'revenue': 3154.5}, {'customer': 'LBX LIGHTING INC', 'revenue': 1911.5}, {'customer': 'CAPITOL LIGHTING--E. HANOVER', 'revenue': 0.0}, {'customer': 'CARTWRIGHT LIGHTING', 'revenue': 0.0}, {'customer': 'ONE STOP LIGHTING', 'revenue': 0.0}, {'customer': 'TEXAS BRIGHT IDEAS INC', 'revenue': 0.0}, {'customer': 'HERALD WHOLESALE', 'revenue': 0.0}, {'customer': 'FIXTURE EXCHANGE, THE', 'revenue': 0.0}, {'customer': 'BEAUTIFUL THINGS LIGHTING', 'revenue': 0.0}, {'customer': 'QUALITY LIGHTING/DELRAY', 'revenue': 0.0}, {'customer': 'UNIVERSAL LIGHTS', 'revenue': 0.0}, {'customer': 'Lighting Design Center', 'revenue': 0.0}, {'customer': 'YALE ELECTRIC SUPPLY', 'revenue': 0.0}, {'customer': 'THE LIGHT HOUSE', 'revenue': 0.0}, {'customer': 'LIGHTING PALACE/BROOKLYN', 'revenue': 0.0}, {'customer': 'MADISON LIGHTING LTD', 'revenue': 0.0}, {'customer': 'TALLAHASSEE LIGHTING FAN', 'revenue': 0.0}, {'customer': 'BUILD.COM', 'revenue': 0.0}, {'customer': 'DESERT LIGHTING SOLUTIONS', 'revenue': 0.0}, {'customer': 'MATCHEZ INTERNATIONALDBA', 'revenue': 0.0}, {'customer': 'BEBBER PROPERTIES INC dba', 'revenue': 0.0}, {'customer': 'GOING GROUP  LLC  THE', 'revenue': 0.0}, {'customer': 'AREZZO DESIGN GROUP', 'revenue': 0.0}, {'customer': 'EUROPEAN CUSTOM LIGHTING', 'revenue': 0.0}, {'customer': 'LIGHTOLOGY LLC', 'revenue': 0.0}, {'customer': 'LIGHTING BOUTIQUE LLC', 'revenue': 0.0}, {'customer': 'CASA BELLA DESIGN & CONSTRUCTI', 'revenue': 0.0}, {'customer': 'LIGHT BULBS UNLIMITED BOCA RA', 'revenue': 0.0}, {'customer': 'LUMINOUS TRENDS DBA MODERN LUXURY', 'revenue': 0.0}, {'customer': 'NORTHWEST ELECTRICAL SUPPLY', 'revenue': 0.0}, {'customer': 'ELECTRIC OUTLET INC', 'revenue': 0.0}, {'customer': 'CONSUMERS LIGHTING AND LAMPS L', 'revenue': 0.0}, {'customer': 'LIGHTOPIA, LLC', 'revenue': 0.0}, {'customer': 'DESIGN HOUSE  INC  THE', 'revenue': 0.0}, {'customer': 'PARADISE LIGHTING', 'revenue': 0.0}, {'customer': 'LAMP SHOP OF NAPLES COMPANY', 'revenue': 0.0}, {'customer': 'LE GROUPE MULTI LUMINAIRE', 'revenue': 0.0}, {'customer': "SCHOENER'S INTERIORS  LLC", 'revenue': 0.0}, {'customer': 'FARADGI DESIGNS INC DBA CHIC H', 'revenue': 0.0}, {'customer': 'CORNELSON DECORATING INC', 'revenue': 0.0}, {'customer': 'ROYCE COLLECTION INC', 'revenue': 0.0}, {'customer': 'EXCEL LIGHTING & ELECTRICAL', 'revenue': 0.0}, {'customer': 'MID VALLEY LIGHTING INC.', 'revenue': 0.0}, {'customer': 'BILL RAY & ASSOCIATES', 'revenue': 0.0}, {'customer': 'FLA LIGHTING  INC', 'revenue': 0.0}, {'customer': 'CORDREY COLLECTION', 'revenue': 0.0}, {'customer': 'LUXE LIFESTYLES NYC', 'revenue': 0.0}, {'customer': 'PATTI DUPREE FURNITURE', 'revenue': 0.0}, {'customer': 'ARTISTIC ELEMENTS', 'revenue': 0.0}, {'customer': "LANDRY'S DEVELOPMENT INC", 'revenue': 0.0}, {'customer': 'ILLUMINA LLC', 'revenue': 0.0}, {'customer': 'DIVINE INTERIORS', 'revenue': 0.0}, {'customer': 'NEIMAN MARCUS', 'revenue': 0.0}, {'customer': 'INTERNATIONAL DESIGN SOURCE', 'revenue': 0.0}, {'customer': 'BISONOFFICE LLC', 'revenue': 0.0}, {'customer': 'LIGHT UP YOUR LIFE', 'revenue': 0.0}, {'customer': 'DECOR HOME CENTER', 'revenue': 0.0}, {'customer': 'DMS SALES INC.', 'revenue': 0.0}, {'customer': 'WHITE ROOM DESIGN LLC', 'revenue': 0.0}, {'customer': 'LIGHTING SOLUTIONS & DESIGN', 'revenue': 0.0}, {'customer': 'INTERIOR OBSESSION', 'revenue': 0.0}, {'customer': 'LEVEL DECORATIONS INC.', 'revenue': 0.0}, {'customer': 'Cash Customer', 'revenue': 0.0}, {'customer': 'KALCO NON A/R CASH', 'revenue': 0.0}, {'customer': 'GARBE INDUSTRIES INC  TU', 'revenue': 0.0}, {'customer': 'WILSON COMPANY-KANSAS', 'revenue': 0.0}, {'customer': "CAROL'S LIGHTING", 'revenue': 0.0}, {'customer': 'VALLEY LGT GALLERY', 'revenue': 0.0}, {'customer': 'LANDO LIGHTING INC', 'revenue': 0.0}, {'customer': 'LAMPS PLUS', 'revenue': 0.0}, {'customer': 'PINE TREE LIGHTING', 'revenue': 0.0}, {'customer': 'LIGHTING ETC', 'revenue': 0.0}, {'customer': "HINKLEY'S LTG FACTORY", 'revenue': 0.0}, {'customer': 'NORTHERN LIGHTING WESTERV', 'revenue': 0.0}, {'customer': 'ASHJIAN LIGHTING', 'revenue': 0.0}, {'customer': 'SUN LIGHTING', 'revenue': 0.0}, {'customer': 'KENDALL ELECTRIC INC', 'revenue': 0.0}, {'customer': 'LITTMAN BROTHERS BROTHERS', 'revenue': 0.0}, {'customer': 'DOMINION ELECTRIC SUPPLY DBA BORDER STATES', 'revenue': 0.0}, {'customer': 'FANWORLD', 'revenue': 0.0}] | [{'item': '030220-010', 'desc': 'Glacier LED ADA Wall Sconce', 'available': 27}, {'item': '030220-184', 'desc': 'Glacier 12-in (8-watt) LED Black Nickel Wall Sconce', 'available': 25}, {'item': '030250-184', 'desc': 'Glacier 42-in (40-watt) LED Black Nickel Wave Linear Chandelier', 'available': 19}, {'item': '030210-184', 'desc': 'Glacier 10-in (26-watt) LED Black Nickel Chandelier', 'available': 19}, {'item': '030260-184', 'desc': 'Glacier 48-in (108-watt) LED Black Nickel Linear Chandelier', 'available': 18}, {'item': '030258-184', 'desc': 'Glacier 60-in (60-watt) LED Black Nickel Wave Linear Chandelier', 'available': 16}, {'item': '030250-038', 'desc': 'Glacier 42 Inch LED Wave Island', 'available': 14}, {'item': '030233-038', 'desc': 'Glacier 32 Inch LED ADA Bath', 'available': 13}, {'item': '030258-038', 'desc': 'Glacier 60 Inch LED Wave Island', 'available': 13}, {'item': '030253-010', 'desc': 'Glacier 20 Inch LED Round Pendant', 'available': 12}, {'item': '030231-038', 'desc': 'Glacier 18 Inch LED ADA Bath', 'available': 12}, {'item': '030255-184', 'desc': 'Glacier 32-in (94-watt) LED Black Nickel Chandelier', 'available': 9}, {'item': '030230-010', 'desc': 'Glacier 12 Inch LED ADA Bath', 'available': 9}, {'item': '030260-038', 'desc': 'Glacier 48 Inch LED Island', 'available': 9}, {'item': '030255-010', 'desc': 'Glacier 32 Inch Round LED Pendant', 'available': 8}, {'item': '030252-038', 'desc': 'Glacier 36 Inch LED Rectangular Island', 'available': 8}, {'item': '030253-184', 'desc': 'Glacier 20-in (58-watt) LED Black Nickel Chandelier', 'available': 7}, {'item': '030251-038', 'desc': 'Glacier 26 Inch Rectangular LE', 'available': 7}, {'item': '030259-010', 'desc': 'Glacier 36 Inch Extra Large LED Foyer', 'available': 6}, {'item': '030256-038', 'desc': 'Glacier 25 + 32 Inch 2 Tier LED Round Pendant', 'available': 6}, {'item': '030234-010', 'desc': 'Glacier 38 Inch LED ADA Bath', 'available': 6}, {'item': '030257-010', 'desc': 'Glacier 60 Inch LED Round Pendant', 'available': 6}, {'item': '030210-038', 'desc': 'Glacier 10 Inch LED Mini Pendant', 'available': 3}, {'item': '030254-038', 'desc': 'Glacier 25 Inch LED Round Pendant', 'available': 2}, {'item': '030232-010', 'desc': 'Glacier 24 Inch LED ADA Bath', 'available': 1}] |
| 519221WB | Flint 1 Light Led  Convertible Wall Sconce/Mini Pendant | FLINT | 86,699.12 | 351 | — | 2026-6-12 | [{'customer': 'LUMENS LIGHT & LIVING', 'revenue': 10564.65}, {'customer': 'WAYFAIR LLC', 'revenue': 8597.07}, {'customer': 'FEI  FERGUSON MAIN ACCOUNT', 'revenue': 7852.77}, {'customer': 'LIGHTOLOGY LLC', 'revenue': 7113.22}, {'customer': 'VALLEY LGT GALLERY', 'revenue': 4819.14}, {'customer': 'HYE LIGHTING CO INC', 'revenue': 4335.5}, {'customer': 'LIGHTING NEW YORK (INTERNET)', 'revenue': 3506.4}, {'customer': 'LIGHTOPIA, LLC', 'revenue': 2585.4}, {'customer': 'IDLEWOOD ELECTRIC SUPPLY', 'revenue': 2308.9}, {'customer': 'BUILD.COM', 'revenue': 2022.02}, {'customer': "WILKINSON'S HOUSE OF LTS", 'revenue': 1992.0}, {'customer': 'GRAHAMS LIGHTING INC FRANKLI', 'revenue': 1832.54}, {'customer': 'ROBINSON LIGHTING LTD / PLYMOU', 'revenue': 1415.0}, {'customer': 'LIGHTING DESIGN COMPANY', 'revenue': 1303.9}, {'customer': 'LAMPS PLUS', 'revenue': 1212.3}, {'customer': 'RAINBOW LIGHTING II LLC', 'revenue': 1167.24}, {'customer': 'SUN LIGHTING', 'revenue': 1128.2}, {'customer': 'LIGHTING WORLD DECORATOR', 'revenue': 1035.84}, {'customer': 'ATELIER MAISON & CO', 'revenue': 1020.58}, {'customer': 'LIGHTING SUPERSTORE', 'revenue': 986.14}, {'customer': 'LEE SUPPLY CORP', 'revenue': 961.14}, {'customer': "BUTLER'S ELECTRIC", 'revenue': 945.44}, {'customer': 'PREMIER LIGHTING', 'revenue': 945.3}, {'customer': 'WASATCH LIGHTING', 'revenue': 797.0}, {'customer': 'NOVA LIGHTING', 'revenue': 790.35}, {'customer': 'GEORGIA LIGHTING', 'revenue': 749.49}, {'customer': 'INSIDE SOURCE', 'revenue': 650.9}, {'customer': 'FUSION LIGHT AND DESIGN LLC', 'revenue': 630.2}, {'customer': 'LUMBER ONE HOME CENTER, INC.', 'revenue': 630.2}, {'customer': 'CAPITOL LIGHTING / 1-800LIGHTI', 'revenue': 616.5}, {'customer': 'LIGHTING INC', 'revenue': 602.8}, {'customer': "HINKLEY'S LTG FACTORY", 'revenue': 572.7}, {'customer': 'THE LIGHT HOUSE', 'revenue': 572.7}, {'customer': 'KENDALL ELECTRIC INC', 'revenue': 566.0}, {'customer': 'DANIEL HOUSE CLUB', 'revenue': 564.1}, {'customer': 'LIGHT LAB DESIGN', 'revenue': 557.76}, {'customer': 'BELAMI, INC / 1STOP LIGHTING', 'revenue': 549.02}, {'customer': 'INDIANA LIGHTING CENTER', 'revenue': 548.0}, {'customer': 'HAUS APPEAL LLC', 'revenue': 548.0}, {'customer': 'DESIGNER LIGHTING & FAN/DECOR', 'revenue': 516.48}, {'customer': 'LIGHTING ETC', 'revenue': 498.0}, {'customer': 'LIGHTING FIRST / FT. MYERS', 'revenue': 498.0}, {'customer': 'NEIMAN MARCUS', 'revenue': 498.0}, {'customer': 'LIGHTING WAREHOUSE', 'revenue': 424.7}, {'customer': 'CAPITOL LIGHTING PARAMUS', 'revenue': 373.5}, {'customer': 'GROSS LIGHTING & HOME', 'revenue': 333.94}, {'customer': 'DOMINION ELECTRIC SUPPLY DBA BORDER STATES', 'revenue': 333.94}, {'customer': 'INLINE ELECTRIC SUPPLY CO', 'revenue': 333.94}, {'customer': 'KRELL LIGHTING', 'revenue': 293.82}, {'customer': 'IMAGINE MORE SERVICES CORP.', 'revenue': 286.35}, {'customer': 'MONTREAL LIGHTING & HARDWARE,', 'revenue': 283.0}, {'customer': 'LUXUR LIGHTING', 'revenue': 274.0}, {'customer': 'THE JARRELL COMPANY', 'revenue': 274.0}, {'customer': 'DEMENT LIGHTING', 'revenue': 274.0}, {'customer': 'RIVERSIDE LIGHTING', 'revenue': 249.0}, {'customer': 'RAY ELECTRIC', 'revenue': 236.55}, {'customer': 'CAPITOL LIGHTING--E. HANOVER', 'revenue': 205.5}, {'customer': 'GROSS ELECTRIC', 'revenue': 161.85}, {'customer': 'COBURN SUPPLY COMPANY', 'revenue': 141.5}, {'customer': 'MINNESOTA LIGHTING, FIREPLACE', 'revenue': 137.0}, {'customer': 'MI CASA LIGHTING AND FAN', 'revenue': 137.0}, {'customer': 'DHILLON LIGHTING', 'revenue': 124.5}, {'customer': 'DEKKER LIGHTING', 'revenue': 124.5}, {'customer': 'LEILI DESIGN STUDIO', 'revenue': 44.82}, {'customer': 'J H LARSON COMPANY', 'revenue': 44.82}, {'customer': 'MST LIGHTING INC.', 'revenue': 0.0}, {'customer': 'LIGHTING FACTORY OUTLET', 'revenue': 0.0}, {'customer': '1-800-MY-LAMPS', 'revenue': 0.0}, {'customer': 'MAPLE RIDGE LIGHTING, INC. dba', 'revenue': 0.0}, {'customer': 'ROBINSON LIGHTING LTD.', 'revenue': 0.0}, {'customer': 'JACKSON LIGHTING SUPPLY', 'revenue': 0.0}, {'customer': 'UNIVERSAL LAMP', 'revenue': 0.0}, {'customer': 'SOUTHERN LIGHTING INC', 'revenue': 0.0}, {'customer': 'ARYA GROUP INC', 'revenue': 0.0}, {'customer': 'KITCHEN SOCIETY', 'revenue': 0.0}, {'customer': 'SABRINA ROSE INTERIORS', 'revenue': 0.0}, {'customer': 'MORGANTE WILSON ARCHITECTS', 'revenue': 0.0}, {'customer': 'TREVOR CAMERON DESIGNS', 'revenue': 0.0}, {'customer': 'LAMB HOME DESIGN', 'revenue': 0.0}, {'customer': 'IMPERIO HOME', 'revenue': 0.0}, {'customer': 'GOING GROUP  LLC  THE', 'revenue': 0.0}, {'customer': 'MUSKA LIGHTING CENTER', 'revenue': 0.0}, {'customer': 'BIANCA SPINAZZOLA', 'revenue': 0.0}, {'customer': 'CARIBE SALES AGENCIES, INC.', 'revenue': 0.0}, {'customer': 'URBAN LIGHTS', 'revenue': 0.0}, {'customer': 'ASHJIAN LIGHTING', 'revenue': 0.0}, {'customer': 'LIGHTING FIRST - BONITA', 'revenue': 0.0}, {'customer': 'CENTRAL BULB INC', 'revenue': 0.0}] | [{'item': '519273WB', 'desc': 'Flint 3 Light Multi-Drop Pendant', 'available': 45}] |
| 505820OL | Roxy 2 Light ADA Sconce | ROXY | 63,293.97 | 566 | — | 2026-6-28 | [{'customer': 'SHADES OF LIGHT', 'revenue': 18087.32}, {'customer': 'WAYFAIR LLC', 'revenue': 5692.92}, {'customer': 'BUILD.COM', 'revenue': 4009.0}, {'customer': 'FEI  FERGUSON MAIN ACCOUNT', 'revenue': 2846.01}, {'customer': 'DESIGNER LIGHTING & FAN/DECOR', 'revenue': 2672.2}, {'customer': 'LUMENS LIGHT & LIVING', 'revenue': 2330.16}, {'customer': 'LIGHTING NEW YORK (INTERNET)', 'revenue': 2279.16}, {'customer': 'BISONOFFICE LLC', 'revenue': 2104.8}, {'customer': 'LIGHTOPIA, LLC', 'revenue': 1395.2}, {'customer': 'LIGHTING WORLD DECORATOR', 'revenue': 1303.4}, {'customer': 'CAPITOL LIGHTING / 1-800LIGHTI', 'revenue': 1113.6}, {'customer': 'ELEMENTS AT HOME', 'revenue': 1008.0}, {'customer': 'LIGHTOLOGY LLC', 'revenue': 881.6}, {'customer': 'HOUZZ SHOP LLC', 'revenue': 851.2}, {'customer': 'TALLAHASSEE LIGHTING FAN', 'revenue': 822.96}, {'customer': 'LIGHTING ETC', 'revenue': 672.0}, {'customer': 'CONNECTICUT LTG CENTER', 'revenue': 672.0}, {'customer': "HORTON'S OF LA GRANGE", 'revenue': 634.4}, {'customer': 'HAUS APPEAL LLC', 'revenue': 627.2}, {'customer': 'HOME LIGHTING OF PA', 'revenue': 604.16}, {'customer': 'CAPITOL LIGHTING--E. HANOVER', 'revenue': 596.0}, {'customer': 'SUN LIGHTING', 'revenue': 570.4}, {'customer': 'SHALLOTTE ELECTRIC STORES', 'revenue': 556.96}, {'customer': 'SISTER LIGHTING dba', 'revenue': 512.0}, {'customer': 'GOING GROUP  LLC  THE', 'revenue': 505.12}, {'customer': 'LIGHTSTYLE OF ORLANDO', 'revenue': 496.0}, {'customer': 'LAMPS EXPO/LAMPCLICK.COM', 'revenue': 448.0}, {'customer': 'IDLEWOOD ELECTRIC SUPPLY', 'revenue': 448.0}, {'customer': 'CREGGER COMPANY  INC', 'revenue': 438.96}, {'customer': 'CAPITOL LIGHTING BOCA RATON', 'revenue': 428.0}, {'customer': '1-800-MY-LAMPS', 'revenue': 380.0}, {'customer': 'TIDEWATER LIGHTING AND DESIGN', 'revenue': 357.32}, {'customer': 'VENICE LIGHTING COMPANY', 'revenue': 336.0}, {'customer': 'BELAMI, INC / 1STOP LIGHTING', 'revenue': 325.92}, {'customer': 'STOKES ELECTRIC', 'revenue': 302.08}, {'customer': 'MANASQUAN LIGHTING', 'revenue': 292.64}, {'customer': 'SALTBOX THE', 'revenue': 292.64}, {'customer': 'DANIEL HOUSE CLUB', 'revenue': 285.2}, {'customer': 'CRESCENT LIGHITNG SUPPLY', 'revenue': 285.2}, {'customer': 'CAMINITI ASSOCIATE  INC  ILL', 'revenue': 285.2}, {'customer': 'LIFESTYLES STORES INC', 'revenue': 285.2}, {'customer': 'FRANKLIN LIGHTING INC', 'revenue': 264.32}, {'customer': 'CHARLES RINEK', 'revenue': 264.32}, {'customer': 'N&S ELECTRIC SUPPLY  INC', 'revenue': 264.32}, {'customer': 'LIGHTING FIRST - BONITA', 'revenue': 264.32}, {'customer': 'IMAGINE MORE SERVICES CORP.', 'revenue': 257.6}, {'customer': 'READ LIGHTING', 'revenue': 256.0}, {'customer': 'BRECHERS COMPANY', 'revenue': 248.0}, {'customer': 'PINE LIGHTING LTD', 'revenue': 240.8}, {'customer': 'LIGHT GALLERY PLUS', 'revenue': 240.8}, {'customer': 'ALL PHASE/TRAVERSE CITY', 'revenue': 224.0}, {'customer': 'FORT WORTH LIGHTING', 'revenue': 224.0}, {'customer': 'ROBINSON LIGHTING LTD.', 'revenue': 224.0}, {'customer': '123STORES INC', 'revenue': 207.2}, {'customer': 'LAMPS PLUS', 'revenue': 201.6}, {'customer': 'LANDO LIGHTING INC', 'revenue': 201.6}, {'customer': 'M & M LIGHTING LP', 'revenue': 192.0}, {'customer': 'DEKKER LIGHTING', 'revenue': 132.16}, {'customer': 'NAPLES LIGHTING & FAN DEPOT', 'revenue': 128.0}, {'customer': 'CLEVELAND LIGHTING CENTER LTD', 'revenue': 124.0}, {'customer': 'PROGRESSIVE LIGHTING', 'revenue': 100.8}, {'customer': 'KALCO NON A/R CASH', 'revenue': 0.0}, {'customer': 'SHOWCASE LIGHTING / LAREDO', 'revenue': 0.0}, {'customer': "WILKINSON'S HOUSE OF LTS", 'revenue': 0.0}, {'customer': 'PHILLIPS LIGHTING & HOME', 'revenue': 0.0}, {'customer': 'LIGHTS N SUCH', 'revenue': 0.0}, {'customer': 'LIGHTING INC', 'revenue': 0.0}, {'customer': 'NOTOCO INDUSTRIES', 'revenue': 0.0}, {'customer': 'SOUTHERN LIGHTING INC', 'revenue': 0.0}, {'customer': 'UNIVERSAL LAMP', 'revenue': 0.0}, {'customer': 'LIGHTHOUSE (THE)', 'revenue': 0.0}, {'customer': 'RAY ELECTRIC', 'revenue': 0.0}, {'customer': 'ASHJIAN LIGHTING', 'revenue': 0.0}, {'customer': 'DE LIGHT VILLE INC', 'revenue': 0.0}, {'customer': 'LITTMAN BROTHERS BROTHERS', 'revenue': 0.0}, {'customer': 'DOMINION ELECTRIC SUPPLY DBA BORDER STATES', 'revenue': 0.0}, {'customer': 'HOUSE OF LIGHTS INC', 'revenue': 0.0}, {'customer': 'LIGHTING EFX INC', 'revenue': 0.0}, {'customer': 'LIGHTSTYLES INC', 'revenue': 0.0}, {'customer': 'DIAL ELECTRIC SUPPLY CO.', 'revenue': 0.0}, {'customer': 'RENSENHOUSE OF LIGHTS', 'revenue': 0.0}, {'customer': 'BURR RIDGE LIGHTING & DESIGN C', 'revenue': 0.0}, {'customer': 'WILSON LIGHTING CO., INC / N.', 'revenue': 0.0}, {'customer': 'LIGHT SOURCE LIGHTING', 'revenue': 0.0}, {'customer': 'KILOHANA LIGHTING/LIHUE', 'revenue': 0.0}, {'customer': 'OCEAN PACIFIC LIGHTING', 'revenue': 0.0}, {'customer': 'LIGHTING DESIGN COMPANY', 'revenue': 0.0}, {'customer': 'LIGHTSTYLES', 'revenue': 0.0}, {'customer': 'WALNUT CREEK LIGHTING', 'revenue': 0.0}, {'customer': 'CAROLINA LANTERNS & ACCS', 'revenue': 0.0}, {'customer': "CHRISTIE'S LTG GALLERY", 'revenue': 0.0}, {'customer': 'LEGEND LIGHTING INC.', 'revenue': 0.0}, {'customer': 'STRAIT FLOORS  INC', 'revenue': 0.0}, {'customer': 'NORTHWEST ELECTRICAL SUPPLY', 'revenue': 0.0}, {'customer': 'MILLION DECOR DESIGN, INC.', 'revenue': 0.0}, {'customer': 'BAYSIDE ELECTRIC SUPPLY', 'revenue': 0.0}, {'customer': 'OLD NORTH STATE IMPORTS  LLC', 'revenue': 0.0}, {'customer': 'THE PORCH SWING STORE', 'revenue': 0.0}, {'customer': 'KALCO SHOWROOM ACCOUNT', 'revenue': 0.0}, {'customer': 'CAPITAL ELECTRIC', 'revenue': 0.0}, {'customer': 'INSIDE OUT LIVING SPACES', 'revenue': 0.0}, {'customer': 'FEIFERS', 'revenue': 0.0}, {'customer': 'HEDGEAPPLE INC', 'revenue': 0.0}, {'customer': 'JONATHONS COASTAL LIVING', 'revenue': 0.0}, {'customer': 'INSIDE OUT LIGHTING & DECOR', 'revenue': 0.0}, {'customer': 'DEL MAR DESIGNS', 'revenue': 0.0}, {'customer': 'AFP 104 CORP', 'revenue': 0.0}, {'customer': 'DAWN PATTERSON INTERIORS', 'revenue': 0.0}, {'customer': 'INSPIRED INTERIORS', 'revenue': 0.0}, {'customer': 'LINDSEY GLASS', 'revenue': 0.0}, {'customer': 'GALAXIE LIGHTING', 'revenue': 0.0}] | [{'item': '505851OL', 'desc': 'Roxy 27 Inch Pendant', 'available': 115}, {'item': '505840OL', 'desc': 'Roxy 17 Inch Semi Flush Mount', 'available': 76}, {'item': '505860OL', 'desc': 'Roxy 42 Inch Island Light', 'available': 38}, {'item': '505891OL', 'desc': 'Roxy 1 Light Table Lamp', 'available': 32}, {'item': '505852OL', 'desc': 'Roxy 33 Inch Pendant', 'available': 21}, {'item': '505850OL', 'desc': 'Roxy 2 Tier Foyer', 'available': 11}] |
| 519276WB | Flint 3 Light Full Canopy Pendant | COL429 | 61,715.78 | 95 | — | 2026-6-12 | [{'customer': 'LUMENS LIGHT & LIVING', 'revenue': 18724.89}, {'customer': 'FEI  FERGUSON MAIN ACCOUNT', 'revenue': 7973.63}, {'customer': 'DANIEL HOUSE CLUB', 'revenue': 5592.0}, {'customer': 'RAINBOW LIGHTING II LLC', 'revenue': 3271.7}, {'customer': 'BUILD.COM', 'revenue': 2058.65}, {'customer': 'LIGHTING NEW YORK (INTERNET)', 'revenue': 1972.48}, {'customer': 'HYE LIGHTING CO INC', 'revenue': 1688.2}, {'customer': 'LIGHT BULBS UNLIMITED BOCA RA', 'revenue': 1634.74}, {'customer': 'WILSON LIGHTING- NAPLES', 'revenue': 1384.2}, {'customer': 'WILSON COMPANY-KANSAS', 'revenue': 1384.2}, {'customer': 'CAPITOL LIGHTING BOCA RATON', 'revenue': 1153.5}, {'customer': 'LEE SUPPLY CORP', 'revenue': 1072.27}, {'customer': 'ATELIER MAISON & CO', 'revenue': 999.7}, {'customer': 'GRAHAMS LIGHTING INC FRANKLI', 'revenue': 907.42}, {'customer': 'KRELL LIGHTING', 'revenue': 907.42}, {'customer': 'SUBURBAN WHOLESALE LTG', 'revenue': 907.42}, {'customer': 'SUNBELT FANS & LTG LAUREL', 'revenue': 907.42}, {'customer': 'CAMINITI ASSOCIATES INC. / SCO', 'revenue': 884.35}, {'customer': 'DESIGNER LIGHTING & FAN/DECOR', 'revenue': 772.39}, {'customer': 'LIGHTING DESIGN COMPANY', 'revenue': 769.0}, {'customer': '1-800-MY-LAMPS', 'revenue': 769.0}, {'customer': "HINKLEY'S LTG FACTORY", 'revenue': 769.0}, {'customer': 'DEL MAR DESIGNS', 'revenue': 730.55}, {'customer': 'LAMPS PLUS', 'revenue': 713.7}, {'customer': 'PROGRESSIVE LIGHTING', 'revenue': 692.1}, {'customer': 'CAPITOL LIGHTING / 1-800LIGHTI', 'revenue': 576.75}, {'customer': 'IB LIGHTING SUPPLY', 'revenue': 576.75}, {'customer': 'DEMENT LIGHTING', 'revenue': 454.35}, {'customer': 'WILSON 6 ENTERPRISE', 'revenue': 384.5}, {'customer': 'LIGHTING SPECIALISTS', 'revenue': 384.5}, {'customer': 'LIGHTING WORLD DECORATOR', 'revenue': 349.5}, {'customer': 'M & M LIGHTING LP', 'revenue': 349.5}, {'customer': '31 DESIGNS', 'revenue': 0.0}, {'customer': 'WOLBERG ELECTRICAL SUPPLY', 'revenue': 0.0}, {'customer': 'KTR ASSOCIATES [INACTIVE]', 'revenue': 0.0}, {'customer': 'WAYFAIR LLC', 'revenue': 0.0}, {'customer': 'GOING GROUP  LLC  THE', 'revenue': 0.0}, {'customer': 'MONTREAL LIGHTING & HARDWARE,', 'revenue': 0.0}, {'customer': 'FORESIGHT LIGHTING (DO NOT USE)', 'revenue': 0.0}, {'customer': 'LEGACY LIGHTING, LLC.', 'revenue': 0.0}, {'customer': 'SAVE MORE PLUMBING & LIGHTING', 'revenue': 0.0}, {'customer': "WILKINSON'S HOUSE OF LTS", 'revenue': 0.0}, {'customer': 'IMPERIO HOME', 'revenue': 0.0}, {'customer': 'NOVA LIGHTING', 'revenue': 0.0}, {'customer': 'GUIDED HOME DESIGN', 'revenue': 0.0}, {'customer': 'EFIRDS INTERIORS', 'revenue': 0.0}] | — |
| 520555OL | Crescent 6 Light Pendant | COL435 | 45,102.15 | 100 | — | 2026-6-28 | [{'customer': 'LIGHTING FIRST - BONITA', 'revenue': 5050.48}, {'customer': 'BUILD.COM', 'revenue': 3834.6}, {'customer': 'FEI  FERGUSON MAIN ACCOUNT', 'revenue': 3509.73}, {'customer': 'LUMENS LIGHT & LIVING', 'revenue': 3176.46}, {'customer': 'LIGHTING FIRST', 'revenue': 2314.6}, {'customer': 'LIGHTING NEW YORK (INTERNET)', 'revenue': 2268.57}, {'customer': 'ROBINSON LIGHTING LTD.', 'revenue': 1531.4}, {'customer': 'PROGRESSIVE LIGHTING', 'revenue': 1379.7}, {'customer': 'RENSENHOUSE OF LIGHTS', 'revenue': 1277.57}, {'customer': 'LIGHTSTYLE OF ORLANDO', 'revenue': 1172.5}, {'customer': 'NAPLES LIGHTING & FAN DEPOT', 'revenue': 1032.0}, {'customer': 'CONNECTICUT LTG CENTER', 'revenue': 1013.16}, {'customer': "CAROL'S LIGHTING", 'revenue': 985.0}, {'customer': 'WAYFAIR LLC', 'revenue': 928.8}, {'customer': 'SISTER LIGHTING dba', 'revenue': 790.0}, {'customer': 'OLD WORLD STONE IMPORTS', 'revenue': 734.85}, {'customer': 'NORTHERN LIGHTING WESTERV', 'revenue': 608.88}, {'customer': 'KING ELECTRIC COMPANY INC', 'revenue': 608.88}, {'customer': 'BLACK WHALE LIGHTING', 'revenue': 593.4}, {'customer': 'DOMINION ELECTRIC SUPPLY DBA BORDER STATES', 'revenue': 562.85}, {'customer': 'CREGGER COMPANY  INC', 'revenue': 553.42}, {'customer': 'COLEY ELECTRIC AND PLUMBING', 'revenue': 553.42}, {'customer': 'LIGHTING SUPERSTORE', 'revenue': 553.42}, {'customer': 'INDIANA LIGHTING CENTER', 'revenue': 553.42}, {'customer': 'BRIGHT IDEAS LIGHTING & MORE', 'revenue': 539.35}, {'customer': 'LUMBER ONE HOME CENTER, INC.', 'revenue': 539.35}, {'customer': 'THE JARRELL COMPANY', 'revenue': 516.0}, {'customer': 'WALNUT CREEK LIGHTING', 'revenue': 516.0}, {'customer': 'MARS ELECTRIC COMPANY', 'revenue': 516.0}, {'customer': 'BEAUTIFUL THINGS LIGHTING', 'revenue': 505.4}, {'customer': 'RAY ELECTRIC', 'revenue': 490.2}, {'customer': 'MONTREAL LIGHTING & HARDWARE,', 'revenue': 469.0}, {'customer': 'LIGHT SOURCE LIGHTING', 'revenue': 469.0}, {'customer': 'CAPITAL ELECTRIC', 'revenue': 469.0}, {'customer': 'ROBINSON LIGHTING LTD / PLYMOU', 'revenue': 469.0}, {'customer': '1-800-MY-LAMPS', 'revenue': 469.0}, {'customer': 'BELAMI, INC / 1STOP LIGHTING', 'revenue': 454.93}, {'customer': 'LIGHTOLOGY LLC', 'revenue': 445.55}, {'customer': 'LEEWAL LLC', 'revenue': 438.6}, {'customer': 'CAPITOL LIGHTING / 1-800LIGHTI', 'revenue': 387.0}, {'customer': 'CAPITOL LIGHTING BOCA RATON', 'revenue': 387.0}, {'customer': 'VILLAGE LIGHTING', 'revenue': 328.3}, {'customer': 'PHILLIPS LIGHTING & HOME', 'revenue': 309.6}, {'customer': 'HYDROLOGIC CORPORATE', 'revenue': 234.5}, {'customer': "CHRISTIE'S LTG GALLERY", 'revenue': 234.5}, {'customer': 'CARRINGTON LIGHTING', 'revenue': 234.5}, {'customer': 'FORT WORTH LIGHTING', 'revenue': 93.8}, {'customer': 'LAMP SHOP OF NAPLES COMPANY', 'revenue': 0.0}, {'customer': 'LIGHTING FIRST / FT. MYERS', 'revenue': 0.0}, {'customer': 'ALLOWAY LIGHTING COMPANY', 'revenue': 0.0}, {'customer': 'CENTRAL BULB INC', 'revenue': 0.0}, {'customer': 'LUMINOSA LIGHT DESIGN', 'revenue': 0.0}, {'customer': 'INTERIOR WORKS', 'revenue': 0.0}, {'customer': 'J H LARSON COMPANY', 'revenue': 0.0}, {'customer': 'URBAN LIGHTS', 'revenue': 0.0}, {'customer': 'SHALLOTTE ELECTRIC STORES', 'revenue': 0.0}, {'customer': 'BYG INC.', 'revenue': 0.0}, {'customer': 'SOUTHERN LIGHTING INC', 'revenue': 0.0}, {'customer': 'PARK LIGHTING', 'revenue': 0.0}, {'customer': 'ILLUMINATIONS MC ALLEN', 'revenue': 0.0}, {'customer': 'CARTWRIGHT LIGHTING', 'revenue': 0.0}, {'customer': 'TURN-ON LIGHTING', 'revenue': 0.0}, {'customer': 'LIGHTTRENDS.COM', 'revenue': 0.0}, {'customer': 'EAST INDIES TRADING DBA WEST HOME COLLECTION', 'revenue': 0.0}, {'customer': 'GRAHAMS LIGHTING INC FRANKLI', 'revenue': -0.54}] | [{'item': '520541OL', 'desc': 'Crescent 4 Light Flush Mount', 'available': 24}, {'item': '520521OL', 'desc': 'Crescent 3 Light Ada Wall Sconce', 'available': 15}, {'item': '520561OL', 'desc': 'Crescent 5 Light Island', 'available': 7}] |
| 509952WB | Lavo 39 Inch Round LED Pendant | LAVO | 43,929.98 | 54 | — | 2026-7-12 | [{'customer': 'LUMENS LIGHT & LIVING', 'revenue': 12714.54}, {'customer': 'ILLUMINATIONS LIGHTING', 'revenue': 3624.0}, {'customer': 'SOUTHERN LIGHTING INC', 'revenue': 2883.05}, {'customer': 'NORTH COAST ELECTRIC', 'revenue': 2661.0}, {'customer': 'LIGHTOPIA, LLC', 'revenue': 1952.0}, {'customer': 'MUSKA LIGHTING CENTER', 'revenue': 1952.0}, {'customer': 'CAPITOL LIGHTING / 1-800LIGHTI', 'revenue': 1530.3}, {'customer': 'GRANITE CITY ELECTRIC', 'revenue': 1224.66}, {'customer': 'IDLEWOOD ELECTRIC SUPPLY', 'revenue': 1151.68}, {'customer': 'INLINE ELECTRIC SUPPLY CO', 'revenue': 1151.68}, {'customer': 'NAPLES LIGHTING & FAN DEPOT', 'revenue': 1046.66}, {'customer': 'FANWORLD', 'revenue': 1020.05}, {'customer': 'COAST LIGHTING', 'revenue': 1006.0}, {'customer': 'PINE TREE LIGHTING', 'revenue': 976.0}, {'customer': "HINKLEY'S LTG FACTORY", 'revenue': 976.0}, {'customer': 'KALCO MARKETING CRM', 'revenue': 976.0}, {'customer': 'LIGHTING DESIGN COMPANY', 'revenue': 976.0}, {'customer': 'FEI  FERGUSON MAIN ACCOUNT', 'revenue': 975.7}, {'customer': 'LIGHTING WORLD DECORATOR', 'revenue': 927.2}, {'customer': 'LAMPS PLUS', 'revenue': 905.4}, {'customer': 'LIGHTSTYLE OF ORLANDO', 'revenue': 887.0}, {'customer': 'URBAN LIGHTS', 'revenue': 887.0}, {'customer': 'LITTMAN BROTHERS BROTHERS', 'revenue': 878.4}, {'customer': 'SUNBELT FANS & LTG LAUREL', 'revenue': 488.0}, {'customer': "RICHARD'S LIGHTING", 'revenue': 159.66}, {'customer': 'Lighting Design Center', 'revenue': 0.0}, {'customer': 'UNION ELECTRIC LIGHTING - TORO', 'revenue': 0.0}, {'customer': 'LIGHTING NEW YORK (INTERNET)', 'revenue': 0.0}, {'customer': 'LIGHTING WAREHOUSE', 'revenue': 0.0}, {'customer': 'CARTWRIGHT LIGHTING', 'revenue': 0.0}, {'customer': 'CAMINITI ASSOCIATE  INC  ILL', 'revenue': 0.0}, {'customer': 'LBX LIGHTING INC', 'revenue': 0.0}, {'customer': 'PARK LIGHTING', 'revenue': 0.0}, {'customer': 'KEIDEL SUPPLY CO. INC.', 'revenue': 0.0}, {'customer': 'LIGHTOLOGY LLC', 'revenue': 0.0}, {'customer': 'INSPIRED LIVING STORES', 'revenue': 0.0}, {'customer': 'AZTEC LIGHTING INC', 'revenue': 0.0}, {'customer': 'STATELY LLC', 'revenue': 0.0}, {'customer': 'KENDALL ELECTRIC INC', 'revenue': 0.0}, {'customer': 'LIGHTING FACTORY OUTLET', 'revenue': 0.0}, {'customer': 'STYLEUP CORPORATION', 'revenue': 0.0}, {'customer': 'SUN LIGHTING', 'revenue': 0.0}, {'customer': 'SEMCO ELECTRIC', 'revenue': 0.0}, {'customer': 'SUPPLY HOLDING', 'revenue': 0.0}, {'customer': 'ONE SOURCE LIGHTING', 'revenue': 0.0}, {'customer': 'ILC STUDIOS', 'revenue': 0.0}, {'customer': 'AARON THOMAS INTERIORS', 'revenue': 0.0}, {'customer': 'I.D. HOME LOGISTICS INC', 'revenue': 0.0}, {'customer': 'SCOUT LIGHTING', 'revenue': 0.0}, {'customer': 'ALDER AND TWEED DESIGN CO.', 'revenue': 0.0}, {'customer': 'LIGHTING SOLUTIONS & DESIGN', 'revenue': 0.0}, {'customer': 'A A PORTER LTG CO (DO NOT CONTACT)', 'revenue': 0.0}] | [{'item': '509921WB', 'desc': 'Lavo LED ADA Wall Sconce', 'available': 25}, {'item': '509950WB', 'desc': 'Lavo 28 Inch Round LED Pendant', 'available': 13}] |

### Q-ORG-NEWITEM_results.md

# Q-ORG-NEWITEM Results — Kalco Lighting / Allegri Crystal (kal, org_id=146)
- **Query**: Q-ORG-NEWITEM — New Item Adoption Gap Detection
- **Period**: LTM (2025-06-17 to 2026-06-17)
- **Row count**: 30
- **Run date**: 2026-06-17


| item_number | long_description | collection_code | customers_purchased | total_revenue | should_buy_customers |
| --- | --- | --- | --- | --- | --- |
| 037249-184-FR102 | Alta 3 Orb Pendant (18+26+36) | ALTA | 0 | 0 | [{'customer_code': '0010023', 'customer_name': 'FEI  FERGUSON MAIN ACCOUNT', 'collection_revenue': 16980.78}, {'customer_code': '0000967', 'customer_name': 'VALLEY LGT GALLERY', 'collection_revenue': 14096.7}, {'customer_code': '0004575', 'customer_name': 'BUILD.COM', 'collection_revenue': 13049.55}, {'customer_code': '0001802', 'customer_name': "HINKLEY'S LTG FACTORY", 'collection_revenue': 11305.0}, {'customer_code': '0002266', 'customer_name': 'FANWORLD', 'collection_revenue': 11198.0}] |
| 037250-010-FR001 | Alta 3 Orb Pendant (26+26+36) | ALTA | 1 | 0 | [{'customer_code': '0010023', 'customer_name': 'FEI  FERGUSON MAIN ACCOUNT', 'collection_revenue': 16980.78}, {'customer_code': '0000967', 'customer_name': 'VALLEY LGT GALLERY', 'collection_revenue': 14096.7}, {'customer_code': '0004575', 'customer_name': 'BUILD.COM', 'collection_revenue': 13049.55}, {'customer_code': '0001802', 'customer_name': "HINKLEY'S LTG FACTORY", 'collection_revenue': 11305.0}, {'customer_code': '0002266', 'customer_name': 'FANWORLD', 'collection_revenue': 11198.0}] |
| 037250-184-FR102 | Alta 3 Orb Pendant (26+26+36) | ALTA | 1 | 7,469.10 | [{'customer_code': '0010023', 'customer_name': 'FEI  FERGUSON MAIN ACCOUNT', 'collection_revenue': 16980.78}, {'customer_code': '0004575', 'customer_name': 'BUILD.COM', 'collection_revenue': 13049.55}, {'customer_code': '0001802', 'customer_name': "HINKLEY'S LTG FACTORY", 'collection_revenue': 11305.0}, {'customer_code': '0002266', 'customer_name': 'FANWORLD', 'collection_revenue': 11198.0}] |
| 037251-184-FR102 | Alta 3 Orb Pendant (18+18+18) | ALTA | 0 | 0 | [{'customer_code': '0010023', 'customer_name': 'FEI  FERGUSON MAIN ACCOUNT', 'collection_revenue': 16980.78}, {'customer_code': '0000967', 'customer_name': 'VALLEY LGT GALLERY', 'collection_revenue': 14096.7}, {'customer_code': '0004575', 'customer_name': 'BUILD.COM', 'collection_revenue': 13049.55}, {'customer_code': '0001802', 'customer_name': "HINKLEY'S LTG FACTORY", 'collection_revenue': 11305.0}, {'customer_code': '0002266', 'customer_name': 'FANWORLD', 'collection_revenue': 11198.0}] |
| 037252-184-FR102 | Alta 3 Orb Pendant (26+26+26) | ALTA | 0 | 0 | [{'customer_code': '0010023', 'customer_name': 'FEI  FERGUSON MAIN ACCOUNT', 'collection_revenue': 16980.78}, {'customer_code': '0000967', 'customer_name': 'VALLEY LGT GALLERY', 'collection_revenue': 14096.7}, {'customer_code': '0004575', 'customer_name': 'BUILD.COM', 'collection_revenue': 13049.55}, {'customer_code': '0001802', 'customer_name': "HINKLEY'S LTG FACTORY", 'collection_revenue': 11305.0}, {'customer_code': '0002266', 'customer_name': 'FANWORLD', 'collection_revenue': 11198.0}] |
| 037253-184-FR102 | Alta 3 Orb Pendant (18+26+26) | ALTA | 1 | 11,198 | [{'customer_code': '0010023', 'customer_name': 'FEI  FERGUSON MAIN ACCOUNT', 'collection_revenue': 16980.78}, {'customer_code': '0000967', 'customer_name': 'VALLEY LGT GALLERY', 'collection_revenue': 14096.7}, {'customer_code': '0004575', 'customer_name': 'BUILD.COM', 'collection_revenue': 13049.55}, {'customer_code': '0001802', 'customer_name': "HINKLEY'S LTG FACTORY", 'collection_revenue': 11305.0}] |
| 037254-184-FR102 | Alta 3 Orb Pendant (18+18+26) | ALTA | 0 | 0 | [{'customer_code': '0010023', 'customer_name': 'FEI  FERGUSON MAIN ACCOUNT', 'collection_revenue': 16980.78}, {'customer_code': '0000967', 'customer_name': 'VALLEY LGT GALLERY', 'collection_revenue': 14096.7}, {'customer_code': '0004575', 'customer_name': 'BUILD.COM', 'collection_revenue': 13049.55}, {'customer_code': '0001802', 'customer_name': "HINKLEY'S LTG FACTORY", 'collection_revenue': 11305.0}, {'customer_code': '0002266', 'customer_name': 'FANWORLD', 'collection_revenue': 11198.0}] |
| 045321-003-FR1VR | Bella Wall Sconce | BELLA | 2 | 1,251.10 | — |
| 045351-003-FR1VR | Bella Foyer Light | BELLA | 0 | 0 | — |
| 045355-003-FR1VR | Bella 26 In Pendant | BELLA | 0 | 0 | — |
| 045356-003-FR1VR | Bella 32 In Pendant | BELLA | 0 | 0 | — |
| 045361-003-FR1VR | Bella Island Light | BELLA | 2 | 2,249 | — |
| 528311WBWT | Bolsa 6.5-in 1 Light (40-watt) Winter Brass Pendant | BOLSA | 0 | 0 | — |
| 528312WBWT | Bolsa 8-in 1 Light (40-watt) Winter Brass Pendant | BOLSA | 0 | 0 | — |
| 528352WBWT | Bolsa 31-in 6 Light (40-watt) Winter Brass Chandelier | BOLSA | 0 | 0 | — |
| 030210-184 | Glacier 10-in (26-watt) LED Black Nickel Chandelier | COL185 | 1 | 324.50 | [{'customer_code': '0010023', 'customer_name': 'FEI  FERGUSON MAIN ACCOUNT', 'collection_revenue': 88651.47}, {'customer_code': '0001416', 'customer_name': 'LAMPS PLUS', 'collection_revenue': 62287.97}, {'customer_code': '0004961', 'customer_name': 'LIGHTING NEW YORK (INTERNET)', 'collection_revenue': 59326.06}, {'customer_code': '0002274', 'customer_name': 'CAPITOL LIGHTING BOCA RATON', 'collection_revenue': 56668.17}, {'customer_code': '0004575', 'customer_name': 'BUILD.COM', 'collection_revenue': 50656.38}, {'customer_code': '0002233', 'customer_name': 'FRANKLIN LIGHTING INC', 'collection_revenue': 42986.62}, {'customer_code': '0001414', 'customer_name': 'HYE LIGHTING CO INC', 'collection_revenue': 41409.2}, {'customer_code': '0010558', 'customer_name': 'CLIVE DANIEL HOME', 'collection_revenue': 39004.1}, {'customer_code': '0010507', 'customer_name': 'MI CASA LIGHTING AND FAN', 'collection_revenue': 37060.62}, {'customer_code': '0005789', 'customer_name': 'DESIGNER LIGHTING & FAN/DECOR', 'collection_revenue': 33890.94}, {'customer_code': '0001332', 'customer_name': 'LYTEWORKS', 'collection_revenue': 33037.02}, {'customer_code': '0003937', 'customer_name': 'LUMENS LIGHT & LIVING', 'collection_revenue': 29634.71}, {'customer_code': '0003483', 'customer_name': 'THE LIGHT HOUSE', 'collection_revenue': 23608.85}, {'customer_code': '0002266', 'customer_name': 'FANWORLD', 'collection_revenue': 23209.06}, {'customer_code': '0005456', 'customer_name': 'WAYFAIR LLC', 'collection_revenue': 22736.81}, {'customer_code': '0001015', 'customer_name': 'LIGHTING INC', 'collection_revenue': 22371.15}, {'customer_code': '0002958', 'customer_name': 'UNIVERSAL LIGHTS', 'collection_revenue': 21765.2}, {'customer_code': '0005391', 'customer_name': 'NAPLES LIGHTING & FAN DEPOT', 'collection_revenue': 19694.07}, {'customer_code': '0002190', 'customer_name': 'LITTMAN BROTHERS BROTHERS', 'collection_revenue': 19448.1}, {'customer_code': '0002855', 'customer_name': 'BEAUTIFUL THINGS LIGHTING', 'collection_revenue': 18885.26}, {'customer_code': '0005575', 'customer_name': 'CAPITOL LIGHTING / 1-800LIGHTI', 'collection_revenue': 17941.35}, {'customer_code': '0010583', 'customer_name': 'NEIMAN MARCUS', 'collection_revenue': 17543.8}, {'customer_code': '0003006', 'customer_name': 'LIGHTING WORLD DECORATOR', 'collection_revenue': 17480.59}, {'customer_code': '0003448', 'customer_name': 'LAMP & SHADE WORKS SEWELL', 'collection_revenue': 16824.0}, {'customer_code': '0002933', 'customer_name': 'WILSON LIGHTING- NAPLES', 'collection_revenue': 16210.62}, {'customer_code': '0003285', 'customer_name': 'LIGHTSTYLE OF ORLANDO', 'collection_revenue': 15016.0}, {'customer_code': '0000967', 'customer_name': 'VALLEY LGT GALLERY', 'collection_revenue': 14244.3}, {'customer_code': '0002131', 'customer_name': 'ELEMENTS AT HOME', 'collection_revenue': 13784.4}, {'customer_code': '0005299', 'customer_name': 'RBDELAA LIGHTING', 'collection_revenue': 13768.5}, {'customer_code': '0002321', 'customer_name': 'DOLAN NORTHWEST LLC  PORTLAND', 'collection_revenue': 13740.4}, {'customer_code': '0010457', 'customer_name': 'IB LIGHTING SUPPLY', 'collection_revenue': 13545.85}, {'customer_code': '0003014', 'customer_name': 'Lighting Design Center', 'collection_revenue': 12898.0}, {'customer_code': '0005517', 'customer_name': 'LBX LIGHTING INC', 'collection_revenue': 12235.5}, {'customer_code': '0010745', 'customer_name': 'B. COLLECTIVE CO.', 'collection_revenue': 12235.0}, {'customer_code': '0004803', 'customer_name': 'BELAMI, INC / 1STOP LIGHTING', 'collection_revenue': 12142.46}, {'customer_code': '0010267', 'customer_name': 'WINSUPPLY OF ALBUQUERQUE', 'collection_revenue': 11838.4}, {'customer_code': '0010591', 'customer_name': 'LEEWAL LLC', 'collection_revenue': 11834.5}, {'customer_code': '0005461', 'customer_name': 'N&S ELECTRIC SUPPLY  INC', 'collection_revenue': 11815.0}, {'customer_code': '0010693', 'customer_name': 'SKLAR FURNISHINGS', 'collection_revenue': 11666.0}, {'customer_code': '0006064', 'customer_name': 'LIGHTOPIA, LLC', 'collection_revenue': 11400.5}, {'customer_code': '0010587', 'customer_name': 'WINSUPPLY HENDERSONVILLE', 'collection_revenue': 11366.5}, {'customer_code': '0002316', 'customer_name': 'HOUSE OF LIGHTS INC', 'collection_revenue': 11125.35}, {'customer_code': '0001859', 'customer_name': 'RAY ELECTRIC', 'collection_revenue': 10766.27}, {'customer_code': '0002608', 'customer_name': 'LIGHTING SUPERSTORE', 'collection_revenue': 10732.75}, {'customer_code': '0006041', 'customer_name': 'CONSUMERS LIGHTING AND LAMPS L', 'collection_revenue': 10700.76}, {'customer_code': '0001549', 'customer_name': 'SOUTH DADE LIGHTING INC\\M', 'collection_revenue': 10692.8}] |
| 030250-184 | Glacier 42-in (40-watt) LED Black Nickel Wave Linear Chandelier | COL185 | 1 | 949.50 | [{'customer_code': '0010023', 'customer_name': 'FEI  FERGUSON MAIN ACCOUNT', 'collection_revenue': 88651.47}, {'customer_code': '0001416', 'customer_name': 'LAMPS PLUS', 'collection_revenue': 62287.97}, {'customer_code': '0004961', 'customer_name': 'LIGHTING NEW YORK (INTERNET)', 'collection_revenue': 59326.06}, {'customer_code': '0002274', 'customer_name': 'CAPITOL LIGHTING BOCA RATON', 'collection_revenue': 56668.17}, {'customer_code': '0004575', 'customer_name': 'BUILD.COM', 'collection_revenue': 50656.38}, {'customer_code': '0002233', 'customer_name': 'FRANKLIN LIGHTING INC', 'collection_revenue': 42986.62}, {'customer_code': '0001414', 'customer_name': 'HYE LIGHTING CO INC', 'collection_revenue': 41409.2}, {'customer_code': '0010558', 'customer_name': 'CLIVE DANIEL HOME', 'collection_revenue': 39004.1}, {'customer_code': '0010507', 'customer_name': 'MI CASA LIGHTING AND FAN', 'collection_revenue': 37060.62}, {'customer_code': '0005789', 'customer_name': 'DESIGNER LIGHTING & FAN/DECOR', 'collection_revenue': 33890.94}, {'customer_code': '0001332', 'customer_name': 'LYTEWORKS', 'collection_revenue': 33037.02}, {'customer_code': '0003937', 'customer_name': 'LUMENS LIGHT & LIVING', 'collection_revenue': 29634.71}, {'customer_code': '0003483', 'customer_name': 'THE LIGHT HOUSE', 'collection_revenue': 23608.85}, {'customer_code': '0002266', 'customer_name': 'FANWORLD', 'collection_revenue': 23209.06}, {'customer_code': '0005456', 'customer_name': 'WAYFAIR LLC', 'collection_revenue': 22736.81}, {'customer_code': '0001015', 'customer_name': 'LIGHTING INC', 'collection_revenue': 22371.15}, {'customer_code': '0002958', 'customer_name': 'UNIVERSAL LIGHTS', 'collection_revenue': 21765.2}, {'customer_code': '0005391', 'customer_name': 'NAPLES LIGHTING & FAN DEPOT', 'collection_revenue': 19694.07}, {'customer_code': '0002190', 'customer_name': 'LITTMAN BROTHERS BROTHERS', 'collection_revenue': 19448.1}, {'customer_code': '0002855', 'customer_name': 'BEAUTIFUL THINGS LIGHTING', 'collection_revenue': 18885.26}, {'customer_code': '0005575', 'customer_name': 'CAPITOL LIGHTING / 1-800LIGHTI', 'collection_revenue': 17941.35}, {'customer_code': '0010583', 'customer_name': 'NEIMAN MARCUS', 'collection_revenue': 17543.8}, {'customer_code': '0003006', 'customer_name': 'LIGHTING WORLD DECORATOR', 'collection_revenue': 17480.59}, {'customer_code': '0003448', 'customer_name': 'LAMP & SHADE WORKS SEWELL', 'collection_revenue': 16824.0}, {'customer_code': '0002933', 'customer_name': 'WILSON LIGHTING- NAPLES', 'collection_revenue': 16210.62}, {'customer_code': '0003285', 'customer_name': 'LIGHTSTYLE OF ORLANDO', 'collection_revenue': 15016.0}, {'customer_code': '0000967', 'customer_name': 'VALLEY LGT GALLERY', 'collection_revenue': 14244.3}, {'customer_code': '0002131', 'customer_name': 'ELEMENTS AT HOME', 'collection_revenue': 13784.4}, {'customer_code': '0005299', 'customer_name': 'RBDELAA LIGHTING', 'collection_revenue': 13768.5}, {'customer_code': '0002321', 'customer_name': 'DOLAN NORTHWEST LLC  PORTLAND', 'collection_revenue': 13740.4}, {'customer_code': '0010457', 'customer_name': 'IB LIGHTING SUPPLY', 'collection_revenue': 13545.85}, {'customer_code': '0003014', 'customer_name': 'Lighting Design Center', 'collection_revenue': 12898.0}, {'customer_code': '0005517', 'customer_name': 'LBX LIGHTING INC', 'collection_revenue': 12235.5}, {'customer_code': '0010745', 'customer_name': 'B. COLLECTIVE CO.', 'collection_revenue': 12235.0}, {'customer_code': '0004803', 'customer_name': 'BELAMI, INC / 1STOP LIGHTING', 'collection_revenue': 12142.46}, {'customer_code': '0010267', 'customer_name': 'WINSUPPLY OF ALBUQUERQUE', 'collection_revenue': 11838.4}, {'customer_code': '0010591', 'customer_name': 'LEEWAL LLC', 'collection_revenue': 11834.5}, {'customer_code': '0005461', 'customer_name': 'N&S ELECTRIC SUPPLY  INC', 'collection_revenue': 11815.0}, {'customer_code': '0010693', 'customer_name': 'SKLAR FURNISHINGS', 'collection_revenue': 11666.0}, {'customer_code': '0001139', 'customer_name': 'SOUTHERN LIGHTING INC', 'collection_revenue': 11608.5}, {'customer_code': '0006064', 'customer_name': 'LIGHTOPIA, LLC', 'collection_revenue': 11400.5}, {'customer_code': '0010587', 'customer_name': 'WINSUPPLY HENDERSONVILLE', 'collection_revenue': 11366.5}, {'customer_code': '0002316', 'customer_name': 'HOUSE OF LIGHTS INC', 'collection_revenue': 11125.35}, {'customer_code': '0001859', 'customer_name': 'RAY ELECTRIC', 'collection_revenue': 10766.27}, {'customer_code': '0002608', 'customer_name': 'LIGHTING SUPERSTORE', 'collection_revenue': 10732.75}, {'customer_code': '0006041', 'customer_name': 'CONSUMERS LIGHTING AND LAMPS L', 'collection_revenue': 10700.76}, {'customer_code': '0001549', 'customer_name': 'SOUTH DADE LIGHTING INC\\M', 'collection_revenue': 10692.8}] |
| 030255-184 | Glacier 32-in (94-watt) LED Black Nickel Chandelier | COL185 | 2 | 5,098.50 | [{'customer_code': '0010023', 'customer_name': 'FEI  FERGUSON MAIN ACCOUNT', 'collection_revenue': 88651.47}, {'customer_code': '0001416', 'customer_name': 'LAMPS PLUS', 'collection_revenue': 62287.97}, {'customer_code': '0004961', 'customer_name': 'LIGHTING NEW YORK (INTERNET)', 'collection_revenue': 59326.06}, {'customer_code': '0002274', 'customer_name': 'CAPITOL LIGHTING BOCA RATON', 'collection_revenue': 56668.17}, {'customer_code': '0004575', 'customer_name': 'BUILD.COM', 'collection_revenue': 50656.38}, {'customer_code': '0002233', 'customer_name': 'FRANKLIN LIGHTING INC', 'collection_revenue': 42986.62}, {'customer_code': '0001414', 'customer_name': 'HYE LIGHTING CO INC', 'collection_revenue': 41409.2}, {'customer_code': '0010558', 'customer_name': 'CLIVE DANIEL HOME', 'collection_revenue': 39004.1}, {'customer_code': '0010507', 'customer_name': 'MI CASA LIGHTING AND FAN', 'collection_revenue': 37060.62}, {'customer_code': '0005789', 'customer_name': 'DESIGNER LIGHTING & FAN/DECOR', 'collection_revenue': 33890.94}, {'customer_code': '0001332', 'customer_name': 'LYTEWORKS', 'collection_revenue': 33037.02}, {'customer_code': '0003937', 'customer_name': 'LUMENS LIGHT & LIVING', 'collection_revenue': 29634.71}, {'customer_code': '0003483', 'customer_name': 'THE LIGHT HOUSE', 'collection_revenue': 23608.85}, {'customer_code': '0002266', 'customer_name': 'FANWORLD', 'collection_revenue': 23209.06}, {'customer_code': '0005456', 'customer_name': 'WAYFAIR LLC', 'collection_revenue': 22736.81}, {'customer_code': '0001015', 'customer_name': 'LIGHTING INC', 'collection_revenue': 22371.15}, {'customer_code': '0002958', 'customer_name': 'UNIVERSAL LIGHTS', 'collection_revenue': 21765.2}, {'customer_code': '0005391', 'customer_name': 'NAPLES LIGHTING & FAN DEPOT', 'collection_revenue': 19694.07}, {'customer_code': '0002190', 'customer_name': 'LITTMAN BROTHERS BROTHERS', 'collection_revenue': 19448.1}, {'customer_code': '0002855', 'customer_name': 'BEAUTIFUL THINGS LIGHTING', 'collection_revenue': 18885.26}, {'customer_code': '0005575', 'customer_name': 'CAPITOL LIGHTING / 1-800LIGHTI', 'collection_revenue': 17941.35}, {'customer_code': '0010583', 'customer_name': 'NEIMAN MARCUS', 'collection_revenue': 17543.8}, {'customer_code': '0003006', 'customer_name': 'LIGHTING WORLD DECORATOR', 'collection_revenue': 17480.59}, {'customer_code': '0003448', 'customer_name': 'LAMP & SHADE WORKS SEWELL', 'collection_revenue': 16824.0}, {'customer_code': '0002933', 'customer_name': 'WILSON LIGHTING- NAPLES', 'collection_revenue': 16210.62}, {'customer_code': '0003285', 'customer_name': 'LIGHTSTYLE OF ORLANDO', 'collection_revenue': 15016.0}, {'customer_code': '0000967', 'customer_name': 'VALLEY LGT GALLERY', 'collection_revenue': 14244.3}, {'customer_code': '0002131', 'customer_name': 'ELEMENTS AT HOME', 'collection_revenue': 13784.4}, {'customer_code': '0005299', 'customer_name': 'RBDELAA LIGHTING', 'collection_revenue': 13768.5}, {'customer_code': '0002321', 'customer_name': 'DOLAN NORTHWEST LLC  PORTLAND', 'collection_revenue': 13740.4}, {'customer_code': '0010457', 'customer_name': 'IB LIGHTING SUPPLY', 'collection_revenue': 13545.85}, {'customer_code': '0003014', 'customer_name': 'Lighting Design Center', 'collection_revenue': 12898.0}, {'customer_code': '0005517', 'customer_name': 'LBX LIGHTING INC', 'collection_revenue': 12235.5}, {'customer_code': '0010745', 'customer_name': 'B. COLLECTIVE CO.', 'collection_revenue': 12235.0}, {'customer_code': '0004803', 'customer_name': 'BELAMI, INC / 1STOP LIGHTING', 'collection_revenue': 12142.46}, {'customer_code': '0010267', 'customer_name': 'WINSUPPLY OF ALBUQUERQUE', 'collection_revenue': 11838.4}, {'customer_code': '0010591', 'customer_name': 'LEEWAL LLC', 'collection_revenue': 11834.5}, {'customer_code': '0005461', 'customer_name': 'N&S ELECTRIC SUPPLY  INC', 'collection_revenue': 11815.0}, {'customer_code': '0010693', 'customer_name': 'SKLAR FURNISHINGS', 'collection_revenue': 11666.0}, {'customer_code': '0001139', 'customer_name': 'SOUTHERN LIGHTING INC', 'collection_revenue': 11608.5}, {'customer_code': '0006064', 'customer_name': 'LIGHTOPIA, LLC', 'collection_revenue': 11400.5}, {'customer_code': '0002316', 'customer_name': 'HOUSE OF LIGHTS INC', 'collection_revenue': 11125.35}, {'customer_code': '0001859', 'customer_name': 'RAY ELECTRIC', 'collection_revenue': 10766.27}, {'customer_code': '0002608', 'customer_name': 'LIGHTING SUPERSTORE', 'collection_revenue': 10732.75}, {'customer_code': '0006041', 'customer_name': 'CONSUMERS LIGHTING AND LAMPS L', 'collection_revenue': 10700.76}, {'customer_code': '0001549', 'customer_name': 'SOUTH DADE LIGHTING INC\\M', 'collection_revenue': 10692.8}] |
| 030258-184 | Glacier 60-in (60-watt) LED Black Nickel Wave Linear Chandelier | COL185 | 2 | 5,747.70 | [{'customer_code': '0010023', 'customer_name': 'FEI  FERGUSON MAIN ACCOUNT', 'collection_revenue': 88651.47}, {'customer_code': '0001416', 'customer_name': 'LAMPS PLUS', 'collection_revenue': 62287.97}, {'customer_code': '0004961', 'customer_name': 'LIGHTING NEW YORK (INTERNET)', 'collection_revenue': 59326.06}, {'customer_code': '0002274', 'customer_name': 'CAPITOL LIGHTING BOCA RATON', 'collection_revenue': 56668.17}, {'customer_code': '0004575', 'customer_name': 'BUILD.COM', 'collection_revenue': 50656.38}, {'customer_code': '0002233', 'customer_name': 'FRANKLIN LIGHTING INC', 'collection_revenue': 42986.62}, {'customer_code': '0001414', 'customer_name': 'HYE LIGHTING CO INC', 'collection_revenue': 41409.2}, {'customer_code': '0010558', 'customer_name': 'CLIVE DANIEL HOME', 'collection_revenue': 39004.1}, {'customer_code': '0010507', 'customer_name': 'MI CASA LIGHTING AND FAN', 'collection_revenue': 37060.62}, {'customer_code': '0005789', 'customer_name': 'DESIGNER LIGHTING & FAN/DECOR', 'collection_revenue': 33890.94}, {'customer_code': '0001332', 'customer_name': 'LYTEWORKS', 'collection_revenue': 33037.02}, {'customer_code': '0003937', 'customer_name': 'LUMENS LIGHT & LIVING', 'collection_revenue': 29634.71}, {'customer_code': '0003483', 'customer_name': 'THE LIGHT HOUSE', 'collection_revenue': 23608.85}, {'customer_code': '0002266', 'customer_name': 'FANWORLD', 'collection_revenue': 23209.06}, {'customer_code': '0005456', 'customer_name': 'WAYFAIR LLC', 'collection_revenue': 22736.81}, {'customer_code': '0001015', 'customer_name': 'LIGHTING INC', 'collection_revenue': 22371.15}, {'customer_code': '0002958', 'customer_name': 'UNIVERSAL LIGHTS', 'collection_revenue': 21765.2}, {'customer_code': '0005391', 'customer_name': 'NAPLES LIGHTING & FAN DEPOT', 'collection_revenue': 19694.07}, {'customer_code': '0002190', 'customer_name': 'LITTMAN BROTHERS BROTHERS', 'collection_revenue': 19448.1}, {'customer_code': '0002855', 'customer_name': 'BEAUTIFUL THINGS LIGHTING', 'collection_revenue': 18885.26}, {'customer_code': '0005575', 'customer_name': 'CAPITOL LIGHTING / 1-800LIGHTI', 'collection_revenue': 17941.35}, {'customer_code': '0010583', 'customer_name': 'NEIMAN MARCUS', 'collection_revenue': 17543.8}, {'customer_code': '0003006', 'customer_name': 'LIGHTING WORLD DECORATOR', 'collection_revenue': 17480.59}, {'customer_code': '0003448', 'customer_name': 'LAMP & SHADE WORKS SEWELL', 'collection_revenue': 16824.0}, {'customer_code': '0002933', 'customer_name': 'WILSON LIGHTING- NAPLES', 'collection_revenue': 16210.62}, {'customer_code': '0003285', 'customer_name': 'LIGHTSTYLE OF ORLANDO', 'collection_revenue': 15016.0}, {'customer_code': '0002131', 'customer_name': 'ELEMENTS AT HOME', 'collection_revenue': 13784.4}, {'customer_code': '0005299', 'customer_name': 'RBDELAA LIGHTING', 'collection_revenue': 13768.5}, {'customer_code': '0002321', 'customer_name': 'DOLAN NORTHWEST LLC  PORTLAND', 'collection_revenue': 13740.4}, {'customer_code': '0010457', 'customer_name': 'IB LIGHTING SUPPLY', 'collection_revenue': 13545.85}, {'customer_code': '0003014', 'customer_name': 'Lighting Design Center', 'collection_revenue': 12898.0}, {'customer_code': '0005517', 'customer_name': 'LBX LIGHTING INC', 'collection_revenue': 12235.5}, {'customer_code': '0010745', 'customer_name': 'B. COLLECTIVE CO.', 'collection_revenue': 12235.0}, {'customer_code': '0004803', 'customer_name': 'BELAMI, INC / 1STOP LIGHTING', 'collection_revenue': 12142.46}, {'customer_code': '0010267', 'customer_name': 'WINSUPPLY OF ALBUQUERQUE', 'collection_revenue': 11838.4}, {'customer_code': '0010591', 'customer_name': 'LEEWAL LLC', 'collection_revenue': 11834.5}, {'customer_code': '0005461', 'customer_name': 'N&S ELECTRIC SUPPLY  INC', 'collection_revenue': 11815.0}, {'customer_code': '0010693', 'customer_name': 'SKLAR FURNISHINGS', 'collection_revenue': 11666.0}, {'customer_code': '0001139', 'customer_name': 'SOUTHERN LIGHTING INC', 'collection_revenue': 11608.5}, {'customer_code': '0006064', 'customer_name': 'LIGHTOPIA, LLC', 'collection_revenue': 11400.5}, {'customer_code': '0010587', 'customer_name': 'WINSUPPLY HENDERSONVILLE', 'collection_revenue': 11366.5}, {'customer_code': '0002316', 'customer_name': 'HOUSE OF LIGHTS INC', 'collection_revenue': 11125.35}, {'customer_code': '0001859', 'customer_name': 'RAY ELECTRIC', 'collection_revenue': 10766.27}, {'customer_code': '0002608', 'customer_name': 'LIGHTING SUPERSTORE', 'collection_revenue': 10732.75}, {'customer_code': '0006041', 'customer_name': 'CONSUMERS LIGHTING AND LAMPS L', 'collection_revenue': 10700.76}, {'customer_code': '0001549', 'customer_name': 'SOUTH DADE LIGHTING INC\\M', 'collection_revenue': 10692.8}] |
| 030260-184 | Glacier 48-in (108-watt) LED Black Nickel Linear Chandelier | COL185 | 2 | 3,699 | [{'customer_code': '0010023', 'customer_name': 'FEI  FERGUSON MAIN ACCOUNT', 'collection_revenue': 88651.47}, {'customer_code': '0001416', 'customer_name': 'LAMPS PLUS', 'collection_revenue': 62287.97}, {'customer_code': '0004961', 'customer_name': 'LIGHTING NEW YORK (INTERNET)', 'collection_revenue': 59326.06}, {'customer_code': '0002274', 'customer_name': 'CAPITOL LIGHTING BOCA RATON', 'collection_revenue': 56668.17}, {'customer_code': '0004575', 'customer_name': 'BUILD.COM', 'collection_revenue': 50656.38}, {'customer_code': '0002233', 'customer_name': 'FRANKLIN LIGHTING INC', 'collection_revenue': 42986.62}, {'customer_code': '0001414', 'customer_name': 'HYE LIGHTING CO INC', 'collection_revenue': 41409.2}, {'customer_code': '0010558', 'customer_name': 'CLIVE DANIEL HOME', 'collection_revenue': 39004.1}, {'customer_code': '0005789', 'customer_name': 'DESIGNER LIGHTING & FAN/DECOR', 'collection_revenue': 33890.94}, {'customer_code': '0001332', 'customer_name': 'LYTEWORKS', 'collection_revenue': 33037.02}, {'customer_code': '0003937', 'customer_name': 'LUMENS LIGHT & LIVING', 'collection_revenue': 29634.71}, {'customer_code': '0003483', 'customer_name': 'THE LIGHT HOUSE', 'collection_revenue': 23608.85}, {'customer_code': '0002266', 'customer_name': 'FANWORLD', 'collection_revenue': 23209.06}, {'customer_code': '0005456', 'customer_name': 'WAYFAIR LLC', 'collection_revenue': 22736.81}, {'customer_code': '0001015', 'customer_name': 'LIGHTING INC', 'collection_revenue': 22371.15}, {'customer_code': '0002958', 'customer_name': 'UNIVERSAL LIGHTS', 'collection_revenue': 21765.2}, {'customer_code': '0005391', 'customer_name': 'NAPLES LIGHTING & FAN DEPOT', 'collection_revenue': 19694.07}, {'customer_code': '0002190', 'customer_name': 'LITTMAN BROTHERS BROTHERS', 'collection_revenue': 19448.1}, {'customer_code': '0002855', 'customer_name': 'BEAUTIFUL THINGS LIGHTING', 'collection_revenue': 18885.26}, {'customer_code': '0005575', 'customer_name': 'CAPITOL LIGHTING / 1-800LIGHTI', 'collection_revenue': 17941.35}, {'customer_code': '0010583', 'customer_name': 'NEIMAN MARCUS', 'collection_revenue': 17543.8}, {'customer_code': '0003006', 'customer_name': 'LIGHTING WORLD DECORATOR', 'collection_revenue': 17480.59}, {'customer_code': '0003448', 'customer_name': 'LAMP & SHADE WORKS SEWELL', 'collection_revenue': 16824.0}, {'customer_code': '0002933', 'customer_name': 'WILSON LIGHTING- NAPLES', 'collection_revenue': 16210.62}, {'customer_code': '0003285', 'customer_name': 'LIGHTSTYLE OF ORLANDO', 'collection_revenue': 15016.0}, {'customer_code': '0000967', 'customer_name': 'VALLEY LGT GALLERY', 'collection_revenue': 14244.3}, {'customer_code': '0002131', 'customer_name': 'ELEMENTS AT HOME', 'collection_revenue': 13784.4}, {'customer_code': '0005299', 'customer_name': 'RBDELAA LIGHTING', 'collection_revenue': 13768.5}, {'customer_code': '0002321', 'customer_name': 'DOLAN NORTHWEST LLC  PORTLAND', 'collection_revenue': 13740.4}, {'customer_code': '0010457', 'customer_name': 'IB LIGHTING SUPPLY', 'collection_revenue': 13545.85}, {'customer_code': '0003014', 'customer_name': 'Lighting Design Center', 'collection_revenue': 12898.0}, {'customer_code': '0005517', 'customer_name': 'LBX LIGHTING INC', 'collection_revenue': 12235.5}, {'customer_code': '0010745', 'customer_name': 'B. COLLECTIVE CO.', 'collection_revenue': 12235.0}, {'customer_code': '0004803', 'customer_name': 'BELAMI, INC / 1STOP LIGHTING', 'collection_revenue': 12142.46}, {'customer_code': '0010267', 'customer_name': 'WINSUPPLY OF ALBUQUERQUE', 'collection_revenue': 11838.4}, {'customer_code': '0010591', 'customer_name': 'LEEWAL LLC', 'collection_revenue': 11834.5}, {'customer_code': '0005461', 'customer_name': 'N&S ELECTRIC SUPPLY  INC', 'collection_revenue': 11815.0}, {'customer_code': '0010693', 'customer_name': 'SKLAR FURNISHINGS', 'collection_revenue': 11666.0}, {'customer_code': '0001139', 'customer_name': 'SOUTHERN LIGHTING INC', 'collection_revenue': 11608.5}, {'customer_code': '0006064', 'customer_name': 'LIGHTOPIA, LLC', 'collection_revenue': 11400.5}, {'customer_code': '0010587', 'customer_name': 'WINSUPPLY HENDERSONVILLE', 'collection_revenue': 11366.5}, {'customer_code': '0002316', 'customer_name': 'HOUSE OF LIGHTS INC', 'collection_revenue': 11125.35}, {'customer_code': '0001859', 'customer_name': 'RAY ELECTRIC', 'collection_revenue': 10766.27}, {'customer_code': '0002608', 'customer_name': 'LIGHTING SUPERSTORE', 'collection_revenue': 10732.75}, {'customer_code': '0006041', 'customer_name': 'CONSUMERS LIGHTING AND LAMPS L', 'collection_revenue': 10700.76}, {'customer_code': '0001549', 'customer_name': 'SOUTH DADE LIGHTING INC\\M', 'collection_revenue': 10692.8}] |
| 040855-010-FR001 | FONTANA 61 IN PENDANT | COL230 | 1 | 4,374.50 | — |
| 037521-010-FR001 | NUVOLE WALL SCONCE | COL248 | 1 | 149.25 | — |
| 040056-010-FR001-RGBW | Lina Colorata 14" RGBW Pendant | COL27 | 0 | 0 | — |
| 040056-010-FR1AQCG | Lina Colorata 14" Pendant | COL27 | 0 | 0 | — |
| 040057-010-FR001-RGBW | Lina Colorata 18" RGBW Pendant | COL27 | 1 | 714.50 | — |
| 042956-061-FR001 | Alloro 32" Clear Crystal Pendant | COL28 | 1 | 599.50 | — |
| 043455-010-FR001 | CIRCOLARE 19 IN PENDANT | COL30 | 2 | 324.50 | — |
| 043456-010-FR001 | CIRCOLARE 28 IN PENDANT | COL30 | 2 | 499.50 | — |
| 047151-010-FR001 | CATENE FOYER LIGHT | COL36 | 1 | 4,999.50 | — |
| 047161-010-FR001 | Catene 60-in 7 Light (40-watt) Chrome Linear Pendant | COL36 | 1 | 4,499.10 | — |
