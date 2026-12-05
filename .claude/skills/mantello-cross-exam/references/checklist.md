# Pre-publish checklist

Run every section on the draft. For each failure, report: the line or quote, the rule, the fix, and **Blocker** or **Fix**. Editor notes inside `<!-- -->` are not published text, but read them: they often list open items that the text has quietly resolved, or facts the text uses that the notes say are unverified.

## 1. Evidence (Blockers)

What counts as a source:

- Council minutes, resolutions, ordinances (with number and date).
- Budgets, with page or line (e.g. A1620.409.0023, p. 66).
- Meeting video, with date (and timestamp for quotes).
- Their own public posts, with a dated screenshot on file.
- News reports, quoted accurately, with outlet and date.
- SeeThroughNY and other public payroll data.
- Troy City Code, with section number. (City Code, not "the charter", unless it really is the Charter.)

What does not count:

- "Everyone in Troy knows."
- Private tips.
- Our own estimates.
- Posts with no screenshot.
- A reporter's motives.
- Pay totals read as pay rates (a year's payroll total is not a salary).
- "It's illegal" with no citation.

Check:

- [ ] **Every quote is exact** (typos, capitalization and punctuation as written or spoken; fillers like "uh" removed only if the notes say so and the video was checked).
- [ ] **Every quote is attributed**: speaker, platform or meeting, date. Heading quotes have the italic attribution line directly under them.
- [ ] **Every social-media quote has a screenshot** on file or listed as needed. A post with no screenshot does not count as a source; until it exists, the item is a Blocker.
- [ ] **Auto-caption quotes** are flagged for a video check before publishing.
- [ ] **No inferences published.** A fact that is reasoned to rather than read off a document does not publish. Examples: a hire date or "no gap in employment" guessed from payroll totals; a motive; "she knew"; who wrote an unsigned page post; a link between two events that no document makes. If the reasoning is sound, it goes in the notes as an open item to verify, not in the text.
- [ ] **One number, one value.** List every dollar figure, count and date. The same thing (a salary, a vacancy count, a vote count) must have the same value everywhere: title, body, table, closer, Partisan angle, sources, social versions. If two values are both right (e.g. $72,500 paid now, $74,675 in the 2027 budget), the text says why each time.
- [ ] **Counts add up.** "Six votes" must match the listed votes. Check the arithmetic.
- [ ] **Missing facts are marked `[?]`** and each one appears as an open item in the notes. Nothing guessed. Notes items marked VERIFY or CONFIRM that the text relies on are Blockers until done.
- [ ] **Sources section** lists every source used, with dates and resolution or ordinance numbers, and links where available.

## 2. What stays out (Blockers)

- [ ] No undocumented family ties.
- [ ] No personal life (gig work, money, family).
- [ ] No crimes or arrests without a court record or news report.
- [ ] No attacks on reporters or their motives.
- [ ] No private people exposed (residents, commenters, family members, email addresses).

## 3. Structure (Fix)

- [ ] **Title answers their story** with a fact.
- [ ] **Truth-first lede.** Line one is the documented fact; the claim it answers comes after (truth sandwich). It does not open on their claim, a scene-setter or a thesis.
- [ ] **First two lines win alone** as a Facebook preview: read only those two lines; the reader should already have the fact and the claim.
- [ ] **Claim sections**: quote as heading; attribution line; "**The record:**" with short bullets; one landing line.
- [ ] **Landing line**: ten words or fewer (count them), states a fact, no verdict word ("lie", "false", "wrong", "spin", "proves"). Only one per section.
- [ ] **Never grant their premise** before answering ("Sure, X, but...", "To be fair..." ahead of the record).
- [ ] **Claims run loudest first.**
- [ ] **Their words on politics or conflicts** sit next to the code section.
- [ ] **Optional table** only has lines not already in the body. Right-hand cells may interpret what their phrase means in practice; do not flag interpretation itself. Flag a cell only if it rests on a fact not documented in the post, invents a motive, or uses an adjective about a person.
- [ ] **Fairness section** exists and concedes something true, with its source.
- [ ] **What to ask**: three or four questions, each answerable with a document.
- [ ] **Closer** is short, all fact, ends on a fact.
- [ ] **Partisan angle** (website): one to three sentences, defensible in court, no adjectives about people, no inference.

## 4. Voice (Fix)

- [ ] **No em dashes** (`—`, `–`, ` -- `, `&mdash;`). Grep the file.
- [ ] **No adjectives about people** (in our voice; inside an exact quote is fine).
- [ ] **No sarcasm, exclamation marks or emoji** in our voice.
- [ ] Sentences mostly under 15 words; no long run of identical shapes.
- [ ] Banned words and structures from `VOICE_GUIDE.md`.
- [ ] `%` in body, "Percent" in titles and headings.
- [ ] Names: full name and title first, last name after; McKee they/them.
- [ ] **AI tells cut**: announcing what's coming; repeated sentence shapes; prompt labels in the text; a table repeating the body; summary sentences; hedges without a stated reason; vague pronouns; thesis statements up top. Read each sentence aloud: if it explains, introduces or sums up, cut it.

## 5. Social versions (Fix), if present

See `social-formats.md`. Check: no Partisan angle label; CAPS section labels; `· · ·` separators; a screenshot listed above each quote section; Instagram caption under 2,200 characters (count it; aim for about 1,000); numbers match the post.

## Report format

```
BLOCKERS
1. [Section] "quoted text": rule. Fix: ...
FIXES
1. ...
PASSES
- one line per checklist section that passed clean
OPEN ITEMS
- every [?] and VERIFY/CONFIRM item still unresolved
```
