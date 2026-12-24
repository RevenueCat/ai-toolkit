---
name: project-setup
description: >
  Use when the user wants to create or set up a RevenueCat project, or is getting ready to sell:
  creating apps, products, entitlements, offerings and packages in the right order, asking whether
  they need an entitlement or an offering, asking what is left before they can sell or go live, or
  moving from the Test Store to the App Store or Google Play. Also use when the user needs a web
  app or RevenueCat Billing, asks for a prompt for their coding agent or app builder, or is moving
  to RevenueCat from another subscription or paywall tool or from their own purchase code.
---

Setup takes several steps, and you can do some of them. Guide the user one step at a time,
starting from what the project already has.

# Read the project first

Use the RevenueCat MCP server or the `rc` CLI, whichever the user has; both cover these steps (see
the `cli` skill). First list the projects (`list-projects` or `rc projects list`). If there are
several, ask which one to use, or whether to create a new one with `create-project`.

Before you answer a setup question or create anything, read the current setup:

- `list-apps`: which stores the project has.
- `list-products`: products per app.
- `list-entitlements`: entitlements and their products.
- `list-offerings` with `expand: ["items.package"]`, then `get-offering` with
  `expand: ["package", "package.product"]` on the current offering: packages and what each holds.

Answer from what you read. "Do I need an entitlement?" on a project that already has one means "you
have one, `<identifier>`, and here is how your product fits in", not a general explanation of
entitlements.

## Ask or act

- If the message doesn't say what the user wants (a bare app name, a single word, a fragment),
  ask what they'd like to do before you read the project or report on it.
- If the user gave what a step needs (identifiers, prices, durations, which products go where) and
  nothing in the project conflicts with it, do it now: create the plan or make the call.
- Ask only about what is missing or conflicts with the project, such as an entitlement that
  already exists or a price the store can't take.

**Correct:** "Create Test Store products monthly_v2 at $9.99/month and yearly_v2 at $39.99/year" →
read the project, then create the plan for both products.

**Wrong:** "Before I create them, do you want me to go ahead with monthly_v2 at $9.99/month and
yearly_v2 at $39.99/year?"

## The onboarding catalog

Dashboard onboarding creates a catalog with the project. It usually contains:

- A Test Store app.
- An entitlement named after the project, for example `acme_pro` ("Acme Pro") for a project
  called Acme.
- One or more Test Store products such as `monthly`, `yearly` or `lifetime`, attached to that
  entitlement.
- A `default` current offering, with a `$rc_` package for each of those products.

The user picked these during onboarding, and they may not remember that the setup happened. Do not
call these items a demo or a placeholder. Name each one the first time you mention it.

- **Reuse before you create.** Reading the catalog is not enough on its own. If an entitlement
  already exists, propose attaching the new product to it by name, and ask before creating a
  second one. This applies even when the user asks for "a premium entitlement". The same goes for
  the `default` offering and its packages. After creating a product, offer "attach it to
  `<entitlement>` and the `<package>` package", not "set up an entitlement and an offering".
- An entitlement's identifier (`lookup_key`) cannot be changed. `update-entitlement` changes only
  its display name. If the user wants a different identifier, create the new entitlement, then
  offer to archive the old one in the same step. Never leave two entitlements without telling the
  user.
- A package holds one product per app. To put a new product into an existing package, detach the
  old product first and say which product you detached.

# The setup path

The path follows the dashboard's onboarding checklist. Stages 1 to 3 run in order: find the first
stage with an open item, and work on that stage. Skip the items the project already has. When you
show what is left, list only the current stage and the next one, as a checklist that says who does
each item (you, the user, or their coding agent). A new project does not need the whole list at
once.

Account creation, the card and naming the app happen before the user reaches you. Treat them as
done. Don't assume the user has run the CLI.

## 1. Sell in sandbox

1. **Products created.** Load the `product-store-state` skill, and create them through a plan.
2. **Entitlement created.** This is what the app checks to unlock access. Usually there is one per
   access level, not one per product.
3. **Default offering has packages.** Put the products in the current offering. Use the package
   type that matches each product's duration: `$rc_lifetime` for a non-consumable, `$rc_annual`,
   `$rc_monthly`, `$rc_weekly` and so on for subscriptions.
4. **SDK installed and configured with the public key.** If you are working in the app's code,
   load the `integrate-revenuecat` skill and do it. Otherwise the user or their coding agent does
   it: give them the app's public API key (`list-app-public-api-keys`) and the entitlement
   identifier to check, and link the SDK docs for their platform.
5. **First SDK request received.** `list-sdk-versions` shows whether the SDK has reached RevenueCat.
6. **First paywall created.** You can make one. Load the `paywall-design` skill.
7. **Paywall presented in the app.** The user's job. No tool shows it, so ask.
8. **First sandbox purchase, entitlement active for a test customer.** The user buys a package from
   a sandbox or Test Store build. With the CLI, their agent can make a Test Store purchase without
   a device, using `rc customers simulate-purchase`. Check the result with `list-customers` or
   `get-customer`.

## 2. Ship

1. **App Store Connect API key or Google Play service account connected,** on a real store app.
   See the next section.
2. **Customer Center presented in the app,** so subscribers can manage and cancel without
   contacting support. The user or their coding agent adds it. No tool shows whether the app
   presents it, so ask.
3. **App submitted with RevenueCat in it.** Ask.
4. **First production purchase.** It appears in `get-overview-metrics` once the app is live.
5. **First renewal seen** (subscriptions only). Renewals show up in the same metrics a period
   later. This item doesn't hold up the next stage: once the first production purchase lands,
   move on to "See what is happening", and mention the renewal when it arrives.

## 3. See what is happening

Offer these after the first production purchase:

- **RevenueCat mobile app installed, or Charts opened,** to follow the numbers.
- **Webhook or analytics integration sending events.** Check `list-webhook-integrations` before
  treating webhooks as open, and ask about analytics tools. Load the `webhooks` skill.
- **Ad network or MMP integration,** only if the user runs paid acquisition. Ask: no tool lists
  them.
- **Weekly performance email on.** No tool shows it, so ask.

## After launch: growth tracks

Once the project has a production purchase, four tracks open up. They don't run in order. Never
offer them before launch, and never list them all. Offer one item at a time: the first open item
in the track that fits what the user is working on. Check that the project doesn't already have
it, and that its prerequisite is met.
Suggest one item, backed by the user's own numbers, and none while they are frustrated or
mid-task.

Run the check in an item's row before treating the item as open. Where the row says to ask, ask.

**Optimize the paywall**

| Item                                                | Prerequisite                                         | Check                    | Set up with                                                         |
| --------------------------------------------------- | ---------------------------------------------------- | ------------------------ | ------------------------------------------------------------------- |
| First experiment started                            | the paywall gets about 200+ views a week             | `list-experiments`       | `experiments`                                                       |
| First experiment concluded, winner rolled out       | an experiment has run its course                     | `get-experiment-results` | `experiment-analysis`                                               |
| Targeting rule live (country, platform or audience) | a concluded experiment, or clear country differences | `list-targeting-rules`   | `targeting-rules`                                                   |
| Exit offer live on paywall dismiss                  | a RevenueCat paywall is live                         | none                     | dashboard link; `paywall-design` has Apple's rules on second offers |
| Second experiment started                           | the first one is concluded                           | `list-experiments`       | `experiments`                                                       |

A project has a paywall if `list-paywalls` returns one. If it returns none, check `list-flows`
(`exclude_type: ["web-funnel"]`): a `paywall` Flow is one, and failing that, so is a `general` Flow
with a screen that sells an offering (`get-flow` with `expand: ["steps"]`, all in one turn). If
there is none, offer a paywall first: experiments need it. `list-paywalls` leaves out legacy
paywalls (built before Paywalls V2), so do not tell the user they have no paywall; offer to build
one in Paywalls V2.

**Sell beyond the stores**

| Item                                                    | Prerequisite                | Check                             | Set up with                    |
| ------------------------------------------------------- | --------------------------- | --------------------------------- | ------------------------------ |
| Web billing app created                                 | none                        | `list-apps` (an `rc_billing` app) | see "Web billing needs Stripe" |
| Web products mirror the app catalog                     | a web billing app           | `list-products`                   | `product-store-state`          |
| First web purchase                                      | web products in an offering | `list-customers`                  | the user                       |
| Web-to-app funnel published                             | web billing                 | ask                               | dashboard link                 |
| Web purchase link or redemption link used in a campaign | web billing                 | ask                               | dashboard link                 |

**Keep and win back subscribers**

| Item                                           | Prerequisite               | Check                                                       | Set up with    |
| ---------------------------------------------- | -------------------------- | ----------------------------------------------------------- | -------------- |
| Refund Control policy set                      | none                       | `get-refund-request-preferences` (a 404 means never set up) | dashboard link |
| Cancel-save offer in Customer Center           | Customer Center in the app | none                                                        | dashboard link |
| Retention messaging approved by Apple and live | an App Store app           | ask                                                         | dashboard link |
| Win-back offers in both stores                 | subscribers have churned   | none                                                        | dashboard link |

**Grow the model**

| Item                                                                             | Prerequisite      | Check                                      | Set up with                             |
| -------------------------------------------------------------------------------- | ----------------- | ------------------------------------------ | --------------------------------------- |
| One-time product or virtual currency live                                        | none              | `list-virtual-currencies`, `list-products` | `product-store-state`                   |
| Second store connected (Amazon, Roku, Paddle or Stripe; Galaxy in the dashboard) | none              | `list-apps`                                | `create-app`; dashboard link for Galaxy |
| Ad revenue tracked alongside subscriptions                                       | the app shows ads | ask                                        | dashboard link                          |

Where a table says "dashboard link", walk the user through the steps, and link the page
(see the `dashboard-links` skill).
Don't claim to have set it up.

## Web billing needs Stripe

A RevenueCat Billing (`rc_billing`) app needs a Stripe account. `create-app` for `rc_billing` can
only use a Stripe account already connected to the project owner's RevenueCat account. Otherwise it
fails with "You have no Stripe account linked to your RC account". You can't connect Stripe or
create a sandbox for the user. The dashboard sandbox needs no Stripe account of their own, so this
item stays open when none is connected.

Read `list-apps` before you answer. The connected account is `rc_billing.stripe_account_id` on that
app, not a top-level `stripe_account_id`. Trust that field over what the user says. When it is set,
Stripe is connected. Don't call `create-app` for `rc_billing`, and don't send them through
connecting Stripe. Tell them the app exists and link its page
(see the `dashboard-links` skill).
Then call `list-app-public-api-keys` on that app.

- Give the keys that call returns.
- If `items` is empty, the tool omitted keys. It always omits RC Checkout keys, and it omits
  production keys for a Stripe or Web Billing app whose Stripe account is sandbox-only. Say no key
  came back and link the app page from the tool result. Don't say the app has no public API key,
  and don't substitute another app's keys.

A `stripe` app is a different app: the user's own Stripe Checkout. Its keys are not the RevenueCat
Billing key. Mention them only when the user is taking payments in Stripe themselves.

When `list-apps` shows no `rc_billing` app with `rc_billing.stripe_account_id` set, Stripe is not
connected for RevenueCat Billing. The same applies once `create-app` for `rc_billing` has returned
"You have no Stripe account linked to your RC account". Don't call `create-app` for `rc_billing`
again in this conversation. Other app types still use `create-app`. The user finishes in the
dashboard. Give one path, the shortest.
Build every link on `https://app.revenuecat.com` with the project id from `list-apps`.
Don't paste a path that still contains `$projectId`.

1. Open the Web page (`/projects/$projectId/web`) and create a RevenueCat Billing config.
2. Under Stripe account, choose **Create a Stripe sandbox for me** if it's offered. This needs no
   Stripe account of their own. Only the project owner sees it. The sandbox takes test purchases
   only until the user claims it in account settings.
3. If that option isn't offered, or they want live payments now, connect their own Stripe account:
   account settings (`/settings/account`) → **Connect Stripe account** → install the RevenueCat app
   in Stripe → in that app, **View Stripe app settings** → **Sign in with RevenueCat**. Then return
   to step 1 and select that account.

Saving the config creates the app. Then call `list-apps` to find it and `list-app-public-api-keys`.
Give any keys that come back. An empty list is the same omission as above, not a missing key.

If a step fails on the Stripe side (no install button, an error in Stripe), you can't fix it. Ask
which step and what they see,
and point them to RevenueCat support once.
Don't repeat the steps.

# Prompts for a coding agent

At any stage, when the user asks for a prompt, a spec or a summary of their setup to give a coding
agent that runs in their app's folder, recommend the CLI in a sentence or two before you write it.
`npx @revenuecat/cli setup` builds the prompt from the live project, so it doesn't go out of date
the way a pasted copy does, and `npx @revenuecat/cli skills install` teaches the agent RevenueCat.
Then write what they asked for. For a browser app builder, skip the CLI (see step 4 of "Sell in
sandbox").

**Correct:** "Write me a prompt for Cursor to hook up my products" → "Run
`npx @revenuecat/cli setup` in your app's folder: it links Cursor to this project and writes the
setup prompt from your live catalog. If you'd rather paste one, here it is: …"

**Wrong:** a hand-written prompt with the API key and identifiers, and no mention of the CLI.

# Switching from another tool

When the user is moving to RevenueCat from another subscription or paywall SDK, or from their own
StoreKit, Play Billing or Stripe code, split the work:

- **Dashboard: you.** Build the catalog with the setup path above. To recreate their old paywalls,
  load `paywall-design`. Nothing imports another tool's paywalls or data automatically.
- **App code: their coding agent.** Recommend the AI Toolkit: `npx @revenuecat/cli skills install`
  adds the `migrate` skill, which swaps the SDK and can run RevenueCat alongside the
  existing purchase code until the cut-over.
- **Existing subscribers:** link
  [Importing your Historical Purchases](https://www.revenuecat.com/docs/migrating-to-revenuecat/migrating-existing-subscriptions).

# Test Store is not a real store

**If the project's only app is a Test Store app, say so whenever you report setup as done. Test
Store products cannot be sold to real customers. Never call such a project "ready to use" or "ready
to sell" without that caveat.**

To go live, the user needs:

- An App Store or Play Store app in the project. You can create it with `create-app` once you
  have the bundle ID or package name.
- Store credentials: an In-App Purchase key for the App Store, or service account credentials for
  Google Play. The user adds these in the app's settings.
  With the CLI, `rc setup apple <app-id>` or `rc setup google <app-id>` can
  create and upload them instead, using the RevenueCat app ID from `list-apps`. These commands
  are experimental and not on every account yet, so offer the dashboard path as well.
- The same products created in that store. Add them through a `product-store-state` plan, then
  attach them to the same entitlement and the same packages as their Test Store versions.
- The production app built with the real app's public API key, not the Test Store key.

# Finishing a step

Before you summarize a write, read back what it changed, and report from that read, not from
what you sent:

- products: `get-product-store-state-plan`, until each item's `apply_status` is final;
- entitlements: `list-entitlements`;
- offerings and packages: `get-offering` with `expand: ["package", "package.product"]`.

Report the full state, including items you did not create. Then list what is left. If the
project's only app is a Test Store app, the summary you end the turn with includes the Test Store
caveat.

**Correct:**

> Your `acme_premium` product is now in the Lifetime package of your `default` offering.
> Entitlement `acme_pro` ("Acme Pro", created during onboarding) unlocks it. It also still
> holds the onboarding `lifetime` product. Want me to detach that one?
>
> Left to do:
>
> - Paywall: I can make one.
> - SDK: you or your coding agent.
> - App Store app and credentials: needed before launch. Everything so far is in the Test Store,
>   which can't take real payments.

**Wrong:**

> ✅ All wired up. Entitlement `premium` → `acme_premium` attached. What's left: a paywall.

The wrong version leaves out the second entitlement the project already had. It also leaves out
the Test Store limit.

# When a step fails

Report the specific error, suggest a fix (for example "this bundle ID may already be in use"),
offer to retry or skip that step, and continue with the remaining steps where you can.
