---
name: customer-context
description: Looks up the customer behind a ticket through Zapier, with Recharge subscriptions, ShipStation shipments, Vitally accounts, Kustomer profiles and Shopify orders, so the agent replies with the full picture. Use when the user says "what did they order", "where's their package", "is their subscription active", "account health for this email" or "full context on this ticket".
---

# Customer context

If Zapier's tools are missing, or the only ones listed are `authenticate` and `complete_authentication`, Zapier isn't connected yet. Follow step 0 of `support-setup` first, then come back to this request.

1. **Get the customer.** Take the requester's email from the ticket (see `ticket-lookup-reply`) or from the user.
2. **Look them up in each connected app**, with the app's own tool where there is one:
   - Subscriptions: `recharge_find_customer`, then `recharge_find_a_subscription`
   - Shipments: `shipstation_api_v2_find_shipment`
   - Account and health: `vitally_find_a_customer`
   - Customer profile: `kustomer_find_customer`
   - Orders: Shopify or another store, after enabling its find-order action with `enable_zapier_action`
3. **Show a short fact sheet:** the last order or shipment and its status, the subscription status and next charge, the account's health and owner, and any other open tickets the help desk shows. Name the app each fact came from.
4. **Offer the next step,** such as drafting the reply with these facts (`ticket-lookup-reply`).

If the user asks how the team handles something, search the knowledge base they have connected (for example Notion, Confluence or Document360) instead of guessing.

Don't put payment details, internal notes or health scores in a reply to the customer.
