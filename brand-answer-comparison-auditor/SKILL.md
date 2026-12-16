---
name: Brand Answer Comparison Auditor
description: "Compares how major AI assistants describe your brand and lists the wrong or missing facts to fix at the source."
author: Aryanmouli Cherupalli
---

# Brand Answer Comparison Auditor

Author: Aryanmouli Cherupalli

Theme: AI Search Brand and Commerce

Compares how major AI assistants describe your brand and lists the wrong or missing facts to fix at the source.

## How to trigger this skill

**Command style**

- `/brand-answer-comparison-auditor`
- `/brand-answer-comparison-auditor` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Brand Answer Comparison Auditor for this"
- "Compares how major AI assistants describe your brand and lists the wrong or missing facts to fix at the source."
- "Run /brand-answer-comparison-auditor on my details"

**Help style** - hear what this skill does without running it:

- `/brand-answer-comparison-auditor help`
- "What does /brand-answer-comparison-auditor do?"
- "Explain the Brand Answer Comparison Auditor skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. brand name and correct facts
2. answers collected from assistants
3. pages you control

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Extract claims each assistant makes about the brand.
2. Mark claims correct, wrong, or missing.
3. Find the source page each wrong claim likely came from.
4. Write fix list ordered by page authority.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user's inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
BRAND ANSWER COMPARISON AUDITOR RESULT
Claim comparison: <...>
Wrong and missing: <...>
Likely sources: <...>
Fix list: <...>
```

## Honesty rules

- Only audit answers the user collected; never invent what an assistant said.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Brand: invoicing app for freelancers, $9/mo. Assistants say $19 and 'for agencies'.

Output:

```
BRAND ANSWER COMPARISON AUDITOR RESULT
Claim comparison: Assistant 1: $19, for agencies. Assistant 2: $9, freelancers. Assistant 3: no price
Wrong and missing: Wrong: $19 and agencies. Missing: free trial fact
Likely sources: Old pricing page still live; directory listing says agencies
Fix list: 1 Update old pricing page. 2 Fix directory. 3 Add trial to homepage FAQ
```
