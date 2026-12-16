---
name: Creator Storefront Funnel Auditor
description: "Audits a creator storefront funnel: profile click to product page to checkout, finding the biggest drop-off."
author: Aryanmouli Cherupalli
---

# Creator Storefront Funnel Auditor

Author: Aryanmouli Cherupalli

Theme: AI Search Brand and Commerce

Audits a creator storefront funnel: profile click to product page to checkout, finding the biggest drop-off.

## How to trigger this skill

**Command style**

- `/creator-storefront-funnel-auditor`
- `/creator-storefront-funnel-auditor` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Creator Storefront Funnel Auditor for this"
- "Audits a creator storefront funnel: profile click to product page to checkout, finding the biggest drop-off."
- "Run /creator-storefront-funnel-auditor on my details"

**Help style** - hear what this skill does without running it:

- `/creator-storefront-funnel-auditor help`
- "What does /creator-storefront-funnel-auditor do?"
- "Explain the Creator Storefront Funnel Auditor skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. storefront link description
2. traffic and sales numbers you have
3. products listed

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Map funnel steps with conversion at each.
2. Find the largest drop and its likely cause.
3. Fix one step at a time, highest drop first.
4. Write the test to run after each fix.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user's inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
CREATOR STOREFRONT FUNNEL AUDITOR RESULT
Funnel map: <...>
Biggest drop: <...>
Fix order: <...>
Test per fix: <...>
```

## Honesty rules

- Use only numbers the user provides; label estimates as estimates.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: 1000 profile visits, 200 store clicks, 40 product views, 5 sales.

Output:

```
CREATOR STOREFRONT FUNNEL AUDITOR RESULT
Funnel map: 1000 -> 200 (20%) -> 40 (20%) -> 5 (12.5%)
Biggest drop: Store click to product view loses 160 people: too many products, no hero item
Fix order: 1 Feature one hero product. 2 Clearer profile CTA. 3 Checkout trust badges
Test per fix: After hero fix, compare product views per 200 store clicks for 7 days
```
