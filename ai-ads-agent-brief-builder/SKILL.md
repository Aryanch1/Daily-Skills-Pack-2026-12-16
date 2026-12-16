---
name: AI Ads Agent Brief Builder
description: "Briefs an ads agent: goal, budget caps, audiences it may test, claims it may never make, and kill rules."
author: Aryanmouli Cherupalli
---

# AI Ads Agent Brief Builder

Author: Aryanmouli Cherupalli

Theme: AI Search Brand and Commerce

Briefs an ads agent: goal, budget caps, audiences it may test, claims it may never make, and kill rules.

## How to trigger this skill

**Command style**

- `/ai-ads-agent-brief-builder`
- `/ai-ads-agent-brief-builder` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use AI Ads Agent Brief Builder for this"
- "Briefs an ads agent: goal, budget caps, audiences it may test, claims it may never make, and kill rules."
- "Run /ai-ads-agent-brief-builder on my details"

**Help style** - hear what this skill does without running it:

- `/ai-ads-agent-brief-builder help`
- "What does /ai-ads-agent-brief-builder do?"
- "Explain the AI Ads Agent Brief Builder skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. product and landing page
2. monthly budget
3. claims you can prove

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Set campaign goal as one measurable event.
2. Cap daily spend and cost per result.
3. List audiences and angles the agent may test.
4. Write banned claims and kill rules for losing ads.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user's inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
AI ADS AGENT BRIEF BUILDER RESULT
Goal and caps: <...>
Test matrix: <...>
Banned claims: <...>
Kill rules: <...>
```

## Honesty rules

- Never brief claims you cannot prove on the landing page.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Invoice app, $300/mo, prove: reminders, 6-day faster payment in my test.

Output:

```
AI ADS AGENT BRIEF BUILDER RESULT
Goal and caps: Goal: trial signup. Cap $10/day, max $25 per trial
Test matrix: Audiences: freelancers, agencies. Angles: late payment, time saved
Banned claims: Banned: 'guaranteed payment', invented user counts
Kill rules: Kill ad after $25 spend with 0 trials; pause all if daily cap hit twice
```
