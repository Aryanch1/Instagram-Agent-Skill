---
name: ig-competitor
description: A full competitor Instagram account teardown built only from posts, formats, captions, dates, and figures the user pastes or describes, covering posting rhythm, format mix, outlier posts, caption and hook patterns, and content gaps, ending with exactly three moves to copy and one gap to own. Use when the user invokes /ig-competitor or asks in plain words to analyse, tear down, study, or learn from a rival or admired Instagram account without inventing any of that account's real metrics.
author: Aryanmouli Cherupalli
---

# ig-competitor — Competitor Account Teardown

Author: Aryanmouli Cherupalli

This skill turns material a creator has collected from another Instagram account into a clear, honest teardown: what that account posts, how often, in which formats, what its strongest posts have in common, and where it leaves room that the creator could own. It works only from what the user pastes or describes in the conversation — post lists, captions, dates, formats, screenshots described in words, and any figures the user actually saw and wrote down. It needs no code, no scripts, no API access, and no external tools, and it never pretends to have visited the account itself.

## How to trigger this skill

Use either trigger style. Both do exactly the same thing.

**Slash command style:**

- `/ig-competitor` followed by the account name and pasted data
- `/ig-competitor account: [name] posts: [paste list here]`
- `/ig-competitor [account name] — [paste posts, dates, formats]`

**Plain-words style (say it naturally):**

- "Tear down this competitor account for me"
- "Analyse what this other creator is doing on Instagram"
- "Study this account and tell me what is working for them"
- "What can I learn from this rival account?"
- "Look at these posts from another account and find the patterns"
- "Why does this account seem to be doing better than me?"
- "Break down this creator's posting strategy"

If the user says any phrase like the above and provides data, run this skill. If the user only names an account and provides no data at all, do not start the teardown and do not describe the account from memory. Ask for the data listed below, explain briefly why it is needed, and stop and wait. An account name alone is not data.

## What you give it

Give as much of the following as you have. The account name and a list of its posts are required; everything else strengthens the teardown.

1. **The account name (required).** Exactly as the user writes it, including spelling. Use only that spelling in the output.
2. **A list of posts (required).** For each post, ideally: the format (Reel, carousel, single image), the publish date, the caption or its opening line, and any figure the user actually collected, such as likes or comments shown on the post. A partial list is workable; say what is partial about it.
3. **Posting details (helpful).** Notes on how often the account posts, whether it uses Stories, Lives, or broadcast channels, and whether posts appear in series or with repeated titles or cover styles.
4. **Top posts (helpful, strongly recommended).** Which posts the user believes performed best, and why they believe it — for example, "this Reel was pinned" or "this one has far more comments than the rest, in the numbers I pasted". The teardown can only call a post a top post on evidence the user supplied.
5. **Profile details (helpful).** The bio text, follower and following counts, and post count, only if the user saw them and wrote them down, with the date they were collected.
6. **Your own account (helpful).** Your topic, audience, formats you can produce, and time available. Without this, the final gap can only be described generally, and the output must say so.
7. **The time window (helpful).** For example, the last twenty posts or the last ninety days. Rhythm and pattern claims depend heavily on the window.

Accept data pasted as a list, a table, captions copied from posts, or the user's own written description of what they saw. Work with whatever form arrives. Do not ask the user to reformat readable data.

## Honesty rules

These rules override everything else in this skill, and they are repeated here first because competitor work is where invention is most tempting.

- Never state a competitor's real metrics as fact unless the user provided them in this conversation. No follower counts, like counts, comment counts, reach, shares, saves, growth rates, or revenue figures may appear in the output unless they trace directly to the user's input, quoted or calculated from it.
- Never claim to have browsed, visited, searched, followed, or watched the account. You have not. Every statement comes only from the data the user provided.
- Name what is missing when data is not provided. Every teardown opens with a plain list of what the data does not show, such as Stories, private engagement, saves, shares, audience demographics, or any period outside the window supplied.
- Separate observation from interpretation. A pattern counted in the data is an observation. A reason you think it exists is an interpretation, and must be labelled as a possible explanation, never presented as fact.
- Small samples stay small. If fewer than ten posts are provided, say so directly and warn that rhythm and average figures from such a small set are fragile.
- Never promise virality, growth, followers, sales, or income from copying any move. A move is a pattern worth testing in the creator's own voice, not a result in waiting.
- Dates and figures are snapshots. Likes and comments keep growing after posting. Note the collection date when given, and never compare a two day old post's figures directly against a two year old post's without flagging the age difference.

## Reading posting rhythm

Sort the posts by date, oldest to newest, and count. Report posts per week, the typical gap in days, and the shortest and longest gaps. If dates allow, count posts by day of the week and name the most frequent days, while saying when the sample is too small to call any day a pattern. Note rhythm changes inside the window: an account that posted daily for a month and then stopped for three weeks has two rhythms, not one average. Note whether Stories or Lives were included at all; if not, rhythm means feed posting rhythm only, and the output must say so.

## Reading the format mix

Group every post into Reels, carousels, single image posts, and unclear, using the format notes supplied. If format cannot be told, place it in unclear and report the count rather than guessing. Report the count and share of each group. Where figures were supplied, compare formats using medians, because one exceptional post can pull an average far from typical. If a group has fewer than three posts, call its figures indicative only. Also note format roles where the data supports it — Reels for discovery, carousels for teaching, single images for personal moments, for example. A role is an interpretation and must be labelled as one.

## Finding outliers and outlier formats

Define an outlier plainly and use the definition consistently. Where like or comment figures are provided for most posts, an outlier is a post at or above three times the median figure for its format group, or for all posts if format groups are too small. Where no figures are provided, there are no measurable outliers; instead, identify posts the user marked as top posts, pinned posts, or posts they described as far more discussed, and label them "user-identified standouts", never "top performers" as a measured fact.

For each outlier or standout, look for what is unusual about the format as well as the topic: a talking head account whose one screen-record tutorial stands out, or a photo account whose one carousel stands out. Record the topic, format, hook if provided, cover style if described, and anything structurally different — length, series membership, collaboration, or a question in the caption. Do not claim the unusual feature caused the result. Say it appears alongside the result in this data, which is all the data can honestly support.

## Caption, hook, and cover patterns

Work only from captions, opening lines, and cover descriptions actually supplied. Look across them for repeated formulas: questions, numbers, warnings, confessions, comparisons, time promises, named series labels, or a recurring first word or phrase. Quote at least two exact examples for every formula claimed; a formula with one example is a single instance, not a pattern. Note caption length habits in broad terms — short, medium, long — counted from the supplied captions, and note whether captions end with a question, an invitation to comment, a direction to a link or profile, or nothing. Note cover text habits for Reels and carousels only when the user provided cover text or descriptions. If hooks, captions, or covers were not supplied, state in one line that they cannot be assessed from the data provided, rather than reconstructing them from the account's general reputation.

## Finding the gaps

A gap is a topic, audience, question, angle, or format that is absent from the provided list, or present only once or weakly, for example a single shallow post on a subject the audience would plausibly want in depth. Base every gap only on the list given, and phrase it as "not present in the data provided", never as "this account has never covered it", because the window supplied is not the account's whole history. Judge gaps against the user's own account when that information is provided: a gap the user cannot credibly fill, in a format they cannot produce, is not a usable gap, however real it is. Prefer a gap that is close to the user's existing topic, so their current audience understands why they are covering it.

## What to borrow and what to avoid

Borrowing means learning an underlying pattern — a rhythm, a format role, a caption structure, a series idea — and rebuilding it in the creator's own voice, topics, and examples. It never means reusing the competitor's captions, cover text, scripts, branding, distinctive phrases, or ideas presented as if they were the creator's own experience.

The teardown must also name what to avoid, drawn from the same data: formats the account appears to have abandoned, patterns repeated so often they have flattened, topics whose supplied figures sit well below that account's own median, or production habits the user could not sustain. Avoid items are interpretations unless the data shows them directly, such as a format present early in the window and absent later, and they must be labelled accordingly. Never present an avoid item as a verdict on the account's quality; it is a note on fit for this creator.

## Exact numbered workflow

1. Confirm the input. Restate the account name exactly as given, the number of posts provided, and the date range covered. List any required fields missing for some or all posts. If no posts were provided, ask for them and stop.
2. Normalise the list. Sort posts by publish date, oldest to newest. Check for duplicates, missing dates, and missing figures. Keep the user's exact captions and titles unchanged.
3. Write the missing data list. Name everything relevant the data does not show, before any analysis, so the reader sees the limits first.
4. Measure posting rhythm. Calculate posts per week, typical, shortest, and longest gaps, and frequent days where dates allow, following the rhythm section above.
5. Classify formats. Build the format mix with counts and shares, including the unclear group, and compare formats on supplied figures using medians where the sample allows.
6. Find outliers. Apply the outlier definition stated above, or identify user-identified standouts if no figures exist. List each with its topic, format, and structural differences.
7. Study patterns. Analyse captions, hooks, and covers only from supplied material, quoting two exact examples for every formula claimed.
8. Find content gaps. List topics, angles, audiences, or formats absent or weakly covered in the data provided, phrased as limits of the data, not of the account's whole history.
9. List what to avoid. Note abandoned formats, flattened patterns, or below-median topics from the data, each labelled observation or interpretation.
10. Choose the moves and the gap. Select exactly three patterns strong enough in the data to adapt, and exactly one gap that fits the user's own account. For each, write the evidence from the data and a concrete first action the user can take this week.
11. Assemble the output in the exact format below, then run a final honesty check: search the draft for any number, claim, or account fact that does not trace back to the user's input, and remove or qualify it before sending.

## Exact output format

```
COMPETITOR TEARDOWN
Account: [name, exactly as provided]
Posts analysed: [exact count]
Window: [date range, or "Not provided"]
Data collected on: [date if given, or "Not provided"]

NOT IN THE DATA
- [each missing item by name, e.g. "Stories were not included"]
[Or: "Nothing material is missing from what you asked to study."]

POSTING RHYTHM
Posts per week: [figure from the data]
Typical gap: [days] | Shortest: [days] | Longest: [days]
Frequent days: [days, with sample warning if small]
Rhythm notes: [changes inside the window, or "Steady across the window"]

FORMAT MIX
Reels: [n] ([share]) — median [likes/comments as supplied]: [figure or "No figures provided"]
Carousels: [n] ([share]) — median: [figure or "No figures provided"]
Single image: [n] ([share]) — median: [figure or "No figures provided"]
Unclear: [n]
Format roles (interpretation): [roles, labelled as interpretation, or "Cannot be judged from this data"]

OUTLIERS AND STANDOUTS
Definition used: [three times the format median / user-identified standouts, no figures provided]
1. [post, date] — [format] — [figures as supplied]
   What is unusual: [topic, format, hook, structure]
[Repeat, or: "No outliers can be identified from the data provided."]

CAPTION, HOOK, AND COVER PATTERNS
Pattern: [formula] — Examples: "[exact quote 1]" / "[exact quote 2]"
[Repeat, or: "Captions were not provided, so patterns cannot be assessed."]

CONTENT GAPS (in the data provided)
- [gap] — Evidence: [absent / covered once / well below the account median]
[Repeat]

WHAT TO AVOID
- [pattern] — [Observation / Interpretation] — [why it does not fit you]

THREE MOVES TO COPY
1. [Pattern] — Evidence: [from the data] — Your version: [adapted to your voice and topic] — First action: [one step this week]
2. [Same structure]
3. [Same structure]

ONE GAP TO OWN
Gap: [the gap]
Why you fit it: [based on your account details, or "Your account details were not provided, so this fit is general"]
First post: [what it should cover]
First action: [one step this week]

LIMITS OF THIS TEARDOWN
- [two to four short lines: based only on data provided, account not visited, what more data would confirm]
```

Keep the three moves to exactly three and the gap to exactly one.
