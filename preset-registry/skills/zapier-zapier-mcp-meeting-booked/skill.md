---
name: meeting-booked
description: Acts on new Calendly, Chili Piper or SavvyCal bookings through Zapier by creating or updating the CRM deal, assigning an owner, alerting Slack and prepping the rep with account context. Use when the user says "meeting booked", "new Calendly event", "create a deal when they book" or "Slack alert for new demos".
---

# Meeting booked

If Zapier's tools are missing, or the only ones listed are `authenticate` and `complete_authentication`, Zapier isn't connected yet. Follow step 0 of `sales-setup` first, then come back to this request.

1. Pull new bookings with `execute_zapier_read_action` (invitee, time, questions).
2. Find or create contact/deal in CRM; show stage and owner before write.
3. Optional Slack ping with calendar link and form answers.
4. Automation: booking confirmed → contact → deal → task "prep call" → reminder 1h before.

Don't double-create deals, check for existing open opp by email first.