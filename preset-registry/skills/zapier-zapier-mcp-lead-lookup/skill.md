---
name: lead-lookup
description: Finds contacts, leads and deals in Follow Up Boss, Salesforce, HubSpot, Pipedrive, Close or LeadConnector through Zapier, adds notes and tasks, and answers pipeline questions. Use when the user names a person or company, or says "find this lead", "what's the deal status", "add a note from the call" or "set a follow-up task".
---

# Lead lookup

1. Search the connected CRM with `execute_zapier_read_action` (email, name, phone).
2. Show owner, stage, last activity, open tasks. Multiple matches → list and ask.
3. Notes/tasks: show body before `execute_zapier_write_action`.
4. Vertical CRMs (Jobber requests, kvCORE leads) when connected, same search pattern.

Never change deal amount or stage without explicit approval.