---
name: Agent Output Provenance Tagger
description: "Tags each part of an agent's output as sourced, inferred, or invented-risk so readers know what to trust."
author: Aryanmouli Cherupalli
---

# Agent Output Provenance Tagger

Author: Aryanmouli Cherupalli

Theme: Agent Reliability and Governance

Tags each part of an agent's output as sourced, inferred, or invented-risk so readers know what to trust.

## How to trigger this skill

**Command style**

- `/agent-output-provenance-tagger`
- `/agent-output-provenance-tagger` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Agent Output Provenance Tagger for this"
- "Tags each part of an agent's output as sourced, inferred, or invented-risk so readers know what to trust."
- "Run /agent-output-provenance-tagger on my details"

**Help style** - hear what this skill does without running it:

- `/agent-output-provenance-tagger help`
- "What does /agent-output-provenance-tagger do?"
- "Explain the Agent Output Provenance Tagger skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. agent output text
2. sources it was given
3. audience

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Split output into claims, one per line.
2. Tag each claim SOURCED (with source), INFERRED, or UNSUPPORTED.
3. Rewrite or cut unsupported claims.
4. Add a one-line trust note for the reader.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user's inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
AGENT OUTPUT PROVENANCE TAGGER RESULT
Tagged claims: <...>
Unsupported to fix: <...>
Trust note: <...>
```

## Honesty rules

- Never tag a claim sourced unless the source text actually contains it.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Output: 'Sales rose 12% (report p.2). Customers love it. Next quarter will double.'

Output:

```
AGENT OUTPUT PROVENANCE TAGGER RESULT
Tagged claims: SOURCED: Sales rose 12% (report p.2). UNSUPPORTED: Customers love it. INFERRED: Next quarter will double (forecast, no basis given)
Unsupported to fix: Cut 'Customers love it' or add survey source; label forecast as opinion
Trust note: 1 of 3 claims is sourced; treat the rest as draft opinion
```
