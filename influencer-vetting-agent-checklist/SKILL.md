---
name: Influencer Vetting Agent Checklist
description: "Checklist for vetting creators with agent help: audience fit, fake engagement signals, brand safety, past sponsors."
author: Aryanmouli Cherupalli
---

# Influencer Vetting Agent Checklist

Author: Aryanmouli Cherupalli

Theme: AI Search Brand and Commerce

Checklist for vetting creators with agent help: audience fit, fake engagement signals, brand safety, past sponsors.

## How to trigger this skill

**Command style**

- `/influencer-vetting-agent-checklist`
- `/influencer-vetting-agent-checklist` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Influencer Vetting Agent Checklist for this"
- "Checklist for vetting creators with agent help: audience fit, fake engagement signals, brand safety, past sponsors."
- "Run /influencer-vetting-agent-checklist on my details"

**Help style** - hear what this skill does without running it:

- `/influencer-vetting-agent-checklist help`
- "What does /influencer-vetting-agent-checklist do?"
- "Explain the Influencer Vetting Agent Checklist skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. campaign goal
2. creator list
3. budget range

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Score audience fit from demographics the creator shares.
2. Flag fake-engagement signals: comment quality, growth spikes.
3. Review past sponsors for conflicts and disclosure habits.
4. Rank shortlist with one risk note each.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user's inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
INFLUENCER VETTING AGENT CHECKLIST RESULT
Fit scores: <...>
Fake-engagement flags: <...>
Sponsor history: <...>
Shortlist with risks: <...>
```

## Honesty rules

- Use only public or creator-shared data; never accuse a creator of fraud on signals alone.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Goal: freelancer tool signups. 5 creators, $200-500 each.

Output:

```
INFLUENCER VETTING AGENT CHECKLIST RESULT
Fit scores: Fit: % freelancers, geography, language per creator
Fake-engagement flags: Flag: generic comments, sudden follower jumps (verify before judging)
Sponsor history: Check competing invoice tools promoted in last 90 days; disclosure present?
Shortlist with risks: Rank 1-5 with risk note, e.g. 'great fit, posts irregularly'
```
