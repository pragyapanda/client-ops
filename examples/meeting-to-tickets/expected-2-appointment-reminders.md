# Tickets from Discovery call: Larkspur Family Clinics appointment reminders

Meeting date: 2026-11-12
Attendees: Tess Varga (Pebblestack Studio), Jonah Pell (Pebblestack Studio), Dr. Imogen Hale (medical director, Larkspur Family Clinics), Wes Abara (front desk lead, Larkspur Family Clinics)
Source: transcript-2-appointment-reminders.md

## Stories

### S1. Send an SMS reminder 24 hours before an appointment

As a patient, I want a text message 24 hours before my appointment, so that I don't miss it and the clinic doesn't lose the slot.

Priority: High (L12 Dr. Imogen Hale)
Source: L7 Dr. Imogen Hale; L12 Dr. Imogen Hale; L17 Dr. Imogen Hale
Labels: reminders

Acceptance criteria:
- Given a patient has an appointment at the Elm Street clinic, when it's 24 hours before the appointment, then the patient gets an SMS reminder. (L12 Dr. Imogen Hale; L30 Dr. Imogen Hale)
- Given a reminder is sent, when the patient reads it, then it shows the clinic, the date and time, and the doctor's name. (L17 Dr. Imogen Hale)
- Given a patient has an appointment at any clinic other than Elm Street, when it's 24 hours before the appointment, then no reminder is sent during the pilot. (L30 Dr. Imogen Hale)

Related open questions: Q1, Q3

### S2. Confirm or cancel an appointment by replying to the reminder

As a patient, I want to reply to the reminder to confirm or cancel, so that the clinic doesn't have to phone me.

Priority: unset
Source: L22 Wes Abara; L23 Dr. Imogen Hale; L25 Dr. Imogen Hale
Labels: reminders

Acceptance criteria:
- Given a patient got a reminder, when they reply C, then the appointment is marked as confirmed. (L22 Wes Abara)
- Given a patient got a reminder, when they reply X, then the appointment is marked as cancelled. (L22 Wes Abara)
- Given a patient cancels by replying X, when the cancellation is recorded, then the slot is bookable again right away. (L23 Dr. Imogen Hale; L25 Dr. Imogen Hale)

Related open questions: none

### S3. Show reminder replies on the front desk daily list

As front desk staff, I want to see who confirmed and who cancelled on the daily list.

Priority: unset
Source: L26 Wes Abara
Labels: reminders

Acceptance criteria:
- Given a patient replied C to their reminder, when front desk staff open the daily list, then that appointment shows as confirmed.
- Given a patient replied X to their reminder, when front desk staff open the daily list, then that appointment shows as cancelled.

Related open questions: none

### S4. Opt out of reminders by replying STOP

As a patient, I want to reply STOP to stop getting reminders.

Priority: High (L33 Dr. Imogen Hale)
Source: L33 Dr. Imogen Hale
Labels: reminders

Acceptance criteria:
- Given a patient replied STOP to a reminder, when any later appointment of theirs is 24 hours away, then no reminder is sent to them.

Related open questions: none

## Decisions

- D1. Reminders go by SMS only, not email. Confirmed by Dr. Imogen Hale at L14 and Wes Abara at L15.
- D2. No reschedule link in the text for this phase. Patients phone the clinic to reschedule. Confirmed by Dr. Imogen Hale at L28.
- D3. Pilot at the Elm Street clinic only, then add the other three clinics if it works. Confirmed by Dr. Imogen Hale at L30.

## Open questions

- Q1. What makes the reminder "friendly" and "personal"? Should it use the patient's first name, and who writes and approves the message wording? Raised at L18 Wes Abara, parked at L21 Dr. Imogen Hale. Owner: unassigned. Blocks: S1 (message wording).
- Q2. Should there be a second reminder two hours before the appointment? Raised at L31 Wes Abara, deferred at L32 Dr. Imogen Hale until the first reminder has been running. Owner: unassigned. Blocks: none.
- Q3. Should patients at Elm Street get reminders in Portuguese, and does the clinic store a language preference for each patient? Raised at L35 Wes Abara. Owner: Dr. Imogen Hale (checking with the records team, L36). Blocks: S1 (message language).
