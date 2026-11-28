# Ledgerleaf weekly update
Lumenhollow Logistics · 16 Nov to 20 Nov 2026

## Done
- Staff can photograph or upload receipts (images and PDFs) straight from their phone, on iOS and Android (LL-101)
- Managers get an email when a claim is waiting for their approval, using the wording Odile approved on Wednesday (LL-104, client-call-notes.md)
- Finance can export approved claims to CSV in the format of your finance template (LL-110)
- Login no longer times out on slow mobile connections (LL-112)

## Next
- Fix a rounding issue in home currency totals: some GBP claims over £1,000 show one penny low. We're fixing it and rechecking EUR and USD totals, target Tue 24 Nov
- Start approval routing on Tue 24 Nov, once the approval rule below is confirmed (about four days of work)
- Prepare the pilot build for the finance team, ready for Tue 1 Dec
- From your side: test accounts for the finance team by Fri 27 Nov (Basil)

## Risks
- Pilot date depends on the approval rule. Impact: if the rule is confirmed after Mon 23 Nov, approval routing won't be ready for the 1 Dec pilot, and the pilot would run with single step approval only. What we're doing: everything else for the pilot is on track, and routing work is planned so it can start the day the answer arrives.
- Currency totals. Impact: until the fix lands, a small number of GBP totals can be one penny out. What we're doing: fix and retest across all three currencies by Tue 24 Nov, well before the pilot.

## Decisions needed
- Which claims need a second approver? Options: (A) every claim over €500, or (B) only travel claims over €500. Needed by Mon 23 Nov, so routing can be built and tested before the 1 Dec pilot.

---

## Notes for the sender (not part of the update)

These were deliberately left out. Handle them separately if needed.

- LL-107 (home currency totals) shows a resolved date of 18 Nov but was reopened on 19 Nov, so it's under Next, not Done.
- LL-098 (staging setup) closed on 12 Nov, outside this date range.
- slack-thread.md mentions the currency work running about 22 hours over estimate. Not included. Wren plans to raise it with the account lead first.
- slack-thread.md also discusses who closed LL-107 too early. Internal, not included.
- standup-notes.md mentions another client's release. Not included.
- Single sign on was parked for phase 2 on the call, so it isn't listed as a risk or decision.
