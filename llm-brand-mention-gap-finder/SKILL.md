---
name: LLM Brand Mention Gap Finder
description: "Finds questions where AI answers recommend competitors but not you, and plans the content that earns a mention."
author: Aryanmouli Cherupalli
---

# LLM Brand Mention Gap Finder

Author: Aryanmouli Cherupalli

Theme: AI Search Brand and Commerce

Finds questions where AI answers recommend competitors but not you, and plans the content that earns a mention.

## How to trigger this skill

**Command style**

- `/llm-brand-mention-gap-finder`
- `/llm-brand-mention-gap-finder` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use LLM Brand Mention Gap Finder for this"
- "Finds questions where AI answers recommend competitors but not you, and plans the content that earns a mention."
- "Run /llm-brand-mention-gap-finder on my details"

**Help style** - hear what this skill does without running it:

- `/llm-brand-mention-gap-finder help`
- "What does /llm-brand-mention-gap-finder do?"
- "Explain the LLM Brand Mention Gap Finder skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. your product category
2. competitor names
3. questions buyers ask

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. List buyer questions by intent: best, vs, how-to, price.
2. Mark where you are absent and who is cited instead.
3. Pick gaps you can honestly win with proof you have.
4. Plan one asset per gap: comparison, guide, or data page.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user's inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
LLM BRAND MENTION GAP FINDER RESULT
Question map: <...>
Absence gaps: <...>
Winnable gaps: <...>
Asset plan: <...>
```

## Honesty rules

- Never plan fake reviews or planted mentions; earn citations with real proof.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Category: invoice apps. Competitors A and B. Buyers ask best for freelancers.

Output:

```
LLM BRAND MENTION GAP FINDER RESULT
Question map: Best-for-freelancers, A vs B, how to chase late invoices, pricing
Absence gaps: Absent in best-for and A-vs-B; A cited in both
Winnable gaps: Best-for-freelancers winnable: we have freelancer-only features and reviews
Asset plan: Comparison page with real feature table; late-invoice guide with template
```
