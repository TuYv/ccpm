---
name: under-contract
description: Starts the transaction through Zapier when a real estate deal goes under contract by opening the Dotloop loop, moving the client's stage in Follow Up Boss and creating tasks for inspection, appraisal, financing and closing. Use when the user says "went under contract", "set up my closing checklist", "remind me about the inspection deadline", "open a loop for", "track this transaction", or "whenever a deal goes under contract".
---

# Under contract

If Zapier's tools are missing, or the only ones listed are `authenticate` and `complete_authentication`, Zapier isn't connected yet. Follow step 0 of `real-estate-setup` first, then come back to this request.

1. **Get the dates.** Ask for the property address, the client, the contract date, the inspection deadline, the appraisal and financing contingencies and the closing date, or read them from a contract the user shares.
2. **Build the checklist.** Start from these steps and adjust to what the user says:
   - Earnest money due
   - Inspection scheduled and inspection deadline
   - Appraisal ordered
   - Financing contingency
   - Final walkthrough
   - Closing day
   - Review request and home-anniversary reminder after closing
3. **Ask where tasks live:** Follow Up Boss tasks, Google Calendar, or a task app.
4. **Show every change together** and wait for a yes: the new Dotloop loop (if there isn't one yet), the client's new stage, and each task with its due date.
5. **Make the changes:**
   - Open the loop with `dotloop_create_loop`. For Paperless Pipeline or another transaction app, enable its action with `enable_zapier_action`.
   - Find the client with `follow_up_boss_find_a_contact` and move them to under contract with `follow_up_boss_change_stage_of_a_contact`.
   - Create the tasks with `follow_up_boss_create_task`, or with `execute_zapier_write_action` for a calendar or task app you enabled.
6. **Confirm** what was created, with links where the apps return them.

## Every deal, automatically

Check `list_workflows` for one that already does this. Find the status-change event with `search_triggers` (for example, a Paperless Pipeline transaction changing status). Build it with `create_workflow`, test it with `run_workflow_draft` on a sample deal, and publish it with `publish_workflow_draft` only after the user approves.

Deadlines come from the contract. If a date is missing, ask instead of estimating it.
