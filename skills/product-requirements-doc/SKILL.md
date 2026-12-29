---
name: product-requirements-doc
description: "Writes a product requirements document (PRD) or feature spec that engineers, designers and stakeholders can build from and argue with: problem and evidence, goals and non-goals, users and scenarios, testable requirements ranked Must, Should or Could, edge cases, metrics, risks, rollout and open questions. Use when someone says \"write a PRD\", \"PRD template\", \"product spec\", \"requirements document\", \"feature brief\", \"one-pager for engineering\", or has an agreed problem to hand to a team to design and build."
license: MIT
---

# Product Requirements Document (PRD) Writer

A spec is a tool for reaching shared understanding before code is written, not a contract and not a record of everything. The best specs are short where the team agrees and detailed where it does not. This skill writes a spec that says what and why, leaves how to the people who build it, and makes every open decision visible.

## Check the ground first

Before drafting, confirm with the user:

- Is the problem agreed? If there is no problem statement, write that first (see the problem-statement-writer skill). A spec built on an unagreed problem gets rewritten in review.
- Who will read it: engineers, design, support, sales, legal? Each needs different detail.
- How big is the work? A two-day change needs half a page. A quarter-long project needs the full template.
- What is fixed: a date, a budget, a technical platform, a contract promise? Constraints belong at the top.
- Which decisions are already made and which are still open.

## Template

Use the parts that apply. Delete empty headings rather than writing "N/A".

```text
Title, owner, status (draft / in review / agreed), last updated, reviewers

1. Problem
   One paragraph and the evidence. Link the problem statement.

2. Goals
   What changes for users and the business if this works. Tie to a metric.

3. Non-goals
   Things a reasonable reader might expect that this will NOT do.

4. Users and scenarios
   Who, and 2 to 4 short stories of the work they do, start to finish.

5. Requirements
   Numbered. Each marked Must / Should / Could.
   Each one testable: someone can say yes or no that it is met.

6. User experience
   Links to designs, or a description of the flow. Empty states, errors.

7. Edge cases and rules
   Permissions, limits, time zones, deleted data, very large or empty inputs.

8. Metrics
   Primary metric, guardrails, how they will be measured, baseline.

9. Risks and dependencies
   Other teams, vendors, legal or privacy review, migration of old data.

10. Rollout
    Who gets it first, feature flag, support and sales briefing, docs.

11. Open questions
    Each with an owner and a date to decide by.
```

## Writing requirements that can be tested

Each requirement describes behaviour a tester could check. Compare:

| Vague | Testable |
| --- | --- |
| The export should be fast | Export of up to 10,000 rows finishes in under 30 seconds, or the user is told it will arrive by email |
| Easy to share | An editor can share a report with a person in the same workspace in two clicks from the report page |
| Support all file types | Accepts CSV and XLSX up to 25 MB; other types show the message "Only CSV or XLSX files" |

If most requirements are marked Must, the ranking is not doing its job. Ask which ones the first release truly cannot ship without, and move the rest down.

The numbers in a requirement are decisions, not facts. Ask the user or the team where each one came from, and note it when it is a guess.

Keep requirements about outcomes for the user. "Use a modal" is a design choice; "the user can confirm or cancel before anything is deleted" is a requirement.

## Edge cases people forget

Walk through this list with the user and write down a rule for each one that applies:

- First use, with no data yet (empty state).
- Very large accounts, long names, many items.
- Permissions: who can see, edit, delete; what a removed user loses.
- Two people editing the same thing at once.
- Undo, and what happens to data on delete or account closure.
- Time zones, dates, currencies, languages, right-to-left text if supported.
- Offline or slow network, partial failure halfway through.
- Accessibility: keyboard use, screen readers, colour contrast.
- Personal data: what is collected, where it is stored, who can see it. Privacy rules differ by country; flag it for review rather than deciding.
- Billing: does this change what any plan includes?

## Review the draft

Read it as each audience would:

- **Engineer:** Could I estimate this? Is anything I need missing or contradictory?
- **Designer:** Is the problem clear enough to design for, or have I been handed a solution?
- **Support:** Will I know what changed and how to answer questions about it?
- **Leader:** In two minutes, can I see why we are doing this and how we will know it worked?

Then cut. Remove background that does not affect a decision, repeated points, and requirements nobody will check. If a section exists only to look complete, delete it.

## Keeping it alive

Mark the status and update it when decisions change during the build; a stale spec misleads more than no spec. Record decisions in the open questions section as they close, with the date and who decided. When the agent drafts the spec, it hands it to the user. It does not post it, assign reviewers or change tickets without the user's go-ahead.
