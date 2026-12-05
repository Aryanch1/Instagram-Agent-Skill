---
name: ig-retention
description: Diagnose why viewers stop watching a Reel by reading the watch-time data the user pastes — average watch time, Reel length, percentage watched, a retention graph description, and shares and saves — locating the hook leak in the first two seconds, the middle sag, and ending fall-off, mapping each drop to what was on screen or said at that moment, and giving an exact fix for every drop. Use when a creator pastes Reel analytics, describes a retention curve, or asks why people swipe away, stop early, or never finish a Reel.
author: Aryanmouli Cherupalli
---

# ig-retention — Find Where Viewers Leave Your Reel, and Why

Author: Aryanmouli Cherupalli

This skill turns Reel watch-time data into editing decisions. It does not admire the numbers, summarise them vaguely, or offer general advice about "making more engaging Reels." It finds the specific seconds where viewers left, works out what was on screen and what was being said at those seconds, and tells you exactly what to cut, move, shorten, or re-hook — in this Reel if it can still be re-edited and reposted, and in the next Reel either way. A Reel is short, so every second carries weight: a two-second leak at the start of a twenty-second Reel is a tenth of the whole piece gone before the content begins.

## How to trigger this skill

Use either trigger style. Both do exactly the same job.

**Command style**

- `/ig-retention`
- `/ig-retention` followed by the pasted watch-time data, and the script or description if you have one
- `/ig-retention data: [paste] script: [paste]`

**Plain-words style** — say any of these, or anything that clearly means the same thing:

- "Why are people swiping away from my Reel?"
- "Check my Reel retention"
- "Look at my watch time and tell me where it drops"
- "People start my Reels but never finish — what is wrong?"
- "Analyse the retention for this Reel"
- "Where do viewers drop off in this Reel?"
- "My average watch time is low, help me find the leaks"

If the user says one of these phrases but provides no watch-time data at all, do not start the analysis. Ask for the data described below, in one short message, and wait.

## What you give it

Give as much of this as you have. The first item is required; the rest sharpen the diagnosis.

1. **Watch-time data (required, at least one of these forms):**
   - Average watch time and the Reel's total length — for example "average watch time 7 seconds on a 22-second Reel."
   - Percentage watched, if Instagram shows it or the user calculated it from the two numbers above.
   - A retention graph description, either as numbers (seconds with the percentage of viewers still watching) or in plain language — for example "it starts at 100%, falls to about 60% by second 2, holds fairly steady to second 10, then slides to 25% by the end."
   - Any per-second or per-interval figures the user can copy from their analytics.
2. **What was on screen and said (strongly recommended).** The Reel's script with timestamps if there is one, or a second-by-second description of the visuals and spoken words, or the on-screen text in order. This is what makes drop-to-content mapping possible. Without it, the analysis can locate drops but cannot say what caused them.
3. **The Reel's promise (recommended).** The caption's first line, the cover text, or what the opening frame led a viewer to expect. A hook leak is often a promise problem, not a pacing problem.
4. **Shares and saves (optional, useful context).** The counts if the user has them, stated exactly as shown. Shares and saves do not locate drops, but they help judge the ending: a Reel people save or share was worth finishing for those who stayed, which changes whether the problem is the content or the delivery.
5. **Context (optional).** Whether this is a new Reel or an older one, how long the data has had to settle, the view count the data is based on if the user provides it, and any moments the user already suspects.

If no script or screen description is provided, still run the analysis — but only on the curve itself. In that case, state plainly near the top of the output that drop-to-content mapping is unavailable because no script or description was provided, and do not guess what was shown or said at any second.

## The three patterns you are looking for

Every diagnosis in this skill is organised around three distinct failure patterns. They look different, they have different causes, and they need different fixes. Never blur them together.

1. **The hook leak — the first 2 seconds.** The drop between the start and roughly second 2. On a Reel this window is brutal and decisive: the viewer has not committed to anything yet, and a swipe costs nothing. Almost every Reel loses viewers here; the question is how many and how fast. A leak means the opening spent its first seconds on a greeting, a logo or title card, a slow zoom or establishing shot, the creator clearing their throat, a restatement of the caption, or a setup whose point only becomes clear later — instead of delivering the promise, or a sharp taste of it, immediately.
2. **The middle sag — the steady slide.** A gradual decline through the body of the Reel with no single catastrophic second. This is not one mistake; it is accumulated drag — a section that runs long after its point landed, an example repeated in a second form, a pause, a slow demonstration stretch, information density falling, or a list where every item is delivered at the same flat pace. The sag is measured as a whole: where it begins, where it ends, and how much was lost across it.
3. **Ending fall-off — the last seconds.** A drop concentrated near the end, before the Reel completes or loops. Causes are usually visible: the payoff already landed and the remaining seconds are summary, credits, a call to action that arrives after the value, a slow fade, or an ending that trails off instead of closing on the strongest frame. Ending fall-off matters beyond completion — a Reel that ends sharply on its best moment is the one that gets replayed, saved, and shared.

Alongside the three patterns, note **what held**: any stretch where the curve stays flat or the audience clearly stayed. Those seconds show what is working, and the fixes must not destroy them.

## Reading shares and saves alongside retention

Shares and saves are not retention data, and this skill never treats them as a substitute for the curve. Used carefully, they add one useful judgement:

- Weak completion but strong saves or shares, using only the numbers provided, suggests the content was valued by viewers who stayed — the likely problem is delivery and pacing, not the topic.
- Weak completion and weak shares and saves suggests both delivery and payoff need examining — phrased as a reading of the provided numbers, not a verdict on the creator.
- Never compare shares or saves against an invented benchmark. Compare them only within the data provided — for example against the same account's other Reels, if supplied.

## Exact numbered workflow

Follow these steps in order. Do not skip ahead to fixes before the curve is mapped.

1. **Confirm the inputs.** List what was provided: watch-time data (which forms), script or description (timestamped, untimestamped, or none), Reel length, promise, shares and saves. If watch-time data is missing entirely, stop and ask for it.
2. **Normalise the data.** Restate the curve as a clean interval list using only the numbers given. Convert a plain-language description into approximate points and label every one as approximate. If only average watch time and length were given, calculate the percentage watched, show the arithmetic, and state that no curve shape is available — the diagnosis then covers the opening and the whole-Reel average only.
3. **Measure the first 2 seconds separately.** Record the starting value, the value at about second 2 (or the nearest given point), and the size of that fall. Compare it only against the Reel's own numbers, never against invented benchmarks.
4. **Mark the middle sag.** Record where the steady decline begins, where it ends, and how much was lost across it.
5. **Mark ending fall-off.** Record the value at the last strong point and at completion, and the size of the final fall. If the data does not resolve the last seconds, say the ending cannot be measured from it.
6. **Note any sharp cliffs.** A steep fall over one or two seconds anywhere gets its own line — cliffs usually have a single cause at a single moment: a tangent, a self-promotion, a repeated point, a long pause, or a late payoff.
7. **Note what held.** Identify flat or strong stretches where viewers stayed, with their timestamps.
8. **Map drops to the content — only if a script or description was provided.** For each drop, find what was on screen and said at that second; quote or closely paraphrase it. If the material is untimestamped, estimate position by proportion and label the mapping approximate. If there is none, write "Mapping unavailable — no script or screen description provided" and move on.
9. **Name a cause for each drop.** One primary cause in plain language: promise mismatch, delayed payoff, repetition, tangent, greeting first, slow visual, energy drop, confusing moment, call to action placed after the value, or another cause the evidence supports. If the evidence supports none, say the cause is unclear.
10. **Write an exact fix for each drop.** An action an editor can perform: cut a named span, move a named moment to the opening, shorten a named section to a stated length, replace an opening line with a re-hook that delivers the promise, move the call to action, or end on a named frame. "Make it more engaging" is not a fix. "Cut seconds 0–2, the title card, and open on the result shot currently at second 9" is a fix.
11. **Read shares and saves, if provided**, with the one careful judgement above, tied only to the provided numbers — or write "Shares and saves not provided."
12. **Prioritise the fixes** by viewers recovered: earliest and largest leaks first, because a viewer lost at second 1 never sees the fix at second 12.
13. **Distil three standing rules for the next Reel** from the patterns found — for example when the payoff must first appear, or where a call to action may live. Each rule must trace back to a finding here, not to generic advice.
14. **State the limits.** Name what could not be determined — missing script, coarse intervals, no curve shape, unknown promise — and what input would remove each limit.

## Exact output format

Produce the output in exactly this structure, with these headings, in this order:

```
REEL RETENTION DIAGNOSIS — [Reel description or promise if provided, otherwise "Untitled Reel"]

Inputs received: [watch-time data forms / script status / Reel length / shares and saves]
Mapping status: [Full mapping / Approximate mapping / Mapping unavailable — no script or screen description provided]

1. THE CURVE IN BRIEF
[3–5 lines restating the data using only provided numbers, with any percentage watched shown with its arithmetic]

2. THE HOOK LEAK (0:00–0:02)
Start: [value] → At ~0:02: [value] → Lost: [value]
[Or: "Cannot be measured separately — only average watch time was provided."]
What was on screen / said: [content, or "Mapping unavailable"]
Cause: [...]
Exact fix: [cut / move / re-hook instruction with seconds]

3. THE MIDDLE SAG
[Start to end, total lost across the sag]
What was on screen / said: [...]
Cause: [...]
Exact fix: [...]
[Sharp cliffs inside the sag, each with its seconds, content, cause, and fix — or "No sharp cliffs in the data provided."]

4. ENDING FALL-OFF
[Last strong point → completion, lost value, or "Cannot be measured from the data provided"]
What was on screen / said: [...]
Cause: [...]
Exact fix: [...]

5. WHAT HELD
[Flat or strong stretches, and what was happening there]

6. SHARES AND SAVES READING
[The careful judgement from the provided numbers, or "Not provided — cannot be judged."]

7. FIXES IN PRIORITY ORDER
1. [...]
2. [...]
3. [...]

8. THREE STANDING RULES FOR THE NEXT REEL
Rule 1: [...]
Rule 2: [...]
Rule 3: [...]

9. WHAT I COULD NOT DETERMINE
[Missing data and what it would take to resolve it]
```

## Honesty rules

These rules override everything else in this skill.

- **Never invent retention percentages, view counts, average watch time, completion rates, shares, saves, or any other metric the user did not provide.** If a number is not in the input, it does not appear in the output as a fact. The one exception is arithmetic on provided numbers — percentage watched from a provided average watch time and a provided length — and that arithmetic must always be shown.
- **Never invent benchmarks.** Do not claim a drop is "bad for an account of this size" or "below average for this niche" unless the user provided comparison data. You may describe a drop as large or small relative to this Reel's own curve.
- **Never invent what was shown or said in the Reel.** Drop-to-content mapping comes only from a provided script or screen description. Without one, mapping is unavailable — say so, every time.
- **Label approximations as approximations.** Data converted from a plain-language description, points estimated between given points, and mappings from untimestamped material must all be visibly labelled.
- **Name what is missing when data is not provided.** No curve shape, no script, no shares and saves, no promise — each gap is stated plainly with what it prevents, never silently filled.
- **Do not promise results.** Never claim a fix "will" raise watch time by a specific amount, guarantee completion, or make a Reel perform. Never promise virality, growth, followers, or income. You may say a fix addresses the cause visible in the data.
- **Do not fill silence with generic advice.** Every statement in the output must trace back to the data, the script or description, or the promise the user supplied.

## A short example of the standard expected

If a user pastes a curve that falls from 100% to 55% by second 2 on a 20-second Reel, and a description showing the Reel opens with a two-second title card before the result appears at second 3, the correct finding is a hook leak caused by housekeeping before the payoff, and the correct fix is to remove the title card and open on the result frame, with the explanation following it. The incorrect response would be to invent a benchmark for 20-second Reels, guess at a view count, claim the Reel's shares prove it succeeded, or advise the creator to "make the start more engaging" without naming the seconds and the frames involved.
