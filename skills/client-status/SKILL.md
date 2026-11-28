---
name: client-status
description: Turns a folder of project notes, closed ticket exports (Jira or Linear CSV) and pasted Slack threads into a one page weekly client update with four sections (Done, Next, Risks, Decisions needed). Use when the user asks for a weekly update, status report, client update, progress summary or "what do I send the client this week".
---

# Client status

Produce a single page weekly update a client can read in two minutes. Every claim traces back to a source file. Nothing internal reaches the client.

## Inputs

The user points you at a folder. Expect a mix of:

- Markdown notes (standups, call notes, internal notes)
- CSV exports of tickets from Jira or Linear (look for columns like key or ID, title, status, resolved or closed date, comments)
- Slack threads pasted as text or Markdown

Read every file in the folder before writing anything. If a file can't be read, say so.

## Step 1: Confirm the date range

The update covers one reporting period. Work it out from the user's request or the file dates. If it isn't clear (no dates given, or files span more than about ten days), ask: "Which dates should this update cover?" Don't guess.

Only count work that closed or happened inside the range.

## Step 2: Check for conflicts

Before drafting, look for inputs that disagree. Common cases:

- A ticket is marked closed in the CSV, but notes or Slack say it was reopened or is still broken
- Two sources give different dates or owners for the same item
- A client call note says one thing was agreed, a Slack thread says another

If you find any, stop and list them for the user in a short bullet list (what conflicts, which files). Ask how to treat each one. Draft only after they answer, or after they tell you to go ahead with your stated assumption.

A ticket that was closed and then clearly reopened (the sources agree on it) isn't a conflict. Treat it as not done and put it under Next.

## Step 3: Sort the material

Done: only items backed by a closed ticket or a note that clearly says it shipped. Reopened tickets don't count.

Next: work planned for the coming period, including reopened items.

Risks: anything that could slip the timeline, scope or quality, as the client would see it.

Decisions needed: questions only the client can answer, where the work is blocked or will be soon.

Drop everything else.

## Step 4: Draft using this template

```markdown
# [Project name] weekly update
[Client name] · [start date] to [end date]

## Done
- [Outcome in client language] ([source])

## Next
- [Planned item, with a target day if known]

## Risks
- [Risk]. Impact: [what the client would notice]. What we're doing: [action].

## Decisions needed
- [Decision]. Options: [A] or [B]. Needed by [date], so that [why the date matters].
```

If a section is empty, write "Nothing this week." Don't drop the heading.

## Rules

Sources. Put a compact reference after each Done item: the ticket ID (`LL-101`) or the file name (`client-call-notes.md`). Several sources go comma separated in one pair of brackets. Don't add sources to the other sections unless the user asks.

Client language. Describe outcomes the client cares about ("Managers now get an email when a claim needs approval"), not implementation ("Implemented SES webhook for approval_pending event"). No story points, sprint names, branch names, ticket statuses or tool names.

Risks. Each risk says what the impact is and what's being done about it. A risk with no action isn't ready to send; ask the user what the plan is.

Decisions. Name the decision, the realistic options and a by date if the sources give one. If they don't, leave the date out rather than inventing one.

Nothing internal leaks. Leave out:

- Blame of any person or team ("this slipped because X")
- Costs, rates, hours, budget burn or margin
- Names of other clients or their projects
- Internal tooling complaints, morale, staffing gossip
- Anything marked internal, private, "don't share" or similar

If an internal item hides a real client risk (for example, a budget overrun that will cut scope), don't write it up. Tell the user it exists and let them decide how to raise it.

Length. One page. Aim for under 350 words. Merge small related items and cut minor ones before trimming detail from risks or decisions.

Tone. Plain, calm, specific. Use the client's names for features. No hype, no padded apologies, no filler intro or sign off.

## Before you hand it over

Check the draft against this list and fix anything that fails:

1. Every Done item has a source, and that source shows it closed inside the date range
2. No reopened ticket sits under Done
3. No names of other clients, no costs, no blame
4. Every risk has impact and action
5. Every decision has options
6. Under about 350 words

Then give the user the update, followed by a short note (outside the update) listing anything you deliberately left out that they may want to handle separately.
