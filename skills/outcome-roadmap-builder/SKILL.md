---
name: outcome-roadmap-builder
description: "Builds an outcome-based product roadmap in Now, Next and Later horizons, organised around problems and goals, with confidence that falls off honestly with time, and makes views for the team, leadership, sales and customers without promising dates the team cannot keep. Use when someone says \"build a product roadmap\", \"now next later roadmap\", \"roadmap for the board\", \"customer-facing roadmap\", \"roadmap without dates\", \"our roadmap is a feature list\", or must explain what the product team will work on and why."
license: MIT
---

# Outcome-Based Product Roadmap (Now, Next, Later)

A roadmap is a statement of intent and order, not a delivery schedule. Feature lists with quarter dates turn into broken promises because the further out the plan, the less anyone knows. This skill builds a roadmap where the near term is specific, the far term is a set of problems to solve, and every item says why it is there.

## Gather the inputs

Ask the user for:

- The product strategy or company goals for the year, in their words. The roadmap must trace back to these.
- The outcomes the team is accountable for (metrics or customer changes).
- What is already in progress and what is committed to customers or partners, with the promise in writing if it exists.
- Recent discovery findings and the prioritised list, if there is one (the prioritisation-scoring skill can produce it).
- Team size and any known gaps: hiring, holidays, a platform migration that eats capacity.
- Who will see the roadmap: the team, leadership, sales, customers, investors.

## Shape of the roadmap

Use three horizons. The time span of each is up to the team; a common choice for a small product team is roughly the current quarter, the next one, and beyond.

| Horizon | What goes in | How specific |
| --- | --- | --- |
| Now | Work in progress or starting soon | Named solutions, scope agreed, team assigned |
| Next | Problems chosen, solutions being explored | Problem and target outcome; solution options, not commitments |
| Later | Problems and opportunities worth solving | Problem statements only; may change or drop |

Each item card carries:

```text
Theme or problem: <customer problem in plain words>
Why: <goal or outcome it serves>
Signal of success: <metric or behaviour change>
Confidence: high / medium / low
Status: in progress / exploring / not started
```

Group items under three to five themes that come straight from the strategy ("Make setup painless for small teams", "Win larger accounts"). Themes make the trade-offs visible: if a theme has nothing in Now or Next, it is not actually a priority.

## Turning a feature list into outcomes

When the user brings a list of features with dates, rework each one:

1. Ask what problem the feature solves and for whom. Write that as the item.
2. Ask what result would show it worked. That becomes the signal of success.
3. Move it to the horizon its confidence supports. A feature not yet designed does not belong in Now.
4. Keep the feature name as a note under Now items, where the solution really is decided.

Some items are genuinely date-bound: a regulation, a contract, a partner launch. Keep the date for those, mark them as commitments, and state the source of the date.

## Versions for each audience

Build one master roadmap, then make views from it. Never maintain separate versions that disagree.

- **Team:** all three horizons, with links to specs, discovery notes and open questions.
- **Leadership or board:** themes, outcomes, progress on last period's signals, the big bets and what was deliberately left out.
- **Sales and support:** what is coming soon and what to say about it, plus what not to promise.
- **Customers:** problems you are working on, in their language, with no dates unless committed. Add a plain line that plans can change.

A public or customer roadmap is a form of promise. Some companies have legal or financial reasons to be careful about forward-looking statements; tell the user to check with whoever owns that question before publishing.

## Review questions

Go through these with the user before it is shared:

- Can every item be traced to a goal? Items that cannot are either missing a goal or should not be there.
- Is the Now column more than the team can do? Add up what is in it against capacity, after taking off the share that bugs, support and unplanned work took last quarter. Ask the team for that share; a roadmap planned at full capacity slips by design.
- Is anything in Later that is really already decided, or in Now that is still a guess?
- Does the roadmap show what the team is not doing? A short "not now" list prevents repeated debates.
- Would a new team member understand why the order is what it is?

## Keep it current

Agree a rhythm: update Now as work moves, review Next and Later monthly or each quarter, and record what moved and why. A changed roadmap is normal; a roadmap that changes without explanation loses trust. The agent prepares the roadmap and the audience versions. It does not publish them, post them to customers or update shared tools until the user has reviewed and approved them.
