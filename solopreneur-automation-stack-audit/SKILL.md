---
name: Solopreneur Automation Stack Audit
description: "Audits a solopreneur's automation stack for overlap, cost creep, and automations nobody checks anymore."
author: Aryanmouli Cherupalli
---

# Solopreneur Automation Stack Audit

Author: Aryanmouli Cherupalli

Theme: Job Money and Solopreneur Agents

Audits a solopreneur's automation stack for overlap, cost creep, and automations nobody checks anymore.

## How to trigger this skill

**Command style**

- `/solopreneur-automation-stack-audit`
- `/solopreneur-automation-stack-audit` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Solopreneur Automation Stack Audit for this"
- "Audits a solopreneur's automation stack for overlap, cost creep, and automations nobody checks anymore."
- "Run /solopreneur-automation-stack-audit on my details"

**Help style** - hear what this skill does without running it:

- `/solopreneur-automation-stack-audit help`
- "What does /solopreneur-automation-stack-audit do?"
- "Explain the Solopreneur Automation Stack Audit skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. tools and monthly costs
2. automations running
3. hours saved you estimate

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. List every automation and its last-checked date.
2. Flag overlapping tools doing the same job.
3. Compare cost against hours actually saved.
4. Keep, merge, or kill each automation with a reason.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user's inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
SOLOPRENEUR AUTOMATION STACK AUDIT RESULT
Automation inventory: <...>
Overlaps: <...>
Cost vs saved: <...>
Keep merge kill list: <...>
```

## Honesty rules

- Hours saved are the user's estimate; label them as such, never as measured fact.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Tools $140/mo: scheduler, email tool, two AI writers, invoicing. 8 automations.

Output:

```
SOLOPRENEUR AUTOMATION STACK AUDIT RESULT
Automation inventory: 8 automations listed with owner and last-checked date
Overlaps: Two AI writers overlap; scheduler duplicates email tool sends
Cost vs saved: $140/mo vs est. 10 hrs saved (user estimate) = $14/hr
Keep merge kill list: Kill one writer, merge scheduling into email tool, keep invoicing
```
