---
name: auravms-procurement
description: Manage AuraVMS suppliers, RFQs, supplier quotations, reminders, and purchase orders through the AuraVMS connector.
---

# AuraVMS Procurement

Use the AuraVMS connector tools to manage supplier quotation workflows: send RFQs, compare responses with L1/L2/L3 price ranking, and place purchase orders.

## Workflow

1. Read relevant records first (`list_suppliers`, `list_rfqs`, `get_quotes`) instead of guessing IDs.
2. Summarize any proposed write, including recipients and business impact.
3. Obtain explicit user confirmation before creating or sending an RFQ (`create_rfq` with `send: true`), sending reminders (`send_reminders`), placing an order (`place_order` with `confirm: true`), or closing an RFQ (`close_rfq`).
4. Treat L1 as the lowest quoted price, not an automatic award decision. Surface lead time, payment terms, specification deviations, and incomplete bids for user review.

## Safety boundaries

- Creating or sending an RFQ (`send: true`) emails suppliers. Sending reminders contacts external recipients. Placing an order creates a purchase commitment.
- Never invent identifiers, quantities, prices, delivery dates, or supplier responses.
- Organization settings, billing, bulk import, and supplier quote submission are web-app only.
