---
name: escalate-to-engineering
description: Turns a support ticket into a GitHub or GitLab issue or a Shortcut story through Zapier, with what the customer saw and the steps to reproduce, then notes the link on the ticket in Zendesk, Freshdesk or Help Scout. Use when the user says "escalate to engineering", "file a bug from this ticket", "open a GitHub issue for this", "send this to the dev team" or "is the bug fixed yet".
---

# Escalate to engineering

If Zapier's tools are missing, or the only ones listed are `authenticate` and `complete_authentication`, Zapier isn't connected yet. Follow step 0 of `support-setup` first, then come back to this request.

1. **Read the ticket** (see `ticket-lookup-reply`) and pull out what the customer saw, when it started, the steps to reproduce, how many customers it affects, and the customer's plan or tier.
2. **Pick the tracker.** Ask where engineering tracks work if it isn't clear. GitHub, GitLab and Shortcut have their own tools here: `github_create_issue`, `gitlab_create_issue` and `shortcut_create_story`. If Jira or Linear has its own connector in this chat, use it; otherwise enable the Zapier action with `enable_zapier_action`.
3. **Draft the issue:** a title that names the problem, the steps to reproduce, expected and actual results, and a link to the ticket. Keep the customer's name and email out of the issue unless the user confirms the project is private.
4. **Create it after approval,** then add an internal note with the link to the ticket: `zendesk_add_comment_to_ticket` (private), `freshdesk_add_notes_to_a_ticket` or `help_scout_add_note`.

## Is the bug fixed yet

Open the issue from the link on the ticket, or ask for it. Enable the tracker's find action with `enable_zapier_action` and report its status, assignee and last update.

## Every bug ticket, automatically

If the team tags bug tickets, offer to escalate them as they arrive. Check `list_workflows` for one that already does this, find the help desk's new or tagged ticket event with `search_triggers`, build it with `create_workflow`, test it with `run_workflow_draft`, and publish it with `publish_workflow_draft` only after the user approves.
