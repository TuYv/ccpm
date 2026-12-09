---
name: estimate-follow-up
description: Chases quotes and estimates that customers haven't approved in Jobber, Housecall Pro, ServiceTitan, JobNimbus, DripJobs or Roofr through Zapier, drafting follow-up texts or emails once or a few days after each estimate goes out. Use when the user says "which estimates haven't been approved", "follow up on open quotes", "chase unsigned proposals" or "if they haven't approved the quote in three days, follow up".
---

# Estimate follow-up

If Zapier's tools are missing, or the only ones listed are `authenticate` and `complete_authentication`, Zapier isn't connected yet. Follow step 0 of `home-services-setup` first, then come back to this request.

## Open estimates, once

1. Pull quotes or estimates sent in the window the user gives (default: the last 14 days) with `execute_zapier_read_action`. Keep the ones not yet approved, signed or declined.
2. Sort by value, then by age. Show: customer, job, amount, sent date, days waiting, and any notes.
3. Draft one short follow-up per customer. Use their first name and the job, answer the likely question ("Happy to walk through options"), and include the approval link if the app provides one.
4. Show the drafts. Send them with `execute_zapier_write_action` (text through Quo, Twilio or RingCentral, or email) only after approval, then add a note on each job.

## Every estimate, automatically

1. Confirm the plan: "[N] days after a quote is sent, if it's still not approved, send [message] and create a call task."
2. Find the trigger with `search_triggers` (quote sent, or a daily schedule that checks open quotes) and check the steps with `inspect_zapier_actions`.
3. Build it with `create_workflow`, test it with `run_workflow_draft`, and publish and enable it only after approval.

Don't offer discounts or change prices unless the user says to.
