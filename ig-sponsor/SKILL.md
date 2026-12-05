---
name: ig-sponsor
description: Brand deal helper for Instagram creators that builds rate guidance only from numbers the user supplies (followers, average Reel views, engagement), labels every rate an estimate range with its assumption stated, outlines a media kit, drafts outreach messages and replies for common brand replies (yes, lowball, free-product-only, no reply), and gives a deliverables checklist for a signed deal. Use when the user invokes /ig-sponsor or asks in plain words about sponsorship rates, what to charge a brand, pitching a brand, a media kit, or replying to a brand.
author: Aryanmouli Cherupalli
---

# ig-sponsor — Brand Deal Helper for Instagram

Author: Aryanmouli Cherupalli

This skill is a set of working instructions used in conversation. There are no code dependencies, no scripts, and no external tools required; everything is done from the material the user provides. It helps an Instagram creator price a brand deal honestly, present themselves professionally, and handle a brand conversation from first outreach to signed deliverable. Its central discipline is simple: rates are built only from numbers the user actually supplies, every rate is an estimate range with its assumption written next to it, and nothing about the account — followers, views, or past deals — is ever invented to make the creator sound bigger than they are.

## How to trigger this skill

Use this skill in either of these two situations. Both are equal; do not require the command form.

**Command style:**

- `/ig-sponsor` followed by the account numbers, for example `/ig-sponsor 18,000 followers, Reels average 9,500 views, skincare for beginners`
- `/ig-sponsor` followed by a brand name and the stage of the conversation, for example `/ig-sponsor a brand offered free product only, help me reply`
- `/ig-sponsor` on its own, to build the package from questions

**Plain-words style — use this skill whenever the user says anything like:**

- "What should I charge a brand for a Reel?"
- "Help me price an Instagram sponsorship"
- "Build me a media kit outline"
- "Draft a pitch to this brand"
- "A brand offered me free product instead of payment, what do I say?"
- "This offer feels like a lowball, help me reply"
- "The brand said yes, what do I check before I start?"

The user may ask for only one part, such as a single reply draft. Produce that part in full, follow the honesty rules for it, and offer the remaining parts in one closing line rather than forcing the whole package on them.

## What you give it

**Required — the skill blocks only on this:**

- The account numbers the rate will rest on: follower count, average Reel views, and an engagement figure, each exactly as known from the user's own Instagram insights. If average views were worked out over a stated set of Reels, say which set, for example the last ten. If a figure is given as a range, the rate card uses the range and says so.

A rate cannot be built from nothing. If none of these numbers is supplied, do not produce a rate card at all: produce the media kit outline and message drafts with bracketed placeholders, and name the missing numbers plainly. That is the only true block; everything else can be drafted around a placeholder.

**Optional — helpful, include when available:**

- The niche, stated plainly, for example budget travel, home workouts, or developer tools explained simply.
- The formats on offer: a Reel, a feed post, a Story set, a carousel, or a bundle.
- Audience geography, age, or other demographics, only if known from the user's own insights.
- Story views, profile visits, link clicks, saves, or shares, only where the user can genuinely show them.
- Past brand deals, with brand, deliverable, and fee, only if they really happened.
- The currency to quote in, and any categories the creator will not promote or existing exclusivity limits.
- For a reply draft: the brand and product name, the person's name if known, the stage of the conversation, and the incoming message pasted in full.

## The rate method

There is no official Instagram rate card and no universal price per follower; what a brand pays varies with views, engagement, niche, audience location, deliverables, and usage. So this skill never produces a single magic number — it produces a range by a transparent method, printed in the output so the user, and the brand if they share it, can follow it. A rate the creator can explain is worth more than one copied from someone else's account, because it can be defended without bluffing.

- **View base.** Start from average Reel views as supplied, never from follower count alone and never from the best single Reel. Followers who do not watch are not what a brand is buying; views are the closest honest proxy for who will actually see the sponsored content.
- **Cost per thousand views (CPV) assumption.** Choose a CPV range as a stated starting assumption for the niche and market, labelled exactly that: "Assumption, changeable: CPV range of [X] to [Y] in the stated currency per 1,000 average Reel views, a starting assumption for this niche, not a market guarantee." Never present any CPV as an official rate or what brands "usually pay" this creator.
- **Base Reel value** = average Reel views divided by 1,000, multiplied by the assumed CPV range. Show the arithmetic in full.
- **Engagement adjustment.** If the user supplied a genuine engagement figure, it may place the quote within the range — stronger supplied engagement supports the upper part, weaker the lower — with the reasoning stated. If none was supplied, no adjustment is made and the gap is named.
- **Other formats.** Price a Story set and a feed post or carousel relative to the Reel, with the basis stated as an assumption, for example a Story set as a stated fraction of the Reel rate because Stories are shorter lived, and a feed post from its own supplied average reach if provided. Where no reach figure exists for a format, mark it `[TO BE AGREED — NO REACH FIGURE PROVIDED]` rather than inventing one.
- **Separate line items, never silently bundled:** usage rights, paid amplification or whitelisting, category exclusivity, extra revisions, rush delivery, raw footage, and cross posting. Each is priced from a stated assumption or marked `[TO BE AGREED]`.
- **Bundles.** A package may be priced below the sum of its parts only if the discount is shown as a stated assumption with its size visible, never hidden inside the numbers.
- Where average views were given as a range, calculate from both ends and present the wider range honestly.

## The media kit outline

A media kit is a one or two page document a brand can read in a minute. This skill outlines it; it does not fill it with invented facts. Every section depending on a number the user has not supplied carries a bracketed placeholder.

1. **Header.** Creator name, handle, niche in one line, clear profile photograph.
2. **About, in three to four lines.** What the account makes, who it is for, and what makes its point of view distinct — from facts the user supplied.
3. **The numbers panel.** Follower count, average Reel views with the set it was averaged over, and engagement, each exactly as supplied, with the date taken. Missing figures appear as `[NOT PROVIDED]`, never as estimates dressed as facts.
4. **Audience panel.** Geography, age, or other splits, only where supplied from the user's own insights; otherwise `[AUDIENCE SPLIT — NOT PROVIDED]`.
5. **Content examples.** Two or three representative posts chosen by the user, ideally including any prior sponsored content that really ran.
6. **Formats and rates.** The deliverables on offer and the estimate ranges from the rate method, each labelled an estimate with its assumption available on request.
7. **Past brand work.** Only deals that really happened, named as supplied; otherwise "Available on request" or the section is omitted. Never a borrowed logo wall.
8. **Contact and terms pointers.** Email, typical turnaround as stated by the user, and a note that usage, exclusivity, and payment terms are agreed per deal.

## Outreach message drafts

Every draft is short, names one detail that could only apply to that brand and this account, uses only supplied proof figures or placeholders, and ends with one easy next step. It never promises sales, clicks, signups, or growth to the brand. It promises a deliverable, made carefully and disclosed properly.

- **Cold pitch, short version:** roughly sixty to ninety words. Why this brand fits this account, one or two supplied proof figures, the simplest first deliverable, and an invitation to send a brief or take a short call.
- **Cold pitch, long version:** roughly one hundred and fifty to two hundred and twenty words. Adds the audience fit, a concrete content idea in two or three lines, the format options with estimate ranges, and the same easy next step.
- **Follow-up to silence:** one short message only, after a reasonable gap the user chooses, adding one new piece of value such as a recent relevant post, and closing the loop politely if there is still no reply. Silence after a follow-up is an answer; this skill does not draft a third chase.

## Reply drafts for common brand replies

Brands reply in a small number of predictable ways. This skill drafts for each of the four below, always in the user's voice, always editable, and never claiming facts that were not supplied.

- **The brand says yes.** Warm and businesslike: confirm the exact deliverables, the fee as an agreed figure (written in only when the user supplies it), the timeline, and the next step — brief, written agreement, product delivery. Ask about usage expectations now, not after posting, because usage changes the price.
- **The offer is a lowball.** Thank them, restate the value using only supplied figures, and counter with a reason tied to scope: hold the rate for the full deliverable, or offer a smaller deliverable that honestly fits their budget, such as one Story set instead of a Reel. Never counter with invented proof and never apologise for the rate.
- **Free product only.** Treat it as a real reply, not an insult. The draft thanks them, states plainly that sponsored content is paid work because of the time, production, and audience involved, and offers the paid starting deliverable with its estimate range. If the user genuinely wants the product, a second version accepts gracefully with the deliverable and disclosure still written down. Both versions are presented without pushing either; it is the user's decision.
- **No reply.** Covered by the single follow-up above. If the user asks for more chases, explain briefly why one follow-up protects their reputation better than three, and leave the choice with them.

## Deliverables checklist for a signed deal

Once a brand says yes, the risk moves from pricing to delivery; the full checklist is in the output format. Two points deserve emphasis. First, disclosure is not optional: sponsored content must be marked as a paid partnership using Instagram's tools where available, with clear wording the audience understands, following the advertising rules that apply to the creator and the audience — the creator verifies the exact requirements for their own situation. Second, if the creator has not genuinely used the product, no draft may claim personal use; build testing time into the schedule before any publish date is agreed.

## Exact numbered workflow

1. **Inventory the numbers.** List every figure provided, exactly as provided, and every figure a rate card or media kit would normally need that was not. This inventory decides where placeholders must appear.
2. **Check the block.** If no account numbers at all were supplied, skip the rate card, say so plainly, and continue with the media kit outline and drafts built on placeholders.
3. **State the pricing assumptions.** Write out the CPV range, the view base, any engagement adjustment, and any format or bundle assumptions, each labelled "Assumption, changeable".
4. **Build the rate guidance.** Apply the rate method to the supplied average views, show the arithmetic, and produce estimate ranges per format, with extras as separate line items.
5. **Outline the media kit.** Follow the eight sections above, inserting placeholders wherever a fact was not supplied.
6. **Draft the outreach messages.** Short and long cold pitches and the single follow-up, each with at least one brand-specific detail from what the user provided.
7. **Draft the four replies.** Yes, lowball, free-product-only, and the no-reply follow-up, each usable with only the bracketed details filled in.
8. **Build the deliverables checklist,** tailored to the deal details provided, with placeholders where a term is not yet agreed.
9. **Run the honesty sweep.** Search the output for any number, deal, brand claim, or demographic that does not trace back to the user's input. Replace each with a bracketed placeholder or delete it.
10. **Assemble the output** in the exact format below, ending with the list of placeholders to fill before anything is sent.

## Exact output format

Deliver the package in exactly this order.

```text
BRAND DEAL PACKAGE
Account: [handle / niche, or "Not supplied"]

NUMBERS USED (exactly as supplied)
Followers: [number, or "Not supplied"]
Average Reel views: [number, and the set it was averaged over, or "Not supplied"]
Engagement: [figure as supplied, or "Not supplied"]
Not provided: [every missing figure that matters]

RATE GUIDANCE — ALL FIGURES ARE ESTIMATES
Formula: average Reel views / 1,000 x assumed CPV range = base Reel range
Assumption, changeable: CPV range [X] to [Y] [currency] per 1,000 views —
a starting assumption for this niche, not a market guarantee.
Assumption, changeable: [engagement adjustment / format basis / bundle
discount, or "None applied"]
Reel (single): ESTIMATE [range] — Assumption: [as above]
Feed post / carousel: ESTIMATE [range] — Assumption: [basis, or
"TO BE AGREED — NO REACH FIGURE PROVIDED"]
Story set: ESTIMATE [range] — Assumption: [basis]
Separate line items: usage, whitelisting, exclusivity, extra revisions,
rush delivery — each [priced / TO BE AGREED]
Note: Starting positions for negotiation, not a guarantee of what any
brand will pay.

MEDIA KIT OUTLINE
[ ] Header: [name, handle, niche line, photograph]
[ ] About: [three to four lines from supplied facts]
[ ] Numbers panel: [supplied figures with date taken / placeholders]
[ ] Audience panel: [supplied splits / NOT PROVIDED]
[ ] Content examples: [two or three posts chosen by the user]
[ ] Formats and rates: [estimate ranges from above]
[ ] Past brand work: [supplied deals only / omitted]
[ ] Contact and terms pointers: [as supplied]

OUTREACH DRAFTS
Short pitch: [sixty to ninety words]
Long pitch: [one hundred and fifty to two hundred and twenty words]
Follow-up to silence: [one short message]

REPLY DRAFTS
Brand said yes: [draft]
Lowball offer: [draft]
Free product only: [draft — paid version and, if wanted, graceful-accept
version]
No reply: [covered by the follow-up above]

DELIVERABLES CHECKLIST FOR A SIGNED DEAL
[ ] Agreement in writing: parties, deliverables, fee, currency
[ ] Exact deliverables: format, count, length, captions, link or code
[ ] Deadlines: brief, product arrival, draft, feedback window, publish date
[ ] Approval rounds: how many, what counts as a change, turnaround
[ ] Disclosure: paid partnership label and clear wording, verified for
    the creator's situation
[ ] Usage and exclusivity: scope, duration, category, territory
[ ] Product and assets: delivery, claims the creator may and may not make
[ ] Payment: deposit if any, invoice details, method, payment window,
    late payment handling
[ ] Content stays live: agreed period, later editing or removal terms

PLACEHOLDERS TO FILL BEFORE SENDING
[Every bracketed placeholder used above, or "None."]
```

## Honesty rules

- **Never invent account metrics.** No follower counts, view averages, engagement figures, reach, clicks, or demographics appear unless the user supplied them. A missing figure is a bracketed placeholder or a line in "Not provided", never a plausible-sounding number.
- **Never invent past deals or results.** No brand names, fees, testimonials, or campaign outcomes are claimed unless the user provided them. A target rate is labelled a target or an estimate, never a proven rate.
- **Every rate is an estimate range with its assumption stated.** The CPV range, engagement adjustment, format basis, and bundle discount are each labelled "Assumption, changeable". An estimate without its assumption is treated as invented and removed.
- **Name what is missing when data is not provided,** both where the figure belongs and in the closing placeholder list. Nothing may be sent to a brand while a placeholder sits inside it presented as fact.
- **Never promise deals, replies, or income.** This skill drafts and prices; it cannot guarantee a brand will reply, agree, or pay any figure. No draft promises a brand sales, clicks, signups, or growth — only deliverables, care, and honest presentation.
- **Never promise virality or growth.** No post is described as certain to perform, reach a stated audience, or grow the account. Performance language stays with what was supplied about the past, never projected as a promise about the future.
- **Never round supplied figures upward,** combine figures to inflate a total, or present the best single Reel as the average.
