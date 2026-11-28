# Tickets from Kickoff call: Bramblewood Freight expense approvals

Meeting date: 2026-10-06
Attendees: Tess Varga (project manager, Pebblestack Studio), Jonah Pell (tech lead, Pebblestack Studio), Dolores Finch (finance director, Bramblewood Freight), Rafi Quill (operations manager, Bramblewood Freight)
Source: transcript-1-expense-approvals.md

## Stories

### S1. Submit an expense with a receipt photo

As an employee, I want to submit an expense from my phone with a photo of the receipt, so that receipts don't get lost in a shared inbox.

Priority: High ([00:07:52] Dolores Finch)
Source: [00:02:30] Dolores Finch; [00:03:15] Dolores Finch; [00:03:55] Dolores Finch
Labels: expenses

Acceptance criteria:
- Given I'm an employee on my phone, when I submit an expense with an amount, date, description, category and receipt photo, then the expense is saved and sent to my manager for approval. ([00:04:02] Rafi Quill)
- Given I haven't attached a receipt photo, when I try to submit the expense, then the submission is blocked.
- Given I'm filling in an expense, when I choose a category, then I can pick only Fuel, Meals, Lodging, Tolls or Other. ([00:03:55] Dolores Finch)

Related open questions: Q2, Q4

### S2. Approve or reject an expense as a manager

As a manager, I want to approve or reject expenses submitted by my team.

Priority: High ([00:07:52] Dolores Finch)
Source: [00:04:02] Rafi Quill; [00:05:30] Rafi Quill; [00:05:41] Dolores Finch
Labels: expenses

Acceptance criteria:
- Given an expense from my team is waiting for me, when I approve it, then it's marked as approved by the manager.
- Given an expense from my team is waiting for me, when I try to reject it without a reason, then the rejection is blocked. ([00:05:41] Dolores Finch)
- Given an expense from my team is waiting for me, when I reject it with a reason, then it's marked as rejected and the reason is saved with it. ([00:05:30] Rafi Quill)

Related open questions: none

### S3. Finance sign off for expenses over 500 EUR

As someone in finance, I want to sign off on expenses over 500 EUR after the manager has approved them.

Priority: Medium ([00:07:52] Dolores Finch)
Source: [00:04:02] Rafi Quill; [00:04:40] Jonah Pell
Labels: expenses

Acceptance criteria:
- Given an expense over 500 EUR, when the manager approves it, then it goes to finance for sign off instead of being fully approved.
- Given an expense under 500 EUR, when the manager approves it, then it's fully approved with no finance step.
- Given an expense is waiting for finance sign off, when someone in finance approves it, then it's fully approved.

Related open questions: Q1, Q5

### S4. Email the employee when an expense is approved or rejected

As an employee, I want an email when my expense is approved or rejected, so that I know the outcome without calling operations.

Priority: unset
Source: [00:08:30] Jonah Pell; [00:08:38] Rafi Quill; [00:05:30] Rafi Quill
Labels: expenses

Acceptance criteria:
- Given my expense under 500 EUR is waiting for my manager, when my manager approves it, then I get an email saying it was approved.
- Given my expense is waiting for my manager, when my manager rejects it, then I get an email that includes the reason my manager typed. ([00:08:38] Rafi Quill)

Related open questions: Q3, Q6

## Decisions

- D1. Phase one is a web app that works well on phones. No native iOS or Android app. Confirmed by Dolores Finch at [00:09:31] and Rafi Quill at [00:09:35].
- D2. Exporting approved expenses for the accountant is out of phase one. Confirmed by Dolores Finch at [00:10:48].

## Open questions

- Q1. Does an expense of exactly 500 EUR need finance sign off? Raised at [00:04:40] Jonah Pell. Owner: Dolores Finch (checking the expense policy document, due Friday per [00:11:39]). Blocks: S3.
- Q2. What do "fast" and "easy" mean in measurable terms, for example a maximum number of steps or seconds to submit an expense? Raised at [00:07:00] Dolores Finch. Owner: unassigned. Blocks: none.
- Q3. Should approval and rejection notifications also go to Slack? Raised at [00:08:51] Dolores Finch. Owner: Dolores Finch (asking IT). Blocks: none.
- Q4. How should expenses in złoty from the Gdańsk depot be handled: submitted in złoty, converted to euros, or both? Raised at [00:10:06] Rafi Quill, parked at [00:10:15]. Owner: unassigned. Blocks: S1 (currency of the amount field).
- Q5. Who besides Dolores Finch can give the finance sign off? Raised at [00:04:02] Rafi Quill ("Dolores, or someone in finance"). Owner: unassigned. Blocks: S3.
- Q6. For expenses that need finance sign off, should the employee get an approval email after the manager step, after finance, or both? Can finance reject at its step, and if so is a reason required? Raised at [00:08:30] Jonah Pell (not answered for the two step case). Owner: unassigned. Blocks: S4.
