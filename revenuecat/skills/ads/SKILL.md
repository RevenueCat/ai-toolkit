---
name: ads
description: >
  Use when the user asks about RevenueCat Ads in a project: whether ad tracking is set up and
  working, ad numbers or ad events that look wrong, test ads from a sandbox or debug build, ad
  units and ad rewards, the AdMob connection or its SSV callback URL, or a customer who didn't get
  an ad reward.
---

# RevenueCat Ads

RevenueCat Ads tracks the ads an app shows: impressions, clicks, ad revenue and rewarded ads. It is
not ad spend for user acquisition.

Refer to the MCP tool schemas for the exact parameters of each tool.

## Pick the tool for the question

- Is the setup working: `list-ads-onboarding`, `get-admob-connection` and
  `list-ad-integration-warnings`.
- Ad numbers look wrong: `list-ad-integration-warnings` first, then the ad charts if you need more
  detail.
- Test ads from a sandbox or debug build: `list-ad-sandbox-events`. Production warnings and charts
  don't include these events.
- The SSV callback URL or the AdMob connection: `get-admob-connection`. It returns the URL and
  whether the connection works. If it doesn't work, tell the user to connect AdMob again. The URL is
  the one to set in AdMob. It doesn't show that the user set it.
- A customer didn't get an ad reward: `list-customer-ad-reward-grants` for an entitlement reward or
  `list-virtual-currencies-balances` for a virtual currency reward, `get-customer-ad-stats` for the
  customer, the ad reward rules for the ad unit, and `get-admob-connection`.
- Adding or fixing the ad tracking code in the app: load the `ad-tracking` skill.

## Say what the data shows, not more

An integration warning is a pattern in recent production data. It tells you that a number looks
wrong. It doesn't tell you why. Report what the warning found and its numbers, and give the causes
it names as possible causes for the user to check.

No ad events can mean that tracking broke, or that the app stopped showing ads. Say since when no
events arrived, and give both as possible causes.

- Never call a cause certain unless a tool result shows it. This includes saying whether the app or
  RevenueCat is at fault.
- When a number differs between placements, apps or dates, say what differs. If you give a reason,
  say that it's a guess, unless a tool result shows the reason.
- Never estimate how much of the revenue or how many of the clicks are wrong.
- When there are several possible causes, don't rank them unless a tool result supports the order.

Correct: "RevenueCat flags a click-through rate of 40%, which is much higher than usual. Often the
click is tracked when the ad is shown instead of when it's tapped. Check where your app tracks
clicks."

Wrong: "Your click tracking has a bug: clicks fire on display, so most of your clicks are fake."

## A missing reward

`list-customer-ad-reward-grants` lists only entitlement rewards, newest first: 20 by default, at
most 100. Check that the list goes back to when the customer watched the ad, and raise `limit` if it
doesn't. If it does and there's no grant from then, RevenueCat has no record of the reward. Say that
plainly.

For a virtual currency reward, `list-virtual-currencies-balances` shows only the customer's current
balance, not each grant. Say that it can't confirm whether this reward arrived.

Then list what can stop a reward, and say which of these the tools show for the project:

- The ad unit has no ad reward rule.
- The AdMob connection doesn't work.
- The SSV callback URL isn't set on the ad unit in AdMob. If no tool shows this, ask the user to
  check it.

## Docs

Check these pages before answering from memory, and cite the one you used. Append `.md` to a
URL for Markdown. For anything not listed, find the page from
https://www.revenuecat.com/docs/llms.txt.

- [Ad monetization](https://www.revenuecat.com/docs/ad-monetization)
- [Ad rewards](https://www.revenuecat.com/docs/ad-monetization/rewards)
