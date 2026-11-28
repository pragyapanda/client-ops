# UAT evidence report: Pennywhistle Expenses, release 2.4

Test plan: `test-plan.md`  
Evidence folder: `evidence/`  
Report date: 2026-11-14

## Summary

| Status | Count |
|---|---|
| PASS | 5 |
| FAIL | 1 |
| NOT OBSERVED | 2 |
| Total | 8 |

Critical or must cases: 6 total, 4 PASS.

## Results

| ID | Case | Priority | Expected | Status | Evidence | Notes |
|---|---|---|---|---|---|---|
| UAT-01 | Submit expense with receipt | Critical | Status `SUBMITTED`, receipt attached, assigned to line manager | PASS | `uat-01-submit-expense.log` lines 3 to 5 | Line 3: `file=receipt-taxi.pdf ... status=stored`. Line 4: `DRAFT -> SUBMITTED`. Line 5: `rule=line_manager assignee=otto.fernsby` for `amount=84.50`. All three parts shown. |
| UAT-02 | Line manager approves small expense | Must | 200, status `APPROVED`, `approved_by` is line manager | PASS | `uat-02-approve-response.json` | `status_code: 200`, `"status": "APPROVED"`, `"approved_by": "otto.fernsby"`, and the request was made with `role: line_manager`. |
| UAT-03 | Large expense routes to finance director | Critical | EUR 6,200 expense assigned to finance director | FAIL | `uat-03-routing.log` lines 4 and 5 | Expected assignee: finance director. Actual: `amount=6200.00 rule=line_manager assignee=otto.fernsby`. Line 5 gives a likely cause: `threshold_eur not set for tenant=puddleduck, using default rule`. The tester note says the dev team fixed routing on the 13th, but this log is from the 14th and still shows the wrong route. |
| UAT-04 | Reject with comment and notify employee | Critical | Status `REJECTED`, comment saved, email to employee includes comment | PASS | `uat-04-reject-notification.log` lines 2, 3 and 5 | Line 2: `SUBMITTED -> REJECTED`. Line 3: comment `C-311` saved with text "Missing itemised receipt". Line 5: email `M-88412` sent to the employee with `body_includes_comment=true comment_id=C-311`. |
| UAT-05 | Monthly report export | Should | CSV with one row per approved expense, total matches dashboard | NOT OBSERVED | none | Tester note says only "checked, works". No CSV and no dashboard capture in the folder. |
| UAT-06 | Duplicate receipt warning | Critical | Duplicate warning shown, submission blocked until confirmed | NOT OBSERVED | `mileage-calc.json` (cited, but for a different case) | The cited file is the UAT-07 mileage claim (`EXP-1049`, `category: mileage`, 142 km). It has no receipt, no duplicate attempt, and `"warnings": []`. Nothing here shows a duplicate check. |
| UAT-07 | Mileage claim calculation | Should | 142 km x EUR 0.30 = EUR 42.60 | PASS | `mileage-calc.json` | `distance_km: 142`, `rate_per_km: 0.30`, `amount: 42.60`, `currency: EUR`. |
| UAT-08 | Audit trail | Critical | Every status change listed with user and timestamp | PASS | `uat-08-audit-trail.log` | All three status changes for `EXP-1042` (created as `DRAFT`, `DRAFT -> SUBMITTED`, `SUBMITTED -> APPROVED`) have a timestamp and a named user. The approval entry at `09:40:17Z` matches `approved_at` in the UAT-02 response. |

## Sign off recommendation

**Do not sign off yet.**

Blocking:

- UAT-03: FAIL. Expenses over EUR 5,000 still go to the line manager. Fix the routing threshold for the Puddleduck tenant, then retest with a new expense over EUR 5,000 and capture the routing log or a screenshot of the finance director's approval queue.
- UAT-06: NOT OBSERVED. The cited evidence belongs to UAT-07. Rerun the duplicate receipt test and supply evidence of the warning.

Known issues (not blocking):

- UAT-05: NOT OBSERVED. Should priority, so it doesn't block sign off, but it's still unverified.

## Evidence needed to close gaps

- UAT-03: routing log or screenshot from a fresh run (after the fix) showing a EUR 6,200 expense assigned to the finance director.
- UAT-05: the exported October CSV, plus a screenshot of the dashboard total for October so the two can be compared.
- UAT-06: screenshot of the duplicate warning when resubmitting `receipt-taxi.pdf` for EUR 84.50, plus the log or API response showing the submission was held until the employee confirmed.
