---
name: AI Review Summary Trust Checker
description: "Checks an AI review summary against the actual reviews so praise and complaints are not distorted."
author: Aryanmouli Cherupalli
---

# AI Review Summary Trust Checker

Author: Aryanmouli Cherupalli

Theme: AI Search Brand and Commerce

Checks an AI review summary against the actual reviews so praise and complaints are not distorted.

## How to trigger this skill

**Command style**

- `/ai-review-summary-trust-checker`
- `/ai-review-summary-trust-checker` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use AI Review Summary Trust Checker for this"
- "Checks an AI review summary against the actual reviews so praise and complaints are not distorted."
- "Run /ai-review-summary-trust-checker on my details"

**Help style** - hear what this skill does without running it:

- `/ai-review-summary-trust-checker help`
- "What does /ai-review-summary-trust-checker do?"
- "Explain the AI Review Summary Trust Checker skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. review set or counts
2. AI summary text
3. product

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Count positive, mixed, negative reviews.
2. Match each summary claim to supporting reviews.
3. Flag claims with no support or cherry-picked praise.
4. Rewrite summary with counts included.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user's inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
AI REVIEW SUMMARY TRUST CHECKER RESULT
Review counts: <...>
Claim support map: <...>
Distortions found: <...>
Honest summary: <...>
```

## Honesty rules

- Never summarise reviews you were not given; counts must trace to the set.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: 40 reviews: 28 positive, 8 mixed, 4 negative. Summary says 'everyone loves battery'.

Output:

```
AI REVIEW SUMMARY TRUST CHECKER RESULT
Review counts: 28 positive, 8 mixed, 4 negative (of 40)
Claim support map: Battery praised in 10, criticised in 6 - summary claim unsupported as written
Distortions found: 'Everyone loves' cherry-picks; shipping complaints (5) omitted
Honest summary: Most buyers praise build (28/40 positive); battery divides opinion; shipping is the top complaint
```
