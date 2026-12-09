---
name: google-reviews
description: Gets more Google reviews through Zapier by sending customers a review link when a job is marked complete in Jobber, Housecall Pro or ServiceTitan, and reads and replies to new Google Business Profile reviews. Use when the user says "ask this week's customers for a review", "reply to our new Google reviews", "when a job is marked complete, send a review link" or "we need more reviews".
---

# Google reviews

If Zapier's tools are missing, or the only ones listed are `authenticate` and `complete_authentication`, Zapier isn't connected yet. Follow step 0 of `home-services-setup` first, then come back to this request.

## Ask for reviews, once

1. Pull jobs completed in the window (default: the last 7 days) with `execute_zapier_read_action`. Leave out jobs with open complaints, callbacks or unpaid invoices, and tell the user who was left out and why.
2. Draft a short ask with the business's Google review link: thank them by first name, name the job, and ask for a quick review.
3. Show the message and the recipient list. Send with `execute_zapier_write_action` only after approval.

## Reply to reviews

1. Pull new Google Business Profile reviews with `execute_zapier_read_action`.
2. Draft a reply for each one. Thank 4 and 5 star reviewers by name and mention the work. For 1 to 3 stars, apologize, don't argue, and offer a direct phone number.
3. Show all drafts. Post each reply with `execute_zapier_write_action` after approval.

## Every finished job, automatically

Find the job-completed event with `search_triggers` (for example, a Housecall Pro job marked finished). Build it with `create_workflow`, add a short delay if the user wants one, test it with `run_workflow_draft`, and publish only after approval.

Don't offer incentives for reviews. Google doesn't allow them.
