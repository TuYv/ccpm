---
name: call-logging
description: Pulls call notes and transcripts from Plaud, Fathom, Fireflies.ai, Aircall and Dialpad through Zapier and logs summaries as CRM notes or tasks. Use when the user says "log my calls to Salesforce", "Fathom notes to HubSpot", "summarize yesterday's calls" or "attach the meeting recap to the deal".
---

# Call logging

If Zapier's tools are missing, or the only ones listed are `authenticate` and `complete_authentication`, Zapier isn't connected yet. Follow step 0 of `sales-setup` first, then come back to this request.

1. Fetch recordings/transcripts for the date range.
2. Match to CRM contact by phone or email; list unmatched.
3. Draft note from transcript (outcome, next steps, objections), user can edit before post.
4. After approval, log each call or create the note with `execute_zapier_write_action`.

Summarize; don't paste full transcripts into CRM unless asked. Redact PCI/PHI if user flags sensitive calls.