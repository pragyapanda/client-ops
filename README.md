# client-ops

Claude Code skills for teams that deliver work to clients: turn meeting transcripts into tickets, write the weekly client update, and produce UAT reports where every PASS is backed by evidence.

## Start here

When a team builds software for a client, a lot of the week goes on paperwork around the build. Someone turns an hour of meeting talk into tickets (small tasks the team can pick up). Someone writes the weekly update for the client. Before launch, someone collects proof from UAT (user acceptance testing, where the client tries the software and signs off that it works).

This repo adds three helpers to Claude Code, an AI assistant that runs on your computer. They come as one plugin (an add on you install in a couple of commands) and draft that paperwork from your own notes, transcripts and screenshots. Each one sticks to what the source material shows. A vague remark in a meeting becomes an open question, not an invented requirement, and a test only counts as passed if a screenshot or log proves it.

| You give it | You get back |
| --- | --- |
| A meeting transcript | Tickets that say who needs what and how you'll know it's done, ready for Jira or Linear |
| A folder of notes and closed tickets | A one page client update: done, next, risks, decisions needed |
| A test plan and a folder of screenshots | PASS, FAIL or NOT OBSERVED for each test, plus a sign off recommendation |

Who it's for: project managers, delivery leads and consultants who run client projects.

<!-- TODO: 30 second GIF of meeting-to-tickets running on examples/meeting-to-tickets -->

## Install

In Claude Code:

```
/plugin marketplace add pragyapanda/client-ops
/plugin install client-ops@client-ops
```

Restart Claude Code and the three skills below are available. Claude picks them up automatically when your request matches, or you can call them by name.

## Skills

### `/client-ops:meeting-to-tickets`

Paste a meeting transcript and get user stories with acceptance criteria, as Markdown or as a CSV you can import into Jira or Linear. Decisions and open questions come out in their own sections. Every story points back to the line in the transcript it came from, and anything vague goes to open questions instead of becoming a made up requirement.

```
/client-ops:meeting-to-tickets examples/meeting-to-tickets/transcript-1-expense-approvals.md
```

### `/client-ops:client-status`

Point it at a folder of notes, closed tickets and Slack threads, and get a single page weekly update for the client: Done, Next, Risks, Decisions needed. It only reports work as done when a ticket or note backs it up, and it keeps internal comments out of the client's view.

```
/client-ops:client-status examples/client-status/input/
```

### `/client-ops:uat-evidence-report`

Give it a UAT test plan and a folder of evidence (screenshots, logs, exported results). Each case comes back as PASS, FAIL or NOT OBSERVED, followed by a sign off recommendation.

The rule behind it: **every PASS must be observed.** A tester writing "checked, works" isn't evidence. If Claude can't open a file that shows the expected result, the case is NOT OBSERVED, and the report says what evidence is missing.

```
/client-ops:uat-evidence-report examples/uat-evidence-report/test-plan.md examples/uat-evidence-report/evidence/
```

## Examples

Every skill has an invented input and the output it should produce in [`examples/`](examples/). All companies, people and projects in them are fictional. Don't commit real client data to a fork of this repo.

## Why I built this

<!-- DRAFT: replace with your own words -->
On client projects, most of my hours don't go into building the product. They go into the work around it: turning an hour of meeting talk into tickets someone can pick up, writing the weekly update, and chasing testers for proof of what they actually saw. I've seen UAT sign off rest on a spreadsheet of ticks, and a tick only tells you someone said it worked. So my rule is that every PASS must be observed: if I can't open a screenshot, log or export that shows the expected result, the case isn't passed. These skills take the repetitive parts off my plate and hold that line for me.

## Built with Claude Code

I designed these skills and built this repo with [Claude Code](https://claude.com/claude-code).

## License

MIT
