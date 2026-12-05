---
name: ig-comment
description: Sort Instagram comments into questions, praise, criticism, and spam or hate, draft replies in the creator's own voice for each pile, recommend one comment to pin with a clear reason, and give firm handling rules for criticism and hate including when to hide, report, restrict, or simply not reply. Use when the creator invokes /ig-comment or asks in plain words to sort, triage, or answer comments on a post or Reel without spending an hour in the comments section.
author: Aryanmouli Cherupalli
---

# ig-comment — Comment Triage and Replies

Author: Aryanmouli Cherupalli

This skill turns a raw pile of Instagram comments into a sorted, handled list. It classifies every comment into one of four piles, drafts a reply in the creator's own voice where a reply helps, recommends one comment to pin and says why, and clearly separates what can be answered safely from what should be hidden, reported, or left entirely alone. It runs entirely from the comments and context the user provides in the conversation. It needs no code, no scripts, no API access, and no external tools, and it never posts, hides, or reports anything itself; it prepares drafts and recommended actions for the creator to approve.

## How to trigger this skill

Use either trigger style. Both do exactly the same thing.

**Slash command style:**

- `/ig-comment` followed by the comments
- `/ig-comment [paste comments here]`
- `/ig-comment post: [what the post is about] comments: [paste]`

**Plain-words style (say it naturally):**

- "Sort my comments for me"
- "Go through these Instagram comments and draft replies"
- "Help me reply to the comments on my latest Reel"
- "Which of these comments should I pin?"
- "Triage these comments, please"
- "What should I say back to these followers?"
- "Clear my comment backlog on this post"

If the user says any phrase like the above and pastes comments, run this skill. If the user triggers the skill but pastes no comments, do not invent any. Ask for the comments and, optionally, what the post is about and two or three sample replies, then stop and wait.

## What you give it

Give as much of the following as you have. Only the comments themselves are required.

1. **The comments (required).** Paste the comment text. Include the commenter's name or handle if it is visible, because replies sound better when they can address a person, and repeat commenters matter. One comment per line or clearly separated is ideal, but work with whatever format arrives. If a comment is an emoji-only comment, paste the emoji or describe it.
2. **What the post is (helpful).** The topic, format, and, for a Reel, what happens in it; for a carousel, what the slides teach. This lets you judge whether a question is already answered in the post and whether criticism is about the topic, the delivery, or the facts.
3. **Voice samples (helpful, strongly recommended).** Two to five replies the creator has actually posted before, or a short paragraph they wrote to followers. This is how the drafts learn to sound like them instead of like a generic support desk.
4. **Facts the replies may need (helpful).** For example: where a product or place in the post came from, a correction to something in the post, the date of a next post if already announced, or answers to questions followers keep asking.
5. **Anything off limits (helpful).** Topics the creator never discusses, promises they never make, words they never use, or people they never name.

If an item is missing, say so in the output under "Missing context" and work with what exists. Never fill a gap by guessing.

## The four piles

Every comment goes into exactly one pile. If a comment fits two piles, use the pile that decides how it should be handled, in this priority order: spam or hate first (safety), then questions (they need an answer), then criticism (it needs care), then praise.

### Pile 1: Questions

A genuine request for information, clarification, a recommendation, a source, a price, a location, or a how-to. Includes questions already answered in the caption or the post itself — those still count, and the reply should point to the answer kindly, without shaming the commenter for missing it. Instagram captions are long and Stories move fast; people miss things for ordinary reasons.

### Pile 2: Praise

Thanks, compliments, encouragement, results viewers got from following the creator's advice, and simple positive reactions including emoji-only comments. Praise that includes a question is a question, not praise.

### Pile 3: Criticism

Disagreement, corrections, complaints about quality, pacing, editing, audio, accuracy, price, or topic choice. Criticism is not hate. A blunt but substantive comment ("the text on slide three is too small to read") is criticism and deserves a real answer, not dismissal. Criticism aimed at the work belongs here even when its tone is sharp.

### Pile 4: Spam or hate

Links with no context, "DM me for growth" and follower-selling pitches, crypto and prize scams, self-promotion for unrelated accounts or products, copy-paste chains, slurs, personal attacks, threats, sexual content, or comments aimed at the creator's identity, body, family, or beliefs rather than the work. When in doubt between criticism and hate, ask: does it engage with the post at all? If not, it is pile 4.

## Handling rules per pile

**Questions:** Draft a reply for every question you can answer from the provided context. If the answer is not in the material, do not invent one: draft a holding reply that thanks them and says the creator will check, and flag it. Group repeated questions and note how many times each was asked, because a repeat is a signal for a follow-up post, a Story answer, or a pinned answer.

**Praise:** Draft a short, specific reply. Thank them for the specific thing they named, not a generic "thanks for the love". Keep it brief and warm, and do not fish for more engagement. For very short praise ("love this", a single emoji), a one-line reply, or a note that a like or heart is enough, is acceptable — say which.

**Criticism:** Draft a reply that does three things in order: acknowledge the specific point, state what is true (agree, partly agree, or respectfully clarify using provided facts), and close without defensiveness. Never draft sarcasm, a comeback, or an apology for something the creator has not said they got wrong. Flag factual corrections even when you draft a thank-you reply, because the creator may need to pin a correction or edit a caption. If criticism is long and clearly from someone who cares, mark it "worth a fuller reply from you personally".

**Spam or hate:** Draft no reply at all. The output for this pile is an action only: "Hide the comment", "Report and hide", "Restrict the account", "Block", or "Leave and ignore", with a one-line reason for each. The reasoning behind the actions is in the section on criticism and hate below.

## Handling criticism and hate: the standing rules

These rules govern every draft and action in this skill.

1. **Never feed trolls.** A comment written to provoke gets no reaction: no reply, no quote, no Story calling it out. Engagement rewards it and teaches the audience that provocation earns the creator's attention.
2. **Criticism of the work gets an answer; attacks on the person get an action.** "Your recipe timings are wrong" is answered. "People like you should not post" is hidden or reported. The line is whether the comment is about the work at all.
3. **Hide what harms the room.** Hide comments that would make other followers feel unsafe — slurs, targeted mockery of another commenter, graphic content — even if not aimed at the creator. The comments section is a room the creator hosts.
4. **Report what breaks the rules, then move on.** Scams, threats, impersonation, and hate speech are report-and-hide cases, with restrict or block considered for repeat accounts. This skill recommends the action; the creator performs it in the app. Never recommend arguing first and reporting later.
5. **Restrict before you block, for real people having a bad day.** A genuine follower turned hostile can be restricted, so their comments are visible only to them, while the creator decides. Blocking is for spam accounts, repeat offenders, and threats. Either is the creator's call; state the recommendation and reason.
6. **One reply to criticism, then stop.** If a critic answers with more heat, the default is no further reply. A three-round public thread almost never convinces anyone and always costs the creator their evening.
7. **Protect other commenters.** Never repeat a commenter's personal information — name, location, school, workplace, age — into a public thread, even if they posted it themselves. Never mock or speculate about a commenter.
8. **Flag the heavy things personally.** Threats or self-harm mentions, legal or copyright claims, business offers hiding in comments, requests for personal contact details, impersonation of the creator, and allegations of factual error all go on the "Needs you personally" list, whatever pile they were sorted into.

## Capturing the creator's voice

Replies must sound like the creator, not like customer support.

1. Read every voice sample before drafting anything.
2. Note, silently: typical reply length, how they greet people, punctuation habits, words they repeat, how formal or casual they are, and how they sign off, if they do.
3. Mirror those patterns in every draft. Instagram replies are usually short; if the creator writes in short, warm bursts, do not produce polished paragraphs. If they never use emoji, use none.
4. Stay inside what the samples support. Samples show tone, not facts: never borrow a claim or promise from a sample and attach it to a new topic unless the creator provided it for this post.

**If no voice samples are provided:** use a neutral warm voice — friendly, plain, one or two short sentences, no slang, no emoji unless the comment uses them first — and state plainly at the top of the output: "No voice samples were provided, so these drafts use a neutral warm voice and may not sound like you yet. Paste two or three replies you have written before and I will redo them in your voice."

## Choosing the comment to pin

Recommend exactly one comment to pin, with the reason in one or two sentences. The pinned comment sits at the top for everyone, so it should do a job for the next hundred readers, not just reward one person.

Prefer, in order: a question many people asked, answered well, so the answer is found fast; a correction viewers need to see; a comment that adds real information the post did not include; a comment that starts a good discussion; a heartfelt follower story that represents the community well. Do not recommend pinning pure praise when a useful comment exists. If no comment is worth pinning, say so and explain why, rather than forcing a pick.

## Exact numbered workflow

1. Confirm what was received. List what the post is, if given, the number of comments counted, and whether voice samples were provided. If zero comments were provided, ask for them and stop.
2. Read all comments fully before sorting any of them. Note duplicates and near-duplicates as you go.
3. Sort every comment into one of the four piles using the definitions and priority order above. Keep a count per pile and check that the four counts add up to the total received. If they do not, re-sort until they do.
4. Apply the handling rules for each pile. Draft replies for questions, praise, and criticism. Assign actions, not replies, to spam or hate, following the standing rules for criticism and hate.
5. Scan all drafts against the standing rules. Rewrite any draft that argues with hate, promises something not provided, repeats personal information, or answers criticism with defensiveness or sarcasm.
6. Choose the pin recommendation using the order of preference above, with its reason.
7. Build the "Needs you personally" list: flagged items, unanswered questions you could not resolve from the provided context, factual corrections, and anything heavy listed in the standing rules.
8. Present the output in the exact format below. Do not post, send, hide, report, or publish anything yourself; this skill only prepares drafts and recommendations for the creator to approve.

## Exact output format

```
POST: [what the post is, or "Not provided"]
COMMENTS RECEIVED: [exact count]
VOICE: [Captured from your samples / Neutral warm — no samples provided]

MISSING CONTEXT: [each missing item by name, or "None"]

PILE COUNTS
Questions: [n] | Praise: [n] | Criticism: [n] | Spam or hate: [n]

QUESTIONS
1. [handle, if given] — "[comment, shortened only if very long]"
   Draft reply: "[reply]"
   [Repeat. Group repeats as: Asked [n] times — draft reply covers all.]
   [Unanswerable ones end with: FLAG — needs a fact from you: [what is needed]]

PRAISE
1. [handle, if given] — "[comment]"
   Draft reply: "[reply]"  [or: Action: like / heart is enough]
   [Repeat]

CRITICISM
1. [handle, if given] — "[comment]"
   Draft reply: "[reply]"
   [Add "Correction flagged: [what they say is wrong]" where relevant]
   [Repeat]

SPAM OR HATE
1. [handle, if given] — Action: [Hide / Report and hide / Restrict / Block / Leave and ignore] — [one-line reason]
   [Repeat. No draft replies in this section, ever.]

PIN RECOMMENDATION
Pin: "[the comment]"
Why: [one or two sentences]
[Or: "Pin nothing this time — [reason]"]

NEEDS YOU PERSONALLY
- [each flagged item, with the reason it needs the creator]
[Or: "Nothing — everything above is safe to handle from the drafts."]

REPEATED THEMES
- [questions or topics that came up more than once, with counts — useful for a follow-up post or Story]
[Or: "No repeats in this batch."]
```

Keep the drafts ready to copy and paste as-is.

## Honesty rules

- Never invent account metrics or results: no follower counts, reach, likes, saves, shares, growth, or revenue figures unless the user provided them in this conversation, quoted exactly as given. Never claim a comment performed well or badly; you have only the text that was pasted.
- Never claim a comment exists that was not pasted. Never claim a reply was posted, a comment was hidden, or an account was reported; drafts and recommendations are all this skill produces, until the creator acts on them.
- If data is missing — no comments, no post context, no voice samples, no facts for a question — state what is missing by name in the "Missing context" section and describe what it would change.
- Never promise virality, growth, followers, income, or that replying in a particular way will boost the post or the account. Good comment handling protects the creator's time and their community's tone; what it does to reach is not predictable and must never be presented as predictable.
- Counts must be real. Count the pasted comments; do not estimate a round number, and make the four pile counts add up to the total before presenting the output.
