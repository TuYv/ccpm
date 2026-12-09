---
name: job-lookup
description: Finds customers, jobs, quotes, estimates and invoices in Jobber, Housecall Pro, ServiceTitan or JobNimbus through Zapier, and adds notes or updates status. Also covers ServiceM8, Workiz, AccuLynx, QuickBooks Online invoices and CompanyCam photos. Use when the user names a customer or job, or says "find the Henderson job", "what's the status of the Alvarez estimate", "add a note to the job", "find the unpaid invoice" or "pull the CompanyCam photos".
---

# Job lookup and update

If Zapier's tools are missing, or the only ones listed are `authenticate` and `complete_authentication`, Zapier isn't connected yet. Follow step 0 of `home-services-setup` first, then come back to this request.

1. **Pick the system.** Call `list_zapier_connections`. If more than one field service app is connected, ask which one holds this job. If none is, hand off to the `home-services-setup` skill.
2. **Find the record** with `execute_zapier_read_action`: the customer, then the job, quote or invoice. If the find action isn't enabled, locate it with `discover_zapier_actions`, enable it with `enable_zapier_action`, and retry. If several records match, list them (customer, address, date, status) and ask which one.
3. **Answer or change.** For status questions, report the status, the date, the amount and who's assigned. For changes (a note, a status, a reassignment), show exactly what you'll write and wait for a yes.
4. **Write it** with `execute_zapier_write_action` and confirm with the record link or number.

## Photos and invoices

- **CompanyCam:** find the project by address or customer name, then share the photo links. Don't send photos to a customer without approval.
- **Unpaid invoices:** find the invoice in the field service app or in QuickBooks Online. If the user wants to send the payment link, show the message first.

Never invent job details, amounts or dates. If a field is missing, ask.
