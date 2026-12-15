---
name: support-setup
description: Sets up Zapier for a support team by connecting the help desk (Zendesk, Freshdesk, Help Scout, Intercom or Front) and Slack, then showing the open queue and one ticket worth answering. Use when the user says "connect Zendesk", "set up our support stack", "get started", "how do I use this" or "what can this plugin do", or when Zapier or their apps aren't connected yet.
---

# Support setup

0. **Make sure Zapier is connected.** Right after install, Zapier's tools are missing until the user connects Zapier. If the Zapier server lists only `authenticate` and `complete_authentication` (Claude Code), say in one line that Zapier isn't signed in yet, call `authenticate` and share the sign-in link it returns. If there are no Zapier tools at all, send one short message: in Claude chat or Cowork, open the plugins page, choose Zapier for Customer Support and connect Zapier under **Connectors**; in Claude Code, run `/mcp`, pick the Zapier server and choose **Authenticate**. Signing in takes about a minute. Ask them to reply "done", then check for Zapier tools again before going on. Never ask for or paste a token or API key.
1. **Check what's there.** Call `list_zapier_connections`. If the help desk and the team's chat or email are already connected, skip to step 5.
2. **Ask three questions, together:** Which help desk do you work in? Where does the team talk (Slack, Microsoft Teams or email)? Where does engineering track bugs (GitHub, GitLab, Shortcut, Jira or Linear)?
3. **Use the tools that are already there.** This plugin's Zapier server has a tool for each common action in Zendesk, Freshdesk, Help Scout, Intercom, Front and 13 more support apps, named after the app (for example `zendesk_find_tickets` and `help_scout_send_reply`). Call those directly; they need no enabling. For anything else, such as Slack, find the app with `discover_zapier_actions` and enable the action with `enable_zapier_action`.
4. **Connect missing apps.** If a tool or `enable_zapier_action` returns a link to connect an app, share it (or the link from `get_configuration_url`) and wait for the user to finish signing in.
5. **Show one result from their own data.** Pull the open queue or the newest tickets with the help desk's tool, such as `zendesk_find_tickets` or `freshdesk_get_latest_new_ticket`. Lead with what needs attention: how many are open, the oldest one waiting on the team, and anything that looks urgent. Show only the customer details the agent needs.
6. **Do one useful thing.** Offer to draft a reply to that oldest ticket (see `ticket-lookup-reply`). Show the draft and wait for a yes before posting it.
7. **Offer to keep it running:**
   - Tell the team about urgent tickets as they arrive (`urgent-ticket-alerts`)
   - Send a digest of the open queue each weekday (`daily-ticket-digest`)
   - Escalate bugs to engineering with the details attached (`escalate-to-engineering`)

For anything outside support work, load Zapier's general setup with `get_zapier_skill` ("zapier:quickstart").

Don't say an app works with Zapier until `discover_zapier_actions` finds it.
