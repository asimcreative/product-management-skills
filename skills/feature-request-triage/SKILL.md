---
name: feature-request-triage
description: "Sorts incoming feature requests from customers, sales, support and colleagues into one clean log: merges duplicates by underlying need, counts distinct accounts, records what is at stake, tags each need against product themes, flags urgent ones and drafts honest replies that neither promise nor dismiss. Use when someone says \"triage feature requests\", \"too many requests from sales\", \"organise customer feedback\", \"how do I say no to a feature request\", \"feature request backlog\", or has a pile of asks in tickets, notes or spreadsheets."
license: MIT
---

# Feature Request Triage and Customer Feedback Log

Feature requests are valuable data about problems, wrapped in someone's guess about the solution. Kept as a raw list, they become a popularity contest that rewards the loudest voice. Kept as a log of needs with evidence attached, they feed discovery and prioritisation. This skill does the sorting and drafts the replies.

## Find out what you are working with

Ask the user:

- Where requests come from: support tool, sales notes, community forum, emails, a spreadsheet. Get an export or paste.
- What fields are available: requester, account, plan, date, revenue or deal value, the original text.
- The current product themes or goals, so requests can be tagged against them.
- How requesters are told about outcomes today, if at all.
- Any requests that are tied to a signed contract or a deal in progress. These need separate handling and the user's attention.

Treat requester details as personal data. Work with account IDs where possible and do not copy contact details into documents that travel further than needed.

## The log format

One row per underlying need, with every request that points to it linked underneath:

```text
Need ID: N-014
Need (user's words): "I need to see which invoices are overdue without opening each one"
Asked as: "overdue filter", "red highlight for late invoices", "daily overdue email"
Requests: 9 (6 accounts) - links to each source
Segments: mostly small agencies; 1 larger account
At stake: 1 renewal flagged by success team; no open deals named
Theme: Getting paid on time
Workaround today: export to spreadsheet and sort by due date
Status: new / under review / planned / not planned / shipped
Decision note: <why, and date>
```

## Triage steps

1. **Read for the need.** For each request, ask what the person was trying to do. "Add dark mode" might be a preference, an accessibility need, or eye strain from evening use. If the text does not say, mark the need as unclear and list a question to ask.
2. **Merge duplicates by need, not by wording.** Three different asks can share one need (as above). One ask can hide two needs; split it.
3. **Count accounts, not messages.** One customer asking five times is one account. Note how many distinct accounts and which segments.
4. **Record stakes honestly.** Deal value or renewal risk comes from the user's data. Mark "unknown" rather than guessing.
5. **Tag against themes.** Requests that fit no theme are still logged. A growing cluster outside every theme is a signal for strategy review, not something to hide.
6. **Flag the urgent few.** Security problems, data loss, legal or accessibility barriers, and contractual commitments go straight to the user, outside the normal review.

## Patterns worth spotting

- A request that only comes from sales during deals may be about passing a buying checklist, not about daily use. Check with existing users before building.
- Many requests for small additions in the same area often mean the area's design is not working. Consider a rethink, not ten patches.
- Requests to export data elsewhere often signal that the product is missing the job people do next.
- Requests from people who are not the target user deserve a polite reply, not a roadmap slot.
- Vote counts on a public feedback board measure how many vocal users found the board, not how many users have the need. Use votes to find needs, then size them from accounts and usage.

## Replying to requesters

Draft replies for the user to send. Keep them short, honest and specific. Never promise a date or a feature that is not committed.

```text
Under review:
"Thanks for explaining how you track overdue invoices today. We've added your notes to a group of similar requests and we're looking at this area. I can't promise when or how we'll address it, but I'll let you know if that changes."

Not planned:
"Thank you for the suggestion. We've decided not to build a built-in timesheet, because we're focusing on invoicing and payments this year. Many customers in your situation connect a time tracking tool through our import; here's how: <link>."

Shipped:
"You asked about seeing overdue invoices at a glance. That's now available: <how to find it>. Thanks for helping shape it."
```

The agent drafts these. The user, or the support or sales owner, reviews and sends each one. Nothing goes to a customer without that approval.

## Hand-off

Return the merged log sorted by theme and then by account count, the urgent flags, the unclear needs with questions to ask, and the reply drafts. Suggest which needs deserve discovery (see the user-interview-script skill) and which can go straight into prioritisation. Do not change statuses in the user's support or feedback tool unless they ask and confirm the changes.
