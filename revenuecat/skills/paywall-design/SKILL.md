---
name: paywall-design
description:
  Must invoke for any request to create, edit, evaluate, understand, or improve a RevenueCat
  Paywall in the dashboard — including questions about a specific paywall or general paywall
  design recommendations, when the user's paywall is built in another tool or in their own app
  code, and uploading images or fonts to paywall resources / the Media Gallery. Not for presenting a paywall in app code (use the paywall skill).
---

# Designing and editing RevenueCat Paywalls

This skill covers the **dashboard paywall**: creating, duplicating, editing, auditing, and
publishing. To **display** a configured paywall in the app with RevenueCatUI, use the `paywall`
skill instead.

Paywall advice requires a paywall. An offering whose `paywall_id` is null has no paywall you can read: it is either a custom paywall built in the app, or a legacy RevenueCat paywall (built with the original paywall templates, before Paywalls V2) that the API does not expose. Either way its screen is invisible to you, unless a `general` Flow sells the offering (see "Evaluating a paywall"). Say so without guessing which of the two it is (unless the project or the user names the tool, see "Paywalls built in other tools" below), never describe what the screen shows, and keep your advice to what RevenueCat actually controls.

A `null` product `duration` from `get-product` / `list-products` is expected until the first purchase and fills in on its own. It is not a sync issue: devices fetch product details from the store, so paywalls show the correct price and period. Don't open a support ticket for it, and don't tell the user to set the duration in the dashboard; it can't be edited there. Rely on `get-product-store-state` for the product's actual setup in the store.

A paywall is a type of Flow. To create one with the `rc` CLI (see the `cli` skill):

```bash
echo '{"display_name":"Pro paywall","type":"paywall"}' | rc flows create --config -
rc flows edit <flow-id> --prompt "..."
rc flows attach <flow-id> <offering-id>
rc flows validate <flow-id>
rc flows publish <flow-id>
```

- `create` makes an empty draft and `edit` designs its screens, so run `edit` before `attach`.
  Run `edit` again to change the paywall; it saves to the draft.
- `publish` makes the draft live for customers: run it only when the user asks. It prompts for
  confirmation, and needs `--yes` under `--no-input`.
- A paywall Flow is served through the offering attached to its `single_step_fallback_id`, the
  purchase screen, which SDKs without Flow support also show. `edit` sets it on a new Flow. Check
  it with `rc flows show <flow-id> --json` before publishing.
- If `attach` warns that another screen or paywall claims the offering, this Flow is not served
  through it: tell the user. Changing the offering of a published paywall Flow requires
  `rc flows unpublish`, which takes it offline, so ask first.
- `rc flows list --type paywall` and `rc flows show <flow-id>` find and read existing ones.
  Paywalls that are not part of a Flow are not listed: use MCP or the paywall builder for those.

Prefer MCP below when you need screenshots or a structured `get-paywall` read.

## Media and fonts

MCP cannot upload files to the project's Media Gallery or font library: the server is remote and
cannot read the user's disk. If you have a shell, write or generate the file on disk, then upload
it with the CLI. Run the install and login checks in the `cli` skill first. Do not drive the
dashboard in a browser to upload:

- **Images:** `rc media-assets upload <file>` (jpg/png/webp/avif/heic/heif, up to 2 MiB).
  `rc media-assets list` shows what is already in the gallery.
- **Fonts:** `rc fonts upload <file>` (ttf/otf, up to 5 MiB). `rc fonts list` shows uploaded
  fonts.

Confirm flags with `rc schema media-assets upload` / `rc schema fonts upload`.

Without a shell, the user uploads it themselves: give them the `rc` command to run, or have them
upload it in the RevenueCat dashboard.

`create-paywall-ai` / `edit-paywall-ai` can generate hero or background images as part of an edit.
That is not a Media Gallery upload. If the user wants a reusable project asset, upload with
`rc media-assets upload`.

## Evaluating a paywall

When evaluating a RevenueCat Paywall, use the `render-paywall-screenshot` RevenueCat tool to look at a static render of above-the-fold content of the paywall. The render is for you, not something to display to the user.

Only the published version of a paywall is live; a draft holds unpublished edits that users do not see, and can be an unfinished work in progress. `get-paywall` returns both versions under `components.published` and `components.draft`; judge what users see from `published`. Pass `version: "published"` to `render-paywall-screenshot` to see what customers are served; it defaults to the draft. Never describe draft content as live or shipping.

For a specific identified paywall, match the tool to the question:

- **Exact configuration** (default package, component bindings, offer-conditional content):
  `get-paywall` with `expand: ["components"]`. Without that expand, component configuration is
  omitted.
- **Visual inspection**: `render-paywall-screenshot`. A screenshot cannot verify
  configuration-dependent details.
- If a tool answer conflicts with what the user reports seeing, verify with `get-paywall` before
  disputing their observation; if `get-paywall` is unavailable, say you could not verify rather
  than disputing them.

The paywall tools cover one screen. A paywall can be a Flow with several: an offering's
`default_flow_id` names its paywall Flow, and `list-flows` lists every Flow, including `general`
Flows that sell an offering with no `paywall_id`: `get-flow` with `expand: ["steps"]` shows which
offering each step refers to. For a Flow:

- **Exact configuration**: `get-flow` with `expand: ["steps"]`.
- **Visual inspection**: `render-flow-screenshot` with the Flow ID and a `step_id` from `get-flow`.
  It renders one screen; render only the screens you need, at most 10 a minute.

Both show the Flow's draft. It is what users see only when `published_at` is non-null and
`has_unpublished_changes` is false; otherwise say you looked at the draft. If a published Flow has
unpublished changes and is an offering's `default_flow_id`, `render-paywall-screenshot` (that
offering's `paywall_id`, `version: "published"`) shows its live paywall screen.

For general paywall advice that is not about a specific paywall, answer directly without calling
these tools.

If `get-paywall` fails, you may still report observations explicitly visible in a screenshot. State
that configuration-dependent details were not verified; do not silently replace structure-aware
analysis with screenshot reasoning.

Paywall screenshots are static previews of one device size; they are not what the user sees in the paywall builder or in their app. Package prices in them come from the attached offering (sample prices when none is attached), but discount, savings and offer text use sample values: never quote those figures or report them as something to fix; work them out from the store prices instead. When the user reports a visual defect after an edit (a shape, size, position, or element that is still wrong or missing), their report is the ground truth: a preview that looks right does not show the defect is gone, least of all when it already looked right before they complained. After the next edit, say what changed in the configuration (read it with `get-paywall` when unsure) and ask them to check it where they saw the problem. Do not tell them it is fixed, or point at the preview as proof, for a defect only they can see. If the same defect survives two edits, stop retrying the same approach: say the preview cannot reproduce it, describe the configuration behind it, and link the paywall builder so they can adjust it directly.

## Editing

When the user explicitly asks you to edit an existing paywall, use `edit-paywall-ai`. It starts an
async task: poll `get-paywall-ai-task` with the returned task ID about every 10–15 seconds until it
succeeds or fails. Do not call `edit-paywall-ai` again for the same request unless the task fails.
Image-generation edits can take several minutes.

If `edit-flow-ai` is available, use it with the flow's ID (starting with `wf`, from `list-flows`)
for a flow of any type, including paywall-type flows and multi-step paywalls. It edits both the
screens and the flow between them: where each button leads, the order of the screens, and adding or
removing screens. A paywall ID behind a flow screen cannot be edited as a paywall: edit it through
its flow. Poll `get-flow-ai-task` the same way.

If the user wants to edit manually, link to the paywall builder:

```
https://app.revenuecat.com/projects/{project_id}/paywalls/{paywall ID starting with pw}/builder
```

The builder also has a conversational AI editor in the left toolbar; you cannot link to it
directly.

If the user attaches images to the current message and the tool schema accepts them, pass them
through and tell the editor how they should be used. Do not reproduce visual details
unnecessarily. Images from earlier messages are not still attached — ask the user to attach again.

To make an edit to a Flow undoable, save the draft first with `create-flow-version` (CLI:
`rc flows versions save <flow-id> --name "..."`). To undo edits to a Flow, confirm with the user,
then either:

- Go back to a saved version: find it with `list-flow-versions`, then `restore-flow-version` (CLI:
  `rc flows versions list <flow-id>`, `rc flows versions restore <flow-id> <version-id>`). Each
  publish also saves a version, named `Published`. Restoring overwrites the current draft without a
  backup, so save it as a version first if the user may want it back. On a published Flow, the
  restored name, metadata and maximum width can change for customers right away.
- Go back to the published Flow: `discard-flow-draft` (CLI: `rc flows discard-draft <flow-id>`).
  This cannot be undone. It does not revert the Flow's name, metadata, custom parameters or maximum
  width.

Neither publishes the screens. A paywall that is not a Flow has no undo in MCP or the CLI: tell the user they
can restore an older version in the paywall editor.

## Duplicating

When the user asks for a paywall that copies, duplicates, or mirrors an existing one, use the `duplicate-paywall` RevenueCat tool rather than `create-paywall-ai`. `create-paywall-ai` designs from a blank paywall and a text prompt, so it reproduces only what your prompt describes: images, exact component structure, and anything you did not mention are regenerated rather than copied. `duplicate-paywall` copies the source paywall — its current draft by default, or its published version if you pass `source_version: published` (fails if the paywall has never been published) — into a new unpublished paywall. Choose deliberately rather than taking the default: when the source has a published version (`get-paywall`'s `published_at` is non-null), pass `source_version: published` — that's the paywall the user means when they reference one by name or link. Only take the `draft` default when the user is explicitly asking to copy in-progress, unpublished edits, or the source has never been published. Say which version you copied. Pass `offering` (`lookup_key` and `display_name`) to also duplicate the source paywall's offering — packages only — and attach the copy to it; omit `offering` to leave the copy unattached. When the user's framing is offering-first — a second offering that should carry the same paywall — use `duplicate-offering` instead, which copies the packages and the attached paywall together. Then apply the requested differences to the copy with `edit-paywall-ai`, and describe the result as a copy of the original rather than as a new design.

A paywall that is a screen of a Flow is not copied or edited on its own: `get-paywall` can't find it, so find its Flow with `list-flows` and `get-flow`. Copy the whole Flow with `duplicate-flow`, or with `duplicate-offering` when the copy needs its own offering, and change it with `edit-flow-ai`.

Duplication does not cover every paywall — multipage paywalls are not supported by either tool. If duplication is unavailable or fails for the source paywall, you may fall back to `create-paywall-ai`, but tell the user the result is a reconstruction from a description, not a copy, and that details such as images will differ.

## Creating

If `create-flow-ai` is available, create a new paywall with it and `type: paywall`: it builds a
paywall of one screen or several (a multi-step paywall). Pass `offering_id` when the paywall should
sell a specific offering.

Use the `create-paywall-ai` tool, which creates a draft only, when no flow tool is available. With either tool, pass as `offering_id` the offering the user names, or one you can confidently identify from RevenueCat context. When no offering is clear, create the paywall without one.

Before creating either way, consider using RevenueCat tools such as `list-offerings`, `get-offering`, `get-offering-prices`, `list-products`, `list-apps`, `get-app`, `get-project-ui-config`, `list-paywalls`, or feature adoption context to understand the app, products, pricing, brand conventions, and existing paywalls.

`create-paywall-ai` starts an async task: poll `get-paywall-ai-task` about every 30 seconds until it
succeeds or fails. Image-heavy creation can take 5–10 minutes; do not call `create-paywall-ai`
again for the same request unless the task fails. Inspect the app/codebase and pass concise
`codebase_context` (premium features, brand colors, visual direction, tone, products, audience)
and `app_context` when you can infer it.

An offering can have at most one attached RevenueCat Paywall. If RevenueCat context shows the offering has a `paywall_id`, do not pass that offering as `offering_id` when creating a paywall. Explain that it already has a paywall, and pick the option that matches what the user asked for:

- The new paywall should look like the existing one: duplicate it (see above). This is the right choice whenever the user said "same as", "like", "copy", or "mirror". An offering already having a paywall is a reason to duplicate, not a reason to design from scratch.
- The existing paywall should change: edit it with `edit-paywall-ai`, or, when it is a screen of a Flow, edit that Flow with `edit-flow-ai`.
- The new paywall is a genuinely different design: choose a different or unattached offering, or create an unattached draft using the offering's products and pricing as context.

Do not present an unattached `create-paywall-ai` draft as the way to satisfy a duplication request.

Only when the user asks for a paywall with monthly billing and a 12-month commitment: RevenueCat Paywalls can sell it from the App Store product `<annual_store_identifier>:monthly` in its own package, so load the `product-store-state` skill to set it up, and never say Paywalls can't do it.

For new paywalls, fold the useful context you gathered into the `create-paywall-ai` prompt: app identity, target audience, core value proposition, product durations, trials, price points, existing paywall patterns, relevant brand colors or fonts, and any user-stated design direction. Keep the prompt concrete enough for a one-shot draft and do not ask the tool to publish.

A duplicated or newly created paywall is an unpublished draft. Experiment treatments are built as `experiments` describes. Do not publish unless the user explicitly asks, except when preparing a treatment offering for an experiment (see `experiments`).

# Paywalls built in other tools

Many apps show their paywall with another paywall tool or with their own code, and use RevenueCat for purchases, entitlements and analytics. You have no access to those tools: you cannot read, edit or publish their paywalls, and their paywall-level conversions and their own experiments stay in that tool. RevenueCat's paywall charts only count RevenueCat Paywalls.

Recognize this setup from the signals below before giving paywall advice, and name the tool only when the user names it:

- Offerings with `paywall_id: null` (see the first paragraph of this skill).
- Offering `metadata` naming a paywall provider.
- Customer attributes set by the tool, such as a provider name, a paywall ID or a placement name.
- Purchases with no presented offering. A purchase made outside a RevenueCat offering is untagged, so per-offering and per-paywall splits miss it.

The app can still report when a customer sees a paywall it didn't build with RevenueCat: it calls `trackCustomPaywallImpression` from the RevenueCat SDK each time the paywall becomes visible, optionally with a `paywallId` and the offering it shows (the current offering when none is passed). RevenueCat uses these impressions for the "Paywall view" filter in Experiments results, which limits results to customers who actually saw a paywall. It needs a recent SDK (for example purchases-ios 5.66.0, purchases-android 9.26.1, react-native-purchases 9.14.0, purchases-flutter 9.15.0, purchases-js 1.55.0); check the RevenueCat docs for other platforms and for the details. Impressions from the iOS Simulator or TestFlight are not counted in experiment results.

When the paywall lives in another tool:

- Help with what RevenueCat holds: conversion, trials, plan mix, retention and LTV from charts, store prices and products, and the customer's purchase history. Take the user's description or screenshot of the screen as ground truth, and say which paywall-level numbers only their tool has.
- Review a screenshot the user attaches the way you would audit a RevenueCat paywall, and say the advice has to be built in their tool.
- RevenueCat Experiments test offerings, so they work with a paywall built elsewhere as long as that paywall shows the products of the offering the RevenueCat SDK returns as current. That is common when the paywall is in the app's own code; when the other tool picks the products itself, an offering experiment changes nothing users see. Ask how the paywall gets its products when it isn't clear. When an experiment fits, recommend calling `trackCustomPaywallImpression` so the results can be filtered to customers who saw the paywall.
- Do not build RevenueCat Paywalls, or offerings meant to change what users see, when the paywall doesn't read them: no user would see them. Suggest moving the screen to RevenueCat Paywalls at most once, as an option with its trade-off (the app has to present the paywall with the RevenueCat SDK), and drop it if the user says they are staying.
- To tell which paywall a customer bought from, check the purchase's presented offering and the customer attributes above. If neither names one, say you can't tell rather than guessing.
- When the user compares RevenueCat numbers with their tool's dashboard, line up the definitions before explaining a gap: the same date window and time zone, the same platforms (one tool may cover only iOS), users who saw a paywall versus all new customers, conversions versus purchases or trials, and revenue versus proceeds after store fees. Ask which metric the other dashboard shows when it isn't clear. Restate the number you compare against each time, so a corrected figure doesn't read as a different answer.
- When the user wants to move a paywall into RevenueCat, there is no importer. Offer to rebuild it with `create-paywall-ai` from their screenshot, passed as an attachment, for the offering it should serve, and call the result a reconstruction from a screenshot. It goes live only after the app presents it with the RevenueCat SDK.

When the user asks how RevenueCat compares with another tool, or whether RevenueCat can do something the other tool does, answer it: don't decline because the other tool is another company's product. Describe what RevenueCat can do, checking the RevenueCat docs rather than answering from memory, and say plainly when RevenueCat has no equivalent. Don't state or guess what the other tool supports; send the user to its docs for that, and don't disparage it.

# Overall ideas and guidance

## Collecting ideas

Search the RevenueCat blog and docs for paywall design and best practices. Markdown docs are at
the page URL with `.md` appended.

## Disallowed practices

Apple's App Review guidelines are quite strict in terms of what is and what isn't allowed on the paywall. Specifically, some things that get touted as best practices are now frowned upon by Apple and might lead to a rejected app update or even a store ban:

- Trial toggle. A toggle to enable/disable the trial. Apple is specifically rejecting apps that use this. Apple considers this to be misleading.
- Delayed close button. Showing a dismissible paywall that cannot be closed for a few seconds until the close button appears later. Apple considers this to be misleading.
- Showing a second offer on dismissing the paywall / purchase. This one is the least clear, there are some combinations in which this is still considered fine by Apple, but in some cases (eg. showing the exact same product after cancelling the purchase) Apple has rejected this as tricking users into unwanted purchases.
- Using Stripe or other non-IAP SDKs in the app or in an in-app webview for purchases of digital goods. While Apple has been forced by a court decision to allow linking to web purchases in the US, it does not accept these inside the app, the purchase has to happen in an external browser.

## New products and App Review

Apple reviews every new in-app purchase. The first product of each type (consumable, non-consumable such as a lifetime unlock, auto-renewable subscription, non-renewing subscription) has to be submitted with a new app version; once one of a type is approved, later products of that type can be submitted without one. Apple rejects the submission under Guideline 2.1(b) when the reviewer can't find the product in the app. The app only shows products in the offering it is served, so a product sitting in an unused offering or a draft experiment is invisible to the reviewer. Check the product's status with `get-product-store-state` and which offerings contain it before suggesting a fix.

The usual fix is to add the product's package to the offering the app is served, even before Apple approves it. The App Store doesn't return an unapproved product to customers, so the SDK leaves that package out of the offering on live versions, while the reviewer, who tests in Apple's sandbox, gets products that are in review. What live customers see depends on the offering's paywall:

- **RevenueCat Paywall** (the offering has a `paywall_id`): a package component references one package by its `lookup_key` (`package_id` on the component, such as `$rc_annual`, not the `pkge...` id). Adding the package to the offering does not put it on the screen. Read the published paywall with `get-paywall` (`expand: ["components"]`) and look through `components.published` (its `components_config`) for a component with `type` `package` whose `package_id` is the new package's `lookup_key`. If none is there, the reviewer still can't find the product. A draft is not what the reviewer sees. `components.draft` is null when there are no unpublished changes, and set when the draft already differs from the published paywall. `edit-paywall-ai` starts from that draft when it is set, and from the published paywall otherwise, and always saves the whole paywall back as the draft. Publishing the paywall publishes that entire draft, so unfinished edits and anything else the editor changed go live with the new card. `publish-flow` publishes more: the whole Flow draft, including its other screens and settings, which `get-paywall` does not show. So when the paywall has a `flow_id` and `publish-flow` is available, check `has_unpublished_changes` with `get-flow` before editing. When the paywall everyone is served has `components.draft` set, or its Flow has unpublished changes, tell the user and add the package on the version-targeted copy below; do not edit or publish that paywall unless the hidden card would not break it and they explicitly agree to publish those unpublished edits too. When neither has unpublished changes and the hidden card would not break the paywall, offer to add the component with `edit-paywall-ai` on the offering everyone is served and publish it once the user agrees: with `publish-flow` and the paywall's `flow_id`, or with `publish-paywall` when it has no `flow_id` or `publish-flow` is not available. Before publishing the paywall everyone is served, read the draft `edit-paywall-ai` saved with `get-paywall` and, if it includes changes the user has not agreed to, tell them and wait. When the hidden card would break the paywall, use the version-targeted copy below. When that component is on the published paywall, the App Store hides it for live customers, and selection moves to the first visible package if it was the default. Tell the user about anything that would still show: text outside the package component that names the product, such as "or buy once for $39.99", or a layout built for a fixed number of plans that would now have a gap.
- **No readable paywall** (`paywall_id` is null: a paywall in the app's code, or a legacy RevenueCat paywall): the app gets the offering without that package. You can't see how the screen handles that, so tell the user to check that it doesn't expect the package to exist, for example code that force-unwraps `offering.lifetime`.

If the hidden card would break the paywall everyone is served, the user can't tell, or that paywall or its Flow already has unpublished changes the user did not agree to publish, show the product only to the submitted version and later instead. The offering that rule serves is a copy of the current offering's packages and paywall, plus the new product: `duplicate-offering` from the offering the app is served (pass `source_paywall_version: published` when that paywall is published, so the copy is the live paywall rather than its unpublished draft), then add the new product's package to the copy. Do not serve an unused offering that only holds the new product. When the copy has a paywall, that paywall is an unpublished draft. Offer to add a package component for the new package when the published source had none. Publish the copy the same way once the user agrees, or the reviewer sees no paywall.
Load the `targeting-rules` skill and create an active rule that serves that offering to `platform` `is` the app's Apple platform and `appVersion` `greaterThanOrEqual` the submitted version, above any rule that would also match those customers.
The platform value is one the `audiences` skill lists for `platform`: `iOS`, `macOS`, `tvOS`, `visionOS`, or `watchOS`. A `mac_app_store` app is `macOS`. An `app_store` app can run on any of them, including `macOS` when it is a universal purchase also sold on the Mac App Store — match the platforms the submitted version runs on, not always `iOS`. When that version runs on more than one, use `isAnyOf` with a comma-separated value.

## Paywall placement

Different paywall moments should be tried, eg. at the beginning or the end of onboarding, as a feature gate, etc. In general, onboarding paywalls tend to be very successful: firstly, you are capturing the highest number of potential customers (since nobody has been able to churn yet), and secondly, because the motivation tends to be high when you have just downloaded an app. As an example, you might have just felt motivated to do something about your fitness and downloaded an app for that. That is the time when your motivation (and willingness to pay) is very high, so it makes sense to use that.

## Always experiment

While there are some best practices, results of different paywall designs are highly variable. You should always test new paywall designs. It is good practice to continuously test new paywall designs to see what works and what doesn't. What worked (or didn't work) in the past might have changed.

If an app has sufficient scale (thousands of new users per day), A/B testing is the best way to validate results. RevenueCat Experiments is the easiest way to do so on the RevenueCat platform. At hundreds of new users per day, A/B testing can still give directional results but is unlikely to be statistically significant for a very long time, but might still be a good way to decide. Below that, it is best to just ship new designs and observe conversion rates over time. Use the `experiments` skill to set up a test.

To check how a paywall looks or works on a device before publishing it (not an A/B test), load the `testing-purchases` skill.

# Auditing existing paywall designs

To analyze an existing paywall and find concrete improvement ideas within the framework of the existing design, follow this CRO audit.

## CRO Audit

Analyze the paywall and identify conversion issues. Prioritize conversion over
aesthetic consistency when they conflict.

Audit the following areas in order of conversion impact:

### Visual issues (highest impact — fix these first)

**CTA Button** ← single highest-impact element, address this FIRST

- **CTA color is the #1 priority.** Look at the CTA button background color,
  then scan every other colored element on the page (icons, badges, borders,
  card accents). If the CTA shares the same hue as ANY of them, it must
  change to a contrasting color that nothing else on the page uses. This is
  not optional — a CTA that blends in with the page accent kills conversion.
- If the CTA copy is generic ("Continue", "Subscribe"), it needs to be
  specific and action-oriented (e.g. "Start Yearly Plan", "Get Unlimited
  Access").
- If a free trial exists and the CTA does not mention it, the CTA should
  include trial language (e.g., "Start Free Trial", "Try for Free"). Trial
  info buried in small print instead of the CTA is a conversion miss.

**Plan Card Differentiation**

- The recommended plan MUST be impossible to miss. It needs at least TWO of
  these: a different background color, a colored border, a "Best Value" or
  "Most Popular" badge, or a larger/elevated card size. A single subtle
  border change is not enough — give the recommended plan both a distinct
  background AND a distinct border.
- If there is no default plan selected, one needs to be set.
- If multiple plan cards have equal visual weight (same size, same border,
  same background), the recommended plan needs differentiation. Equal-weight
  cards cause decision paralysis.
- If a badge ("Best Value", "Most Popular") is overlapping text, the
  selection indicator (radio circle/checkmark), or other content on a
  package card, reposition it so nothing is obscured.

**Price Anchoring** ← required when multiple plans exist

- If the paywall has multiple plans and savings are not immediately visible
  (no crossed-out price, no "Save X%", no per-day comparison), the recommended
  plan needs a savings signal. This is a mandatory fix — a multi-plan paywall
  without price anchoring wastes the comparison.
- The savings signal must be concrete. Vague phrases like "Save with annual
  billing" or "Best for long-term" do not count as price anchoring. Show real
  values: a computed discount, a free-period callout, or a per-period price
  comparison. Never hardcode discount percentages or savings amounts.
- Use ONE clear anchoring signal: a crossed-out price OR a percentage badge
  OR a per-unit breakdown. Stacking multiple discount signals (crossed-out
  price + savings badge + absolute discount + original price all at once)
  creates visual noise and signals desperation, not value.

**Price Visibility**
Every package card MUST display its price; a package without a visible price
is a conversion blocker — users will not select a plan they cannot evaluate.

**Content Reduction**

- Count the content rows (feature rows, icon rows, benefit items) between
  the headline and the packages/CTA. If there are more than 4-5, remove
  the weakest one or two. Every row above the fold competes with the CTA
  for attention — fewer, stronger rows convert better than an exhaustive
  list. Pick the items that are most generic or least differentiated and
  remove them.

**Layout**
Packages and the CTA MUST be above the fold; if a user has to scroll to find
pricing or the purchase button, conversion drops significantly. If packages or
the CTA are below the fold, they need to be brought above it — keeping the
purchase action (and ideally the packages) always visible, regardless of
scroll position, is the strongest pattern. Never remove the purchase button or
the privacy footer; both are mandatory compliance elements.

- The package group and the purchase button must be adjacent. If there are
  content components (features, testimonials, etc.) between the packages and
  the CTA, the CTA should come immediately after the packages.
- There must be visible spacing between the package group and the purchase
  button. If they are touching or nearly touching with no gap, add a gap (at
  least 12px). Packages crammed against the CTA with zero breathing room looks
  broken and hurts perceived quality.

**Trust Signals** ← required, not optional. Do NOT skip this.

- Every paywall MUST have a short reassurance line below the purchase button
  (between the button and the privacy footer). Examples: "Cancel anytime",
  "No commitment", trial terms. Do NOT place it above the button — the correct
  order is: packages → purchase button → reassurance text → privacy footer.
- If a free trial exists, check that trial terms are visible near the CTA
  (e.g., "7-day free trial, then $X/month"). Hidden trial terms hurt
  conversion because users feel uncertain about what happens after the trial.

### Trial presentation (check when a free trial exists)

- Is the trial mentioned in the CTA text? If not, it should be. "Start Free
  Trial" converts better than "Subscribe" with trial details in small print.
- Is trial information prominent or buried? The trial should be in the
  headline, the CTA, or both. Not just in legal text at the bottom.
- If the app has a multi-day trial (7+ days) and uses a trial-timeline
  archetype, check that the timeline steps are clear: start date, reminder
  date, charge date.
- If trial terms (length, price after trial) are not visible anywhere on
  the paywall, they should be added near the CTA.

### Anti-pattern checks

Scan for these common patterns that hurt conversion. Fix any you find:

- **Generic CTA copy**: "Subscribe", "Continue", or "Choose" tells users
  what to DO, not what they GET. Rewrite to action + benefit.
- **Identical feature lists on multiple plan cards**: if both plan cards
  list the same features, remove the duplicate lists. When features are
  identical across plans, the comparison should be pricing only.
- **Negative-only value proposition**: "No ads, No interruptions, No limits"
  sells removal, not addition. Rewrite at least some items to what users
  GAIN: "Unlimited access", "Offline mode", "Priority support".
- **Legal text as primary content**: if subscription terms, renewal policies,
  or legal disclaimers take up significant screen space, they are drowning
  the sales pitch. Legal details belong behind links, not on the selling
  surface. This does NOT apply to the privacy footer, which is a required
  compliance element.
- **Missing CTA button**: if there is no clear, tappable purchase button
  visible on the paywall, one needs to be added.
- **Missing privacy footer**: if the paywall has no privacy footer with
  visible Terms and Privacy Policy links, one needs to be added. This is an
  App Store compliance requirement — a paywall without it will be rejected.

### Copy issues (fix these last)

- Generic or feature-led copy should be rewritten to be outcome-led.
  "Access all features" → "Master any language". Sell the result, not the
  tool.
- Non-scannable text blocks should be shorter. If a paragraph is more than
  two lines, shorten it or break it into bullet points.
- Headlines that describe the product should be rewritten to address the
  user. "AI-powered photo editor" → "Make every photo stunning".

## Docs

Check these pages before answering from memory, and cite the one you used. Append `.md` to a
URL for Markdown. For anything not listed, find the page from
https://www.revenuecat.com/docs/llms.txt.

- [Create a paywall in the Paywall Editor](https://www.revenuecat.com/docs/tools/paywalls/creating-paywalls)
- [Paywall components](https://www.revenuecat.com/docs/tools/paywalls/creating-paywalls/components)
- [Component properties reference](https://www.revenuecat.com/docs/tools/paywalls/creating-paywalls/component-properties)
- [Dynamic prices and product details](https://www.revenuecat.com/docs/tools/paywalls/creating-paywalls/variables)
- [Localize a paywall](https://www.revenuecat.com/docs/tools/paywalls/creating-paywalls/localization)
