---
name: real-estate-setup
description: Sets up Zapier for a real estate agent, team or brokerage by connecting Follow Up Boss, Lofty or kvCORE plus one lead source, then showing one useful result. Use when the user says "I'm a realtor", "what can you do for my real estate business", "what can you do with Follow Up Boss", "set up Zapier for my team", "get started", "how do I use this" or "what can this plugin do", or when Zapier or their apps aren't connected yet.
---

# Real estate setup

0. **Make sure Zapier is connected.** Right after install, Zapier's tools are missing until the user connects Zapier. If the Zapier server lists only `authenticate` and `complete_authentication` (Claude Code), say in one line that Zapier isn't signed in yet, call `authenticate` and share the sign-in link it returns. If there are no Zapier tools at all, send one short message: in Claude chat or Cowork, open the plugins page, choose Zapier for Real Estate and connect Zapier under **Connectors**; in Claude Code, run `/mcp`, pick the Zapier server and choose **Authenticate**. Signing in takes about a minute. Ask them to reply "done", then check for Zapier tools again before going on. Never ask for or paste a token or API key.
1. **Check what's there.** Call `list_zapier_connections`. If the CRM and a lead source are already connected, skip to step 5.
2. **Ask three questions, together:** Which CRM do you work in? Where do new leads come from (Zillow, kvCORE, Lofty, Facebook Lead Ads, your website)? How do you text clients?
3. **Use the tools that are already there.** This plugin's Zapier server has a tool for each common action in Follow Up Boss, kvCORE, Lofty, Dotloop and 15 more real estate apps, named after the app (for example `follow_up_boss_find_a_contact` and `kvcore_get_latest_new_lead`). Call those directly; they need no enabling. For anything else, such as texting or social posts, find the app with `discover_zapier_actions` and enable the action with `enable_zapier_action`.
4. **Connect missing apps.** If a tool or `enable_zapier_action` returns a link to connect an app, share it (or the link from `get_configuration_url`) and wait for the user to finish signing in.
5. **Show one result from their own data.** Pull the newest leads from their lead source, such as `kvcore_get_latest_new_lead` or `lofty_get_latest_new_lead`, and look each one up in the CRM. Lead with what needs attention, such as a new lead nobody has contacted yet.
6. **Do one useful thing.** Offer one write the user approves, such as a call task for that lead with `follow_up_boss_create_task` or a note on their record with `follow_up_boss_create_note`. Show the fields and wait for a yes before running it.
7. **Offer to keep it running:**
   - Text every new lead within minutes (`speed-to-lead`)
   - A morning list of who to call first (`new-lead-roundup`)
   - Post the next listing everywhere (`listing-promo`)
   - Start the checklist when a deal goes under contract (`under-contract`)

For anything outside real estate, load Zapier's general setup with `get_zapier_skill` ("zapier:quickstart").

Don't say an app works with Zapier until `discover_zapier_actions` finds it.
