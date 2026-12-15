---
name: ticket-lookup-reply
description: Finds tickets and conversations in Zendesk, Freshdesk, Help Scout, Intercom or Front through Zapier, reads the history, says where things stand and drafts a reply for agent approval. Use when the user gives a ticket number, or says "the customer is waiting", "summarize this ticket", "draft a reply", "find tickets from this customer" or "add an internal note".
---

# Ticket lookup and reply

If Zapier's tools are missing, or the only ones listed are `authenticate` and `complete_authentication`, Zapier isn't connected yet. Follow step 0 of `support-setup` first, then come back to this request.

1. **Find the ticket** by its number or the customer's email, with the help desk's own tool: `zendesk_find_tickets`, `freshdesk_find_ticket_by_id`, `help_scout_find_conversation`, `intercom_find_conversation`, `front_find_conversation`, `connectwise_manage_find_ticket` or `crisp_search_for_conversation`. If several tickets or customers match, list them (number, subject, status, last update) and ask which one.
2. **Read the history.** In Zendesk, `zendesk_find_ticket_comments` returns the whole thread and `zendesk_find_latest_comment` the newest reply. Summarize the problem, what has been tried, what the customer is waiting on, and their tone.
3. **Draft the reply.** Answer what the customer asked, in the team's voice. Use macro or policy text only if the user gives it to you, and say which parts you aren't sure of.
4. **Post it after approval.** Show the reply and say whether it goes to the customer or stays an internal note, then post it:
   - Replies: `zendesk_add_comment_to_ticket` (public), `help_scout_send_reply`, `intercom_reply_to_conversation`, `front_send_message` or `reamaze_add_message_to_conversation`
   - Internal notes: `zendesk_add_comment_to_ticket` (private), `freshdesk_add_notes_to_a_ticket` or `help_scout_add_note`
   - Missive: save it as a draft with `missive_create_draft`
5. **Update the ticket** only when asked, such as its status, priority or tags, with `zendesk_update_ticket`. Confirm with the ticket link or number.

For an action without its own tool here, such as a Freshdesk or Gorgias reply, or a help desk like HubSpot or Salesforce, enable it with `enable_zapier_action` and run it with `execute_zapier_read_action` or `execute_zapier_write_action`. If Zoho Desk has its own connector in this chat, use that.

Never send a reply without approval, and don't show one customer's details while working on another customer's ticket.
