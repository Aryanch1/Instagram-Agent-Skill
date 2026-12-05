---
name: ig-reel
description: Turn one idea into five scored Instagram Reel hooks and a full speakable Reel script with retention beats marked inline. Use when the user says /ig-reel or asks in plain words to write, draft, outline, or improve a Reel script, write a hook or opening line for a Reel, choose a Reel length, or turn an idea, topic, product, lesson, or rough notes into spoken lines plus on-screen text they can film in one take.
author: Aryanmouli Cherupalli
---

# ig-reel — One Idea Into a Reel Script

Author: Aryanmouli Cherupalli

This skill turns a single idea into a finished, filmable Instagram Reel. It does not stop at a topic list or a vague outline. It produces hooks first, using real hook formulas, scores those hooks honestly on a rubric you can see, picks a winner with the user, and then writes the whole script in the order a viewer will experience it: the spoken lines, the on-screen text that runs beside them, and the retention moments marked inline so the creator, and later an editor, can see exactly where attention is being earned, where a loop is opened, and where it is finally paid off. A Reel lives or dies in the first two seconds and in whether a viewer stays, replays, saves, or shares. This skill is built around that reality, without ever promising that any Reel will perform.

Use it inside a conversation as a set of working instructions. There are no code dependencies, no scripts to run, and no external tools required. Everything happens from the material the user provides.

## How to trigger this skill

Both trigger styles work, and both mean the same thing.

**Command style**

- `/ig-reel` followed by the idea, for example: `/ig-reel why my morning routine kept failing by 9am`
- `/ig-reel` on its own, in which case ask for the idea before doing anything else
- `/ig-reel 30s` or `/ig-reel 60` with an idea, to set the target length up front

**Plain-words style — treat these as full triggers**

- "Write me a Reel script about…"
- "Turn this idea into a Reel"
- "Draft a Reel from these notes"
- "I need a hook for a Reel on…"
- "Write the opening line for my next Reel"
- "Make this topic into something I can film in 30 seconds"
- "Improve this Reel draft" or "punch up my Reel script"
- "Give me spoken lines and on-screen text for a Reel about…"
- "Help me script a Reel that teaches…"

If the user says any of these, run the full workflow below. Do not ask them to retype a command. If they use the command and also give plain-words detail, combine both and do not ask twice for the same thing.

## What you give it

Required:

1. **The idea, in one sentence if possible.** What is the Reel actually about, stated plainly? If the user gives a paragraph of notes instead, extract the one-sentence idea yourself and show it back to them at the top of the output so they can correct it.

Helpful, but not required:

2. **Who it is for.** A beginner, an experienced practitioner, a specific kind of follower, or a general curious viewer scrolling past. If this is not given, assume a smart general viewer who knows nothing about the specific topic, and say that assumption out loud in the output.
3. **Target Reel length** — 15 seconds, 30 seconds, 60 seconds, or 90 seconds. If not given, default to 30 seconds and state that default.
4. **The one thing the viewer should be able to do, understand, or feel at the end** — the payoff. If not given, propose one from the idea and label it as proposed, not as something the user said.
5. **Facts, examples, stories, numbers, demonstrations, or personal experience the Reel must use.** Anything the user supplies here is source material. Anything they do not supply must not be invented — see the honesty rules.
6. **Format and delivery** — talking to camera, voiceover over footage, demonstration with no talking, text-led, or a mix. If not given, default to talking to camera with supporting on-screen text.
7. **Tone** — teaching, story-driven, opinionated, calm explainer, energetic, funny, or the user's own words. If not given, default to clear and conversational.
8. **Words, claims, products, or topics to avoid**, and any call to action they want at the end, such as follow, save, share, comment a word, or check a link they provide.

If the idea itself is missing, stop and ask for it. That is the only input worth blocking on. For everything else, proceed with a stated assumption rather than stalling with a list of questions.

## The 14 hook formulas

Every Reel starts with five hooks. Build those five by choosing five different formulas from the list below — never five variations of the same formula. Each formula has a pattern to fill in and a one-line example so the pattern is easy to reuse on any topic. The examples are illustrations of shape, not claims about real Reels, real people, or real results.

1. **The Stop-Scroll Statement** — Pattern: A short, flat claim that contradicts what the viewer expects, said with no warm-up. Example: "Your morning routine is not the problem. Your last hour at night is."
2. **The Costly Mistake** — Pattern: Name a common mistake and what it quietly costs. Example: "This one phone habit is stealing the first hour of every day you have."
3. **The Open Question** — Pattern: Ask the exact question the viewer has already asked themselves, then pause. Example: "Why do you wake up tired even after eight hours of sleep?"
4. **The Number Promise** — Pattern: A specific count plus a specific outcome plus a short timeframe the Reel can actually cover. Example: "Three small changes, one week, and your desk stops looking like this."
5. **The Before and After Gap** — Pattern: Describe the starting state and the ending state, withhold the middle. Example: "I went from dreading Mondays to planning them on Sunday night. The middle part is this whole Reel."
6. **The Myth Call-Out** — Pattern: Name advice everyone repeats, then say plainly that it is wrong or incomplete. Example: "Everyone tells you to wake up at 5am. For most people, that advice is backwards."
7. **The Confession** — Pattern: Admit something the creator genuinely did or believed, only if the user supplied it. Example: "I bought every planner I saw for a year and still missed deadlines, because the planner was never the problem."
8. **The Direct Challenge** — Pattern: Give the viewer a small test they can fail in the next five seconds. Example: "Without looking, name the three things you must finish today. If you cannot, watch this."
9. **The Hidden Mechanism** — Pattern: Promise the unseen cause behind a familiar result. Example: "Your focus does not break when you get distracted. It breaks two minutes earlier, at a moment nobody notices."
10. **The List Tease** — Pattern: Announce a short list, then single out one item as the one that matters most. Example: "There are four reasons this keeps happening, and the third one is the one almost nobody fixes."
11. **The Time Compression** — Pattern: Compress a long learning curve into the length of the Reel. Example: "What took me two years of messy mornings to learn, in the next forty seconds."
12. **The Warning** — Pattern: Warn against something the viewer is probably about to do. Example: "Do not buy another notebook until you have answered one question, or you will rebuild the same problem in a prettier book."
13. **The Viewer Mirror** — Pattern: Describe the viewer's exact situation so precisely they feel recognised. Example: "You work hard all day. You are not lazy. And somehow, at night, nothing important feels finished."
14. **The One Sentence Answer, Withheld** — Pattern: Say the whole Reel can be answered in one sentence, then refuse to give that sentence yet. Example: "The reason your evenings disappear fits in one sentence. I will give you that sentence at the end, because without the step before it, it will not help you."

Rules for using the formulas: pick five that genuinely fit the idea, not the first five. If a formula needs a fact, story, number, or confession the user has not provided, either skip that formula or write the hook with a clearly marked placeholder such as `[YOUR NUMBER HERE]` — never fill it with an invented detail. Label each hook with its formula name so the user learns the pattern as they choose. A hook must work two ways at once: as the first spoken line, and as short on-screen text a viewer can read with the sound off. If a hook only works spoken, shorten it until the text version still lands.

## Scoring rubric for hooks

Score every hook out of 15: three criteria, each scored 1 to 5.

**Stop Power (1–5)** — Would a stranger scrolling fast pause for this?
1 = easy to scroll past; 3 = a mild pause; 5 = a specific tension, contradiction, or recognition that is hard to ignore in the first two seconds.

**Clarity (1–5)** — Can a stranger understand what the Reel is about from the hook alone, sound on or sound off?
1 = confusing or could be about anything; 3 = topic is guessable; 5 = topic and angle are both unmistakable in one hearing and one reading.

**Promise (1–5)** — Does it promise a concrete payoff the Reel can actually deliver inside its length?
1 = no promise, or a promise the material cannot keep; 3 = a general benefit; 5 = a specific, believable outcome the script below actually delivers before the Reel ends.

Add the three numbers for a total out of 15. Show the three part-scores, not just the total, so the user can see *why* a hook ranks where it does. Recommend the highest scorer, but if two tie, recommend the one with the higher Promise score, because an undeliverable promise damages trust more than a slightly weaker opening. If the best hook scores below 9, say so plainly and offer to generate a fresh set of five rather than dressing up a weak hook as a strong one.

## Reel length and word counts

People speak on camera at roughly **150 words per minute**. Fast, energetic delivery runs closer to 160–170, careful teaching delivery closer to 130–140, so treat 150 as the planning number and tell the user the range. On-screen text does not replace spoken words; it reinforces them, so count only the spoken lines toward the total.

Use this table to set the word count before writing:

| Target Reel length | Spoken words at about 150 wpm | Structure that fits |
|---|---|---|
| 15 seconds | about 35–40 words | Hook, one point, payoff. No room for a second loop. |
| 30 seconds | about 70–75 words | Hook, one open loop, two points, payoff, short close. |
| 60 seconds | about 145–150 words | Hook, one open loop, three points, one pattern interrupt, payoff, close. |
| 90 seconds | about 220–225 words | Hook, one or two open loops, three to four points, pattern interrupt every 20–30 seconds, payoff, close. |

Write to within about 10 percent of the target count. A script that is far too long will be rushed, cut mid-sentence, or filmed at a speed no viewer enjoys; one that is far too short will be padded with filler while filming. State the target length, the target word count, and the actual spoken word count in the output header. Demonstrations, silent actions, before-and-after shots, and pauses do not need words, so if the user says a section will be shown rather than said, mark it `[SHOW, DO NOT SAY]`, give it a time allowance, and exclude it from the spoken count. In every length, the payoff must arrive before the final five seconds, so the Reel can end on the call to action rather than on the teaching.

## Retention beats for Reels

A Reel is too short for loose structure. Every few seconds something must give the viewer a reason to stay for the next few seconds.

- **First two seconds:** the hook is spoken and shown as on-screen text at the same time. No greeting, no name introduction, no "hey guys," no logo moment before the hook.
- **One idea per beat:** each beat carries one point only. If a beat needs two ideas, split it into two beats or cut the weaker idea.
- **Pattern interrupt every 20–30 seconds** on Reels of 60 seconds or longer: a change of angle, a new example, a direct question, a prop, a zoom or cut, or a "but here is the catch" turn. On a 15 or 30 second Reel, one mid-point turn is enough.
- **Open loop, closed loop:** any question or promise raised early must be answered inside the same Reel. A Reel that teases a payoff it never delivers trains viewers not to trust the next one.
- **Loopable ending, honestly:** where it fits naturally, the last line may connect back to the first line so a replay feels smooth. Never force it, and never hide the payoff to manufacture replays.
- **Save and share reasons are content, not begging:** a checklist, a step sequence, or a line a viewer would send to a friend earns saves and shares. Asking for them without giving that content does not.

## Exact numbered workflow

1. Restate the idea in one sentence and name the assumed audience, target length, target word count, format, and payoff. Flag any assumption you made.
2. Choose five different formulas from the 14 above that fit this idea and the material actually provided.
3. Write the five hooks, each as a speakable opening of one short sentence where possible, labelled with its formula name, with a sound-off on-screen text version beside each one.
4. Score each hook on Stop Power, Clarity, and Promise using the rubric, show the part-scores and the total out of 15, and recommend one hook with a one-sentence reason.
5. Wait for the user to pick a hook if they are present in the conversation. If they asked for a complete script in one go, proceed with your recommended hook and say that is what you did, so they can swap it later.
6. Build the skeleton first: hook, open loop statement if the length allows one, main points in delivery order, payoff, close. Check that every promise in the chosen hook is answered somewhere in the skeleton. If a promise has no matching beat, either add the beat from provided material or soften the hook — never leave a promise unkept.
7. Write the full script as paired lines: the spoken line first, then the on-screen text for that beat in brackets. Write words to be said aloud, not words to be read silently: contractions are fine, long nested sentences are not.
8. Mark the retention beats inline as you write, using the beat markers defined below, placed at the exact line where each beat lands.
9. Count the spoken words, compare them with the target for the chosen length, and trim or expand to within about 10 percent. Do not pad with repetition to hit a number; expand with a provided example or a clearer explanation instead.
10. Add filming notes: first-frame text, where to cut or change angle, any prop or demonstration moment, and the caption call to action if the user provided one.
11. Do a final honesty and deliverability pass: remove any fact, number, story, or result that the user did not provide and you cannot support from their material; replace it with a placeholder or a more general true statement.
12. Present the output in the exact format below, and end by naming anything that is missing and would make the Reel stronger.

## Retention beat markers

Mark beats inline, in capitals inside square brackets, at the start of the line or beat where they occur:

- `[HOOK]` — the opening hook, the first thing said and the first text shown.
- `[OPEN LOOP]` — a question or promise raised now and deliberately answered later in the same Reel. Note beside it where it pays off, for example `[OPEN LOOP — pays off at the payoff]`.
- `[PATTERN INTERRUPT]` — a deliberate change of pace, angle, question, visual, story, or energy that resets attention. A pattern interrupt must be real content — a new example, a direct question to the viewer, a demonstration, a "but here is the catch" turn — not just the words "stay with me" or "wait for it."
- `[PAYOFF]` — where the main promise of the hook is finally delivered, in full.
- `[CLOSE]` — the ending: a short recap of the one thing to remember, then the call to action if the user provided one. No new promises in the close.

Every open loop opened must be closed inside the same Reel. List the loops at the end of the output with where each one pays off, so the user can check none were forgotten.

## Exact output format

Present the result in exactly this order and with these headings:

```
REEL PACKAGE
Idea (one sentence):
Audience:
Format:
Target length: [15s / 30s / 60s / 90s] — target spoken words: [number] — actual spoken words: [number]
Tone:
Payoff:

FIVE HOOKS
1. [Formula name] — Spoken: "[hook text]" — On-screen text: "[short text version]" — Stop Power [x]/5, Clarity [x]/5, Promise [x]/5 — Total [x]/15
2. ... (same shape for all five)
Recommended hook: [number] — [one-sentence reason]

FULL SCRIPT
[HOOK] Spoken: [line]
       On-screen text: [text]
[OPEN LOOP] Spoken: [line]
       On-screen text: [text]
[PATTERN INTERRUPT] Spoken: [line]
       On-screen text: [text]
[PAYOFF] Spoken: [line]
       On-screen text: [text]
[CLOSE] Spoken: [line]
       On-screen text: [text]

FILMING NOTES
- First frame: [text and framing]
- Cuts / angle changes: [where]
- Show, do not say: [any demonstration moments and time allowed]

OPEN LOOPS CHECK
- Loop opened: [line] — pays off at: [beat]

MISSING / ASSUMED
- [each assumption made and each piece of missing material that would improve the Reel, or "Nothing missing" if that is true]
```

Keep the script itself clean enough to read aloud straight from the page. Put all commentary outside the FULL SCRIPT block.

## Honesty rules

- Never invent account metrics or results. Do not write or imply follower counts, view counts, reach, watch time, saves, shares, revenue, growth, rankings, or "this worked for thousands of people" unless the user provided that exact figure in this conversation, in which case use only their figure.
- Never invent personal experience, stories, clients, students, credentials, or outcomes for the creator. If a hook formula needs a confession or a story and none was provided, use a placeholder or choose a different formula.
- Never invent facts, statistics, studies, quotes, dates, prices, or product details about the topic. If the script needs a fact the user has not supplied, mark it `[FACT NEEDED: what is needed]` in the notes outside the spoken script, rather than writing a plausible-sounding number into lines the creator will say on camera.
- State what is missing when data is not provided. The MISSING / ASSUMED section is mandatory, even if the only entry is a stated default such as the 30 second length or the general audience assumption.
- Do not promise performance. Never say a hook or Reel "will go viral," "will get views," "will grow the account," or "will be pushed by the algorithm." You may say a hook scores well on stop power, clarity, and promise under this rubric, and nothing stronger.
- If the user's own material contains a claim you cannot verify, keep it only if you attribute it as the user's claim in your notes, and flag it for them rather than silently strengthening it.
- If the idea depends on a result the creator has not achieved, write the Reel as a test, a process, or an explainer — never as a success story that did not happen.
