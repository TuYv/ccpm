---
name: new-lead-intake
description: Captures new home service leads from Yelp, Angi, Thumbtack, CallRail and Facebook Lead Ads through Zapier, adds them to Jobber, Housecall Pro or ServiceTitan, and texts them back fast, once or every time a lead comes in. Use when the user says "whenever a new Yelp lead comes in", "who called today that we haven't booked", "add this lead to Jobber", "respond to Angi leads faster" or "we keep missing new leads".
---

# New lead intake

If Zapier's tools are missing, or the only ones listed are `authenticate` and `complete_authentication`, Zapier isn't connected yet. Follow step 0 of `home-services-setup` first, then come back to this request.

## Today's leads, once

1. Pull new leads from each connected source with `execute_zapier_read_action`: Yelp, Angi, Thumbtack, Facebook Lead Ads and CallRail calls. Default to today, unless the user says otherwise.
2. Check each lead against the field service app so nobody is entered twice. Mark anyone already booked.
3. Show a short list: name, source, what they need, when they reached out, booked or not.
4. Offer to create requests for the unbooked leads and text each one back. Show the texts before sending anything with `execute_zapier_write_action`.

## Every new lead, automatically

1. Restate the plan: "When a lead arrives from [source], create a request in [app], text them [template] within [minutes], and notify [person]." Confirm it.
2. Find the trigger with `search_triggers` and check each step with `inspect_zapier_actions`.
3. Build it with `create_workflow` and test it with `run_workflow_draft` on a sample lead.
4. Show the test. Mention that texts will go out without review, and ask about after-hours handling.
5. Publish it with `publish_workflow_draft` and turn it on with `enable_workflow` once the user approves.

Only text people who reached out asking to be contacted. If the user's texting app needs an opt-out line, include it.
