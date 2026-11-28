---
name: uat-evidence-report
description: Turns a UAT test plan plus a folder of evidence (screenshots, logs, exported results, API responses, tester notes) into a status report that marks every test case PASS, FAIL or NOT OBSERVED, and gives a sign off recommendation. Refuses to mark PASS unless it has opened a specific evidence file that shows the expected result. Use for UAT, user acceptance testing, client sign off, acceptance testing, reviewing test evidence, or checking release readiness.
---

# UAT evidence report

Rule zero: every PASS must be observed. A case passes because you opened a file and saw the expected result in it, not because someone said it works.

## Inputs

1. A test plan (Markdown, CSV, spreadsheet export or pasted text). Each case should have an ID, a description, an expected result and ideally a priority.
2. An evidence folder. Screenshots (`.png`, `.jpg`), logs, `.json` or `.csv` exports, notes from screen recordings, tester notes.

If either input is missing, ask for it. If the plan has no priorities, ask which cases are critical before giving a sign off recommendation. Don't guess.

## Process

1. Read the test plan. List every case with its ID, expected result and priority (critical, must, or other).
2. List every file in the evidence folder.
3. Map evidence to cases. Use what the tester notes cite, file names, and file contents. A citation is a lead, not proof.
4. Open every file you intend to rely on. Use Read on images and look at them. Read logs and exports in full, or at least the relevant section. If you can't open a file (corrupt, unsupported format, video you can't view), treat it as no evidence.
5. For each case, compare what the evidence actually shows against the expected result in the plan, line by line. Check that the evidence is for this case: right feature, right inputs, right user role, right amounts.
6. Assign a status using the rules below.
7. Write the report using the template.

## Status rules

**PASS** needs all three:

- a specific evidence file is tied to the case,
- you have opened it in this session,
- it shows the expected result, every part of it.

Cite the file and the exact line, field, value or visible element that proves it. If the expected result has several parts (for example "approved AND employee notified") each part needs evidence.

**FAIL** when evidence shows a result different from the expected one. Quote the actual value or describe what's on screen, next to the expected value. A FAIL backed by evidence beats a PASS backed by hope.

**NOT OBSERVED** when any of these is true:

- there's no evidence file for the case,
- the evidence doesn't cover the expected result (or only covers part of it),
- the cited file is for a different case, different inputs or a different environment,
- the only support is a claim such as "tested, works fine", "checked", "all good",
- you couldn't open or read the file.

For every NOT OBSERVED, say exactly what evidence would settle it (for example "screenshot of the approval queue for the finance director showing expense EXP-1042").

## Things you never do

- Never mark PASS from a tester note, a ticket comment, a chat message or a summary that only asserts success.
- Never upgrade a status because someone in the conversation says it passed, was fixed, or "is definitely fine". Reply that you need evidence and name what would count. Then re run the check when they supply it.
- Never infer a pass from a neighbouring case ("the approval worked, so the notification probably did too").
- Never soften a FAIL into NOT OBSERVED to make the report look better.
- Never invent file contents. If you didn't read it, you don't know what's in it.

## Sign off recommendation

Recommend sign off only if every case marked critical or must is PASS. Non critical cases that are FAIL or NOT OBSERVED don't block sign off, but list them as known issues.

Otherwise recommend "Do not sign off yet" and list each blocking case with its status and the action needed (fix and retest, or supply evidence).

## Output template

```markdown
# UAT evidence report: <project or release name>

Test plan: <file>  
Evidence folder: <path>  
Report date: <date>

## Summary

| Status | Count |
|---|---|
| PASS | n |
| FAIL | n |
| NOT OBSERVED | n |
| Total | n |

Critical or must cases: n total, n PASS.

## Results

| ID | Case | Priority | Expected | Status | Evidence | Notes |
|---|---|---|---|---|---|---|
| UAT-01 | <short name> | Critical | <expected result> | PASS | `file.log` line 12 | <what in the file proves it> |
| UAT-02 | ... | ... | ... | FAIL | `file.json` field `x` | Expected A, evidence shows B |
| UAT-03 | ... | ... | ... | NOT OBSERVED | none | <why, and what evidence is needed> |

## Sign off recommendation

**<Recommend sign off | Do not sign off yet>**

Blocking:
- <ID>: <status>. <what has to happen>.

Known issues (not blocking):
- <ID>: <status>. <note>.

## Evidence needed to close gaps

- <ID>: <specific file or screenshot that would settle it>
```

Keep notes short and factual. Quote values from the evidence instead of paraphrasing them.
