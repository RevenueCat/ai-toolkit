---
name: troubleshooting
description: Diagnose and resolve RevenueCat integration issues — inspects dashboard configuration through the RevenueCat MCP, walks the SDK debug logs, and covers code-side gotchas. Use when the user says offerings are empty, products not loading, entitlement not active after purchase, paywall won't load, transactions not appearing, customer info shows no entitlements, sandbox purchase not working, an SDK-gated RevenueCat feature not working, or RevenueCat is broken on iOS, Android, Kotlin Multiplatform, Flutter, or React Native. Also use when asked to check or validate the store / product setup, or when a request to the RevenueCat REST API returns an error, an HTML error page, or an unexpected empty result.
---

# troubleshooting: diagnose RevenueCat integration problems

Use this skill when the user reports a RevenueCat behavior that does not match expectations: empty offerings, missing products, an entitlement that does not unlock after a successful purchase, a paywall that fails to render, or sandbox transactions that never reach the dashboard.

This skill combines two angles:

1. **Code-side diagnosis** — turn on debug logging, walk a universal checklist, drop into platform specifics.
2. **Dashboard inspection** — use the RevenueCat MCP server or the `rc` CLI (see the `cli` skill) to read the project, apps, products, entitlements, offerings, and webhooks, and offer fixes.

Work them in order. Most reports resolve before you reach the platform specifics.

## 1. Detect the platform

Inspect the working directory and pick the **first** match, from top to bottom:

1. **React Native**: `package.json` has a `react-native-purchases` entry, or `react-native` as a dependency → read `platforms/react-native.md`. If `expo` is also a dependency, note it as an Expo project.
2. **Flutter**: `pubspec.yaml` exists at the project root → read `platforms/flutter.md`.
3. **Kotlin Multiplatform**: `build.gradle.kts` contains a `kotlin { … }` multiplatform source sets block, or depends on `com.revenuecat.purchases:purchases-kmp*` → read `platforms/kmp.md`.
4. **Android (native)**: `build.gradle(.kts)` applies `com.android.application` (and is not KMP) → read `platforms/android.md`.
5. **iOS (native)**: `Package.swift`, `*.xcodeproj`, `*.xcworkspace`, or `Podfile` at the project root → read `platforms/ios.md`.

If several match (e.g. an `ios/` folder inside a Flutter project), pick the **outermost** project, the one that owns the build. If still ambiguous, ask the user which platform the bug reproduces on.

## 2. Universal code-side checklist

Walk these nine items in order. Most reports are resolved by steps 1 through 5.

1. **Turn on debug logging and reproduce.** The SDK narrates what it is doing. Roughly 80% of reports are diagnosable from the log output alone. Each platform file shows how to set `logLevel` to debug.
2. **Verify the API key platform matches the app.** iOS apps must use an `appl_…` public SDK key. Android apps must use `goog_…` (or `amzn_…` for Amazon). A mismatched key produces an authentication error on the first network call. On iOS this surfaces as an `INVALID_CREDENTIALS` error code. On Android it surfaces as `PurchasesErrorCode.InvalidCredentialsError`. Use the `list-app-public-api-keys` RevenueCat MCP tool to list the API keys for the project.
3. **Verify the bundle ID / package name matches the one set up in the RevenueCat project.**
   List the apps using the `list-apps` RevenueCat MCP tool. The `bundle_id` (iOS / App Store) or `package_name` (Android / Play Store / Amazon Appstore) registered there must match the built app exactly, including capitalization. A mismatch causes offerings to come back empty because the app is not recognized.
4. **Verify offerings in the RevenueCat project.** List the project's offerings using the `list-offerings` RevenueCat MCP tool, passing `limit: 100` and `expand=items.package.product`. The default page of 20 can omit the current offering, and a partial page looks the same as a project with no current offering. The offering marked with `is_current: true` must have at least one package attached, and each package must reference a store product. The SDK drops an offering whose packages resolve to no store products, or that has no packages: it is missing from `offerings.all` and `current` is null if it was the current one (purchases-ios also logs a warning). If no offering has any products, `getOfferings` fails with a configuration error.
5. **Verify store products are live.** On App Store Connect, products need complete metadata (at minimum reference name, product ID, localized name, and price, plus the subscription group localization for subscriptions); new products show "Prepare for Submission" whether or not metadata is missing, so check the fields rather than the status. On Google Play Console, products must be "Active". A product the store considers incomplete or inactive will not be returned, even in sandbox. If the SDK logs show offerings arriving from RevenueCat but products failing to resolve, this is almost always the cause. Use the `get-product-store-state` RevenueCat MCP tool to understand the state of product in App Store Connect or Google Play Console (field `store_status`). To fix or change the store state (not just read it), follow the `product-store-state` skill.
6. **Verify the testing account.** iOS: the device must be signed into a Sandbox Apple ID under Settings → Developer → Sandbox Apple Account on iOS 18 and later, or Settings → App Store → Sandbox Account on iOS 17 and earlier (it appears after the first sandbox purchase prompt). Android: the tester's Gmail must be added to Google Play Console → Settings → License testing, and the tester must have opted in to a testing track (Internal Testing works) through its opt-in link. The app can then come from Play or be a sideloaded build with the same package name.
7. **Verify the network.** Corporate VPNs, captive portals, and some DNS filters silently block the RevenueCat API or the store APIs. Try a different network before digging deeper.
8. **Verify the appUserID.** If `logIn(appUserID)` was called with an ID that does not match what the user expects, entitlements appear missing because they are attached to a different RC user. Print `Purchases.shared.appUserID` (iOS) / `Purchases.sharedInstance.appUserID` (Android) and confirm it matches.
9. **Reset and retry.** Uninstall the app, re-sign into the sandbox / tester account, reinstall from the correct channel, relaunch.

## 3. Dashboard inspection via the RevenueCat MCP or the `rc` CLI

Use this when steps 3, 4, or 5 above point at dashboard configuration, when the user has no working app yet, or when you need to confirm a fix landed.

**Important:** The API key may have access to multiple projects. Always call `list-projects` first. If multiple projects are returned, ask the user which to inspect.

### Phase A: gather context

1. **Symptom** — "What specifically isn't working? What error messages are you seeing? Which platform (iOS, Android, Web)?"
2. **User state** — "Is this happening for new purchases or existing subscribers? Sandbox or production?"

### Phase B: systematic diagnosis

Work through this checklist via RevenueCat MCP tools or their `rc` CLI equivalents (see the `cli` skill). Each `list-*` tool maps to `rc <noun> list` (e.g. `list-offerings` → `rc offerings list`, `list-apps` → `rc apps list`), `list-app-public-api-keys` → `rc apps keys <app-id>`, and `get-product-store-state` → `rc products show <product-id> --store-state`.

### Check 1: Project overview

```
list-apps (with selected project_id)
```

- Verify project exists and apps are present.

### Check 2: Offerings

```
list-offerings (with `limit: 100`) / get-offering to get information about the offering(s)
list-packages (for the offering with `is_current: true`)
```

Note: pass `limit: 100` to `list-offerings`. The default page of 20 often excludes the current
offering, and a partial page looks identical to a project that has no current offering.

- [ ] At least one offering exists with `is_current: true` (if the request is about the current
      offering)
- [ ] Packages contain products for the relevant platform.
- [ ] Package identifiers use standard conventions (`$rc_monthly`, etc.).

### Check 3: Products

```
list-products / get-product to get information about the product
get-product-store-state
```

- [ ] Products exist for each store item.
- [ ] Store identifiers match App Store Connect / Play Console exactly.
- [ ] Product types are correct (subscription vs one-time).
- [ ] Play Store: subscriptions use `product_id:base_plan_id` format; non-subscriptions (one-time
      products) use `product_id` only.
- [ ] Products are live on the respective store: Store State: `store_status.status` = `ok`.

Note: a `null` product `duration` from `get-product` / `list-products` is expected until the first
purchase and fills in on its own. It is not a sync issue: devices fetch product details from the
store, so paywalls show the correct price and period. Don't open a support ticket for it, and don't
tell the user to set the duration in the dashboard; it can't be edited there. Rely on `get-product-store-state` for the product's actual setup in the store.

### Check 4: Entitlements (if issue is about granting access)

```
list-entitlements
get-products-from-entitlement (for each entitlement)
```

- [ ] Entitlements exist for each access level.
- [ ] Products are attached to entitlements.
- [ ] No orphaned products (products not granting any entitlement).

### Check 5: Webhooks (if server-side issues suspected)

```
list-webhook-integrations
```

- [ ] Webhook URL is correct and accessible.
- [ ] Environment matches (production vs sandbox).

### Check 6: SDK compatibility (if SDK-gated behavior is suspected)

Load the `sdk-compatibility` skill before making SDK-version claims. Use this for RevenueCat
features that depend on minimum SDK versions, such as paywall components, experiment enrollment,
exposure tracking, Customer Center behavior, In-App Currencies, and offering features.

- [ ] The relevant SDK feature gate has been checked with `list-sdk-feature-gates`.
- [ ] Any project-specific SDK adoption claim has been checked with `list-sdk-versions`.
- [ ] The final answer separates required SDK versions from observed project SDK versions.

### Check 7: REST API request errors (if the user's own API call fails)

Diagnose from the evidence the user pasted, not from a plausible mechanism. If the evidence does
not identify the cause, say so and ask for what's missing: the exact URL, method, status code,
headers (with the key redacted), request body, and response body.

- [ ] **Which project?** The `project_id` in the user's URL may not be the project you are
      inspecting. Check it with `list-projects` before reasoning about that project's data, and run
      any RevenueCat tool lookups against the project in the URL.
- [ ] **v1 or v2?** Check the path. `/v1/` and `/v2/` are separate APIs with different keys and
      error formats, and v1 keys do not work with v2. The error types below are v2's; do not apply
      them to a v1 response.
- [ ] **JSON error or HTML page?** v2 errors are JSON with a `type`, a `message` and `retryable`,
      usually with a `doc_url`. A v1 error is also JSON, in v1's own format. An HTML page ("The
      request could not be satisfied", "Generated by cloudfront") means the request was rejected
      before reaching the API. One documented CloudFront cause: a `GET` request that includes a
      body returns 403 — ask whether the client (e.g. Postman) is sending a body on the `GET`.
- [ ] **`authentication_error`**: the API key is invalid or the `Authorization` header is not
      `Bearer <key>`. Opening an API URL in a browser (for example the `url` field of a response)
      sends no header and returns this error; that does not mean the user's client request failed.
- [ ] **`authorization_error`**: the API key does not belong to the project in the URL.
- [ ] **`resource_missing` (404)**: no resource with that ID exists in that project — check the ID
      and the project. App User IDs in the path must be URL-encoded (anonymous IDs contain `$` and
      `:`).
- [ ] **Empty `items` list with a 200**: the request worked; that customer has no matching
      resources in that project.

When a fix you suggested does not change the result, say plainly that the diagnosis was wrong
before offering the next one.

### Phase C: report and offer fixes

```
Diagnostic Report
=================
Project: {project_name}

Checks Passed: ✅
  - Project exists and is accessible
  - 2 apps configured (iOS, Android)
  - 4 products found

Issues Found: ⚠️

1. CRITICAL: Product not attached to entitlement
   Product: annual_premium (prod123)
   Fix: Attach this product to an entitlement

2. WARNING: Offering has empty package
   Offering: default / Package: $rc_annual has no products
   Fix: Attach annual_premium to this package

3. INFO: No webhook configured
   Optional but recommended for server-side access control

Recommended Actions:
1. Attach annual_premium to "premium" entitlement
2. Attach annual_premium to $rc_annual package

Would you like me to fix issues #1 and #2 now?
```

For each fixable issue, confirm with the user, then execute via MCP:

- `attach-products-to-entitlement`
- `attach-products-to-package`

## 4. Platform specific step

Read the platform file that matches detection. Each one lists platform specific gotchas not covered above (StoreKit configuration files, Gradle/desugaring, Metro caching, Expo prebuild, etc.).

- `platforms/ios.md`
- `platforms/android.md`
- `platforms/kmp.md`
- `platforms/flutter.md`
- `platforms/react-native.md`

## 5. Verify the fix

Do not declare the issue fixed until:

1. The log that previously showed the error now shows the expected success line (offerings returned with at least one package, purchase completed, entitlement active).
2. The dashboard reflects the change. For a purchase, check the Sandbox view on the Customers page and confirm the transaction is attached to the right `appUserID`.
3. The reproduction steps from the original report now pass.

If the user cannot reproduce locally, have them send the full debug log from app launch to the moment of failure. The SDK's own output is usually enough.

## Testing purchases

For how to test purchases rather than why a purchase fails (Test Store or store sandbox, whether
the Test Store is enough before launch, repeating a test purchase or resetting a tester), load the
`testing-purchases` skill.

## Platform configuration checklists

These are things the user checks in the store consoles, the dashboard and the app project. Go
through them when the checks above do not find the cause.

### iOS

- [ ] Paid Applications Agreement signed in App Store Connect > Business, banking details complete,
      and the agreement not expired. Changes take up to 24 hours to propagate, including after an
      expired developer membership is renewed.
- [ ] Apple Developer Program membership active, with a valid payment method and auto-renew on, set
      to renew before the membership expires.
- [ ] In-App Purchase Key (StoreKit 2 / SDK 5.x+) and App-Specific Shared Secret both added to
      RevenueCat. Missing either can stop products and offerings from loading.
- [ ] Products have complete metadata (at minimum reference name, product ID, localized name,
      price, and for subscriptions the group localization), or are approved.
- [ ] Bundle ID matches exactly (case-sensitive) in Xcode, App Store Connect and RevenueCat, in
      every environment that uses its own Bundle ID.
- [ ] The SDK is configured with the iOS app's own API key. Each platform has its own key; a
      Google key on iOS fetches the wrong configuration and products fail to load.
- [ ] Testing on a physical device signed in with a sandbox Apple Account, not a production one.
      The simulator works with StoreKit Configuration files but has had sandbox issues (see known
      platform issues).
- [ ] No StoreKit Configuration file set in the Xcode scheme when testing against the App Store
      sandbox.
- [ ] New products: wait up to 24 hours after creating them or releasing the app.

### Android

- [ ] All agreements signed and banking details complete in Google Play Console.
- [ ] App uploaded to a testing track (internal or closed), and the license tester opted in through
      the track link. License testers can then also test sideloaded builds.
- [ ] The account signed in on the test device is added as a license tester in Play Console >
      Settings > License testing.
- [ ] Testing on a physical device, or an emulator with Google Play, signed in with that account.
- [ ] Service account credentials (JSON) uploaded to RevenueCat with Finance permissions.
- [ ] Package name matches exactly (case-sensitive) in RevenueCat, Google Play Console or Amazon
      Appstore, and the Android project, in every environment that uses its own package name.
- [ ] The SDK is configured with the Android app's own API key, not another platform's.
- [ ] Subscriptions use the `product_id:base_plan_id` format; one-time products use `product_id`
      only.
- [ ] New products: wait up to 24 hours after creating them or releasing the app.

## Reference: SDK error codes

### Common errors

| Error code                      | Likely cause                               | Solution                                                      |
| ------------------------------- | ------------------------------------------ | ------------------------------------------------------------- |
| `INVALID_APP_USER_ID`           | Reserved characters or empty string        | Use alphanumeric IDs, underscores, hyphens only               |
| `INVALID_CREDENTIALS`           | Wrong API key or bundle ID mismatch        | Verify API key matches app                                    |
| `NETWORK_ERROR`                 | No connectivity or firewall                | Check network, verify RevenueCat domains allowed              |
| `STORE_PROBLEM`                 | Store downtime, config issue, iOS 18.x bug | Check store status, verify config, see Known iOS Issues below |
| `SIGNATURE_VERIFICATION_FAILED` | Tampered receipt or config error           | Verify In-App Purchase Key (iOS) or service credentials       |

### Purchase errors

| Error code                           | Solution                                                  |
| ------------------------------------ | --------------------------------------------------------- |
| `RECEIPT_ALREADY_IN_USE`             | Call `restorePurchases()` or sync customer                |
| `PRODUCT_NOT_AVAILABLE_FOR_PURCHASE` | Verify product status in App Store Connect / Play Console |
| `PURCHASE_NOT_ALLOWED`               | Check parental controls, payment method                   |
| `PRODUCT_ALREADY_PURCHASED`          | Call `restorePurchases()` to sync                         |

## Reference: debug log interpretation

Ask the developer to enable debug logging:

- iOS: `Purchases.logLevel = .debug`
- Android: `Purchases.logLevel = LogLevel.DEBUG`

Log emoji indicators: 🍎 Apple/StoreKit · 🤖 Google Play · 📦 Amazon · 😿 RevenueCat backend.

## Reference: known platform issues

### iOS

**iOS 18.0–18.3.2: StoreKit Daemon Connection Failure**

- Symptom: `STORE_PROBLEM` (NSCocoaErrorDomain Code 4097) on ~25% of purchases on physical devices.
- Fix: Upgrade to iOS 18.4+.

**iOS 18.4–18.5 Simulator: Products Don't Load**

- Symptom: Products return empty in simulator with sandbox.
- Affected: Simulator only — physical devices and production unaffected.
- Fix: Test on physical device, or use Xcode 26+ with iOS 26+ simulators.

### Android

**ProxyBillingActivity NullPointerException**

- Typically from automated testing or Play Store pre-launch reports on LG Nexus 5X / rooted devices.
- Safe to ignore/silence in crash reporting tools.

**NoCoreLibraryDesugaringException / NoClassDefFoundError when starting a purchase**

- Only SDK versions on Play Billing Library 7.1 can hit this: purchases-android 8.10.8 to 8.25.0 (a raw `NoClassDefFoundError` before 8.16.0, `NoCoreLibraryDesugaringException` from 8.16.0), and the `purchases-bc7` artifacts (9.14.1 to 10.12.0) that 10.13.0 removed. Versions on Billing Library 8 or later are not affected, and 11.1.0 deprecates the exception and never throws it.
- Fix: upgrade the SDK, or enable core library desugaring in `build.gradle`.

## Reference: App Store rejection troubleshooting

**"Issues fetching products"** — Products must be submitted for review with the app on first submission. Create products in App Store Connect, then submit app and products together.

**"Error during purchase" (Sandbox)** — Apple sandbox downtime. Inform reviewer, provide RevenueCat sandbox dashboard screenshot showing test purchases work, ask to retry.

**"Content not unlocked after purchase"** — Verify product → entitlement connection in RevenueCat. Ensure app calls `getCustomerInfo()` after purchase.

## Reference: common issues

**User purchased but has no entitlement** — Check product → entitlement attachment and verify store identifier matches exactly.

**Offering returns empty** — Verify a `current` offering exists, packages have products attached, and products exist in the app's store.

**Webhook not receiving events** — Verify URL is internet-accessible and returns 200 OK. Test with webhook.site.

**Subscription status out of sync** — SDK caches `CustomerInfo` for 5 min (foreground). Force refresh:

```swift
// iOS
Purchases.shared.getCustomerInfo(fetchPolicy: .fetchCurrent) { ... }
```

```kotlin
// Android
Purchases.sharedInstance.getCustomerInfoWith(CacheFetchPolicy.FETCH_CURRENT) { ... }
```

**SDK crashes on launch (iOS / Xcode 26)** — Initialize RevenueCat before other networking libraries.

**SDK crashes when starting a purchase (Android, Play Billing Library 7.1)**: upgrade the SDK, or enable core library desugaring. See NoCoreLibraryDesugaringException above.
