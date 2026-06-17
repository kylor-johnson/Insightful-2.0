# Section 06 Highlights — Platform & Feature Utilization
## Hubbardton Forge (hfg) · 2026-06-16

### Candidates

1. **Inventory data 300 days stale — stock intelligence completely blocked**
   Last updated August 20, 2025. Reps cannot see real-time availability for 1,082 active products, and every demand-inventory crossover analysis in this report is unavailable. SIG-RISK-03 escalated to P1. [→ §platform]

2. **9 platform entities frozen since August 2025**
   Inventories, price levels, contract prices, sales quotas, kit items, and 4 additional entities all last refreshed 300 days ago. A single bulk import session would restore these capabilities. signal_id: SIG-RISK-03. [→ §platform]

3. **Recurring customer import failures — 4 rows rejected daily**
   Lines 1724–1727 fail with invalid price code 't' on every automated sync, leaving these customer records inaccessible to reps indefinitely until the source data is corrected. signal_id: derived. [→ §platform]

### Priority Action Candidates

- **HIGH** — Refresh inventory data (300 days stale). A single import restores stock-availability intelligence for 1,082 products and unblocks demand-inventory analysis for future reporting.
