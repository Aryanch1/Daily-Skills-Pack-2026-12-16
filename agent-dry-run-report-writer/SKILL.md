---
name: Agent Dry Run Report Writer
description: "Turns a dry-run log into a plain report of what the agent would have done, what it skipped, and what needs approval."
author: Aryanmouli Cherupalli
---

# Agent Dry Run Report Writer

Author: Aryanmouli Cherupalli

Theme: Agent Reliability and Governance

Turns a dry-run log into a plain report of what the agent would have done, what it skipped, and what needs approval.

## How to trigger this skill

**Command style**

- `/agent-dry-run-report-writer`
- `/agent-dry-run-report-writer` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Agent Dry Run Report Writer for this"
- "Turns a dry-run log into a plain report of what the agent would have done, what it skipped, and what needs approval."
- "Run /agent-dry-run-report-writer on my details"

**Help style** - hear what this skill does without running it:

- `/agent-dry-run-report-writer help`
- "What does /agent-dry-run-report-writer do?"
- "Explain the Agent Dry Run Report Writer skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. dry-run log or planned action list
2. goal of the run
3. actions marked risky

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Group planned actions by type (read, write, send, spend).
2. Flag every write/send/spend with its target.
3. List skipped items and the reason each was skipped.
4. Rank approvals needed by risk, highest first.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user's inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
AGENT DRY RUN REPORT WRITER RESULT
Would-have-done summary: <...>
Writes and sends needing approval: <...>
Skipped and why: <...>
Approval queue in risk order: <...>
```

## Honesty rules

- Never claim a dry run proves the live run is safe; say what was not exercised.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Log: read 40 files, draft 3 emails, would send 1 invoice reminder, skipped 2 duplicates.

Output:

```
AGENT DRY RUN REPORT WRITER RESULT
Would-have-done summary: Read 40 files; drafted 3 emails; 1 send planned; $0 spend
Writes and sends needing approval: Send invoice reminder to client A (needs approval)
Skipped and why: 2 duplicate drafts skipped: same recipient and subject
Approval queue in risk order: 1) Invoice send. 2) Email drafts review. Reads need no approval
```
