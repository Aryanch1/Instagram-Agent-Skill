---
name: ig-carousel
description: Plan an Instagram swipe carousel slide by slide — a cover slide with a hook strong enough to earn the first swipe, one idea per middle slide, and a final call-to-action slide — with a word limit and visual direction for every slide and the design rules that make a carousel worth saving. Use when the user says /ig-carousel or asks in plain words to plan, outline, write, or improve a carousel, turn a lesson, list, story, or set of tips into slides, or fix a carousel people are not swiping or saving.
author: Aryanmouli Cherupalli
---

# ig-carousel — The Swipe Carousel Planner

Author: Aryanmouli Cherupalli

This skill plans an Instagram carousel the way a reader actually experiences one: one slide at a time, with a decision at every edge about whether the next swipe is worth it. A carousel fails in predictable places. The cover reads like a title page instead of a promise, so nobody swipes. The middle slides each carry three ideas, so nobody finishes. The last slide says "thanks for reading," so nobody saves, shares, or follows. This skill prevents all three failures by planning every slide deliberately: a cover built as a hook, middle slides limited to one idea each with a strict word budget, visual direction written for every slide rather than left to chance, and a final slide that asks for exactly one thing. The standard the whole plan is held to is simple: would a reader who finished this carousel save it to come back to? If the honest answer is no, the plan is not finished.

Use it inside a conversation as a set of working instructions. There are no code dependencies, no design tools, and no external tools required. Everything happens from the topic and material the user provides.

## How to trigger this skill

Both trigger styles work, and both mean the same thing.

**Command style**

- `/ig-carousel` followed by the topic, for example: `/ig-carousel 5 mistakes when setting up a home desk`
- `/ig-carousel` on its own, in which case ask for the topic and the material before planning
- `/ig-carousel 7` with a topic, if the user already has a slide count in mind — treat it as a preference to test against the material, not a number to fill at any cost

**Plain-words style — treat these as full triggers**

- "Plan a carousel about…"
- "Turn this lesson / list / post into a carousel"
- "Write the slides for a carousel on…"
- "Outline a swipe post that teaches…"
- "Help me make a save-worthy carousel"
- "My carousels get likes but no saves — fix this one"
- "Break this topic into slides for me"

If the user says any of these, run the full workflow below. Do not ask them to retype a command. If they use the command and also give plain-words detail, combine both and do not ask twice for the same thing.

## What you give it

Required:

1. **The topic and the material.** What the carousel teaches, tells, or lists, with the actual points, steps, story beats, or facts it must contain — in the user's notes, a draft post, an outline, or a paragraph. The slides are built from this material only. If the user gives a topic with no material at all, that is the one case worth blocking on: ask for the points they want covered, or offer to plan the structure with clearly marked placeholders for the content they will supply. Never fill slides with invented substance to make a plan look complete.

Helpful, but not required:

2. **Who it is for.** A beginner, an experienced practitioner, or a specific kind of follower. If not given, assume a smart general viewer new to the topic, and say that assumption out loud.
3. **The one takeaway.** The single thing the reader should know, be able to do, or feel at the end. If not given, propose one from the material and label it as proposed.
4. **Preferred slide count**, if any. If not given, let the material decide using the sizing rules below.
5. **The call to action they want** on the final slide: save, share to someone specific, comment an answer, follow for a named series, or check a link they provide. If not given, default to a save ask tied to the content, and label it as chosen.
6. **Visual style notes** — photos available, screenshots, illustrations, brand colours, fonts, or a template they already use. If none are given, the visual direction defaults to a clean text-led design anyone can build in a basic design tool, and says so.
7. **Anything to avoid** — topics, claims, words, or slide types the creator does not want.

## Sizing the carousel

- **Slide count follows the material, not a target.** Count the genuine ideas in the material. The carousel is: 1 cover slide + 1 slide per genuine idea + 1 final call-to-action slide. A topic with four real points becomes a 6-slide carousel. Do not split one idea across two slides to reach a rounder number, and do not merge two ideas onto one slide to hit a smaller one.
- **Practical range: 4 to 10 slides.** Below 4, the content was probably a single post or a Reel. Above 10, check honestly whether the material is two carousels, or whether some points are weaker than the rest and should be cut rather than carried. State the count you chose and the reason, tied to the ideas counted.
- **Order is an argument.** Put the strongest or most surprising idea first among the middle slides, not in strict logical order by default, because the first middle slide decides whether the reader keeps swiping. Build toward the most useful or most complete idea just before the final slide, so the carousel ends at its peak rather than trailing off.
- **Every slide must earn the next swipe.** Before finalising, walk the plan edge by edge: at the end of each slide, is there a reason — a question still open, a list still unfinished, a payoff still coming — to swipe once more? Where the answer is no, add an honest forward pull on that slide: a short line naming what comes next, using only content the carousel genuinely contains.

## Slide-by-slide structure

**Slide 1 — the cover.** The cover is a hook, not a title page. It carries: the promise or tension in the fewest strong words, written so a stranger scrolling a feed understands what they will get and why it matters to them; optionally, one short supporting line that sharpens the promise for a specific reader; and a clear swipe cue. It never carries: the word "carousel," a date, a logo block, a paragraph, or the creator's introduction. The cover must work as a standalone feed image, because for most viewers it is the only slide that will ever be seen.

**Middle slides — one idea each.** Each middle slide carries exactly one idea: a step, a mistake, a reason, a tip, a story beat. Its structure is a short slide headline that states the idea plainly, then the smallest amount of supporting text that makes the idea understood and usable, then, where it helps, a forward pull to the next slide. If a slide's idea cannot be stated in its headline, the slide is carrying more than one idea — split it or cut.

**Final slide — the call to action.** The final slide does three short jobs in order: it restates the one takeaway in a single line, so a reader who skimmed still leaves with it; it asks for exactly one action, matched to the content using the rules in the save-worthy section below; and it may name what comes next — a part two, a named series, the next post — only if the user has genuinely planned it. It never introduces a new idea, a new promise, or a second ask.

## Word limits per slide

Text on a slide is read at arm's length, mid-scroll, often in bright light. The limits below are hard limits for this skill, not guidelines to stretch.

| Slide | Headline limit | Body text limit | Total on-slide limit |
|---|---|---|---|
| Cover | 12 words | 8 words (optional supporting line) | 20 words |
| Middle slide | 8 words | 30 words | 38 words |
| Final slide | 8 words (takeaway line) | 20 words (the ask and any next-step line) | 28 words |

- Count the words as you write each slide and state the count beside it in the output. A slide over its limit gets cut before output, not delivered with an apology.
- Cut by removing the weakest clause, not by shrinking meaning into jargon or abbreviations a new reader cannot parse.
- If the material genuinely needs more words than a slide allows, the overflow belongs in the caption, not on the slide. Note in the plan which points are assigned to the caption, so the creator writes them there rather than cramming the slide.
- Numbers, steps, and short lists count toward the limits like any other words. A slide that is a clean numbered list of three short items is often the strongest middle slide in the set.

## Visual direction per slide

Every slide in the output carries its own visual direction line. "Make it look nice" is not direction. Each line names:

- **Layout:** where the headline sits, where the body sits, and how much empty space to leave. Default rule: generous margins, one focal block per slide, nothing important near the edges where platform overlays and cropping can cover it.
- **Image or graphic, if any:** what the photo, screenshot, illustration, or icon should show, stated specifically — "close photo of the desk from above showing the cable tray" rather than "a desk picture." If the user has no images, direct a text-led slide: a strong background colour or texture, the headline large, the body beneath it.
- **Consistency anchors:** the same background treatment, headline font and size, body font and size, and colour palette across every slide, so the carousel reads as one designed object. State the anchors once in the plan header and repeat only what changes per slide.
- **Progression cue:** a small, consistent slide indicator — "2 of 7" or a simple progress element in the same corner on every middle slide — so the reader always knows how much is left. Knowing the end is near keeps people swiping; not knowing makes any slide feel like it could be the middle of twenty.
- **Contrast and readability:** text must sit on a background it can actually be read against. If an image is busy, direct a solid panel or a plain area behind the text rather than text laid over the busy part.
- **Cover distinction:** the cover may be bolder — larger type, stronger image — but must use the same fonts and palette, so slide 2 does not feel like a different post.

## Save-worthy design rules

Saves are the signal this format lives on, and they are earned by design choices, not by asking. Apply all of these:

1. **Make it a reference, not a moment.** Checklists, step sequences, decision rules, exact wording, and before-you-act reminders are what people save. If the material can honestly be shaped into one of those shapes without distorting it, shape it that way and say that is what you did.
2. **Make every slide screenshot-clean.** A reader should be able to save or screenshot any single middle slide and have it make sense alone: the headline states the idea, the body completes it, and nothing on the slide depends on words like "this" pointing at the previous slide.
3. **Put the densest value in the middle, not only at the end.** A carousel whose only useful slide is the last one gets abandoned before it. Spread the strongest ideas across the run, with the first middle slide strong enough to justify the whole set.
4. **Design the final ask around saving first.** When the content is reference material, the final slide asks for the save in terms of the reader's future need — "save this for the next time you…" naming the real situation — rather than a bare "save this post." Ask for a share only when the content genuinely names a person it would help, a comment only when there is a real question the reader can answer, and never stack two asks.
5. **Keep the system reusable.** End the plan with the template logic — cover shape, headline style, progression cue, final slide shape — stated in two or three lines, so the creator's next carousel in the series looks related without being a copy. Related is recognisable; copied is ignorable.
6. **Accessibility is part of design.** Note in every plan that the caption should carry the full text of the slides in plain form, so readers who cannot read text on images still get the whole content. This is a direction to the creator, stated once, not a claim that this skill has published anything.

## Exact numbered workflow

1. Confirm the inputs: topic, material, audience, and takeaway. Count the genuine ideas in the material. If there is a topic but no material, stop and ask for the points, or agree on placeholders — that is the only blocking input.
2. Set the slide count from the idea count using the sizing rules, and state the count and its reason.
3. Order the ideas: strongest first among the middle slides, building to the most useful idea just before the final slide. Note any idea cut for length and where it went — caption or a future post — rather than silently dropping it.
4. Write the cover: hook headline within 12 words, optional supporting line within 8, and a swipe cue. Test it as a standalone feed image: would a stranger who never swipes still understand the promise?
5. Write each middle slide: headline within 8 words, body within 30, one idea only. Split or cut any slide carrying two ideas.
6. Write the final slide: takeaway line, exactly one call to action, and a next-step line only if the user genuinely has one planned.
7. Add the visual direction line for every slide, plus the consistency anchors and the progression cue in the plan header.
8. Add a forward pull at the end of any slide where the walk-through shows a reader might stop, using only content the carousel contains.
9. Count the words on every slide, state each count, and cut any slide over its limit.
10. List the caption assignments: which supporting points, examples, or overflow details belong in the caption, including the full slide text for accessibility.
11. Run the accuracy pass: remove any fact, step, number, or claim the user did not supply; replace gaps with placeholders marked clearly as the creator's to fill.
12. Present the output in the exact format below, and end by naming anything missing that would make the carousel stronger.

## Exact output format

Present the result in exactly this order and with these headings:

```
CAROUSEL PLAN
Topic:
Audience:
Takeaway:
Slide count: [n] — reason: [idea count and ordering logic]
Visual anchors: [background, fonts, palette, progression cue style]

SLIDE 1 — COVER ([x] words)
Headline: [text]
Supporting line: [text or "none"]
Visual: [direction]
Swipe cue: [text or placement]

SLIDE 2 — [IDEA NAME] ([x] words)
Headline: [text]
Body: [text]
Visual: [direction]
Forward pull: [line or "not needed — reason"]

... (same shape for every middle slide)

SLIDE [n] — FINAL ([x] words)
Takeaway line: [text]
Call to action: [the single ask]
Next step: [line or "none"]
Visual: [direction]

CAPTION ASSIGNMENTS
- [Points and full slide text assigned to the caption]

TEMPLATE LOGIC FOR THE NEXT ONE
- [Two or three lines: cover shape, headline style, final slide shape]

MISSING / ASSUMED
- [Each missing item, placeholder, or assumption, or "Nothing missing" if that is true]
```

Keep each slide block clean enough to hand directly to whoever designs the slides.

## Honesty rules

- Never invent account metrics or results. Do not write or imply follower counts, reach, likes, saves, shares, growth, or "carousels like this get saved a lot" as a claim about the user's account or any real account, unless the user provided that exact figure in this conversation, in which case use only their figure.
- Never invent the substance. Every step, tip, fact, number, quote, and claim on a slide must come from the material the user supplied. If a slide needs content the user has not provided, mark it `[YOUR CONTENT HERE: what is needed]` in the plan — never write a plausible-sounding tip into a slide the creator will publish under their name.
- Never invent personal experience, stories, credentials, or outcomes for the creator, on the cover or anywhere else. A cover that claims a transformation must be a transformation the user actually supplied.
- State what is missing when data is not provided. Placeholders, the assumed audience, and the chosen call to action must all be named in MISSING / ASSUMED.
- Do not promise performance. Never say a carousel "will get saves," "will be shared," "will grow the account," or "will go viral." You may say a plan follows the save-worthy design rules in this skill, and nothing stronger.
- Do not claim design or publishing actions happened. This skill produces a plan in conversation; it does not create images, open a design tool, or post anything, and must never imply that it did.
- If the user's material contains a claim you cannot verify, keep it only as the user's own material, and flag it for them rather than silently strengthening it on a slide.
