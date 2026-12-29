---
name: opportunity-solution-tree
description: "Builds an opportunity solution tree that links one product outcome to the customer needs behind it, several candidate solutions for a chosen need, and the assumptions each solution rests on, so the team compares options instead of falling for the first idea. Use when someone asks for an opportunity solution tree or an OST, wants to map product discovery, says \"too many ideas, where do we start\", \"connect research to the roadmap\", \"outcome to solutions\", or is choosing what to explore next after user interviews."
license: MIT
---

# Opportunity Solution Tree for Product Discovery

An opportunity solution tree is a picture of discovery thinking. At the top sits one outcome the team is asked to move. Under it are opportunities: needs, pains and desires found in research, phrased from the customer's side. Under a chosen opportunity sit several solutions. Under each solution sit the assumptions that must be true for it to work. The tree makes it obvious when a team has one idea and calls it a strategy.

## What the tree needs as input

Ask the user for:

- The outcome they are accountable for, ideally a product metric the team can influence (for example, share of new accounts that complete setup in the first week), not a business result they only partly control (company revenue).
- Their research: interview findings, support themes, usage data. Without these, the opportunities will be guesses; say so and label them.
- Ideas already in circulation, including the ones leadership has asked for. They go on the tree too, under the opportunity they serve, so they are compared fairly.

If the user brings a business outcome, help them pick a product outcome that leads to it and that the team can move within a quarter.

## Building it, level by level

**Outcome.** One per tree. Write it with its current value and the direction you want: "Week-one setup completion, now about X% (from the dashboard), increase."

**Opportunities.** Write each as something a customer would say: "I don't know which settings matter, so I leave them at default", "I need my manager to approve before I can invite people". Then:

- Group them. Large opportunities break into smaller, more specific ones underneath. Keep breaking down until an opportunity is small enough that a team could address it in weeks.
- Check that every opportunity traces to evidence. Mark guesses with a "?" so nobody mistakes them for findings.
- Remove solutions that slipped in. "Need a setup wizard" is a solution; the need is "I don't know what to do first".

**Choose a target opportunity.** Compare a few siblings on: how many customers feel it, how badly, how much moving it would move the outcome, and whether the team can do something about it. Pick one. Write down why, in two sentences.

**Solutions.** Generate at least three for the target opportunity, deliberately different from each other. One may be a small change, one a new flow, one non-software (a service, an email, a template). Comparing several is the point; a single solution cannot be compared to anything.

**Assumptions.** Under each solution, list what must be true for it to work, across four kinds:

- Desirable: customers want it and will choose it.
- Usable: they can figure it out.
- Feasible: the team can build and run it.
- Viable: it works for the business (cost, support, legal, brand).

## Plain text format

A tree in text is easy to keep in a document and review:

```text
OUTCOME: Week-one setup completion (now X%, increase)
|
+-- OPP: "I don't know what to do first after sign-up"  [P2, P4, P6]
|   +-- OPP: "I can't tell which settings matter"  [P4, P6]   <- TARGET
|   |   +-- SOL A: Recommended defaults per business type
|   |   |     assume: types are easy to pick (usable)
|   |   |     assume: defaults fit most accounts (desirable)
|   |   +-- SOL B: Short checklist with only 3 required steps
|   |   +-- SOL C: Offer a 15-min setup call (service, not software)
|   +-- OPP: "Setup takes longer than I expected"  ?
|
+-- OPP: "I need approval before inviting my team"  [P1, P5]
```

Brackets carry evidence. A "?" marks an opportunity with no evidence yet.

## Reading the tree for problems

- **A tall, thin tree** (one opportunity, one solution) means discovery has not really started.
- **Opportunities with no evidence** are research questions, not targets.
- **Solutions sitting directly under the outcome** mean the team skipped the customer need. Find the need or drop the idea.
- **Many solutions under every opportunity** but no target chosen means the team is avoiding a decision.
- **Leadership's pet idea fits no opportunity.** Raise this calmly with the user; it may serve a goal that is not on this tree, which is worth naming openly.

## What to do next

Take the riskiest assumptions under the leading solutions into the assumption-test-plan skill. Revisit the tree every week or two as tests and interviews come in; it is a working document, and a tree that never changes is not being used. Before the user presents it, check with them that any evidence codes do not reveal participant identities.
