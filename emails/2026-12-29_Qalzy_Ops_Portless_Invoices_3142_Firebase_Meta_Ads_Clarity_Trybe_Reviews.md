---
type: note
title: 'Qalzy Ops, Finance & Tech: Portless Invoices (1085261222 Paid, 1085261229 Issued), Order #3142 Refunded, Firebase Alerts, Meta Ads, Clarity, Trybe & Trustpilot'
date: '2026-12-29'
---

# Qalzy Ops, Finance & Tech: Portless Invoices (1085261222 Paid, 1085261229 Issued), Order #3142 Refunded, Firebase Alerts, Meta Ads, Clarity, Trybe & Trustpilot

**Date:** 2026-12-29  
**Related:** [[companies/qalzy]], [[companies/portless]], [[companies/shopify]], [[companies/social-paradigm-group]], [[companies/microsoft]], [[companies/google]], [[people/michael-michelis]], [[people/kostas-koukoravas]], [[people/tine-portless]]

## 1. [[companies/portless]] Billing & Fulfillment
- **Invoice `1085261222` ($12,174.11) Paid via Revolut Business:**
  - **15:53 EET (`13:53 UTC`):** Portless Portal updated Invoice `1085261222` (`https://portal.portless.com/invoices/u8QF118Wcz6d2RDyue4H/show`) to **Overdue** (due Dec 29, 2026; remaining balance **$12,174.11**).
  - **19:41 EET (`17:41 UTC`):** Revolut Business (`via Stripe Billing - Qalzy <billing_qalzy@portless.com>`) confirmed QALZY LTD sent **US$12,174.11** to Portless (Reference `Qalzy/1085261222`, initiated Dec 29 08:00 GMT, expected arrival **December 30, 2026**).
- **New Invoice `1085261229` ($10,736.91 Due Jan 5, 2027) [UPCOMING PAYMENT]:**
  - **06:43 EET (`04:43 UTC`):** Issued for **$10,918.51**, due **January 5, 2027** (`https://portal.portless.com/invoices/XOgZtdHvR5hryZo7bj8O/show`).
  - **07:38 EET (`05:38 UTC`):** Updated (Status: Open, due Jan 5, 2027, amount paid $0.00, amount remaining adjusted down by $181.60 to **$10,736.91**).
- **Order `#3142` (Rachael Anilo, `pohat134@yahoo.com`, Withdrawal `WR-HVNYJJ`, Lost in Transit) [RESOLVED]:**
  - **10:18 EET (`08:18 UTC`):** [[people/michael-michelis]] issued a full refund of **$209.08** in [[companies/shopify]] to Rachael Anilo (confirming 5 to 10 business days bank processing) and confirmed to `support@portless.com` that the Shipment Issues Form (refund path) was submitted for `FLY1688668471`.
  - **10:42 EET (`08:42 UTC`):** [[people/tine-portless|Tine from Portless Support]] confirmed receipt of the Shipment Issues Form for `#3142`, verified nothing further is needed from Qalzy, and routed the claim to Portless's claims team to process the credit.

## 2. Firebase Crashlytics Alerts & Founder Triage
- **iOS Missing dSYM (`com.qalzy.app` 2.3.6 (3)):**
  - **03:27 EET (`01:27 UTC`):** Firebase Crashlytics flagged a missing dSYM for iOS version `2.3.6 (3)` (UUID `0A7D8FEB-2D70-3C4A-92FE-17D2275796E2`).
- **Android Trending Stability Issue (`com.qalzy.app` 2.3.4 (96)):**
  - **07:15 EET (`05:15 UTC`):** Firebase flagged rapidly trending issue `androidx.health.platform.client.impl.error.ErrorStatusConverterKt.t...` (`android.os.RemoteException - Request rejected. Rate limited request...`) on Android `2.3.4 (96)` (**15 crashes, 1 user**; issue `2c5ede5f7f480e0125dbe7bd2cbedd82`).
  - **09:57 EET (`07:57 UTC`):** [[people/kostas-koukoravas]] forwarded the alert to [[people/michael-michelis]], asking who should inspect it and noting it appears to be on an older version (though possibly unfixed on the latest release).
  - **09:58 EET (`07:58 UTC`):** [[people/michael-michelis]] replied: *"I can check"*.

## 3. Meta Ads Billing (`1351291616909846`, Qalzy - Latest)
Five receipts in the 24-hour window (2026-12-28 21:00 EET to 2026-12-29 21:00 EET) totaling **$3,600.00 USD** (**$2,987.28** Mastercard `6731` + **$612.72** Advertising credit):
- **2026-12-28 21:35 EET (`19:35 UTC`):** `$900.00` (Mastercard `6731`, ref `V6U9VMJUB4`, TX `30079969728355433-30129013123451088`, range Dec 27 00:00 to Dec 28 11:35)
  - `SPG | Highest Vol | Sales | CBO`: `$837.16` (13,549 impr) | `SPG | Highest Vol | Sales | Q5 Seasonal Activation`: `$62.84` (641 impr)
- **2026-12-29 00:56 EET (`22:56 UTC`):** `$900.00` (Mastercard `6731`, ref `PQXEWM2UB4`, TX `30131304413221959-30062415920110808`, range Dec 27 00:00 to Dec 28 14:56)
  - `SPG | Highest Vol | Sales | CBO`: `$828.94` (15,250 impr) | `SPG | Highest Vol | Sales | Q5 Seasonal Activation`: `$71.06` (979 impr)
- **2026-12-29 06:00 EET (`04:00 UTC`):** `$900.00` (Mastercard `6731`, ref `BZ4MZNWUB4`, TX `30085734311112308-30134985116187222`, range Dec 27 00:00 to Dec 28 20:00)
  - `SPG | Highest Vol | Sales | CBO`: `$803.02` (15,716 impr) | `SPG | Highest Vol | Sales | Q5 Seasonal Activation`: `$96.98` (1,211 impr)
- **2026-12-29 17:57 EET (`15:57 UTC`):** `$612.72` (Advertising credit, TX `30384787074540363-30074883472197386`, range Dec 29 00:00 to 07:57)
  - `SPG | Highest Vol | Sales | CBO`: `$532.67` (8,443 impr) | `SPG | Highest Vol | Sales | Q5 Seasonal Activation`: `$80.05` (877 impr)
- **2026-12-29 17:57 EET (`15:57 UTC`):** `$287.28` (Mastercard `6731`, ref `P2XJZMJUB4`, TX `30144070765278657-30102928282726240`, range Dec 28 00:00 to 23:59)
  - `SPG | Highest Vol | Sales | CBO`: `$259.02` (4,507 impr) | `SPG | Highest Vol | Sales | Q5 Seasonal Activation`: `$28.26` (389 impr)
- **Combined Campaign Split:**
  - `SPG | Highest Vol | Sales | CBO`: **$3,260.81** (90.6%)
  - `SPG | Highest Vol | Sales | Q5 Seasonal Activation`: **$339.19** (9.4%)

## 4. Trybe, Microsoft Clarity & Trustpilot Reviews
- **Trybe Daily Digest (`team@notifications.jointrybe.com`, Dec 28 22:32 EET):**
  - **42 items to review:** 16 submissions awaiting review, 4 unread creator conversations (Karen uploaded additional videos; Kristen and Jennifer inquiring about sample availability, with Jennifer concerned about a deleted request; Susan following up on her sample request), 20 unread pre-enrollment outreach chats, 1 pending sample request.
  - **Ads yesterday:** 2 active ads, **$354.04 USD** spend.
- **[[companies/microsoft|Microsoft Clarity]] Weekly Digest (Dec 20 to Dec 26 vs. Dec 13 to Dec 19, received Dec 29 00:49 EET):**
  - **Total sessions:** `8.4K` (-6.73% WoW) | **Avg pages/session:** `1.32` (+0.13%) | **Avg scroll depth:** `25.2%` (+1.42%) | **Avg session duration:** `2.69 min` (-5.71%).
  - **User frustration metrics:** Dead clicks **`7.02%`** (+21.6% WoW), Quick backs `3.44%` (+3.63%), Rage clicks `0.1%` (+7.21%), JavaScript errors `3.81%` (-4.7%).
- **Trustpilot New 5-Star Reviews (2 Reviews):**
  - **Christos (Dec 29 00:42 EET):** URL `https://uk.trustpilot.com/reviews/6b32c6132e83b3dbb0c2c86d`. Nearly 5-month user who began tracking calories, carbs, and salt on doctor's advice; praised AI recognition of Indian takeaway and ethnic cuisine, wife's custom recipes learned on first entry, AI learning from single corrections, Smart Meal Memory, one-tap plate scan (reminding users to tare plate first), barcode scanning, and nutrition-label scanning.
  - **Jennifer (Dec 29 01:57 EET):** URL `https://uk.trustpilot.com/reviews/6b32d7bd0d63e18526b7e0d1`. Review text: *"Best kitchen scale I have used! I definitely recommend!!"*.
