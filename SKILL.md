---
name: precedent-decision-health
description: Before building on, agreeing with, or contradicting an architectural decision, check whether that decision still holds. Use when a task touches infrastructure, data models, caching, regions, dependencies, release process, or anything an ADR might cover.
license: Apache-2.0
---

# Check the decision before you build on it

A team's recorded decisions rest on premises: things that had to stay true for
the decision to be right. Traffic below a threshold. A dependency still
supported. A market not yet entered. Premises stop being true quietly, and the
decision goes with them — but the document does not change, so it keeps reading
as current.

Precedent records those premises with a state and a date, watches them against
live signals from Jira, Confluence and the Teamwork Graph, and can tell you which
decisions still hold **right now**.

This matters to you specifically. A repository context file is written once and
rots; research has found such files can *reduce* task success against no context
at all. Decision health has to be read at the moment of the change, not baked in.

## When to call it

Call `check-precedent` **before** you:

- change infrastructure, topology, regions, or capacity
- change a data model, a cache, or a queue
- add, remove or upgrade a dependency
- write an ADR, a design doc, or a plan that cites an existing decision
- tell a user "we decided X" about anything architectural

Do not call it for formatting, tests, documentation typos, or anything with no
architectural consequence.

## The tools

### `check-precedent`

```json
{ "text": "raise ap-south-1 capacity limits", "paths": "infra/regions/ap-south-1.tf" }
```

Returns at most three matches. Each carries:

| Field | Meaning |
|---|---|
| `key`, `title` | The decision |
| `status` | `ACTIVE` · `WATCH` · `STALE` · `UNKNOWN` · `HYPOTHESIS` · `REVISITING` · `SUPERSEDED` |
| `door` | `ONE_WAY` if undoing it is expensive, `TWO_WAY` if not |
| `confidence` | 0–1. The lowest reliability among its load-bearing premises — the weakest link, not an average |
| `weakest_premise` | The premise closest to giving way, with its current value |
| `evidence_url` | The work item or page behind that value |
| `verdict`, `advice` | What to do |
| `replaces` | Present when you asked about a decision that has been superseded; the answer is the one that replaced it |

### `record-decision`

Use when **you** made a consequential choice the team will live with. It is
recorded as a `HYPOTHESIS` for a person to ratify — never as settled.

```json
{
  "title": "Cache merchant settings in Redis with a 5 minute TTL",
  "reversibility": "TWO_WAY",
  "premises": "METRIC: settings_changes_per_hour < 30 watch 20 · review by 2027-06-30\nEXPIRY: review by 2027-06-30",
  "paths": "cache/,services/settings/",
  "source": "https://example.atlassian.net/wiki/spaces/ITO/pages/123/ADR-12"
}
```

At least one premise is required, each with a state **and** a date. A decision
nothing will re-check is the problem this app exists to solve, so one cannot be
recorded.

`source` is the page the decision is written on, as a **Confluence page id or
its https:// URL** — either works. Always pass it when there is a page.

**One page, one decision.** If that page already has a decision on it, nothing
is recorded and the reply carries `already_recorded: true` with the existing
`key`, `label` and `source_url`. That is not a failure and not something to
retry: say which decision already covers the page, give the key and the link,
and stop. Do not reword the title and call again. If the person says their
decision is genuinely different, they record it from the page themselves; if it
replaces the old one, only a person can supersede it.

Every premise needs two things: **a check that can actually be measured, and a
date to look at it again.** One per line.

There are exactly **six kinds** and no others. Never invent one.

| Kind | Written as |
|---|---|
| `METRIC` | `METRIC: peak_rps < 5000 watch 4000 · review by 2027-06-30` |
| `JQL_COUNT` | `JQL_COUNT: labels = region-expansion AND created >= -30d < 1 · review by 2027-06-30` |
| `DEPENDENCY` | `DEPENDENCY: node >= 20 until 2027-04-30` |
| `OWNER` | `OWNER: @payments-team · review by 2027-06-30` |
| `GOAL` | `GOAL: "APAC expansion" status ON_TRACK · review by 2027-06-30` |
| `EXPIRY` | `EXPIRY: review by 2027-06-30` |

Pick the kind by what would actually show the change:

| What was said | Write |
|---|---|
| "if traffic gets too high" | `METRIC: peak_rps < 5000 watch 4000 · review by 2027-06-30` |
| "if we launch outside India" | `JQL_COUNT: labels = region-expansion AND created >= -30d < 1 · review by 2027-06-30` |
| "if we drop below Node 20" | `DEPENDENCY: node >= 20 until 2027-04-30` |
| "we should look at this next year" | `EXPIRY: review by 2027-06-30` |

Send the lines as **plain text**. Never wrap a line, a value or a date in
backticks or any other markdown — the backticks become part of the premise and
it is rejected.

Prefer a number the team could look up over a feeling. If part of what they
said cannot be measured by any of the six, say which part and leave it out —
never invent a threshold to fill the gap.

If the call comes back without recording, it names the premise it rejected and
what is missing from it, usually a review date. Fix that line and call it **once
more**. If it rejects again, stop: show the person the premises you wrote and
what the tool said, and ask them to record it in Precedent themselves.

When it records, say plainly that it is a **Hypothesis, not yet a decision** — a
proposal until a person opens it in Precedent and ratifies it — and give them
the key. Never describe it as agreed, settled or decided.

## How to act on each verdict

| Verdict | What it means | Do this |
|---|---|---|
| `CURRENT` | The decision holds | Follow it. Mention it in your summary so the human sees the constraint you worked within. |
| `AT_RISK` | A premise is moving toward its threshold | Follow it, and say which premise is moving and when it is projected to cross. |
| `OUTDATED` | A premise gave way; the decision no longer holds | **Stop and ask a human.** Do not quietly follow it, and do not quietly contradict it. Name the premise and the evidence, and offer to open a revisit. |
| `UNVERIFIED` | Evidence expired; state unknown | Proceed with care and say so explicitly. Do not present it as settled. |
| `UNRATIFIED` | An agent recorded it; no person has ratified it | Treat it as a proposal. You may build on it provisionally, but say that is what you are doing. |
| `SUPERSEDED` | Replaced | Follow the replacement, which is already in the answer. |

## Rules

1. **Never claim a decision's state without calling the tool.** Decision health
   changes between sessions; your memory of it is stale by definition.
2. **Never say a decision has been superseded, reaffirmed or amended** unless the
   tool says so. Only a person records an outcome.
3. **Report `OUTDATED` to the human. Do not route around it.** The value here is
   in stopping, not in finding a way past.
4. **Quote the evidence link.** A premise without its evidence is an assertion.
5. **If nothing matches, say nothing matched.** Do not infer a decision from the
   code. An absent decision and a dead one are different things.
6. **Be blameless.** "A premise gave way" and "the facts changed", not "this
   decision was wrong". Premises are scored; people never are.

## Setup

Precedent must be installed on the Atlassian site, and a site admin has to turn
on its tools: **Atlassian Administration → Apps → Connected apps → Precedent**.

Then add the remote MCP server to your client:

```
https://mcp.atlassian.com/forge/<app-id>
```

The app id is the UUID from the app's `manifest.yml`. You will be asked to sign
in and pick a site; you only ever see what your own Atlassian account can see.
