# #ledgerleaf-internal, 19 Nov 2026 (pasted thread)

**Felix Ambergate** 10:42
Reopening LL-107. Claim total of £1,234.565 shows as £1,234.56, should be £1,234.57. Only hits GBP over 1000 so far.

**Juno Pasternak** 10:51
Yep, we round each line then sum instead of summing then rounding. Fix is small but I want to rerun the currency tests for EUR and USD too. Tuesday.

**Wren Halloway** 11:05
OK. Is the 1 Dec pilot still safe?

**Juno Pasternak** 11:09
Should be, as long as the approval rule answer comes back by Monday. If it comes later, routing won't be ready for the pilot.

**Felix Ambergate** 11:14
For the record, I flagged GBP in review and it got closed anyway. Not great.

**Wren Halloway** 11:20
Noted, let's sort that in retro. Also between us: currency work is now about 22 hours over the estimate. Please don't put the overrun or the who closed it stuff in the client update, I'll talk to our account lead first.

**Juno Pasternak** 11:22
Will do.
