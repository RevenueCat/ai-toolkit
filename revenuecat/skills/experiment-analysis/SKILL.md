---
name: experiment-analysis
description: Use when the user asks to analyze or understand a RevenueCat experiment or its results.
---

To analyze an experiment, work through the steps below. The steps run in order because each one depends on data from the previous step, but within a single step issue every listed call together in one tool-calling turn so they run in parallel. Skip a step only if you already have its information (eg. the experiment ID).

1. Get the experiment ID (only if you don't already have it)
2. Get experiment details and experiment results, in parallel
3. Get paywall screenshots and store prices, in parallel
4. Interpret results
5. Report your overall findings

# Step 1: Get the experiment ID

If you don't have the experiment ID yet, call `list-experiments` with `project_id` (the `proj...` Project ID). You can also pass a `status` filter (`draft`, `running`, `paused`, `stopped`).

# Step 2: Get experiment details and experiment results (in parallel)

Issue the calls for `get-experiment` and `get-experiment-results` together in one step.

## Step 2a: Experiment setup (`get-experiment`)

Get the experiment setup and metadata with `get-experiment`: `project_id`, `experiment_id`, and `expand: ["offering.package.product.indicative_price", "offering.paywall"]`. Without those `expand` values you will not get product pricing or paywall IDs.

Relevant information to extract:

- Variants (`variants`): one item per variant, with its `key` (the same key the results use; keys can skip letters, eg. `a` and `c`), `is_control`, and its `offering`. More sophisticated setups also give a variant `placements`, which define different offerings per placement (eg. onboarding, feature gate, ...). Read the variants from this list. Offerings include details on the products offered. Products include an `indicative_price`. Note that only USD prices for the US are returned to provide an understanding of overall pricing levels. Any introductory price is not returned. For price localization tests, tests scoped explicitly outside of the US, or introductory prices, this will not provide the full picture, you might have to resort to the `get-product-store-state` tool instead. Offerings may also include a `paywall_id`, if the offering uses a RevenueCat Paywall. If `paywall_id` is `null`, the offering uses either a custom paywall or a legacy RevenueCat paywall (built before Paywalls V2) that the API does not expose. Unless a `general` Flow sells the offering (step 3a), you cannot see that screen: do not call it a custom paywall, and never describe what it shows.
- Product fields are RevenueCat catalog data, not store state: `indicative_price` and the `subscription` fields (`trial_duration`, `duration`) reflect what RevenueCat last synced from the store and can be stale. Before presenting a trial, intro offer, or price from these fields as fact, or flagging one as an experiment confound, check it with `get-product-store-state` and cross-check the results' trial metrics. On a predicted-LTV ask, skip that check: `forecasting` takes the price from the revenue chart.
- notes: Any notes that were provided about the experiment
- display_name: Name of the experiment
- targeting_conditions: the experiment only applies to customers meeting these conditions
- enrollment_mode: defines whether only new customers are enrolled (default) or whether this experiment also applies to existing customers
- experiment_type: what kind of experiment this is (user selected out of a predefined list)
- primary_metric, secondary_metrics: primary and secondary success metrics as set up when creating the experiment.
- Status:
  - `draft` means the experiment has not yet started, and there are no results yet.
  - `running` means the experiment is still actively enrolling new customers.
  - `paused` means the experiment is no longer enrolling customers, but already-enrolled customers are still assigned to their variant, and the experiment is continuing to collect data for up to 400 days. The experiment can be resumed to continue enrolling new customers.
  - `stopped` means the experiment is no longer enrolling customers, and already-enrolled customers have gone back to being served their default offering. Results continue to refresh for up to 400 days. The experiment can no longer be started or resumed.

## Step 2b: Experiment results (`get-experiment-results`)

Get the experiment results so far with `get-experiment-results`: `project_id` and `experiment_id`. Add these optional parameters when needed:

- platform (optional), filter results by platform, eg. `ios`
- country (optional), filter results by country, eg. `us`
- exposure_status (optional), which enrolled customers the results count; the tool's description gives the values and the default. The response's `filters` says which value was applied, so say which customers you are reporting on.

The results API can return a metric named `Exposed customers`. Refer to this metric as `Paywall viewers` in user-facing responses.

### Iterations

An experiment gets a new iteration when its variants or audience change. Each iteration measures only the customers who enrolled during it: its results start from zero, and customers from earlier iterations stay in their own iteration's results. So a new iteration has less data at first, and its numbers are not comparable with earlier iterations. Never combine or compare them.

Recommend starting a new iteration only when the experiment's `new_iteration` is `available` in `get-experiment`, the results cover the current iteration (`is_current` is true), and the variants or the audience should change (for example: drop a variant that clearly loses, test a new offering, or require an app version, see the SDK check). Never recommend one to get more data or to wait for significance. To start one after the user agrees, follow the Lifecycle section of the `experiments` skill. For an earlier iteration, report what you find about that iteration only. Otherwise, if the variants or audience should change but the experiment's `new_iteration` is not `available`, recommend a new experiment instead, for example by duplicating this one, and stopping this one first if it is still running or paused.

Without `iteration_id`, the results cover the current iteration, which is what users usually ask about. The response's `iteration` says which iteration the results cover (`null` for an experiment without iterations). When `iteration_number` is greater than 1 or `is_current` is false, name the iteration in your answer, for example "iteration 3, started 12 Nov". Call them iterations, as the dashboard does, not versions or rounds, and do not describe a new iteration as a new experiment.

When the user asks about an earlier iteration or what changed between iterations, call `list-experiment-iterations` before step 2.
It lists each iteration with its `changes` from the previous one.

- For what changed, answer from `changes`. You do not need results. Iteration 1 has no previous iteration. For a later iteration, an empty `changes` list means no change details are available, not that nothing changed.
- For an earlier iteration's results, pass its `id` as `iteration_id` to both `get-experiment` and `get-experiment-results` in step 2. The experiment's variants, offerings and targeting then match that iteration, so do not explain its results with the current setup.

The results are the only source for per-variant numbers. Do not pull chart data for this analysis: charts count all new customers, not just enrolled ones, and cannot be filtered to the experiment. The exception is when the user asks for predicted (12- or 24-month) LTV per variant: then load the `forecasting` skill. Do not load it otherwise. It takes renewal curves and prices of comparable products from charts, and it still takes every per-variant count from these results.

# Step 3: Get paywall screenshots and store prices (in parallel)

Once step 2 returns you have the experiment's dates, offering IDs, product IDs, and any paywall IDs. Issue all of the following together in one step.

Skip this step when you loaded `forecasting` for a predicted-LTV ask. That skill takes prices from the revenue chart. `get-product-store-state` returns every territory and cannot be filtered to the experiment's market, so do not call it to look up a price.

## Step 3a: Paywalls (`render-paywall-screenshot`)

For any `paywall_id` in any offering of the experiment (from step 2a), call `render-paywall-screenshot` with `project_id`, `paywall_id` and `version: "published"` to see how the variants differ in layout and imagery. Pass `version: "published"` so you see what customers were served; the tool defaults to the draft, which may contain unpublished edits.

An offering may sell through a Flow with more screens than the one `paywall_id` names, or none at
all. Call `list-offerings` (`limit: 100`, following `next_page` until you have every experiment
offering) for each one's `default_flow_id`. An offering with neither that nor a `paywall_id` may be
sold by a `general` Flow: call `list-flows` (`type: ["general"]`, `limit: 100`, following `next_page`)
and find the Flow with a step that refers to the offering. Read Flows with `get-flow` (`expand: ["steps"]`). Only where `published_at`
is non-null and `has_unpublished_changes` is false, render screens with `render-flow-screenshot`
(`flow_id`, `step_id`): it renders the draft. `get-flow` returns the draft too, so otherwise do not
describe its screens as what customers were served. Screenshots are limited to 10 a minute, so render only
the screens that differ or sell, and say which arm or screen you did not see.

Screenshots are rendered with sample prices and offer values. Never take prices, discounts, badges, the default plan, or copy text from a screenshot.

## Step 3b: Store prices (`get-product-store-state`)

Every price, trial, or intro offer you state must come from a `get-product-store-state` call for that product in this run. If you did not fetch it, or the call failed, leave it out, or say it is the catalog price ("catalog price, US"). Call `get-product-store-state` only for the products you will mention, and issue those calls in this same turn.

Pick the product and market the experiment targets:

- Read `targeting_conditions` from step 2a. If they name countries or a platform, quote prices for those, read from `common.pricing.territory_prices[<country>]`, which returns `{ amount_micros, currency }`; an RC Billing or Test Store product returns `common.pricing.currency_prices` instead.
- `amount_micros` is millionths of the currency unit: 11990000 is 11.99. Quote the price exactly as returned.
- If a package has products for several stores, fetch the one for the platform the experiment targets. If it targets every platform, say which store the price is for.
- `indicative_price` from step 2a is US/USD only. If you quote it, call it the US price. Do not quote it for an experiment that doesn't target the US, that excludes the US, or for a product that is not sold in the US.
- A product with no entry for a targeted territory cannot convert there, so report that as a finding.

Trials and intro offers:

- Call something a free trial only if a tool result shows it is free: an App Store `trial_offer`, a Play Store offer phase marked free, or an intro price of 0. A duration alone (eg. `ONE_WEEK`, or `trial_duration` in the catalog) does not say whether it is free or paid. Otherwise call it an intro offer, or a trial with its price if you fetched one.
- The results' `Trials started` row (not `Trials completed` or `Trials converted`) counts customers who started a trial, not whether one is configured. Use it as an adoption signal only; whether a trial exists comes from the store state.

These tools return the current store configuration, not what customers saw when they enrolled. For a stopped experiment, or a long-running one whose prices or offers may have changed, present them as today's configuration and do not attribute historical results to it as if it had been constant.

When a revenue or LTV number does not match a variant's products, read the per-product `segments` in the step 2b results before explaining it: the money may sit in a fallback offering or an unrelated product. Revenue only comes from paid purchases; trials that have not converted produce none.

# Step 4: Interpret results

Understanding what changes were made in the experiment, now interpret the results. Use your best judgment.

Do not set your own threshold for calling a winner. The results' `verdict` makes the same call as the dashboard's results page:

- In `verdict.metrics`, say a variant wins a metric only when that metric's `status` is `winner`, and that it leads when it is `frontrunner`. The variant is `leading_variant`, which can be the control. For `inconclusive` or `insufficient_data`, do not name a winner for that metric.
- `verdict.recommendation` is the call on the experiment's primary metric. `conflicting_metrics` means the variant that wins the primary metric is not the one with the highest Realized LTV per customer (`conflicting_variant`), so report both and do not recommend one outright.
- When `verdict` is `null`, or a metric is not in `verdict.metrics`, describe which variant is ahead without calling it a winner.
- When `verdict.low_exposure` is `true`, say the results are not reliable yet before any call on a variant.

If the user disputes a claim you derived from catalog metadata, check it yourself with `get-product-store-state` (`project_id`, `product_id`) rather than asking the user to check the store.

## Variants that depend on an SDK feature

When a variant relies on an SDK-gated feature, such as a paywall promotional offer or a newer paywall component, check that the enrolled customers can use it. Do this when the results suggest the feature isn't working (eg. no variant purchases carry the promotional offer) or when `targeting_conditions` don't restrict the app version. Use the targeting and audience of the iteration that `get-experiment` returned (the current one, or the one that `iteration_id` selects).

1. Load `sdk-compatibility` and check the gate and any recent SDK release it points to.
2. Load `audiences` for the rule format and field values: audience `platform` values are `iOS` and `android`, not the `ios` used by gates and experiment results.
   Fetch this experiment's `priceExperimentId` value with `get-audience-filter-options`.
3. Pick the version condition, one per platform the experiment runs on, since each SDK has its own minimum:
   - If the feature only needs the SDK, use `sdkVersion` below that platform's gate `min_version`.
   - If it also needs an app code change (the gate description says so), a new enough SDK does not prove the app uses it. Ask the user which app version ships the change, unless you already know, and use `appVersion` below it. Do not guess it from the version distribution.
4. For each platform, call `preview-audience` for the variant's enrolled customers (`priceExperimentId`, `priceExperimentVariant`, and `platform`), with and without the version condition, and compare `stats.total_customers`. These count enrolled customers, not buyers, by their last-seen version, not the version they enrolled on. `priceExperimentVariant` has no iteration, so for an experiment with more than one iteration these counts include the variant's customers from every iteration. Say so when you report them. If an earlier iteration had a different audience (an `audience_changed` in `list-experiment-iterations`), treat the count as a rough signal only.

If many enrolled customers are on builds without the feature, say that the variant partly measures the old behavior; results can't be filtered by app version afterwards. For an earlier iteration (`iteration.is_current` is false), report this as a finding about that iteration only. Otherwise, recommend an audience that requires an app version with the feature: a new iteration if the experiment's `new_iteration` is `available` (see the Lifecycle section of the `experiments` skill), or else a new experiment, stopping this one first if it is still running or paused.

# Step 5: Report your overall findings

Report your overall findings back to the user. Link to relevant entities in the dashboard when helpful, using the dashboard URL a tool result gives you or the `dashboard-links` skill.

## Docs

Check these pages before answering from memory, and cite the one you used. Append `.md` to a
URL for Markdown. For anything not listed, find the page from
https://www.revenuecat.com/docs/llms.txt.

- [Interpret experiment results](https://www.revenuecat.com/docs/tools/experiments-v1/experiments-results-v1)
- [Understand Offering experiments](https://www.revenuecat.com/docs/tools/experiments-v1/experiments-overview-v1)
