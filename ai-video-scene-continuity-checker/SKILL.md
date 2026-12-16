---
name: AI Video Scene Continuity Checker
description: "Checks AI-generated scenes for continuity breaks: same character, clothes, props, light, and screen direction."
author: Aryanmouli Cherupalli
---

# AI Video Scene Continuity Checker

Author: Aryanmouli Cherupalli

Theme: AI Video and Multimodal Creator

Checks AI-generated scenes for continuity breaks: same character, clothes, props, light, and screen direction.

## How to trigger this skill

**Command style**

- `/ai-video-scene-continuity-checker`
- `/ai-video-scene-continuity-checker` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use AI Video Scene Continuity Checker for this"
- "Checks AI-generated scenes for continuity breaks: same character, clothes, props, light, and screen direction."
- "Run /ai-video-scene-continuity-checker on my details"

**Help style** - hear what this skill does without running it:

- `/ai-video-scene-continuity-checker help`
- "What does /ai-video-scene-continuity-checker do?"
- "Explain the AI Video Scene Continuity Checker skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. scene list or prompts
2. character description
3. props that must persist

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Build a continuity sheet: character, outfit, props, palette, light direction.
2. Check each scene against the sheet line by line.
3. Flag breaks as fix-in-prompt or fix-in-edit.
4. Rewrite the prompt line that caused each break.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user's inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
AI VIDEO SCENE CONTINUITY CHECKER RESULT
Continuity sheet: <...>
Breaks found: <...>
Prompt fixes: <...>
```

## Honesty rules

- Judge only scenes described; never claim to have watched footage you were not given.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Scenes: woman in red jacket at market, then cafe, then home. Prop: yellow bag.

Output:

```
AI VIDEO SCENE CONTINUITY CHECKER RESULT
Continuity sheet: Character: woman, red jacket, yellow bag. Light: morning left. Palette: warm
Breaks found: Scene 3 prompt says blue coat (break); bag missing in scene 2 (break)
Prompt fixes: Scene 3: change to red jacket. Scene 2: add 'yellow bag on shoulder'
```
