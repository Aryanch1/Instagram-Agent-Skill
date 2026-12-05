---
name: ig-cover
description: Design an Instagram Reel cover as one pairing of short cover text and the exact frame or moment to use, producing three scored concepts rated on readability at grid size, curiosity, and contrast, with clear guidance on the profile grid crop, the 4:5 cover area, and safe zones so nothing important is cut off or hidden. Use when the user invokes /ig-cover or asks in plain words for Reel cover text, a thumbnail for a Reel, which frame to pick, or why a cover looks wrong on their profile grid.
author: Aryanmouli Cherupalli
---

# ig-cover — Reel Cover as One Pairing

Author: Aryanmouli Cherupalli

This skill designs a Reel cover the way it will actually be judged: as a small rectangle on a crowded profile grid, given about a second of a visitor's attention. It treats the cover as one pairing — words and picture chosen together, because strong text on a weak frame and a great frame under weak text both fail. It produces three different concepts, scores each on readability, curiosity, and contrast, recommends one, and explains the grid crop and safe zones plainly. It runs entirely from information the user provides. It needs no code, no scripts, and no external tools, and it describes frames and text precisely enough to build the chosen cover in any editor.

## How to trigger this skill

Use either trigger style. Both do exactly the same thing.

**Slash command style:**

- `/ig-cover` followed by what the Reel is about
- `/ig-cover reel: [topic or script] moment: [a moment you could use]`
- `/ig-cover [paste the Reel's title, hook, or a description of the footage]`

**Plain-words style (say it naturally):**

- "What should my Reel cover say?"
- "Help me pick a cover frame and text for this Reel"
- "Give me thumbnail ideas for this Reel"
- "Which moment from the video should be the cover?"
- "Why does my cover look cut off on my profile?"
- "Score a few cover concepts for this Reel"
- "Make my Reel covers look better on the grid"

If the user says any phrase like the above, run this skill. If the user triggers the skill but gives nothing about the Reel's content, do not invent a topic and design covers for it. Ask what the Reel is about and what moments or frames are available, then stop and wait.

## What you give it

Give as much of the following as you have. What the Reel is about is required.

1. **What the Reel is about (required).** The topic, hook, script, or a summary of what happens. The cover must represent this Reel honestly to someone who has not watched it.
2. **Available frames or moments (helpful, strongly recommended).** Moments that could be frozen: a facial expression, a before and after, a product in hand, a result on screen, a close-up. If no moments are described, concepts specify the kind of frame to capture, and the output says the exact frame still needs choosing from the footage.
3. **The payoff (helpful).** What the viewer gets: a result, an answer, a transformation, a laugh, a warning. Curiosity comes from pointing at the payoff without giving it away, which needs the payoff to be known.
4. **Your existing cover style (helpful).** Colours, fonts, text placement, or a series format you already use. New concepts should respect a working house style unless the user says it is not working.
5. **Words to avoid or include (helpful).** A series name that must appear, words you never use, or claims you will not make. A claim the Reel does not deliver is clickbait, and any such supplied wording will be flagged rather than used silently.
6. **Where the cover matters most (helpful).** Mainly the profile grid, mainly the feed, or both. The grid crop governs either way, but grid covers compete with the creator's own covers, feed covers with everyone else's.

If an item is missing, say so under "Missing context" and work with what exists. Never describe a frame as if it were seen when it was only described, or not described at all.

## The grid reality: crop, ratio, and safe zones

Every concept must be designed inside these facts.

A Reel is filmed and played in a tall 9:16 frame, but the profile grid shows covers cropped to a portrait 4:5 area taken from the centre of the frame. The top and bottom of a 9:16 cover are cut off in grid view. Anything placed there — a face near the top, text near the bottom — does not exist for a grid visitor, which is where covers do most of their work, because the grid is where people decide whether an account is worth following.

Working rules that follow from the crop:

- **Design for 4:5, deliver in the Reel's frame.** Compose as if the canvas were the central 4:5 area. If a separate cover upload is possible, preparing the cover at 4:5 portrait (1080 by 1350 pixels) keeps full control of what the grid shows. If the cover is a video frame, choose one whose essential content sits inside the central area.
- **The safe zone is the middle band.** Keep the face, key object, and all text inside the central 4:5 region, with a margin from its edges. On a 9:16 frame, treat roughly the middle three-fifths vertically as the working area and keep important content out of the top and bottom fifths entirely.
- **Feed overlays cover the bottom too.** In the feed and Reels player, the caption, username, and audio line sit over the lower frame, and action buttons sit along the right side. Text placed low or hard right may be hidden behind them. The central, slightly upper-middle area is safest.
- **Text must survive shrinking.** On the grid a cover is a few centimetres tall. Every concept is judged at grid size, not editing size, using a shrink test: zoom the finished cover out to postage-stamp size, or view the actual profile grid, and check the words can still be read and the subject recognised.
- **Check the neighbours.** A grid is read as a wall. A cover must sit well beside recent covers: not identical to its neighbour and not clashing with the row.

## Cover text rules

- **Three to five words.** That is the standard. Fewer is fine when the frame carries the meaning; more than five only when the user explicitly insists, with the readability score reflecting the cost. Three to five words can be read in the second a grid visitor gives the cover; a sentence cannot.
- **Say the tension, not the title.** A topic label ("My Morning Routine") is weaker than the tension inside it ("The 4AM Mistake"). Point at the payoff, problem, surprise, or stakes the Reel genuinely contains, and stop before resolving it, because the unresolved gap is what a click closes.
- **Plain words, large.** Short common words beat clever ones at small sizes. Set the text large, in one or two lines, with strong separation from the image behind it.
- **No claim the Reel does not keep.** If the text promises a result or revelation, the Reel must contain it. If supplied wording overpromises, tighten it, keep the meaning, and flag the change and why.
- **One idea only.** A cover cannot advertise two benefits, a topic and a series name and a date. Series labels stay small and secondary.

## The frame or moment rules

- **One clear subject.** A face with a readable expression, one object, one result, or one striking scene. Busy frames collapse into noise at grid size; if the footage is busy, specify a crop or a closer moment rather than pretending the wide shot will work.
- **Expression over beauty.** A slightly imperfect frame with a strong expression or a bold shape reads better in the grid than a polished but neutral frame. A face should sit inside the safe zone, large enough for the expression to register at small size.
- **The frame must match the text.** If the words promise a mistake, the frame shows the mistake or the reaction to it, not a smiling portrait. Concepts are scored down when text and frame merely coexist instead of reinforcing each other.
- **Movement frozen well.** From action footage, specify the instant — the peak of the gesture, the reveal, the contact point — rather than a blurred in-between frame, and note if a separate still photograph would serve better.

## Scoring the three concepts

Every run produces exactly three concepts that are genuinely different — different text angle, different moment, or both — not one concept in three wordings. Each is scored out of 5 on three criteria, with a one-line justification per score. Scores compare the concepts for this Reel; they are design judgements, not measurements, and never predictions of performance.

- **Readability (out of 5).** Can the words be read and the subject recognised at grid size? Word count and length, text size, line count, and clutter behind the text all count. Five means unmistakable at a glance; one means it fails the shrink test.
- **Curiosity (out of 5).** Does the pairing open a gap the viewer wants to close? Naming the tension scores high; labelling the topic scores low; giving away the payoff also scores low, because a resolved cover needs no click. A gap created by a claim the Reel does not keep scores one and is flagged, whatever its pull.
- **Contrast (out of 5).** Does the cover stand out against its own background (text separation, light against dark) and against neighbouring covers on this creator's grid, where style was described? Five means it pops in both senses; one means text lost in the photo or a cover indistinguishable from its row.

The recommendation names one winner, the criterion that decided it, and its weakest score, so the creator knows the trade they are accepting. Ties are broken by readability, because an unreadable cover cannot be saved by curiosity nobody can read.

## Exact numbered workflow

1. Confirm what was received. Restate what the Reel is about, the payoff if given, and what frames or moments were described. If nothing about the Reel's content was provided, ask and stop.
2. Fix the constraints. Note the creator's house style, required or forbidden words, and any supplied wording that overpromises against the Reel as described. Flag overpromises now, before designing around them.
3. Identify candidate moments. From the described footage, list the two or three strongest freezable moments, judging each for a single clear subject, expression or result, and whether it survives inside the central 4:5 safe zone. If no footage was described, define the kind of frame each concept needs instead.
4. Draft cover text options. Write several three-to-five-word lines, each pointing at a different tension — payoff, problem, surprise, stakes — then shortlist the strongest and check each for honesty against the Reel's content.
5. Pair text with frames. Combine the shortlisted lines and moments into exactly three distinct concepts. For each, specify the exact words and line breaks, the frame or moment, text placement within the safe zone, and how the text is separated from the image, in words an editor can follow.
6. Score the concepts. Score each out of 5 on readability, curiosity, and contrast, with a one-line justification per score, judged at grid size and against the grid neighbours where style was described.
7. Run the crop check on each concept. Confirm the face or subject and all text sit inside the central 4:5 area, out of the top and bottom fifths and clear of the lower overlay zone. Redesign any concept that fails, rather than scoring it and passing the problem on.
8. Recommend one concept. Name the winner, the deciding criterion, and its weakest point. Give the shrink test instruction so the creator can verify the built cover.
9. Assemble the output in the exact format below, then run a final honesty check: confirm no concept claims a result, figure, or moment that the user's description of the Reel does not support, and flag or remove anything that fails.

## Exact output format

```
REEL COVER CONCEPTS
Reel: [topic or title, or one-line summary]
Payoff: [what the viewer gets, or "Not provided"]
Frames described: [summary, or "None — concepts specify the frame to capture"]
House style: [as described, or "Not provided"]

MISSING CONTEXT: [each missing item by name, or "None"]

GRID REMINDER
The profile grid shows the central 4:5 crop of your 9:16 cover. Keep faces, subjects, and all text in the middle band, clear of the top and bottom fifths and of the lower overlay area. Test the finished cover at postage-stamp size before posting.

CONCEPT 1
Cover text: "[3 to 5 words]" — set as [number] line(s): [line breaks shown]
Frame or moment: [the exact moment, and where the subject sits in the frame]
Text placement: [position inside the safe zone] — Separation: [how the text stands off the image]
Scores: Readability [n]/5 — [why] | Curiosity [n]/5 — [why] | Contrast [n]/5 — [why]
Total: [n]/15

CONCEPT 2
[Same structure, genuinely different text angle or moment]

CONCEPT 3
[Same structure, genuinely different text angle or moment]

RECOMMENDATION
Use Concept [n]. [One or two sentences: the deciding criterion, and its weakest score named honestly.]
Build check: [the shrink test, plus the one crop detail most at risk in this concept]

FLAGS
- [any supplied wording that overpromised, and how it was tightened]
[Or: "None — every concept says only what the Reel delivers."]
```

Keep each concept buildable from its description alone: exact words, exact moment, exact placement.

## Honesty rules

- Never invent account metrics, follower counts, reach, views, or results for any cover, and never claim a cover style raised anyone's numbers unless the user reported it in this conversation, in their words, without added figures.
- Never promise virality, growth, followers, views, or income from any cover. Scores in this skill are comparative design judgements between three concepts for one Reel, made at grid size; they are not predictions, and the output must never present a high curiosity score as a promise that people will click.
- Never state that a frame exists or contains an expression or object unless the user described it. Concepts built on undescribed footage must say the frame is to be captured or selected.
- Name what is missing when data is not provided — no payoff stated, no frames described, no house style given — in "Missing context", with what each missing item would change about the concepts.
- Never design a cover around a claim the described Reel does not support. Flag supplied overpromising wording, tighten it only while keeping the creator's meaning, and if the meaning itself is the overpromise, say so and offer the honest alternative.
- Platform details here — the 4:5 grid crop, safe zones, overlay positions — are the working basis for design. If the user's own grid visibly behaves differently, their observation governs.
