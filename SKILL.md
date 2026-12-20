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
  "paths": "cache/,services/settings/"
}
```

At least one premise is required, each with a state **and** a date. A decision
nothing will re-check is the problem this app exists to solve, so one cannot be
recorded.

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
