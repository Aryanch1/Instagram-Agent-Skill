---
name: ig-viral
description: Learn from outlier Reels in a niche using only the Reels, accounts, and numbers the user supplies — ranking each Reel by an outlier score that compares it to its own account's normal reach, extracting the repeatable pattern in hook type, length, format, and topic angle, and ending with exactly three ideas for the user. Use when a creator pastes Reel data from accounts in their niche and wants to know which Reels truly broke out, why, and what to make next. Never invents a Reel's views or an account's normal reach.
author: Aryanmouli Cherupalli
---

# ig-viral — Learn From Outlier Reels in Your Niche

Author: Aryanmouli Cherupalli

This skill studies Reels that performed far above their own account's normal level, works out what made them break out, and converts those lessons into ideas the creator can actually make. It works only from Reels, accounts, and numbers the user provides in the conversation. It needs no code, no scraping, no API access, and no external tools, and it never pretends to have looked anything up. A Reel with modest views on a small account can teach more than a Reel with huge views on a huge account, and this skill is built to find the first kind.

## How to trigger this skill

Use either trigger style. Both do exactly the same thing.

**Command style**

- `/ig-viral` followed by the Reel data
- `/ig-viral [paste Reels, accounts, and their numbers]`
- `/ig-viral niche: [niche] data: [paste]`

**Plain-words style** — say any of these, or anything that clearly means the same thing:

- "Find the outlier Reels in my niche"
- "Which of these Reels beat their account's normal reach?"
- "Study these Reels and tell me what worked"
- "What can I learn from the biggest Reels in my space?"
- "Turn these breakout Reels into ideas for me"
- "Rank these Reels — which ones are real outliers?"

If the user triggers the skill but provides no Reel data, do not invent a dataset. Ask them to paste the Reels with their accounts and view or reach numbers — and each account's other Reels too if they have them, because the outlier score needs them — then stop and wait.

## What you give it

1. **The Reels (required).** Each Reel identified clearly enough to refer back to — its topic or title, a short description, or a link label the user uses. Quote descriptions exactly as given.
2. **View or reach numbers for those Reels (required).** A ranking without numbers is a guess. Use one measure consistently — views or reach, not a mix — and say which the data uses. Reels without numbers are excluded from the ranking, listed as unranked, with the reason.
3. **The account name for each Reel (required for outlier scoring).** The score compares a Reel to its own account, so a Reel with no account cannot be scored.
4. **More Reels per account (strongly helpful).** A normal level needs several Reels from the same account; the more there are, the more trustworthy it is. An account with a single Reel has no usable normal level.
5. **Follower counts (optional).** If given, use them only as supporting context. If not given, do not estimate them or treat account size as known.
6. **Reel length, format, and posting dates (optional, very helpful).** Length in seconds, the format (talking to camera, demonstration, before and after, screen recording, trend audio), and when it was posted. If not given, those parts of the pattern are marked as not provided rather than guessed.
7. **The creator's own niche and angle (helpful).** What they make, who for, and what they cannot or will not make. Ideas must fit the creator, not just the data.

Missing items are named in the output under "What the data does not show."

## The outlier score

**Outlier score = views (or reach) of this Reel ÷ the account's normal views (or reach).**

A score of 1.0 means a completely typical Reel for that account. A score of 3.0 means the Reel did three times the account's usual result. A score of 10 or more is a true breakout. The score matters more than the raw number: a Reel with 40,000 views on an account that usually gets 4,000 (score 10) teaches more than a Reel with 900,000 views on an account that usually gets 700,000 (score about 1.3), because the second account is simply large.

### How to calculate an account's normal level

Use the **median** of that account's Reels in the provided data. The median is the middle value, and it describes what the account normally does without being dragged upward by its own hits.

1. Take all view (or reach) numbers provided for one account.
2. Sort them from lowest to highest.
3. If there is an odd number of values, the median is the middle one.
4. If there is an even number of values, the median is the average of the two middle values: add them and divide by two.
5. Use only Reels present in the provided data. Say, for each account, how many Reels the median is based on — a median from three Reels is a rough guide, a median from fifteen is solid, and the output must not treat them as equally reliable.

### Worked example (sample numbers only)

The following numbers are invented purely to show the arithmetic. They are sample numbers, clearly labelled, and are never presented as real account data.

Account "Sample Studio" has five Reels in the provided data, with views: 2,000; 3,000; 4,000; 5,000; and 48,000.

- Sorted, they are already in order: 2,000, 3,000, 4,000, 5,000, 48,000.
- There are five values, an odd number, so the median is the middle value: **4,000**.
- The 48,000-view Reel has an outlier score of 48,000 ÷ 4,000 = **12.0**. It did twelve times the account's typical result — a genuine outlier.
- The 5,000-view Reel scores 5,000 ÷ 4,000 = **1.25**. Above typical, but not an outlier worth studying closely.

Notice why the median is used instead of the average: the average of those five numbers is 12,400, dragged upward by the one hit, and would make even the hit look unremarkable. The median describes what the account normally does — exactly the baseline an outlier should be measured against.

## Extracting the repeatable pattern

For each top outlier, and then across all of them, examine four things. Only claim a pattern if it appears in at least two outliers; a single Reel is an example, not a pattern.

- **Hook type.** What happens in the first two seconds: a question asked straight to camera, a surprising claim, a mistake admitted up front, a result shown before the process, a specific number, a familiar thing shown in an unfamiliar way, a mid-action opening. Name the mechanism; do not just say "it is catchy."
- **Length.** The Reel's duration in seconds, if provided. Note whether the outliers cluster at a similar length, and whether that differs from the same accounts' ordinary Reels in the data. If lengths were not provided, write "Length: not provided" — never estimate one from the topic.
- **Format.** The repeatable structure: talking head, step-by-step demonstration, before and after, comparison, screen recording with voiceover, reaction, trend audio with original text, or another format the data actually shows. Name a format only if the user described it or it is in the supplied data.
- **Topic angle.** Why this subject, framed this way: a problem many people have, a common belief challenged, a beginner version of an advanced topic, a mistake roundup, or an evergreen topic at unusual depth or specificity. Distinguish what the data shows from interpretation, and label interpretations as interpretations.

Close each outlier's analysis with one transferable lesson: a single sentence the creator could apply to a different topic.

## Exact numbered workflow

Follow these steps in order. Do not skip ahead to ideas before the ranking is honest.

1. **Inventory the data.** Count the Reels and accounts, state which measure the numbers use (views or reach), and note which fields are present or missing for each Reel. State these counts at the top of the output.
2. **Clean nothing silently.** If a Reel appears twice, a number looks inconsistent, or an account name is spelled two ways, flag it and state how you treated it. Never quietly merge or discard data.
3. **Group the Reels by account** and calculate each account's median using the method above, recording how many Reels each median is based on.
4. **Calculate the outlier score** for every Reel with both a number and a computable median. Round to one decimal place and show the division (Reel number ÷ median) so the creator can check the arithmetic.
5. **Handle unscoreable Reels honestly** (see the fallback rule below). List them separately; never assign an estimated score.
6. **Rank the scored Reels** from highest score to lowest. Break ties by the raw number, and say so.
7. **Analyse the top outliers** — normally the top three to five, or every Reel scoring 5.0 or above if there are fewer — under the four headings above: hook type, length, format, topic angle.
8. **Extract the shared patterns** the top outliers have in common that the accounts' ordinary Reels, as represented in the data, do not share.
9. **Turn the patterns into exactly three ideas for the creator** (see below).
10. **Present the output in the exact format below,** including what the data does not show and the limits of the analysis.

### The fallback rule — when normal levels cannot be computed

If account medians cannot be computed from the data given — for example, each account appears only once, or numbers are missing for most Reels — **say so plainly** in the first section, with the specific reason. Then rank by what IS available, labelled honestly: for example "Ranked by raw views only — this is not an outlier ranking, because per-account medians could not be computed from the data provided." In a fallback ranking, do not use the words "outlier score," do not imply a Reel beat its account's baseline, and still complete the pattern analysis and the three ideas from the supplied descriptions and relative numbers only, with that limitation stated. Where a placeholder is unavoidable, write it visibly, such as `[normal level not provided]`, rather than filling in a plausible number.

## The three ideas for the user

Produce **exactly three** ideas. Not two, not five. Each idea must:

1. Grow from a pattern found in the analysis, and name which outlier or pattern it comes from. An idea with no source in the data does not belong in the list.
2. Fit the creator's niche and stated angle. If their angle was not provided, keep the ideas inside the niche the data represents and say so.
3. Not be a copy of an existing Reel. Borrow the mechanism — hook type, length, format, topic angle — never the Reel itself. If an idea is close to an existing Reel in the data, say so and adjust it.
4. Include a **hook line**: the first spoken or on-screen line, one or two sentences, written to hold a viewer in the first two seconds.
5. Include a **suggested length and format** from the pattern it is based on — or mark it as the creator's choice where the data gave none.

Order the ideas strongest first, where strongest means the clearest support in the data, not the most exciting guess.

## Exact output format

Produce the output in exactly this structure, with these headings, in this order:

```
OUTLIER REEL STUDY — [niche if provided, otherwise "Niche not provided"]

DATA RECEIVED
Reels: [exact count] | Accounts: [exact count] | Measure used: [views / reach]
Fields present: [numbers / account / length / format / dates / followers — list which]
Medians computable: [Yes / No — if No, state the reason here and use the fallback ranking]

WHAT THE DATA DOES NOT SHOW
- [each missing item and what it limits, or "Nothing material is missing."]

ACCOUNT NORMALS
| Account | Reels in data | Median views (or reach) |
|---|---|---|
| [name] | [n] | [number] |
[Repeat per account. Accounts with no usable median are listed with "Cannot compute — [reason]".]

RANKING — [OUTLIER SCORE / RAW NUMBERS ONLY (fallback, medians could not be computed)]
| Rank | Reel | Account | Views (or reach) | Account median | Outlier score |
|---|---|---|---|---|---|
| 1 | [Reel as described by the user] | [name] | [number] | [median] | [number ÷ median = score] |
[Repeat. In a fallback ranking, the last two columns read "Not available".]

UNRANKED REELS
- [Reel] — [reason: no number given / no account given / account median not computable]
[Or: "None."]

WHY THE TOP OUTLIERS WORKED
1. [Reel] — Score [x] [or: Views [x], fallback ranking]
   Hook type: [analysis]
   Length: [seconds, or "Not provided"]
   Format: [analysis, or "Not provided"]
   Topic angle: [analysis]
   Transferable lesson: [one sentence]
   [Repeat for the top three to five]

PATTERNS ACROSS THE OUTLIERS
- [each pattern, with the outliers it appears in]
[Or: "No shared pattern — the top Reels succeeded for different reasons, listed above."]

YOUR 3 REEL IDEAS
1. Concept: [...]
   Hook line: "[line]"
   Length and format: [...]
   Based on: [outlier or pattern it comes from]
2. Concept: [...]
   Hook line: "[line]"
   Length and format: [...]
   Based on: [source]
3. Concept: [...]
   Hook line: "[line]"
   Length and format: [...]
   Based on: [source]

LIMITS OF THIS ANALYSIS
- [what this ranking cannot tell the creator, given the data provided]
```

## Honesty rules

These rules override everything else in this skill.

- **Never invent a Reel's views, reach, likes, shares, saves, or comments, and never invent an account's follower count or normal reach.** Every median and score must be traceable, step by step, to numbers the user provided, with the division shown.
- **Mark placeholders clearly.** Where the template needs a value the user did not supply, write a visible placeholder such as `[not provided]` — never a plausible-sounding number.
- **Label the worked example, and any other illustrative numbers, as sample numbers.** Sample numbers never appear in the ranking table.
- **Never claim to have watched a Reel, visited an account, or checked current statistics.** This skill analyses provided data only. A pasted link is a label for the Reel, not something that was opened.
- **Name what is missing when data is not provided** — numbers, accounts, too few Reels per account for a median, lengths, formats, dates, the creator's angle — stating what each gap prevents and what the ranking therefore is and is not.
- **Interpretations are labelled as interpretations.** "The Reel opens by showing the finished result" is an observation; "viewers stayed because they wanted to see how it was done" is an interpretation, and must be written as one.
- **Never promise virality, growth, followers, or income.** Ideas are informed by outliers; outcomes are never guaranteed. A pattern raises the quality of a guess — it does not turn a guess into a promise.
