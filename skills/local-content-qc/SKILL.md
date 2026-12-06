---
name: local-content-qc
description: >-
  Pre-publish quality check for local service business content (contractors,
  handymen, clinics, home services, any trade). Reviews an article, service
  page, social caption or carousel for accuracy, clarity and the right reading
  level: verifies every technical, code and cause-and-effect claim, translates
  building code or industry rules into plain language a customer can follow
  without making it wrong, flags unexplained trade jargon, catches sentences
  that don't make sense on their own, and checks that the piece is ready to be
  quoted by search engines and AI answers. Use when someone says "QC this",
  "check this before I post it", "proofread", "review for accuracy" or "is this
  ready to publish", and as the last gate before anything goes live.
---

# Local Content QC

## Why this exists

Content for a local service business is read by two people at once, and it has
to survive both.

- The **customer** has no trade background. If a sentence doesn't make sense or
  a trade word goes unexplained, they get confused and leave.
- The **pro** (a competitor, an inspector, or a customer who did their homework)
  instantly spots anything that is technically wrong. One wrong claim makes the
  whole site look untrustworthy.

Both reactions cost real customers. So the bar is: **accurate, clear, and pitched
at the right level, every time.** This is not a light proofread. It is a
technical editor who knows the subject, reads like the customer, and refuses to
let a plausible-but-wrong claim through.

## Setup (once per business)

Copy `references/anchors-template.md` to `references/anchors.md` and fill it in
for the business: its service area, the local facts you have verified, the
words and phrases the brand never uses, and a jargon glossary. The check gets
sharper every time you add to it.

If the business has a voice guide, point check 6 at it.

## How to run the pass

1. **Read the whole piece first** and know who it is for (which customers, in
   which area) and where it will appear. Read `references/anchors.md`.
2. **Go through the checks below in order.** Read every sentence as both the
   customer and the pro.
3. **Verify, don't trust.** Any claim that can be checked (a code requirement, a
   cost range, a cause and effect, a product spec) gets checked against a primary
   source: the code itself, the manufacturer, a government agency. If you can't
   confirm it, mark it **UNVERIFIED**. Never pass a technical claim because it
   "sounds right."
4. **Report findings** in the format at the bottom, give the verdict
   (PUBLISH-READY or NEEDS FIXES), then offer to apply the fixes.

## The checks

### 1. Accuracy (the non-negotiable one)

Every factual and technical claim must be correct: costs, timelines, how
materials behave, cause and effect, and especially anything about *why*
something happens in the local climate or conditions.

Watch for the **plausible-but-wrong cause**: a sentence that reads smoothly and
sounds expert but fails a basic physics check. A real example: blaming
freeze-thaw cycles for a failed *indoor* shower. Inside a heated house nothing
freezes, so freeze-thaw can't be the cause. It is real only for the outside of
the building (exterior walls, concrete, decks, foundations). The real cause of
indoor shower failure is slow, hidden water getting through porous grout, which
happens in any climate.

For every cause or code claim, ask: *would someone who does this every day nod,
or wince?* If you aren't certain, verify it or flag it.

### 2. Code and rules, translated (correct, not dumbed down)

When the piece mentions building code, licensing rules, health regulations or
any other rulebook, it has to stay **accurate** and become **understandable**.
Both failure modes are bad:

- **Too raw:** quoting the section word for word reads like a rulebook and loses
  the reader.
- **Dumbed down to wrong:** flattening a conditional rule into a flat one makes
  it false.

The target is the middle: say what the rule requires, what triggers it, and why
it exists, in plain words. Keep the detail that matters (the *when* and the
*how much*). Drop the citation-speak.

**Example**
Raw: "IRC R308.4.5 requires safety glazing for glazing in walls enclosing showers
and bathtubs where the bottom exposed edge is less than 60 inches above the
drain."
Good: "Glass next to a tub or shower has to be safety (tempered) glass when its
bottom edge is within 5 feet of the drain, the zone where someone could slip and
fall into it. Inspectors check for it."

When in doubt, check the current version of the rule your area has adopted.
Codes are adopted and amended locally.

### 3. No unexplained jargon

Trade shorthand a customer wouldn't know must be **replaced with plain words** or
**explained the first time it appears**. The test: could a smart person with no
trade background picture exactly what this means?

Example: "the tile is letting go." A pro knows it means tiles coming loose from
the wall. A customer has to guess. Say it plainly ("tiles start popping loose")
or define the real term in context ("the backer board *delaminates*: its layers
separate and lose their grip").

Precise terms are fine when defined. Leaving the reader behind is not. Add every
new catch to the glossary in `references/anchors.md`.

### 4. Clear sentences that stand on their own

Each sentence should carry its own meaning within its paragraph. Watch for:

- **Dangling references:** "It needs to move." (What does?)
- **Phrases that could mean two things.**
- **Sentences that don't parse** or trail off.
- **Buried claims** smothered in qualifiers.

Aim for about an 8th-grade reading level: shorter sentences, one idea each, the
common word over the fancy one, active voice, concrete subjects.

The catch: **simpler never means less informative.** Keep every fact, number and
cost. If simplifying a claim would make it vague or wrong, keep the precision and
explain it instead. (Reading level is a choice for the customer's sake. It is not
a search ranking factor.)

### 5. Brand rules (fast, mechanical)

Scan for the banned words, phrases and formatting listed in
`references/anchors.md`. Common ones worth starting with:

- **Em dashes (—).** Many readers now see them as a sign of AI writing. Use
  periods, commas, colons or parentheses. En dashes in number ranges
  ($4,000–$12,000) are fine.
- **Filler AI-tell words** like "quietly," "seamlessly," "delve," "elevate."
- **Weak openers** on social posts: "We're excited," "Check out," "Did you know."
- One call to action per piece, at most one exclamation point.

### 6. Does it sound like a real person?

Content should read like an experienced person who does the work, not faceless
SEO copy. Check:

- The **intro opens like a person talking**, not a search result. Cut "In this
  article," "When it comes to," "If you've searched."
- **First person is present**, with at least one line from real experience
  ("On the last three of these I opened up, ..."). First-hand experience is what
  makes a page worth quoting.
- A **little personality** survives (an aside, an honest opinion).
- Voice wraps the facts. It never pushes the answer down below a story.

### 7. Ready to be found and quoted

Read it the way a search engine or AI answer would: it might quote one paragraph
with no context around it.

- **The answer comes right under the main headline,** and each section heading
  answers one real customer question (cost, timing, options, risks, permits,
  upkeep, local conditions) in its first sentence.
- **Passages make sense when quoted alone.** Key paragraphs name the subject and
  give the answer, the limit (where, when, for whom), the reason, the exception,
  and the source.
- **Claims have sources.** Every checkable fact links a primary source next to it
  or is clearly labeled as the owner's experience or estimate. Blog summaries
  don't count as sources.
- **It adds something new.** Real job experience, failure modes, how pricing
  works, local conditions, original photos. If it only reworded what already
  ranks, say so.
- **FAQs are real and visible.** Any FAQ markup matches questions actually shown
  on the page.
- **Internal links.** Link to the service that solves the problem and to related
  pages, with descriptive link text.
- **Red flags:** location pages that only swap the city name, padding to hit a
  word count, keyword stuffing, made-up precision.

### For social posts: grade it too

After the checks above, score captions and carousels with
`references/social-grader.md`.

## Output format

```
# QC review: <title>
Verdict: PUBLISH-READY  |  NEEDS FIXES (<n> accuracy, <n> clarity, <n> style)

## Accuracy (fix before publishing)
- "<exact phrase>"
  Problem: <what's wrong and why a pro would wince>
  Fix: <the corrected sentence>

## Clarity and jargon
- "<phrase>" → Problem / Fix

## Code and rules
- "<phrase>" → Problem / Fix

## Style and voice
- "<phrase>" → Fix

## Search and citation readiness
- "<phrase>" → Problem / Fix

## Verified
- <claims you checked and confirmed, with the source>
```

Lead with accuracy: those block publishing. A checkable claim you couldn't verify
goes under Accuracy as **UNVERIFIED**, with what it would take to confirm it.

After the report, offer to apply the fixes.
