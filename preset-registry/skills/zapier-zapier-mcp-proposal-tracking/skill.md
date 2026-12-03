---
name: proposal-tracking
description: Sends and tracks PandaDoc and Docusign proposals through Zapier, creates Stripe invoices once they're signed, and alerts the rep in Slack. Use when the user says "send the proposal", "contract status", "PandaDoc for this deal", "which proposals are unsigned" or "invoice when they sign".
---

# Proposal tracking

1. Pull deal fields for prefill (company, amount, contact email).
2. Show PandaDoc/Docusign send parameters before write.
3. Poll or trigger on completed envelope; update CRM stage and notify Slack.
4. Optional `create_stripe_invoice` after signature, confirm amount and line items.

Don't change legal terms in templates, only merge fields the user approves.