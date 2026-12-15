---
name: listing-promo
description: Promotes a real estate listing through Zapier by posting it to Instagram, Facebook Pages and Google Business Profile, emailing past clients in Mailchimp, Flodesk or Constant Contact, and pulling photos from Aryeo or Google Drive. Use when the user says "post my new listing", "promote 412 Elm", "share this listing on social", "just listed post", "open house post", or "every time I add a listing, post it".
---

# Listing promo

If Zapier's tools are missing, or the only ones listed are `authenticate` and `complete_authentication`, Zapier isn't connected yet. Follow step 0 of `real-estate-setup` first, then come back to this request.

1. **Get the facts.** Address, price, beds and baths, two or three highlights, open house time if any, and where the photos are (an Aryeo order, a Google Drive folder, or links). `aryeo_get_latest_order_created` returns the newest Aryeo orders. Ask only for what's missing.
2. **Draft one post per channel:**
   - Instagram: a caption of up to about 150 words plus a few local hashtags.
   - Facebook Page: a slightly longer post with the open house details.
   - Google Business Profile: an update under 1,500 characters with a call to action.
   - Email (if asked): subject line plus a short body for past clients.
3. **Show all drafts together** and let the user edit them.
4. **Post** each one with `execute_zapier_write_action` after approval, then list the links. Enable each channel's action first with `enable_zapier_action`.

## Every new listing, automatically

Check `list_workflows` for one that already does this. Find the event that marks a new listing with `search_triggers`: a new listing in the CRM, a new Aryeo order, or a new row in a listings sheet. Build it with `create_workflow`, test it with `run_workflow_draft`, and publish it with `publish_workflow_draft` only after the user approves. Suggest a review step if they want to see posts before they go live.

Don't state facts about the property that the user didn't give you.
