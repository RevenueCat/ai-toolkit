---
name: forecasting
description:
  Use this skill whenever the user asks for a forecast, projection, extrapolation, or run-rate
  (MRR, ARR, revenue, or subscribers N months out; revenue to the end of the month or year), or
  asks what ad spend or acquisition is needed to hit a growth target. Also use it when the user
  asks for predicted or projected LTV (e.g. 12- or 24-month) of an experiment's variants or of a
  cohort, or whether a variant will earn more over time. Load it before pulling charts for the
  projection.
---

# Forecasting

Use `querying-charts` for chart mechanics and for reading the metrics. This skill covers turning
them into a projection.
Prefer MCP `get-chart-options-schema` / `get-chart-data` over `rc charts show` — the CLI surface
does not expose the expiration-month segmentation and selectors this playbook needs.

Pick the section that matches the ask:

- **Month-by-month MRR/ARR** (including solve-for-spend, and **"in one month" / "in N months"**)
  → churn line + Steps below — short horizons are N steps of that line, not a net-movement trend
- **Revenue to end of month/year** → Rest-of-period run-rates (do not run the MRR Steps)
- **Low/base/high or "N months out"** → Scenario forecasts (use the churn line when projecting
  MRR/subs)
- **Predicted LTV of experiment variants** ("12/24-month predicted LTV for A vs B", "can I roll
  out B?") → Predicted LTV for experiment variants (load `experiment-analysis` too, for reading
  the experiment). Do not load `querying-charts` for this ask.
- **Underspecified** ("forecast", "predict the future", no metric/horizon) → default to a
  **12-month MRR** projection and run the MRR Steps; say that default out loud. On annual-heavy
  books the Status snapshot will not fill every forecast month — use the expiration months it
  has, leave empty annual months at zero due (do not invent fill-in), keep rolling short-duration
  due and inflows, and say that the annual schedule only covers the live book's next cycle.

## The churn line

For month-by-month MRR or ARR — including solving for the spend or new subscriptions needed to hit
a target, including when the user already gave you churned MRR, spend, or efficiency numbers, and
including short asks like "what will MRR be in one month" or "in two months" — churned MRR in a
month is:

    churned MRR[m] = MRR up for renewal in m × (1 − renewal rate)

### Short horizons (1–2 months, or any small N)

"In one month" / "in two months" / "by next month" is still the churn line — **N forward steps**,
not a rest-of-period run-rate and not an average of recent net MRR movement.

1. Read Status `expiration_month` **Total MRR** for every calendar month that overlaps the window
   (e.g. remaining current month + next month for ~30 days out; two full months for "in two
   months").
2. Each step: `churn[m] = due[m] × (1 − rate)` per duration; roll P1M/P3M due past the snapshot;
   leave empty annual months at zero due.
3. Add inflows from recent new/resub/expansion only.
4. Step the stock: `MRR[m+1] = MRR[m] − churn[m] + inflow[m]` — once for N=1, twice for N=2, …
5. One script. Net movement / frozen churned MRR may appear as a diagnostic gap only —
   never as a second method that sets the headline number, and never `annual_base / 12`.

Correct — one month ahead (same idea for N=2 with two months in the loop):

    # due from Status expiration_month (measure=mrr), not base/12
    due_annual_next = 28316.52          # e.g. Oct Total MRR for P1Y
    due_monthly = monthly_base          # standing P1M book
    churn = due_annual_next * (1 - r_annual) + due_monthly * (1 - r_monthly) + ...
    mrr_next = mrr_now - churn + inflow_run_rate

Get the **renewal rate from Subscription Retention or Cohort Explorer** (chart literals only) —
not from `observed_churned ÷ base`, not from Set-to-Renew %. The rate applies to the **due slice**
for that duration (for monthlies due ≈ stock; for quarterlies and longer terms, never take
`churned ÷ full base` and then apply it to the due slice — that understates churn).

**Get "MRR up for renewal" from Subscription Status** for the current cycle of the live book:

    get-chart-data(
      project_id="<id>",
      chart_name="subscription_status",
      realtime=true,
      resolution="<id from options schema>",
      start_date="<YYYY-MM-DD>",
      end_date="<YYYY-MM-DD>",
      segment="expiration_month",
      selectors="{\"measure\": \"mrr\"}",  # JSON string, not an object; not active_subscriptions
      limit_num_segments=24,               # so later months are not folded into Other
      # optional: filters="[{\"name\": \"product_duration\", \"values\": [\"P1Y\"]}]"
    )

Use the same `get-chart-data` pattern for Retention / Cohort Explorer / MRR / MRR Movement — but
**do not** copy Status-only fields (`segment=expiration_month`, `limit_num_segments`,
`selectors.measure`) onto those charts; take segment/filters/selectors from each chart's options
schema (`get-chart-options-schema` with `"realtime": true`).

Each segment is a calendar month when currently active subscriptions' periods end. Use **Total
MRR** only as `due[m]`. Set to Renew / Cancel / Billing Issue are near-term intent labels — not
forecast renewal rates. Status is a snapshot of the live book only — still model new / resub /
expansion from MRR Movement (or the user's spend plan) as inflows. If you cannot pull due at all,
ask for the renewal schedule rather than using `annual_base / 12`.

### Due and rate by duration

| Duration              | Due (Status available)                                                                                                  | Due (Status unavailable)                                                   | Rate                                                                          |
| --------------------- | ----------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------- | ----------------------------------------------------------------------------- |
| **P1Y**               | Total MRR by `expiration_month` (first + repeat of the live book). Empty far months stay empty — do not invent fill-in. | Prior-year P1Y new + resub in M (misses repeat anniversaries — state that) | Retention Y1 / Cohort (`subscription_type = new` when using Retention)        |
| **P1M**               | Near-term expiration buckets, then roll ≈ standing monthly base each later month                                        | Standing monthly base                                                      | Retention / Cohort (or movement `churned / due` where due ≈ base)             |
| **P3M / other fixed** | Near-term buckets, then roll ≈ base / term-months                                                                       | base / term-months                                                         | Retention / Cohort (or movement `churned / due`, never `churned / full base`) |
| **P1W**               | Standing weekly base, once per month                                                                                    | Standing weekly base                                                       | 4-week survival from weekly Retention (`S_{k+4} / S_k`), not one week's rate  |

Wrong — annual due as a flat fraction of the stock:

    annual_due = annual_base / 12          # or due_frac = {"annual": 1/12}

Wrong — back-solving a residual so modeled churn matches observed:

    repeat_annual = observed_annual_churn - annual_due[m] * (1 - rate)
    churn_annual = annual_due[m] * (1 - rate) + repeat_annual      # then projected

Wrong — fixed-term rate on the full stock:

    rate = 1 - churned_P3M / p3m_base      # then churn = (p3m_base/3) * (1 - rate)  → understates

Wrong — second model after a gap (blended / net movement / "calibrated" churn):

    # after due*(1-rate) disagrees with last month's churned MRR:
    project(net_fn)  or  mrr *= (1 - blended_churn) + inflow   # never

Correct:

    # due: subscription_status, measure=mrr, segment=expiration_month, filter product_duration=P1Y
    annual_due = {"2026-11": 17.32, "2027-02": 6.66, ...}   # Total MRR per expiration month
    # rate: Subscription Retention Y1 or Cohort Explorer — not Set-to-Renew %
    churn_annual[m]  = annual_due[m] * (1 - renewal_rate_annual)

    # monthly: expiration-month for the next cycle, then due ≈ standing monthly_base thereafter
    churn_monthly[m] = monthly_due[m] * (1 - renewal_rate_monthly)
    # quarterly: due ≈ p3m_base/3; rate from Retention (or churned_P3M / due, not / p3m_base)

## Steps (month-by-month MRR/ARR only)

Do not use these steps for rest-of-period revenue run-rates — use that section instead.

1. Pull MRR segmented by `product_duration` for the current stocks.
2. Pull **Subscription Status** with `get-chart-data` as in the example above (selectors
   `{"measure": "mrr"}`, `segment=expiration_month`, high `limit_num_segments`), filtered by
   `product_duration` for each duration you model. Read **Total MRR** per expiration month into
   the script as `due` only. Roll P1M/P3M/P1W due past the
   snapshot per the table; leave empty annual months empty.
3. Pull rates from **Subscription Retention or Cohort Explorer** — not Set-to-Renew % from status.
   Every rate literal in code must appear in a prior tool output.
   - `start_date` is four years before today for every duration, as in the LTV section below.
   - Before using the curve, print how far it goes and how many subscriptions reached the last
     renewal you use. If it stops short of the horizon, say how many periods are observed, and
     call anything past that an extension and an assumption in the answer.
4. Pull MRR Movement for **new / resub / expansion run-rates only** (inflows). Do not feed
   churned MRR, net movement, or a blended churn rate into the projection. Churn in the script
   must be `due[m] × (1 − rate)` — never `project(net_fn)` / a fit on net MRR
   movement / `mrr * (1 - blended_churn)`.
5. Compute in **exactly one** script shaped like the Correct block. If month-1
   modeled churn ≠ observed, print the gap as a diagnostic only — do not run a second,
   calibrated, blended, or net-movement projection, and do not add a residual. The renewal-due
   result is the central answer.
6. Present that central case, the range and what drives it, and the gap diagnostic if any. Call a
   number a floor or ceiling only if every stated assumption biases it that way.

## Rest-of-period run-rates

For "revenue until the end of the month/year" and similar — not the MRR Steps above:

- Today is incomplete. Exclude it from the daily average, or say that you excluded it.
- Give a range or state the observed day-to-day volatility. A bare point estimate is not a
  forecast.
- Triangulate two methods — elapsed-day pace, and the prior period's shape applied to the current
  one — and say which you weighted and why.
- Prefer splitting out MRR already locked via Subscription Status expiration months in the
  remainder of the period, rather than assuming renewals are spread evenly. That locked piece is
  the Total MRR row (`measure=mrr`, `segment=expiration_month`). Do not split that row into the
  set-to-renew half and the set-to-cancel half, and do not apply a retention rate to the
  set-to-renew half. The rate on Total MRR comes from Subscription Retention.
- Put the headline numbers in the chat answer; do not defer them to a chart or artifact.

## Scenario forecasts

For low / base / high cases or "N months out":

- Each case names the driver that differs (acquisition rate, renewal rate, a pricing change
  working through the base), not a multiplier on the same number.
- Commit to a central case; a range alone does not answer the question.
- Every renewal or retention rate in the simulation comes from a chart pull for this account.
  Published benchmarks are context, not inputs.
- "N months out" ends N months from today. If the model is anchored on the last complete month,
  say so and name the end month.
- When the metric is MRR or subscribers, use the churn line above for the retention side.

## Predicted LTV for experiment variants

Use this section when the user wants predicted 12- or 24-month LTV per variant, or asks whether a
variant that wins on early revenue will still win once renewals play out. RevenueCat does not
return an LTV prediction per variant, and Prediction Explorer cannot be filtered to an experiment.
So build the estimate from two things: each variant's own cohort, and this project's renewal
history for comparable products. Call it your estimate.

### Call budget

Three turns. Every chart goes out together; a follow-up chart is another full turn.

1. `get-experiment` and `get-experiment-results`, once, in one turn. Do not call
   `get-chart-options-schema`.
2. The chart calls below, all in the next turn: one `revenue` call per product, one
   `subscription_retention` per duration and store, and one `cohort_explorer` per duration and
   store. The retention call is not split by product.
3. One script, then the answer.

Do not load `querying-charts`. The ids below are the realtime chart ids. Pass only parameters
named here. Do not add a field the tool does not take (for example `end_date_note`).

### Inputs

Pull all of these before computing:

1. **Variant cohorts.** Use `get-experiment` (with the `expand` values from `experiment-analysis`)
   and `get-experiment-results`. For each variant and product segment, read:
   - Customers and Paid customers
   - Active subscribers and Active subscribers (set to renew)
   - Trials completed, Trials converted, and Active trials (set to renew / set to cancel)

   Take every count, including Customers, from the same results call. If you filter by
   `exposure_status`, every count comes from that filtered call.

   Every product on the offering is a row in the answer. A product with no results segment has
   0 payers and adds nothing. Do not drop it, and do not pull a chart for it.

2. **Price per cycle, per product.** One realtime `revenue` call per product, in the chart turn.
   `resolution` is `"2"` (month). `start_date` and `end_date` cover the experiment's start through
   today. `aggregate` is `["total"]`. `segment` is `subscription_renewal_cycle_group`. Filter by
   that product's `product_id`, and by `country` when the experiment is limited to countries.
   `selectors` is `{"revenue_type": "proceeds"}` unless the user asked for revenue. Say which
   `revenue_type` you used. Do not call this chart again for another `revenue_type`.
   Each cycle group has its own price: Revenue ÷ Transactions inside that group. Do not average
   the groups into one price. Match the groups in the response. Cycle 1 is the first paid period,
   including a paid introductory offer; Cycles 2, 3, and 4 are the next paid periods; the last
   group (Cycle 5+) is every later paid period and is the final grouped-cycle price. Ignore Cycle 0
   (a free trial). Do not apply the Cycle 1 price to a renewal.
   A group with zero transactions has no observed price. Do not fill it from Cycle 1.
   - A renewal whose own group has transactions uses that group's price.
   - Cycle 5 and later use the Cycle 5+ price when that group has transactions.
   - A renewal whose group is empty uses the Cycle 5+ price when that group has transactions.
     If Cycle 5+ is empty too, use the last renewal group that has transactions (Cycle 4, then 3,
     then 2) and say so. If no renewal group has transactions, that renewal uses `indicative_price`
     from `get-experiment`. Call it the catalog US price.
     Do not call `get-product-store-state` for this price. It accepts only `project_id` and
     `product_id` and returns every territory. When a product has no transactions in any cycle,
     every cycle uses `indicative_price`. Call it the catalog US price.
3. **Renewal curve for the duration and store.** One realtime `subscription_retention` call per
   distinct duration and store, in the same chart turn. Do not also call it by `product_id`.
   - `resolution` is `"4"` (year) for annual, `"2"` (month) for monthly, `"1"` (week) for weekly.
   - `start_date` is four years before today for every duration. `end_date` is today. A 12- or
     24-month horizon needs many mature renewals — monthly through k = 12 or 24, weekly through
     k = 52 or 104, annual through k = 1 or 2 — from cohorts that had time to reach them. A window that
     only covers the first renewal leaves the rest of the curve unobserved.
   - Filters are only `product_duration` (for example `P1Y`) and `store` (for example `app_store`
     or `rc_billing`). Do not add `product_id`, a product segment, `country`, `first_country`, or
     `subscription_type`.
   - The values alternate between an absolute count and a relative %, one pair per renewal.
   - The Total row's relative value for renewal k is S_k: the share of starting subscriptions
     that reached renewal k, counting only cohorts that had the chance.
   - That Total row blends every product with that duration and store. It is a borrowed blended
     curve, not any one plan's own curve. Say so wherever you use it.
   - Use complete periods only. Read every complete S_k out through the last renewal inside the
     horizon. A non-zero S_1 is not a reason to drop later periods.
   - Do not issue another retention call. Do not change resolution, do not filter or segment to a
     product, and do not pull per-cohort retention.
   - An empty or all-zero Total row means that duration and store has no history, not 0% renewal.
     Use the no-history scenario below. Do not hunt with another call.
4. **Set-to-renew share at the same age.** One realtime `cohort_explorer` call per duration and
   store, in that same chart turn, so a borrowed curve can be adjusted without another turn.
   - `resolution` is `"2"`.
   - `start_date` is about a year before enrollment. `end_date` is today. The four-year window
     belongs on the retention chart only.
   - The same `product_duration` and `store` filters as the retention call. No other filters.
   - `selectors: {"cohorting_date": "customer_first_purchased_at", "measure": "subscriptions_set_to_renew", "period_resolution": "month"}`
   - Read the share still set to renew at the variant's age. The variant's age is the months from
     the middle of the enrollment window to today. Enrollment starts at `started_at`. It ends at
     `paused_at` when the experiment was paused and never resumed, otherwise at `stopped_at`, or
     today if it is still running. A `resumed_at` that is null or not later than `paused_at` means
     it never resumed. When the results have an `iteration`, enrollment starts at its `started_at`
     instead, and ends no later than its `ended_at` when that is set.
   - Do not call `cohort_explorer` again for another measure.

### Which curve each plan gets

The retention call is one borrowed blended curve for that duration and store. It is never the
plan's own curve, including when the test left the plan's trial, intro offer, and price unchanged.

- **The test did not change that plan's trial, intro offer, or price**: use the blend as-is. The
  curve source is borrowed blend.
- **The product is new, or the test changes its trial, intro offer, or price**: the same blend is
  the borrowed curve. Adjust it with the variant's cancel signal, using the `cohort_explorer`
  result from the chart turn. That share is the same duration-and-store blend, not one product.
  Do not issue another chart call to decide this. When variant paid is 0, there is no ratio and
  the plan adds no payers.

      adj      = (variant set-to-renew ÷ variant paid) / (blend set-to-renew share at same age)
      S'_k     = min(S_k × adj, 1)
      # if the first renewal is still ahead (e.g. annual), also cap S'_1 at the variant's
      # set-to-renew ÷ paid: cancelled subscribers do not renew

  The cap only limits that adjusted first renewal. It does not replace the blend. An unchanged
  plan keeps the borrowed blend. The set-to-renew count is an input to `adj` and this cap only.
  Apply the cap in code and do not discuss it. The script prints the LTV table only. It does
  not print the set-to-renew count, the share, or `adj`. The answer does not mention set-to-renew:
  not how many subscribers are still set to renew, and not a case where everyone still set to
  renew actually renews.
  Each variant gets its own `adj` from its own counts. Never apply one variant's adjusted curve
  or rate to another variant's plan when that plan is what the test changed.

- **A paid intro offer shorter than the plan's period** (for example $3.99 for one month, then
  $69.99 a year): the intro payment is Cycle 1 and the first full-price payment is Cycle 2. Model
  it in two steps.
  1. Intro to the first full-price payment. When every intro period in the variant has ended and
     the first full-price period is still running, this step is observed: converted = that
     product's Active subscribers, and `step1 = converted ÷ paid`. Otherwise converted is unknown.
     Active subscribers mixes subscribers still in the intro with subscribers who already paid the
     full price, and set-to-renew is the same mix. The results have no count of subscribers in the
     first full-price period. Do not form `step1` or `adj_full`, and do not treat Active
     subscribers as converted. The base counts the intro payment for every intro payer and no
     full-price payment. In the same script, print labelled scenarios that convert every
     intro payer at 0 and at 1, and at a rate the user named. Name each rate as an assumption. Do
     not take a rate from a benchmark or another variant. Those scenarios use the borrowed blend
     with no adjustment. When the blend has no complete renewal, the scenario stops at the first
     full-price payment and says later renewals have no history. Say that the renewal adjustment
     is omitted because converted is unknown.
  2. Full-price renewals, only when step 1 is observed. Borrow the blend and adjust it over the
     converted subscribers, not over every intro payer. Read the blend share at the full-price
     age: the variant's age minus the intro length.

         adj_full = (variant set-to-renew ÷ converted) / (blend set-to-renew share at full-price age)
         S'_k     = min(S_k × adj_full, 1)
         # cap S'_1 at set-to-renew ÷ converted

     Renewal k of the full-price plan has probability `step1 × S'_k`. Dividing set-to-renew by all
     intro payers counts the intro drop-off twice: once in step 1 and again inside `adj`.
     When the blend has no complete renewal, the ceiling for S'_1 is set-to-renew ÷ converted,
     and `step1` still multiplies that ceiling. set-to-renew ÷ paid counts the drop-off twice.
     When converted is 0, the base has no full-price renewal.

- **The blend has no complete renewal**, for example the project's first annual plan: there is no
  curve to borrow. The variant's set-to-renew ÷ paid share is a ceiling for the first renewal.
  For a paid intro whose step 1 is observed, that ceiling is set-to-renew ÷ converted, and
  `step1` still multiplies it. When converted is unknown, use the unobserved scenarios above
  instead of this ceiling.
  Run it as a scenario: at the ceiling, and at lower renewal rates that you label as assumptions
  (or rates the user names). Say that no history backs any of the cases.
- **The blend has only one complete renewal**: keep that S_k for its own step. A later complete
  relative value of 0 is S_k = 0. A missing tail stays missing. Do not fill it from another
  store's year-2 ratio, and do not fit a rate to one cohort. Say the tail was not observed.

### Computation

Run all of this in one script:

- Every number in the answer, including the low/base/high range and any price sensitivity, is a
  value this call printed. Print the LTV table. Do not print the set-to-renew count, the share,
  or `adj`. Price each cycle in this call with the same fallback order as the price
  section:
  - A renewal whose own group has transactions uses that group's price.
  - Cycles 5 and later use the Cycle 5+ price when that group has transactions.
  - An empty renewal group uses the Cycle 5+ price when that group has transactions. If Cycle 5+
    is empty too, use the last renewal group that has transactions (Cycle 4, then 3, then 2) and
    say so.
  - Only if no renewal group has transactions, that renewal uses `indicative_price` from
    `get-experiment`. The printed line says catalog US price.
  - When a product has no transactions in any cycle, every cycle uses `indicative_price` as the
    main figure. The printed line says catalog US price.
    Do not estimate a net price in prose, and do not attach a printed result to a different price
    than the one the code used.
- Compute the enrollment midpoint from `started_at` and the end field above. Do not type those
  dates in. The variant's age is the months from that midpoint to today.
- A product with no results segment contributes 0 payers and 0 to the sum. Include it in the
  per-plan breakdown the code prints.
- Count the horizon from each plan's first full-price payment, not from today: the payment after a
  free trial, or the first full-price payment after a paid intro. A paid intro comes before that
  point and always counts. This lines up both variants' renewals, whatever the trial or intro
  length. Do not add realized LTV to date on top of a forward projection: realized revenue is
  already inside the window.
- A renewal due exactly at the horizon counts, so 12 months runs through the first annual renewal
  and 24 months through the second. State this convention in the answer.
  - Monthly: k = 1..12 for 12 months and 1..24 for 24 months.
  - Weekly: k = 1..52 for 12 months and 1..104 for 24 months.
  - Annual: renewal k = 1 at 12 months, and k = 1..2 at 24 months.
- Use every complete observed S'_k. S_0 = 1. Past the last complete period, extend only when at
  least two complete step ratios S_k / S_(k−1) exist. The extension is the average of the last few
  of those ratios, capped at 1, and you say the tail is extended. One complete step is not a rate.
  Do not repeat it across the horizon, and do not fit a rate to a single cohort. A complete
  relative value of 0 is S_k = 0. When every renewal inside the horizon has a complete relative
  value, including 0, the answer is that base only. A rate you make up does not go in the answer.
  A rate the user names is the only extra case, and only for a period the chart leaves incomplete.
- LTV per payer is the Cycle 1 price plus each renewal probability times that renewal's price.
  Renewal k is paid cycle k+1. Cycles 5 and later use the Cycle 5+ price (or the fallback in the
  price section when that group is empty). Do not multiply one price by an expected payment count.
  For a paid intro whose step 1 is observed, LTV per intro payer is p1 + step1 × p2 + step1 × Σ
  S'_k × p(k+2). When step 1 is not observed, the base is p1, and each scenario substitutes its
  labelled rate for step1 and the unadjusted blend for S'.
- Pending trials. Trials set to cancel add none.
  - When Trials completed is greater than zero, expected trial payers = Active trials (set to
    renew) × that variant's Trials converted ÷ Trials completed.
  - When Trials completed is zero and Active trials (set to renew) is greater than zero, do not
    divide. The pending-trial contribution is unknown. The base figure counts only customers who
    have already paid. In the same script, also print labelled scenarios that convert
    those active trials at 0 and at 1, and at a rate the user named. Name each rate as an
    assumption. Do not take a rate from a benchmark or from another variant. Keep these scenarios
    separate from the renewal low/base/high range.
  - When there are no active trials set to renew, pending trials add nothing.
- Per variant: predicted LTV per customer = Σ over products of (payers + expected trial payers) ÷
  Customers × LTV per payer. When the pending-trial contribution is unknown, this sum uses paid
  customers only, and the trial scenarios are separate printed lines.

Wrong:

    price = revenue / transactions              # one price, or the intro cycle, for every payment
    ltv = price * (1 + sum(s))
    rates = [0.90] * 23                         # one observed step repeated, or a rate typed in
    own_curve = duration_store_total            # that Total row blends every product
    trial_payers = renewing_trials * converted / completed  # completed is 0
    ltv = realized_ltv_per_customer + future_12m_from_today
    renewals = active_subscribers * rate        # counts set-to-cancel subscribers as renewing
    s1 = set_to_renew / paid                    # replaces the borrowed blend
    tail = other_store_s2 / other_store_s1      # missing renewal filled from another store
    adj = (str_b / intro_payers_b) / blend_str_share  # paid intro: drop-off counted twice with step1
    ceiling = (str_b / paid) * step1            # paid intro, no history: drop-off counted twice
    step1 = active / paid                       # intro still running: Active is not converted
    base = p1 + active * p2                     # full-price payers are not a results count

Correct:

    # revenue chart, segment subscription_renewal_cycle_group
    # renewal k uses cycle k+1; cycles 5+ share the final grouped price; never reuse cycle 1
    p1 = rev[1] / txn[1]
    p_k = price_for_cycle(k + 1)
    s = retention_total_relative                # complete S_k; this row is a borrowed blend
    adj = 1                                     # or (str_b / paid_b) / blend_str_share when adjusted
    ltv_payer = p1 + sum(min(s[k] * adj, 1) * p_k for k in renewals_in_horizon)
    # paid intro, step 1 observed: step1 = converted / intro_payers
    # adj_full = (str_b / converted) / blend_str_share
    # unobserved intro: base = p1; scenarios use a labelled rate and the unadjusted blend
    ltv_intro_payer = p1 + step1 * (p2 + sum(min(s[k] * adj_full, 1) * price_for_cycle(k + 2)
                                             for k in renewals_in_horizon))
    # trials: converted / completed only when completed > 0
    ltv_customer_b = sum((paid[p] + trial_payers[p]) / customers_b * ltv_payer[p] for p in plans_b)

### Presenting

- Show a table per variant with these columns: customers, payers by plan, the curve source for
  each plan (borrowed blend, borrowed blend + adjusted, or scenario), the Cycle 1 price and the
  renewal prices used, and 12- and 24-month LTV per customer. One row per product on the offering,
  including products with 0 payers. Add the difference between the variants. When a renewal used
  the catalog price, say so in that row.
- Name the enrollment start and the enrollment end, and which field the end came from
  (`paused_at`, `stopped_at`, the iteration's `ended_at`, or today).
- When every renewal inside the horizon has a complete relative value, including 0, give the base
  only. Do not add a low or high case, and do not include a renewal rate you made up. A rate the
  user names is the only extra case, and only for a period the chart leaves incomplete. Keep any
  such case separate from the experiment's conversion credible interval and from the pending-trial
  scenarios.
- Give the recommendation only after the projection. If the projection disagrees with realized LTV,
  say so and say why.
- If the user asks again, reuse the same inputs. If a number changes between turns, say what
  changed. If the user cites a number you did not give in this conversation, say you do not see
  it; do not reconstruct a reason for it.

## Prediction Explorer

Prediction Explorer models cohort LTV, not churn. Use it for payback or LTV cross-checks when the
question asks for them; it does not replace the churn line above. It cannot be filtered to
experiment variants, so it does not replace the variant estimate above either.

## Docs

Check these pages before answering from memory, and cite the one you used. Append `.md` to a
URL for Markdown. For anything not listed, find the page from
https://www.revenuecat.com/docs/llms.txt.

- [Prediction Explorer](https://www.revenuecat.com/docs/dashboard-and-metrics/charts/prediction-explorer): predicted lifetime value
- [MRR chart](https://www.revenuecat.com/docs/dashboard-and-metrics/charts/monthly-recurring-revenue-mrr-chart): how MRR is calculated
- [Charts](https://www.revenuecat.com/docs/dashboard-and-metrics/charts): every chart and metric definition
