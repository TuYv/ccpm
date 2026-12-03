---
name: home-services-setup
description: Sets up Zapier for a plumbing, HVAC, roofing, electrical, cleaning or landscaping business by connecting Jobber, Housecall Pro, ServiceTitan or JobNimbus plus one lead source, then showing one useful result. Use when the user says "I run a plumbing company", "I'm a contractor", "what can you do with Jobber", "set up Zapier for my business", "take admin off my plate" or has nothing connected yet.
---

# Home services setup

1. **Check what's there.** Call `list_zapier_connections`. If the field service app and a lead source are already connected, skip to step 5.
2. **Ask three questions, together:** Which field service app do you run jobs in? Where do new leads come from (Yelp, Angi, Thumbtack, Google, calls, your website)? How do you text customers?
3. **Enable the smallest useful set** with `discover_zapier_actions` and `enable_zapier_action`: find client, find job, find quote, add note, plus the lead source's new-lead event.
4. **Connect missing apps.** If an app isn't connected, give the link from `get_configuration_url` and wait for the user to finish signing in.
5. **Show one result.** Pull tomorrow's schedule or the open estimates with `execute_zapier_read_action`, so the user sees their own data.
6. **Offer three next steps:**
   - Answer every new lead within minutes (`new-lead-intake`)
   - Follow up on open estimates (`estimate-follow-up`)
   - Text tomorrow's customers a reminder (`appointment-reminders`)

For anything outside running the business, load Zapier's general setup with `get_zapier_skill` ("zapier:quickstart").

Don't say an app works with Zapier until `discover_zapier_actions` finds it.
