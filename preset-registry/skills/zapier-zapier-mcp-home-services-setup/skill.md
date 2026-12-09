---
name: home-services-setup
description: Sets up Zapier for a plumbing, HVAC, roofing, electrical, cleaning or landscaping business by connecting Jobber, Housecall Pro, ServiceTitan or JobNimbus plus one lead source, then showing one useful result. Use when the user says "I run a plumbing company", "I'm a contractor", "what can you do with Jobber", "set up Zapier for my business", "take admin off my plate", "get started", "how do I use this" or "what can this plugin do", or when Zapier or their apps aren't connected yet.
---

# Home services setup

0. **Make sure Zapier is connected.** Right after install, Zapier's tools are missing until the user connects Zapier. If the Zapier server lists only `authenticate` and `complete_authentication` (Claude Code), say in one line that Zapier isn't signed in yet, call `authenticate` and share the sign-in link it returns. If there are no Zapier tools at all, send one short message: in Claude chat or Cowork, open the plugins page, choose Zapier for Home Services and connect Zapier under **Connectors**; in Claude Code, run `/mcp`, pick the Zapier server and choose **Authenticate**. Signing in takes about a minute. Ask them to reply "done", then check for Zapier tools again before going on. Never ask for or paste a token or API key.
1. **Check what's there.** Call `list_zapier_connections`. If the field service app and a lead source are already connected, skip to step 5.
2. **Ask three questions, together:** Which field service app do you run jobs in? Where do new leads come from (Yelp, Angi, Thumbtack, Google, calls, your website)? How do you text customers?
3. **Enable the smallest useful set** with `discover_zapier_actions` and `enable_zapier_action`: find client, find job, find quote, add note, plus the lead source's new-lead event.
4. **Connect missing apps.** If an app isn't connected, give the sign-in link that `enable_zapier_action` returns (or the link from `get_configuration_url`) and wait for the user to finish signing in.
5. **Show one result from their own data.** Pull tomorrow's schedule or the open estimates with `execute_zapier_read_action`. Lead with what needs attention, such as the oldest estimate still waiting for approval.
6. **Do one useful thing.** Offer one write the user approves, such as a follow-up text for that estimate or a reminder for tomorrow's first visit. Show the message and the recipient, and wait for a yes before sending it with `execute_zapier_write_action`.
7. **Offer to keep it running:**
   - Answer every new lead within minutes (`new-lead-intake`)
   - Follow up on open estimates (`estimate-follow-up`)
   - Text tomorrow's customers a reminder (`appointment-reminders`)

For anything outside running the business, load Zapier's general setup with `get_zapier_skill` ("zapier:quickstart").

Don't say an app works with Zapier until `discover_zapier_actions` finds it.
