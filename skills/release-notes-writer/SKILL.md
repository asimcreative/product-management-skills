---
name: release-notes-writer
description: "Turns merged tickets, pull request titles or a sprint summary into release notes and changelog entries users actually read: grouped by what changed for them, in plain words, with breaking changes and required actions at the top and internal noise left out. Also drafts a short internal version for support and sales. Use when someone says \"write release notes\", \"what's new post\", \"changelog for this release\", \"product update for customers\", \"turn these tickets into release notes\", or is shipping a version."
license: MIT
---

# Release Notes and Changelog Writer

Release notes are for the people who use the product, not for the team that built it. A list of ticket titles ("Refactor auth middleware", "Fix #4821") tells users nothing and hides the one change they needed to know about. This skill sorts raw change lists into notes a customer can scan in under a minute, and makes sure nothing that affects them is missed.

## Collect the raw material

Ask the user for:

- The list of changes: ticket titles and descriptions, merged pull requests, or a summary from the team. Descriptions help more than titles.
- The release name or version and the date it reaches users. If rollout is gradual, say who gets it first.
- Who reads the notes: end users, admins, developers using an API, or all of them. Each needs a different level of detail.
- Where they will appear: in-app panel, help centre, email, a changelog page, app store text. App stores often limit length; ask the user to check the current limit.
- Anything that must not be mentioned yet: unannounced features, security fixes still being rolled out, customer names.

## Sort every change

Go through each item and place it in one bucket:

| Bucket | Goes in the notes? | Example |
| --- | --- | --- |
| Action required or breaking | Yes, at the very top | API field renamed; old login links stop working |
| New | Yes | Bulk edit for invoices |
| Improved | Yes, if users would notice | Search now matches partial names |
| Fixed | Yes, if users hit it or reported it | Totals now update after deleting a line |
| Internal | No | Dependency upgrades, refactoring, test changes |
| Security | Only as the security owner directs | See below |

When a ticket's effect on users is unclear, ask the user or the engineer. Do not guess what a change does.

Security fixes need care. Some teams disclose them in the notes, some publish separate advisories, and the timing may depend on when all users are patched. Follow the user's security owner; never describe how to exploit an issue.

## Write each line from the user's side

Lead with what the user can now do or what is different, then where to find it if needed.

| Team wording | User wording |
| --- | --- |
| Implemented batch update endpoint for invoice entity | You can now edit up to 100 invoices at once. Select them in the list and choose Edit. |
| Fixed race condition in totals recalculation | Invoice totals now update straight away when you remove a line. Before, they sometimes needed a refresh. |
| Migrated date picker component | The date picker is easier to use with a keyboard. |

Rules of thumb:

- One change per line, one or two sentences.
- Present tense and second person: "You can now...".
- Name the screen or menu where the change lives.
- For fixes, describe the symptom users saw, not the cause.
- For breaking changes, say what changes, when, who is affected, and exactly what to do, with a link to steps. If the product or API uses semantic versioning, a breaking change needs a new major version; confirm the version number with engineering. Check any notice period the API policy or customer contracts promise before the change ships.
- No hype words. Let the change speak.

## Template

```text
<Product> <version or date>

Action needed
- <What changes, who is affected, what to do, by when. Link to steps.>

New
- <Headline change in one sentence.> <Where to find it.>

Improved
- ...

Fixed
- ...
```

Leave out empty sections. If a release is all fixes, say so in one line at the top ("This release fixes several issues with invoice totals and exports.").

## Internal version

Make a second, short note for support, sales and success teams with: what changed, likely customer questions and the answers, known limitations, which plans include each change, and who to ask. This version can name tickets and internal details; the customer version must not.

## Checks before publishing

- Every user-facing change in the raw list appears, and nothing internal leaks through.
- Breaking changes are first and impossible to miss.
- Each feature mentioned is actually live for the readers on the release date, including plan and region limits.
- Links work and screenshots match the shipped interface.
- Names, numbers and limits match the product (ask the user to confirm them).
- Read it as a customer who uses only one part of the product: can they find what affects them in seconds?

## Approval

Hand both versions to the user. The agent does not publish to a changelog, send release emails, post in-app announcements or submit store text. Those happen only after the user has reviewed the final wording and approved each channel.
