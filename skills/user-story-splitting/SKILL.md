---
name: user-story-splitting
description: "Breaks a large feature or epic into thin user stories that each deliver something usable end to end, using proven splitting patterns, and writes clear acceptance criteria for each in Given, When, Then form, including the unhappy paths. Use when someone says \"split this epic\", \"write user stories\", \"user story examples\", \"acceptance criteria\", \"this story is too big\", \"break down the feature for sprint planning\", or a ticket cannot be finished in a few days."
license: MIT
---

# User Story Splitting and Acceptance Criteria

A story that takes three weeks hides its risk until the end. Thin stories expose it early: each one can be built, tested and shown to a user within days. The trick is to split by slices of user value, not by technical layer. "Build the database tables" is a task; nobody can use it.

## Understand the whole before cutting

Ask the user for the epic or spec, and find out:

- Who the user is and what they are trying to finish.
- The full flow, start to end, as the user would walk it.
- What the team considers the smallest version a real user could use, even if rough.
- How the team estimates and what "small enough" means for them (for many teams, a story fits in a few days of work).
- Any deadline or dependency that forces an order.

## Story format

```text
As a <specific role>
I want to <do something>
so that <the outcome they care about>.
```

The "so that" line is the part most often left vague. If it says "so that I can use the feature", rewrite it. It should name a reason a person would recognise.

A good story is independent enough to ship alone, small enough to finish within the team's normal cycle, and testable by someone outside the team. Many teams check this with INVEST: Independent, Negotiable, Valuable, Estimable, Small, Testable. Of the six, Valuable is the one technical splits fail.

## Ways to split

Try these in order. Usually one or two will fit.

1. **Workflow steps.** Split a flow into its steps and ship the simplest path through all of them first. Invoice creation: create a draft, add lines, send. The first story might send a one-line invoice with no styling.
2. **Happy path first, variations later.** Ship the main case, then add the exceptions as their own stories.
3. **Business rule variations.** One story per rule: flat discount first, percentage discount next, tiered discount later.
4. **Data variations.** One input type now, others later: CSV import first, spreadsheet files next.
5. **Simple then complex interface.** A plain form now, drag and drop later.
6. **Defer performance.** Make it work for normal sizes; a later story makes it fast for very large ones. Say in the first story what size it supports.
7. **Operations.** Create and view first; edit, then delete, then bulk actions.
8. **Spike.** When nobody knows how to do something, a time-limited research task answers the question, and the stories come after it.

Avoid splitting into front end, back end and testing. Each piece looks finished and nothing works.

## Worked split

Epic (hypothetical): "Team members can request time off and managers approve it."

```text
S1 Employee requests a full day off; manager sees it in a list and approves. (no email, no calendar)
S2 Manager can decline with a reason; employee sees the status.
S3 Employee gets an email when the request is approved or declined.
S4 Half-day requests.
S5 Request shows remaining allowance; warn if it would go below zero.
S6 Approved time off appears on the team calendar.
S7 Manager approves several requests at once.
```

S1 alone is usable by a small team, and it tests the core assumption: that people will request time off in the tool instead of by message.

## Acceptance criteria

Write criteria for each story as concrete examples. They tell the developer when to stop and tell the tester what to check.

```text
Story S2: Manager can decline with a reason

Given a pending request from Sam
When the manager chooses Decline and enters "Team offsite that week"
Then the request status is Declined
And Sam sees the status and the reason on the request

Given a pending request
When the manager chooses Decline and leaves the reason empty
Then the request is not declined
And the manager sees "Please add a reason"

Given a request that is already approved
When the manager opens it
Then the Decline option is not shown
```

Checks for the criteria:

- Each one is pass or fail. "Works well" or "looks nice" cannot be tested.
- At least one unhappy path per story: empty input, no permission, wrong state, failure of an outside service.
- No implementation detail unless it is a real constraint.
- Three to seven criteria per story is typical. Many more suggests the story should be split again.

## Final pass

Line the stories up in the order they would ship and check that after each one the product still works and is a little more useful. Mark which stories make up the first release. Hand the list to the user to review with their team; the agent does not create, edit or move tickets in a tracker unless the user asks it to and approves the changes.
