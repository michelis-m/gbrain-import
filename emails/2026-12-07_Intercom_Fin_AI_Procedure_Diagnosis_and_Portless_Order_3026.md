---
type: note
title: 'Intercom Fin AI Procedure Diagnosis & Portless Order #3026 Update'
date: '2026-12-07'
---

# Intercom Fin AI Procedure Diagnosis & Portless Order #3026 Update

**Date:** 2026-12-07  
**Participants:** [[people/michael-michelis]], Ryan (Intercom Support Engineering), Angelica (Portless Support)

## 1. Intercom Fin AI Support Engineering Diagnosis
- **From:** Ryan from Intercom (`team@intercom.io`)
- **Issue:** Pre-purchase customer Laura asked whether return shipping is free under the 30-day guarantee. Fin AI mistakenly triggered the `"Return Qalzy AI Scale for refund"` procedure, kept asking the procedure's feedback question, and sent the returns portal link.
- **Root Causes:**
  1. Procedure trigger is too broad (matched a general return policy question from a non-buyer).
  2. Step 1 forced a question and Fin stuck to it instead of answering the customer's question first.
- **Recommended Fixes:**
  1. Narrow the trigger with explicit `"don't use when"` rules (e.g., do not use if the customer is only asking about the return policy, return shipping costs, or has not purchased yet).
  2. Update Step 1 to answer questions first (return shipping is paid by the customer, approximately $10 to $12 depending on location) and end the procedure if they have not bought the scale.
  3. Add the return shipping policy as a snippet in Fin's content.
  4. Test the exact conversation in Procedure Preview.
- **Shopify Integration Follow-Up:** Ryan asked for a recent example of the Intercom Shopify integration failing (timestamp, action taken, error message).

## 2. Portless Order #3026 (`92510000057568`, Customer: Michael Carroll)
- **From:** Angelica from Portless Support (`support@portless.com`)
- **Status:** Shipped November 24, currently in transit within the standard shipping timeline, and not classified as lost. Tracking should resume at the next carrier scan.
- **Escalation Date:** Follow up with Portless if tracking has not updated by **December 16, 2026**.

## Action Items
- [ ] Update Fin AI's `"Return Qalzy AI Scale for refund"` procedure trigger and Step 1 instructions, plus add a return shipping snippet.
- [ ] Send Ryan at Intercom a recent timestamp/error example of the Shopify integration failure.
- [ ] Check Order `#3026` tracking on December 16 if still unmoved.
