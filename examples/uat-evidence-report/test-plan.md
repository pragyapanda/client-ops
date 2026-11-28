# UAT test plan: Pennywhistle Expenses, release 2.4

Client: Puddleduck Trading Co.  
Environment: UAT (`uat.pennywhistle.example`)  
Testers: Wren Applebottom (employee role), Otto Fernsby (line manager role)

Approval rules for this release: expenses up to EUR 5,000 go to the employee's line manager. Expenses over EUR 5,000 go to the finance director.

| ID | Case | Priority | Steps | Expected result |
|---|---|---|---|---|
| UAT-01 | Submit expense with receipt | Critical | As employee, create a EUR 84.50 taxi expense, attach `receipt-taxi.pdf`, submit. | Expense saved with status `SUBMITTED`, receipt attached, assigned to the line manager. |
| UAT-02 | Line manager approves small expense | Must | As line manager, approve the UAT-01 expense. | API returns 200, status changes to `APPROVED`, `approved_by` is the line manager. |
| UAT-03 | Large expense routes to finance director | Critical | As employee, submit a EUR 6,200 conference expense. | Expense is assigned to the finance director, not the line manager. |
| UAT-04 | Reject with comment and notify employee | Critical | As line manager, reject an expense with the comment "Missing itemised receipt". | Status changes to `REJECTED`, comment is saved, employee gets an email that includes the comment. |
| UAT-05 | Monthly report export | Should | As finance user, export the October report as CSV. | CSV downloads with one row per approved expense and a total that matches the dashboard. |
| UAT-06 | Duplicate receipt warning | Critical | As employee, submit a second expense with the same receipt file and amount as UAT-01. | App shows a duplicate warning and blocks submission until the employee confirms. |
| UAT-07 | Mileage claim calculation | Should | As employee, submit a 142 km mileage claim. | Amount is 142 x EUR 0.30 = EUR 42.60. |
| UAT-08 | Audit trail | Critical | Open the audit trail for the UAT-02 expense. | Every status change is listed with the user and a timestamp. |
