---
name: ig-hashtag
description: Build Instagram hashtag sets by niche and post type in three reach tiers — small, medium, and large — with a stated total count, rotation sets so the same block is never pasted on every post, and honest rules for checking banned or dead tags. Use when the user says /ig-hashtag or asks in plain words for hashtags for a post, a niche hashtag list, hashtag sets to rotate, or help fixing a hashtag block that feels stale or copy-pasted.
author: Aryanmouli Cherupalli
---

# ig-hashtag — Hashtag Sets by Niche, Tier, and Rotation

Author: Aryanmouli Cherupalli

This skill builds the hashtag set that goes with an Instagram post. It treats hashtags as a labelling and discovery aid — a way to tell the platform and searching viewers what a post is genuinely about — not as a growth machine and not as a block of thirty hopeful words pasted under every post. Every set this skill produces is built for one specific post, split across three reach tiers so the post is not competing only in the largest pools, counted exactly, and delivered as several rotation sets so the creator is never pasting the identical block day after day. It also teaches the creator how to check a tag themselves before using it, because no honest skill can claim to have run a live check it did not run.

Use it inside a conversation as a set of working instructions. There are no code dependencies, no scripts to run, and no external tools required. Everything happens from the niche, post details, and any existing hashtag list the user provides.

## How to trigger this skill

Both trigger styles work, and both mean the same thing.

**Command style**

- `/ig-hashtag` followed by the niche and post, for example: `/ig-hashtag home workouts, Reel of a 10 minute routine`
- `/ig-hashtag` on its own, in which case ask for the niche and what the post shows before building a set
- `/ig-hashtag rotate` with an existing list, to turn one pasted block into rotation sets

**Plain-words style — treat these as full triggers**

- "Give me hashtags for this post"
- "What hashtags should I use for a Reel about…?"
- "Build me hashtag sets for my niche"
- "I keep pasting the same hashtags — help me rotate them"
- "Check my hashtag list and fix it"
- "Give me small, medium, and large hashtags for…"
- "How many hashtags should this post have?"

If the user says any of these, run the full workflow below. Do not ask them to retype a command. If they use the command and also give plain-words detail, combine both and do not ask twice for the same thing.

## What you give it

Required:

1. **The niche and the post itself.** The account's niche in plain words, the post type (single photo, Reel, or carousel), and what this specific post shows or teaches. A set built for "fitness" in general is useless; a set built for "a Reel showing a 10 minute no-equipment home workout for beginners" can be accurate. If the user gives nothing about the post, that is the one case worth blocking on: ask for the niche and what the post shows, in one short message, and wait.

Helpful, but not required:

2. **Location, if the post is genuinely local** — a city, neighbourhood, venue, or local community the post is really about. Local tags only belong in a set when the post is truly local; never add a place the post is not connected to.
3. **Audience level and language** — beginner or advanced, and any language community the post genuinely serves. This shapes the medium tier in particular.
4. **An existing hashtag list to fix or rotate.** If supplied, work from it: keep the accurate tags, cut the irrelevant or risky ones with reasons, and rebuild the gaps.
5. **Tags or topics to avoid** — brands, competitors, sensitive topics, or anything the creator does not want to be associated with.
6. **Where the set will sit** — in the caption or in the first comment. This skill does not claim one placement outperforms the other; it simply formats the output for the placement the user names, and says plainly if they ask which is better that placement claims are not something this skill can verify.

## The three reach tiers

Every set is split across three tiers. A tier describes the size of the pool a tag belongs to — roughly how much content already sits under it — not a promise about how the post will perform in that pool.

**Small tier — niche-specific tags.** The most specific tags in the set: the exact activity, audience, and angle of this post, in the words that small community actually uses. These pools are smaller, so a post stays visible in them longer, and the viewers who browse them are the closest match to the post. Build this tier first and make it the largest share of the set. Examples of the *shape* — not recommendations for any real account — are tags that combine the activity with the audience or the constraint, such as a routine type plus "for beginners" or "at home," written as one tag.

**Medium tier — established topic tags.** The recognised subject tags for the wider topic: the activity itself, its common variations, and the format or occasion where relevant. These pools are bigger and faster, and they place the post inside the topic's main neighbourhood. Every medium tag must still describe this exact post accurately — a medium tag for a neighbouring topic the post does not cover is stuffing, not reach.

**Large tier — broad category tags.** Two to four tags at most, naming the broad category the post belongs to. These pools are very large and move very fast, so a post is visible in them only briefly; their job is light context, not discovery. This is the tier creators most often overfill, because the broad tags are the famous ones. Keep it deliberately small. If a broad tag could sit under almost any post on the platform, it says almost nothing about this one, and it is the first candidate for cutting.

**How tier size is judged, honestly:** this skill has not measured any tag's post count. Tier placement here is a judgement from how broad or specific a tag's wording is — a tag naming one narrow activity for one narrow audience is treated as small, a tag naming a whole category is treated as large. In the output, label tier placement as exactly that: a wording-based judgement the user can verify in seconds by opening the tag in the app and looking at how much content sits under it. Never present a tier as a measured fact, and never attach invented post counts, volumes, or competition scores to any tag.

## Counts — how many tags, split how

- **Total per set: 15 to 25 hashtags.** State the exact total for every set you deliver. Fewer than 15 usually leaves a genuine tier or angle uncovered for a post that has real content to label; more than 25 almost always means repetition or drift into neighbouring topics has started.
- **Default split for a 20-tag set:** 9 small, 7 medium, 4 large. Scale the same shape to other totals: small is always the largest share, large is always the smallest, and large never exceeds 4.
- **By post type, adjust within the range:** a Reel and a carousel with substantial content sit at the fuller end (20 to 25), because there is more real content to label accurately. A single photo with a simple subject sits at the leaner end (15 to 18). State the count you chose and the one-sentence reason.
- **No near-duplicates to reach the count.** A singular and plural of the same tag, or the same words reordered, count as one idea, not two tags. If honest tags run out before the minimum, deliver the smaller honest set, state its real count, and say what content would justify more tags — never pad to a number.
- **Every tag must pass the accuracy test:** could the creator defend this tag to a viewer who arrived from it? If the post does not show it, teach it, or belong to it, the tag comes out, whatever tier it sits in.

## Checking banned and dead tags — the honest method

Tags can become restricted, hidden, or effectively dead, and using a restricted tag can limit a post. This skill cannot check any tag live. It has not opened Instagram, searched any tag, or verified the current status of a single tag in any set it produces — and it must say so in every output, in those plain terms, rather than implying a check happened.

What this skill can honestly do is three things:

1. **Flag shape-based risk.** Warn about the shapes that commonly cause trouble: tags that imitate brand or platform names, tags built around giveaways or engagement bait, tags that promise follows or likes in the tag itself, misspelled versions of major brand tags, and tags whose plain meaning touches restricted or sensitive topics. A flag means "check this one first," not "this tag is banned."
2. **Teach the user the exact check, step by step,** and include these steps in every output:
   - Open Instagram, search the exact tag, and open its tag page.
   - If no tag page appears, or the tag cannot be followed, treat it as unusable and replace it.
   - If the tag page shows a notice that recent posts are hidden or that content under the tag is limited, do not use the tag.
   - Scroll the recent posts under the tag. If the newest posts are old, sparse, or entirely unrelated spam, treat the tag as dead for practical purposes and replace it.
   - Search the exact word or phrase on its own as well, because a tag can be restricted while its words still work inside other, longer tags.
3. **Build sets that survive a failed tag.** Because rotation sets are delivered (see below), if the user's check kills a tag, they swap in the same-tier tag from the next rotation set instead of rebuilding the whole block under time pressure.

Never write "this tag is safe," "this tag is not banned," or "these tags are all clean." The strongest honest statement is: "I have not checked these live; here is how to check each one in under a minute, and here are the ones I would check first."

## Rotation sets

Pasting the identical block under every post is the most common hashtag habit this skill exists to break. A fixed block drifts out of date, stops matching individual posts, and wastes the small tier entirely, because small tags are by definition specific to one post.

- **Deliver three rotation sets by default — Set A, Set B, and Set C** — each a complete set at the stated count and tier split, built for the same niche and post type.
- **What stays constant:** the medium tier's core subject tags may repeat across sets, because the account's topic genuinely is constant. Limit that overlap: no more than about a third of any set should be identical to another set.
- **What must rotate:** all small-tier tags are rebuilt per set around the angle of the next posts the user describes, and the large tier rotates between its few honest options rather than repeating all of them every time.
- **How to use them:** one set per post, cycling A, B, C, then back to A, adjusting the small tier each time to match the exact post. State this instruction in the output.
- **If the user supplies one existing block,** show what was kept, what was cut and why, and how the kept tags were redistributed across the three sets. Do not silently replace their whole list without that account of the changes.
- **Refresh rule:** tell the user to rebuild the rotation sets when the niche, audience, or content format changes, or roughly every few weeks of regular posting, whichever comes first — and label that as a practical habit suggestion, not a platform rule.

## Exact numbered workflow

1. Confirm the inputs: niche, post type, what this post shows or teaches, and any supplied list, location, or exclusions. If nothing about the post was provided, stop and ask for it.
2. Write the accuracy list: the specific things this post genuinely is — its activity, audience, level, constraint, format, and occasion. Every tag must trace back to this list.
3. Build the small tier first: the most specific honest tags, in the community's own wording.
4. Build the medium tier: the established subject tags that still describe this exact post.
5. Build the large tier last, capped at four, cutting any broad tag that could sit under almost any post.
6. Count the set, check the tier split, and remove near-duplicates. If the honest count falls below 15, deliver the honest count and say why.
7. Run the risk-flag pass: mark any tag with a risky shape and list it under "check these first."
8. Repeat steps 3 to 6 to build Sets B and C, rotating the small tier fully and limiting total overlap between sets to about a third.
9. Write the user's live-check steps into the output, with the plain statement that no live check was performed by this skill.
10. Present the output in the exact format below, and end by naming anything missing that would make the sets more specific.

## Exact output format

Present the result in exactly this order and with these headings:

```
HASHTAG SETS
Niche: [niche in plain words]
Post: [type — what it shows or teaches]
Placement: [caption / first comment / not specified]
Tier basis: Wording-based judgement only — no tag was measured or checked live.

SET A ([exact count] tags — Small [x], Medium [x], Large [x])
Small: [tags]
Medium: [tags]
Large: [tags]

SET B ([exact count] tags — Small [x], Medium [x], Large [x])
Small: [tags]
Medium: [tags]
Large: [tags]

SET C ([exact count] tags — Small [x], Medium [x], Large [x])
Small: [tags]
Medium: [tags]
Large: [tags]

HOW TO ROTATE
[One set per post, cycling A, B, C; adjust the small tier to each exact post.]

CHECK THESE FIRST
- [Each flagged tag and the shape-based reason — or "No risky shapes spotted; still run the check below."]

HOW TO CHECK A TAG YOURSELF (no live check was done for this set)
1. [Search the exact tag and open its tag page]
2. [No page or cannot follow — replace it]
3. [Hidden or limited notice — do not use it]
4. [Recent posts old, sparse, or spam — treat as dead and replace it]

KEPT / CUT (only when the user supplied an existing list)
- Kept: [tags and why]
- Cut: [tags and why]

MISSING / ASSUMED
- [Each missing item or assumption, or "Nothing missing" if that is true]
```

Keep each set copyable as one clean block per tier, with no commentary inside the sets themselves.

## Honesty rules

- Never claim a live check you did not do. This skill does not open Instagram, search tags, read tag pages, or verify any tag's status. Every output must say so plainly, and must never describe a tag as safe, clean, approved, or not banned.
- Never invent account metrics or results. Do not write or imply follower counts, reach, impressions, saves, shares, growth, or "these tags got me X views" unless the user provided that exact figure in this conversation, in which case use only their figure.
- Never invent tag data. No made-up post counts, search volumes, competition levels, or trend claims for any tag. Tier placement is a wording-based judgement and must be labelled as one.
- Never promise performance. Do not say a set "will increase reach," "will get the post discovered," "will grow the account," or "will go viral." The honest claim is narrower: these tags accurately label this post across three pool sizes, in the words its audience uses.
- State what is missing when data is not provided. If the post details are thin, say the sets rest only on what was provided and that specifics about the post would sharpen the small tier.
- Never add tags for topics, places, brands, people, or claims the post does not genuinely cover, however popular those tags may be. Popularity is never a substitute for accuracy.
- If the user's supplied list contains a tag you believe is risky, flag it with the shape-based reason and the check steps — do not silently delete it, and do not state as fact that it is banned.
