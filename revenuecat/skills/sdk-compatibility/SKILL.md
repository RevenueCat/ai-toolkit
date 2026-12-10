---
name: sdk-compatibility
description: >
  Use to check whether an SDK version supports a RevenueCat feature, whether the user needs to
  upgrade SDKs, why an SDK-gated feature is not working, what a recent SDK update changed, how much
  of a project's recent subscribers are on SDK versions that lack a feature, or about the SDK
  compatibility table.
---

# RevenueCat SDK compatibility and adoption of new SDK versions

Use the RevenueCat MCP server for the tool calls here.

## SDK compatibility for a feature

To know the SDK requirements of some feature, call `list-sdk-feature-gates`. This tells you, for
each feature, its minimum version required in each of RevenueCat SDKs (e.g. iOS, Android, React
Native, etc.) Find the relevant features in the output.

### Answering rules

- Never discuss SDK compatibility without first checking the feature gates.
- If the relevant feature gate cannot be identified, say that clearly and explain what gates looked
  close instead of guessing. Consult the linked docs to disambiguate.
- When more than one gate could apply, prefer the most specific gate. For example:
  - Existing-customer experiment enrollment: `experiment-existing-customer-enrollment`
  - Experiment exposure status/reporting: `experiment-exposure-tracking`
  - New-customer experiment enrollment: `experiment-new-customer-enrollment`
  - Paywall promotional offers when the app completes purchases itself
    (`purchasesAreCompletedBy: myApp`): `paywall-promotional-offers-app-purchases`, not
    `paywall-promotional-offers`
- If multiple gates jointly matter for the user's question, evaluate each one and name them in the
  answer.

## SDK version usage

Use `list-sdk-versions` to know the actual SDK adoption in the project. It can help assess upgrade
impact or rollout risk.
If you have access to the app's source code, you can check the installed SDK version there. That
version isn't the whole story, though: customers on older app versions still run older SDK
versions. `list-sdk-versions` shows what live customers actually run.

Each row describes subscribers seen in the last 30 days and includes:

- `sdk_type`: the RevenueCat SDK family.
- `sdk_version`: the underlying native SDK version for native rows, or the native SDK bundled under
  a wrapper in `platform_flavor` rows.
- `sortable_sdk_version`: a normalized string useful for ordering `sdk_version`.
- `platform`: native platform, such as `ios` or `android`, when grouped by platform or platform
  flavor.
- `platform_flavor` and `platform_flavor_version`: wrapper SDK family/version, such as
  `react-native` `10.0.1`, when grouped by platform flavor.
- `subscribers_last_30days` and `pct_of_subscribers`: project usage counts and shares.

Choose the grouping based on the needs:

- Use `sdk_type` for a high-level inventory by RevenueCat SDK family.
- Use `platform` when you need to know native iOS vs Android adoption.
- Use `platform_flavor` for wrapper SDKs such as React Native, Flutter, Capacitor, Unity, and KMP,
  especially when both wrapper version and bundled native versions matter.

When computing upgrade impact, filter to rows for the relevant SDK family, compare observed versions
to the feature gate's `min_version`, then sum `subscribers_last_30days` and `pct_of_subscribers` for
rows below the requirement. Make clear that this is recent observed subscriber coverage, not an
all-time install-base count.

`list-sdk-versions` is rebuilt once a day at 06:00 UTC and counts each subscriber by the SDK of
their last app open in the last 30 days. A release from the last day or two shows little or no
adoption there, even at 100% rollout. To know which version specific customers are on now, such as
an experiment's enrolled customers, call `preview-audience` with an `appVersion` or `sdkVersion`
condition (see the `audiences` skill). `get-customer` returns `last_seen_app_version` but not the
SDK version.

## Recent SDK releases

When the project has an SDK version newer than the one most subscribers are on, or the user says
they recently updated the SDK, read that version's release notes before concluding anything about
SDK behavior.
They are on GitHub at `https://github.com/RevenueCat/<repo>/releases/tag/<version>`, with the repo
for the SDK family (e.g. `purchases-ios`, `purchases-android`).
Feature gates lag behind SDK fixes, so a release note can explain a symptom the gates don't.

If a fix or new API matches the problem, name the version and say whether the app also needs a code
change to get it. Customers still on older app builds keep the old behavior until they update.

## Analyzing the outputs

When processing outputs, it can help to:

- Use `jq` for quick filtering, such as finding matching gate keys or slicing SDK distribution
  rows.
- Use a code execution tool for comparisons, grouping, or subscriber/share calculations.

## Docs

Check these pages before answering from memory, and cite the one you used. Append `.md` to a
URL for Markdown. For anything not listed, find the page from
https://www.revenuecat.com/docs/llms.txt.

- [SDK reference by platform](https://www.revenuecat.com/docs/platform-resources/sdk-reference): API reference and release notes
