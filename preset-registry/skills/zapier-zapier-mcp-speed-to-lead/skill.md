---
name: speed-to-lead
description: Replies to new real estate leads from Follow Up Boss, kvCORE, Lofty, Zillow, Facebook Lead Ads or a website form within minutes by text or email through Zapier, once or for every new lead, then logs it in the CRM. Use when the user says "text the new lead", "introduce me to", "whenever a new lead comes in", "respond to leads faster", "I keep missing new leads", or "set up speed to lead".
---

# Speed to lead

If Zapier's tools are missing, or the only ones listed are `authenticate` and `complete_authentication`, Zapier isn't connected yet. Follow step 0 of `real-estate-setup` first, then come back to this request.

## Once, for one lead

1. Find the lead with `follow_up_boss_find_a_contact` (or the CRM's own find tool), or use the details the user gave.
2. Draft a short intro text: their first name, the agent's name, and one easy question ("Are you looking to buy, sell, or both?").
3. Show the draft and which number or app it will come from (Twilio, RingCentral or Quo). Enable that app's send action with `enable_zapier_action`, then send it with `execute_zapier_write_action` only after the user approves.
4. Log a note on the lead's record with `follow_up_boss_create_note` saying what was sent and when, and add a call task with `follow_up_boss_create_task` if the user wants one.

## Automatically, for every new lead

1. Restate the plan in one sentence: "When a new lead arrives in [source], text them [template] within [minutes] and create a call task for [agent]." Confirm it.
2. Check `list_workflows` for one that already does this. Find the trigger with `search_triggers` (the source's new lead or new person event) and check each step with `inspect_zapier_actions`.
3. Build it with `create_workflow`, then test it with `run_workflow_draft` on a sample lead.
4. Show the test result. Point out that texts will go out without review, and ask about quiet hours (for example, hold texts between 9 PM and 8 AM).
5. Publish it with `publish_workflow_draft` and turn it on with `enable_workflow` once the user approves. Say what will run and how to pause it.

Only text people who gave the agent their number to be contacted. If the user's texting app needs an opt-out line, include it.
