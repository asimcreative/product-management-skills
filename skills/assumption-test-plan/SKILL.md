---
name: assumption-test-plan
description: "Lists the assumptions behind a product idea (desirability, usability, feasibility, viability), ranks them by impact and evidence, and designs the smallest test for the riskiest ones, with pass, fail and inconclusive lines written before the test runs. Use when someone asks how to validate a product idea, wants to test an idea before building, find the riskiest assumption, run a fake door test, a prototype test or an MVP experiment, or needs evidence before committing engineers."
license: MIT
---

# Assumption Test Plan: Validate a Product Idea Before Building

Every product idea is a bundle of beliefs: that people have the problem, that they will notice the feature, that they can use it, that the team can build it, that it pays. Most of those beliefs are fine. One or two can sink the idea. This skill finds those few and tests them as cheaply as the decision allows.

## Surface the assumptions

Ask the user to describe the idea as a short story: who uses it, when, what they do, what happens next, why the business gains. Then go through the story line by line and ask "what has to be true here?" Sort each answer into one of these:

| Kind | Question | Example |
| --- | --- | --- |
| Desirability | Do they want this enough to change what they do? | Managers will switch from the spreadsheet |
| Usability | Can they find it and use it without help? | People notice the new tab |
| Feasibility | Can we build and run it? | The partner API returns data fast enough |
| Viability | Does it work for the business? | Support load stays manageable |
| Ethics and legal | Should we do it, and may we? | Storing this data is allowed where our users are |

Push for at least ten. The dangerous assumptions are usually the ones nobody thought to say.

## Rank them

Place each assumption on two scales: how bad it is if it is false (impact), and how much evidence exists today (from none to strong). Test first the ones that are high impact and low evidence. Be strict about evidence: a stakeholder's confidence is not evidence; a past interview story or usage data is.

Pick two or three to test now. Testing everything is a way of delaying the decision.

## Choose the smallest honest test

Match the test to the assumption. Bigger tests are slower and more expensive; use them only when a small one cannot answer the question.

- **Desirability:** interview about past behaviour; a landing page or in-product link that describes the feature before it exists (a "fake door"), followed by an honest message; a concierge version done by hand for a few customers.
- **Usability:** a clickable prototype with five or so target users given a task, watching where they stall.
- **Feasibility:** a short technical spike with a time limit, run by an engineer, answering one question.
- **Viability:** a cost model, a conversation with support, legal or finance, a pricing page test.
- **Data you already have:** often the cheapest test of all. Check logs, tickets and past experiments first.

Fake doors and pricing tests show real people something that is not real. They must end with a plain explanation, must not take payment, and should be cleared with the user and whoever owns legal and brand questions. Consumer protection rules differ by country; tell the user to check before running anything that looks like an offer.

## Write the test card before running it

```text
Assumption: Team leads will invite colleagues if invites are offered on the first screen.
Why it matters: Without invites, accounts stay single-user and do not convert.
Test: Show the invite prompt to new sign-ups for 2 weeks (feature flag, half of traffic), then wait 7 more days so the last sign-ups also get their full 7-day window.
Measure: Share of new accounts that send at least one invite in their first 7 days.
Pass if: The prompt group beats control by at least the smallest lift the team agreed is worth building for, and the analyst confirms the sample was big enough to detect that lift.
Fail if: No clear difference, or invites rise but invited people do not join.
Decision on pass: Build the full invite flow.
Decision on fail: Interview 5 team leads who skipped the prompt.
If inconclusive: <say now what you will do: extend once, switch to a qualitative test, or decide on other grounds>
Owner and date: <name>, review on <date>
```

The pass and fail lines are written before any data arrives. Changing them afterwards to fit the result defeats the test. If the test is a controlled experiment on a metric, ask a data person to check the sample size needed; small products often cannot reach a clear answer in two weeks, and a qualitative test may be the better choice. Do not stop an experiment early the first time the numbers look good; checking daily and stopping at the first good day makes a false win much more likely. Agree the run length up front.

## Common mistakes

- Testing the assumption that is easiest to test rather than the riskiest one.
- Asking people whether they would use something, then counting the yeses.
- Running a prototype test with colleagues instead of target users.
- Treating one test as final proof. A pass reduces risk; it does not remove it.
- Letting a test run on with no review date until nobody remembers why it exists.

## Approvals and close-out

The agent drafts the test cards. It does not switch on feature flags, launch pages or contact users; the user and their team do that after approving each test. When results come in, record the outcome against the card, say plainly whether it passed, and update the opportunity solution tree or spec with what changed.
