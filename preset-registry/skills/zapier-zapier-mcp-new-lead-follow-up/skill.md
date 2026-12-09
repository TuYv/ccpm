---
name: new-lead-follow-up
description: Texts or emails new leads within minutes through Quo, Twilio, RingCentral or the CRM, and creates follow-up tasks in Follow Up Boss, HubSpot or Pipedrive through Zapier, once or for every new lead. Use when the user says "speed to lead", "text new leads", "when a new lead comes in, text them" or "who hasn't been contacted today".
---

# New lead follow-up

If Zapier's tools are missing, or the only ones listed are `authenticate` and `complete_authentication`, Zapier isn't connected yet. Follow step 0 of `sales-setup` first, then come back to this request.

## Today

1. Pull new leads (default: today) from CRM and lead sources (Jobber, kvCORE, forms if connected).
2. Flag contacted vs not. Draft first-touch SMS or email; show before send.
3. Create task for rep if human follow-up needed.

## Automation

1. Confirm message, delay (e.g. 2 min), business hours, opt-out line.
2. Trigger on new lead → SMS/email → CRM note. Test with `run_workflow_draft`.

TCPA/consent: only numbers collected with permission to contact.