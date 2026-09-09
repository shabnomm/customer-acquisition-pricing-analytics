# Appendix — Data Handling & Pricing Robustness

## A. Data handling and reconciliation

I audited the five supplied sources (`plans`, `accounts`, `transactions`, `payouts`, `lifecycle`) for schema, nulls, duplicate IDs, key relationships, date ranges, and cross-file consistency.

**Snapshot control.** Mixed timestamp formats were parsed to UTC. I treated **2026-05-15 as an inclusive calendar-day snapshot** and excluded later records; **218 transactions** occurred after the snapshot and would otherwise create future leakage.

**Revenue.** `amount` is the primary transaction value, with `total` used only when `amount` is missing. **160 of 113,693 rows (~0.14%)** have neither value and are excluded rather than imputed. `purchase` and `reset` are positive revenue; `purchase_refunded` values are explicitly signed negative. Reset fees use their recorded transaction value rather than plan list price.

**Payout COGS.** The dedicated payout ledger is the canonical source. I use `real_disbursement_amount` for payouts disbursed by the snapshot. `total_disbursed_amount` is entirely null. Lifecycle `lifetime_total_payout` does not reconcile reliably to the payout ledger, so lifecycle is used for journey/maturity validation rather than financial COGS.

**Contribution.** Because the supplied data contain no platform-fee field:

**Observed contribution = net transaction revenue − realized trader payouts.**

All contribution figures are therefore **before platform fees**.

## B. Acquisition cohort

Acquisition is measured at the **customer level** using the first actual purchase and its plan. Economics are aggregated across all of that customer's accounts within a fixed **180-day window** to reduce right-censoring. For Stellar 1-Step 50K, mean 180-day observed contribution is **$726.50** (95% bootstrap CI: **$696.33–$755.07**). CAC scenarios in the memo are historical unit-economics scenarios, not causal media forecasts.

## C. Pricing methodology and break-even hurdle

Pricing analysis is restricted to **2024-11-01 onward** because earlier transaction capture is effectively incomplete. With no traffic/impressions or randomized prices, I estimate **adjusted observed promotional response**, not structural elasticity. Daily `log1p(purchases)` is modeled by plan using discount level, day-of-week, and year-month controls.

For historical contribution C, list price P, and discount d:

**Discount-adjusted contribution = C − dP**

**Required volume lift = C / (C − dP) − 1**

Observed promotional lift is compared with this hurdle. This is an optimistic first-pass screen because it assumes promoted customers retain full-price downstream economics. Instant 25K is excluded from a positive break-even hurdle because its historical contribution is already negative.

## D. Downstream-quality robustness

I compare mature customers whose **first purchase was discounted vs. full price**, including within-acquisition-month comparisons to reduce timing confounding. Discount-acquired cohorts show lower 180-day contribution across nearly all comparable plan-months:

| Plan | Avg. same-month contribution delta |
|---|---:|
| Stellar 1-Step 50K | **−$242/customer** |
| Stellar 1-Step 25K | **−$234/customer** |
| Stellar 2-Step 50K | **−$178/customer** |
| Stellar Lite 50K | **−$124/customer** |
| Futures Real 25K | **−$117/customer** |
| Stellar Lite 25K | **−$74/customer** |

This is **observational, not causal**: lower contribution may partly reflect the mechanically lower initial purchase price and differences in customer/campaign mix. Therefore deeper discounts should be judged on **incremental 180-day contribution**, not incremental purchases alone.

**Key limitations:** platform fees and acquisition-media data are unavailable; promotional response may retain campaign/holiday confounding despite calendar controls; historical geography is used only to define test cells, not infer market size.
