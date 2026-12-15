---
name: urgent-ticket-alerts
description: Spots urgent and VIP tickets in Zendesk, Freshdesk, Help Scout or Intercom through Zapier and tells the right person in Slack or email, once for today's queue or for every new ticket that mentions an outage, refund or legal issue. Use when the user says "tell me about urgent tickets", "alert the team when a VIP writes in", "page someone for outages", "which tickets are on fire" or "flag angry customers".
---

# Urgent ticket alerts

If Zapier's tools are missing, or the only ones listed are `authenticate` and `complete_authentication`, Zapier isn't connected yet. Follow step 0 of `support-setup` first, then come back to this request.

## Today's queue, once

1. **Agree on what counts as urgent.** Default: mentions of an outage, "down", a refund, a chargeback or a legal threat, plus anyone the user names as a VIP. Ask only if they have their own rules.
2. **Scan the open tickets** with the help desk's tool, such as `zendesk_find_tickets`, `freshdesk_get_latest_new_ticket` or `help_scout_find_conversation`, and list the matches: customer, subject, why it's urgent and how long it has waited.
3. **Offer to tell the right person.** Draft the Slack or email message, enable the send action with `enable_zapier_action`, and send it only after the user approves.

## Every new ticket, automatically

1. Restate the plan: "When a new ticket in [help desk] mentions [urgent words], send [person or channel] a message with the customer, the subject and a link." Confirm it.
2. Check `list_workflows` for one that already does this, then find the help desk's new-ticket event with `search_triggers`.
3. Build it with `create_workflow`, with a filter for the urgent words, and test it with `run_workflow_draft` on a sample ticket.
4. Publish it with `publish_workflow_draft` and turn it on with `enable_workflow` once the user approves. Page an on-call engineer (for example through PagerDuty) only under severity rules the user gives you.

Keep alerts to what the reader needs: the customer, the subject, why it's urgent and the link. Don't paste the whole ticket into a channel.
