---
name: AI Tool Tier List Builder
description: "Builds an honest AI tool tier list from your own tested criteria, with who each tier is actually for."
author: Aryanmouli Cherupalli
---

# AI Tool Tier List Builder

Author: Aryanmouli Cherupalli

Theme: Personal Agents and Automation

Builds an honest AI tool tier list from your own tested criteria, with who each tier is actually for.

## How to trigger this skill

**Command style**

- `/ai-tool-tier-list-builder`
- `/ai-tool-tier-list-builder` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use AI Tool Tier List Builder for this"
- "Builds an honest AI tool tier list from your own tested criteria, with who each tier is actually for."
- "Run /ai-tool-tier-list-builder on my details"

**Help style** - hear what this skill does without running it:

- `/ai-tool-tier-list-builder help`
- "What does /ai-tool-tier-list-builder do?"
- "Explain the AI Tool Tier List Builder skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. tools you have tested
2. your criteria and weights
3. audience

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Score each tool only on criteria you tested.
2. Rank into S/A/B with one-line reason per tool.
3. Add best-for and skip-if per tool.
4. Date the list and note prices checked.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user's inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
AI TOOL TIER LIST BUILDER RESULT
Scores: <...>
Tier list with reasons: <...>
Best-for / skip-if: <...>
Date and price note: <...>
```

## Honesty rules

- Never rank a tool you have not tested; mark untested tools separately.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Tested 6 video tools on captions, speed, price. Audience: solo creators.

Output:

```
AI TOOL TIER LIST BUILDER RESULT
Scores: Captions 40%, speed 30%, price 30% (scored from my tests)
Tier list with reasons: S: Tool A (captions flawless). A: Tool B (fast, caption errors). B: Tool C (slow)
Best-for / skip-if: A best for daily posters; skip C if you post daily
Date and price note: Tested Dec 2026; prices checked on vendor pages, may change
```
