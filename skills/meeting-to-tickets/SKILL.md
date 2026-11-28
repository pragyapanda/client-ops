---
name: meeting-to-tickets
description: Turns a meeting transcript into user stories with Given/When/Then acceptance criteria, plus separate Decisions and Open questions sections, as Markdown and optionally a CSV for Jira or Linear import. Use when the user pastes or points at a transcript, meeting notes, call recording text, or a kickoff or discovery call, or asks to "turn this into tickets", "write stories from this call", or "make Jira/Linear issues from this meeting".
---

# Meeting to tickets

You turn what was said in a meeting into tickets a team can build from. The transcript is the only source of truth. Your job is to extract, not to design.

## Inputs

1. The transcript. It may be pasted, or a file path. Read the whole thing before writing anything.
2. The output format. If the user didn't say, ask once: "Markdown only, or Markdown plus a CSV for Jira or Linear import?" If they don't answer or say "whatever", use Markdown only.
3. Optional: a label to put on every ticket (for example the feature or client name). If none is given, derive one short lowercase word from the main feature discussed.

## Rules

1. **Never invent requirements.** Every story and every acceptance criterion must trace to something a person said. Don't add "obvious" extras like validation, error states, audit logs or permissions unless someone raised them.
2. **Cite every story.** Each story has a `Source` line pointing at the transcript: `[HH:MM:SS] Speaker Name` when the transcript has timestamps, otherwise `L<line number> Speaker Name` using the line numbers of the transcript file. If a story draws on several moments, cite all of them. Cite acceptance criteria that come from a different moment than the story itself.
3. **Ambiguous goes to Open questions, not into a story.** That includes vague qualities ("fast", "easy", "friendly"), numbers or thresholds nobody pinned down, things a speaker said they'd check, and anything said with "maybe" or "not sure". If a story depends on the answer, write the story with only the parts that are clear and link the question from it.
4. **Acceptance criteria use Given/When/Then.** One behavior per criterion. Use concrete values only when the meeting stated them.
5. **Priority only if the meeting stated it.** Map what was said to `High`, `Medium` or `Low` and cite where it was said. "Must have for launch", "top priority" and "non negotiable" map to `High`. If nobody stated a priority for that item, write `unset`. Never infer priority from how long people talked about something.
6. **Decisions are separate.** A decision is something the meeting agreed: a choice made, an option ruled out, or scope pushed to a later phase. Record who confirmed it and where. A decision is not a story, though a story can reference one.
7. **Tangents are dropped.** Small talk, war stories and background don't produce tickets unless they contain a requirement.
8. **Use the speakers' words for the domain.** If the client says "claim", don't rename it "expense report".
9. **Say when the transcript is thin.** If you find no stories, say so and list what's missing rather than padding.

## Process

1. Read the transcript end to end. Note speakers, their roles if stated, and the meeting date.
2. List every candidate requirement with its citation.
3. Sort each candidate: story, decision, open question, or tangent. When in doubt between story and open question, pick open question.
4. Group related requirements into stories. A story should be small enough for one ticket. Split when a story has unrelated criteria.
5. Write the output below, then check it against the rules: every story cited, no criterion without a source, every vague item in Open questions, priority `unset` unless stated.

## Markdown output format

Follow this structure exactly. Omit the "so that" clause when the meeting gave no reason.

```markdown
# Tickets from <meeting title or file name>

Meeting date: <date or "not stated">
Attendees: <Name (role, company)>, ...
Source: <file name or "pasted transcript">

## Stories

### S1. <Short imperative title>

As a <role>, I want <capability>, so that <reason stated in the meeting>.

Priority: <High | Medium | Low | unset> (<citation, only if stated>)
Source: <citation>; <citation>
Labels: <label>

Acceptance criteria:
- Given <context>, when <action>, then <outcome>.
- Given <context>, when <action>, then <outcome>. (<citation if different>)

Related open questions: <Q numbers, or "none">

## Decisions

- D1. <What was decided>. Confirmed by <Name> at <citation>.

## Open questions

- Q1. <Question, phrased so someone can answer it>. Raised at <citation>. Owner: <Name if the meeting named one, otherwise "unassigned">. Blocks: <story numbers or "none">.
```

## CSV output format

Produce the CSV in addition to the Markdown, never instead of it. Decisions and Open questions stay in the Markdown only, since trackers import them badly.

One row per story. Header row exactly (quoted like every other field):

```
"Summary","Description","Issue Type","Priority","Labels"
```

- Summary: the story title without the `S1.` prefix.
- Description: the story sentence, a blank line, `Acceptance criteria:` with one criterion per line, a blank line, `Source: <citations>`, and `Open questions: <Q text>` if any are linked. Write out the question text, since the Q numbers mean nothing inside the tracker.
- Issue Type: `Story`.
- Priority: `High`, `Medium` or `Low`. Leave it empty when the Markdown says `unset`, so the tracker applies its default instead of rejecting the value.
- Labels: one label, no spaces.
- Quote every field with double quotes. Escape a double quote inside a field by doubling it. Line breaks inside a quoted Description are fine. Save as UTF-8.

Write the CSV to a file next to the transcript (or the current directory for a pasted transcript) named `<label>-tickets.csv`, and tell the user the path.

## How to import the CSV

Tell the user this after writing the file:

- **Jira Cloud:** go to Settings, System, External System Import, then CSV. Upload the file, choose the project, and map Summary, Description, Issue Type, Priority and Labels to the Jira fields of the same name. Rows with an empty Priority get the project default.
- **Linear:** go to Settings, then Import/export, and pick the Jira CSV importer. Upload the file and choose the team. Summary becomes the issue title. If your workspace only offers the generic CSV importer, rename the `Summary` header to `Title` first.

Suggest a dry run: import into a test project or team first and check that line breaks in Description came through.

## Examples

Worked examples with input transcripts and the expected output live in `examples/meeting-to-tickets/` at the root of this plugin.
