---
name: mantello-cross-exam
description: The Mantello Record's cross-examination method for writing and checking posts, plus its pre-publish checklist. Use this skill whenever anyone drafts, edits, rewrites, reviews, fact-checks or tightens a Mantello Record post (anything in _drafts/ or _posts/), a rebuttal to Mayor Carmella Mantello, her Administration or the Troy Republican Committee, a Facebook post or Instagram caption for The Mantello Record, a pinned first comment or comment reply kit, or a timeline/record entry. Also use it when asked "is this ready to publish", "check this draft", "make a Facebook version", or "write a caption", even if the words "cross-exam" or "skill" never appear.
---

# Mantello Record cross-examination

A post is a cross-examination. Their words go on the stand. The record answers. The reader reaches the verdict. We never announce it.

This skill merges two house sources:

- `VOICE_GUIDE.md` (repo root): voice, banned words, sourcing, Partisan angle, Facebook image rules. Read it when writing from scratch.
- The *Mantello Record: Writing Guide* (Dec. 4, 2026): the cross-exam format, rules of evidence and the AI-tell list. Its content is folded into this skill and `references/checklist.md`.

Where they disagree, the Writing Guide wins, with one exception: the **Partisan angle** callout stays on the website (24 of 41 published posts use it) and its label is dropped in the Facebook and Instagram versions. Other conflicts, resolved for the Writing Guide: no exclamation marks (retire "Our Mayor's response? Veto!"), no verdict closers like "Trojans deserved better" (end on a fact), and no tricks that add contempt without a fact ("thinks" implying delusion, "herself" as a sneer). "Our Mayor" stays as the house name on Facebook; nothing beyond it.

A worked example of the format: `_drafts/never-once-offered-to-help.md` (read-only reference; its editor notes show how open items are tracked).

## When asked to draft

1. **Collect the claims.** List every public claim the other side made on this topic: exact words, speaker, platform or meeting, date, and whether we hold a dated screenshot (or video timestamp). A social post without a screenshot is not a source yet; mark it `[screenshot?]`.
2. **Order them loudest first**: the order the public hears them, starting with the line that spread the furthest.
3. **Pull the record for each.** Votes with counts, dates, dollar amounts, budget lines with page or line number, resolution and ordinance numbers, minutes, video with date and timestamp. Short lines. No adjectives.
4. **Mark gaps.** Any fact you cannot document gets `[?]` in the text and a line in the editor notes as an open item. Never fill a gap with an estimate or a likely answer.
5. **Write in the structure below**, then run the pre-publish checklist.
6. **Produce the social versions** if asked (see `references/social-formats.md`).

## Post structure

In this order:

1. **Front matter** (`layout: post`, `title`, `date`, `categories`) and an HTML comment block of EDITOR NOTES: sources per claim, open items, screenshots still needed, verify-before-publishing items. Notes are removed before publishing.
2. **Title**: answers their story. It states the fact their claim hides. Titles spell out "Percent"; body text uses `%`.
3. **Opening, three or four short lines, truth sandwich**: lead with the documented fact, then the claim it answers, then the stake. The first two lines must win the argument alone, because a Facebook preview shows only those. Never open on their claim; never open on a thesis statement.
4. **Claim sections**, loudest first. Each one, exactly:

   ```markdown
   ## "Exact quote, typos included."

   *Full Name, Platform or meeting, Month D, YYYY*

   **The record:**

   - **Date:** fact, with the number or vote.
   - Fact.

   Landing line of ten words or fewer, stating a fact.
   ```

   The landing line is a fact, not a verdict ("Six votes. The last came two weeks before her post." not "She is lying."). Never grant their premise before answering it: no "To be fair, the shelter matters, but..." ahead of the record.
5. **Their own words on politics or conflicts, set next to the code section** (Troy City Code with section number, not "the charter" unless it really is the Charter).
6. **Their side's other claims**, briefly.
7. **Optional table** ("If you heard them say / This is what they mean"): only lines that are not already in the body. This is the one place for interpretation: the right-hand cell says what their phrase means in practice ("The Mayor can invent a job, hand it to whoever she wants, and send you the bill."). The interpretation must rest on facts documented in the post, add no new facts, and keep to the other rules (no adjectives about people, no invented motives, no "illegal" without a citation). A cell that asserts a new fact needs a source like any other line.
8. **Fairness section**: concede what is true, in plain terms, with the source. If the other side is right about something, say so first in that section.
9. **What to ask**: three or four questions a reader or reporter can put to the Administration. Each one answerable with a document.
10. **Closer**: two to four short lines, all fact, ending on a fact.
11. **Partisan angle** (website only): one to three sentences that could be defended in court. Uses "Carmella". Still no adjectives about people, no inference.
12. **Sources**: italic paragraph, each with date, resolution or ordinance number, page or line, video link with timestamp. Linked inline where possible.

## Voice

- Short declaratives, mostly under 15 words. Vary the shape so three sentences in a row don't share one pattern.
- Numbers and dates do the work. Put their words next to the record and add nothing.
- Ask, then answer from the record.
- One landing line per section, then stop.
- No adjectives about people. No sarcasm, exclamation marks or emoji. No em dashes anywhere (use a comma, period or colon).
- Concede what is true.
- End on a fact.
- Banned words and structures: see `VOICE_GUIDE.md`.

**Cut these AI tells** (read each sentence aloud; if it explains, introduces or sums up, cut it):

- Announcing what's coming ("Here is what she said", "Let's look at the record").
- The same sentence shape over and over.
- Prompt labels leaking into the text ("Truth sandwich:", "Landing line:", "Claim 1").
- A table that repeats the body.
- Summary sentences ("In short", "The pattern is clear").
- Hedged mush. Keep a hedge only when the fact is uncertain, and say why ("The Council's amendment memo isn't posted yet.").
- Vague pronouns ("this", "it", "they") whose referent isn't in the same or previous sentence.
- Thesis statements up top.

## What stays out

- Family ties we cannot document.
- Personal life: gig work, money, family.
- Crimes or arrests with no court record or news report.
- Attacks on reporters, or a reporter's motives.
- Adjectives about people.
- Anything that exposes private people (names, addresses, emails of residents or commenters).
- "It's illegal" with no code citation. Quote the body that said it, or cite the section.

## Pre-publish checklist

Run every item in `references/checklist.md` on the draft before calling it ready. Report results as a list of findings, each with the line or quote, the rule it breaks and the fix. Mark each finding **Blocker** (cannot publish: missing source, inference, wrong number, missing screenshot, private-person exposure) or **Fix** (voice, structure, format). Do not rewrite the draft unless asked; if asked, fix only what the findings name.

Quick mechanical checks worth running with Grep on the file:

- Em dashes: `—`, `–`, ` -- `, `&mdash;`
- Exclamation marks outside quotes: `!`
- Every distinct dollar figure, so you can confirm one number has one value.
- `[?]` markers, so each has an open item in the notes.

## Optional checks

- `marketing-psychology:persuasion-audit` on the other side's posts, to name the levers their claims use before choosing which to answer first.
- `marketing-psychology:evidence-check` on our own draft, as a second pass on whether each claim is backed.

## Comments

For the pinned first comment and the reply kit, see `references/social-formats.md`. Answer facts, ignore insults. Never delete critical comments except threats, slurs or personal information. Document city staff posting during work hours (screenshot with timestamp).

## Names and people

- Council Member Noreen McKee: use they/them or the name; pronouns unconfirmed.
- Aaron Vera is not on the current Council (seated January 2026); "then-Council Member" for earlier votes.
- First reference full name and title, then last name; "Carmella" in Partisan angle callouts.
- Budget posts: a tax increase is not the wrong in itself. The target is hidden costs (salary savings, unfilled jobs, underbudgeted overtime) and what they do to services.
