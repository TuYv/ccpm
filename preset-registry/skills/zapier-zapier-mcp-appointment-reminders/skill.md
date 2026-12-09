---
name: appointment-reminders
description: Texts customers a reminder before their visit, with the arrival window and technician, from the Jobber, Housecall Pro, ServiceTitan, ServiceM8 or Workiz schedule through Zapier, once or every evening for the next day. Use when the user says "text tomorrow's customers", "send appointment reminders", "remind customers about their visit", "cut down no-shows" or "every evening, send reminders for tomorrow's jobs".
---

# Appointment reminders

If Zapier's tools are missing, or the only ones listed are `authenticate` and `complete_authentication`, Zapier isn't connected yet. Follow step 0 of `home-services-setup` first, then come back to this request.

## Tomorrow's schedule, once

1. Pull tomorrow's jobs or visits with `execute_zapier_read_action`: customer, phone, address, arrival window, technician.
2. Draft one reminder template: "Hi [first name], this is [company]. [Tech] is scheduled to arrive between [window] tomorrow. Reply C to confirm or call [number] to reschedule."
3. Show the template and the list of recipients. Flag anyone with no mobile number.
4. Send with `execute_zapier_write_action` through the connected texting app only after approval, then report sent and skipped.

## Every day, automatically

1. Confirm the plan: send time (for example 6 PM), which jobs (tomorrow's, excluding cancelled ones), the template, and the sending number.
2. Set a schedule trigger with `create_workflow`, check the steps with `inspect_zapier_actions`, and test with `run_workflow_draft` against tomorrow's real schedule without sending.
3. Publish and enable only after approval. Say how to pause it for holidays.

Use the arrival window from the schedule. Don't promise exact times.
