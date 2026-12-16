---
name: Product Photo to Listing Planner
description: "Turns product photos into a listing plan: title, bullet benefits, photo order, and alt text for search."
author: Aryanmouli Cherupalli
---

# Product Photo to Listing Planner

Author: Aryanmouli Cherupalli

Theme: AI Search Brand and Commerce

Turns product photos into a listing plan: title, bullet benefits, photo order, and alt text for search.

## How to trigger this skill

**Command style**

- `/product-photo-to-listing-planner`
- `/product-photo-to-listing-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Product Photo to Listing Planner for this"
- "Turns product photos into a listing plan: title, bullet benefits, photo order, and alt text for search."
- "Run /product-photo-to-listing-planner on my details"

**Help style** - hear what this skill does without running it:

- `/product-photo-to-listing-planner help`
- "What does /product-photo-to-listing-planner do?"
- "Explain the Product Photo to Listing Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. product photos described
2. key specs
3. target buyer

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Order photos: hero, in-use, scale, detail, packaging.
2. Write title with buyer keyword plus key spec.
3. Convert specs into benefit bullets.
4. Write alt text describing each photo for search and accessibility.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user's inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
PRODUCT PHOTO TO LISTING PLANNER RESULT
Photo order: <...>
Title: <...>
Benefit bullets: <...>
Alt text set: <...>
```

## Honesty rules

- Never claim a feature the photos or specs do not show.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Steel bottle 750ml, keeps cold 24h, leak-proof cap. Buyer: gym goers.

Output:

```
PRODUCT PHOTO TO LISTING PLANNER RESULT
Photo order: Hero on bench, in gym bag, hand scale, cap detail, box
Title: Steel Gym Bottle 750ml - Cold 24 Hours, Leak-Proof Cap
Benefit bullets: 750ml = one fill per workout. 24h cold. Cap seals in your bag
Alt text set: Alt: '750ml steel bottle beside gym bench' etc. per photo
```
