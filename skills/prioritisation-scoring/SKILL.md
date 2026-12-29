---
name: prioritisation-scoring
description: "Ranks a backlog of features, bets or fixes with a prioritization method that fits the decision (RICE, ICE, MoSCoW, cost of delay or a value and effort matrix), shows every input and its source, and checks the ranking against strategy, dependencies and commitments before anyone treats the score as the answer. Use when someone says \"prioritize this backlog\", \"prioritise features\", \"RICE score\", \"what should we build next\", \"value vs effort\", \"cost of delay\", \"WSJF\", or must choose among competing work."
license: MIT
---

# Feature Prioritization with RICE, ICE and Cost of Delay

A scoring model does not make the decision. It makes the reasoning behind the decision visible, so people can argue about the inputs (how many users, how much effort) instead of arguing about whose idea it is. This skill picks a method that fits, fills it with honest inputs, and then sanity-checks the ranking.

## Questions before any scoring

- What is the goal for this period? Items are scored against a goal, not in the abstract. If there is no agreed goal, prioritisation will keep going in circles; raise this with the user first.
- How many items, and how different are they? Ten similar features suit a formula. A mix of a bug, a compliance deadline and a new product line does not.
- What is fixed regardless of score: legal deadlines, contract commitments, security fixes, outages? Put these in a separate "committed" list above the scored list, with the reason.
- Who decides in the end? The score informs that person or group; it does not replace them.

## Pick a method

| Method | Good for | Watch out for |
| --- | --- | --- |
| Value and effort grid | Quick first sort of a long, rough list | Everything drifts to "high value" |
| ICE (impact, confidence, ease) | Growth ideas and small tests | Three guesses multiplied together look precise |
| RICE (reach, impact, confidence, effort) | Features where reach can be estimated from data | Reach dominates; niche but critical work sinks |
| Cost of delay divided by duration | Work where timing matters: deadlines, seasonal value, competitors | Needs a rough money or value per week, which is hard to agree |
| MoSCoW (must, should, could, won't) | Cutting scope for one release with a fixed date | Everything becomes a Must; it sorts scope, it does not rank a backlog |
| Pairwise comparison | Small lists where people disagree | Slow beyond about ten items |

If in doubt, start with a value and effort grid to drop the clear losers, then use RICE or cost of delay on what is left.

## RICE, done carefully

```text
score = (reach x impact x confidence) / effort
```

- **Reach:** how many people or accounts the item affects in a set period, for example per quarter. Use one unit for the whole list, people or accounts but never a mix, or the scores cannot be compared. Take it from data where possible and write the source next to the number.
- **Impact:** how much it moves the goal for each person reached. A common version uses a small fixed scale such as 3 (massive), 2 (high), 1 (medium), 0.5 (low), 0.25 (minimal). Agree the scale with the team and keep it fixed for the whole list.
- **Confidence:** how sure you are about reach and impact, for example 100%, 80% or 50%. Below 50% means you are guessing; consider a discovery test instead of scoring.
- **Effort:** total team time across design, engineering and others, in person-weeks or person-months. Ask the people who will do the work, not the requester.

Worked example with hypothetical numbers:

| Item | Reach / qtr | Impact | Confidence | Effort (person-months) | Score |
| --- | --- | --- | --- | --- | --- |
| Bulk edit | 2,000 | 1 | 80% | 2 | 800 |
| Saved filters | 5,000 | 0.5 | 80% | 1 | 2,000 |
| Approval workflow | 300 | 3 | 50% | 4 | 113 (112.5 rounded) |

Check each row by hand: 2,000 x 1 x 0.8 / 2 = 800; 5,000 x 0.5 x 0.8 / 1 = 2,000; 300 x 3 x 0.5 / 4 = 112.5. Confidence goes in as a decimal (80% = 0.8).
Saved filters ranks first. Before accepting that, ask: is the approval workflow the thing blocking the enterprise deals the goal depends on? If so, reach in user counts is the wrong measure for it, and that is a sign to use cost of delay or to place it in the committed list with a stated reason.

## Cost of delay in short

For each item, estimate the value lost for each week it is not done (sales lost, cost kept, risk carried), then divide by how many weeks it takes. Do the highest ratio first. The value per week is usually a rough range; that is fine, as long as the same rough approach is used for every item. Ask the user for the figures and never invent them.

Hypothetical example in value points per week: item A loses 10 points a week and takes 2 weeks (ratio 5); item B loses 6 a week and takes 1 week (ratio 6). B goes first. Check the total: B then A costs 6 x 1 + 10 x 3 = 36 points of delay; A then B costs 10 x 2 + 6 x 3 = 38. Weighted shortest job first (WSJF) in scaled agile uses the same idea with a relative score for cost of delay and for job size.

## Sanity checks after scoring

- **Strategy:** does the top of the list serve the stated goal? If the top five are all small improvements for existing users while the goal is new-customer growth, something is off.
- **Dependencies:** an item may score low but unblock several others. Move it up and say why.
- **Spread of bets:** a list made only of small safe items or only of large risky ones is a warning.
- **Gaming:** inflated reach or impact from whoever wants the item. Ask for the source of every high number.
- **Debt and quality:** maintenance, performance and reliability work rarely scores well on reach-based formulas. Many teams set aside a fixed share of capacity for it instead of scoring it.
- **Score ties:** differences of a few percent between scores are noise. Treat items within the same band as equal and decide on other grounds.

## Output

Give the user: the committed list with reasons, the scored table with the source for each input, the ranked recommendation, the items moved against their score and why, and what was left out. Make it clear that this is a proposal for the decision-maker. The agent does not reorder a shared backlog or change ticket priorities until the user approves.
