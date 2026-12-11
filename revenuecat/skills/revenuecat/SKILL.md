---
name: revenuecat
description: Used for all interaction with RevenueCat not covered by a different skill
---

Use the RevenueCat MCP server or the `rc` CLI for all interaction with RevenueCat. See the `cli` skill for the CLI's commands and conventions.

## RevenueCat docs

The docs at https://www.revenuecat.com/docs are the source of truth for SDK APIs, configuration, dashboard settings, and product behavior. Your training data may be out of date.

- Check the docs before you write SDK code, name an SDK method or parameter, state a minimum SDK version, or give a dashboard path or troubleshooting checklist, unless the active skill already covers it.
- Find pages from the index at https://www.revenuecat.com/docs/llms.txt. It links to one index per section; fetch the section, then the page. Don't guess docs URLs. Append `.md` to any docs URL for Markdown.
- Cite the docs page you used.
- If the docs, a skill, and the user's installed SDK disagree, trust the installed SDK's source, tell the user, and offer to send feedback with `submit-product-feedback` (category `documentation`).
