---
name: sales-setup
description: Sets up Zapier for a sales rep or team on Follow Up Boss, Salesforce, HubSpot, Pipedrive or Close by connecting the CRM, phone and calendar, then showing today's leads or bookings. Use when the user says "set up my CRM", "I'm in sales", "what can you do with Follow Up Boss" or has nothing connected yet.
---

# Sales setup

1. `list_zapier_connections`: need CRM + one of calendar or phone for useful demo.
2. Ask: Primary CRM? How do leads arrive? Text or call tool?
3. Enable: find contact/lead, create note/task, new Calendly booking read if used.
4. Connect missing apps.
5. Show open tasks, today's bookings, or newest leads via `execute_zapier_read_action`.
6. Route to `new-lead-follow-up`, `meeting-booked`, `call-logging`, `proposal-tracking`.