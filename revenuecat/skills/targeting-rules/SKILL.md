---
name: targeting-rules
description: >
  Use when the user asks about targeting rules or checkpoint rules: what they are and how the two
  types differ, which rule serves a customer or audience, or which rules use a flow or checkpoint.
  Also use when listing, creating, updating, activating, scheduling, reordering, moving, deleting,
  duplicating, copying, or cloning a rule, including "the same rule but for Germany" or "copy this
  rule with a different offering".
---

A targeting rule decides what a matching customer is served. Every rule has a `rule_type`:

- `legacy` rules serve an offering (`offering_id`) to the customers in their audience. Active
  legacy rules are evaluated in order, and the first match wins. `legacy` is only the name of this
  rule type; these rules target customers with audiences like any other rule.
- `checkpoint` rules serve a flow (`flow_id`) to an audience at one or more checkpoints. At each
  checkpoint, rules are evaluated by `position`, lowest first.

The two types take different fields, and create and update reject fields that belong to the other
type. For an existing rule, read its `rule_type` (checkpoint rule IDs start with `chkptrule`).

There is no first-class CLI command for targeting rules; use the MCP tools below.

**Create new rules as `legacy` unless the user explicitly asks for a checkpoint rule, using the word
"checkpoint".** Do not suggest or offer checkpoint rules otherwise. Existing checkpoint rules are
fine to list, explain, update, or copy when the user refers to them.

# Finding rules

- By name: call `list-targeting-rules` and match on `display_name`. If several rules match, or none
  do, ask which one they mean.
- By flow or checkpoint: pass `flow_id` or `checkpoint_id` to `list-targeting-rules`. These filters
  return only checkpoint rules. Pass `expand: ["items.checkpoint"]` to include each checkpoint's
  details.
- Call `get-targeting-rule` for a rule's full details before changing or copying it.

The list returns active rules, then scheduled, then inactive. Within each state, legacy rules come
first, in evaluation order. It is paginated: before matching a name or working out a position,
request `limit: 100` and follow `next_page` until you have every rule.

Offering, audience, flow, and checkpoint IDs belong to one project, so never reuse them in another
project's rule.

# Choosing who a rule targets

A rule of either type targets customers in one of three ways:

- `audience_rules`: a custom audience filter that belongs to this rule only. This is the default for
  legacy rules.
- `audience_id`: a saved audience, from `list-audiences`. On a legacy rule, use it only when the
  user names a saved audience or asks to use one.
- Every customer: send `"audience_rules": {"groups": []}`.

Never call `create-audience` to build a rule's audience. For a legacy rule, do not look through
existing audiences for one to reuse unless requested by the user. A saved audience is shared, so
editing it later would silently change this rule too and that's important for the user to know.

For a checkpoint rule, prefer a saved audience, which makes analytics easier to follow. Unless the
rule targets every customer or filters on a custom variable, call `list-audiences` first and use an
audience whose `rules` match the request exactly. Tell the user which one you used, and that editing
it later changes this rule too. If none matches exactly, use `audience_rules`.

Correct, for "users in Spain and Ghana see the monthly offering":

```json
{
  "rule_type": "legacy",
  "display_name": "Spain and Ghana - Monthly",
  "offering_id": "ofrng...",
  "audience_rules": {
    "groups": [{ "conditions": [{ "field": "country", "operator": "isAnyOf", "value": "ES,GH" }] }]
  }
}
```

Wrong: one rule per country, or a `create-audience` call followed by `audience_id`.

`audience_rules` takes the same `groups`/`conditions` shape as `preview-audience` and
`create-audience`. Load the `audiences` skill for its fields, operators, and value formats, and
fetch project-specific values with `get-audience-filter-options` before using them.

Checkpoint rule audiences differ in two ways:

- Some filters are refused, also inside a saved audience, such as `email` and `phoneNumber`, which
  are personal data (PII), and `latestProduct` with `is` or `isAnyOf`, which the SDK can't read.
- They can filter on custom variables the app sets in the SDK: `customVariable:<key>` for a string,
  `customVariable:number:<key>`, or `customVariable:boolean:<key>`. Use a matching variable
  from `custom_variables` in `get-project-ui-config`, with its type. If none fits, ask the user for
  the key and type their app sets. Legacy rules and saved audiences can't use custom variables.
  All three types accept `isEmpty` and `isNotEmpty`. The other operators depend on the type.
  - string: `is`, `isNot`, `contains`, `doesNotContain`
  - number: `equal`, `notEqual`, `greaterThan`, `greaterThanOrEqual`, `lessThan`, `lessThanOrEqual`
  - boolean: `is`, `isNot`

  There is no `isAnyOf`. To match any of several values, use one group per value, and repeat the
  group's other conditions in each.

Create one rule when the request serves one offering to several segments, and combine the
segments in its audience: values of one field with `isAnyOf`, other alternatives as separate
groups. Create several rules only when the segments get different offerings or the user asks for
separate rules.

# States and activation

- `active` rules serve customers now.
- `scheduled` applies only to checkpoint rules. The rule starts serving at `schedule.start_date`,
  which is required for this state.
- `inactive` rules never serve.

Create new rules as `inactive` unless the user explicitly asks otherwise. **Before making a rule
`active` or `scheduled`, on create or with `update-targeting-rule`, confirm with the user and say
which rules it would sit next to.** An active rule can take traffic from rules evaluated after it.

# Position

The two types order rules differently, so never compare their positions:

- Legacy: `position` is the one-based rank among legacy rules in the same `state`. The read
  response doesn't include it. To work it out, count only `rule_type: legacy` rules with that
  `state`, in list order. Leave `position` out to append the rule.
- Checkpoint: each entry in `checkpoints` has its own `position`, the priority within that
  checkpoint, starting at 0. Leave it out on create to place the rule after the checkpoint's
  existing rules. A position that is already taken returns an error.

To change the order of the rules at a checkpoint, call `reorder-checkpoint-rules` with the
checkpoint's `checkpoint_id` and `rule_ids`, the complete list of that checkpoint's rules in the
order to evaluate them. `list-targeting-rules` is sorted by state, not by position, so build the
current order yourself: request `limit: 100`, follow `starting_after` until you have every rule for
`checkpoint_id`, and sort them by the `position` in each rule's `checkpoints` entry for that
checkpoint. Move the rule, then send the full list. A list that leaves out a rule or adds one the
checkpoint doesn't have returns 409, so reload and try again.

# Creating and updating

- Audience: send `audience_rules` or `audience_id`, never both (see
  [Choosing who a rule targets](#choosing-who-a-rule-targets)). A checkpoint rule always needs one
  of them, and its `audience_id` can't be set to `null`.
- Reading a rule: `audience_rules` in a read result means the rule has a custom audience. Describe
  and edit it through `audience_rules`. To change it, send the complete new `audience_rules`.
  When a rule only has `audience_id`, it serves that saved audience; call `get-audience` for its
  rules.
- Display names: checkpoint rule names are limited to 255 characters and must be unique among the
  project's checkpoint rules. Legacy names can be up to 1500 characters.
- Schedule dates: send dates in UTC with a trailing `Z`, for example `2026-05-25T10:00:00Z`. The
  end date must be after the start date. A legacy schedule requires `start_date`; a checkpoint
  schedule may omit either date.
- Checkpoints: a checkpoint rule can be on up to 50 checkpoints, each listed once. On update,
  `checkpoints` replaces the rule's whole set: a checkpoint it keeps keeps its position, a new one
  places the rule after the existing rules there, and one left out is unassigned. To add, remove,
  or move one checkpoint, send the full current list with only that change, and never drop the
  others unless the user asks. An update can't set a checkpoint rule's `position`.
- Updates change only the fields you send.

If a checkpoint rule call returns that checkpoint rules are not enabled for this project, tell the
user. Do not retry, and do not recreate the rule as a legacy rule.

# Duplicating a rule

There is no duplicate tool. Read the source rule with `get-targeting-rule` and create the copy with
`create-targeting-rule` in the source rule's project. Carry its fields over and apply the changes
the user asked for in the same create call. Do not build the copy from a list item alone.

Never copy `id` or `object`. RevenueCat generates a new ID for the copy. The copy follows the state
rules above, so it is `inactive` unless the user asks otherwise.

For a `legacy` source, copy:

- `rule_type: legacy` and `offering_id`
- Its audience:
  - `audience_rules`, when the source has them, with the user's changes applied to every
    condition they affect. Never copy the `audience_id` of a custom audience.
  - `audience_id`, when the source has only a saved audience and the user's changes don't touch
    who it targets. If they do, build `audience_rules` from that audience's rules
    (`get-audience`) with the changes applied.
- `schedule` and `placements`, if present, copied as-is

For a `checkpoint` source, copy:

- `rule_type: checkpoint` and `flow_id`. A different flow replaces `flow_id` (ask the user for its ID
  if you don't have it).
- Its audience, in the same way as for a `legacy` source
- `frequency_cap`, copied as-is. If it is `null`, the source has no delivery limit: leave the field
  out, since create refuses `null`. If it is missing, the limit couldn't be read: tell the user the
  copy would have no limit before creating it.
- `schedule`, if present
- `checkpoints`: send only `checkpoint_id`, plus `position` when the user wants a specific place
  (the source's positions are taken, so leaving it out places the copy after the existing rules).
  Drop the nested `checkpoint` object. If the user names a different checkpoint, use its ID in place
  of the source's (ask the user for its ID if you don't have it). Copy all of the source's
  checkpoints unless the user names which ones.

Name the copy after the source followed by " (copy)", unless the user gave a name. For a checkpoint
rule, pick a name no other checkpoint rule uses, such as " (copy 2)".

If the source's `end_date` has already passed, the copy would never serve. Point this out and ask
for new dates before creating it.

# After a change

Create and update results include a "Dashboard URL for this result". Use it verbatim. Summarize
what changed and the rule's state. If the rule is inactive, say that it isn't serving yet.

After creating a rule with a custom audience, add one sentence offering to save it, for example:
"If you plan to reuse these filters elsewhere, I can save them as an audience. Note that this rule
would then follow that audience, so if the audience is modified, the rule will be too."

Offer once per conversation. Do not offer when the rule uses a saved audience, targets every
customer, or filters on a custom variable, which a saved audience can't hold. If the user accepts,
call `create-audience` with the rule's `audience_rules` and a name (ask for one if they didn't give
it), then `update-targeting-rule` with the new `audience_id`.

## Docs

Check these pages before answering from memory, and cite the one you used. Append `.md` to a
URL for Markdown. For anything not listed, find the page from
https://www.revenuecat.com/docs/llms.txt.

- [Target Offerings by audience](https://www.revenuecat.com/docs/tools/targeting)
- [Target Offerings by placement](https://www.revenuecat.com/docs/tools/targeting/placements)
