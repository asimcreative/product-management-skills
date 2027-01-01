# Product Management Skills: 16 agent skills for product managers who write PRDs and user stories, run user interviews, prioritize with RICE and build roadmaps

**Product Management Skills is a free, open-source collection of 16 agent skills for product managers: write a problem statement or PRD, plan and synthesize user interviews, test assumptions, split epics into user stories with acceptance criteria, prioritize a backlog with RICE or cost of delay, build a Now, Next, Later roadmap, define product metrics and write release notes. Each skill is a SKILL.md file that teaches an agent the questions to ask, the order of work, the traps and the checks for one product task. They use the open Agent Skills format, so they work in Claude Code, Codex, Cursor and other agents.**

[![CI](https://github.com/asimcreative/product-management-skills/actions/workflows/ci.yml/badge.svg)](https://github.com/asimcreative/product-management-skills/actions/workflows/ci.yml) [![Skills: 16](https://img.shields.io/badge/skills-16-0c6b4e.svg)](#all-16-skills) [![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE) [![PRs welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](CONTRIBUTING.md)

**[Browse and search the skills on the website](https://asimcreative.github.io/product-management-skills/)**

If these skills save you time, a ⭐ star on GitHub helps other people find them.

## Install

Choose skills from a list, for any supported agent (needs Node.js 22 or newer):

```bash
npx skills add asimcreative/product-management-skills
```

Install one skill by name:

```bash
npx skills add asimcreative/product-management-skills --skill problem-statement-writer
```

In Claude Code, add the marketplace once, then install the plugin:

```text
/plugin marketplace add asimcreative/product-management-skills
/plugin install product-management-skills@product-management-skills
```

To install by hand, copy a folder from `skills/` into your agent's skills folder, for example `.claude/skills/`.

## All 16 skills

| Skill | What it does |
| --- | --- |
| [assumption-test-plan](skills/assumption-test-plan/SKILL.md) | Lists the assumptions behind a product idea (desirability, usability, feasibility, viability), ranks them by impact and evidence, and designs the smallest test for the riskiest ones, with pass, fail and inconclusive lines written before the test runs. |
| [competitor-feature-teardown](skills/competitor-feature-teardown/SKILL.md) | Studies how competing and substitute products handle one specific job, using public and fairly accessed sources, and turns it into a comparison of design decisions, trade-offs and gaps that informs your own product without copying it. |
| [feature-impact-review](skills/feature-impact-review/SKILL.md) | Reviews whether a shipped feature did what it was meant to, weeks after release: compares the success line set before launch with discovery, repeat use, the primary metric, guardrails and feedback, separates the feature's effect from seasonality, novelty and selection bias, and ends in a keep, improve, narrow or remove call. |
| [feature-request-triage](skills/feature-request-triage/SKILL.md) | Sorts incoming feature requests from customers, sales, support and colleagues into one clean log: merges duplicates by underlying need, counts distinct accounts, records what is at stake, tags each need against product themes, flags urgent ones and drafts honest replies that neither promise nor dismiss. |
| [interview-synthesis](skills/interview-synthesis/SKILL.md) | Turns user interview notes or transcripts into findings a team can act on: pulls out atomic observations, clusters them bottom up, counts how many participants showed each pattern, keeps the evidence attached and separates facts from interpretation. |
| [opportunity-solution-tree](skills/opportunity-solution-tree/SKILL.md) | Builds an opportunity solution tree that links one product outcome to the customer needs behind it, several candidate solutions for a chosen need, and the assumptions each solution rests on, so the team compares options instead of falling for the first idea. |
| [outcome-roadmap-builder](skills/outcome-roadmap-builder/SKILL.md) | Builds an outcome-based product roadmap in Now, Next and Later horizons, organised around problems and goals, with confidence that falls off honestly with time, and makes views for the team, leadership, sales and customers without promising dates the team cannot keep. |
| [prioritisation-scoring](skills/prioritisation-scoring/SKILL.md) | Ranks a backlog of features, bets or fixes with a prioritization method that fits the decision (RICE, ICE, MoSCoW, cost of delay or a value and effort matrix), shows every input and its source, and checks the ranking against strategy, dependencies and commitments before anyone treats the score as the answer. |
| [problem-statement-writer](skills/problem-statement-writer/SKILL.md) | Turns a vague request, complaint or feature idea into a one-page product problem statement that names who has the problem, when it happens, what they do today, what it costs them, the evidence behind it and what is out of scope. |
| [product-decision-record](skills/product-decision-record/SKILL.md) | Writes a short product decision record for a trade-off: the question, context, options with fair pros and cons including do nothing, the decision and who made it, accepted downsides, what would reopen it, and who was consulted. |
| [product-metrics-definition](skills/product-metrics-definition/SKILL.md) | Defines the metrics for a product or feature: one primary or north star metric tied to user value, the input metrics a team can move, guardrails and counter-metrics that catch harm, exact definitions with numerator, denominator and time window, a baseline, and the tracking events needed. |
| [product-requirements-doc](skills/product-requirements-doc/SKILL.md) | Writes a product requirements document (PRD) or feature spec that engineers, designers and stakeholders can build from and argue with: problem and evidence, goals and non-goals, users and scenarios, testable requirements ranked Must, Should or Could, edge cases, metrics, risks, rollout and open questions. |
| [product-stakeholder-update](skills/product-stakeholder-update/SKILL.md) | Writes a regular product status update for leadership and partner teams: progress against outcomes rather than a task list, what shipped and what it did, what changed in the plan and why, risks, and the specific decisions or help needed, in a form people read in two minutes. |
| [release-notes-writer](skills/release-notes-writer/SKILL.md) | Turns merged tickets, pull request titles or a sprint summary into release notes and changelog entries users actually read: grouped by what changed for them, in plain words, with breaking changes and required actions at the top and internal noise left out. |
| [user-interview-script](skills/user-interview-script/SKILL.md) | Plans and writes a customer discovery interview: the learning goal, who to recruit, a screener, an invitation, a consent line and a 30 to 45 minute interview guide built on past behaviour rather than opinions or pitches. |
| [user-story-splitting](skills/user-story-splitting/SKILL.md) | Breaks a large feature or epic into thin user stories that each deliver something usable end to end, using proven splitting patterns, and writes clear acceptance criteria for each in Given, When, Then form, including the unhappy paths. |

## Good skills to try first

| Your problem | Skill |
| --- | --- |
| Sales says we need a feature. How do I find out what problem it actually solves? | [problem-statement-writer](skills/problem-statement-writer/SKILL.md) |
| I'm talking to customers next week and I don't know what to ask them. | [user-interview-script](skills/user-interview-script/SKILL.md) |
| I have eight sets of interview notes and no idea what they add up to. | [interview-synthesis](skills/interview-synthesis/SKILL.md) |
| Engineering wants a spec by Friday and I only have a rough idea. | [product-requirements-doc](skills/product-requirements-doc/SKILL.md) |
| Everything in the backlog looks important. What do we build next? | [prioritisation-scoring](skills/prioritisation-scoring/SKILL.md) |
| This epic is huge and nobody can estimate it. | [user-story-splitting](skills/user-story-splitting/SKILL.md) |

## Who it is for

For product managers, founders doing product work, designers and engineers who own a product area, and anyone new to the role who wants a reliable method. You get skills that turn a feature request into a real problem, plan interviews that ask about past behaviour, keep evidence attached to every finding, write specs with testable requirements, split epics into thin stories, rank work with visible inputs, and review shipped features honestly. The agent drafts and checks; it never contacts customers, publishes notes or changes your tools without your approval.

## How a skill works

1. The agent sees only the name and description of each installed skill.
2. When your request matches a description, the agent loads the full instructions.
3. The agent follows the steps, checks the result, and tells you what it did and what it could not check.

You can also name a skill yourself: "Use the problem-statement-writer skill."

## What is in each skill

- **A clear trigger:** the situations and the words people use when they need it.
- **The order of work:** what to find out first and what to do next.
- **Known traps:** the mistakes that cause real problems.
- **Proof:** how to check that the result is right.
- **Limits:** what needs your decision or approval, and what the agent must not guess.

## Quality checks

`npm test` runs on every change. It checks the format of every skill, every relative link, the syntax of code samples, filler wording and promises that cannot be kept, and how much text any two skills share. It cannot prove that advice fits your situation, so review what your agent does.

## FAQ

### What should a PRD include?

A PRD (product requirements document) states the problem and its evidence, goals and non-goals, the users and their scenarios, numbered testable requirements ranked by need, edge cases, success metrics, risks, rollout and open questions. Write the problem statement first; a PRD built on a problem nobody agreed gets rewritten in review.

### How do you calculate a RICE score?

RICE score = (reach x impact x confidence) / effort. Reach is how many people or accounts the item affects in a set period, impact uses a small fixed scale agreed by the team, confidence is a percentage entered as a decimal, and effort is total team time such as person-months.

### How many user interviews are enough?

There is no fixed number. Many teams start with about five to eight interviews per user segment and stop when new calls stop revealing new patterns; if each call still surprises you, keep going.

### What is an opportunity solution tree?

It is a diagram, popularised by product coach Teresa Torres, that links one product outcome to the customer needs (opportunities) that could move it, several solutions for a chosen need, and the assumptions each solution depends on. It helps teams compare options instead of committing to the first idea.

### How do you write acceptance criteria for a user story?

Write each criterion as a concrete pass or fail example, often in Given, When, Then form, and include at least one unhappy path such as empty input, missing permission or a failed outside service. If a story needs many more than about seven criteria, split the story.

### Should a product roadmap have dates?

Near-term planned work can carry dates, and real commitments such as contracts or regulations must. Further out, many teams show problems and outcomes in Now, Next and Later horizons instead, because certainty falls off with time.

### What are agent skills?

An agent skill is a folder with a SKILL.md file: a short description that says when it applies, and instructions for doing one kind of task well. The agent reads the full instructions only when your request matches the description.

### Which tools can use these skills?

Any agent that supports the open Agent Skills format, including Claude Code, Codex, Cursor and GitHub Copilot. The files are plain Markdown, so you can also paste one into any chat assistant.

### Are these skills free for commercial work?

Yes. The MIT license covers personal, client and commercial use.

### Can I suggest or fix a skill?

Yes. Open an issue or a pull request at https://github.com/asimcreative/product-management-skills. Corrections with a source are the most welcome.

## See also

- [web-dev-skills](https://github.com/asimcreative/web-dev-skills): 410 agent skills for web developers
- [More open-source projects by the author](https://github.com/asimcreative)

If a skill saved you time, a star helps other people find it.

## License and author

[MIT](LICENSE). Made by [Muhammad Asim Saleem](https://www.asimsaleem.dev), a full-stack developer from Karachi, Pakistan.
