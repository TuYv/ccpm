---
name: new-lead-roundup
description: Rounds up new real estate leads from kvCORE, Lofty, Brivity, BoomTown, CINC, Real Geeks, Luxury Presence and Zillow through Zapier, checks each one in Follow Up Boss and ranks who to call first. Use when the user asks "who are my new leads", "pull my new kvCORE leads", "who should I call first", "which leads haven't heard from me", "help me stay on top of my leads", or wants a daily lead list.
---

# New lead roundup

If Zapier's tools are missing, or the only ones listed are `authenticate` and `complete_authentication`, Zapier isn't connected yet. Follow step 0 of `real-estate-setup` first, then come back to this request.

1. **Find the sources.** Call `list_zapier_connections` and note the connected lead sources and CRM. Ask only if nothing obvious is connected.
2. **Pick the window.** Default to the last 24 hours, unless the user says otherwise.
3. **Pull the leads**, one source at a time, with the source's own tool: `kvcore_get_latest_new_lead`, `lofty_get_latest_new_lead`, `brivity_get_latest_new_lead`, `boomtown_get_latest_new_lead`, `cinc_get_latest_new_lead`, `real_geeks_get_latest_new_lead` or `luxury_presence_get_latest_new_lead_or_lead_activi`. These return the newest leads and can't search for one person. For Zillow Tech Connect or another source, enable its new-lead event with `enable_zapier_action` and read it with `execute_zapier_read_action`.
4. **Look each lead up in the CRM** with `follow_up_boss_find_a_contact` (or the CRM's own find tool), so the list shows who already has a record, their stage and the last contact.
5. **Rank them.** Put people who asked for a showing, said they're pre-approved, or came in within the hour first, then the newest, then anyone the CRM shows nobody has contacted.
6. **Show a short table:** name, source, when they came in, what they want, last contact, suggested next step. Keep it to the top 10 unless asked for more.
7. **Offer two next steps:**
   - Text the top three now, using the `speed-to-lead` skill.
   - Send this roundup every morning. Check `list_workflows` for one that already does this, then build it with `create_workflow` on a schedule trigger, test it with `run_workflow_draft`, and publish it with `publish_workflow_draft` only after the user approves.

Don't guess lead quality from a name or email. Rank only on what the records say.
