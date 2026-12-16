---
name: Agent Side Effect Ledger
description: "Keeps a ledger of everything an agent changed in the outside world, with undo steps for each entry."
author: Aryanmouli Cherupalli
---

# Agent Side Effect Ledger

Author: Aryanmouli Cherupalli

Theme: Agent Reliability and Governance

Keeps a ledger of everything an agent changed in the outside world, with undo steps for each entry.

## How to trigger this skill

**Command style**

- `/agent-side-effect-ledger`
- `/agent-side-effect-ledger` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Agent Side Effect Ledger for this"
- "Keeps a ledger of everything an agent changed in the outside world, with undo steps for each entry."
- "Run /agent-side-effect-ledger on my details"

**Help style** - hear what this skill does without running it:

- `/agent-side-effect-ledger help`
- "What does /agent-side-effect-ledger do?"
- "Explain the Agent Side Effect Ledger skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. agent run log
2. systems it touched
3. undo options per system

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Extract every external change: sent, created, edited, deleted, paid.
2. Record target, time, and before/after where known.
3. Attach the undo step or mark NO UNDO.
4. Total money moved and messages sent.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user's inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
AGENT SIDE EFFECT LEDGER RESULT
Ledger entries: <...>
No-undo entries: <...>
Totals: <...>
```

## Honesty rules

- Never invent a before-value; write UNKNOWN where the log does not show it.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Run: sent 2 emails, edited a doc title, paid $12 invoice, deleted a draft.

Output:

```
AGENT SIDE EFFECT LEDGER RESULT
Ledger entries: Email x2 (no undo, follow-up only); Doc title edited (undo: restore old title); $12 paid (undo: refund request); Draft deleted (undo: trash, 30 days)
No-undo entries: 2 sent emails
Totals: Money moved: $12. Messages sent: 2. Edits: 1. Deletes: 1
```
