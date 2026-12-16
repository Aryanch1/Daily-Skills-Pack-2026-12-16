---
name: Multimodal Post Remix Planner
description: "Remixes one strong post into video, carousel, audio note, and text thread without repeating the same words."
author: Aryanmouli Cherupalli
---

# Multimodal Post Remix Planner

Author: Aryanmouli Cherupalli

Theme: AI Video and Multimodal Creator

Remixes one strong post into video, carousel, audio note, and text thread without repeating the same words.

## How to trigger this skill

**Command style**

- `/multimodal-post-remix-planner`
- `/multimodal-post-remix-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Multimodal Post Remix Planner for this"
- "Remixes one strong post into video, carousel, audio note, and text thread without repeating the same words."
- "Run /multimodal-post-remix-planner on my details"

**Help style** - hear what this skill does without running it:

- `/multimodal-post-remix-planner help`
- "What does /multimodal-post-remix-planner do?"
- "Explain the Multimodal Post Remix Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. original post text
2. best-performing line
3. platforms to cover

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Extract the core claim and one proof point.
2. Assign each format a different job: video shows, carousel lists, audio confesses, thread argues.
3. Write the opening line for each format.
4. Schedule order so formats support, not cannibalise, each other.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user's inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
MULTIMODAL POST REMIX PLANNER RESULT
Core claim and proof: <...>
Format jobs: <...>
Opening lines: <...>
Posting order: <...>
```

## Honesty rules

- Never present remixed AI content as a new original experience.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Post: 'I automated my invoices and got paid faster.' Proof: 6 days faster.

Output:

```
MULTIMODAL POST REMIX PLANNER RESULT
Core claim and proof: Claim: automation beats chasing. Proof: paid 6 days faster in my test
Format jobs: Video demo, carousel 5 steps, audio story, thread argument
Opening lines: Video: 'Stop chasing invoices.' Carousel: '5 taps...' Audio: 'I hated chasing...' Thread: 'Chasing is a system failure.'
Posting order: Thread day 1, video day 2, carousel day 4, audio day 6
```
