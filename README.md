# Local Content QC

A Claude skill that checks a local service business's content before it goes
live: blog posts, service pages, social captions and carousels.

It was built inside a real one-man handyman business in Colorado Springs, where
one wrong sentence about building code can cost a customer's trust. Now it's
free for any local business: contractors, cleaners, clinics, landscapers, anyone
whose customers aren't experts and whose competitors are.

## What it checks

1. **Accuracy.** Every cost, code requirement and cause-and-effect claim gets
   verified against a real source, or flagged as unverified. It's built to catch
   the sentence that *sounds* expert but is wrong.
2. **Code and rules in plain words.** Correct, but readable by a customer.
   Not a rulebook quote, and not dumbed down until it's false.
3. **Jargon.** Trade words a customer wouldn't know get swapped or explained.
4. **Clear sentences.** No "it" that points at nothing. About an 8th-grade
   reading level, without dropping a single fact.
5. **Brand rules.** Your banned words, em dashes and other AI tells.
6. **Sounds like a person.** First-hand experience, not faceless SEO copy.
7. **Ready to be quoted.** Answers up top, passages that make sense on their
   own, sources next to claims, honest FAQs.

Social posts also get a score out of 10 from a grader that's tuned for trust,
not virality.

## Why "human" is the point

AI makes it easy to fill the internet with average. This skill pushes the other
way: content written around how real people decide (the fear of hiring the wrong
person, the relief of a straight answer, the need to understand before they
call), checked by something that refuses to let a confident mistake through.

## Install (Claude Code)

1. Copy the `skills/local-content-qc` folder into `~/.claude/skills/`.
2. Copy `references/anchors-template.md` to `references/anchors.md` and fill in
   your business: service area, verified local facts, banned words, jargon list.
3. In Claude Code, say "QC this" and paste or point to your draft.

It also works as a plain prompt: paste `SKILL.md` into any Claude chat along
with your draft.

## Example catch

> Draft: "Colorado's freeze-thaw cycles are why bathroom tile fails."
>
> Accuracy: Nothing freezes inside a heated house. Freeze-thaw damages exterior
> concrete, decks and walls, not indoor showers. The real cause is slow water
> getting through porous grout. Fix: "Indoor tile usually fails from slow
> leaks through the grout, which happens in any climate."

## Made by

CityHill Creative, a small marketing shop in Colorado Springs that tests
everything on a real handyman business first. Issues and pull requests welcome,
especially new jargon entries and local accuracy anchors from your trade.

## License

MIT
