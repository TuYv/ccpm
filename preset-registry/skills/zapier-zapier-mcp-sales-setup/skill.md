---
name: sales-setup
description: Sets up Zapier for a sales rep or team on Follow Up Boss, Salesforce, HubSpot, Pipedrive or Close by connecting the CRM, phone and calendar, then showing today's leads or bookings. Use when the user says "set up my CRM", "I'm in sales", "what can you do with Follow Up Boss", "get started", "how do I use this" or "what can this plugin do", or when Zapier or their apps aren't connected yet.
---

# Sales setup

0. **Make sure Zapier is connected.** Right after install, Zapier's tools are missing until the user connects Zapier. If the Zapier server lists only `authenticate` and `complete_authentication` (Claude Code), say in one line that Zapier isn't signed in yet, call `authenticate` and share the sign-in link it returns. If there are no Zapier tools at all, send one short message: in Claude chat or Cowork, open the plugins page, choose Zapier for Sales and connect Zapier under **Connectors**; in Claude Code, run `/mcp`, pick the Zapier server and choose **Authenticate**. Signing in takes about a minute. Ask them to reply "done", then check for Zapier tools again before going on. Never ask for or paste a token or API key.
1. **Check what's there.** Call `list_zapier_connections`. If the CRM and a calendar or phone app are already connected, skip to step 5.
2. **Ask three questions, together:** Which CRM do you work in? How do new leads arrive (web forms, Calendly, ads, a lead vendor, referrals)? What do you call and text from (Aircall, RingCentral, Quo, Twilio or the CRM itself)?
3. **Enable the smallest useful set** with `discover_zapier_actions` and `enable_zapier_action`: find contact or lead, find deal, create note, create task, plus the new-booking event if they use Calendly.
4. **Connect missing apps.** If an app isn't connected, give the sign-in link that `enable_zapier_action` returns (or the link from `get_configuration_url`) and wait for the user to finish signing in.
5. **Show one result from their own data.** Pull today's bookings, the newest leads or overdue tasks with `execute_zapier_read_action`. Lead with what needs attention, such as a new lead nobody has contacted or a meeting later today.
6. **Do one useful thing.** Offer one write the user approves, such as a follow-up task for that lead or a prep note on today's meeting. Show the fields and wait for a yes before running it with `execute_zapier_write_action`.
7. **Offer to keep it running:**
   - Text or email every new lead within minutes (`new-lead-follow-up`)
   - Add booked meetings to the CRM with a prep task (`meeting-booked`)
   - Log call notes and next steps to the CRM (`call-logging`)
   - Track proposals until they're signed (`proposal-tracking`)

For anything outside sales work, load Zapier's general setup with `get_zapier_skill` ("zapier:quickstart").

Don't say an app works with Zapier until `discover_zapier_actions` finds it.
