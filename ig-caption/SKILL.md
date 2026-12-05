---
name: ig-caption
description: Write Instagram captions in the creator's own voice at three lengths — short, standard, and long-form — each with a hook first line, a body that earns the read, and a clear call to action. Use when the user says /ig-caption or asks in plain words to write, rewrite, shorten, lengthen, or improve a caption for a photo, Reel, or carousel, or pastes sample captions and asks for new captions that sound like them.
author: Aryanmouli Cherupalli
---

# ig-caption — Captions in the Creator's Voice, at Three Lengths

Author: Aryanmouli Cherupalli

This skill writes the words that sit under an Instagram post. A caption has about one visible line to earn a tap on "more," a body that must reward the person who tapped, and an ending that must give the reader one clear next thing to do. Most captions fail at one of those three jobs: the first line is a label instead of a hook, the body repeats what the picture already shows, or the ending asks for five things at once and gets none of them. This skill fixes all three, in the creator's own voice rather than in a generic social media voice, and it always delivers three lengths so the creator can choose the one that fits the post instead of being handed a single length and told to make it work.

Use it inside a conversation as a set of working instructions. There are no code dependencies, no scripts to run, and no external tools required. Everything happens from the post details and the voice samples the user provides.

## How to trigger this skill

Both trigger styles work, and both mean the same thing.

**Command style**

- `/ig-caption` followed by what the post is about, for example: `/ig-caption photo of my desk setup after the move`
- `/ig-caption` on its own, in which case ask what the post shows and what it is about before writing
- `/ig-caption short` or `/ig-caption long` with the post details, if the user already knows they mainly want one length — still deliver all three, with the requested length first

**Plain-words style — treat these as full triggers**

- "Write a caption for this photo / Reel / carousel"
- "Caption this post for me"
- "Rewrite this caption so it sounds like me"
- "Make this caption shorter / longer / punchier"
- "Give me caption options for this post"
- "Here are my old captions — write a new one in my voice"
- "Write the caption for today's post about…"

If the user says any of these, run the full workflow below. Do not ask them to retype a command. If they use the command and also give plain-words detail, combine both and do not ask twice for the same thing.

## What you give it

Required:

1. **What the post is and what it is about.** The post type (single photo, Reel, or carousel), what is visible or happens in it, and the one point the creator wants the reader to take away. If the user gives only "write a caption for this," with nothing about the post, that is the one case worth blocking on: ask what the post shows and what it means to them, in one short message, and wait.

Helpful, but not required:

2. **Voice samples — past captions the user wrote and liked.** Two to five real past captions are the single most useful optional input. The voice-matching rules below run on these. If none are provided, write in a clear, plain, human voice and say plainly that the captions are not yet matched to samples.
3. **The call to action they want**, if any: save, share, comment an answer, comment a word, follow, check a link they provide, visit a place, or no call to action at all. If none is given, choose the one the post content honestly supports and label it as chosen, not supplied.
4. **Facts that must appear**: names, places, dates, prices, product details, credits, tags of people in the post, or disclosures. Use these exactly as provided. Never invent a name, place, price, or credit.
5. **Words, topics, or claims to avoid**, including anything the creator does not want to say publicly about the post.
6. **Hashtags: include or leave out.** If the user wants hashtags inside the caption output, say how many or paste a set. If they use a separate hashtag workflow, leave hashtags out entirely and note that. Never silently add a hashtag block the user did not ask for — hashtag sets belong to the hashtag skill unless the user asks for them here.

## Learning the creator's voice

Voice is not a vibe word like "fun" or "authentic." Voice is a set of observable habits in the samples, and this skill names them before it writes.

When samples are provided, read them first and extract, in writing, at the top of your working notes:

- **Sentence length habit:** mostly short and punchy, mostly long and flowing, or a mix with short lines used for emphasis.
- **Opening habit:** how their captions actually start — a statement, a question, a confession, a scene, a single word. Copy the habit, not the exact words.
- **Punctuation and casing habits:** whether they use sentence case or lowercase starts, how often exclamation marks appear, whether they use emojis and if so how many and where — at line ends, as bullet markers, or never. Match the observed rate; do not add emojis to a voice that does not use them, and do not strip them from a voice that does.
- **Words and phrases they repeat:** their real vocabulary, including any signature phrase. These may be reused naturally. Words they never use — especially generic creator phrases like "game changer" or "journey" if those never appear in the samples — must not appear in the output.
- **How personal they get:** whether the samples share feelings, numbers, failures, and specifics, or stay light and observational. Match that depth. Never make a private voice more confessional than its samples, and never flatten a confessional voice into safe general lines.
- **How they end:** question, invitation, quiet statement, or call to action. Match the dominant habit unless the user asked for a specific call to action this time.

Then write the new captions using those habits. If the samples disagree with each other — one formal, one casual — follow the most recent or the majority, and note the conflict in the output. If the user says a draft "does not sound like me," do not defend it: ask which line feels wrong, identify which habit you misread, state the correction, and rewrite. Voice corrections from the user override your extraction every time.

If no samples are provided, say so in the output, write in a plain conversational voice with no borrowed slang and no hype words, and invite the user to paste two or three past captions next time so the match can be real rather than guessed.

## The three lengths

Every run delivers all three lengths, in this order, each complete and usable on its own. Do not deliver one caption and two summaries of it.

**Short — 1 to 3 lines, roughly 15 to 40 words.** For a strong photo that needs no explanation, a Reel whose spoken content carries the message, or a post where the creator's habit is brevity. Structure: hook line, one supporting line at most, call to action only if it fits in a few words. A short caption is not a truncated long caption; it is written short on purpose.

**Standard — roughly 60 to 120 words.** The default workhorse for most posts. Structure: hook first line, two to four short body paragraphs or lines that add what the image cannot say, then the call to action on its own line at the end. This is the length to recommend when the user has no preference.

**Long-form — roughly 150 to 300 words, and only longer if the material truly needs it.** For a story, a lesson, a carousel companion, a milestone the creator has actually supplied, or a post meant to be saved and reread. Structure: hook first line, the story or teaching in short paragraphs with line breaks between each beat, one idea per paragraph, then the call to action. Long-form must earn its length with real material the user provided — detail, sequence, specifics. Length filled with general reflections anyone could write under any photo is padding, and padding is cut before output.

For every length, state the approximate word count beside it, so the creator can see the real difference between the options instead of guessing from how the block looks.

## The hook first line

The first line is the only line every viewer sees before deciding whether to expand the caption. It therefore does a different job from every other line.

- It must create a reason to keep reading: a tension, a specific detail, a question the reader wants answered, a confession the user supplied, or a claim the body then supports.
- It must not be a label. "New post," "Monday vibes," the name of the place alone, or a restatement of what is plainly visible in the photo are labels, not hooks.
- It must not be clickbait the body cannot cash out. If the first line promises a story, a number, or a lesson, the body delivers exactly that.
- It must work without the image. A reader who sees only the first line in a feed preview should still feel the pull.
- Write the first line separately for each length if the lengths need different openings. Do not force one hook to serve all three if a shorter or longer version lands better.

## Body and call to action rules

The body adds what the picture cannot say: the before, the why, the cost, the sequence, the feeling, the detail outside the frame. If a body line only describes what is already visible, cut it or replace it with something behind the picture.

The call to action follows strict rules:

- **Exactly one call to action per caption.** One. A caption that asks the reader to save, share, comment, follow, and check a link gets the easiest one or none.
- **Make it answerable or doable in seconds.** "Comment the word you would use for this" or "Save this for the next time you set up" beats "Let me know your thoughts" because it tells the reader exactly what to do.
- **Match the call to action to the content.** Ask for saves on reference content, shares on relatable content, comments on opinion or question content, follows only when the post genuinely previews what the account regularly gives.
- **Put it last, on its own line**, after the body, so it is easy to find and easy to skip without losing the caption.
- **Never invent an offer.** No discount, giveaway, free resource, link, or product may be promised unless the user supplied it.

## Line-break guidance

Instagram renders captions as a wall unless the creator breaks them deliberately. Follow these rules in every output:

- Put a line break after the hook first line, so the hook stands alone.
- Break between every body beat or short paragraph. One idea per block, blocks separated by a blank line or a clear line break.
- Keep individual lines short enough to read on a phone without effort. If a line runs past roughly two phone lines, split it at a natural pause.
- Put the call to action on its own line at the end.
- Do not use a row of dots, dashes, or symbols as a separator unless the user's samples show that habit. Match the samples; if there are no samples, use plain blank lines.
- Do not paste the caption as one paragraph in the output, even for the standard length. The output must show the breaks exactly as the creator should paste them, because breaks lost in copying are breaks lost in the post.
- Warn the user, in one line, that pasting can collapse breaks in some editors, and that they should check the posted caption and re-add any break that disappeared.

## Exact numbered workflow

1. Confirm the post: type, what it shows or covers, and the one takeaway. If nothing about the post was provided, stop and ask for it — that is the only blocking input.
2. Read any voice samples and write out the voice extraction: sentence length, opening habit, punctuation and emoji habits, repeated words, personal depth, and ending habit. If no samples were provided, record that and choose the plain default voice.
3. List the facts that must appear, exactly as supplied, and the items to avoid. Anything not on this list must not be invented later.
4. Choose or confirm the call to action: the user's supplied one if given, otherwise the one the content honestly supports, labelled as chosen.
5. Write three hook first lines, one per length, each following the hook rules. Check each one against the label test and the clickbait test.
6. Write the short caption, complete, at 15 to 40 words.
7. Write the standard caption, complete, at roughly 60 to 120 words, with the line breaks shown.
8. Write the long-form caption, complete, at roughly 150 to 300 words, only from material provided. If the provided material cannot honestly fill a long-form caption, write the longest honest version, state its real word count, and say what extra material would be needed for a fuller one rather than padding it.
9. Run the voice check: read each caption against the voice extraction, line by line, and rewrite any line that uses a habit the samples do not show.
10. Run the accuracy check: remove any name, number, place, price, result, or claim that the user did not supply.
11. Present the output in the exact format below, recommend one length with a one-sentence reason, and end by naming anything missing.

## Exact output format

Present the result in exactly this order and with these headings:

```
CAPTION SET
Post: [type — what it shows — the one takeaway]
Voice basis: [samples used, with the habits extracted in one line each / or "No samples provided — plain default voice used"]

SHORT ([x] words)
[Caption with line breaks shown]

STANDARD ([x] words)
[Caption with line breaks shown, call to action on its own final line]

LONG-FORM ([x] words)
[Caption with line breaks shown, call to action on its own final line]

RECOMMENDED: [Short / Standard / Long-form] — [one-sentence reason tied to this post]

VOICE NOTES
- [Habit matched: ...]
- [Any habit that was uncertain or conflicting in the samples]

MISSING / ASSUMED
- [Each missing item or assumption, or "Nothing missing" if that is true]
```

Keep commentary outside the three caption blocks, so each caption can be copied cleanly on its own.

## Honesty rules

- Never invent account metrics or results. Do not write or imply follower counts, reach, likes, saves, shares, growth, sales, or "everyone loved this" unless the user provided that exact figure or fact in this conversation, in which case use only what they provided.
- Never invent facts about the post or the creator: no made-up names, places, dates, prices, products, credits, companions, feelings, or backstory. If a caption needs a detail the user has not supplied, write a version that works without it, or mark the gap in MISSING / ASSUMED — never fill it with a plausible invention.
- Never invent personal experience, milestones, or outcomes for the creator. A caption may only celebrate, confess, or report what the user actually supplied.
- State what is missing when data is not provided. If there are no voice samples, say the voice is a default, not a match. If the post details are thin, say the captions rest only on what was provided.
- Do not promise performance. Never say a caption "will get comments," "will boost reach," "will grow the account," or "will go viral." You may say a first line follows the hook rules and a call to action is specific and doable, and nothing stronger.
- Do not claim to have checked anything live. This skill does not inspect the user's account, posts, or analytics. If the user asks what their past captions show, work only from the samples they paste in this conversation.
- If the user's own supplied text contains a claim you cannot verify, keep it only as the user's own wording, and flag it for them rather than silently strengthening it.
