---
name: product-store-state
description:
  How to read and change a product's state in the stores (App Store Connect, Google Play, RC
  Billing, Test Store) — prices, availability, localizations, trials and offers, or creating a
  product in a store. Use before answering what to charge in a country, before answering what a product looks like in its store, before adding,
  editing, or removing store products, before advising how to hide or retire a plan, when renewals
  stop on a plan that was removed from sale, before setting up App Store monthly billing with a
  12-month commitment, before advising a refund or cancellation of a Google Play subscription from
  the dashboard, and before submitting products to Apple for review.
---

# Product Store State

The store is the source of truth for prices, availability, localizations, and offers.

MCP and the `rc` CLI (see the `cli` skill) use the same plan/apply model. Prefer whichever surface
is available. With MCP, take exact parameters from the tool schemas. With the CLI, run
`rc commands --schemas --json`; [CLI equivalents](#cli-equivalents) maps the steps below to `rc`
commands.

## Reading

Always use `get-product-store-state`. Never infer store prices, availability, or trial
configuration from `get-product`, `list-products`, or offering data — those carry RevenueCat
catalog data, not the store's state. Surface the response's `warnings` to the user.

Before saying a product has no trial or intro offer, read every product the claim covers:

- **Google Play**: trials and intro prices are offers on a base plan
  (`store_state.base_plans[<id>].offers`). Read every base plan of every product; one plan without
  an offer says nothing about the others.
- **App Store**: read `store_state.introductory_offers`, which lists every free trial and paid
  introductory offer (pay up front, pay as you go) per country. `store_state.trial_offer` only
  summarizes free trials, so never conclude an App Store product has no intro offer from a missing
  or switched-off trial. Check `start_date` and `end_date` before saying an offer is live;
  scheduled offers are listed too.

**Correct:** "`yearly_intro` has no free trial, but it has a paid introductory offer in Australia:
A$9.99 for the first month."

**Wrong:** "The trial is off everywhere, so everyone who picks this package pays A$49.99 right
away."

A `null` product `duration` from `get-product` / `list-products` is expected until the first
purchase and fills in on its own. It is not a sync issue: devices fetch product details from the
store, so paywalls show the correct price and period. Don't open a support ticket for it, and don't
tell the user to set the duration in the dashboard; it can't be edited there.

### When the store read failed

If `store_status.status` is `could_not_check`, RevenueCat could not read the store. Empty
`pricing`, `availability`, or `localizations` then mean the read failed, not that the store has no
values configured. Never tell the user their product has no store prices, or that pricing was not
ingested. Say there was an error getting the product from the store, without guessing a cause.

**Correct:** "There was an error getting this product from App Store Connect, so I can't see its
prices right now."

**Wrong:** "This product has no prices configured in App Store Connect."

If a store read or `validate-app-credentials` says credentials are missing or not configured (for
example "App Store Connect API credentials are missing"), don't retry: nothing changes until the
user adds them. Tell the user which credential is missing, where to create it, and where to add it:

| Credential (`credential_type`)                      | Used for                                | Created in                                                                 | Guide                                                                                                                                                             |
| --------------------------------------------------- | --------------------------------------- | -------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| App Store Connect API key (`app_store_connect_key`) | Reading and changing App Store products | App Store Connect: Users and Access → Integrations → App Store Connect API | [App Store Connect API key](https://www.revenuecat.com/docs/service-credentials/itunesconnect-app-specific-shared-secret/app-store-connect-api-key-configuration) |
| In-App Purchase key (`app_store_subscriptions_key`) | Validating App Store purchases          | App Store Connect: Users and Access → Integrations → In-App Purchase       | [In-App Purchase key](https://www.revenuecat.com/docs/service-credentials/itunesconnect-app-specific-shared-secret/in-app-purchase-key-configuration)             |
| Service account (`google_play_service_account`)     | Google Play products and purchases      | Google Cloud console, then invited in Google Play Console                  | [Play service credentials](https://www.revenuecat.com/docs/service-credentials/creating-play-service-credentials)                                                 |

The user adds each one on the app's page in the RevenueCat dashboard.
A store read that fails for an App Store app needs the App Store Connect API key, not the In-App
Purchase key.

Writes also need a RevenueCat login with write access to the project, and a Google Play service
account needs the **Manage store presence** permission. If a write fails with a credentials or
permission error, report what is missing and how to fix it instead of retrying.

## Google Play refunds and cancellations

Before you say a Google Play subscription can be refunded or cancelled from a customer profile,
call `validate-app-credentials` with `credential_type: google_play_service_account` on that Play
app. Call it even when a key is saved; Google can still reject it.

If `subscriptions_api_permissions` is `valid` or `unknown`, answer as usual.

If that check is `invalid`, do not send the user to Refund or Cancel. Those actions use the same
service account. Relay the check's suggestion,
point them to the Play app's page in the RevenueCat dashboard,
and tell them to refund or cancel that order in Play Console until validation succeeds.

**Correct:** "Refund on this profile can't run. Google is rejecting the service account saved on
the Play app. [The check's suggestion.] Until then, refund this order in Play Console."

**Wrong:** "Open the … menu on the subscription and choose Refund."

If no service account is saved, follow the missing-credentials guidance at the top of this skill.

## Writing

Read the current state with `get-product-store-state` before applying any writes.

Writes are applied through a **Product Store State Plan**. A plan must always be used when creating,
editing and deleting products in the store. A plan is first created, then planned and finally (after the user
has reviewed the plan's changes), applied. Nothing reaches the store until the plan is applied.

There can be at most one active plan in the project. It is the one with a non-terminal status in
`list-product-store-state-plans`.

### Workflow

When writing (editing, creating, deleting) products in the Store, you must always follow this:

1. First, understand the user's desired changes. For this, it can help to `get-product-store-state`
   of existing products.
2. Once the desired changes are clear, call `list-product-store-state-plans`. If a plan is
   already active (a non-terminal status), continue it, or ask the user whether to discard it. Don't
   try to create a second one. Otherwise, `create-product-store-state-plan` with one
   `desired_states` entry per product.
   - Each `desired_states` entry names the product it targets in one of two ways: `product_id` for a
     product that already exists in RevenueCat, or `create_revenuecat_product` for one the plan
     should create. `create_revenuecat_product` requires all of `app_id`, `store_identifier`,
     `type`, `display_name` **and `title`** — `title` is the user-facing name, separate from
     `display_name`, and leaving it out rejects the whole call before the plan is created. When the
     user gave only one name, use it for both.
   - `type` has to suit the store: `one_time` is Play Store only. App Store one-time purchases are
     `consumable`, `non_consumable` or `non_renewing_subscription` (fixed-period access that
     doesn't renew). RC Billing and Test Store one-time purchases are `consumable` or
     `non_consumable`.
   - Every `desired_states` entry also needs `store` (`app_store`, `play_store`, `rc_billing` or
     `test_store`) next to the matching `store_state` payload; the payload alone does not say which
     store it is for, and leaving `store` out rejects the whole call the same way.
     - Correct: `{"product_id": "<id>", "store": "play_store", "store_state": {...}}`
     - Wrong: `{"product_id": "<id>", "store_state": {...}}`
   - A plan holds one store. Every `desired_states` entry in it must have the same `store`;
     create accepts a mix, but planning then fails with "Product store state plans must contain a
     single store." When a change spans stores (for example the same rename on App Store and Play
     Store products), run one plan per store, one after another: finish each plan (applied, or
     discarded with the user's agreement) before you create the next, because the project can
     have only one active plan.
   - Before an App Store plan, check the app: if `get-app`, `list-apps` or `create-app` shows
     `app_store.app_store_connect_api_key_configured: false`, don't create the plan, because
     planning fails until the key is added. If another App Store app in the project has the key,
     offer to copy it with `app_store.copy_app_store_connect_api_key_from_app_id` on `update-app`;
     otherwise tell the user how to add the
     [App Store Connect API key](#when-the-store-read-failed) first.
   - Each Play base plan is its own product (`<subscription_id>:<base_plan_id>`). Put only that
     base plan under `store_state.base_plans`; apply ignores any other base plan on the entry.
   - To change a plan, call `update-product-store-state-plan` only when its `actions` include
     `edit`. Otherwise tell the user what the plan still holds, and ask before you discard it.
     Discard it (when `actions` include `discard`) and create a new one only after they agree. Take
     plan IDs from this project's `list-product-store-state-plans`: "Could not find product store
     state plan" means the ID is stale, so list again instead of retrying it.
   - If create fails due to an already-active plan, fetch it, then
     [link](#how-to-link-to-a-product-store-state-plan) it if possible and describe what is pending
     before deciding with the user whether to continue it or discard it.
3. `plan-product-store-state-plan` and poll via `get-product-store-state-plan` with short wait (5s).
   - As soon as planning finishes, share a [link](#how-to-link-to-a-product-store-state-plan), even
     if it failed. Then summarize `summary` and each `plan_items[*].diff` in plain language.
   - Then read [warnings after planning](#warnings-after-planning) and resolve all blockers before moving to the next step.
4. If planning finished with status `planned` and no item-level `blocker` warnings, follow
   [Confirm before applying](#confirm-before-applying), then call `apply-product-store-state-plan`.
   - If apply fails due to store changes that happened after planning, mention it to the user and
     start the plan again with the new state.
   - Immediately after it starts, [link](#how-to-link-to-a-product-store-state-plan) it to the user
     so that they can keep track of progress.
5. Keep track of progress yourself, by polling `get-product-store-state-plan`.
   - You can estimate progress from the response, based on the status of all items.
   - Between consecutive polls, report estimated progress to the user and wait a reasonable time.
   - When done, report per-product `apply_status` and any `apply_error_message`.
   - If this operation is expected to take more than 10 minutes to complete: stop polling, mention
     the estimated completion time and suggest the user to keep track with the Product Editor or
     ask you for the status again later.
6. App Store products only: if apply succeeded, the changes are reflected in App Store Connect but
   nothing was yet submitted to Apple for review. Once the apply finishes, offer to
   [submit to Apple for review](#submitting-to-apple-for-review), unless they are the app's first
   of their type.
   - Skip this step for other stores such as Play Store, RC Billing or Test Store.
7. Test Store products only: once the apply succeeds, say that they are for testing only and can't
   be sold to real customers. Don't call them ready to sell. For what comes next (entitlement,
   offering, going live), load the `project-setup` skill.

### Confirm before applying

Apply writes to production stores and can change what live customers see and pay. **Never call
apply until you have shown the planned diffs and the user has explicitly confirmed.**

1. Summarize `summary` and each `plan_items[*].diff` in plain language (before → after per field),
   and report every warning as described in [Warnings after planning](#warnings-after-planning).
2. Share the [review link](#how-to-link-to-a-product-store-state-plan).
3. Wait for an explicit go-ahead. Confirm each product's change individually or as one clearly
   itemized batch; never fold unrelated changes into a single confirmation.
4. Only then call apply, and only if `actions` includes `apply`.

Reads do not need confirmation. Submitting products to Apple for review is a separate confirmed
write.

### Warnings after planning

Planning finishing with status `planned` is not the same as the plan being applyable, even if `apply` appears in `actions`. Read both `warnings` (plan-level) and `plan_items[*].warnings`. Report each warning's `severity`, `field`, and `message` verbatim. Never treat a `blocker` as `info` or `warning`, and never argue that a validator does not apply to this store.

- `info` and `warning` (either array): report them. Apply is still allowed. Plan-level warnings are about the plan as a whole (for example App Store rate limits).
- Item-level `blocker` (`plan_items[*].warnings[*].severity`): the plan is not clean. Never call `apply-product-store-state-plan`. Fix the desired state (or ask the user if the fix is unclear), `update-product-store-state-plan`, then `plan-product-store-state-plan` again. Repeat until there are no item-level blockers.

**Correct:** "There's a blocker on `common.availability.territories`: Product has no availability
in the store and none is included in this request. I'll add availability and replan."

**Wrong:** "There's a blocker-severity warning about territories (not applicable to Play); the plan
is applyable. Applying now."

### How to link to a Product Store State Plan

Never describe a plan without linking it. This applies to every plan you mention, whichever tool
call surfaced it: one you just planned, one that already existed and is blocking a create, or an
old one you looked up.

- Any plan you describe, or ask the user to review:
  `https://app.revenuecat.com/projects/{project_id}/product-catalog/product-editor/review-changes?plan_id={plan_id}`
- Only a plan you have already applied, so the user can follow progress:
  `https://app.revenuecat.com/projects/{project_id}/product-catalog/product-editor/commit-to-store?plan_id={plan_id}`
- You can't link it while it's still a `draft`. It's important that you describe the plan content.
- You must show the link even if the operations failed (the UI often shows the errors).

### App Store review screenshots

Apple needs a review screenshot on every App Store product. Use the first of these that applies:

1. An image (PNG or JPEG) the user supplies for the product.
2. Otherwise leave `store_state.review_information.screenshot` out, and apply uploads a blank placeholder. Don't replace the screenshot of an existing product unless the user asks.

To use an image, upload it with `create-product-store-state-review-screenshot` (`filename`, `content_type` and `file_data_base64`; the API accepts only iPhone portrait screenshot sizes, such as 640×1136) and set `store_state.review_information.screenshot.asset_id` to the returned `id` in the desired state of each product the image is for. If the upload fails, leave the screenshot out and tell the user that apply uploads a blank placeholder.

### Submitting to Apple for review

A product configured in App Store Connect is not purchasable until Apple has reviewed it.
`submit-products-to-store` starts that review for products that already exist in App Store Connect;
it changes no store metadata. Apple's
[Submit an In-App Purchase](https://developer.apple.com/help/app-store-connect/manage-submissions-to-app-review/submit-an-in-app-purchase)
documents the process — link it when the user asks how review works, or when a submission is
blocked.

- Only submit the products the user asked for, or the ones that just applied. Never submit every
  product that looks ready.
- Submit a product only once it is in App Store Connect: `apply_status` is `applied` on the plan you
  applied, or `get-product-store-state` reports it in the store.
- Apple takes the first product of each type (`subscription`, `consumable`, `non_consumable`,
  `non_renewing_subscription`) only with a new app version, and `submit-products-to-store` skips it.
  Another `list-products` row of the same `type` is not enough: products created together are all
  still new. Count a product of that type only when `get-product-store-state` reports it approved
  or live — `store_status.status` `ok`, or `raw_store_status` `APPROVED`. Stop once one counts.
  Any other store status does not, including a product from the same plan that is not approved
  yet. If none counts, treat these as the first of their type: do not offer or call the
  submission. Tell the user to add them under **In-App Purchases and Subscriptions** on the app
  version page in App Store Connect and submit that version, and that you can submit later
  products of that type once Apple approves one. Submit anyway only if the user says the app
  already has an approved one of that type.
- Do not submit a product that `get-product-store-state` already reports as approved
  (`store_status.status` `ok`, or `raw_store_status` `APPROVED`); it needs no review.
- Apple's reviewer has to find a new product in the app, or rejects the submission under
  Guideline 2.1(b). If the product is in no offering the app is served, say so and follow
  "New products and App Review" in the `paywall-design` skill.
- Report the response's per-product outcomes, including the ones it skipped.
- When a submission fails, report why and stop. Submit again only if the user asks.

### Rules

- Apply stops at the first failing item and leaves earlier items committed. Retrying re-runs
  only what did not apply.
- Writes are patches: omitted fields stay as they are, a `null` map value deletes that entry, and
  `territories: false` removes availability.

### Pricing across territories

Never invent territory or currency prices or guess them based on approximate exchange rates. If the
user doesn't specify the price for a territory, ask if they want to fill it based on some other
currency. Each store has its own mechanism for filling in the regions you did not price explicitly.

- **App Store subscriptions and Play Store products**: set the base territory in
  `common.pricing.territory_prices` and pass it in
  `common.pricing.equalize_product_prices.base_territory`. Every territory not listed in
  `territory_prices` is set from the base one, replacing its current price, so list any territory
  whose price should stay. To keep current prices and fill only the territories without one, pass
  `common.pricing.equalize_missing_product_prices.base_territory` instead. Never send the
  deprecated `equalize_missing_subscription_prices`: despite its name it replaces current prices
  like `equalize_product_prices`. Never send either directive for App Store one-time products. On
  a Play Store one-time product, only territories the purchase option is sold in or that the plan
  makes available get a price; the rest stay unpriced and off sale.
- **App Store subscription offers**: set the offer in the base territory, then pass
  `store_state.equalize_introductory_offers.base_territory` for introductory offers, or the
  promotional offer's `equalize_territories.base_territory`, to give every territory you did not
  list the offer at Apple's equalized price. Use this when the user asks for an offer in every
  territory or to equalize the rest. Do not scale each territory's own price by the base discount
  unless the user asks for that.
  - `equalize_introductory_offers` replaces the introductory offers of every territory not listed
    in `introductory_offers`, including ones that already have offers. To keep a territory's
    offers, list it with its current schedule from `get-product-store-state`.
  - The base territory needs at least one paid introductory offer. A free trial alone can't be
    equalized; list each territory in `introductory_offers` instead.
  - The equalized offer price ignores each territory's own subscription price. If the user set
    custom territory prices, say the offer may not be a discount there and offer to price those
    territories explicitly.
- **Play Store other regions**: `store_state.base_plans[<id>].other_regions_config` holds the
  `usd_price` and `eur_price` Google uses for regions Play launches in later; it doesn't price
  existing regions. Both equalization directives fill it from the base territory unless you set
  it. A price left out keeps its current value, and the plan is rejected when there is none. Use
  `regional_configs[<region>].price` for regions the user wants to override explicitly.
- **RC Billing and Test Store**: there is no equalization, so the user must provide all currencies
  to be populated in `common.pricing.currency_prices[<ISO>]`. On Test Store, sending a currency
  that already has a price changes that price in place. On RC Billing, a currency that already has
  a price can't be changed, only new currencies added. Say so before drafting any RC Billing plan,
  and offer a new product to swap into the offering instead.
- Every price is an `amount_micros` value, where 1 unit = 1,000,000 micros.

When the user asks you to convert prices from one currency into another, do that conversion; do
not answer with a different basis, such as the ratio of the app's existing prices, in its place.
Convert only with a rate the user gives. Name the rate you used, round to the usual price points,
and show the result for the user to confirm before it goes into a plan. With no such rate, say you
can't look up exchange rates and ask which rate to use for each currency. You may offer another
basis as an option next to that question, never as the answer.

### Trials and offers across stores

Every store models a trial differently and `store_state` is validated per store, so a payload built
for the wrong one is rejected before the plan is created. `store` is the sibling that selects which
schema `store_state` is; do not nest the store name under it. Read `store` first, then compose:

- **App Store**: `store_state.introductory_offers` for free trials and paid introductory offers,
  per country, and `store_state.promotional_offers` for promotional offers, keyed by offer
  identifier. `store_state.trial_offer` is deprecated; never send it together with
  `introductory_offers`.
- **Play Store**: an offer on the base plan —
  `store_state.base_plans[<base_plan_id>].offers[<offer_id>]`.
- **Test Store** and **RC Billing**: `store_state.offer` (one per product). On Test Store, edit an
  existing trial's duration or intro phase in place through a plan on the same product; don't
  create a replacement product. The `offer` field description says which edits are rejected. RC
  Billing offers are create-only.

A free trial is a phase of the offer on Play, Test Store and RC Billing; on the App Store it is an
introductory offer with `offer_mode: FREE_TRIAL`. When the user asks for "a 7-day trial", that
wording does not tell you which shape to use — the product's store does.

App Store paid introductory offers have restricted lengths: `PAY_UP_FRONT` is one period of `P1M`, `P2M`, `P3M`, `P6M` or `P1Y`, and `PAY_AS_YOU_GO` repeats the subscription's own duration, for at most 12 periods and 1 year in total. So a paid first week only exists on weekly subscriptions; on longer plans, propose a paid first month instead and say why.

### App Store monthly plans with a 12-month commitment

RevenueCat supports Apple's "Monthly with 12-Month Commitment": a second billing plan on an annual
subscription, modeled as the product `<annual_store_identifier>:monthly` (e.g.
`com.example.app.yearly:monthly`, never a RevenueCat `prod...` ID; on Google Play, `:monthly` is
just a base plan ID). Set it up yourself through a plan on that product, following the
`store_identifier` description and the plan's blockers. Never say RevenueCat can't do it, and don't
send the user to App Store Connect or the dashboard.

- First monthly prices go out without a `start_date`, even on an approved annual subscription.
- Planning doesn't check Apple's range: 12 monthly payments must cost 1× to 1.5× the upfront price
  in each territory. Check it before you plan.
- Attach `:monthly` to the annual product's entitlement, in its own package.
- It needs iOS 26.4+ and a StoreKit 2 SDK
  ([requirements](https://www.revenuecat.com/docs/subscription-guidance/apple-monthly-with-commitment)),
  so keep the annual plan as the fallback.

Google Play's equivalent is installment subscriptions (`installments_base_plan_type`).

### Changing approved App Store subscriptions

Once an App Store subscription is approved, Apple never applies a price change or a new
introductory offer immediately — each needs a future `start_date`. Check the product's state with
`get-product-store-state` before planning; if it is approved:

- Set an explicit `start_date` (the next day works) on each
  `common.pricing.territory_prices[<territory>]` entry you change and on any intro/trial offer you
  add. Apple rejects the change without one, and apply stops at the first territory missing it.
- Introductory offers that already started can't be deleted or replaced, only ended with an
  `end_date`: change only `end_date` and keep the offer's `start_date` as GET returns it.
  Promotional offers have no `start_date` and can't be deleted. Planning rejects deleting or
  replacing either, because customers may hold the offer.
- Tell the user the change takes effect on that date rather than immediately, then create the
  plan in the same turn with that `start_date`. The date constraint does not make the request
  unclear: do not wait for the user to accept tomorrow, or to re-confirm a SKU, territory, or
  subscriber scope they already stated.
- `equalize_missing_product_prices` remains the right way to fill unpriced territories. Those
  territories get their first price immediately, because Apple rejects a scheduled first price.
  `equalize_product_prices` also carries the base territory's `start_date` into the
  already-priced territories it replaces. Don't enumerate every territory by hand just because the
  product is approved.

### Availability and existing subscribers

**Removing an approved App Store subscription from sale also stops renewals for the people already
on it.** That covers setting every territory to `false` and "Remove from Sale" in App Store Connect.
Each subscriber keeps access until the period they paid for ends, and then it doesn't renew. Apple
has no setting that blocks new purchases but keeps renewals
([Apple: set availability](https://developer.apple.com/help/app-store-connect/manage-subscriptions/set-availability-for-an-auto-renewable-subscription)).

- To hide a plan from new users, change what the app shows: take its products out of the offerings
  and paywalls, and leave store availability alone. Existing subscribers keep renewing.
- While the plan is on sale, subscribers in the same subscription group can still switch to it from
  Apple's subscription settings. Say so plainly. Never present removing it from sale as a fix for
  that without saying it ends renewals for everyone on the plan.
- Planning rejects removing territories from an approved App Store subscription. That rejection
  protects the subscribers. Never tell the user to do the same thing by hand in App Store Connect.
- Remove a plan from sale only when the user wants to end it for existing subscribers too. Tell them
  current subscribers stop renewing at the end of their period, and that Apple expects them to give
  subscribers at least 31 days' notice before service stops.
- When renewals stop on a plan the user removed from sale, or whose store status is "Developer
  Removed from Sale", that is the cause. Don't look for a RevenueCat sync problem. Tell them to put
  it back on sale in every territory it was in, and that renewals which already lapsed may not come
  back.

**Correct:** "Removing the $4.99 plan from sale would stop renewals for everyone on it too. To hide it
from new users only, I'll take it out of your offerings. It stays on sale, so current subscribers keep
renewing, but they can still switch to it in Apple's subscription settings."

**Wrong:** "Remove it from sale in App Store Connect. Existing subscribers keep renewing; only new
purchases are blocked."

### Gotchas

- App Store localizations: name ≤ 30 characters, description ≤ 45. The API accepts longer values
  and Apple rejects them.
- App Store introductory offers are per country in Apple, and countries priced or made available
  later don't get them automatically. `equalize_introductory_offers` covers only the countries
  that exist at apply time. An offer is live when its `start_date` is empty or not after
  today and its `end_date` is empty or after today; `introductory_offers` also lists scheduled
  offers. Only say a trial or intro offer is live everywhere when every priced and available
  country has a live one of that `offer_mode`, and say when offers are only scheduled. Never send
  `trial_offer.territories` back in writes or plans.
- App Store approved-subscription price changes and new introductory offers are never immediate —
  they need a future `start_date`. Set one on the change you request; the API won't invent it for
  you. Promotional offers and `end_date` changes don't take one.
- Products cannot be deleted from a store. To retire one, set its territories to `false` (and Play
  base plans out of `ACTIVE`), then `archive-product` if it should also stop appearing in
  RevenueCat. Retiring an App Store subscription this way stops its existing subscribers'
  renewals; see [Availability and existing subscribers](#availability-and-existing-subscribers).

## CLI equivalents

See the `cli` skill for install, auth, and schema discovery. Mapping:

- Read: `rc products show <product-id> --store-state`
- Create + compute diff: `rc products store plan <app-id> --file <csv|json>`
- Re-display a saved plan: `rc products store show <plan-id>`
- Apply / discard: `rc products store apply <plan-id>` / `rc products store discard <plan-id>`

CLI apply waits for completion (no separate poll). Still show the plan diff and wait for
confirmation before `apply`. Confirm exact flags with `rc commands --schemas --json`.
