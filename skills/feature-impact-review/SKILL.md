---
name: feature-impact-review
description: "Reviews whether a shipped feature did what it was meant to, weeks after release: compares the success line set before launch with discovery, repeat use, the primary metric, guardrails and feedback, separates the feature's effect from seasonality, novelty and selection bias, and ends in a keep, improve, narrow or remove call. Use when someone asks \"did this feature work\", wants a post-launch review, feature retrospective or feature adoption analysis, asks \"should we keep this feature\", or a release has been live long enough to judge."
license: MIT
---

# Post-Launch Feature Impact Review

Shipping is not the finish line. Many features are launched, announced and never checked again, so the team cannot tell its wins from its noise, and unused features pile up and slow everything down. This skill runs an honest review of one feature after it has been live long enough, and ends with a decision rather than a report.

## Gather what was promised

Ask the user for:

- The spec or brief, and in particular the goal, the primary metric and the guardrails set before launch. If none were set, say so. The review then becomes a description of what happened, and the user should agree a success line now before looking at data, to avoid fitting the bar to the result.
- The launch date and rollout: everyone at once, staged, behind a flag, or as an experiment with a control group.
- Other changes around the same time: pricing, marketing campaigns, seasonal patterns, outages, other releases in the same area.
- Data access: analytics, database queries, support tags, survey results.

Wait until enough time has passed for usage to settle. For a daily-use feature, a few weeks may do. For a monthly task, you may need two or three cycles. Agree the window with the user.

## Look at it in four layers

**1. Discovery.** Of the users who could use the feature, how many saw it or tried it once? Low discovery points to placement or communication, not to the feature's value.

**2. Adoption.** Of those who tried it, how many used it again in the following period? Repeat use is the real signal; one-off clicks often come from curiosity.

**3. Outcome.** Did the primary metric move for users of the feature compared with similar users who did not use it, or compared with the control group if there was one?

**4. Side effects.** Did guardrails hold: support tickets, performance, errors, complaints, cancellation reasons?

```text
Eligible users in window:        <n>
Tried at least once:             <n>  (<%> of eligible)
Used again within <period>:      <n>  (<%> of those who tried)
Primary metric, users vs non:    <value> vs <value>
Guardrails:                      <each, with before and after>
Feedback themes:                 <from tickets, surveys, interviews, with counts>
```

## Be careful about cause

Comparing users who adopted a feature with those who did not is easy and misleading. Keen users try new things and also do better on most metrics anyway. Ways to get closer to the truth:

- If there was a controlled experiment, use its result and read it with the person who set it up.
- Compare the same users before and after they adopted it, and check whether non-adopters changed over the same period.
- Compare cohorts that signed up just before and just after launch.
- Check the timeline for other changes listed earlier, and for the same weeks in past years if the business is seasonal.
- Watch for the novelty effect: usage often spikes in the first days because the feature is new and announced. Judge on the weeks after that spike settles.
- If the feature was built because a metric had dipped, some recovery may have happened anyway as the metric drifted back to normal. Compare with the metric's usual range before the dip.

State clearly how strong the evidence is. "Adopters do better, but we cannot separate the feature from the fact that keen users adopt it" is an honest finding. A strong causal claim from correlation alone is not.

## Add the qualitative side

Numbers say what happened; people say why. Pull a small sample of support tickets and feedback mentioning the feature. If adoption is low, five short calls with eligible users who did not use it often explain more than any dashboard (the user-interview-script skill can help). Ask about the last time they did the task the feature was meant to help with.

## Make the call

End with one of these, and the reasons:

| Call | When |
| --- | --- |
| Keep as is | Met the success line, guardrails held |
| Improve discovery | Users who find it keep using it, but few find it |
| Improve the feature | People try it and drop off; feedback names fixable problems |
| Narrow it | Works well for one segment only; focus there |
| Remove | Missed the line, low repeat use, ongoing cost to maintain or support |

Removing a feature affects people who rely on it, however few. If the call is to remove it, plan the notice, any data export, and a timeline with the user, and remember any contractual promises. The agent proposes; the user and their team decide.

## Report

One page: what was promised, what happened in each layer, how confident the team can be about cause, what users said, the call and the next step with an owner. Share what was learned even when the feature failed; that is where most of the value is. The agent drafts the report and any queries, runs queries only with the user's permission, and does not change flags, hide features or contact users without approval.
