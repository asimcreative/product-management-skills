---
name: product-metrics-definition
description: "Defines the metrics for a product or feature: one primary or north star metric tied to user value, the input metrics a team can move, guardrails and counter-metrics that catch harm, exact definitions with numerator, denominator and time window, a baseline, and the tracking events needed. Use when someone asks \"what should we measure\", \"north star metric\", \"success metrics for this feature\", \"define KPIs\", \"activation metric\", \"tracking plan\", or a spec has a metrics section to fill in."
license: MIT
---

# Product Metrics, North Star and KPI Definitions

A metric without an exact definition becomes three different numbers in three different meetings. A metric that the team cannot influence becomes a source of anxiety, not action. This skill picks a small set of measures that reflect real value to users, writes them down precisely, and checks they can actually be collected.

## What to ask first

- What is being measured: the whole product, one area, or one feature?
- What does a user get from it when it works? Describe the moment of value in one sentence ("a manager sees who is on shift without calling anyone").
- What decisions will these numbers drive? A metric nobody will act on is not worth tracking.
- What data exists today: product analytics, database tables, billing, support tool? Who owns them?
- Are there privacy or consent limits on tracking for these users? Rules differ by country and by platform; tell the user to check before adding new tracking.

## Build the set in layers

**Primary metric.** One number that rises when users get more of the value described above. It should count behaviour, not visits. For a scheduling product, "weekly active teams that published a schedule" says more than "weekly logins". For a feature, it might be "share of eligible accounts that used the feature at least twice in 28 days".

**Input metrics.** Two to four measures that drive the primary one and that a team can change within weeks: activation rate, how often the core action happens, time to first value, share of invited users who join.

**Guardrails.** Measures that must not get worse while you push the primary metric: support tickets per active account, page load time, error rate, unsubscribe rate, refund rate. Name a threshold that would trigger a review.

**Counter-metric.** For any metric that can be pushed up in a harmful way, add one that would reveal it. More notifications sent should come with notification opt-outs.

## Write every definition exactly

```text
Name: Weekly active teams (WAT)
Question it answers: How many teams get value from the product each week?
Definition: Count of distinct team IDs where at least one member published or edited a schedule
Numerator / denominator: n/a (count)
Time window: from Monday 00:00 up to, but not including, the next Monday 00:00, in UTC
Excludes: internal, test and demo accounts (list how each is identified)
Source: events table, event "schedule_published" or "schedule_edited"
Owner: <name>
Baseline: <median and range over the last 8 full weeks, pulled on date>
Known limits: Teams that only view schedules are not counted
```

The parts people skip are the ones that cause fights later: time zone, what counts as active, which accounts are excluded, and whether a rate uses users or accounts as its base.

## Rates and ratios: decide the base

For any rate, write the numerator and the denominator in full. "Activation rate" might mean:

- New accounts that completed setup within 7 days, divided by all new accounts created in that week, or
- New users who did the core action once, divided by new users who signed up.

These give very different numbers. Pick one, name it carefully, and use cohorts (group by sign-up week) so that a big sign-up week does not distort the rate.

## Getting a baseline and target

Pull at least several weeks of history before setting a target, so you can see normal week-to-week movement. A change smaller than the usual swing is not a result. Leave out the current, unfinished week; a partial week always looks like a drop. If no history exists, the first goal is to collect it; say that instead of inventing a starting point.

Targets come from the user and their leadership. The agent can show what past movement looked like and what different targets would require, but should not pick the number.

## Tracking plan

List each event the metrics need, so engineers can check what exists and what to add:

| Event | Fired when | Properties | Exists? |
| --- | --- | --- | --- |
| schedule_published | User clicks Publish and save succeeds | team_id, user_id, shift_count | yes |
| invite_accepted | Invited user finishes sign-up | team_id, inviter_id | no |

Fire events on success, not on click, unless you want to measure attempts. Use stable IDs, not names or emails, and collect no personal data the metric does not need.

## Pitfalls

- **Vanity counts:** total sign-ups or page views only go up and say little about value.
- **Too many metrics:** past about five for a team, none of them gets attention.
- **Lagging only:** revenue and churn move slowly. Pair them with inputs that move within weeks.
- **Averages hiding the story:** a few heavy users can lift an average. Look at medians and distributions too.
- **Changing the definition quietly:** if a definition changes, record the date and note the break on every chart.

## Deliver

Give the user the metric set, each definition card, the baseline query or source to pull, and the tracking plan table. The agent may draft queries, but it runs them against company data only with the user's permission and changes no tracking code or dashboards without approval.
