---
type: note
title: Portless & OpenBorder Billing, SLA, and Fulfillment Updates (2026-12-04)
date: '2026-12-04'
---

# Portless & OpenBorder Billing, SLA, and Fulfillment Updates (2026-12-04)

**Participants:** [[people/kostas-koukoravas]], [[people/michael-michelis]], Portless Support (Erika, Nela, Maika), Portless CSM (Ryan), OpenBorder Finance

## 1. Portless Invoice `1085261124` Payment & Warning Notice
- Following the $3,114.24 tariff credit applied on Dec 3, [[people/kostas-koukoravas]] paid the remaining **$5,797.93** balance via Revolut Business wire transfer (confirmed sent at 17:35 UTC, expected arrival Dec 7, 2026).
- Erika (Portless Support) acknowledged payment at 11:46 UTC.
- An automated Portless dunning email arrived at 18:03 UTC warning that the account is in a warning state for $5,797.93 overdue and that non-payment could pause fulfillment. Verify settlement in the Portless portal once the wire arrives.

## 2. OpenBorder Invoice `5957`
- **Invoice Number:** `5957`
- **Amount Due:** $759.81 USD
- **Billing Period:** November 1 to 30, 2026
- **Due Date:** December 14, 2026
- **Attachment:** `Qalzy November 2026 OB Client Orders.xlsx`

## 3. Portless 48-Hour Fulfillment SLA Escalation
[[people/kostas-koukoravas]] flagged three orders stuck in `sentToFulfillment` in Pipe17 beyond 48 hours. Nela (Portless Support) confirmed all three shipped:
- **Order `#3412` (Jennifer Knight, US):** Total 45h 51m (15h 34m routing + 30h 17m warehouse). USPS: `9235990411389206880344`.
- **Order `#3357` (Margery Harvey, US):** Total 65h 9m (15h 32m routing + 49h 37m warehouse; exceeded 48h warehouse SLA by 1h 37m due to festive backlog). USPS: `9235990411389206798533`.
- **Order `#3457` (Alexandra Zafeiropoulou, UK):** Total 43h 30m (15h 30m routing + 28h warehouse). Evri: `H00RVA0583933640`.
- **SLA Clarification:** Portless's 48-hour SLA begins once an order is fully routed to WMS (routing takes 12 to 16 hours after Shopify/Pipe17 placement).

## 4. Pipe17 / Shopify Flow Order Sync Delay
- [[people/kostas-koukoravas]] confirmed keeping the Pipe17 sync delay at 10 minutes and adding a Shopify Flow Wait delay prior to it. Maika (Portless Support) confirmed and offered to verify once Shopify Flow is live.

## 5. August 2026 OpenBorder x Qalzy Billing Adjustment
- Ryan (Portless CSM) confirmed sending the verified order list to Finance for billing adjustment and credit application, and is pulling subsequent orders for review with Kostas next.
