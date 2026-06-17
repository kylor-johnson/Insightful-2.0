# Insightful Product 3.0 — External Report Run Prompt

Produces a signal-first intelligence report end-to-end. If anything fails, stop
and report. Do not improvise around missing data.

**Prerequisites:** Cursor with `user-supercat-postgres-vpn` and
`user-bigquery-admin` MCPs enabled. VPN active.

---

Read the entire prompt before starting.

## Client Parameters

The only required input is the **shortname**. Resolve everything else:

1. Query Postgres via `user-supercat-postgres-vpn`:
   `SELECT id, shortname, name FROM organizations WHERE shortname = '<shortname>' LIMIT 1;`
   If no row is returned, stop and report the error.
2. Set `ORG_ID` and `CLIENT_NAME` from the query result.
3. Set `RUN_DATE` to today (`YYYY-MM-DD`).
4. Set `REPORT_DATE_DISPLAY` to today in long form (e.g. "June 16, 2026").
5. Set `PERIOD_END` to the month before the run date (e.g. "May 2026").
6. Set `PERIOD_START` to 12 months before `PERIOD_END` (e.g. "May 2025").

**Run directory:** `Insightful Product 3.0/runs/{SHORTNAME}_{RUN_DATE}/`
Create `cache/`, `fragments/`, and `output/` subdirectories.

---

## Step 1 — Data Gathering

```bash
cd "Insightful Product 3.0"
source scripts/.venv/bin/activate
python scripts/data_gather.py \
  --shortname {SHORTNAME} \
  --org-id {ORG_ID} \
  --run-date {RUN_DATE}
```

The script writes all cache files to `runs/{SHORTNAME}_{RUN_DATE}/cache/`
including `gate_flags.md`.

After completion, verify `gate_flags.md` exists. Determine report mode:

| Mode | Condition |
|------|-----------|
| **Mode 1** (Standard) | LTM eCat orders > 0 OR LTM portal orders > 0 |
| **Mode 2** (Activation) | Zero commerce ever |
| **Mode 3** (Reactivation) | All-time commerce > 0 but LTM = 0 |

If Mode 2 or Mode 3, skip to **Mode 2/3 Handling** at the end of this prompt.
If Mode 1, proceed to Step 1b.

### Step 1b — Data Mass Assessment

After mode determination, compute **DATA_MASS_TIER** per the formula in
`authority/report_architecture.md` (Data Mass Assessment section). Read
`gate_flags.md` to resolve all inputs.

Write `cache/data_mass_tier.md`:
```
DATA_MASS_TIER: {TIER}
DATA_MASS_SCORE: {SCORE}/18
TIER_LABEL: {Full Intelligence | Strong Intelligence | Moderate Intelligence | Early-Stage Intelligence | Minimal Data}
```

If tier is `EARLY` or `MINIMAL`:
- The report still generates fully (all gated sections render if their gates pass)
- The Data Maturity Notice will be injected by the final assembler (Step 6)
- Flag in the checkpoint: "⚠ EARLY-STAGE DATA — report will include maturity disclosure"

### Checkpoint

Report to chat: mode, DATA_MASS_TIER, gate flags summary, query execution status
(ran / skipped / failed).

---

## Step 2 — Signal Detection Pass

Read `authority/signal_catalog.md` and all cache files. For each signal in the
catalog:

1. Check gate conditions against `gate_flags.md`.
2. Read relevant cache file(s).
3. Apply the detection threshold defined in the catalog.
4. If fired: compute `surprise_score`, `dollar_impact`, `actionability_multiplier`.
5. Compute `SIGNAL_RANK = surprise × dollars × actionability`.

Produce `cache/signal_rank.md` with:

- **Ranked manifest** — all fired signals ordered by SIGNAL_RANK descending.
- **Section signal density table** — per-section P0/P1/P2 counts; determines
  render order for the fluid sections (§2, §3, §4, §6 — highest density first).
  **§5 Team Intelligence is ALWAYS first** after Signal Summary, regardless of
  signal density. It is not part of the fluid ordering.
- **Top 7 signal summary candidates** — for the Signal Summary (§1).
- **Top 10 accounts** for mini-briefs — ranked by per-account signal density.
  Save also to `cache/top_accounts.md`.
- **Sections to skip** — any section with zero fired signals AND whose alternate include gate fails.

### Checkpoint

Report to chat: total signals fired (P0 / P1 / P2), section render order, top 3
signals by RANK, accounts selected for mini-briefs.

---

## Step 2.5 — Build Context Bundles (Optional but Recommended)

If generating sections via separate agents (recommended for comprehensive
output), build focused context bundles first:

```bash
cd "Insightful Product 3.0"
source scripts/.venv/bin/activate
python scripts/build_context.py \
  --shortname {SHORTNAME} \
  --run-date {RUN_DATE}
```

This produces `cache/section_NN_context.md` files — each containing the section
guide, shared rules, gate flags, confidence tiers, and all relevant cache files
for that section. A section agent receiving its context bundle has everything it
needs without reading dozens of individual files.

---

## Step 3 — Build Section Fragments

Read `authority/shared_rules.md` for universal formatting and prose requirements.
**PAY SPECIAL ATTENTION TO SECTION A0 (Editorial Voice)** — the narrative arc
and tone rules are the #1 priority for report quality.
**PAY SPECIAL ATTENTION TO SECTION A1 (Client-Facing Language)** — the audience
is a VP of Sales at a lighting/furniture manufacturer, NOT a SaaS product manager.
The terminology translation table is a hard rule. Do NOT use SaaS jargon in any
client-facing HTML.

Build sections in **render order** (from the signal density table in
`cache/signal_rank.md`). Sections are independent — build in parallel where
possible.

### Editorial Voice Mandate (read before building ANY section)

**This report must make the client say "holy shit, I need to keep paying for
this" — NOT "holy shit, everything is broken, we should churn."**

For EVERY section:
1. **Lead with the most impressive finding** — the thing that makes them proud
   of their business.
2. **Data-dense intelligence tables** come next — penetration views, category
   breakdowns, behavioral patterns, rep ladders. This is the "I didn't know
   that" layer.
3. **Opportunities** follow — cross-sell, activation, coaching, conversion.
   Frame as growth.
4. **Risks come LAST** — and are always contextualized. "$50K at risk" is
   manageable after "$8.6M in eCat orders."

**Doom headline ban**: Do NOT use `.callout.alert` for behavioral patterns,
channel shifts, or pricing trends. Those use `.callout.insight`. Reserve
`.callout.alert` for genuine P0 operational issues (stock-outs on top items,
critical data staleness).

### Section Build Process

For each section to build:

1. Read its guide from `operators/external/guides/section_NN_*.md`.
2. Read the relevant cache files referenced by the guide.
3. **Follow the NARRATIVE ARC rendering order** specified in the guide —
   subsections are numbered for reference but rendered in the arc order
   (intelligence → opportunity → risk).
4. Build the HTML fragment per the guide + shared rules.
5. **Confidence header check**: Verify a `<div class="data-confidence">` block
   appears immediately after the header metrics, BEFORE any subsection content.
   Every section (§2–§5) MUST have one. If missing, add it before proceeding.
6. **Language check**: Scan the fragment for any term banned in shared_rules
   Section A1 (e.g., "platform capture rate", "collaborative filtering",
   "platform GMV", "activation"). Replace with the approved equivalent.
7. **Self-check**: Read through the fragment. If the first 3 subsections are
   all negative/risk, the ordering is wrong — reorder.
8. Save the fragment to `fragments/section_NN.html`.
9. Save 2–4 highlight candidates to `cache/section_NN_highlights.md`.
   **Highlight candidates MUST include at least 1 positive finding.**

**Account Intelligence mini-briefs:** For each of the top 10 accounts in
`cache/top_accounts.md`, build a mini-brief within the account section. Each
mini-brief pulls from multiple cache files. Follow `section_02_accounts.md`.
**Within each mini-brief**, render spending trajectory and NBP (positive)
before decay and displacement (risk).

---

## Step 4 — Assemble Final Report

Read:

- `operators/external/guides/section_01_signals.md` (Signal Summary guide)
- `authority/html_report_template.html` (`<style>` and `<script>` blocks — copy VERBATIM)
- All `cache/section_NN_highlights.md` files
- All `fragments/section_NN.html` files
- `cache/signal_rank.md`
- `cache/gate_flags.md`

### Build order

1. HTML boilerplate + `<style>` block **verbatim** from template.
2. Header — client name, report type, period, bundle label.
3. TOC strip — only sections that rendered, in the order below.
4. **Signal Summary (§1)** — built from all highlights + signal_rank top 7.
   Write this section **last** (after all fragments are ready) so it reflects
   the full picture.
   **CRITICAL BALANCE CHECK**: Finding #1 MUST be positive (momentum,
   opportunity, or intelligence). At least 3 of 7 findings must be positive.
   Risk findings go in slots 5–7 only. At least 1 Priority Action must be a
   GROWTH action. If these checks fail, rewrite before proceeding.
5. **Team Intelligence (§5) — ALWAYS immediately after Signal Summary.** This
   is a fixed position. The VP of Sales sees their team first.
6. Remaining section fragments in signal-density render order (§2, §3, §4, §6).
   Skip sections marked skip in signal_rank.
7. Appendix — data source attribution only.
8. Footer + `<script>` block **verbatim** from template.

Replace all `{{PARAM}}` placeholders from gate_flags Org Identity.
Verify zero `{{` remain in the final HTML.

### Save

`output/{SHORTNAME}_{RUN_DATE}_intelligence_report.html`

---

## Step 5 — Static Check

```bash
cd "Insightful Product 3.0"
bash qa/eval/check_static.sh \
  "runs/{SHORTNAME}_{RUN_DATE}/output/{SHORTNAME}_{RUN_DATE}_intelligence_report.html" \
  {RENDERED_SECTION_COUNT}
```

`PASS` = clean. `WARN` = review. `FAIL` = fix before delivery.

---

## Final Report to Chat

1. Report mode and signal detection summary
2. Sections rendered (in order) with signal counts
3. Top 3 signals surfaced
4. Account mini-briefs built (list of customer names)
5. Static check result
6. Output file path
7. Confirmation: report ready for browser review

---

## Mode 2/3 Handling (Simplified)

Mode 2 (Activation) and Mode 3 (Reactivation) have insufficient commerce data
for signal detection. Skip Steps 2–4 and build directly from mode-specific
templates.

| Mode | Scope |
|------|-------|
| **Mode 2** (Activation) | Platform readiness + peer context only. No commerce sections. |
| **Mode 3** (Reactivation) | Historical commerce context + platform staleness + re-engagement framing. |

For both modes:

1. Complete Step 1 (data gathering) as normal.
2. Read mode-specific structure from `authority/report_architecture.md`.
3. Build the lean section set defined there (no signal detection, no ranked ordering).
4. Assemble and run the static check as in Steps 4–5.
