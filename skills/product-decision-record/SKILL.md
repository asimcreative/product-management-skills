---
name: product-decision-record
description: "Writes a short product decision record for a trade-off: the question, context, options with fair pros and cons including do nothing, the decision and who made it, accepted downsides, what would reopen it, and who was consulted. Works as a pre-read before a decision meeting or a record after one. Use when someone says \"write a decision doc\", \"document why we chose\", \"options paper\", \"trade-off memo\", \"we keep re-arguing this\", \"decision log\", or must get a stakeholder to choose between options."
license: MIT
---

# Product Decision Record and Options Memo

Teams forget why they decided things, then repeat the argument every few months, usually with less information than the first time. A decision record captures the choice, the options turned down and the reasoning, in a page. Written before the meeting, it lets the decider choose faster. Written after, it ends the re-litigation.

## Clarify the decision itself

Ask the user:

- What exactly is being decided, in one question? "Do we support offline mode in the mobile app this year?" is a decision. "Mobile strategy" is not.
- Who decides? Name one person or a small named group. If nobody knows, that is the first thing to fix, and the user should raise it.
- Who must be consulted (their view is needed) and who only needs to be told?
- By when must it be decided, and what happens if it is not? Not deciding is itself an option with costs.
- Is the decision easy to reverse? Reversible decisions deserve less analysis and a faster call. Hard-to-reverse ones (pricing changes, data model, public commitments) deserve more.

## Record format

```text
Decision: <the question>
Status: proposed / decided / superseded by <link>
Decider: <name>     Date needed by: <date>     Date decided: <date>
Consulted: <names and roles>     Informed: <teams>

Context
<3 to 6 sentences: what is happening, why now, constraints, the evidence.>

Options
A. <name>
   What it means: <one or two lines>
   For: <points, with evidence where it exists>
   Against: <points>
   Cost and effort: <rough, from the people who would do the work>
   Reversibility: easy / costly / hard
B. ...
C. Do nothing / defer

Recommendation (from <author>): <option and the main reason>

Decision: <chosen option>
Why: <the deciding reasons, in the decider's words>
Accepted downsides: <what we knowingly give up>
Revisit if: <specific signal or date that would reopen it>
```

## Writing options fairly

The record is only trusted if the options it rejects are presented at their strongest. Check each option:

- Would the person who favours this option agree with how it is described? If you can, ask them to read their option before the record goes out.
- Are the "for" and "against" lists about the same depth for each option? A long list for the favourite and one line for the rest shows bias.
- Is "do nothing" or "defer" included, with its real cost?
- Are claims backed? Mark guesses as guesses, and give the source for numbers.
- Is there a hybrid option that people keep suggesting informally? Include it, or explain why it is not viable.

Keep the recommendation separate from the options. Readers should be able to see the analysis before they see what the author wants.

## The "revisit if" line

This is the line most often left out and the one that saves the most time later. Make it specific and observable:

- "Revisit if more than a handful of enterprise deals cite offline mode as a blocker in a quarter" (with the number agreed by the team).
- "Revisit at the planning cycle after next."
- "Revisit if the platform team finishes the sync engine."

Without it, any new opinion reopens the decision. With it, the team can say "nothing on our list has changed" and move on.

## Worked outline

A hypothetical example, shortened:

```text
Decision: Should free-plan users be able to export their data as CSV?
Context: Support gets regular questions about export. Sales worries free export reduces upgrades.
         Some regions give users rights over their personal data; legal to confirm what applies.
Options: A. Export on all plans. B. Export on paid plans only. C. Export of own personal data only on free.
Decision: C, pending legal check.
Why: Meets the data-rights question legal raised, keeps bulk export as a paid feature.
Accepted downside: Some support questions continue.
Revisit if: Upgrade rate from free changes noticeably after launch, or legal advice changes.
```

## Where records live

Keep decision records in one place the team already uses, numbered or dated, newest first, and link them from the spec or roadmap item they affect. When a decision is replaced, mark the old one "superseded" and link the new one rather than editing history.

## Before it goes out

Show the user the draft and check that the decider and the consulted people are named correctly and that every option owner has seen their option. The agent writes the record; it does not send it to stakeholders, schedule the decision meeting or mark anything as decided without the user's confirmation.
