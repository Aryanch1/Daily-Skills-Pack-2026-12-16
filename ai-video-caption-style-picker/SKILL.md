---
name: AI Video Caption Style Picker
description: "Picks caption style, size, placement, and word-by-word timing for short video that stays readable on a phone."
author: Aryanmouli Cherupalli
---

# AI Video Caption Style Picker

Author: Aryanmouli Cherupalli

Theme: AI Video and Multimodal Creator

Picks caption style, size, placement, and word-by-word timing for short video that stays readable on a phone.

## How to trigger this skill

**Command style**

- `/ai-video-caption-style-picker`
- `/ai-video-caption-style-picker` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use AI Video Caption Style Picker for this"
- "Picks caption style, size, placement, and word-by-word timing for short video that stays readable on a phone."
- "Run /ai-video-caption-style-picker on my details"

**Help style** - hear what this skill does without running it:

- `/ai-video-caption-style-picker help`
- "What does /ai-video-caption-style-picker do?"
- "Explain the AI Video Caption Style Picker skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. platform
2. video style (talking head, demo, faceless)
3. brand colours

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Choose caption mode: word-pop, line, or karaoke by speaking speed.
2. Set size and safe-zone placement above platform buttons.
3. Pick highlight colour with contrast check on bright scenes.
4. Write rules for numbers, names, and long words.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user's inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
AI VIDEO CAPTION STYLE PICKER RESULT
Caption mode and timing: <...>
Size and placement: <...>
Colour and contrast: <...>
Special-word rules: <...>
```

## Honesty rules

- Never recommend captions covering faces or platform buttons; readability beats style.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Reels, fast talking head, brand teal.

Output:

```
AI VIDEO CAPTION STYLE PICKER RESULT
Caption mode and timing: Word-pop, 3 words max on screen, highlight current word
Size and placement: Large bold, lower third above caption/button zone, stroke outline
Colour and contrast: White text, teal highlight only on dark scenes; yellow highlight on bright scenes for contrast
Special-word rules: Numbers as digits; names capitalised; long words on their own line
```
