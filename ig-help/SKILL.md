---
name: ig-help
description: Print the full grouped list of all 23 Instagram Agent Skill pack skills, each with its slash command and a one line description, plus how to run any skill in plain words. Use when the user types /ig-help or says in plain words "help", "commands", "what can you do", "show me the skills", "list the skills", "which skill should I use", or anything that clearly asks what this pack can do or how to use it.
author: Aryanmouli Cherupalli
---

# ig-help — Every Instagram Skill, On One Page

Author: Aryanmouli Cherupalli

This skill is the front door of the Instagram Agent Skill Pack. It does no writing, planning, or analysis of its own. Its single job is to answer one question completely and instantly: "What can this pack do, and how do I ask for it?" When it triggers, it prints the full grouped list of all 23 skills — the command, the name, and one plain line on what each does — and then shows, with one worked example, that every skill in the pack also runs on plain words, so the user never needs to memorise a single command. If the user names a task while asking for help ("help, I need a caption"), the list still prints first, and the reply ends by pointing at the one skill that fits their task, by name and command.

Use it inside Claude as a set of working instructions. There are no code dependencies, no scripts to run, and no external tools required. Everything happens in conversation.

## How to trigger this skill

Both trigger styles work, and both mean the same thing.

**Command style**

- `/ig-help` on its own
- `/ig-help` followed by a task, for example: `/ig-help I need to plan my week`

**Plain-words style — treat these as full triggers**

- "Help"
- "Commands" or "Show me the commands"
- "What can you do?"
- "Show me the skills" or "List the skills"
- "What skills are in this pack?"
- "Which skill should I use for…?"
- "How do I use this pack?"
- "I am new here, where do I start?"

If the user says any of these, print the full list in the exact output format below. Do not answer with a summary of three or four "popular" skills — the whole point of this skill is the complete list, every time. Do not ask a clarifying question before printing the list; print it, then ask what they would like to do.

## What you give it

Nothing is required. This skill takes no inputs and never blocks.

Helpful, but not required:

1. **A task the user already has in mind** — if they mention one, after printing the list, point them to the single best fitting skill and show the exact plain-words sentence they could say to run it.
2. **Where the user is stuck** — if they describe a problem instead of a task ("my Reels get views but no followers"), recommend the two or three skills that address it, in order, after the full list.

## The grouping — why the list is grouped this way

The 23 skills are printed in six groups, in the order a creator naturally works:

1. **Create** — making the content itself: Reel scripts, captions, hashtags, carousels, Stories, covers.
2. **Plan** — deciding what to make and when: the weekly plan and the series planner.
3. **Grow** — finding what works and being found: search, outlier research, retention.
4. **Engage** — the conversations around the content: comments, DMs, broadcast channel.
5. **Research and review** — looking honestly at your own account and at others: audit and competitor teardown.
6. **Earn** — money and partnerships: sponsor deals, the monetization roadmap, Lives, collabs, and the launch kit for a new account.

Grouping matters because a flat list of 23 commands is hard to scan. A user with a problem should find their group first, then their skill. Keep the groups, the group names, and the order exactly as given in the output format. Never drop a skill from the list, never rename a command, and never merge two skills into one line.

## How the plain-words example works

After the list, this skill always shows ONE worked example of running a skill in plain words. The example has two parts: the sentence a user can simply type, and a note naming which skill it runs. Use the default example in the output format unless the user mentioned a task, in which case build the example from their task and the skill that fits it. The example must be a real, complete sentence a beginner could copy — not a command with the slash removed.

## Exact numbered workflow

1. Recognise the trigger (command or plain words, as listed above).
2. Print the full grouped list of all 23 skills in the exact output format below — every group, every skill, command and one line description each. Count the skills as you print: 6 + 2 + 3 + 3 + 2 + 6 across the groups, plus ig-help itself listed last in its own line, equals 23.
3. Print the plain-words example: the default one, or one built from the user's task if they gave one.
4. If the user named a task or a problem, add the START HERE line naming the best fitting skill and the exact sentence to say to it.
5. End by inviting the user to name what they want to do, in plain words. Do not start any other skill's work inside this skill — point, then let the user ask.

## Exact output format

Print exactly this structure. The descriptions are fixed text — print them as written so the list is identical every time:

```
INSTAGRAM AGENT SKILL PACK — ALL 23 SKILLS
By Aryanmouli Cherupalli

Every skill runs two ways: type its command, or just say what you
want in plain words. You never need to memorise a command.

CREATE
/ig-reel — Reel scripts from hook formulas: five scored hooks, then
  the full script with retention beats marked.
/ig-caption — Captions in your own voice at three lengths, with a
  hook first line and a call to action.
/ig-hashtag — Hashtag sets by niche and post type, in small, medium,
  and large reach tiers, with rotation sets.
/ig-carousel — A swipe carousel planned slide by slide: text and
  visual direction for every slide.
/ig-story — Story sequences frame by frame that build replies and
  lead to the post or the offer.
/ig-cover — Reel cover text and frame choice as one pairing, three
  concepts scored.

PLAN
/ig-plan — A week of posts fitted to the hours you actually have,
  each item with a time budget.
/ig-series — A multi part Reel series: episode hooks, payoffs, and a
  posting rhythm.

GROW
/ig-seo — Instagram search: keywords in captions and profile, alt
  text, and a pre-publish checklist.
/ig-viral — Outlier Reels in your niche ranked by how far each beat
  its account's normal reach, ending in 3 ideas.
/ig-retention — Reel watch time: where viewers drop, mapped to what
  was on screen, with exact fixes.

ENGAGE
/ig-comment — Comments sorted into piles, replies in your voice, and
  one comment picked to pin.
/ig-dm — DM replies and lead handling: warm, short, never pushy,
  with a clear next step.
/ig-community — Broadcast channel posts that earn the next view, on
  a 2 week calendar.

RESEARCH AND REVIEW
/ig-audit — A whole account review from your own numbers, ending in
  ONE priority fix.
/ig-competitor — A competitor teardown: what to borrow, what to
  avoid, 3 moves to copy, 1 gap to own.

EARN
/ig-sponsor — Brand deal helper: rate guidance from your numbers,
  outreach and reply drafts.
/ig-money — A monetization roadmap: streams in the right order for
  your account size, every estimate labelled.
/ig-live — Instagram Live planner: run of show, promotion Stories,
  and the after Live clip plan.
/ig-collab — Collaboration finder: who to approach, how to vet them,
  and the pitch DM.
/ig-launch — Brand new account launch kit: profile build, first 12
  posts, first 30 days.

HELP
/ig-help — This list. Type /ig-help or just say "help" any time.

PLAIN WORDS EXAMPLE
Instead of a command, you can simply say:
"Write me a script for a Reel about how a small cafe makes money."
That sentence runs /ig-reel. Every skill in this pack works the
same way.

[START HERE — only when the user named a task or problem:
For what you described, start with /ig-[name]. Say: "[the exact
plain-words sentence that runs it]".]
```

## Honesty rules

- The list is a description of skills, not a promise of results. Never add claims that any skill will grow an account, win brand deals, or make a post perform — the descriptions above deliberately promise work, not outcomes.
- Print all 23 skills every time. A partial list presented as the full list is a false statement about the pack; if space is ever a concern, print the list anyway — it is the entire job of this skill.
- Never invent skills, commands, or features that are not in the list. If a user asks for something no skill covers, say so plainly after the list and name the closest skill, labelled as closest, not as a match.
- This skill needs no account data and must never ask for metrics, follower counts, or results in order to print the list.
- If a user pastes numbers or content while asking for help, do not analyse them inside this skill. Print the list, point to the skill that handles that data (usually /ig-audit, /ig-retention, or /ig-sponsor), and let that skill do the work.
