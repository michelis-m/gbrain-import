---
type: note
title: 'Portless Fulfillment Updates: Order #3113 Investigation & Order #4038 Hold'
date: '2026-12-12'
---

# Portless Fulfillment Updates: Order #3113 Investigation & Order #4038 Hold

**Date:** 2026-12-12  
**Participants:** [[people/michael-michelis]], [[people/kostas-koukoravas]], Portless Support (Nela, Tine)

## 1. Order #3113 (Noreen Stratton, North Bennington, VT)
- **SKU:** `QZ-01-WHT`
- **Tracking:** `9235990411389206001282`
- **Status:** Stuck on "Shipping Label Created, USPS Awaiting Item" despite other orders from the same window being delivered.
- **Portless Response (Nela, `13:57 UTC`):** Order has not yet reached Portless's Lost in Transit (LIT) threshold. The **LIT date is December 15, 2026**.
- **Action Item:** If no carrier scan appears by **2026-12-15**, reply to Portless Support to escalate as a lost shipment and initiate replacement/resolution.

## 2. Order #4038 (Hold for Second Scale Add-On)
- **Request:** [[people/kostas-koukoravas]] placed Order #4038 on hold in Shopify because the customer wants to add a second scale, and asked Portless not to fulfill until the customer is charged.
- **Portless Response (Tine, `13:18 UTC`):** Confirmed the order has not synced to Portless yet and the hold is respected.
- **Fulfillment Workflow Once Charged:**
  1. Add the second scale to Order #4038 in Shopify.
  2. Release the order from hold in Shopify.
  3. Add the `portless_ready` tag in Shopify.
  4. Reply to Portless Support to verify both scales synced cleanly before fulfillment.
