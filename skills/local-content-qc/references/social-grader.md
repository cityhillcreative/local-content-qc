# Social post grader for local service businesses

A scorecard for Facebook and Instagram captions and carousel copy. It started as
the kind of "virality" rubric content creators use, then got reweighted for a
local business. Use it after the main QC checks, not instead of them.

## Why the weights differ from creator rubrics

Creator rubrics weight the hook around 50% and reward a hot take, because an
influencer wins by getting argued about. A local service business wins the
opposite way: someone has to trust you enough to let you into their home or hand
you their problem. So:

- **The hook still matters, but at about 30%, not 50%.** A scroll-stopping hot
  take is worse than useless.
- **"Polarity" is removed.** Never trade trust for engagement. A caption that
  would make a customer wince, or makes a competitor the villain, fails no matter
  how far it would travel.
- **Local detail and trust go up.** They're what an out-of-town content mill
  can't fake.

## Six scores (1–10 each)

| Score | Weight | What earns a high mark |
|---|---|---|
| **Hook** | 30% | The first line stops the scroll with a concrete local fact, number, cost, or a question customers really ask. Not "Did you know." |
| **Local detail** | 20% | Real local data: climate, named neighborhoods, the local permit office, real price ranges. Generic "in today's market" copy scores low. |
| **Trust** | 15% | Reads like an honest, experienced pro. No hype, no clickbait, no fear-mongering. Would it hold up read aloud at a customer's kitchen table? |
| **Clarity** | 15% | Someone with no trade background gets it instantly. No unexplained jargon, about an 8th-grade level. |
| **Call to action** | 10% | Exactly one clear next step that fits the platform (Instagram: link in bio; Facebook: message us or a link). |
| **Platform fit** | 10% | Right conventions per platform, sensible length, the point lands before the "...more" cut-off, hashtag count within limits. |

## Pass/fail rules (any fail blocks publishing)

Fill these in from the business's `anchors.md`. Common ones:

| Rule | Pass = |
|---|---|
| Em dashes | None. En dashes in ranges are fine. |
| Filler words | None from the banned list. |
| Weak openers | No "we're excited," "check out," "did you know." |
| First line | Leads with a local fact, number or real customer question. |
| Exclamation points | One at most. |
| Platform rules | e.g. phone number only where the platform allows it, hashtag limits. |
| Accuracy | Every number and claim is true and matches the article it promotes. |

## Scoring

Take the weighted average for a score out of 10. Be harsh but fair: **7 is good,
8 is strong, 9 means almost nothing to fix, 10 doesn't exist.**

- Any pass/fail rule fails → **NEEDS FIXES**, whatever the score.
- Under 7 → **NEEDS FIXES**.
- 7 or higher with every rule passing → **PUBLISH-READY**.

## Output

```
# Social grade: <platform>, <post>
Score: X.X/10   Verdict: PUBLISH-READY | NEEDS FIXES

Hook X · Local X · Trust X · Clarity X · CTA X · Fit X
Rules: <any fails, or "all pass">

Top 3 fixes, biggest first:
1. <usually the hook>
2. ...
3. ...
```
