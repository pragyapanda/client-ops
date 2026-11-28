# Example: UAT evidence report

A worked example for the `uat-evidence-report` skill, using an invented expense approval app (Pennywhistle Expenses) for an invented client (Puddleduck Trading Co.).

- `test-plan.md` is the UAT plan: 8 cases, 5 of them critical.
- `evidence/` holds what the testers handed over: logs, API responses and tester notes.
- `expected-report.md` is the report the skill should produce from those two inputs.

The evidence here is text only because a public repo can't ship real screenshots of a real app. In real use the skill also reads screenshots (`.png`, `.jpg`) and looks at them before it marks anything PASS.

To try it, point Claude at this folder and ask for a UAT evidence report on `test-plan.md` using `evidence/`.
