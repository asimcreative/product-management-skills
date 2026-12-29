---
name: interview-synthesis
description: "Turns user interview notes or transcripts into findings a team can act on: pulls out atomic observations, clusters them bottom up, counts how many participants showed each pattern, keeps the evidence attached and separates facts from interpretation. Use when someone says \"synthesise these interviews\", \"synthesize user research\", \"what did we learn from the calls\", \"affinity map\", \"find themes in user research\", \"summarise customer interviews\", or has five or more interview notes and must decide what to do next."
license: MIT
---

# User Interview Synthesis: From Notes to Findings

Synthesis is where research most often goes wrong, because a confident summary can hide that the pattern came from two people, or from the interviewer's own beliefs. This skill keeps a trail from every finding back to who said or did what, so the team can check the claim instead of trusting it.

## Before reading the notes

Confirm with the user:

- The learning goal and the decision the research was meant to inform.
- How many interviews, and who each participant was (segment, current customer or not). A table of participants comes first.
- Whether the notes are verbatim transcripts or the interviewer's summaries. Summaries carry the interviewer's interpretation, so findings from them are weaker.
- Any participants who should be excluded, for example a call that turned into a sales demo.

Strip or replace personal names, emails and company names in anything that will leave the research folder. Use participant codes such as P1, P2.

## Step 1: pull out atomic observations

Go through each interview and write one line per observation. Each line holds one thing, with its source:

```text
P3 | behaviour | Exports the report to a spreadsheet every Friday to add the cost column by hand
P3 | quote      | "I don't trust the totals until I've redone them myself"
P5 | pain       | Missed a payment deadline because the reminder went to a shared inbox
P5 | workaround | Set a personal phone alarm for each due date
```

Types worth using: behaviour, quote, pain, workaround, goal, tool, surprise. Keep quotes exact. Do not merge two people into one line.

## Step 2: cluster from the bottom up

Group observations that describe the same underlying need or problem. Name each cluster with a sentence from the user's point of view ("I can't trust the numbers without checking them"), not a topic word ("Reporting"). Topic words hide whether there is a problem at all.

If a second person is available, ask them to tag two of the interviews on their own and compare. Where you tagged the same lines differently, the cluster names are unclear; fix them before going on.

Let clusters form from the data. If you start with the team's preferred categories, everything will seem to fit them. When an observation fits nowhere, keep it in an "unsorted" group and look at that group last; surprises live there.

## Step 3: count and weigh

For each cluster, record:

| Cluster | People (of N) | Segments | Strongest evidence | Against it |
| --- | --- | --- | --- | --- |
| Can't trust totals without redoing them | 5 of 8 | all | P3 and P7 shown redoing it on screen | P2 trusts totals fully |

Counting people, not mentions, stops one talkative participant from looking like a trend. Record who did not show the pattern as well; a finding that holds for one segment only is still useful, but say so. With small samples, these counts describe this group of participants. They do not give a percentage for the whole market, and the write-up must not imply that they do.

## Step 4: write findings, not themes

A finding is a sentence that someone could disagree with, plus why it matters:

```text
Finding: Most finance leads we spoke to (5 of 8) rebuild report totals by hand before sharing them, because past errors made them distrust the numbers.
Evidence: P1, P3, P4, P7, P8. Two did it live on the call.
Why it matters: Accuracy may block adoption more than missing features do.
Confidence: medium. Consistent story, but all eight came from one sales list.
Open question: Is the distrust about our product or about the source data?
```

Keep three layers separate in the write-up: what people did or said (fact), what the team thinks it means (interpretation), and what to do (recommendation). Readers should be able to reject your interpretation and still use the facts.

## Checks before sharing

- Every finding names its participants. If a finding has none, delete it or label it as a hypothesis.
- Look for findings that match exactly what the team believed before the research. Re-read the raw notes for those; that is where bias slips in.
- Ask whether the sample could explain the result. Recruiting only active users cannot reveal why people leave.
- Include at least one finding that surprised the team or contradicted a belief, or say clearly that none did.
- Quotes support findings. They are not findings on their own.

## Output

Give the user: a participant table, five to eight findings in the format above, ordered by how much they affect the decision, the list of assumptions that were weakened, and the questions still open. Suggest next steps such as the assumption-test-plan skill for anything that needs evidence beyond interviews. Share outside the team only after the user has checked that no participant can be identified.
