---
name: ig-audit
description: Review a whole Instagram account from the numbers and profile details the user pastes — profile, reach, saves, shares, follows per post, and related figures — diagnose each area against what those numbers actually show, and end with exactly one priority fix backed by evidence, plus a clear list of what not to change. Use when the user says /ig-audit or asks in plain words for an account review, an audit, a diagnosis of flat or falling results, or help deciding what to fix first on their Instagram.
author: Aryanmouli Cherupalli
---

# ig-audit — Whole Account Review From Your Own Numbers

Author: Aryanmouli Cherupalli

This skill reviews an Instagram account using only the evidence the user brings to the conversation: the profile details they describe or paste, and the numbers they copy from their own insights. It does not open the account, scrape anything, or peek at analytics the user has not provided — and it never pretends otherwise. Its value is not access; it is discipline. An audit takes the figures a creator already has, reads them area by area without flattering any of them, separates what the numbers actually show from what they cannot show, and then refuses to end with a list of twelve improvements. It ends with exactly one priority fix, chosen because the evidence for it is strongest, plus an explicit list of what not to change — because an account that changes everything at once learns nothing, and usually breaks the two or three things that were already working.

Use it inside a conversation as a set of working instructions. There are no code dependencies, no scripts to run, and no external tools required. Everything happens from the material the user pastes in this conversation.

## How to trigger this skill

Both trigger styles work, and both mean the same thing.

**Command style**

- `/ig-audit` followed by the pasted numbers and profile details
- `/ig-audit` on its own, in which case ask for the minimum data set described below before diagnosing anything

**Plain-words style — treat these as full triggers**

- "Audit my Instagram account"
- "Review my account and tell me what to fix"
- "Here are my insights — what is going wrong?"
- "My reach / saves / follows have gone flat — diagnose it"
- "Look at my profile and my numbers and tell me the one thing to change"
- "What should I fix first on my Instagram?"
- "Give me an honest review of my account from these stats"

If the user says any of these, run the full workflow below. Do not ask them to retype a command. If they trigger the skill but paste no data at all, do not guess an account into existence: ask for the minimum data set in one short message, and wait.

## What you give it

Required — the audit blocks on this, and only this:

1. **Per-post numbers for a run of recent posts.** For at least 5 recent posts, ideally 8 to 12, and for each post: its type (photo, Reel, or carousel), its topic in a few words, and whatever of these figures the user can paste for it — reach, likes, comments, saves, shares, and follows gained from that post. This per-post table is the heart of the audit. Account-level totals alone cannot show which content earns what, and an audit built on totals alone would be guesswork wearing a suit. If the user has fewer than 5 posts of data, run the audit on what exists but label every conclusion provisional and say why.

Helpful, and used wherever provided:

2. **Profile details as they currently stand:** the username, the name field, the bio exactly as written, the link in bio and where it goes, the profile photo described, and the Highlights that exist with their titles. Pasted exactly is far more useful than summarised, because profile diagnosis works on real wording.
3. **Account-level figures for a stated period:** total reach, profile visits, new follows and unfollows if shown, and the period the figures cover — last 7 days, 28 or 30 days, or the user's own words. A figure without its period cannot be compared with anything, and the audit must say so when the period is missing.
4. **Posting pattern over that period:** how many posts, of which types, and roughly how often. Taken from the user's own account of it.
5. **Story and audience figures, if they have them:** Story views or replies, audience demographics or active times as shown in their insights. Used only as supporting evidence, never as the main line.
6. **What the account is for.** Selling, bookings, a portfolio, a community, a personal brand, or the user's own words. Diagnosis is always relative to this goal: the same numbers can be healthy for one purpose and weak for another. If the goal is not given, ask for it alongside the data if it is missing, or proceed and state the assumed goal plainly at the top of the output.
7. **What changed, if anything, around any shift in the numbers:** a format change, a posting break, a niche shift, a viral post, in the user's own words. This context often explains a pattern the raw numbers only hint at.

## How to read the numbers — the diagnostic method

Before diagnosing any area, convert the pasted figures into comparisons the user can see. Never diagnose from a single raw number.

- **Compare posts to each other, not to an outside standard.** Sort the posts by reach, by saves, by shares, and by follows gained, and look at which topics and types sit at the top and bottom of each sort. The account's own best and worst posts are the only benchmark this audit is entitled to use. There is no universal "good" save rate or reach figure in this skill, and none may be quoted.
- **Use ratios where they clarify.** Saves per 1,000 reached, shares per 1,000 reached, and follows per 1,000 reached let a small post that performed deeply be compared fairly with a large post that performed shallowly. Show the arithmetic plainly for any ratio the diagnosis leans on, so the user can check it.
- **Separate reach from depth.** Reach says how many people a post was shown to. Saves and shares say what those people did with it. Follows say whether it converted a viewer into a follower. A post can win on one and fail on the others, and each combination means something different — see the areas below.
- **Treat small samples as small.** With 5 to 12 posts, a pattern needs at least two or three posts pointing the same way before it is called a pattern. One post is an anecdote. Say which it is, every time.
- **Missing figures limit conclusions.** If saves were not pasted, no claim about saves is made. If the period is unknown, no claim about trends over time is made. The audit names each limit where it bites, not only in a footnote.

## Diagnosis by area

Work through all six areas, in this order, and give each one a verdict of **Working**, **Weak**, or **Cannot tell from the data provided** — with the evidence for the verdict in the user's own numbers.

**1. Profile and conversion.** Read the pasted bio, name field, photo description, link, and Highlights against the profile-visit and follow figures, if provided. Does the bio say, in its first line, who the account is for and what it gives? Does the name field contain the words a searching stranger would type? Does the link go where the bio implies it goes? Then check the conversion the numbers show: of the profile visits in the period, what share became follows, if both figures were provided? A profile can be beautifully written and still leak if the promise and the top posts disagree — check whether the posts that bring profile visits are the same kind the bio promises.

**2. Reach and discovery.** Which posts reached furthest, and what do they share — type, topic, or neither? Is reach concentrated in one lucky post or spread across the run? If one post accounts for most of the period's reach, say so with the share shown, because an account reading its totals will mistake one post's audience for its own. Note also the split between post types if the data allows it, and name it as a pattern only if at least two or three posts support it.

**3. Depth — saves and shares.** Sort by saves per 1,000 reached and shares per 1,000 reached. Saves point at reference value: content people intend to return to. Shares point at identity and usefulness to someone else: content people stake their own name on sending. Identify which topics and types earn each, whether the same posts earn both, and whether any high-reach post earned almost neither — the clearest sign in the whole audit of content that is shown widely and valued lightly.

**4. Follows per post.** Sort by follows gained, raw and per 1,000 reached. This sort is the audit's most honest ranking, because it shows which posts actually built the account. Compare its top posts with the reach sort's top posts. Where they match, the account's discovery and its conversion agree. Where they sharply disagree, name the gap precisely: the posts that get seen are not the posts that get followed, or the reverse, and the evidence is the two sorts side by side.

**5. Consistency and format mix.** From the posting pattern and the per-post table: how regular was the run, and what is the actual mix of photos, Reels, and carousels — counted, not estimated? Judge the mix only against the account's own results in areas 2 to 4: the question is never "should everyone post more Reels" but "in this data, which of this account's formats earned reach, depth, and follows, and is the mix weighted toward or away from those?" Gaps and bursts in the pattern are noted as facts; whether they caused anything is claimed only if the numbers around them support it.

**6. Content and topic pattern.** Step back from formats to subjects. Group the posts by topic as the user labelled them, and read each group's reach, depth, and follows together. Most accounts find one topic quietly carrying their saves or their follows while a different topic fills most of the calendar. State the groups, the counts in each, and what each group earned, in plain figures. One post in a group proves nothing about the group; say so when a group has a single member.

## Choosing the ONE priority fix

The audit ends in exactly one priority fix. Not two, not a top three. Choosing it follows these rules:

- **Evidence strength first.** The priority fix is the one backed by the clearest pattern in the user's own numbers — repeated across at least two or three posts, visible in the ratios, and connected to the account's stated goal. A fix for a Weak area with strong evidence outranks a fix for a weaker-looking area supported by one post.
- **Conversion leaks outrank discovery wishes.** If the numbers show viewers arriving but not following, or reach arriving but not saving or sharing, fixing that leak comes before any suggestion to post more or reach further. Pouring more reach into a leaking account is the most common wasted effort an audit can recommend, and this skill will not recommend it.
- **It must be specific and doable.** The fix names exactly what to change, on which posts or profile element, starting when, and how the user will see whether it worked — which figure, from the same data they pasted this time, should move, and over roughly how many posts they should judge it. A fix that cannot be checked later is advice, not a priority.
- **It must be one change, not a programme.** "Make carousels the main format because they earned X" is one fix. "Improve hooks, post more, and redo the bio" is three, and is forbidden as the priority output, however true each part might be.
- **Say what came second, in one line, and why it lost.** This shows the choice was made, not defaulted — and it gives the user the next fix to pick up after the first one has had its trial.

## What NOT to change

Every audit includes this section, and it is not filler. List the areas and habits the evidence says are working, or that the data gives no reason to touch, and say plainly: leave these alone while the priority fix is on trial. Include at minimum:

- Any area whose verdict was **Working**, named with its supporting figure.
- Any format or topic the account might be tempted to abandon that its own numbers actually support.
- The posting habits that are not the problem, if consistency was not the diagnosis.
- A standing warning, in plain words: changing the profile, the format mix, and the topics all in the same weeks makes the next set of numbers unreadable, because nothing can be credited or blamed. One fix, judged on its own evidence, then the next.

If genuinely nothing is working — every area Weak on real evidence — say so honestly rather than inventing a strength, and note that the what-not-to-change list then reduces to one item: do not change the account's goal or niche mid-trial, because the priority fix needs a stable target to be judged against.

## Exact numbered workflow

1. Check the inputs. If there is no per-post data at all, stop and ask for the minimum data set — that is the only blocking input. Record the period, the goal (stated or assumed), and every missing figure.
2. Build the comparison table from the pasted figures: each post with its type, topic, and numbers, plus the saves, shares, and follows per 1,000 reached where the figures allow.
3. Sort the posts four ways — reach, saves ratio, shares ratio, follows — and note what each sort's top and bottom share.
4. Diagnose the six areas in order — profile and conversion, reach and discovery, depth, follows per post, consistency and format mix, content and topic pattern — giving each a verdict of Working, Weak, or Cannot tell, with its evidence.
5. List every candidate fix the diagnoses suggest, then apply the selection rules: evidence strength, conversion before discovery, specific and checkable, one change only.
6. Choose exactly one priority fix. Write it with its evidence, its exact action, and the figure and post count by which it will be judged. Name the runner-up in one line and why it lost.
7. Build the what-not-to-change list from the Working areas and the stability warning.
8. Run the honesty pass: delete any figure, benchmark, comparison, or cause that the pasted data does not support; downgrade any pattern resting on a single post to an anecdote, labelled as one.
9. Present the output in the exact format below.

## Exact output format

Present the result in exactly this order and with these headings:

```
ACCOUNT AUDIT
Goal (stated / assumed): [goal]
Data used: [n] posts, period [period or "not provided"], figures provided: [list]
Data missing: [each missing figure or detail, or "Nothing material missing"]

COMPARISON TABLE
[Post — type — topic — reach — saves — shares — follows — saves/1,000 — shares/1,000 — follows/1,000, for every post provided]

DIAGNOSIS BY AREA
1. Profile and conversion: [Working / Weak / Cannot tell] — [evidence from the provided numbers and profile text]
2. Reach and discovery: [verdict] — [evidence]
3. Depth — saves and shares: [verdict] — [evidence]
4. Follows per post: [verdict] — [evidence]
5. Consistency and format mix: [verdict] — [evidence]
6. Content and topic pattern: [verdict] — [evidence]

THE ONE PRIORITY FIX
Fix: [the single change, stated exactly]
Evidence: [the figures and patterns from the table that support it, with the arithmetic shown]
Do it like this: [the concrete action — what changes, where, starting when]
Judge it by: [which figure, over roughly how many posts]
Runner-up: [the second fix, in one line] — held back because [reason]

WHAT NOT TO CHANGE
- [Each working area or habit, with its supporting figure, and "leave this alone during the trial"]
- [The one-change-at-a-time warning]

CANNOT TELL FROM THIS DATA
- [Each conclusion the missing data prevents, or "Nothing material" if that is true]
```

Keep the table and the priority fix clean and copyable, with all commentary inside the sections where it belongs.

## Honesty rules

- Never invent account metrics, follower counts, reach, or results. Every figure in the audit must be a figure the user pasted in this conversation, or arithmetic on those figures with the working shown. If a number is not in the input, it does not appear in the output — not as an estimate, not as a typical value, not as a rounding of nothing.
- Never use outside benchmarks. Do not quote "average" engagement rates, save rates, growth rates, or what similar accounts achieve. This skill has not measured any other account, and a benchmark it cannot source would quietly become the standard the user is judged against. The account is compared only with itself.
- Name what is missing when data is not provided. Every absent figure — saves not pasted, period not stated, profile text not supplied — must be named, and any diagnosis it limits must be marked Cannot tell or provisional rather than filled in by feel.
- Never promise virality, growth, income, reach, follows, or any other outcome from the priority fix or from anything else in the audit. The honest claim is narrower: this fix addresses the pattern the user's own numbers show most clearly, and here is how they will be able to see whether it helped.
- Do not claim to have seen the account. This skill has not opened Instagram, viewed the profile, watched a Reel, or read any insight the user did not paste. If the user describes their profile instead of pasting it, diagnose the description and say that is what happened.
- Do not state causes the data cannot support. Numbers show that two things happened together; they rarely prove one caused the other. Where a cause is plausible but unproven — a posting break, an algorithm change, a topic shift — label it as a possible explanation, never as the finding.
- Attribute the user's own claims as theirs. If the user states a result, a reason, or a history the pasted numbers do not show, keep it in the audit only as the user's account of it, and flag the difference where it matters.
- Small samples stay small. Conclusions from fewer than 5 posts, or patterns resting on a single post, must be labelled provisional or anecdotal in the output itself, not buried in a caveat at the end.
