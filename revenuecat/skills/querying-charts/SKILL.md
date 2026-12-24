---
name: querying-charts
description:
  Use when the user asks about RevenueCat data, analytics, charts, or KPIs — querying charts with
  get-chart-options-schema and get-chart-data (including how many purchases, subscriptions, trials,
  or conversions happened), interpreting subscription metrics, or sharing dashboard chart links. For
  forecasts, projections, or run-rates, use the forecasting skill.
---

# Querying RevenueCat charts

When querying a RevenueCat chart, follow this workflow:

1. Use `get-chart-options-schema` to discover a chart's available options.
2. Use `get-chart-data` with the right options to retrieve the chart data.
3. Analyze the data, using scripts for any non-trivial arithmetic.

Via the `rc` CLI (see the `cli` skill): `rc charts list` to list charts, `rc charts options <chart>`
for the schema, and `rc charts show <chart>` for the data.

Use `chart_name` exactly as the tool lists it (`customers_new`, not `new_customers`). A dashboard
chart page may end in `_v3` (`/charts/revenue_v3`); drop the suffix to get the `chart_name`
(`revenue`).

To avoid clogging the context, start with defined timeframes and a coarser resolution, then narrow
down.

## 1. Discover chart options with `get-chart-options-schema`

- Treat `get-chart-options-schema` as the source of truth for each chart before calling
  `get-chart-data`. It returns the chart's supported `resolutions`, `filters`, `segments`, and
  `user_selectors`. Always call this tool with `"realtime": true`. Later `get-chart-data` calls must
  use string IDs exactly as returned here.
- `filters` are the dimensions you may later constrain in `get-chart-data`.
  - Each filter has:
    - an `id` to later use as the filter `name`.
    - a `value_mode` that tells you how to choose valid values:
      - `inline_enum` means you must use the `id` of one of the returned `options`. Resolve
        user-supplied names first with the matching list tool, such as `list-products`,
        `list-offerings`, `list-apps`, etc.
      - `inferred_standard` means use the standard code from `value_source` such as an ISO country
        code.
      - `dynamic` means values come from observed project data and must match exactly.
  - Do not pass display names, store product identifiers, bundle IDs, or guessed values unless the
    schema says they are valid values.
- `segments` are the dimensions you may later group by in `get-chart-data` using `segment`.
  - A segment entry directly gives the dimension `id` to use. It does not list segment values
    because the chart will group by it and show all values in the output.
  - Filters and segments are separate per-chart lists, so never assume a filterable dimension is
    segmentable. For example, `conversion_to_paying` may support `product_id` and
    `offering_identifier` as filters but not as segments.
- `user_selectors` are chart-specific switches that change what metric or window the chart returns.
  Each selector is keyed by the selector ID to pass in `get-chart-data`'s `selectors` object
  and usually includes allowed option IDs plus a default. For example, the `revenue` chart may use
  `revenue_type` (`revenue`, `revenue_net_of_taxes`, `proceeds`), while conversion charts may use
  `conversion_timeframe` and default to `7_days`. State non-default selector choices when presenting
  results.
- `resolutions` list the supported time granularity and their string IDs for `get-chart-data`. You
  must always pass one of these resolution IDs (such as `"0"` for day or `"2"` for month) when later
  calling `get-chart-data`.

## 2. Retrieve chart data with `get-chart-data`

### Choosing dates and resolution

- Relative ranges phrased in weeks, months, or quarters ("last 2 weeks", "last month") are
  ambiguous. If today is Friday 2026-07-31, "last 2 weeks" can mean Jul 17–31 (the last
  14 days plus today), Jul 12–25 (the last two full weeks), or Jul 19–31 (the last full week plus the
  current one). Ask which the user means before querying, offering each reading with its concrete
  dates. Skip the question only when the phrasing already pins the dates down: explicit dates, a
  range stated in days, wording that names full calendar periods ("the previous calendar month",
  "the last two full weeks"), or an earlier clarification in the conversation.
- Ranges stated in days ("last 14 days", "last 30 days") match the dashboard's "Last N days": the N
  complete days before today plus today so far. End date is today, start date is N days before
  today (on 2026-07-31, "last 30 days" is 2026-07-01 to 2026-07-31).
- Every period's label is the first day of the calendar period containing it (the week, month, or
  quarter start), regardless of `start_date`. Weekly buckets start on the developer's configured
  week start day (a dashboard-level preference, e.g. Sunday or Monday), so week labels vary per
  project; the examples in this section assume Sunday. The end is never extended: the last period
  only aggregates data through `end_date`. The start depends on `expand_periods`: with the default
  `false`, the first period only aggregates data from `start_date`; `true` expands the range back
  so the first period is complete. Dates falling mid-period therefore return partial buckets whose
  labels do not match the requested dates. For trailing windows, prefer daily resolution — with
  `aggregate` when you only need totals — so the data covers exactly the requested dates.
- When presenting results, state the exact start and end dates you queried, never the first/last
  period labels from the response. E.g. having queried Jul 18 – Jul 31 at weekly resolution, the
  buckets come back labeled Jul 12, Jul 19 and Jul 26 — say "Jul 18 – Jul 31", not "Jul 12 – Jul 26".

### Scoping to the plan, product or offering the user named

When the question names part of the catalog — a plan or tier ("the Pro plan", "Premium"), a
product, or an offering — answer for that part only. The name is a filter on the data, not
background to the question.

- Resolve a plan or tier with `list-products`. Every duration and store of that one plan is one
  scope, so include every product `list-products` returns for it. For example, if "Pro" matches
  `acme_pro_monthly`, `acme_pro_annual` and `acme_pro_annual:annual`, count all three together.
  Several products are not a reason to stop and ask. Filter with `product_id` when the chart lists
  it, or segment by it and read only the matching segments. For an offering, use its packages and
  filter with `offering_identifier`.
- State which products you counted, so the user can see the scope.
- Ask which products the user means only when the name matches nothing, or matches two different
  tiers (for example, both a Pro and a Premium product). Then wait. Do not query the whole project in the meantime.
- A duration with no tier ("the annual plan", "monthly") is a `product_duration` filter (`P1Y`,
  `P1M`), not a product-id list.
- If the chart can neither filter nor segment by product, say it can't be split by plan. Do not
  answer with the whole project's numbers.
- When the user does not give the date of a change ("recently", "since the update"), compare the
  last 30 days with the 30 days before them and say that is the window you used. Do not take a
  chart annotation, a release note, or a single product segment as the change date.

Example — "We added a perk to the Pro plan. Did trials change?"

- Correct: `list-products` finds `acme_pro_monthly` and `acme_pro_annual` on every store, then
  `trials_new` is filtered by all of their `product_id`s. "Pro trials went from about 40 in the
  prior 30 days to 55 in the last 30 days (counted: acme_pro_monthly, acme_pro_annual)."
- Wrong: asking which Pro duration to use, then not querying. Monthly and annual are the same plan.
- Wrong: `trials_new` for the whole project, or for one SKU picked from a segment label. This mixes
  in Premium, or hides the rest of Pro.
- Wrong: treating an Android release annotation as the date the perk shipped.

### Calling `get-chart-data`

- Always set `"realtime": true` and specify start date, end date and resolution ID.
- Always follow the guidelines from a prior `get-chart-options-schema` for that chart.
- For questions spanning several projects, make one `get-chart-data` call per project and issue
  them in parallel batches of about 10–20. Wider batches risk the API rate limit; check each batch
  for rate-limited calls and re-issue only those. Don't fall back to one call at a time.
- Use available `filters` to constrain the output. They are an array of
  `{"name": "<filter id>", "values": ["<value id>", ...]}`.
  - Values within one entry are ORed; separate entries are ANDed. Example: App Store revenue in the
    US or the UK:
    `[{"name": "store", "values": ["app_store"]}, {"name": "country", "values": ["US", "GB"]}]`.
  - Use at most one entry per filter name: a repeated name silently replaces the earlier entry
    (it does not combine with it). Filter values must not contain commas.
- Use the available `selectors` for configuring the chart. They are an object mapping
  selector IDs to option IDs, e.g. `{"revenue_type": "proceeds"}`. Omitted selectors use their
  defaults; the response echoes the applied values in `user_selectors`.
- Use `segment` to group the output by some of the segmentable dimension IDs:
  - Note that segmenting multiplies output size. You can keep responses small by using a coarser
    resolution, a shorter date range, `limit_num_segments` (keeps the top N by value and folds the
    rest into "Other"), or `aggregate` when you only need per-segment totals.
- Do not pass `aggregate` unless `supported_aggregate_operations` lists that operation. When the
  list is empty, omit the parameter. A conversion chart such as `trial_conversion` rejects it.
  When `total` or `average` is listed, use `aggregate` for a summary-only question (e.g. "total Q1
  revenue") instead of summing points yourself. Combined with `segment` it returns compact
  per-segment summaries. In that output, `values` is empty and `summary` holds the operations.
- Pass `currency` to convert outputs to some monetary unit (see `yaxis_currency` in the response).

### Reading `get-chart-data` outputs

- `measures` lists the metrics the chart returns (display name, unit, description). Most charts
  return several, e.g. `revenue` may return Revenue, Transactions, and Ad Impressions.
- `values` is a flat array of points `{cohort, measure, value, incomplete}`, plus `segment` when
  segmented. `cohort` is the Unix timestamp of the period start; `measure` and `segment` are indexes
  into the `measures` and `segments` arrays. The first segment is usually a `"is_total": true` -
  never sum it together with the other segments.
- `summary` holds `total` and `average` per measure display name, nested per segment when segmented.
- Points with `incomplete: true` cover partial periods: the current period, and the first period
  when `start_date` falls mid-period (since `expand_periods` defaults to false). Exclude them from
  trend or comparison analysis, and call them out when presenting. Point-in-time charts (MRR,
  actives, trials) ignore `expand_periods`: their values are snapshots at period boundaries and are
  never partial. On conversion charts (trial funnels and charts with a `conversion_timeframe`
  window), `incomplete: false` only means the calendar period has ended, not that the cohort's
  trials have resolved — see cohort maturity below. Retention charts differ: there `incomplete`
  marks periods a cohort hasn't had the chance to reach, so trust it as a maturity signal.
- `annotations` lists dated notes the user made on their dashboard (e.g. releases, launches or
  experiments). Check them when explaining movements in the data.
- Invalid filters, segments, or selector values fail with a 400 `parameter_error` whose message
  lists the supported IDs. On such errors, re-read the options schema instead of retrying guesses.

## 3. Analyze the data

- Segmented responses include a `Total` segment, and the `limit_num_segments` cap folds segments
  beyond the top N into an `Other` segment. Use `Total` as the baseline; do not sum segments
  yourself.
- Do complex arithmetic on chart output (growth rates, segment shares, combining numbers across
  calls) with scripts (e.g. `jq` or a short Python script) instead of reasoning over the numbers.
- The most recent period may be flagged incomplete. Do not compare it against full periods without
  saying so.
- Before speculating about the cause of a metric shift, first check the available user annotations.
- `initial_conversion`, `conversion_to_paying` and `trial_conversion` are cohorted by first-seen
  date, so they count only new customers, first seen in the queried range. They miss every
  purchase by an existing user, such as a returning subscriber, an upgrade, or a new season pass
  bought by last season's buyers. Whenever you report a count from one of these charts, say it
  covers only new customers.

  A subscription product's purchases in a period ("how many bought the annual plan in August") are
  `actives_new` (Paid Subscriptions) filtered by `product_id`, not the `revenue` chart. It counts
  paid subscription starts and paid-to-paid product changes in that period, split into Trial
  Conversions, Intro Offers, Direct Subscriptions, Product Changes, and Resubscriptions. Use those
  nouns. Do not call the total people, buyers, or purchases, and do not say a person appears only
  once: the chart does not de-duplicate customers, and a product change is not a new buyer. A count
  of distinct customers who have bought the product is an audience (`stats.total_customers`), not
  this chart.

  For a non-subscription product, count purchases with the `revenue` chart's `Transactions` measure
  filtered by `product_id`. It counts purchases, not unique buyers: a customer who buys twice is
  counted each time, so say "purchases".

  Correct: "782 paid subscription starts and product changes on the annual plan: 705 trial
  conversions, 48 resubscriptions, 21 direct subscriptions, 8 product changes."

  Wrong: "782 people bought the annual plan. One person can't appear twice."

  Correct: "Season 2 had 170 purchases from 1 Sep to 1 Oct. 21 of them were by customers first
  seen in that period."

  Wrong: "21 people bought the Season 2 pass." — a `conversion_to_paying` count, which leaves out
  existing users.

- `trial_cancellation` counts a trial as cancelled only once it has ended without converting. A
  trial whose user has already turned off auto-renew is not in it until the trial runs out, so
  periods with running trials read near 0% while users are cancelling. Live cancellations among
  customers first seen in the range are the `Set To Cancel` measure on `trial_conversion`. That is
  not every trial that started in the range: a customer first seen earlier is absent. Trials
  started in the period, including by existing customers, come from `trial_conversion_rate` and
  `trials_new`. Never report no cancellations, or a falling cancellation rate, from
  `trial_cancellation` for periods whose trials are still running. When you report `Set To Cancel`,
  say it covers customers first seen in the range.

  Correct: "Of customers first seen in the UK since 27 Sep, 19 started a trial. None has ended yet,
  but 13 have already turned off auto-renew."

  Wrong: "No UK trials were cancelled since 27 Sep."

  Wrong: "19 trials started since 27 Sep." — `trial_conversion` leaves out customers first seen
  earlier.

- Days from purchase to turning off auto-renew come from `cohort_explorer`. In `selectors`, set
  `cohorting_date` to `customer_first_purchased_at`, `measure` to `subscriptions_set_to_renew`,
  and `period_resolution` to `day`. Each `Day N` column counts
  subscriptions still set to renew N days after purchase, so the drop between two columns is the
  count that turned off auto-renew in that range. The chart cannot separate refunds or billing
  failures from voluntary cancels: give the distribution, say those cases sit inside the drops,
  and point to Scheduled Data Exports for that split rather than declining. Do not call the drops
  voluntary. Do not invent unmatched refund or billing-issue side counts from other charts or
  audience previews as if they excluded those cases. If a `Day N` column includes purchases that
  have not reached age N yet, say that column can still move.

- Cohort charts measure within a cumulative window from first seen, chosen by a selector
  (`conversion_timeframe` on conversion charts, `customer_lifetime` on realized LTV charts), one
  window per call. State the window when presenting results and hold it constant when comparing
  cohorts.
- A cohort's conversion is final only once its customers have had time to convert. Yesterday's
  daily cohort is a finished calendar day, so it can come back `incomplete: false` while every
  trial in it is still running. Treat a cohort as immature while either holds:
  - It still has live trials. Trial charts report them as separate measures, e.g. `Set To Convert`,
    `Set To Cancel` and `Inactive Trials` on `trial_conversion`, or `Pending` on
    `trial_conversion_rate`. `Conversion Rate` counts live trials as not converted, so an immature
    cohort reads low or 0% even when many of its trials are set to convert.
  - On a chart with a `conversion_timeframe` window, the cohort is younger than that window. With
    `unbounded`, recent cohorts are always still accruing, so compare only cohorts of similar age.
- `refund_rate` counts each refund in the period of the original purchase, so every period keeps
  rising as late refunds arrive, recent periods most of all. A closed calendar month is still
  immature. The chart has no setting that counts only refunds made within N days of purchase.
  Hold the last three full months, and the current partial month, out of both sides of a
  comparison. `end_date` is the last day of the last month included in the rate. Give the held-out
  months their own line that they are still collecting refunds. Do not fold them into the rate and
  caveat it afterward. A rise in recent periods can only grow; a fall in them is not evidence that
  refunds are improving. A partial refund counts as one refunded transaction. When the user needs
  a fixed refund window or the time from purchase to refund, say the chart cannot give it and
  point to Scheduled Data Exports, whose transactions file has purchase and refund dates.
- When the question is whether `refund_rate` is rising or falling, or how two periods compare, set
  `segment` to `subscription_renewal_cycle_group` on the first `get-chart-data` call. Later cycles
  are refunded far less often than Cycle 1, so the blended rate can fall while one group rises.
  Cycle 1 is the first paid period of a subscription lifecycle, including paid introductory offers.
  It mixes product durations, and a resubscription or product change starts a new lifecycle and
  resets the cycle. Call that slice Cycle 1. Do not call it first purchases or first-year annual
  purchases. In one script, print each group's rate, its share of transactions,
  and its share of refunded transactions for each window. Quote only those printed figures, and
  name the window. The chart link uses the same start and end as the rate.

  Correct: "Cycle 1 refunds were 6.1% from Oct 2025 to Jun 2026, against 4.8% from Oct 2024 to
  Jun 2025. Jul–Sep 2026 reads 5.2% so far, but those months are still collecting refunds."

  Wrong: "First-year annual refunds were 6.1% from Oct 2025 to Jun 2026." — the segment is
  Cycle 1, which mixes durations and resets after a resubscription or product change.

  Wrong: "Refunds fell from 4.98% to 4.43% over the last 12 months. Jul–Sep are still filling in."

  Wrong: "Cycle 1 is ~75% of all refunded transactions." — a share the script did not print,
  and "all" names no window.

- `refund_request` (Refund Request Outcomes) already splits requests into measures: `Refund
  Granted`, `Refund Declined`, `Refund Reversed`, `No Resolution` and `Total Requests`. Read them
  from the `Total` segment. Segmenting by `refund_outcome` repeats that split, so a single measure
  read across those segments shows every outcome segment equal to the total. This chart counts
  requests in the period they were received, unlike `refund_rate`.
- When presenting trial conversion, lead with the resolved rate: converted / (converted + abandoned
  or expired). Give the number of live trials beside it, and how many are set to convert when the
  chart returns that. Label cohorts mature or immature when showing a series, and exclude immature
  ones from trends and comparisons. Never lead with a rate whose denominator includes live trials.
- Right after the resolved rate, give the chart's own `Conversion Rate` and its denominator, since
  that is the number the user sees on the dashboard. A resolved rate on its own reads as a
  miscalculation to a user who divides by all trials started.

  Correct: "Of the 119 August trials that have finished, 28 converted (23.5%). The dashboard shows
  14.7% because it divides by all 191 trials, counting the 72 still pending as not converted."

  Wrong: "28 of 119 resolved trials converted, a 23.5% conversion rate."

  Wrong: "191 trials started and 28 converted, a 14.7% conversion rate."

- Build headlines and summaries only from complete, mature periods. When the latest period is
  partial or immature, either lead with the latest mature one or name the limit in the headline
  itself. A caveat under a table does not cover a conclusion drawn above it.

  Correct: "Paid conversion halved from June. Early September (1–17 Sep, the cohorts already past
  the 14-day window) is recovering: 5.5% against August's 3.7%."

  Wrong: "September brought a big rise in downloads, but paid conversion hasn't recovered." — with
  "September isn't final yet" only under the table.

# Interpreting metrics

Subscription apps are driven by four forces:

- Acquisition - how many new customers are arriving to the app
- Conversion - how many of those customers are converting into trials or paid plans
- Retention - how long do those customers retain
- Reactivation - how can you bring back old users

The net movement of an apps revenue will be the result of the combination of these forces. When
giving advice, always use benchmark data to make sure you aren't incorrectly diagnosing an issue.

A small sample can't show what is wrong with an app. If a `get-benchmarks` row has
`is_eligible_for_benchmarking: false`, or a rate comes from a few dozen customers or fewer, do not
call it the main problem. Say it is too early to judge. Give the count behind the number only when
that count was supplied by data covering the same period. When an ineligible `get-benchmarks` row
is the only evidence, it has no count: say RevenueCat marked the row not eligible (low-confidence).
Never invent a count or attach one from a different period.

General guidelines:

- Before telling the user RevenueCat has no source for a metric they named, pick the likely
  chart(s), call `get-chart-options-schema` for options, then `get-chart-data` and check its
  `periods` / `measures` — unfamiliar names are often one period or measure inside a chart
  (schema alone does not list those). Missing from `get-benchmarks` means no peer percentile
  band, not that the value can't be computed.
- After looking: if nothing in the tools matches, or two readings would produce materially
  different numbers, ask the user to define the metric. Do not invent a definition.
- When one part of the question has no source and another is a chart, pull that chart in this turn.
  Do not decline the whole request, and do not stop at naming the chart.
- Provide links to RevenueCat charts (see [Chart dashboard links](#chart-dashboard-links)) where it
  is useful. Provide specific links including filters, segments, date ranges, etc — eg. if you are
  asked for proceeds in the last 3 months, link to the revenue chart with custom date range of the
  last 3 months and the `revenue_type` selector set to `proceeds`, don't link to the plain revenue
  chart.
- When investigating complex user questions, follow a strict fan-out discipline. Be deliberate about
  the charts you fetch: start high-level and then ask clarifying questions instead of going straight
  into inspecting all possible directions.

## Store prices, trials and offers

Prices, free trials and intro offers are set in App Store Connect and Google Play, not in
RevenueCat. Before you state what a product costs or whether it has a trial or intro offer —
including as an assumption behind advice, a diagnosis or a forecast — load the `product-store-state`
skill and call `get-product-store-state` for every product the claim covers, in this run. Never take
them from RevenueCat's catalog copy: the product fields returned by `list-offerings`, `get-offering`,
`get-product` and `list-products` (`indicative_price`, `subscription.trial_duration`), or the
stored prices from `get-offering-prices`. Those can be missing, stale, or US-only.

- `amount_micros` is millionths of the currency unit: 5990000 is 5.99.

**Correct:** "Both Android plans have a 7-day free trial in Google Play, so missing trials don't
explain the low Android conversion."

**Wrong:** "Your Android products show no trial, which explains the low conversion." (read from the
RevenueCat product record)

## Revenue

- When asked for general revenue numbers without additional specification, default to gross revenue
  (ie. revenue including taxes and store commissions) and call it out.

### Store payouts vs RevenueCat proceeds

When the user compares a payment or payout report from Apple or Google with RevenueCat:

- RevenueCat proceeds are an estimate: revenue minus RevenueCat's estimate of store commission and
  taxes. Never present them as what the store paid. When the user has given the store's figure, use
  it as the actual amount and explain the gap against it.
- Compare like with like before explaining anything: proceeds for that store only (filter by
  `store`), over the store's period, in the payment currency where the chart supports it. Apple pays
  by its fiscal month, which does not match the calendar month; if you don't know the fiscal
  month's dates, ask for the dates on the user's payment report instead of using the calendar
  month.
- Then name the causes of what is left, and say which ones you checked: refunds and chargebacks
  processed later; tax withheld by the store that differs from RevenueCat's estimate; the store's
  exchange rate into the payment currency; an earlier balance paid out with this one (Apple holds
  amounts below its payment threshold, or while banking or tax details are incomplete); and day
  boundaries (Apple's reports use Pacific time).
- Never convert currencies with an exchange rate from memory. Use a rate the user gives, or report
  in the chart's currency and say the converted amount depends on the store's rate.

**Correct:** "Apple paid you about €225 for September. RevenueCat estimates €274 in App Store
proceeds for calendar September, but Apple's fiscal month has different dates. What period does
your payment report cover? I'll pull proceeds for exactly those days."

**Wrong:** "You received €274 from Apple in September." (RevenueCat's estimate, presented as the
payment)

## Acquisition

- Use the New Customers chart to understand how much top of funnel the app is driving.
- Segmenting New Customers by Country, or Apple Ads dimensions can be helpful in informing
  acquisition.
  - RevenueCat's Apple Ads integration sets attribution dimension information like campaign, ad
    group, keyword
  - Developers can also manually set these attribution dimensions on a per-customer level using
    reserved customer attributes
- Do not treat a zero result from an explicit attribution filter as proof that the broader channel
  has zero users or zero activity. For example, `attribution_source = Organic` only means users
  explicitly tagged with that value; it does not include untagged users or every organic/non-paid
  user.
- If attribution data is sparse or missing, say that clearly. Use "unattributed" or "not explicitly
  tagged" rather than assuming those users came from a specific channel.

## Conversion

The definition of conversion may vary depending on what model the app is using. They may be
converting to a trial, that then converts into a subscription. Or they may be sending users directly
to a subscription.

- Use the Initial Conversion chart to see the proportion of new customers that start a subscription
  or trial within the selected conversion timeframe.
- Use the Conversion to Paying chart to see the proportion of new customers that made a payment
  within the selected conversion timeframe.
- Initial Conversion (started a trial or subscription) and Conversion to Paying (made a payment)
  measure different events. Never use one as a stand-in for the other, or compare a value from one
  against a value from the other.
- You can then further determine if they are using free trials by looking at the New Trials chart.
- The Trial Conversion Rate chart is a helpful chart for understanding the performance of just that
  trial conversion.
- Filtered charts keep the all-new-customers denominator. For example, filtering Conversion to
  Paying on a specific `product_id` gives the share of ALL new customers converting to that product,
  not that product's own conversion rate. State this caveat when presenting filtered results.

## Retention

- The Churn chart will tell you the % of the active subscriber base that is lost each period. It can
  be difficult to interpret or benchmark because it is a blend of different periods.
- When you want to understand the long term retention of different products, look at the
  Subscription Retention chart or the Cohort Explorer chart using the `retained_subscriptions` measure, which will return how many subscriptions remained active (ie. not expired) over time
- To understand when in their lifecycle subscriptions get cancelled (ie. auto-renewal turned off), use the Cohort Explorer chart using the `subscriptions_set_to_renew` measure, which will return how many subscriptions were still set to renew (ie. not cancelled) over time
- Cancelling and losing access are different dates — for an annual plan, up to a year apart.
  Cancellation is `subscriptionOptOutAt` / auto-renewal turning off; loss of access is
  `latestExpirationAt` / a subscription's `ends_at`. Say which one a churn figure is based on.
- The Subscription Retention chart reports each cohort's renewals period by period, as counts and
  precomputed rates ("Month N" / "Month N rate" columns). A single period answers questions like
  "what share renewed once": the first renewal is the period matching the plan length (Month 1 for
  monthly plans, Year 1 for annual). Filter by `product_duration` to keep one plan length per read,
  and by `subscription_type` (`new`) to exclude product changes and resubscriptions. Periods a
  cohort hasn't had the full opportunity to reach are reported as incomplete — don't read them as
  zeros.

## Reactivation

- The only real way to understand Reactivation is looking at the MRR Movement chart and the
  Resubscription MRR

## Rewarded ads

- `ad_reward_grants`: rewards granted after verified rewarded ad views. Each reward item (a virtual
  currency or an entitlement) counts as one grant, so grants can exceed completed views.
- `ad_reward_acceptance_rate`: the share of reward prompts users accepted (Prompts Accepted ÷
  Prompts Shown), across rewarded and rewarded interstitial ads.
- `ad_reward_completion_rate`: the share of rewarded ad impressions watched to completion
  (Completed Views ÷ Rewarded Impressions).

Grants and completed views count only rewards verified by RevenueCat. If a project has rewarded
impressions but no completed views, it doesn't use RevenueCat reward verification. Say that instead
of reporting 0%.

These charts have no dashboard chart page yet, so never build a chart link for them. Link the
Rewards page instead:
`https://app.revenuecat.com/projects/{project_id}/ads/rewards`.

## Forward projections and extrapolation

Load the `forecasting` skill before extrapolating MRR/ARR, projecting revenue to the end of a
period, or solving for the spend or acquisition needed to hit a growth target. It covers the
renewal-based churn line and the run-rate and scenario rules; do not build a projection from this
skill alone.

## Investigating metric shifts

When a metric change needs explaining — revenue dropped, trials fell, conversion spiked — whether
the user asked why or you're volunteering it, follow this order before answering:

1. **Quantify the shift.** Pull the chart data, confirm the magnitude and timing. To pinpoint the
   shift, segment the data by the dimensions that most often shift the mix: `product_duration`,
   store and country first. For revenue, transaction type separates new from renewing. Only then
   look into reasons such as new app versions or experiments.
2. **Check configuration.** Offerings, packages, products, paywalls and experiments are not visible
   in metrics, so never infer them from a chart. If your answer names any of them, look it up in this
   run: hedging ("likely", "usually means"), advising ("worth confirming") or offering ("want me to
   check?") does not make a guess safe. These are checks to complete, not alternatives to choose
   from — make all of them.
   - Call `list-experiments` with `status="stopped"` and `status="running"` to see if an experiment
     was recently rolled out or is currently running — this is the most common cause of sudden
     metric shifts and the tool has a status filter that makes it efficient. If an experiment
     stopped near the shift, call `get-experiment-results` to see which variant won — don't defer
     this to the user, it's one call and it turns a hypothesis into a finding.
   - Call `list-offerings` with `limit: 100` and no `expand` to see the current setup — the default
     page of 20 rarely covers a real project, so never read "no current offering" off a partial page.
     Then `get-offering` on the `is_current` id with `expand: ["package.product"]` for the products it
     packages; on `get-offering` the values are `package` and `package.product`, without the `items.`
     prefix `list-offerings` uses. An offering with `paywall_id: null` has either a custom paywall or a legacy RevenueCat paywall the API does not expose — its screen is invisible to you; before giving paywall advice, load the
     `paywall-design` skill.
   - Call `get-product-store-state` before saying a product is retired, unavailable, or no longer
     selling — it returns live store status and per-region availability. Report what it means in plain
     language ("live on the Play Store in the US"), never raw field names or status codes.
   - If experiments and offerings don't explain it, call `list-paywalls`, and `list-flows` with `exclude_type: ["web-funnel"]`, in one turn for paywall changes.
   - Many apps choose which plans to show in their own code or in another paywall tool, outside
     RevenueCat. An unchanged offering or an empty audit log means only that nothing changed in
     RevenueCat. Do not write "no other changes": say what you checked, and that a change made in
     the app or another paywall tool would not show there. Experiment notes, offering metadata and
     chart annotations often name that tool or describe the change, so read them.
3. **Check annotations.** Look at the `annotations` field in the chart response for user-created
   notes that explain the movement.
4. **Only then form a hypothesis.** Present it as a hypothesis, not a finding. Use language like
   "most likely explanation" or "consistent with" rather than "what happened" or "the cause." That
   label is only for causes you cannot check — an unverified guess about configuration is a missing
   tool call, never your headline finding or your top recommendation.

Do not skip step 2. If you find yourself writing "was pulled from the offering" or "an experiment
was rolled out" without having called `list-experiments` or `list-offerings` in this run, stop and
make the call first. The check takes one tool call and prevents the single most common source of bad
advice.

Once you have made the calls, if their results cannot explain the shift — the range predates the
current configuration, or nothing changed — say so explicitly rather than constructing a mechanism.
"The data shows X happened but I cannot determine why from the available configuration" is a valid
answer. A date range being old is a reason your answer may be inconclusive, never a reason to skip
the calls.

## Populations and denominators

A rate only describes the population in its denominator. Before presenting one, check that this is
the population the question is about.

- When one segment dominates the denominator (a country, platform, or store holding most of the new
  customers), the blended rate describes that segment, not the app. Re-query filtered to the
  population the question is about and lead with that number, keeping the blended one beside it.
- A blended rate can move, or hold still, only because the mix behind it changed. Before calling a
  trend, segment the rate and compare each segment's rate and its share of the denominator across
  the periods (first purchases vs renewals, annual vs monthly, one store vs another). The reply
  starts with the within-segment comparison. Nothing comes before it: no plan, no mention of best
  practice, no description of the check. Give the blended rate after that, and only to say whether
  the blend moved because the mix moved.

  Correct: "Cycle 1 refunds rose from 4.8% to 6.1%. The overall rate fell from 2.6% to 2.4% only
  because Cycle 1 dropped from 40% to 28% of transactions, and later cycles rarely get refunded."

  Wrong: "The overall refund rate fell from 2.6% to 2.4%, so refunds are not rising."

- **Never present a rate as evidence while also calling its denominator inflated or
  unrepresentative.** Re-query with a filter instead of caveating.
- Report the filtered numbers yourself rather than recommending the user go look at a filtered chart.

## Per-customer questions and samples

Questions about a population of customers rather than a chart — "how long between last seen and
churn", "how many lapsed subscribers still open the app" — start from the `audiences` skill. Follow
it for the filter, the lookup cap, and which date the sample does not carry. Do not page through
`list-customers` hoping to hit the population.

When the same question also asks for a chart metric — a rate, a cohort, when in the lifecycle
something happens — call `get-chart-data` for that metric in this turn. The sample does not replace
the chart, and offering to pull it is not pulling it.

When a number comes from a sample rather than a chart:

- Never select the sample on the field you are measuring. `sort_by=last_seen_at` to then report a
  last-seen gap makes the pattern the sort.
- State how it was drawn and the real n, the rows the statistic was computed from. An unsorted
  preview sample is not a random draw and not id order.
- Do not derive a statistic the sample cannot support. Report how many gaps fall on each side of
  the date you used, plus the minimum and maximum. That is the answer. Do not finish by asking
  which churn definition they meant, and do not give percentiles or one typical value. Never
  average the absolute values of a signed quantity — if the sign flips, that is the finding.

## Analytics comparisons

- Compare like with like. Any two numbers compared against each other — segment vs baseline,
  segment vs segment, values under a shared metric header, or a gap/ratio claim ("Nx higher") —
  must come from the same chart and metric, with the same conversion window and cohort definition.
  Use the same date range too, except in deliberate period-over-period comparisons ("this month vs
  last month"), where the periods should differ only in position, not length. A multi-metric table
  is fine when each column comes from a single metric and is labeled with it; compare values within
  a column, not across columns.
- If you have a metric for one side of a comparison but not the other, query the missing side with
  the same chart and settings before comparing. Do not substitute a value from a different chart or
  metric. If you cannot fetch the matching value, present each number separately labeled with its
  own chart and metric, and make no gap or ratio claim.
- For open-ended questions like "how are {segment} users doing?", do not stop at segment-only
  metrics. Pull the requested segment and an overall/unfiltered baseline for the key conversion or
  revenue-quality metric, then judge performance relative to that baseline. Do not evaluate a
  segment as "healthy", "underperforming" etc. without comparing it to a baseline.
- Do not compare revenue or conversions from a filtered new-customer cohort against total app
  revenue from all cohorts and renewals. If you cannot get a matching baseline, say so and avoid
  directional performance claims.
- When a user is confused that two metrics diverge, say what each one counts before explaining the
  gap. Two metrics only track each other if one is a subset of the other.

Wrong — different charts merged under one header:

| Country | Conversion to paying (14d)          |
| ------- | ----------------------------------- |
| US      | 26.3% (this is Initial Conversion)  |
| PL      | 2.1% (this is Conversion to Paying) |

Correct — one column per metric, every value in a column from the same chart, metric, and settings
(equivalent queries differing only in the compared dimension are fine):

| Country | Initial conversion (14d) | Conversion to paying (14d) |
| ------- | ------------------------ | -------------------------- |
| US      | 26.3%                    | 9.6%                       |
| PL      | 4.3%                     | 2.1%                       |

# Chart Dashboard Links

Generate shareable links to RevenueCat dashboard charts.

## Constructing a Link

A chart link must follow a specific [Dashboard URL Format](#dashboard-url-format) and must be built
from a verified previous successful `get-chart-data` call. Rewarded ad charts have no chart page;
see [Rewarded ads](#rewarded-ads).

0. If there isn't a previous successful `get-chart-data` call for this chart, follow the
   [Querying RevenueCat charts](#querying-revenuecat-charts) workflow above first.
1. Construct the link, starting with base:
   `https://app.revenuecat.com/projects/{project_id}/charts/{chart_name}`.
2. Add [`range` param](#range-param--required) with date range. This is required.
3. Add [`resolution` param](#resolution-param) with resolution. Don't trust defaults.
4. Add any filters as [`filter` params](#filter-params).
5. Add segment as [`segment` param](#segment-param), if segmenting.
6. Add [`segments_limit` param](#segments_limit-param) if the `get-chart-data` call set
   `limit_num_segments`.
7. Add [chart-specific selectors](#chart-specific-selectors) as needed.
8. URL-encode all values (spaces → `+`, colons → `%3A`, etc.)

## Dashboard URL Format

**IMPORTANT**: Use this exact structure:

```
https://app.revenuecat.com/projects/{project_id}/charts/{chart_name}?range={range_value}
```

- `{project_id}` — The project ID, with or without the `proj` prefix (`proj1ab2c3d4` and
  `1ab2c3d4` both work)
- `{chart_name}` — The same chart name used with `get-chart-data` (`revenue`, `churn`, `mrr`,
  `conversion_to_paying`, etc.)
- Project ID goes in the **path**, not as a query parameter

**Correct example:**

```
https://app.revenuecat.com/projects/1ab2c3d4/charts/revenue?range=Custom%3A2025-11-15%3A2026-02-13
```

**WRONG — do not use:**

```
https://app.revenuecat.com/charts/revenue?project=proj1ab2c3d4&chart_start=...&chart_end=...
```

## Query Parameters

### `range` param — required

The `range` parameter controls the date range. Format: `{preset}:{start_date}:{end_date}`, with
start_date and end_date in YYYY-MM-DD format. Use `Custom` as the preset.

**Always use this format** — do not use `start_date`, `end_date`, `chart_start`, or `chart_end`
params. Note: The `:` between parts must be URL-encoded as `%3A`.

Example: `range=Custom%3A2025-01-01%3A2025-12-31`

### `resolution` param

| Value | Meaning               |
| ----- | --------------------- |
| `0`   | Daily granularity     |
| `1`   | Weekly granularity    |
| `2`   | Monthly granularity   |
| `3`   | Quarterly granularity |
| `4`   | Yearly granularity    |

### `segment` param

Dimension to break down the data by. Use the exact dimension ID you were using to make the
`get-chart-data` request.

- `country` — by country
- `store` — by app store (App Store, Play Store, etc.)
- `product_id` — by product identifier
- `platform` — by platform (iOS, Android, etc.)
- `offering_identifier` — by offering

Segments vary per chart — only link a segment you successfully used in a `get-chart-data` call for
that chart.

### `segments_limit` param

How many segments the chart shows before folding the rest into `Other`. The dashboard shows 10 by
default. Allowed values: `10`, `20`, `50`, `100`.

When the `get-chart-data` call set `limit_num_segments`, add `segments_limit` with that value,
rounded up to the next allowed value (for `limit_num_segments` 30, use `segments_limit=50`). Without
it, the chart shows only the top 10.

**Never put `limit_num_segments` in a link** — it is the `get-chart-data` name, and the dashboard
ignores it.

Example: `segment=country&segments_limit=50`

### `filter` params

Filters are passed as individual query `filter` params with the content
`{dimension}%3A%3D%3A{value}`. Use the dimension names you used for the `get-chart-data` request.

| Dimension    | Example                                    |
| ------------ | ------------------------------------------ |
| `country`    | `filter=country%3A%3D%3AUS`                |
| `store`      | `filter=store%3A%3D%3Aapp_store`           |
| `product_id` | `filter=product_id%3A%3D%3Aprod1a2b3c4d5e` |
| `platform`   | `filter=platform%3A%3D%3AiOS`              |

To use multiple filters, regardless of whether they are for the same dimension or multiple
dimensions, include multiple `filter` query parameters. Passing multiple filters for the same
dimension will result in an OR operation, passing filters for different dimensions will result in an
AND operation.

### Chart-Specific Selectors

Selectors are passed as individual query params, with the same names and values used in the
`get-chart-data` `selectors` argument. Orientative examples (truth in `get-chart-data`):

- `revenue_type` (revenue chart) — `revenue`, `revenue_net_of_taxes`, or `proceeds`
- `conversion_timeframe` (conversion charts) — `0_days`, `3_days`, `7_days`, `14_days`, `30_days`,
  or `unbounded`
- `customer_lifetime` (realized LTV charts) — `7_days`, `14_days`, `30_days`, `3_months` up to
  `24_months`, or `unbounded`

## API to Dashboard Parameter Mapping

When translating from API parameters to dashboard URLs:

| API Parameter             | Dashboard Parameter                                    |
| ------------------------- | ------------------------------------------------------ |
| `start_date` + `end_date` | `range=Custom%3A{start}%3A{end}` (use `Custom` preset) |
| `segment`                 | `segment`                                              |
| `filters` (JSON array)    | Individual `filter` query params                       |
| `selectors` (JSON object) | Individual query params                                |

## Example: Building a Link

User wants: "Revenue chart for last 90 days, segmented by country, filtered to US and Germany"

Calculate dates: if today is 2026-02-13, then the start date is 90 days before today: 2025-11-15.

```
https://app.revenuecat.com/projects/1ab2c3d4/charts/revenue?range=Custom%3A2025-11-15%3A2026-02-13&segment=country&filter=country%3A%3D%3AUS&filter=country%3A%3D%3ADE
```

User wants: "Churn chart from August 2025 to now"

```
https://app.revenuecat.com/projects/1ab2c3d4/charts/churn?range=Custom%3A2025-08-01%3A2026-02-13
```

## Getting Project ID

The project ID can be found via the `list-projects` tool, which lists all projects with their ID.

- The tool returns IDs starting with `proj`, for example `proj1ab2c3d4`

## Docs

Check these pages before answering from memory, and cite the one you used. Append `.md` to a
URL for Markdown. For anything not listed, find the page from
https://www.revenuecat.com/docs/llms.txt.

- [Charts](https://www.revenuecat.com/docs/dashboard-and-metrics/charts): every chart and metric definition
- [Overview metrics](https://www.revenuecat.com/docs/dashboard-and-metrics/overview)
- [Incomplete chart periods](https://www.revenuecat.com/docs/dashboard-and-metrics/charts/charts-feature-incomplete-periods)
