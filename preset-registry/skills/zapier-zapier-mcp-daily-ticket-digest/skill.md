---
name: daily-ticket-digest
description: Sends a digest of the open queue from Zendesk, Freshdesk, Help Scout or Front through Zapier each weekday by Slack or email, with new tickets since yesterday, tickets waiting on the team and the oldest ones. Use when the user says "ticket digest", "morning queue summary", "how's the queue", "what's still open" or "every weekday, send me the open tickets".
---

# Daily ticket digest

If Zapier's tools are missing, or the only ones listed are `authenticate` and `complete_authentication`, Zapier isn't connected yet. Follow step 0 of `support-setup` first, then come back to this request.

1. **Pick the help desk, the time and where it goes.** Defaults: weekdays at 8 AM, by email. Offer Slack if the team works there.
2. **Build it once now** so the user sees the format. Pull the open tickets with the help desk's tool, such as `zendesk_find_tickets` or `freshdesk_get_latest_new_ticket`, then show how many are open, how many are new since yesterday, which are waiting on the team, and the five oldest with their age and a link.
3. **Make it run each weekday.** Check `list_workflows` for a digest that already exists. Then build it with `create_workflow` on a schedule trigger, test it with `run_workflow_draft`, and publish it with `publish_workflow_draft` and turn it on with `enable_workflow` once the user approves.

Count only what the help desk reports. If it can't say which tickets are waiting on the team, leave that line out instead of guessing.
