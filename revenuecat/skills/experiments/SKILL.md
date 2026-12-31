---
name: experiments
description: Use when the user asks to create, prepare, or set up a RevenueCat experiment (A/B test), to prepare its variant offerings or paywalls, or to start, pause, resume, or stop an experiment via the RevenueCat MCP experiment tools, to read or change which customers an experiment targets, or to check whether an experiment's placements reach the app
---

# Setting up and managing experiments

A RevenueCat experiment compares two to four variants, each serving one offering: the control against the treatments. Enrolled customers are served their variant's offering instead of the project's current offering. Setting up an experiment means preparing one offering per variant, then creating the experiment as a draft, with the control's offering as `offering_a_id` and the treatments' offerings as `offering_b_id`–`offering_d_id`.

Refer to the MCP tool schemas for the exact parameters of each tool; the `create-experiment` schema also lists the available experiment types with their recommended primary and secondary metrics.

## Preparing the variants

Keep the variants identical except for the one aspect under test, otherwise results cannot be attributed to the change. For example, when measuring the impact of a lower subscription price, both variants should share the same paywall design and packages, differing only in the price of the products.

**Control.** When the control variant is "what production does today", pass the current offering (`is_current` in `list-offerings`) directly as `offering_a_id` — do not duplicate it. Duplicate only when control itself needs changes relative to production.

**Treatments.** First check with `list-offerings` whether an offering already exists that matches what the treatment should serve, and reuse it instead of duplicating. Otherwise, start each treatment from a duplicate of the offering closest to it (usually the control offering). `duplicate-offering` copies the packages (attaching the same existing products) and, if the source offering has a paywall, also copies it as a new unpublished draft; it returns the new offering, including its new `paywall_id`. Pass `source_paywall_version: published` so the treatment copies the paywall customers see in production rather than unfinished draft edits; this fails when the source paywall was never published, so use the default (`draft`) only then. Then apply the one change under test:

- Paywall change (copy, layout, CTA, pricing display, ...): this requires the app to use RevenueCat Paywalls — a paywall is an optional property of an offering. If the control offering has none (`paywall_id` is `null`), its paywall is either rendered by the app's own code or a legacy RevenueCat paywall, and neither can be edited here. Ask the user which: an app-rendered paywall has to be changed in the app, and for a legacy paywall you can offer to build a brand-new paywall for the treatment (below), noting that the test then compares the whole new paywall against the old one. Otherwise, load `paywall-design` and edit the duplicated paywall with `edit-paywall-ai`, or, when `duplicate-offering` copied a whole Flow, edit that Flow with `edit-flow-ai`. Request only the minimum changes required to measure the desired effect, and verify the result by looking at the resulting paywall.
- Price, trial, or introductory-offer change: these live on store products, so the treatment offering needs different products. Check with `list-products` whether suitable products already exist; create only the missing ones and their store counterparts (see the `product-store-state` skill). Then swap them into the duplicated offering's packages: detach the copied products with `detach-products-from-package`, then attach the new ones with `attach-products-to-package`.
- Brand-new paywall: duplicate the offering with `include_paywall: false`, then load `paywall-design` and call `create-flow-ai` with `type: general` and the new offering's `offering_id`. The Flow takes the offering when it is published, and only if no other paywall or Flow holds it, so use that unused duplicate. Only when `create-flow-ai` isn't available, call `create-paywall-ai` with that `offering_id` instead, so the generated draft is attached to it directly. A paywall and an offering pair 1:1 — `attach-offering-to-paywall` fails if either side is already paired; undo a wrong pairing with `detach-offering-from-paywall` (unpublish the paywall first if it is published).

**Publish treatment paywalls.** A duplicated or newly created paywall or Flow is an unpublished draft, and a variant only serves the published version. Before the experiment starts, publish each new treatment: with `publish-flow` for a Flow (one you created, or a whole Flow that `duplicate-offering` copied) or a paywall that has a `flow_id`, and with `publish-paywall` only when the paywall has no `flow_id` or `publish-flow` is not available. Never publish only one screen of a Flow with `publish-paywall`. This is the exception to the rule against proactive publishing, and it is safe: the treatment offering is not the current offering, so no customer sees it until the experiment starts enrolling.

## Creating the experiment

Create a draft with `create-experiment`: display name, `enrollment_percentage`, the variant offering IDs, `experiment_type`, a `primary_metric` (plus `secondary_metrics`) matching the hypothesis, `enrollment_mode` (`only_new` unless the user explicitly wants to include existing customers), and any targeting and notes. Creating never starts the experiment. Adjust a draft with `update-experiment`.

When an experiment has `audience_rules`, it uses custom rules, not a saved Audience. Describe the rules, and do not mention `audience_id`: it is an internal ID that `get-audience` does not find. To copy such an experiment, first create a saved Audience with the same rules (see the `audiences` skill), then send its ID to `create-experiment`. To change the rules of a draft, create a saved Audience with all the rules that must apply, the old ones included, and send its ID to `update-experiment`. It replaces the custom rules, so a condition that you leave out is lost.

Before starting, verify each variant: treatment paywalls are published, packages contain the intended products, and any new products are available on the stores.

## Placements

An experiment can serve a different offering per placement (each variant's `placements` in `get-experiment`), plus an "all other cases" offering for every other placement and for plain current-offering calls. A placement matches only when its identifier is exactly the string the app passes to `currentOffering(forPlacement:)` / `getCurrentOfferingForPlacement` (case-sensitive). A placement that never matches is silent: the app gets the variant's "all other cases" offering instead, so an onboarding paywall can still appear and hide the mismatch.

When you add or change a placement value, give it an offering. Use `null` only when the user asks for no paywall there.

Whenever you read an experiment or targeting rule, check each placement identifier. A placement ID is an opaque string. One that looks like a code reference — a dotted path, an enum or constant name such as `RevenueCatConfig.PaywallPlacement.onboarding` — is a likely mistake (the variable name where the app's literal belongs), and it can also be the exact string the app passes. Flag it in your first answer as a likely mistake to verify. Do not state that the dashboard ID is the Swift name, and do not tell the user to change it, until you have compared it with the literal the app sends. Ask for that literal (for example `static let onboarding = "onboarding"`), or read it from code the user has already shared. Do not guess what the app sends.

When you have the literal, compare it to the dashboard identifier before answering. If they differ, the dashboard ID needs to change to the literal the app sends: say so, and do not apologise for or retract that diagnosis because the user's wording sounds like a correction. If they are the same, the dashboard identifier is correct. Retract only a claim the comparison actually contradicts.

## Lifecycle

- `start-experiment` begins enrolling real customers — only run it with the user's explicit confirmation.
- `pause-experiment` stops enrollment but keeps serving enrolled customers their variant and keeps collecting data.
- `resume-experiment` continues enrollment.
- `stop-experiment` is terminal: enrolled customers fall back to the default offering and the experiment can never be restarted.

If an experiment's `new_iteration` is `available` in `get-experiment`, its variants or audience can change with `start-experiment-iteration`. It ends the current iteration, and the new iteration's results start from zero, so the user should expect less data at first. Only run it with the user's explicit confirmation. In the confirmation, list the variants that stay, the variants that are added or removed, the audience result ("stays the same", the name of the new Audience, the updated filters of the same Audience, or "all customers"), and the new enrollment percentage when it changes.

- Send the `id` of the current iteration (the one with `iteration.is_current: true`) as `expected_current_iteration_id`. If another iteration started after you read the experiment, the call returns a conflict and starts nothing.
- After a conflict, call `get-experiment` again, show the user the new setup, and ask them to confirm again.
- To check the result, call `get-experiment` only after `start-experiment-iteration` returns. Do not call both at the same time: the read can run before the start call, for example while the start call waits for the user's approval, and then it shows the old setup.
- Leave `variants` out to keep them. To change them, send the full list. Variant `a`, the control, stays in every iteration, and an iteration has two to four variants. A variant that stays sends only its `key`. A new variant needs an offering and a key from `next_variant_keys` in `get-experiment`: one new variant uses the first key, two use the first two. When the experiment uses placements, a new variant also needs a value for each of them: an offering, or `null` only when the user asks for no paywall there. Before the call, prepare and verify the offerings of a new variant as for a new experiment.
- Leave `audience_id` out to keep the audience rules. Send the ID of a saved Audience to use its current filters: another Audience, or the same one after its filters changed. Custom rules are not possible: for new rules, find or create a saved Audience first (see the `audiences` skill), then send its ID. `null` means all customers. When `get-experiment` shows `audience_id` as `null` with a `pinned_audience` and no `audience_rules`, the saved Audience was deleted: do not send that `null` back.
- Check `pinned_audience.rules_changed` before every `start-experiment-iteration` call, even if the user is not changing the audience. When it is `true`, the saved Audience has other filters now than the ones the experiment uses. Unless the user already chose the audience or its filters, tell them, and ask which filters the new iteration uses: the filters from the date in `pinned_audience.pinned_at` (leave `audience_id` out), or the latest filters (send the same `audience_id`).
- A change of only `enrollment_percentage` starts no iteration: use `update-experiment` for that. To change it together with the variants or the audience, send `enrollment_percentage` in the same call.

When `new_iteration` is not `available`, do not call `start-experiment-iteration`. Tell the user why:

- `not_supported`: this experiment cannot change its variants or audience. Offer to stop it and create a new experiment with the new setup.
- `not_running`: a draft changes with `update-experiment`. The variants and audience of a stopped experiment cannot change: offer to create a new experiment.

When a new iteration removes a variant, its letter is never used again, so variant keys can skip letters, for example `a`, `b`, `c` and `e`. Do not report a gap as a problem or as an item to check.

To interpret results once the experiment is running, use the `experiment-analysis` skill.

## Docs

Check these pages before answering from memory, and cite the one you used. Append `.md` to a
URL for Markdown. For anything not listed, find the page from
https://www.revenuecat.com/docs/llms.txt.

- [RevenueCat Experiments](https://www.revenuecat.com/docs/tools/experiments-v1)
- [Configure an experiment](https://www.revenuecat.com/docs/tools/experiments-v1/configuring-experiments-v1)
- [Create Offerings to test](https://www.revenuecat.com/docs/tools/experiments-v1/creating-offerings-to-test)
