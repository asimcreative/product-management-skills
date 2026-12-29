---
name: competitor-feature-teardown
description: "Studies how competing and substitute products handle one specific job, using public and fairly accessed sources, and turns it into a comparison of design decisions, trade-offs and gaps that informs your own product without copying it. Use when someone asks for a competitor analysis of a feature, a feature teardown or comparison, \"how do other apps do X\", \"compare us to competitors\", \"what are the alternatives doing\", or is about to design something other products already offer."
license: MIT
---

# Competitor Feature Analysis and Teardown

Looking at how others solve a problem saves time and reveals expectations users already carry. Copying feature lists does the opposite: it imports someone else's trade-offs without their reasons. This skill studies one job across a few products, explains why each made the choices it did, and ends with options for your own product.

## Scope it tightly

Ask the user:

- Which job, specifically? "Onboarding" is too broad. "Getting a new team member from invite to first completed task" is a teardown.
- Which products? Include two or three direct competitors, one product from a different category that users also use for this job, and the do-nothing option (spreadsheet, email, paper). Users compare you with their workaround, not only with rivals.
- What question should the teardown answer? For example: "Should invites happen during setup or after?"
- What access is fair: public websites, help centres, public demos, free trials signed up for openly, review sites, recordings people have published.

## Rules on sources

Use only information gained honestly. Do not use leaked documents, accounts created under false names, private materials shared in breach of an agreement, or scraping that breaks a site's terms or robots rules. If the user mentions that a former employee of a competitor is offering details, advise them not to use it and to speak to whoever handles legal questions. Note the date for every observation, since products change often. Read the terms before using a free trial: some products forbid using an account for competitive analysis or benchmarking. If the terms are unclear, the user should ask whoever handles legal questions before anyone signs up.

## Walk through the job in each product

For each product, go through the job step by step as a new user would, and record:

```text
Product: <name>     Date seen: <date>     Source: <trial / help docs / public video>
Step 1: <what the user sees and does>
Step 2: ...
Steps to finish the job: <count>
Where it asks for information: <fields, and whether required>
Defaults chosen for the user: <what is pre-filled or assumed>
What happens on error or empty state:
Help offered: <tooltips, guides, human help>
Pricing gate: <which plan includes it, from the public pricing page>
Notable choice: <the design decision that stands out>
```

Take screenshots only for internal reference when terms allow, and do not republish them.

## Compare approaches, not features

Put the products side by side by the decisions they made, not by a tick list:

| Decision | Product A | Product B | Spreadsheet | Trade-off |
| --- | --- | --- | --- | --- |
| When to invite teammates | During setup, required | After first task, optional | Share link anytime | Early invites spread use; forced invites drop off people evaluating alone |
| Default permissions | Everyone is admin | Viewer by default | Edit for all | Fewer clicks against more safety |
| Templates | 20 by industry | None | Copy last month | Faster start against harder choice |

The trade-off column is the useful one. It is where you reason about why each product chose what it did, given its likely customers and pricing. Mark it as your interpretation; you rarely know their real reasons.

## Add the user's view

Public reviews, community threads and your own interview notes often say what users like or dislike about each approach. Collect these with links and dates. Treat review sites with care: they skew to strong opinions, and some reviews are incentivised. Patterns across many reviews mean more than any single one.

## Turn it into options

End with choices for your own product, each tied to your users and strategy:

```text
Option 1: Invite during setup, but skippable.
  For: matches what users of A expect; supports our goal of team accounts.
  Against: adds a step for solo evaluators, a group our research found common.
  Test with: prototype test with 5 solo evaluators and 5 team leads.

Option 2: Prompt to invite after the first completed task.
  ...
```

Recommend which option to test first and why. Do not recommend matching a competitor just because they have it; say what problem it would solve for your users.

## Traps

- Treating a competitor's feature as proof that it works. They may regret it.
- Comparing your product's roadmap to their shipped product, or the reverse.
- Letting the teardown become a list of everything they have that you lack. That list never ends.
- Ignoring the substitute (spreadsheet, email) that most of your prospects actually use.
- Presenting old observations as current. Always show the date.

## Deliverable

Hand the user the scoped question, the walkthrough notes, the comparison table, the user-view evidence with links, and two or three options with a suggested test. The agent does not sign up for competitor trials or contact competitors' staff or customers on the user's behalf without the user's explicit approval for each.
