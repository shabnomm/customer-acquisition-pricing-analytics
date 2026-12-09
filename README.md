# Customer Acquisition & Pricing Analytics

An end-to-end product analytics case study using anonymized multi-source
business data to evaluate **customer acquisition economics** and
**pricing / promotion strategy**.

> **Portfolio note:** Organization, assessment, and recruiting
> references have intentionally been removed, and product plan names
> have been replaced with neutral labels (e.g. "Core 1-Step 50K").
> Raw datasets are not included.

## Business Questions

1.  Which customer segment should receive a fixed acquisition budget,
    and how should campaign performance be measured?
2.  Which product plans respond meaningfully to discounts, and when does
    additional demand justify the price reduction?

## Headline Findings

-   The strongest acquisition target was the Core 1-Step 50K plan: mean
    180-day observed contribution of **\$726.50 per customer** (95%
    bootstrap CI: \$696.33 to \$755.07).
-   One plan (Instant 25K) had **negative** average 180-day contribution
    (about −\$921 per customer) and should be excluded from acquisition
    promotions under current economics.
-   At a 30% discount, most plans' adjusted promotional response cleared
    the break-even volume hurdle; Core 1-Step 10K did not (5% observed
    vs 18% required).
-   Customers acquired at a discount showed lower 180-day contribution
    than full-price customers in the same month (for example, −\$242
    per customer on Core 1-Step 50K). This is observational, not causal.
-   Data quality issues were found and handled before any KPI was built:
    218 post-snapshot transactions excluded to prevent leakage, 160 of
    113,693 transactions (\~0.14%) with no usable monetary value
    excluded, refunds re-signed, and the payout ledger chosen as the
    canonical cost source after lifecycle totals failed to reconcile.

See [appendix.md](appendix.md) for method details.

## Data Sources

The analysis reconciles five operational datasets:

-   product / plan catalogue
-   customer accounts
-   purchases, refunds, and reset transactions
-   customer payouts
-   account lifecycle / journey information

Because the files originate from different systems, validation and
reconciliation are completed before business analysis.

## Data Workflow

``` text
Plans ──────────────┐
Accounts ───────────┤
Transactions ───────┼──> Validate & Reconcile
Payouts ────────────┤          │
Lifecycle ──────────┘          ▼
                         Canonical customer view
                                  │
                     ┌────────────┴────────────┐
                     ▼                         ▼
              Acquisition economics     Pricing analysis
                     │                         │
             180-day contribution      Promotional response
                     │                  vs break-even hurdle
                     └────────────┬────────────┘
                                  ▼
                         Business decisions
```

## Data Validation & Reconciliation

  -----------------------------------------------------------------------
  Issue                               Treatment
  ----------------------------------- -----------------------------------
  Missing transaction monetary values Use `amount` as primary revenue
                                      field and `total` as fallback;
                                      exclude rows with neither usable
                                      value

  Refund values stored as positive    Apply a negative sign using
                                      `transaction_type`

  Records beyond the snapshot         Exclude future information to
                                      prevent leakage

  Payout values inconsistent across   Use the dedicated payout ledger as
  sources                             the canonical financial source

  Customers with multiple accounts    Aggregate economics at customer
                                      level

  Different observation lengths       Use a fixed 180-day acquisition
                                      window

  Platform fees unavailable           Report observed contribution before
                                      platform fees and state the
                                      limitation
  -----------------------------------------------------------------------

Core metric:

**Observed Contribution = Net Purchase & Reset Revenue − Realized
Payouts**

The fixed 180-day window reduces right-censoring because payouts can
occur substantially later than the initial purchase.

## Acquisition Analysis

Acquisition performance is evaluated at the **customer level**, because
one customer can purchase or reset multiple accounts.

For sufficiently mature customers, the analysis aggregates:

-   purchase revenue
-   refund adjustments
-   reset revenue
-   realized payouts
-   180-day observed contribution

Plans are compared using average and median contribution, downside risk,
payout incidence, reset monetization, and bootstrap confidence
intervals.

Historical contribution is used as a **break-even CAC benchmark**, not
as guaranteed paid-media ROI, because the supplied data does not contain
advertising spend, impressions, or channel-level CAC.

### Measurement Framework

``` text
Small randomized test
        ↓
Measure incremental CAC
        ↓
Observe customer contribution
        ↓
Compare CAC with realized economics
        ↓
Scale / stop / reallocate
```

Primary KPI: **incremental customer contribution**.

Guardrails include CAC, payout incidence, refund rate, reset revenue,
payback period, and downside contribution.

## Pricing & Promotion Analysis

Historical discounts are observational rather than randomized.
Promotional periods also overlap with campaign and calendar effects, so
raw purchase differences are not treated as causal price elasticity.

Daily purchase volume is modeled by plan using:

-   discount level
-   day-of-week controls
-   year-month controls

The resulting metric is described as **adjusted observed promotional
response**.

For historical contribution `C`, list price `P`, and discount rate `d`:

``` text
Discount-adjusted contribution = C − dP
Required volume lift = C / (C − dP) − 1
```

Observed promotional response is compared with this break-even volume
hurdle.

The decision question becomes:

> Did the promotion generate enough additional demand to compensate for
> the price subsidy?

## Downstream Effects

Discount-acquired and full-price cohorts are compared on 180-day
customer contribution.

These comparisons are treated as **observational signals, not causal
estimates**. Lower contribution can partly reflect the mechanically
lower initial purchase price and differences in customer or campaign
mix.

Deeper promotions should therefore be evaluated using **incremental
contribution**, not purchase volume alone.

## Key Analytical Principles

-   Validate financial fields before building KPIs.
-   Prevent snapshot leakage.
-   Use the financial ledger that best represents realized economics.
-   Match the unit of analysis to the business decision.
-   Use fixed observation windows for cohort comparisons.
-   Separate historical unit economics from causal acquisition ROI.
-   Separate promotional correlation from causal price elasticity.
-   Optimize contribution rather than raw conversion or purchase volume.

## Repository Structure

``` text
.
├── analysis.ipynb
├── appendix.md
├── README.md
└── requirements.txt
```

Raw datasets are intentionally excluded.

## Tech Stack

-   Python
-   pandas
-   NumPy
-   scikit-learn
-   Matplotlib
-   Jupyter Notebook
-   CSV / JSON / Parquet processing

## Running the Analysis

Install dependencies:

``` bash
pip install -r requirements.txt
```

Place the required source datasets in the notebook's expected local data
directory, then run:

``` bash
jupyter notebook analysis.ipynb
```

## Limitations

The available data does not include platform fees, paid-media spend,
impressions, traffic, or randomized pricing assignments. Therefore:

-   contribution is a proxy rather than fully loaded profit;
-   historical customer economics are not guaranteed acquisition ROI;
-   promotional-response estimates remain observational despite calendar
    controls;
-   randomized acquisition and pricing experiments are needed for causal
    measurement.

## Future Improvements

-   Automate schema and cross-source reconciliation checks.
-   Build a reusable customer-level contribution table.
-   Incorporate channel-level spend and CAC.
-   Add platform-fee economics.
-   Implement randomized pricing holdouts.
-   Monitor cohort contribution and payout risk in a reusable dashboard.

## Disclaimer

This repository is shared for analytical portfolio purposes.
Organization-specific references have been removed, and proprietary/raw
source datasets are not distributed.
