---
name: problem-statement-writer
description: "Turns a vague request, complaint or feature idea into a one-page product problem statement that names who has the problem, when it happens, what they do today, what it costs them, the evidence behind it and what is out of scope. Use when someone says \"we need to build X\", \"customers keep asking for\", \"write a problem statement\", \"frame the problem\", \"what problem are we solving\", \"problem framing\", or wants the team to agree on the problem before anyone designs a solution."
license: MIT
---

# Problem Statement Writer for Product Teams

Most wasted product work starts with a solution that arrived before the problem was written down. This skill takes whatever the user brings (a feature request, a sales escalation, a hunch, a metric that dropped) and works backwards to the problem underneath it. The output is a short document a team can argue with, not a pitch.

## Start from what the user actually has

Ask the user to paste the raw input exactly as it reached them: the support ticket, the message from sales, the chart, the founder's note. Paraphrase loses the detail that matters. Then ask:

- Who said this, and how many separate people or accounts raised it?
- What were they trying to get done when they hit the problem?
- What do they do today instead? A workaround is the strongest sign a problem is real.
- What happens if nothing changes for six months?
- Is there a number attached: time lost, tickets, churned accounts, revenue at risk? If not, say so plainly rather than estimating one.

If the input is already a solution ("add a bulk export button"), keep asking "so that they can do what?" until the answer is a goal the user cares about, not a feature. Usually two or three rounds are enough.

## The one-page shape

```text
Problem: <one sentence, in the user's world, no feature words>

Who: <segment, role, and roughly how many; say "unknown" if unknown>
When: <the moment or task where it happens>
Today they: <current workaround, tool, or they give up>
Cost of the problem: <time, money, risk, frustration; source for each number>

Evidence:
- <quote or data point, with source and date>
- <...>
Confidence: <low / medium / high, and why>

What we do not know yet:
- <open question that could change the picture>

Out of scope: <related problems we are deliberately not solving now>
Signal that it is solved: <observable change in behaviour or a metric>
```

Keep it to one page. If it grows longer, there are probably two problems; split them.

## Tests for a good problem sentence

Read the problem line aloud and check it against these:

- **No solution inside it.** "Users lack a dashboard" is a solution in disguise. "Account owners cannot tell which of their team finished onboarding without asking each one" is a problem.
- **A named person.** "Users" is too broad. Pick the role or segment that feels it most.
- **Observable.** Someone could watch it happen or find it in data.
- **Falsifiable.** You could run an interview or pull data that shows it is not true or not common.
- **Sized honestly.** "Some customers" is fine when that is all you know. Invented percentages are not.

## Grading the evidence

Not all evidence weighs the same. Order it like this when you list it, strongest first:

1. Observed behaviour: usage data, recordings, people seen using a workaround.
2. Past stories from interviews: "last Tuesday I had to...".
3. Support tickets and sales notes that describe a real event.
4. Survey answers and requests for a feature.
5. Opinions, including the team's own and the loudest customer's.

If everything sits in levels 4 and 5, set confidence to low and recommend discovery work (see the user-interview-script and assumption-test-plan skills) before a spec is written.

## Worked example

A hypothetical raw input from sales: "Three prospects asked for SSO (single sign-on) this month. We need SSO."

After questions, the statement became:

```text
Problem: IT admins at larger companies often will not approve a new tool unless staff can sign in with the company identity provider, so deals stall at security review.
Who: IT and security reviewers at prospect companies; 3 deals this month, size of the wider segment unknown.
Today they: block the purchase or ask for an exception, which sales says takes weeks.
Cost: 3 open deals named by sales (values in CRM). Lost-deal reasons for last quarter not yet checked.
Confidence: medium. Real deals, but a small count and one source.
Unknown: Do existing customers ask for this too? Which identity providers?
Out of scope: user provisioning and deprovisioning, audit logs.
Solved when: deals no longer stall at security review for this reason.
```

The team still may build SSO. But now they know what "done" means, and they know to check lost-deal data before sizing the work.

## Traps

- Writing the problem from the team's point of view ("we have no way to upsell") rather than the customer's.
- Letting one large customer's request stand in for a segment.
- Hiding guesses inside confident wording. Mark each guess as a guess.
- Skipping "out of scope", which is where most later arguments come from.
- Treating a falling metric as the problem. The metric is a symptom; find the behaviour behind it.

## Before sharing

Show the draft to the user and ask them to confirm every number and quote, since they came from the user's sources. Do not post it to a shared channel, tracker or document for them; hand it over and let them share it.
